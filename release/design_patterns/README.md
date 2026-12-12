# Design Patterns & OOP

> [!IMPORTANT]
> Toàn bộ nội dung và kiến thức chuyên sâu trong tài liệu này được bản thân đúc kết trực tiếp từ cuốn sách kinh điển *Design Patterns: Elements of Reusable Object-Oriented Software* (Gang of Four - GoF).

Tài liệu này hệ thống hóa kiến thức nền tảng về Lập trình Hướng Đối Tượng (OOP), năm nguyên lý thiết kế SOLID, các mẫu thiết kế kinh điển (Design Patterns) và mô hình Inversion of Control (IoC) cùng Dependency Injection (DI). Nội dung được phân tầng theo đúng thứ tự học: tư duy hướng đối tượng trước, nguyên lý thiết kế sau, rồi mới tới các mẫu cụ thể và cơ chế quản lý phụ thuộc ở tầng kiến trúc. Cách sắp xếp này giúp người đọc thấy rõ mỗi pattern không phải một công thức rời rạc mà là hệ quả trực tiếp của việc giảm thiểu **Tight Coupling** và gia tăng **Cohesion** trong một hệ thống phần mềm thực tế.

---

## Table of Contents

- [Lập Trình Hướng Đối Tượng (OOP)](#lập-trình-hướng-đối-tượng-oop)
- [Design Patterns & SOLID](#design-patterns--solid)
- [Creational Patterns](#creational-patterns)
- [Behavioral Patterns](#behavioral-patterns)
- [Inversion of Control & Dependency Injection](#inversion-of-control--dependency-injection)

---

## Lập Trình Hướng Đối Tượng (OOP)

OOP là tầng nền của toàn bộ tài liệu, nên phần này được đọc trước khi bàn tới bất kỳ pattern nào. Nó đi từ lịch sử hình thành paradigm, qua các mối quan hệ giữa lớp, rồi kết thúc ở bốn thuộc tính cốt lõi: Encapsulation, Abstraction, Inheritance và Polymorphism. Mỗi bài viết độc lập nhưng được sắp theo thứ tự để khái niệm sau dựa trên khái niệm trước.

- [Mục Lục Chủ Đề OOP](./oop/README.md)
- [Tổng Quan OOP & Lịch Sử Paradigms](./oop/overview.md)
- [Mối Quan Hệ Giữa Các Lớp (Class Relationships)](./oop/class_relationships.md)
- [Đóng Gói (Encapsulation)](./oop/encapsulation.md)
- [Trừu Tượng Hóa & Interface (Abstraction)](./oop/abstraction.md)
- [Kế Thừa (Inheritance)](./oop/inheritance.md)
- [Đa Hình (Polymorphism)](./oop/polymorphism.md)

---

## Design Patterns & SOLID

Nhóm này chuyển từ tư duy hướng đối tượng sang tiêu chí đánh giá thiết kế. Năm nguyên lý SOLID trả lời câu hỏi nên dựng ranh giới ở đâu và nên phụ thuộc vào cái gì, còn Quy tắc Demeter giới hạn cách đi qua ranh giới đó mà không làm lộ cấu trúc nội bộ.

- [Giới Thiệu Design Pattern & SOLID Principles](./solid/README.md)
- [S - Single Responsibility Principle (SRP)](./solid/single_responsibility_principle.md)
- [O - Open Closed Principle (OCP)](./solid/open_closed_principle.md)
- [L - Liskov Substitution Principle (LSP)](./solid/liskov_substitution_principle.md)
- [I - Interface Segregation Principle (ISP)](./solid/interface_segregation_principle.md)
- [D - Dependency Inversion Principle (DIP)](./solid/dependency_inversion_principle.md)
- [Quy Tắc Demeter (Law of Demeter)](./law_of_demeter.md)

---

## Creational Patterns

Các mẫu khởi tạo trừu tượng hóa việc tạo đối tượng, để phần còn lại của hệ thống không phụ thuộc vào lớp cụ thể hay trình tự lắp ráp. Nhóm này đặc biệt quan trọng khi kiến trúc chuyển từ lạm dụng kế thừa sang **Object Composition**.

- [Giới Thiệu Creational Patterns](./creational/README.md)
- [Abstract Factory Pattern](./creational/abstract_factory.md)
- [Builder Pattern](./creational/builder.md)
- [Factory Method Pattern](./creational/factory_method.md)
- [Prototype Pattern](./creational/prototype.md)
- [Singleton Pattern](./creational/singleton.md)

---

## Behavioral Patterns

Các mẫu hành vi tập trung vào thuật toán và cách phân bổ trách nhiệm giữa các đối tượng, đặc biệt ở những luồng điều khiển khó quan sát tại **Runtime**. Chủ đề xuyên suốt là đóng gói phần biến đổi để phần ổn định không phải sửa theo.

- [Giới Thiệu Behavioral Patterns](./behavioral/README.md)
- [Observer Pattern](./behavioral/observer.md)
- [Strategy Pattern](./behavioral/strategy.md)

---

## Inversion of Control & Dependency Injection

Phần cuối nâng góc nhìn từ cấp lớp lên cấp kiến trúc: ai giữ quyền điều khiển vòng đời đối tượng, và làm sao để các phụ thuộc được lắp ráp từ bên ngoài thay vì bị khởi tạo cứng bên trong. Đây là nơi DIP được hiện thực hóa thành kỹ thuật và công cụ.

- [IoC, DI và DIP: Từ triết lý Inversion of Control đến IoC Container hiện đại](./ioc.md)

---

[← Back to Release Index](../README.md)
