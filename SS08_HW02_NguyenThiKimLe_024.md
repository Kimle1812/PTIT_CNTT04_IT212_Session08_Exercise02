## **Nội dung Prompt gỡ lỗi do bạn thiết kế**

Bạn hãy đóng vai trò là một Java Debugger chuyên nghiệp.

Tôi cung cấp toàn bộ mã nguồn gây lỗi và Stack Trace thực tế dưới đây:

\[Mã nguồn gây lỗi\]

import java.sql.Connection;

import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {

        // Lỗi logic: Không kiểm tra xem userId có tồn tại trong bảng Users hay không

        // Dẫn đến lỗi vi phạm khóa ngoại (Foreign Key Constraint Violation) dưới CSDL

        String sql \= "INSERT INTO transactions (id, user\_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps \= connection.prepareStatement(sql);

        ps.setString(1, transactionId);

        ps.setLong(2, userId);

        ps.setDouble(3, amount);

        ps.executeUpdate();

    }

}

\[Stack Trace lỗi\]

org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: 

"CONSTRAINT\_FOREIGN\_KEY\_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER\_ID) REFERENCES PUBLIC.USERS(ID) (99)";

SQL statement: INSERT INTO transactions (id, user\_id, amount) VALUES (?, ?, ?) \[23506-214\]

    at TransactionRepository.saveTransaction(TransactionRepository.java:13)

    at Main.main(Main.java:10)

\[Yêu cầu\]

\- Giải nghĩa thông báo lỗi và chỉ ra nguyên nhân gốc rễ (Root Cause).

\- Tối ưu lại hàm saveTransaction: bổ sung logic kiểm tra xem userId có tồn tại trong bảng Users hay không trước khi Insert.

\- Nếu userId không tồn tại, ném ngoại lệ tùy chỉnh UserNotFoundException thay vì để CSDL ném lỗi sập hệ thống.

\- Trình bày mã nguồn Java đã sửa đổi an toàn.

## **Minh chứng chạy thực tế (log phản hồi AI)**

### **Giải nghĩa nguyên nhân lỗi**

Thông báo lỗi `JdbcSQLIntegrityConstraintViolationException` cho biết có **vi phạm ràng buộc khóa ngoại**: bảng `transactions` có cột `user_id` tham chiếu đến bảng `users(id)`.

Trong trường hợp này, giá trị `userId = 99` không tồn tại trong bảng `users`, dẫn đến lỗi khi thực hiện `INSERT`.

👉 **Root Cause**: Hàm `saveTransaction` không kiểm tra sự tồn tại của `userId` trước khi ghi dữ liệu, để mặc cho CSDL ném lỗi.

### **Mã nguồn Java đã sửa đổi an toàn**

java

import java.sql.Connection;

import java.sql.PreparedStatement;

import java.sql.ResultSet;

import java.sql.SQLException;

// Ngoại lệ tùy chỉnh

class UserNotFoundException extends Exception {

    public UserNotFoundException(Long userId) {

        super("User with ID " \+ userId \+ " not found in database");

    }

}

public class TransactionRepository {

    private final Connection connection;

    public TransactionRepository(Connection connection) {

        this.connection \= connection;

    }

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {

        if (\!userExists(userId)) {

            throw new UserNotFoundException(userId);

        }

        String sql \= "INSERT INTO transactions (id, user\_id, amount) VALUES (?, ?, ?)";

        try (PreparedStatement ps \= connection.prepareStatement(sql)) {

            ps.setString(1, transactionId);

            ps.setLong(2, userId);

            ps.setDouble(3, amount);

            ps.executeUpdate();

        } catch (SQLException e) {

            throw new Exception("Failed to save transaction: " \+ e.getMessage(), e);

        }

    }

    private boolean userExists(Long userId) throws SQLException {

        String checkSql \= "SELECT COUNT(\*) FROM users WHERE id \= ?";

        try (PreparedStatement ps \= connection.prepareStatement(checkSql)) {

            ps.setLong(1, userId);

            try (ResultSet rs \= ps.executeQuery()) {

                if (rs.next()) {

                    return rs.getInt(1) \> 0;

                }

            }

        }

        return false;

    }

}

