# BÀI 2: Prompt gỡ lỗi từ Stack Trace

## 1. Nội dung Prompt gỡ lỗi

````text
Bạn là Java Debugger chuyên nghiệp.

Hãy phân tích lỗi runtime dưới đây, giải thích ý nghĩa Stack Trace, chỉ ra Root Cause và sửa mã nguồn an toàn.

Bối cảnh:
SecureBank đang lưu giao dịch vào bảng transactions. Khi chạy thử, hệ thống bị lỗi DataIntegrityViolationException do vi phạm ràng buộc khóa ngoại.

Mã nguồn gây lỗi:

```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // Lỗi logic: Không kiểm tra xem userId có tồn tại trong bảng Users hay không
        // Dẫn đến lỗi vi phạm khóa ngoại dưới CSDL

        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        PreparedStatement ps = connection.prepareStatement(sql);
        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);
        ps.executeUpdate();
    }
}
````

Stack Trace thực tế:

```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"; SQL statement:
INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214]
at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
at TransactionRepository.saveTransaction(TransactionRepository.java:13)
at Main.main(Main.java:10)
```

Yêu cầu:

1. Giải nghĩa lỗi trong Stack Trace.
2. Chỉ ra Root Cause.
3. Tối ưu lại hàm `saveTransaction`.
4. Trước khi insert, kiểm tra `userId` có tồn tại trong bảng `users` hay không.
5. Nếu không tồn tại, ném `UserNotFoundException`.
6. Không để database tự ném lỗi foreign key làm sập hệ thống.
7. Sử dụng `PreparedStatement`.
8. Dùng try-with-resources để đóng tài nguyên.
9. Xuất mã Java hoàn chỉnh gồm:

   * `UserNotFoundException`
   * `TransactionRepository` đã sửa.

````

---

## 2. Minh chứng log phản hồi AI

```text
Phân tích Stack Trace:

Lỗi chính là:

org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:
Referential integrity constraint violation

Điều này có nghĩa là câu lệnh INSERT vào bảng transactions đang dùng user_id = 99, nhưng trong bảng users không có bản ghi nào có id = 99.

Thông báo:

PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)

cho biết cột transactions.user_id là khóa ngoại tham chiếu đến users.id. Giá trị 99 không tồn tại trong bảng users nên database từ chối insert.

Vị trí lỗi:

TransactionRepository.saveTransaction(TransactionRepository.java:13)

là dòng gọi:

ps.executeUpdate();

Root Cause:

Hàm saveTransaction insert trực tiếp transaction mà không kiểm tra userId có tồn tại trong bảng users hay không. Do đó khi userId không hợp lệ, database ném lỗi foreign key constraint violation.

Cách sửa:

- Kiểm tra userId trước khi insert.
- Nếu userId không tồn tại, ném UserNotFoundException.
- Nếu userId tồn tại, mới thực hiện insert.
- Dùng PreparedStatement để tránh SQL Injection.
- Dùng try-with-resources để tự động đóng PreparedStatement và ResultSet.

Mã nguồn đã sửa:

```java
public class UserNotFoundException extends RuntimeException {

    public UserNotFoundException(Long userId) {
        super("User not found with id: " + userId);
    }
}
````

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class TransactionRepository {

    private final Connection connection;

    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    public void saveTransaction(String transactionId, Long userId, double amount) throws SQLException {
        if (transactionId == null || transactionId.isBlank()) {
            throw new IllegalArgumentException("transactionId must not be blank");
        }

        if (userId == null) {
            throw new IllegalArgumentException("userId must not be null");
        }

        if (!userExists(userId)) {
            throw new UserNotFoundException(userId);
        }

        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);
            ps.executeUpdate();
        }
    }

    private boolean userExists(Long userId) throws SQLException {
        String sql = "SELECT 1 FROM users WHERE id = ?";

        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setLong(1, userId);

            try (ResultSet rs = ps.executeQuery()) {
                return rs.next();
            }
        }
    }
}
```

Kết luận:

Lỗi không nằm ở cú pháp SQL mà nằm ở logic nghiệp vụ. Hệ thống cố gắng lưu giao dịch cho một user không tồn tại. Cách sửa đúng là validate userId ở tầng repository hoặc service trước khi insert, rồi ném exception rõ nghĩa như UserNotFoundException.

```
```
