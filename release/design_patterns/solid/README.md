# Design Pattern & Nguyên tắc SOLID

**Design Pattern** là các giải pháp tổng thể đã được kiểm chứng và có thể tái sử dụng để giải quyết những vấn đề phổ biến trong một bối cảnh xác định. Mỗi pattern không phải một đoạn mã để dán vào dự án, mà là một cách đặt tên và tổ chức quan hệ giữa các lớp sao cho phần biến đổi bị cô lập khỏi phần ổn định. Design Pattern đứng trên nền OOP và chỉ thực sự có nghĩa khi các nguyên lý SOLID đã được tôn trọng, vì chính SOLID quyết định ranh giới nào cần dựng và pattern nào phù hợp để dựng ranh giới đó. Module này giới thiệu năm nguyên lý SOLID cùng Quy tắc Demeter, tạo tiền đề trước khi đi vào các mẫu cụ thể ở nhóm Creational và Behavioral.

---

## Table of Contents

- [Năm Nguyên lý SOLID](#năm-nguyên-lý-solid)
- [Quy Tắc Demeter](#quy-tắc-demeter)

---

## Năm Nguyên lý SOLID

Năm nguyên lý SOLID là bộ tiêu chí đánh giá cấu trúc lớp trước khi viết mã, không phải danh sách để học thuộc. Mỗi nguyên lý trả lời một câu hỏi khác nhau về trách nhiệm, khả năng mở rộng, tính thay thế, độ rộng của hợp đồng và chiều phụ thuộc. Đọc theo đúng thứ tự dưới đây để thấy nguyên lý sau thường dựa trên nền của nguyên lý trước.

- [**S** - Single Responsibility Principle (SRP)](./single_responsibility_principle.md): một lớp chỉ nên có một lý do để thay đổi.
- [**O** - Open Closed Principle (OCP)](./open_closed_principle.md): mở để mở rộng, đóng để sửa đổi.
- [**L** - Liskov Substitution Principle (LSP)](./liskov_substitution_principle.md): lớp con thay thế hoàn hảo cho lớp cha mà không phá vỡ tính đúng đắn.
- [**I** - Interface Segregation Principle (ISP)](./interface_segregation_principle.md): client không nên phụ thuộc vào interface chứa các method không sử dụng.
- [**D** - Dependency Inversion Principle (DIP)](./dependency_inversion_principle.md): phụ thuộc vào Abstraction, không phụ thuộc vào chi tiết.

> [!TIP]
> Nên học theo thứ tự **Creational → Structural → Behavioral**, và chỉ học những pattern mà dự án đang thực sự cần. Với DIP, hãy đọc thêm [IoC, DI và DIP: Từ triết lý Inversion of Control đến IoC Container hiện đại](../ioc.md) để thấy nguyên lý này được hiện thực hóa ở tầng container.

---

## Quy Tắc Demeter

Quy tắc Demeter giới hạn lượng kiến thức mà một đối tượng được phép có về cấu trúc của đối tượng khác, nhờ đó chặn những chuỗi truy xuất kiểu `a.getB().getC().doSomething()` làm lộ cấu trúc nội bộ ra ngoài. Nguyên tắc này bổ trợ trực tiếp cho Đóng gói và DIP ở góc nhìn "đi qua ranh giới như thế nào". [Xem chi tiết Quy Tắc Demeter](../law_of_demeter.md)

---

[← Back to README](../README.md)
