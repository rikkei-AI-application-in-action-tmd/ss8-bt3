# BÀI 3: Thực hành Refactor Clean Code - Refinement Process

## 1. Phân tích vi phạm Clean Code
Đoạn mã gốc vi phạm một số nguyên tắc Clean Code:
- **Arrow Anti-Pattern (Lồng ghép if quá sâu)**: Có đến 6 cấp bậc `if-else` lồng nhau, khiến mã rất khó đọc, bảo trì và dễ xảy ra lỗi logic (cognitive complexity cao).
- **Thiếu kiểm tra Guard Clauses**: Code không ngăn chặn sớm các lỗi NullPointerException từ bên trong (mặc dù có check `a != null`, nhưng cấu trúc lại làm code đi sâu vào trong).
- **Tên biến tối nghĩa**: Đặt tên biến là `list`, `a` không mang tính mô tả.
- **Trùng lặp code (DRY - Don't Repeat Yourself)**: Phép toán `total += a.getBalance()` bị lặp lại ở 2 nhánh của `activeOnly`.
- **Thiếu Logging**: Khi tính toán tài chính, thiếu log làm quá trình debug trở nên khó khăn.

## 2. Chi tiết 3 lượt Prompt cải tiến
**Lượt Prompt 1 (Robustness & Clean Code):**
```text
Đóng vai trò là Senior Java Developer. Hãy refactor đoạn code sau bằng kỹ thuật "Return Early" hoặc "Guard Clauses" để loại bỏ cấu trúc if-else lồng nhau sâu (Arrow Anti-Pattern). Đồng thời, hãy đổi tên các biến (ví dụ: a, list) thành những cái tên rõ nghĩa theo đúng quy ước Clean Code.

[Đính kèm mã nguồn gốc của class LedgerBalanceCalculator]
```

**Lượt Prompt 2 (Maintainability & OOP):**
```text
Tốt hơn nhiều rồi. Tiếp theo, hãy tối ưu hóa thuật toán trên bằng cách sử dụng Java 17 Stream API để viết ngắn gọn và dễ đọc hơn nữa. Ngoài ra, hãy bổ sung chú thích `@Transactional(readOnly = true)` trên class, giả sử class này hoạt động trong môi trường Spring Boot.
```

**Lượt Prompt 3 (Logging & Context Tuning):**
```text
Rất tốt. Cuối cùng, hãy tích hợp thư viện Lombok bằng cách thêm `@Slf4j` vào class này. Bổ sung logic để log thông tin số lượng tài khoản đã được duyệt qua và tổng số tiền tính được ở cấp độ `log.info` trước khi return kết quả. Hãy xuất ra phiên bản mã nguồn cuối cùng hoàn chỉnh.
```

## 3. Minh chứng chạy thực tế (AI Output - Vòng 3)
```text
Dưới đây là phiên bản mã nguồn hoàn chỉnh của `LedgerBalanceCalculator` sau 3 vòng cải tiến, áp dụng Java 17 Stream API, Guard Clauses, Spring `@Transactional`, và Lombok `@Slf4j`.

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Slf4j
@Transactional(readOnly = true)
public class LedgerBalanceCalculator {

    public double calculateTotalBalance(List<Account> accounts, String targetBranch, boolean activeOnly) {
        // Guard clause: Kiểm tra đầu vào hợp lệ
        if (accounts == null || accounts.isEmpty()) {
            log.warn("Danh sách tài khoản truyền vào bị rỗng hoặc null.");
            return 0.0;
        }

        log.info("Bắt đầu tính toán số dư cho chi nhánh: '{}' với điều kiện activeOnly: {}", targetBranch, activeOnly);

        // Sử dụng Java 17 Stream API để lọc và tính tổng
        List<Account> filteredAccounts = accounts.stream()
                .filter(account -> account != null)
                .filter(account -> targetBranch.equals(account.getBranch()))
                .filter(account -> account.getBalance() > 0)
                .filter(account -> !activeOnly || "ACTIVE".equals(account.getStatus()))
                .toList();

        double totalBalance = filteredAccounts.stream()
                .mapToDouble(Account::getBalance)
                .sum();

        // Ghi log kết quả cuối cùng
        log.info("Đã duyệt qua {} tài khoản hợp lệ. Tổng số dư tính được: {}", filteredAccounts.size(), totalBalance);

        return totalBalance;
    }
}
```

### Điểm nổi bật của phiên bản này:
1. **Stream API & Clean Code**: Dễ dàng đọc hiểu chuỗi logic (pipeline) thông qua các hàm `filter`. Mỗi điều kiện được tách biệt độc lập thay vì lồng nhau.
2. **Loại bỏ lặp mã**: Logic tính `total += account.getBalance()` và xét điều kiện `activeOnly` đã được gộp một cách thông minh bằng điều kiện `!activeOnly || "ACTIVE".equals(account.getStatus())`.
3. **Khả năng quan sát (Observability)**: `@Slf4j` ghi log đầu vào, số lượng tài khoản thỏa mãn điều kiện và tổng số tiền trả về, rất hữu ích khi truy vết trên hệ thống Production.
4. **Hiệu năng & An toàn**: Sử dụng `@Transactional(readOnly = true)` tối ưu cho các thao tác đọc dữ liệu trong Spring Boot, giúp cải thiện tốc độ và giảm khóa kết nối.
```
