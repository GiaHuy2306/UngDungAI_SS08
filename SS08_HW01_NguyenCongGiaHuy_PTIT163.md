# BÀI 1: Prompt sinh code `TransactionParser`

## 1. Phân tích các trường hợp biên

Các lỗi có thể gặp khi đọc JSON giao dịch từ hệ thống cũ:

* JSON không đúng định dạng hoặc không phải mảng.
* Thiếu trường `id`, `amount`, `status`, `transactionDate`.
* `id` rỗng, null hoặc chỉ chứa khoảng trắng.
* `amount` null, âm, bằng 0, là chuỗi chữ như `"abc"` hoặc chứa ký tự đặc biệt.
* `status` không thuộc `SUCCESS` hoặc `FAILED`.
* `transactionDate` sai định dạng, null hoặc không parse được sang `LocalDateTime`.
* Một vài dòng lỗi nhưng hệ thống vẫn phải tiếp tục xử lý các dòng hợp lệ.
* Mỗi dòng lỗi phải được ghi log, không được làm sập toàn bộ tiến trình.

---

## 2. Prompt tối ưu yêu cầu AI sinh code

```text
Bạn là Senior Java Developer.

Hãy sinh mã nguồn Java 17 cho class TransactionParser dùng trong Spring Boot.

Bối cảnh:
SecureBank cần import danh sách giao dịch từ hệ thống Core Banking cũ dưới dạng Raw JSON string. JSON đầu vào là một mảng transaction, mỗi object có các trường:
- id
- amount
- status
- transactionDate

Yêu cầu đầu vào:
- Method nhận vào String rawJson.
- rawJson có thể chứa dữ liệu lỗi như thiếu id, amount là "abc", amount âm, status sai, transactionDate sai định dạng.

Yêu cầu đầu ra:
- Trả về List<TransactionDTO>.
- TransactionDTO là Java record gồm:
  id, amount, status, localDateTime.

Ràng buộc kỹ thuật:
- Sử dụng Jackson ObjectMapper của Spring Boot để parse JSON.
- Java 17.
- Dùng BigDecimal cho amount.
- Dùng LocalDateTime cho ngày giao dịch.
- status chỉ hợp lệ nếu là "SUCCESS" hoặc "FAILED".
- amount phải > 0.
- Nếu một dòng không hợp lệ thì bỏ qua dòng đó.
- Phải ghi log lỗi bằng SLF4J.
- Không được làm sập toàn bộ tiến trình đọc nếu một số dòng bị lỗi.
- Nếu toàn bộ JSON sai định dạng thì trả về List rỗng và ghi log lỗi.

Yêu cầu dry-run:
Trước khi xuất code, hãy trình bày ngắn gọn:
1. Các bước xử lý chính.
2. Thuật toán validate từng transaction.
3. Cách xử lý lỗi để không làm sập tiến trình.

Sau đó xuất đầy đủ code Java gồm:
- TransactionDTO record.
- TransactionParser class.
```

---

## 3. Minh chứng log phản hồi AI

````text
Dry-run xử lý:

1. Nhận rawJson từ hệ thống cũ.
2. Dùng ObjectMapper đọc rawJson thành JsonNode.
3. Kiểm tra root node có phải array hay không.
4. Duyệt từng transaction trong mảng.
5. Với mỗi transaction:
   - Kiểm tra id không null, không rỗng.
   - Parse amount sang BigDecimal.
   - Kiểm tra amount > 0.
   - Kiểm tra status chỉ là SUCCESS hoặc FAILED.
   - Parse transactionDate sang LocalDateTime.
6. Nếu transaction hợp lệ thì map sang TransactionDTO.
7. Nếu transaction lỗi thì ghi log và bỏ qua.
8. Nếu JSON tổng thể sai thì ghi log và trả về List rỗng.

Thuật toán validate:

- id hợp lệ khi có text và trim không rỗng.
- amount hợp lệ khi parse được BigDecimal và lớn hơn 0.
- status hợp lệ khi bằng SUCCESS hoặc FAILED.
- transactionDate hợp lệ khi parse được bằng DateTimeFormatter.ISO_LOCAL_DATE_TIME.

Code Java 17:

```java
package com.securebank.parser;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {
}
````

```java
package com.securebank.parser;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;

@Component
public class TransactionParser {

    private static final Logger log = LoggerFactory.getLogger(TransactionParser.class);

    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    public List<TransactionDTO> parse(String rawJson) {
        List<TransactionDTO> result = new ArrayList<>();

        if (rawJson == null || rawJson.isBlank()) {
            log.warn("Raw JSON is null or blank");
            return result;
        }

        try {
            JsonNode root = objectMapper.readTree(rawJson);

            if (!root.isArray()) {
                log.error("Invalid JSON format: root node must be an array");
                return result;
            }

            for (int i = 0; i < root.size(); i++) {
                JsonNode node = root.get(i);

                try {
                    TransactionDTO dto = parseSingleTransaction(node);
                    if (dto != null) {
                        result.add(dto);
                    }
                } catch (Exception ex) {
                    log.warn("Skip invalid transaction at index {}: {}", i, ex.getMessage());
                }
            }

        } catch (Exception ex) {
            log.error("Failed to parse raw JSON: {}", ex.getMessage(), ex);
        }

        return result;
    }

    private TransactionDTO parseSingleTransaction(JsonNode node) {
        String id = getText(node, "id");
        if (id == null || id.isBlank()) {
            throw new IllegalArgumentException("id is missing or blank");
        }

        BigDecimal amount = parseAmount(node.get("amount"));
        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("amount must be greater than 0");
        }

        String status = getText(node, "status");
        if (!"SUCCESS".equals(status) && !"FAILED".equals(status)) {
            throw new IllegalArgumentException("invalid status: " + status);
        }

        String transactionDate = getText(node, "transactionDate");
        LocalDateTime localDateTime = parseDate(transactionDate);

        return new TransactionDTO(id.trim(), amount, status, localDateTime);
    }

    private String getText(JsonNode node, String fieldName) {
        JsonNode value = node.get(fieldName);
        if (value == null || value.isNull()) {
            return null;
        }
        return value.asText();
    }

    private BigDecimal parseAmount(JsonNode amountNode) {
        if (amountNode == null || amountNode.isNull()) {
            throw new IllegalArgumentException("amount is missing");
        }

        try {
            return new BigDecimal(amountNode.asText());
        } catch (NumberFormatException ex) {
            throw new IllegalArgumentException("invalid amount: " + amountNode.asText());
        }
    }

    private LocalDateTime parseDate(String transactionDate) {
        if (transactionDate == null || transactionDate.isBlank()) {
            throw new IllegalArgumentException("transactionDate is missing or blank");
        }

        try {
            return LocalDateTime.parse(transactionDate);
        } catch (DateTimeParseException ex) {
            throw new IllegalArgumentException("invalid transactionDate: " + transactionDate);
        }
    }
}
```

Ví dụ input test:

```json
[
  {
    "id": "TX001",
    "amount": 1000.50,
    "status": "SUCCESS",
    "transactionDate": "2026-06-25T10:15:30"
  },
  {
    "id": "",
    "amount": 500,
    "status": "SUCCESS",
    "transactionDate": "2026-06-25T10:15:30"
  },
  {
    "id": "TX003",
    "amount": "abc",
    "status": "FAILED",
    "transactionDate": "2026-06-25T10:15:30"
  },
  {
    "id": "TX004",
    "amount": -100,
    "status": "SUCCESS",
    "transactionDate": "2026-06-25T10:15:30"
  },
  {
    "id": "TX005",
    "amount": 300,
    "status": "PENDING",
    "transactionDate": "2026-06-25T10:15:30"
  },
  {
    "id": "TX006",
    "amount": 700,
    "status": "FAILED",
    "transactionDate": "wrong-date"
  }
]
```

Kết quả mong đợi:

```text
Chỉ transaction TX001 hợp lệ được đưa vào List<TransactionDTO>.
Các dòng lỗi còn lại bị skip và ghi log.
```

```
```
