# Quy Tắc Demeter (Law of Demeter)

## Table of Contents

- [1. Bối cảnh và Động lực](#1-bối-cảnh-và-động-lực)
- [2. Định nghĩa và Nguồn gốc](#2-định-nghĩa-và-nguồn-gốc)
- [3. Cách Áp dụng](#3-cách-áp-dụng)
- [4. Đánh đổi và Giới hạn](#4-đánh-đổi-và-giới-hạn)
- [5. Liên quan](#5-liên-quan)

---

## 1. Bối cảnh và Động lực

Trong lập trình hướng đối tượng, một lớp được thiết kế tốt phải che giấu cấu trúc dữ liệu bên trong và chỉ để lộ ra một giao diện hẹp vừa đủ dùng. Thế nhưng khi các đối tượng được lồng vào nhau qua nhiều tầng, lập trình viên rất dễ viết ra những chuỗi truy xuất dài như `a.getB().getC().doSomething()`. Chuỗi gọi này vẫn chạy đúng, nhưng để viết được nó, mã nguồn bên ngoài buộc phải biết chính xác `A` đang giữ `B` theo cách nào và `B` lại giữ `C` ra sao.

Hệ quả là lớp gọi bị gắn chặt vào cấu trúc nội bộ của cả một chuỗi lớp khác. Mỗi lần ai đó thay đổi cách lưu trữ bên trong `B` hay `C`, chẳng hạn đổi từ danh sách sang map hoặc bọc thêm một lớp trung gian, toàn bộ những đoạn mã từng đi xuyên qua chuỗi ấy đều có nguy cơ hỏng, dù bản thân lớp gọi không hề thay đổi nghiệp vụ. Chính kiểu **Tight Coupling** ngầm này là động lực để Quy tắc Demeter ra đời: giới hạn lượng kiến thức mà một đối tượng được phép có về cấu trúc của những đối tượng khác.

---

## 2. Định nghĩa và Nguồn gốc

**Law of Demeter (LoD)**, còn được gọi là **Principle of Least Knowledge**, phát biểu rằng một phương thức chỉ nên gửi thông điệp tới bốn nhóm đối tượng: chính bản thân nó, các đối tượng được truyền vào làm tham số, các đối tượng là thuộc tính trực tiếp của lớp, và các đối tượng do chính nó tạo ra. Nói cách khác, một phương thức không được phép nhờ một đối tượng quen biết để lấy về một đối tượng xa lạ rồi tiếp tục gọi hàm trên đối tượng xa lạ đó.

Bốn nhóm đối tượng được phép nhận thông điệp từ một phương thức:

| Đối tượng được phép nhận thông điệp | Ví dụ |
| :--- | :--- |
| Chính bản thân phương thức | `this.validate()` |
| Tham số của phương thức | `customer.getName()` |
| Thuộc tính trực tiếp của lớp | `this.repository.save(order)` |
| Đối tượng do chính nó khởi tạo | `new Receipt(order).print()` |

Tên gọi bắt nguồn từ thần thoại Hy Lạp: nữ thần Demeter sản sinh ra ngũ cốc cho cả thế giới nhưng không cần biết người ta dùng số ngũ cốc ấy để làm gì, cho gia súc ăn hay nướng bánh mì. Bà chỉ chịu trách nhiệm phần việc của mình và được tách khỏi phần còn lại của thế giới. Tinh thần ấy chính là điều quy tắc muốn áp vào mã nguồn: một đối tượng chỉ nên biết vừa đủ về những đối tượng lân cận.

---

## 3. Cách Áp dụng

Đoạn mã dưới đây vi phạm quy tắc vì `OrderPrinter` phải đi xuyên qua `Customer` và `Address` chỉ để đọc một trường dữ liệu.

```java
public class OrderPrinter {

    public String shippingLabel(Order order) {
        // Đi qua ba tầng truy xuất để lấy thành phố giao hàng
        return order.getCustomer().getAddress().getCity();
    }
}
```

Cách xử lý đúng là chuyển câu hỏi về nơi thực sự nắm giữ dữ liệu, để mỗi lớp chỉ trả lời về trạng thái của chính nó và tự quyết định cách đi tiếp.

```java
public class Order {

    private final Customer customer;

    public String shippingCity() {
        return customer.shippingCity();
    }
}
```

Lúc này `OrderPrinter` chỉ còn làm việc với `Order` và không cần biết `Customer` hay `Address` tồn tại. Khi cấu trúc địa chỉ thay đổi, chỉ `Customer` phải sửa, còn `OrderPrinter` giữ nguyên. Cái giá phải trả là một phương thức chuyển tiếp mới trong `Order`, và đó chính là nội dung của phần đánh đổi bên dưới.

---

## 4. Đánh đổi và Giới hạn

Việc tuân thủ **Law of Demeter** làm phát sinh nhiều phương thức chuyển tiếp trung gian ở các lớp bao bọc, khiến số lượng phương thức và tham số trong hệ thống tăng lên. Mỗi tầng mới cũng cộng thêm một lời gọi hàm, nên nếu áp dụng máy móc ở những chỗ nóng về hiệu năng thì chi phí này không còn hoàn toàn không đáng kể. Nguy hiểm hơn là mã nguồn có thể trở nên gián tiếp: người đọc phải lần theo nhiều phương thức một dòng để hiểu một hành vi mà trước đó nằm gọn trong một biểu thức.

> [!NOTE]
> Quy tắc này cấm việc đi xuyên qua object graph để chạm tới đối tượng không liên quan, chứ không cấm việc trả về đối tượng. Vì vậy **Builder**, **Fluent Interface**, các **Value Object** bất biến và pipeline của collection (`stream().filter().map()`) vẫn hợp lệ, bởi chúng trả về chính kiểu dữ liệu đang thao tác hoặc một giá trị độc lập, không phơi bày cấu trúc bên trong của ai khác.

---

## 5. Liên quan

- [Đóng Gói (Encapsulation)](./oop/encapsulation.md): Đóng gói dựng nên ranh giới dữ liệu, còn Quy tắc Demeter quy định cách đi qua ranh giới đó mà không biến ranh giới thành hình thức.
- [Dependency Inversion Principle (DIP)](./solid/dependency_inversion_principle.md): cả hai đều kéo mã nguồn về phía **Abstraction** thay vì để nó bám vào chi tiết cụ thể, chỉ khác nhau ở phạm vi áp dụng.

---

[← Back to README](README.md)
