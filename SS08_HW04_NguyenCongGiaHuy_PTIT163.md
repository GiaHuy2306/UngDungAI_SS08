# BÀI 4: Viết Unit Test cho TransactionParser và LedgerBalanceCalculator

## 1. Phác thảo kịch bản kiểm thử biên

### TransactionParser

Cần kiểm thử:

* `rawJson` rỗng hoặc blank → trả về list rỗng.
* JSON sai định dạng → trả về list rỗng, không crash.
* JSON chứa `amount` âm → bỏ qua transaction lỗi.
* JSON chứa `amount = "abc"` → bỏ qua transaction lỗi.
* JSON thiếu hoặc rỗng `id` → bỏ qua transaction lỗi.
* JSON có `status` không hợp lệ → bỏ qua transaction lỗi.
* JSON có `transactionDate` sai định dạng → bỏ qua transaction lỗi.
* JSON hợp lệ → trả về đúng `List<TransactionDTO>`.

### LedgerBalanceCalculator

Cần kiểm thử:

* Danh sách `Account` null → tổng bằng `0`.
* Danh sách rỗng → tổng bằng `0`.
* Danh sách có account null → bỏ qua account null.
* Account có balance âm hoặc bằng 0 → không cộng vào tổng.
* Lọc đúng theo `branch`.
* `activeOnly = true` → chỉ tính account `ACTIVE`.
* `activeOnly = false` → tính cả account không active nếu đủ điều kiện khác.

---

## 2. Prompt kiểm thử logic

````text
Bạn là Senior QA Engineer chuyên viết unit test cho Java Spring Boot.

Hãy tạo bộ unit test JUnit 5 cho 2 class sau:
- TransactionParser
- LedgerBalanceCalculator

Công nghệ bắt buộc:
- Java 17
- JUnit 5
- Mockito
- Dùng @Mock và @InjectMocks khi có dependency cần mock.
- Chú thích test case bằng tiếng Việt.
- Tên method test rõ nghĩa theo pattern shouldExpectedBehavior_whenCondition.

Class cần test 1: TransactionParser

Yêu cầu test:
1. rawJson null, rỗng hoặc blank thì trả về List rỗng.
2. JSON sai định dạng thì trả về List rỗng, không throw exception.
3. JSON chứa amount âm thì bỏ qua dòng đó.
4. JSON chứa amount là chuỗi "abc" thì bỏ qua dòng đó.
5. JSON thiếu id hoặc id rỗng thì bỏ qua dòng đó.
6. JSON chứa status không thuộc SUCCESS hoặc FAILED thì bỏ qua dòng đó.
7. JSON chứa transactionDate sai định dạng thì bỏ qua dòng đó.
8. JSON đúng định dạng thì parse thành công TransactionDTO.
9. JSON vừa có dòng hợp lệ vừa có dòng lỗi thì chỉ trả về dòng hợp lệ.

Giả định TransactionDTO:

```java
public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {}
````

Giả định TransactionParser dùng ObjectMapper như sau:

```java
public class TransactionParser {
    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    public List<TransactionDTO> parse(String rawJson) {
        // implementation
    }
}
```

Class cần test 2: LedgerBalanceCalculator

Yêu cầu test:

1. accounts null thì trả về 0.
2. accounts rỗng thì trả về 0.
3. accounts chứa phần tử null thì bỏ qua.
4. account có balance âm hoặc bằng 0 thì bỏ qua.
5. Chỉ tính account thuộc đúng branch.
6. activeOnly = true thì chỉ tính account ACTIVE.
7. activeOnly = false thì tính cả ACTIVE và INACTIVE nếu balance > 0 và đúng branch.

Giả định Account:

```java
public class Account {
    private String branch;
    private String status;
    private double balance;

    public Account(String branch, String status, double balance) {
        this.branch = branch;
        this.status = status;
        this.balance = balance;
    }

    public String getBranch() {
        return branch;
    }

    public String getStatus() {
        return status;
    }

    public double getBalance() {
        return balance;
    }
}
```

Giả định LedgerBalanceCalculator:

```java
public class LedgerBalanceCalculator {
    public double calculateTotalBalance(List<Account> accounts, String branch, boolean activeOnly) {
        // implementation
    }
}
```

Yêu cầu đầu ra:

* Xuất đầy đủ mã nguồn Java test class:

  * TransactionParserTest
  * LedgerBalanceCalculatorTest
* Có import đầy đủ.
* Có chú thích tiếng Việt ngắn gọn cho từng test case.
* Dùng assertEquals, assertTrue, assertDoesNotThrow khi phù hợp.
* Dùng MockitoExtension.
* Dùng @Mock ObjectMapper và @InjectMocks TransactionParser nếu test dependency.
* Không cần viết lại production code.

````

---

## 3. Minh chứng log phản hồi AI

```text
Dưới đây là bộ unit test JUnit 5 hoàn chỉnh cho TransactionParser và LedgerBalanceCalculator.

Các điểm chính:
- Dùng JUnit 5.
- Dùng MockitoExtension.
- Dùng @Mock và @InjectMocks cho TransactionParser vì có dependency ObjectMapper.
- Bao phủ các case biên: JSON rỗng, JSON sai định dạng, amount âm, amount sai kiểu, status sai, date sai.
- Bao phủ các case LedgerBalanceCalculator: list null, list rỗng, balance âm, account null, lọc branch và activeOnly.

```java
package com.securebank.parser;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

@ExtendWith(MockitoExtension.class)
class TransactionParserTest {

    @Mock
    private ObjectMapper objectMapper;

    @InjectMocks
    private TransactionParser transactionParser;

    /*
     * Kiểm tra rawJson null thì parser phải trả về danh sách rỗng.
     */
    @Test
    void shouldReturnEmptyList_whenRawJsonIsNull() {
        List<TransactionDTO> result = transactionParser.parse(null);

        assertTrue(result.isEmpty());
    }

    /*
     * Kiểm tra rawJson rỗng thì parser phải trả về danh sách rỗng.
     */
    @Test
    void shouldReturnEmptyList_whenRawJsonIsBlank() {
        List<TransactionDTO> result = transactionParser.parse("   ");

        assertTrue(result.isEmpty());
    }

    /*
     * Kiểm tra JSON sai định dạng thì parser không được throw exception.
     */
    @Test
    void shouldReturnEmptyList_whenJsonIsMalformed() {
        String rawJson = "{ invalid-json ";

        assertDoesNotThrow(() -> {
            List<TransactionDTO> result = transactionParser.parse(rawJson);
            assertTrue(result.isEmpty());
        });
    }

    /*
     * Kiểm tra transaction có amount âm thì bị bỏ qua.
     */
    @Test
    void shouldSkipTransaction_whenAmountIsNegative() {
        String rawJson = """
                [
                  {
                    "id": "TX001",
                    "amount": -100,
                    "status": "SUCCESS",
                    "transactionDate": "2026-06-25T10:15:30"
                  }
                ]
                """;

        List<TransactionDTO> result = transactionParser.parse(rawJson);

        assertTrue(result.isEmpty());
    }

    /*
     * Kiểm tra transaction có amount là chuỗi không hợp lệ thì bị bỏ qua.
     */
    @Test
    void shouldSkipTransaction_whenAmountIsInvalidText() {
        String rawJson = """
                [
                  {
                    "id": "TX001",
                    "amount": "abc",
                    "status": "SUCCESS",
                    "transactionDate": "2026-06-25T10:15:30"
                  }
                ]
                """;

        List<TransactionDTO> result = transactionParser.parse(rawJson);

        assertTrue(result.isEmpty());
    }

    /*
     * Kiểm tra transaction thiếu id thì bị bỏ qua.
     */
    @Test
    void shouldSkipTransaction_whenIdIsMissing() {
        String rawJson = """
                [
                  {
                    "amount": 100,
                    "status": "SUCCESS",
                    "transactionDate": "2026-06-25T10:15:30"
                  }
                ]
                """;

        List<TransactionDTO> result = transactionParser.parse(rawJson);

        assertTrue(result.isEmpty());
    }

    /*
     * Kiểm tra status không hợp lệ thì transaction bị bỏ qua.
     */
    @Test
    void shouldSkipTransaction_whenStatusIsInvalid() {
        String rawJson = """
                [
                  {
                    "id": "TX001",
                    "amount": 100,
                    "status": "PENDING",
                    "transactionDate": "2026-06-25T10:15:30"
                  }
                ]
                """;

        List<TransactionDTO> result = transactionParser.parse(rawJson);

        assertTrue(result.isEmpty());
    }

    /*
     * Kiểm tra ngày giao dịch sai định dạng thì transaction bị bỏ qua.
     */
    @Test
    void shouldSkipTransaction_whenTransactionDateIsInvalid() {
        String rawJson = """
                [
                  {
                    "id": "TX001",
                    "amount": 100,
                    "status": "SUCCESS",
                    "transactionDate": "wrong-date"
                  }
                ]
                """;

        List<TransactionDTO> result = transactionParser.parse(rawJson);

        assertTrue(result.isEmpty());
    }

    /*
     * Kiểm tra JSON hợp lệ thì parser trả về đúng TransactionDTO.
     */
    @Test
    void shouldReturnTransactionDTO_whenJsonIsValid() {
        String rawJson = """
                [
                  {
                    "id": "TX001",
                    "amount": 1000.50,
                    "status": "SUCCESS",
                    "transactionDate": "2026-06-25T10:15:30"
                  }
                ]
                """;

        List<TransactionDTO> result = transactionParser.parse(rawJson);

        assertEquals(1, result.size());
        assertEquals("TX001", result.get(0).id());
        assertEquals(new BigDecimal("1000.50"), result.get(0).amount());
        assertEquals("SUCCESS", result.get(0).status());
        assertEquals(LocalDateTime.parse("2026-06-25T10:15:30"), result.get(0).localDateTime());
    }

    /*
     * Kiểm tra JSON có cả dòng hợp lệ và dòng lỗi thì chỉ lấy dòng hợp lệ.
     */
    @Test
    void shouldReturnOnlyValidTransactions_whenJsonContainsMixedRows() {
        String rawJson = """
                [
                  {
                    "id": "TX001",
                    "amount": 200,
                    "status": "SUCCESS",
                    "transactionDate": "2026-06-25T10:15:30"
                  },
                  {
                    "id": "",
                    "amount": 300,
                    "status": "SUCCESS",
                    "transactionDate": "2026-06-25T10:15:30"
                  },
                  {
                    "id": "TX003",
                    "amount": -10,
                    "status": "FAILED",
                    "transactionDate": "2026-06-25T10:15:30"
                  }
                ]
                """;

        List<TransactionDTO> result = transactionParser.parse(rawJson);

        assertEquals(1, result.size());
        assertEquals("TX001", result.get(0).id());
    }
}
````

```java
package com.securebank.ledger;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.util.Collections;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;

class LedgerBalanceCalculatorTest {

    private LedgerBalanceCalculator ledgerBalanceCalculator;

    @BeforeEach
    void setUp() {
        ledgerBalanceCalculator = new LedgerBalanceCalculator();
    }

    /*
     * Kiểm tra danh sách account null thì tổng số dư phải bằng 0.
     */
    @Test
    void shouldReturnZero_whenAccountListIsNull() {
        double result = ledgerBalanceCalculator.calculateTotalBalance(null, "HN", true);

        assertEquals(0.0, result);
    }

    /*
     * Kiểm tra danh sách account rỗng thì tổng số dư phải bằng 0.
     */
    @Test
    void shouldReturnZero_whenAccountListIsEmpty() {
        double result = ledgerBalanceCalculator.calculateTotalBalance(Collections.emptyList(), "HN", true);

        assertEquals(0.0, result);
    }

    /*
     * Kiểm tra account null trong danh sách thì phải được bỏ qua.
     */
    @Test
    void shouldSkipNullAccount_whenListContainsNullElement() {
        List<Account> accounts = List.of(
                new Account("HN", "ACTIVE", 100),
                null,
                new Account("HN", "ACTIVE", 200)
        );

        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HN", true);

        assertEquals(300.0, result);
    }

    /*
     * Kiểm tra balance âm hoặc bằng 0 thì không được cộng vào tổng.
     */
    @Test
    void shouldSkipNegativeOrZeroBalance_whenCalculatingTotalBalance() {
        List<Account> accounts = List.of(
                new Account("HN", "ACTIVE", 100),
                new Account("HN", "ACTIVE", -50),
                new Account("HN", "ACTIVE", 0)
        );

        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HN", true);

        assertEquals(100.0, result);
    }

    /*
     * Kiểm tra chỉ tính account thuộc đúng chi nhánh.
     */
    @Test
    void shouldCalculateOnlyAccountsInRequestedBranch() {
        List<Account> accounts = List.of(
                new Account("HN", "ACTIVE", 100),
                new Account("HCM", "ACTIVE", 500),
                new Account("HN", "ACTIVE", 200)
        );

        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HN", true);

        assertEquals(300.0, result);
    }

    /*
     * Kiểm tra activeOnly = true thì chỉ tính account ACTIVE.
     */
    @Test
    void shouldCalculateOnlyActiveAccounts_whenActiveOnlyIsTrue() {
        List<Account> accounts = List.of(
                new Account("HN", "ACTIVE", 100),
                new Account("HN", "INACTIVE", 500),
                new Account("HN", "ACTIVE", 200)
        );

        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HN", true);

        assertEquals(300.0, result);
    }

    /*
     * Kiểm tra activeOnly = false thì tính cả ACTIVE và INACTIVE.
     */
    @Test
    void shouldCalculateActiveAndInactiveAccounts_whenActiveOnlyIsFalse() {
        List<Account> accounts = List.of(
                new Account("HN", "ACTIVE", 100),
                new Account("HN", "INACTIVE", 500),
                new Account("HCM", "ACTIVE", 1000)
        );

        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HN", false);

        assertEquals(600.0, result);
    }
}
```

Lưu ý:
Nếu test trực tiếp logic parse JSON thật, không nên mock ObjectMapper. Khi đó nên khởi tạo:

```java
private final TransactionParser transactionParser =
        new TransactionParser(new ObjectMapper());
```

Mockito phù hợp hơn khi muốn kiểm thử nhánh lỗi do ObjectMapper ném exception.

```
```
