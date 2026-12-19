# Ba Quy luật Kiến trúc Bất biến

## Table of Contents

- [Tổng quan Ba Quy luật](#tổng-quan-ba-quy-luật)
- [1. First Law: Everything in Software Architecture is a Trade-off](#1-first-law-everything-in-software-architecture-is-a-trade-off)
- [2. Second Law: Why is More Important than How](#2-second-law-why-is-more-important-than-how)
- [3. Third Law: Most Architecture Decisions Exist on a Spectrum between Extremes](#3-third-law-most-architecture-decisions-exist-on-a-spectrum-between-extremes)
- [Liên quan](#liên-quan)

---

## Tổng quan Ba Quy luật

Hệ thống phần mềm phức tạp hiếm khi sụp đổ vì lập trình viên thiếu kỹ năng viết mã. Phần lớn sự cố bắt nguồn từ các quyết định kiến trúc rập khuôn, coi một giải pháp là **Silver Bullet** và áp dụng bất chấp bối cảnh vận hành.

Trong _Fundamentals of Software Architecture_, Mark Richards và Neal Ford đúc kết ba quy luật nền tảng chi phối toàn bộ tiến trình thiết kế hệ thống:

| Quy luật       | Trọng tâm Thiết kế                       | Sai lầm Thường gặp                                                                                      |
| :------------- | :--------------------------------------- | :------------------------------------------------------------------------------------------------------ |
| **First Law**  | Đánh giá đa chiều mọi hệ quả kỹ thuật    | Tin rằng tồn tại giải pháp hoàn hảo; bỏ qua chi phí ẩn về hạ tầng và vận hành.                          |
| **Second Law** | Bảo toàn lý do và bối cảnh ra quyết định | Chỉ ghi lại công nghệ triển khai (`How`) mà bỏ quên lý do (`Why`), khiến đội kế thừa ngại tái cấu trúc. |
| **Third Law**  | Định vị điểm cân bằng trên dải quang phổ | Xem quyết định là đúng hoặc sai tuyệt đối; áp đặt mô hình phức tạp khi bối cảnh chưa cần.               |

---

## 1. First Law: Everything in Software Architecture is a Trade-off

Không tồn tại giải pháp tối ưu tuyệt đối trên mọi phương diện. Mọi cải thiện ở một thuộc tính đều phải trả giá bằng ràng buộc ở thuộc tính khác:

- **Microservices:** Mở rộng độc lập và phát hành nhanh theo từng domain, nhưng đánh đổi bằng `latency` mạng (chẳng hạn `p99 latency` từ 2ms khi gọi in-memory tăng lên 35ms qua mạng), chi phí tài nguyên và rủi ro bất đồng bộ dữ liệu phân tán.
- **Tái sử dụng mã nguồn:** Tiết kiệm thời gian viết mã ban đầu nhưng dễ kéo theo **Coupling**. Thư viện dùng chung phát huy hiệu quả cho tiện ích hạ tầng ổn định (logging, metrics), nhưng trở thành cái bẫy với domain logic thay đổi thường xuyên.

> [!IMPORTANT]
> Mục tiêu thực tế của kiến trúc sư không phải là thiết kế hoàn hảo, mà là **Least Worst Architecture** (phương án dung hòa ít tệ nhất giữa ràng buộc kỹ thuật, ngân sách và tiến độ).

---

## 2. Second Law: Why is More Important than How

Chi tiết triển khai (`How`) thay đổi nhanh theo công nghệ. Ngược lại, lý do kiến trúc và bối cảnh kinh doanh (`Why`) mới là tri thức cốt lõi cần lưu giữ dài hạn:

- **Thiếu bối cảnh Why:** Ghi chép kiểu _"Hệ thống dùng `Apache Kafka`"_ chỉ mô tả công cụ. Khi quy mô hoặc chi phí vận hành cụm tăng cao, đội kế thừa không có căn cứ để đánh giá việc thay thế.
- **Bảo toàn bối cảnh Why:** Ghi rõ _"Dùng message broker phân tán bất đồng bộ để đệm tải cho cổng thanh toán, giữ `p99 latency` dưới 150ms và `throughput` 12.000 req/s vào đỉnh khuyến mại"_ giúp đội ngũ tự tin cân nhắc `RabbitMQ`, `NATS` hay `Cloud Pub/Sub` mà vẫn bảo vệ cam kết SLO.

Công cụ chuẩn mực để lưu trữ bối cảnh này là tài liệu **ADR**, gồm bối cảnh, quyết định, các phương án bị loại trừ và hệ quả **Trade-off** được chấp thuận.

---

## 3. Third Law: Most Architecture Decisions Exist on a Spectrum between Extremes

Trong kỹ nghệ phần mềm, quyết định kiến trúc hiếm khi rạch ròi giữa hai thái cực trắng đen:

- **Không có đúng hoặc sai tuyệt đối:** Tranh cãi **Monolith** sai hay **Microservices** đúng không tạo ra giá trị kỹ thuật. Một giải pháp chỉ phù hợp hay không phù hợp với bài toán cụ thể.
- **Tư duy dải quang phổ:** Mọi lựa chọn đều nằm trên một dải quang phổ giữa hai cực đối nghịch. Công việc của kiến trúc sư là định vị điểm cân bằng **Sweet Spot** khớp với quy mô đội ngũ, khối lượng tải và nguồn lực hiện tại.

---

## Liên quan

- [Kiến trúc Phần mềm là Gì và Tư duy của Kiến trúc sư](../00_introduction/01_what_is_architecture.md) — ba quy luật này cụ thể hóa khung **tư duy theo bối cảnh và Trade-off** được giới thiệu ở chương mở đầu.
- [Cohesion, Coupling và Connascence](02_coupling_cohesion_connascence.md) — vận dụng **First Law** ở tầng cấu trúc: đạt **High Cohesion** và **Loose Coupling** luôn là bài toán cân bằng ranh giới thay vì chia nhỏ cực đoan.
- [Architectural Characteristics](03_architectural_characteristics.md) — **First Law** và **Third Law** là cơ sở để chọn lọc số ít đặc tính quan trọng nhất và cân bằng các cặp xung đột theo bối cảnh.

---

[← Back to README](README.md)
