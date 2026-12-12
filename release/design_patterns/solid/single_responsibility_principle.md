# Single Responsibility Principle (SRP)

## Table of Contents

- [Ví dụ](#ví-dụ)
- [Lợi ích](#lợi-ích)
- [Liên quan](#liên-quan)
- [Bổ sung: Góc nhìn Kiến trúc](#bổ-sung-góc-nhìn-kiến-trúc)

**Một lớp chỉ nên có một lý do để thay đổi, tức là nó chỉ nên có một trách nhiệm duy nhất.**

---

## Ví dụ

Cho class `UserManager`:

### Trường hợp sai

```java
public class UserManager {

    // 1. Quản lý thông tin người dùng trong database
    public void saveUserToDatabase(User user){...}

    // 2. Gửi email thông báo
    public void sendWelcomeEmail(User user){...}

    // 3. Ghi log hoạt động
    public void logActivity(String activity){...}

    // 4. Validate thông tin đầu vào
    public boolean validateUser(User user){...}
}
```

Với thiết kế như vầy, `UserManager` có **nhiều lý do để thay đổi**:

-   Sửa cách lưu user &rarr; Sửa `UserManager`.
-   Thay đổi dịch vụ mail &rarr; Sửa `UserManager`.
-   Sửa định dạng log &rarr; Sửa `UserManager`.
-   Sửa quy tắc validate &rarr; Sửa `UserManager`.

### Trường hợp đúng

Bằng cách tạo ra:

-   `UserRepository` loại bỏ `saveUserToDatabase`.
-   `EmailService` loại bỏ `sendWelcomeEmail`.
-   `LoggerService` loại bỏ `logActivity`.
-   `UserValidator` loại bỏ `validateUser`.

```java
public class UserManager {
    private final UserRepository userRepository;
    private final EmailService emailService;
    private final LoggerService loggerService;
    private final UserValidator userValidator;

    // Dependency Injection thông qua constructor
    public UserManager(UserRepository userRepository, 
                       EmailService emailService, 
                       LoggerService loggerService, 
                       UserValidator userValidator) {
        this.userRepository = userRepository;
        this.emailService = emailService;
        this.loggerService = loggerService;
        this.userValidator = userValidator;
    }

    public void registerUser(User user) {...}
}
```

---

## Lợi ích

-   **Dễ bảo trì và thay đổi**: Nếu muốn đổi cách gửi email, chỉ cần sửa lớp EmailService mà không ảnh hưởng đến các lớp khác.
-   **Dễ kiểm thử**: Có thể kiểm thử từng chức năng một cách độc lập.
-   **Dễ tái sử dụng**: Có thể dùng lại lớp EmailService hay LoggerService ở những nơi khác trong ứng dụng.
-   **Code rõ ràng, dễ hiểu**: Mỗi lớp có một mục đích duy nhất, giúp lập trình viên mới dễ dàng nắm bắt luồng hoạt động của chương trình.

---

## Liên quan

[Builder Pattern](../creational/builder.md) là ví dụ điển hình của **Single Responsibility** ở tầng tạo đối tượng: nó tách trách nhiệm "biết cách lắp ghép các bước" (Builder/Director) ra khỏi chính đối tượng kết quả (Product).

---

## Bổ sung: Góc nhìn Kiến trúc

Nguyên tắc Đơn trách nhiệm, viết tắt là SRP, là một trong năm nguyên tắc SOLID nhưng lại có lẽ là nguyên tắc bị hiểu nhầm nhiều nhất. Lý do chính nằm ở cái tên của nó, bởi vì cái tên ấy dễ khiến người lập trình nghe xong và vội vàng kết luận rằng mỗi mô-đun chỉ nên làm đúng một việc. Cần phải nói rõ rằng đúng là có một nguyên tắc như vậy tồn tại, đó là nguyên tắc mỗi hàm chỉ nên thực hiện một và chỉ một nhiệm vụ duy nhất. Chúng ta áp dụng nguyên tắc này khi tách một hàm lớn thành nhiều hàm nhỏ hơn, tức là áp dụng ở những tầng thấp nhất của mã nguồn. Tuy nhiên, đó không phải là một trong các nguyên tắc SOLID, và đó cũng không phải là SRP.

Vậy SRP thực sự nói về điều gì. Động lực để nguyên tắc này tồn tại xuất phát từ nhu cầu giải quyết những rủi ro do sự thay đổi mã nguồn ngoài ý muốn, khi một lớp hay một mô-đun phải gánh vác quá nhiều trách nhiệm khác nhau cùng lúc. Khi một lớp phục vụ nhiều bên liên quan, gọi là các actor, với những mục tiêu và quy trình nghiệp vụ độc lập nhau, thì những chỉnh sửa mã lệnh nhằm đáp ứng yêu cầu của một bên có thể vô tình làm hỏng những tính năng đang hoạt động tốt của bên khác. Điều này cũng dễ dẫn đến sự lặp lại vô tình và những xung đột khi gộp mã từ nhiều nguồn khác nhau. Chính vì thế, nguyên tắc này khẳng định rằng mỗi mô-đun phần mềm chỉ nên có một và chỉ một lý do duy nhất để thay đổi, tương ứng với việc nó chỉ chịu trách nhiệm trước một actor duy nhất mà thôi.

Về cách ứng dụng, SRP được áp dụng rộng rãi từ cấp độ lớp và cấp độ hàm bằng cách tách những phương thức phục vụ các actor khác nhau ra thành những cấu trúc riêng biệt. Khi bước lên cấp độ thành phần, nguyên tắc này biến đổi thành Nguyên tắc Đóng chung, viết tắt là CCP, nhằm nhóm những lớp thay đổi vì cùng một lý do vào chung một thành phần. Còn ở cấp độ kiến trúc, SRP định hình nên các trục thay đổi để xác định vị trí đặt những ranh giới kiến trúc, qua đó ngăn cách giữa các miền nghiệp vụ với nhau.

Cuối cùng, cần nhận thức rõ những đánh đổi đi kèm. Việc tuân thủ SRP một cách khắt khe sẽ dẫn đến sự gia tăng số lượng các lớp, các giao diện và các mô-đun nhỏ trong toàn hệ thống. Sự phân tán mã nguồn này đòi hỏi các kỹ sư phải xây dựng những cơ chế phối hợp, quản lý sự phụ thuộc và tổ chức mã phức tạp hơn, để tránh việc hệ thống trở nên manh mún hoặc gây khó khăn cho việc theo dõi luồng thực thi tổng thể.

---
[← Back to README](README.md)
