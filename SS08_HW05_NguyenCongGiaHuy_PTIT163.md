# BÀI 5: Thiết kế Cổng Kiểm toán đối soát giao dịch

## 1. Ý đồ thiết kế quy trình đối soát

Hệ thống đối soát cần nhận 2 nguồn dữ liệu:

* Core Banking: giao dịch nội bộ.
* Visa/Mastercard: giao dịch từ đối tác.

Mục tiêu:

* Chuẩn hóa thời gian về UTC.
* Ghép giao dịch theo `transactionId`.
* So sánh `amount`, `status`, `transactionTime`.
* Ghi nhận các lỗi lệch tiền, lệch trạng thái, lệch thời gian, thiếu giao dịch.
* Ghi log đầy đủ để phục vụ audit.
* Với dữ liệu lớn 5 triệu giao dịch/ngày, ưu tiên hướng database join hoặc batch processing thay vì nạp toàn bộ vào RAM.

---

## 2. Prompt Bước 1: Options & Trade-offs

```text
Bạn là System Designer cho hệ thống ngân hàng SecureBank.

Hãy tư vấn giải pháp xây dựng Reconciliation System để đối soát giao dịch hằng ngày giữa:
- Core Banking
- Đối tác Visa/Mastercard

Yêu cầu:
So sánh 2 phương án kỹ thuật:

Phương án 1:
- Nạp toàn bộ 2 danh sách giao dịch vào Java Collection.
- Đối soát trực tiếp trong memory bằng Map<String, Transaction>.

Phương án 2:
- Lưu dữ liệu vào database staging table.
- Đối soát bằng SQL JOIN giữa bảng core_transactions và partner_transactions.

Hãy lập bảng so sánh theo các tiêu chí:
- Hiệu năng.
- Mức tiêu thụ RAM.
- Khả năng mở rộng.
- Độ phức tạp triển khai.
- Khả năng audit.
- Khả năng xử lý khi dữ liệu lên tới 5 triệu giao dịch/ngày.

Kết luận nên chọn phương án nào cho môi trường production ngân hàng và vì sao.
```

---

## 3. Prompt Bước 2: What-if lệch múi giờ

```text
Bạn là Java Solution Architect.

Trong hệ thống đối soát SecureBank, Core Banking ghi nhận transactionTime theo múi giờ GMT+7, còn Visa/Mastercard ghi nhận transactionTime theo GMT+0.

What-if:
Nếu so sánh trực tiếp LocalDateTime giữa hai hệ thống, giao dịch có thể bị đánh dấu sai là lệch ngày hoặc lệch giờ.

Hãy phân tích:
1. Vì sao LocalDateTime có thể gây sai lệch khi so sánh giao dịch đa múi giờ.
2. Cách dùng Java 8 Date Time API để xử lý.
3. Cách chuẩn hóa thời gian bằng ZonedDateTime về UTC trước khi đối soát.
4. Ví dụ code Java minh họa:
   - Core time ở Asia/Bangkok hoặc GMT+7.
   - Partner time ở UTC.
   - Convert cả hai về Instant hoặc ZonedDateTime UTC.
   - So sánh thời gian sau chuẩn hóa.

Yêu cầu đầu ra ngắn gọn, có ví dụ code rõ ràng.
```

---

## 4. Prompt Bước 3: Code Generation with CoT

```text
Bạn là Senior Java Spring Boot Developer.

Hãy viết mã nguồn Java 17 cho ReconciliationService.

Bối cảnh:
SecureBank cần đối soát giao dịch giữa Core Banking và đối tác Visa/Mastercard.

Input method:
reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns)

Transaction gồm:
- id: String
- amount: BigDecimal
- status: String
- transactionTime: LocalDateTime
- sourceZone: ZoneId

Yêu cầu xử lý:
1. Trình bày ngắn gọn luồng suy nghĩ từng bước trước khi code.
2. Chuẩn hóa transactionTime về UTC bằng ZonedDateTime hoặc Instant.
3. Ghép giao dịch theo id.
4. Nếu giao dịch có ở Core nhưng không có ở Partner thì tạo lỗi MISSING_IN_PARTNER.
5. Nếu giao dịch có ở Partner nhưng không có ở Core thì tạo lỗi MISSING_IN_CORE.
6. Nếu amount lệch thì tạo lỗi AMOUNT_MISMATCH.
7. Nếu status lệch thì tạo lỗi STATUS_MISMATCH.
8. Nếu thời gian sau chuẩn hóa UTC bị lệch quá 5 phút thì tạo lỗi TIME_MISMATCH.
9. Ghi log chi tiết bằng Lombok @Slf4j.
10. Không làm sập toàn bộ tiến trình khi một giao dịch lỗi.
11. Trả về List<ReconciliationError>.

Yêu cầu code:
- Java 17.
- Spring Boot @Service.
- Lombok @Slf4j.
- Dùng BigDecimal.compareTo để so sánh tiền.
- Có record Transaction.
- Có record ReconciliationError.
- Có enum ReconciliationErrorType.
- Có class ReconciliationService hoàn chỉnh.
```

---

## 5. Minh chứng log chat Bước 1

```markdown
### Phân tích 2 phương án đối soát

| Tiêu chí | Java Collection trong memory | SQL JOIN ở database |
|---|---|---|
| Hiệu năng | Nhanh nếu dữ liệu nhỏ/vừa, dùng HashMap tra cứu O(1) | Tốt với dữ liệu lớn nếu có index phù hợp |
| RAM | Tiêu thụ RAM cao vì phải nạp cả 2 danh sách | RAM ứng dụng thấp, DB chịu tải chính |
| Khả năng mở rộng | Kém hơn khi lên hàng triệu bản ghi | Tốt hơn, dễ batch, partition, index |
| Độ phức tạp triển khai | Dễ triển khai, ít phụ thuộc DB | Cần thiết kế staging table, index, SQL |
| Audit | Khó audit nếu chỉ xử lý trong memory | Dễ audit vì dữ liệu và kết quả lưu trong DB |
| 5 triệu giao dịch/ngày | Rủi ro OutOfMemory, GC cao, khó scale | Phù hợp hơn nếu DB được tối ưu |

### Đánh giá phương án 1

Ưu điểm:
- Dễ viết code.
- Phù hợp với dữ liệu nhỏ.
- Logic linh hoạt trong Java.

Nhược điểm:
- Với 5 triệu giao dịch/ngày, cần nạp cả Core và Partner vào RAM.
- Dễ gây OutOfMemory.
- GC pressure cao.
- Khó audit lại từng bước.
- Không phù hợp nếu cần lưu lịch sử đối soát.

### Đánh giá phương án 2

Ưu điểm:
- Dữ liệu được lưu vào staging table.
- Có thể dùng index trên `transaction_id`.
- SQL JOIN xử lý tốt dữ liệu lớn.
- Dễ batch theo ngày, chi nhánh, đối tác.
- Dễ lưu kết quả discrepancy để phục vụ audit.

Nhược điểm:
- Cần thiết kế schema.
- Cần tối ưu query, index, partition.
- Phụ thuộc năng lực database.

### Kết luận

Với môi trường production ngân hàng và dữ liệu khoảng 5 triệu giao dịch/ngày, nên chọn phương án 2: đối soát ở tầng database bằng SQL JOIN.

Lý do:
- Khả năng mở rộng tốt hơn.
- Giảm tải RAM cho ứng dụng.
- Dễ audit và lưu vết.
- Phù hợp batch processing hằng ngày.
- Có thể tối ưu bằng index, partition và staging table.
```

---

## 6. Minh chứng log chat Bước 2

````markdown
### Vấn đề lệch múi giờ

`LocalDateTime` chỉ biểu diễn ngày giờ cục bộ, không chứa thông tin múi giờ.

Ví dụ:

- Core Banking ghi `2026-06-25T07:00:00` ở GMT+7.
- Visa ghi `2026-06-25T00:00:00` ở GMT+0.

Hai giá trị này nhìn khác nhau nếu so sánh trực tiếp bằng `LocalDateTime`, nhưng thực tế là cùng một thời điểm.

### Cách xử lý

Không so sánh trực tiếp `LocalDateTime`.

Cần:
1. Gắn đúng múi giờ nguồn cho từng giao dịch.
2. Convert sang UTC bằng `ZonedDateTime`.
3. So sánh bằng `Instant` hoặc `ZonedDateTime` ở UTC.

### Code minh họa

```java
import java.time.Duration;
import java.time.Instant;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;

public class TimeZoneNormalizeExample {

    public static void main(String[] args) {
        LocalDateTime coreLocalTime = LocalDateTime.parse("2026-06-25T07:00:00");
        LocalDateTime partnerLocalTime = LocalDateTime.parse("2026-06-25T00:00:00");

        ZoneId coreZone = ZoneId.of("Asia/Bangkok");
        ZoneId partnerZone = ZoneId.of("UTC");

        ZonedDateTime coreZonedTime = coreLocalTime.atZone(coreZone);
        ZonedDateTime partnerZonedTime = partnerLocalTime.atZone(partnerZone);

        Instant coreInstant = coreZonedTime.toInstant();
        Instant partnerInstant = partnerZonedTime.toInstant();

        long diffMinutes = Math.abs(Duration.between(coreInstant, partnerInstant).toMinutes());

        System.out.println("Core UTC Instant: " + coreInstant);
        System.out.println("Partner UTC Instant: " + partnerInstant);
        System.out.println("Difference minutes: " + diffMinutes);
    }
}
````

### Kết quả logic

```text
Core UTC Instant: 2026-06-25T00:00:00Z
Partner UTC Instant: 2026-06-25T00:00:00Z
Difference minutes: 0
```

### Kết luận

Nên lưu hoặc xử lý thời gian giao dịch bằng `Instant` hoặc `OffsetDateTime`. Nếu nhận dữ liệu dạng `LocalDateTime`, bắt buộc phải biết múi giờ nguồn để chuẩn hóa về UTC trước khi đối soát.

````

---

## 7. Minh chứng log chat Bước 3

```markdown
### Luồng xử lý từng bước

1. Nhận danh sách giao dịch từ Core và Partner.
2. Nếu danh sách null thì chuyển thành danh sách rỗng.
3. Tạo Map theo `id` cho từng nguồn.
4. Duyệt giao dịch Core:
   - Nếu không tìm thấy ở Partner, tạo lỗi `MISSING_IN_PARTNER`.
   - Nếu tìm thấy, so sánh amount, status, transactionTime sau chuẩn hóa UTC.
5. Duyệt giao dịch Partner:
   - Nếu không tìm thấy ở Core, tạo lỗi `MISSING_IN_CORE`.
6. Ghi log số lượng giao dịch đầu vào và số lỗi đối soát.
7. Trả về danh sách lỗi.

### Mã nguồn Java hoàn chỉnh

```java
package com.securebank.reconciliation;

import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.Duration;
import java.time.Instant;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.function.Function;
import java.util.stream.Collectors;

public record Transaction(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime transactionTime,
        ZoneId sourceZone
) {
}
````

```java
package com.securebank.reconciliation;

public enum ReconciliationErrorType {
    MISSING_IN_PARTNER,
    MISSING_IN_CORE,
    AMOUNT_MISMATCH,
    STATUS_MISMATCH,
    TIME_MISMATCH
}
```

```java
package com.securebank.reconciliation;

public record ReconciliationError(
        String transactionId,
        ReconciliationErrorType errorType,
        String detail
) {
}
```

```java
package com.securebank.reconciliation;

import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.time.Duration;
import java.time.Instant;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.function.Function;
import java.util.stream.Collectors;

@Slf4j
@Service
public class ReconciliationService {

    private static final long TIME_TOLERANCE_MINUTES = 5;

    public List<ReconciliationError> reconcile(
            List<Transaction> coreTxns,
            List<Transaction> partnerTxns
    ) {
        List<Transaction> safeCoreTxns = coreTxns == null ? Collections.emptyList() : coreTxns;
        List<Transaction> safePartnerTxns = partnerTxns == null ? Collections.emptyList() : partnerTxns;

        log.info("Start reconciliation. coreCount={}, partnerCount={}",
                safeCoreTxns.size(), safePartnerTxns.size());

        Map<String, Transaction> partnerTxnById = safePartnerTxns.stream()
                .filter(Objects::nonNull)
                .filter(txn -> txn.id() != null && !txn.id().isBlank())
                .collect(Collectors.toMap(
                        Transaction::id,
                        Function.identity(),
                        (existing, duplicate) -> existing
                ));

        Map<String, Transaction> coreTxnById = safeCoreTxns.stream()
                .filter(Objects::nonNull)
                .filter(txn -> txn.id() != null && !txn.id().isBlank())
                .collect(Collectors.toMap(
                        Transaction::id,
                        Function.identity(),
                        (existing, duplicate) -> existing
                ));

        List<ReconciliationError> errors = new ArrayList<>();

        for (Transaction coreTxn : safeCoreTxns) {
            if (coreTxn == null || coreTxn.id() == null || coreTxn.id().isBlank()) {
                log.warn("Skip invalid core transaction: {}", coreTxn);
                continue;
            }

            Transaction partnerTxn = partnerTxnById.get(coreTxn.id());

            if (partnerTxn == null) {
                errors.add(new ReconciliationError(
                        coreTxn.id(),
                        ReconciliationErrorType.MISSING_IN_PARTNER,
                        "Transaction exists in Core but missing in Partner"
                ));
                log.warn("Missing in partner. transactionId={}", coreTxn.id());
                continue;
            }

            compareTransaction(coreTxn, partnerTxn, errors);
        }

        for (Transaction partnerTxn : safePartnerTxns) {
            if (partnerTxn == null || partnerTxn.id() == null || partnerTxn.id().isBlank()) {
                log.warn("Skip invalid partner transaction: {}", partnerTxn);
                continue;
            }

            if (!coreTxnById.containsKey(partnerTxn.id())) {
                errors.add(new ReconciliationError(
                        partnerTxn.id(),
                        ReconciliationErrorType.MISSING_IN_CORE,
                        "Transaction exists in Partner but missing in Core"
                ));
                log.warn("Missing in core. transactionId={}", partnerTxn.id());
            }
        }

        log.info("Finish reconciliation. discrepancyCount={}", errors.size());
        return errors;
    }

    private void compareTransaction(
            Transaction coreTxn,
            Transaction partnerTxn,
            List<ReconciliationError> errors
    ) {
        if (coreTxn.amount() == null || partnerTxn.amount() == null
                || coreTxn.amount().compareTo(partnerTxn.amount()) != 0) {
            errors.add(new ReconciliationError(
                    coreTxn.id(),
                    ReconciliationErrorType.AMOUNT_MISMATCH,
                    "Amount mismatch. coreAmount=" + coreTxn.amount()
                            + ", partnerAmount=" + partnerTxn.amount()
            ));
            log.warn("Amount mismatch. transactionId={}, coreAmount={}, partnerAmount={}",
                    coreTxn.id(), coreTxn.amount(), partnerTxn.amount());
        }

        if (!Objects.equals(coreTxn.status(), partnerTxn.status())) {
            errors.add(new ReconciliationError(
                    coreTxn.id(),
                    ReconciliationErrorType.STATUS_MISMATCH,
                    "Status mismatch. coreStatus=" + coreTxn.status()
                            + ", partnerStatus=" + partnerTxn.status()
            ));
            log.warn("Status mismatch. transactionId={}, coreStatus={}, partnerStatus={}",
                    coreTxn.id(), coreTxn.status(), partnerTxn.status());
        }

        if (isTimeMismatch(coreTxn, partnerTxn)) {
            errors.add(new ReconciliationError(
                    coreTxn.id(),
                    ReconciliationErrorType.TIME_MISMATCH,
                    "Transaction time mismatch after UTC normalization"
            ));
            log.warn("Time mismatch. transactionId={}", coreTxn.id());
        }
    }

    private boolean isTimeMismatch(Transaction coreTxn, Transaction partnerTxn) {
        Instant coreInstant = toUtcInstant(coreTxn);
        Instant partnerInstant = toUtcInstant(partnerTxn);

        if (coreInstant == null || partnerInstant == null) {
            return true;
        }

        long diffMinutes = Math.abs(Duration.between(coreInstant, partnerInstant).toMinutes());
        return diffMinutes > TIME_TOLERANCE_MINUTES;
    }

    private Instant toUtcInstant(Transaction transaction) {
        if (transaction.transactionTime() == null || transaction.sourceZone() == null) {
            log.warn("Missing transaction time or source zone. transactionId={}", transaction.id());
            return null;
        }

        return transaction.transactionTime()
                .atZone(transaction.sourceZone())
                .toInstant();
    }
}
```

### Kết luận

Phiên bản này đáp ứng yêu cầu:

* Ghép theo ID.
* Chuẩn hóa thời gian về UTC bằng `Instant`.
* So sánh amount bằng `BigDecimal.compareTo`.
* So sánh status.
* Phát hiện giao dịch thiếu ở hai nguồn.
* Ghi log audit bằng `@Slf4j`.
* Không làm sập toàn bộ tiến trình khi có giao dịch lỗi.

```
```
