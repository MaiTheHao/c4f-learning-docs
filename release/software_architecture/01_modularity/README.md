# Modularity - Tính Mô-đun Trong Kiến Trúc Phần Mềm

## Table of Contents

- [Abstract](#abstract)
- [Danh mục Tài liệu](#danh-mục-tài-liệu)

---

## Abstract

**Modularity** là nguyên lý nền tảng giúp kiểm soát **entropy** trong các hệ thống phần mềm phức tạp thông qua việc thiết lập ranh giới đóng gói logic rõ ràng giữa các thành phần mã nguồn. Tài liệu trong nhánh này định nghĩa Modularity qua bốn lăng kính bổ trợ: nguyên lý tổ chức của Richards & Ford, đơn vị phát triển và triển khai độc lập của *Clean Architecture*, ranh giới API sạch của *Continuous Delivery*, và phân tách mối quan tâm đo lường được từ các nghiên cứu thực nghiệm. Từ nền tảng đó, nội dung tách bạch Modularity khỏi **Granularity** để chỉ ra vì sao chia nhỏ hơn không đồng nghĩa với tốt hơn, rồi định lượng cấu trúc bằng ba trụ cột **Cohesion**, **Coupling**, **Connascence**. Connascence được phân tích sâu bằng các quy tắc Degree và Locality của Jim Weirich, biến mục tiêu **Loose Coupling** từ khẩu hiệu thành chuỗi hành động refactor cụ thể.

---

## Danh mục Tài liệu

1. **[01. Bản chất Modularity & Khung Đo lường](01_introduction.md)**: Định nghĩa Modularity qua bốn lăng kính bổ trợ, ranh giới logic so với vật lý, sự khác biệt giữa Modularity và Granularity, cùng ba trụ cột đo lường Cohesion, Coupling, Connascence và các quy tắc refactor Connascence theo độ mạnh cùng khoảng cách.

---

[← Quay lại Software Architecture](../README.md)
