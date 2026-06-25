# BÀI 3: Refactor Clean Code - Refinement Process

## 1. Phân tích lỗi Clean Code trong mã ban đầu

Đoạn code ban đầu vi phạm các điểm sau:

* Tên hàm `calc` không rõ nghĩa.
* Tên biến `list`, `a` quá ngắn, khó hiểu.
* Quá nhiều `if` lồng nhau, làm tăng độ phức tạp đọc hiểu.
* Không xử lý rõ trường hợp `list == null`.
* Dùng `String` literal `"ACTIVE"` trực tiếp.
* Không ghi log khi xử lý dữ liệu.
* Dùng `double` cho tiền tệ, dễ sai số; nên cân nhắc `BigDecimal` trong thực tế.
* Logic lọc tài khoản và cộng tổng bị trộn trong một khối lệnh.

---

## 2. Refinement Chain gồm 3 vòng Prompt

### Vòng 1: Robustness & Clean Code

````text id="n6c1gm"
Bạn là Senior Java Developer.

Hãy refactor class LedgerBalanceCalculator theo chuẩn Clean Code.

Mục tiêu:
- Loại bỏ if-else lồng nhau sâu bằng Guard Clauses hoặc Return Early.
- Đổi tên biến rõ nghĩa.
- Đổi tên method `calc` thành tên có ý nghĩa hơn.
- Giữ nguyên logic nghiệp vụ:
  - Chỉ tính tài khoản thuộc đúng branch.
  - Nếu activeOnly = true thì chỉ tính tài khoản ACTIVE.
  - Chỉ cộng balance > 0.
- Không dùng Stream API ở vòng này.
- Xuất code Java rõ ràng, dễ đọc.

Mã nguồn cần refactor:

```java
import java.util.List;

public class LedgerBalanceCalculator {

    public double calc(List<Account> list, String branch, boolean activeOnly) {
        double total = 0;
        if (list != null) {
            for (Account a : list) {
                if (a != null) {
                    if (a.getBranch().equals(branch)) {
                        if (activeOnly) {
                            if (a.getStatus().equals("ACTIVE")) {
                                if (a.getBalance() > 0) {
                                    total += a.getBalance();
                                }
                            }
                        } else {
                            if (a.getBalance() > 0) {
                                total += a.getBalance();
                            }
                        }
                    }
                }
            }
        }
        return total;
    }
}
````

````

### Vòng 2: Maintainability & OOP

```text id="awvgcf"
Tiếp tục cải tiến code ở vòng 1.

Yêu cầu:
- Tối ưu bằng Java 17 Stream API.
- Tách điều kiện lọc thành các private method dễ đọc.
- Bổ sung annotation `@Transactional(readOnly = true)` vì class chạy trong Spring Boot.
- Có thể bổ sung `@Service` nếu phù hợp.
- Giữ nguyên logic nghiệp vụ.
- Xuất code Java hoàn chỉnh.
````

### Vòng 3: Logging & Context Tuning

```text id="wvs2ep"
Tiếp tục cải tiến code ở vòng 2.

Yêu cầu:
- Tích hợp Lombok `@Slf4j`.
- Log `info` số lượng tài khoản đầu vào được duyệt qua.
- Log `info` tổng số dư tính được.
- Vẫn dùng Java 17 Stream API.
- Vẫn giữ `@Transactional(readOnly = true)`.
- Code phải production-ready, ngắn gọn, dễ bảo trì.
- Xuất mã nguồn Java hoàn chỉnh cuối cùng cho class LedgerBalanceCalculator.
```

---

## 3. Minh chứng log phản hồi AI lượt cuối

````text
Dưới đây là phiên bản cuối cùng đã được tối ưu theo hướng production-ready.

Các cải tiến chính:
- Dùng Java 17 Stream API để giảm if-else lồng nhau.
- Tách điều kiện lọc thành private method.
- Dùng @Service cho Spring Boot.
- Dùng @Transactional(readOnly = true) cho tác vụ chỉ đọc.
- Dùng Lombok @Slf4j để ghi log.
- Log số lượng tài khoản đầu vào và tổng số dư tính được.

```java
package com.securebank.ledger;

import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Collections;
import java.util.List;
import java.util.Objects;

@Slf4j
@Service
public class LedgerBalanceCalculator {

    private static final String ACTIVE_STATUS = "ACTIVE";

    @Transactional(readOnly = true)
    public double calculateTotalBalance(
            List<Account> accounts,
            String branch,
            boolean activeOnly
    ) {
        List<Account> safeAccounts = accounts == null
                ? Collections.emptyList()
                : accounts;

        log.info("Calculating ledger balance. accountCount={}, branch={}, activeOnly={}",
                safeAccounts.size(), branch, activeOnly);

        double totalBalance = safeAccounts.stream()
                .filter(Objects::nonNull)
                .filter(account -> belongsToBranch(account, branch))
                .filter(account -> isEligibleByStatus(account, activeOnly))
                .filter(this::hasPositiveBalance)
                .mapToDouble(Account::getBalance)
                .sum();

        log.info("Ledger balance calculated. branch={}, activeOnly={}, totalBalance={}",
                branch, activeOnly, totalBalance);

        return totalBalance;
    }

    private boolean belongsToBranch(Account account, String branch) {
        return Objects.equals(account.getBranch(), branch);
    }

    private boolean isEligibleByStatus(Account account, boolean activeOnly) {
        return !activeOnly || ACTIVE_STATUS.equals(account.getStatus());
    }

    private boolean hasPositiveBalance(Account account) {
        return account.getBalance() > 0;
    }
}
````

Kết luận:
Code sau refactor ngắn gọn hơn, giảm độ phức tạp, dễ test, dễ bảo trì và phù hợp hơn với môi trường Spring Boot production.

```
```
