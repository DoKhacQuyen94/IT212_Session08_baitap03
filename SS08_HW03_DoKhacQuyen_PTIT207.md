# SS08_HW03_DoKhacQuyen_PTIT207

## BÀI 3: Thực hành Refactor Clean Code - Refinement Process (100 điểm)

---

## 1. Phân tích các điểm vi phạm Clean Code của đoạn mã thô ban đầu

Đoạn mã ban đầu có nhiều vấn đề rõ ràng về Clean Code và khả năng bảo trì:

1. Cấu trúc điều kiện lồng nhau sâu
   - Có nhiều lớp `if` lồng nhau khiến code khó đọc và khó bảo trì.
   - Việc theo dõi logic trở nên khó khăn, đặc biệt khi cần mở rộng thêm điều kiện mới.

2. Tên biến không mang nghĩa
   - Biến `list`, `a`, `branch`, `activeOnly` chưa đủ rõ về mục đích sử dụng.
   - Các tên như `calc` cũng quá chung chung và không diễn tả chức năng cụ thể.

3. Không có xử lý lỗi và logging
   - Không ghi log khi gặp dữ liệu null, dữ liệu không hợp lệ hoặc lỗi số học.
   - Điều này khiến việc debug và giám sát hệ thống trở nên khó khăn.

4. Logic kiểm tra bị lặp lại
   - Các điều kiện kiểm tra `balance > 0` và `status` được lặp ở nhiều nhánh khác nhau.
   - Khi cần sửa logic, lập trình viên dễ mắc lỗi do lặp lại.

5. Không tuân thủ nguyên tắc single responsibility
   - Hàm làm quá nhiều việc: kiểm tra dữ liệu, lọc tài khoản và tính tổng.
   - Nếu về sau cần thêm điều kiện lọc hoặc logic thống kê, hàm sẽ trở nên khó mở rộng.

6. Thiếu tính rõ ràng về dữ liệu đầu vào và đầu ra
   - Không có validation rõ ràng cho `branch`, `activeOnly` hoặc danh sách tài khoản.
   - Code khó đọc khi người khác phải hiểu ý nghĩa của từng điều kiện.

---

## 2. Chuỗi 3 lượt Prompt cải tiến đầu ra nâng cao (Refinement Chain)

### Vòng 1 - Robustness & Clean Code

````text
Hãy refactor đoạn code Java sau theo nguyên tắc Clean Code và Robustness.

Yêu cầu:
1. Loại bỏ cấu trúc if-else lồng nhau sâu bằng kỹ thuật Return Early hoặc Guard Clauses.
2. Đổi tên biến và phương thức thành tên rõ nghĩa, dễ hiểu.
3. Giữ nguyên mục đích nghiệp vụ: tính tổng số dư tài khoản của một chi nhánh.
4. Không dùng cấu trúc lồng nhau quá sâu.
5. Trả về mã Java sạch, dễ đọc và có thể dùng ngay.

Mã nguồn ban đầu:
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

### Vòng 2 - Maintainability & OOP

```text
Tiếp tục refactor đoạn code ở vòng 1 theo hướng Maintainability và OOP tốt hơn.

Yêu cầu:
1. Tối ưu hóa thuật toán bằng cách sử dụng Java 17 Stream API.
2. Viết code ngắn gọn nhưng vẫn dễ hiểu.
3. Tách logic lọc và tính tổng thành các bước rõ ràng.
4. Nếu class này chạy trong môi trường Spring Boot, hãy thêm chú thích @Transactional(readOnly = true).
5. Trả về mã nguồn Java 17 hoàn chỉnh, đúng phong cách production-ready.
````

### Vòng 3 - Logging & Context Tuning

```text
Hãy tiếp tục cải tiến mã nguồn từ vòng 2 theo hướng Logging và Context Tuning.

Yêu cầu:
1. Tích hợp Lombok @Slf4j để ghi log thông tin.
2. Log số lượng tài khoản được duyệt qua và tổng tiền tính được ở mức log.info.
3. Nếu có dữ liệu đầu vào không hợp lệ, log cảnh báo bằng log.warn.
4. Giữ code vẫn dễ đọc và phù hợp môi trường doanh nghiệp.
5. Trả về mã Java hoàn chỉnh, có import đầy đủ và có thể dùng ngay.
```

---

## 3. Minh chứng chạy thực tế (mẫu log phản hồi AI ở lượt chat cuối cùng)

````text
[AI Response Log]

Đây là phiên bản refactored theo Clean Code, Stream API, và logging với Lombok.

```java
import java.util.List;

import lombok.extern.slf4j.Slf4j;

import org.springframework.transaction.annotation.Transactional;

@Slf4j
public class LedgerBalanceCalculator {

    @Transactional(readOnly = true)
    public double calculateTotalBalance(List<Account> accounts, String branch, boolean activeOnly) {
        if (accounts == null || accounts.isEmpty()) {
            log.warn("No accounts provided for branch: {}", branch);
            return 0.0;
        }

        if (branch == null || branch.isBlank()) {
            log.warn("Branch name is blank. Returning zero balance.");
            return 0.0;
        }

        long processedAccounts = accounts.stream()
                .filter(account -> account != null)
                .filter(account -> branch.equals(account.getBranch()))
                .filter(account -> !activeOnly || "ACTIVE".equals(account.getStatus()))
                .filter(account -> account.getBalance() > 0)
                .count();

        double totalBalance = accounts.stream()
                .filter(account -> account != null)
                .filter(account -> branch.equals(account.getBranch()))
                .filter(account -> !activeOnly || "ACTIVE".equals(account.getStatus()))
                .filter(account -> account.getBalance() > 0)
                .mapToDouble(Account::getBalance)
                .sum();

        log.info("Processed {} accounts for branch {}. Total balance: {}", processedAccounts, branch, totalBalance);
        return totalBalance;
    }
}
````

Giải thích ngắn:

- Code đã loại bỏ cấu trúc `if` lồng nhau sâu.
- Tên phương thức và biến đã rõ nghĩa hơn.
- Sử dụng Stream API để làm cho logic ngắn gọn và dễ đọc.
- Thêm logging để thuận tiện cho giám sát và debug.

```

---

## 4. Kết luận

Chuỗi prompt này giúp AI thực hiện refactor theo đúng các mức độ cải tiến:
- Vòng 1: Clean Code và robustness.
- Vòng 2: Maintainability và OOP với Stream API.
- Vòng 3: Logging và context tuning cho môi trường production.
```
