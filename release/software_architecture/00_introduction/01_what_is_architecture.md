# Kiến trúc Phần mềm là Gì và Tư duy của Kiến trúc sư

## Table of Contents

- [Bốn Chiều Cốt lõi của Kiến trúc Phần mềm](#bốn-chiều-cốt-lõi-của-kiến-trúc-phần-mềm)
- [Behavior và Structure](#behavior-và-structure)
- [Tư duy như một Kiến trúc sư](#tư-duy-như-một-kiến-trúc-sư)
- [Liên quan](#liên-quan)

---

## Bốn Chiều Cốt lõi của Kiến trúc Phần mềm

Kiến trúc phần mềm không đơn thuần là việc vẽ các sơ đồ tĩnh hay lựa chọn một framework. Chức năng chạy đúng hôm nay chưa đủ để một hệ thống sống lâu: hai sản phẩm cùng đáp ứng một danh sách tính năng vẫn có thể khác hẳn về tốc độ phản hồi, khả năng chịu tải, chi phí vận hành và mức độ dễ thay đổi.

Theo Mark Richards và Neal Ford trong *Fundamentals of Software Architecture*, kiến trúc phần mềm được định hình bởi bốn chiều cốt lõi:

| Chiều | Câu hỏi trọng tâm |
| :--- | :--- |
| **Architectural Style** | Hệ thống được tổ chức theo mô hình nào (layered, event-driven, microservices...)? |
| **Logical Components** | Hệ thống gồm những khối chức năng nào và chúng liên kết ra sao? |
| **Architectural Decisions** | Quy tắc nào là bất biến và mọi thành viên phải tuân theo? |
| **Architectural Characteristics** | Ngoài chức năng nghiệp vụ, hệ thống phải đạt những phẩm chất nào? |

Bốn chiều này không tách rời nhau. Mọi lựa chọn về cấu trúc, ranh giới hay công nghệ đều chịu sự chi phối của **Architectural Characteristics** cùng những ràng buộc thực tế xung quanh hệ thống.

---

## Behavior và Structure

Robert C. Martin trong *Clean Architecture* phân biệt hai giá trị song hành của phần mềm:

| Giá trị | Trọng tâm | Tác động dài hạn |
| :--- | :--- | :--- |
| **Behavior** | Giúp hệ thống chạy đúng yêu cầu nghiệp vụ ở hiện tại. | Đáp ứng nhu cầu tức thời nhưng dễ trở nên lỗi thời khi yêu cầu đổi. |
| **Structure** | Giữ phần mềm luôn dễ thay đổi, mở rộng và bảo trì. | Quyết định tuổi thọ hệ thống và chi phí nhân lực trong nhiều năm tới. |

> [!IMPORTANT]
> **Structure** có giá trị dài hạn cao hơn **Behavior**, bởi mục tiêu hàng đầu của kiến trúc là tối thiểu hóa nhân lực cần để xây dựng và duy trì hệ thống xuyên suốt vòng đời.

---

## Tư duy như một Kiến trúc sư

Phần lớn sự cố kiến trúc bắt nguồn từ tư duy giáo điều, coi một giải pháp kỹ thuật là **"Silver Bullet"** và áp dụng bất chấp bối cảnh. Tư duy kiến trúc thực chiến xoay quanh ba nguyên tắc nền tảng:

- **Đặt bối cảnh lên trước công nghệ:** Một kiến trúc không được đánh giá qua việc nó "trông hiện đại" hay "đúng sách giáo khoa", mà qua mức độ tương thích với yêu cầu kinh doanh, quy mô đội ngũ, chi phí hạ tầng và năng lực vận hành.
- **Chấp nhận Trade-off:** Không tồn tại thiết kế hoàn hảo trên mọi phương diện. Mục tiêu thực tế là **Least Worst Architecture** (phương án dung hòa ít tệ nhất giữa các ràng buộc).
- **Nhìn nhận quyết định trên dải quang phổ:** Thay vì tranh cãi đúng hay sai tuyệt đối giữa các mô hình, kiến trúc sư tìm điểm cân bằng **Sweet Spot** phù hợp với thời điểm hiện tại.

> [!TIP]
> Nền tảng này được cụ thể hóa thành ba quy luật bất biến và các thước đo cấu trúc cơ bản trong chương **01. Foundations**.

---

## Liên quan

*   [Bối cảnh Trong Kiến trúc Phần mềm](02_architectural_context.md) — mở rộng trực tiếp nguyên tắc **đặt bối cảnh lên trước công nghệ** thông qua chi phí hạ tầng, mã nguồn mở và **DevOps**.
*   [Ba Quy luật Kiến trúc Bất biến](../01_foundations/01_laws_of_architecture.md) — hệ thống hóa tư duy **Trade-off**, bối cảnh **Why** và dải quang phổ **Sweet Spot** thành ba quy luật hành động cụ thể.

---
[← Back to README](README.md)
