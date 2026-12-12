# Lập Trình Hướng Đối Tượng (OOP)

Lập trình Hướng Đối Tượng (Object-Oriented Programming) tổ chức hệ thống phần mềm xung quanh các **Object** (đối tượng), nơi dữ liệu và hành vi được gắn kết trong cùng một thực thể thay vì tách rời thành biến và hàm tự do. Cách tổ chức này đặt ra một bộ câu hỏi mới mà lập trình thủ tục không trả lời được: lớp nào được phép biết về lớp nào, trạng thái nào phải bị che giấu sau một ranh giới, và khi nào nên mở rộng bằng kế thừa thay vì bằng composition. Module này đi từ lịch sử hình thành paradigm, qua các mối quan hệ giữa lớp, rồi kết thúc ở bốn thuộc tính cốt lõi của OOP, tạo nền tảng trước khi bước sang SOLID và các design pattern.

---

## Table of Contents

- [Tổng Quan & Lịch Sử Paradigms](#tổng-quan--lịch-sử-paradigms)
- [Quan Hệ Giữa Các Lớp](#quan-hệ-giữa-các-lớp)
- [Bốn Thuộc Tính Cốt Lõi](#bốn-thuộc-tính-cốt-lõi)

---

## Tổng Quan & Lịch Sử Paradigms

OOP không xuất hiện như một ý tưởng đơn lẻ mà là kết quả của một chuỗi tiến hóa từ Machine & Assembly, qua Structured Programming và Modular Programming, tới Object-Oriented Programming. Bài viết tổng quan kể lại chuỗi tiến hóa đó và giải thích vì sao mỗi bước chuyển lại giải quyết được một loại phức tạp mà bước trước bỏ ngỏ. [Xem chi tiết Tổng Quan OOP & Lịch Sử Paradigms](./overview.md)

---

## Quan Hệ Giữa Các Lớp

Association, Aggregation, Composition, Inheritance và Realization là năm dạng quan hệ cấu trúc mà mọi biểu đồ lớp đều quy về. Việc chọn sai dạng quan hệ thường không làm chương trình sai ngay, nhưng để lại **Tight Coupling** và vòng đời đối tượng mơ hồ về sau. Bài viết phân tích từng quan hệ kèm mã nguồn minh họa và bảng đối chiếu mức độ phụ thuộc. [Xem chi tiết Mối Quan Hệ Giữa Các Lớp](./class_relationships.md)

---

## Bốn Thuộc Tính Cốt Lõi

Bốn thuộc tính của OOP được tách thành từng bài độc lập để mỗi khái niệm có đủ không gian phân tích, vì chúng thường bị dạy gộp và vì thế bị hiểu sai. **Encapsulation** bảo vệ tính toàn vẹn trạng thái, **Abstraction** che giấu chi tiết cài đặt sau một hợp đồng, **Inheritance** mô hình hóa phân cấp `Is-A`, và **Polymorphism** cho phép cùng một lời gọi mang nhiều hành vi tại **Runtime**. Đọc lần lượt theo thứ tự dưới đây để thấy mỗi khái niệm chuẩn bị nền cho khái niệm kế tiếp.

- [Đóng Gói (Encapsulation)](./encapsulation.md): bảo vệ tính toàn vẹn trạng thái nội bộ và kiểm soát quyền truy cập.
- [Trừu Tượng Hóa & Interface (Abstraction)](./abstraction.md): phân biệt `Is-A`, `Has-A`, `Can-Do` và nghịch lý `default` method trong Java.
- [Kế Thừa (Inheritance)](./inheritance.md): mô hình hóa phân cấp `Is-A` để mở rộng hệ thống.
- [Đa Hình (Polymorphism)](./polymorphism.md): giao diện thống nhất với nhiều hành vi thực thi tại **Runtime**.

---

[← Back to README](../README.md)
