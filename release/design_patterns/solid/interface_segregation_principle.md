# Interface Segregation Principle (ISP)

## Table of Contents

- [Ví dụ](#ví-dụ)
- [Lợi ích](#lợi-ích)
- [Bổ sung: Góc nhìn Kiến trúc](#bổ-sung-góc-nhìn-kiến-trúc)

**Client không nên bị buộc phải phụ thuộc vào các interface mà nó không sử dụng.**

---

## Ví dụ

### Trường hợp sai

```java
public interface Worker {
    void work();
    void eat();
    void sleep();
}

public class HumanWorker implements Worker {
    public void work() {}
    public void eat() {}
    public void sleep() {}
}

public class RobotWorker implements Worker {
    public void work() {}
    public void eat() {} // không dùng
    public void sleep() {} // không dùng
}
```

### Trường hợp đúng

```java
public interface Workable { void work(); }
public interface Feedable { void eat(); }
public interface Sleepable { void sleep(); }

public class HumanWorker implements Workable, Feedable, Sleepable {
    public void work() {}
    public void eat() {}
    public void sleep() {}
}

public class RobotWorker implements Workable {
    public void work() {}
}
```

Ban đầu `Worker` định nghĩa `work()`, `eat()`, `sleep()`, và `HumanWorker` và `RobotWorker` triển khai. Nhưng `RobotWorker` lại không hề `eat()` hay `sleep()` dẫn đến việc thừa method không dùng tới (phụ thuộc không sử dụng).

Bằng cách tách từng action thành các interface, giờ đây `RobotWorker` chỉ cần implement action interface cụ thể, do đó không còn bị thừa các method (không phụ thuộc không sử dụng).

---

## Lợi ích

-   Tăng tính gắn kết.
-   Giảm phụ thuộc không cần thiết.
-   Dễ bảo trì và mở rộng.

---

## Bổ sung: Góc nhìn Kiến trúc

Nguyên tắc Phân tách Giao diện, viết tắt là ISP, được đưa ra nhằm giải quyết tác hại của những giao diện béo, tức là những giao diện chứa quá nhiều phương thức phục vụ cho nhiều mục đích khác nhau. Hãy hình dung một lớp có tên là OPSALL được viết bằng một ngôn ngữ như Java với 3 phương thước op1 op2 op3. Trong trường hợp lớp người dùng chỉ dùng op1 sẽ vô tình phụ thuộc vào cả hai phương thức op2 và op3, cho dù nó không hề gọi đến chúng. Sự phụ thuộc này có nghĩa là bất kỳ thay đổi nào trong mã nguồn của phương thức op2 thuộc lớp OPSALL cũng sẽ buộc lớp người dùng phải biên dịch lại và triển khai lại, cho dù thực tế không có gì liên quan đến nó bị thay đổi cả. Vấn đề này có thể được giải quyết bằng cách phân tách các thao tác vào những giao diện riêng biệt, thì mã nguồn của lớp người dùng sẽ chỉ phụ thuộc vào OPS1 và phương thức op1, mà không phụ thuộc vào lớp OPSALL. Nhờ vậy, OPSALL chỉ cón op2 và op3, một thay đổi trong lớp OPSALL sẽ không khiến lớp người dùng phải biên dịch lại và triển khai lại nữa.

Về động lực tồn tại, ISP giải quyết tình trạng khi một giao diện chứa những phương thức mà một lớp người dùng không hề sử dụng, thì bất kỳ sự thay đổi nào đối với các phương thức không liên quan đó vẫn buộc lớp người dùng phải biên dịch lại, đóng gói lại và triển khai lại, tạo ra một sự phụ thuộc rác vô ích. Về cách ứng dụng, ISP chỉ dẫn các nhà thiết kế chia nhỏ những giao diện lớn thành nhiều giao diện mỏng và chuyên biệt, chỉ chứa các phương thức mà từng nhóm người dùng cụ thể thực sự cần đến. Khi xét ở cấp độ thành phần, ISP tương ứng với Nguyên tắc Phụ thuộc chung, viết tắt là CRP, khuyên rằng hệ thống không nên phụ thuộc vào những thành phần chứa các lớp mà hệ thống đó không có nhu cầu sử dụng.

Về những đánh đổi, việc chia nhỏ giao diện sẽ dẫn đến sự bùng nổ số lượng các giao diện và các file nguồn trong dự án. Điều này làm tăng chi phí quản lý mã nguồn và khiến cho biểu đồ phụ thuộc của hệ thống có thêm nhiều mắt xích giao diện cần phải duy trì.

---
[← Back to README](README.md)
