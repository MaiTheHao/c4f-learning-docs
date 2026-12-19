# Bối cảnh Trong Kiến trúc Phần mềm

## Table of Contents

- [Khái niệm Bối cảnh Kiến trúc](#khái-niệm-bối-cảnh-kiến-trúc)
- [Tác động của Chi phí Hạ tầng](#tác-động-của-chi-phí-hạ-tầng)
- [Rào cản Kinh tế của Microservices trong Quá khứ](#rào-cản-kinh-tế-của-microservices-trong-quá-khứ)
- [Tác động của Mã nguồn Mở đến Hạ tầng](#tác-động-của-mã-nguồn-mở-đến-hạ-tầng)
- [Vai trò của Automation và DevOps](#vai-trò-của-automation-và-devops)
- [Sự Tương tác của Các Yếu tố Hiện đại](#sự-tương-tác-của-các-yếu-tố-hiện-đại)
- [Đánh giá Kiến trúc dựa trên Trade-off](#đánh-giá-kiến-trúc-dựa-trên-trade-off)
- [Liên quan](#liên-quan)

---

## Khái niệm Bối cảnh Kiến trúc

Kiến trúc phần mềm không tồn tại độc lập trong môi trường lý thuyết. Mọi quyết định kiến trúc đều hình thành từ các ràng buộc kỹ thuật, ngân sách vận hành và năng lực tổ chức tại thời điểm thiết kế.

Một thiết kế chỉ có thể hiểu đúng khi đặt vào bối cảnh thời đại sinh ra nó. Ở cuối thế kỷ 20, mục tiêu hàng đầu là tối ưu việc dùng chung tài nguyên hạ tầng vì chi phí phần cứng, hệ điều hành và cơ sở dữ liệu thương mại rất đắt đỏ.

> [!IMPORTANT]
> **Một kiến trúc không thể được đánh giá chỉ qua việc nó "trông hiện đại" hay "đúng sách giáo khoa". Quyết định kiến trúc phải được đặt trong tương quan với bối cảnh cụ thể của hệ thống.**

```mermaid
graph TD
    accTitle: Cấu trúc Yếu tố Bối cảnh Kiến trúc
    accDescr: Sơ đồ phân nhánh các ràng buộc chính hình thành nên bối cảnh kiến trúc phần mềm

    contextNode["Bối cảnh Kiến trúc"] --> bizReq["Yêu cầu Kinh doanh"]
    contextNode --> scaleReq["Quy mô Hệ thống"]
    contextNode --> teamCap["Quy mô & Năng lực Team"]
    contextNode --> infraCost["Chi phí Hạ tầng"]
    contextNode --> techAvail["Công nghệ Sẵn có"]
    contextNode --> secOps["An ninh & Vận hành"]
```

Quy trình ra quyết định hiệu quả luôn bắt đầu từ việc phân tích kỹ các ràng buộc này thay vì chạy theo framework hay công nghệ thời thượng.

---

## Tác động của Chi phí Hạ tầng

Trong các thập niên trước, phần cứng và giấy phép phần mềm thương mại chiếm tỷ trọng ngân sách lớn. Vận hành từng ứng dụng trên một máy chủ riêng gây lãng phí tài nguyên và vượt quá khả năng chi trả.

Mô hình hạ tầng chia sẻ ra đời nhằm giải quyết bài toán kinh tế đó:

```mermaid
graph TB
    accTitle: Mô hình Hạ tầng Chia sẻ
    accDescr: Sơ đồ mô tả các ứng dụng chạy chung trên một hạ tầng phần cứng và license thương mại

    subgraph infraGroup["Shared Infrastructure Layer"]
        sharedServer["Shared Hardware / OS / Server License"]
    end

    appA["Application A"] --> sharedServer
    appB["Application B"] --> sharedServer
    appC["Application C"] --> sharedServer
```

| Tiêu chí | Hạ tầng Phân tán | Hạ tầng Chia sẻ |
| :--- | :--- | :--- |
| **Chi phí License** | Cao (tăng theo số node triển khai) | Tối ưu (dùng chung bản quyền thương mại) |
| **Tận dụng CPU/RAM** | Thấp (phân mảnh tài nguyên) | Cao (tập trung workload) |
| **Độ phức tạp Vận hành** | Phức tạp khi quản lý thủ công | Đơn giản hơn do tập trung đầu mối |

> [!NOTE]
> Lựa chọn hạ tầng chia sẻ vào thời kỳ đó là quyết định đúng đắn dựa trên bài toán tài chính thực tế, không phải hạn chế về tư duy kỹ thuật.

---

## Rào cản Kinh tế của Microservices trong Quá khứ

**Microservices** đòi hỏi mức độ cô lập cao giữa các dịch vụ độc lập. Nếu áp dụng vào năm 2002, tổng chi phí sở hữu sẽ bùng nổ do cần hàng chục license hệ điều hành, cơ sở dữ liệu thương mại và máy chủ vật lý riêng biệt.

```mermaid
graph TD
    accTitle: Chuỗi Tăng Chi phí trong Kiến trúc Phân tán Quá khứ
    accDescr: Sơ đồ dòng chảy dẫn đến chi phí hạ tầng cao khi triển khai microservices thời điểm chưa có open source

    serviceCount["Số lượng Service tăng"] --> runtimeCount["Số lượng Runtime & Node tăng"]
    runtimeCount --> licenseReq["Yêu cầu License thương mại tăng"]
    licenseReq --> infraExpense["Chi phí Hạ tầng & Vận hành bùng nổ"]
```

Sự vắng mặt của microservices ở đầu những năm 2000 không phải vì thiếu ý tưởng thiết kế, mà do tính khả thi kinh tế chưa cho phép.

### Mở rộng: Bài học từ Lịch sử Công nghiệp

Lịch sử công nghiệp ô tô cũng ghi nhận quy luật tương tự về những thiết kế xuất hiện sớm nhưng bị bối cảnh hạ tầng cản trở:

#### Động cơ Điện

- **Xuất hiện sớm (Thế kỷ 19):** Đến năm 1900, xe điện chiếm gần 1/3 tổng số ô tô tại Mỹ vì chạy êm và không mùi khói.
- **Biến mất vì bối cảnh:** Xe chạy xăng (ICE) ra đời cùng dòng Ford Model T giá rẻ, dầu mỏ dồi dào, trong khi ắc quy chì quá nặng và mạng lưới điện chưa phủ rộng.
- **Tái sinh nhờ bối cảnh hiện đại:** Xe điện bùng nổ trở lại khi pin Lithium-ion đạt mật độ năng lượng cao, bán dẫn công suất hoàn thiện và mạng lưới trạm sạc phủ rộng.

#### Động cơ Hybrid

- **Xuất hiện năm 1900:** Ferdinand Porsche sáng tạo xe Hybrid đầu tiên (Lohner-Porsche Mixte-Break) dùng động cơ xăng làm máy phát cấp điện cho bánh xe.
- **Rào cản bối cảnh:** Hệ thống cồng kềnh, pin yếu và thiếu bộ điều khiển vi xử lý (ECU) để phối hợp tự động giữa xăng và điện.
- **Bùng nổ cùng Toyota Prius (1997):** Khi máy tính nhúng giá rẻ ra đời và thuật toán quản lý pin hoàn thiện, Hybrid nhanh chóng chiếm lĩnh thị trường.

---

## Tác động của Mã nguồn Mở đến Hạ tầng

Sự bùng nổ của phần mềm mã nguồn mở như Linux, PostgreSQL, Nginx, Docker và Kubernetes đã tái định hình kinh tế hạ tầng. Chi phí bản quyền giảm xuống xấp xỉ 0 USD, cho phép tách tài nguyên ở mức ảo hóa nhẹ qua container:

```mermaid
graph TB
    accTitle: Các Tầng Cô lập Hạ tầng Hiện đại
    accDescr: Sơ đồ phân tầng từ phần cứng vật lý đến ảo hóa container mã nguồn mở

    physInfra["Physical Infrastructure"] --> vmNode1["Virtual Machine 01"]
    physInfra --> vmNode2["Virtual Machine 02"]

    vmNode1 --> containerA["Container Service A"]
    vmNode1 --> containerB["Container Service B"]
    vmNode2 --> containerC["Container Service C"]
```

Nhờ mô hình này, việc tạo hàng chục service độc lập không còn phát sinh chi phí license, mở đường cho các kiến trúc phân tán phát triển.

---

## Vai trò của Automation và DevOps

Mã nguồn mở giải quyết bài toán bản quyền, nhưng số lượng service tăng lại đẩy chi phí vận hành lên cao. Nếu triển khai và giám sát thủ công, hệ thống sẽ nhanh chóng nghẽn.

Vấn đề này được giải quyết bằng tự động hóa quy trình và văn hóa **DevOps**:

```mermaid
graph LR
    accTitle: Luồng Tự động hóa Pipeline DevOps
    accDescr: Quy trình từ nguồn code đến CI, kiểm thử tự động, build image, deployment và giám sát observability

    srcCode["Source Code"] --> ciBuild["CI Engine"]
    ciBuild --> autoTest["Kiểm thử Tự động"]
    autoTest --> imgBuild["Build Container Image"]
    imgBuild --> autoDeploy["Triển khai Tự động"]
    autoDeploy --> observeMon["Observability & Metrics"]
```

### Lịch sử Ra đời của DevOps

- **Tháng 6/2009:** Tại hội nghị O'Reilly Velocity, John Allspaw và Paul Hammond từ Flickr trình bày tham luận *"10+ Deploys per Day: Dev and Ops Cooperation at Flickr"*, chứng minh Dev và Ops có thể hợp tác triển khai liên tục mà không làm gián đoạn hệ thống.
- **Tháng 10/2009:** Patrick Debois tổ chức hội nghị **DevOpsDays** đầu tiên tại Ghent (Bỉ) và đặt ra thuật ngữ **DevOps**.

> [!TIP]
> **DevOps** không chỉ là công cụ (Jenkins, GitHub Actions, Prometheus). Đó là sự chuyển dịch văn hóa và năng lực vận hành giúp giảm chi phí quản trị của hệ thống phân tán.

---

## Sự Tương tác của Các Yếu tố Hiện đại

Tính khả thi của các kiến trúc hiện đại là tổng hòa của nhiều tiến bộ công nghệ đi kèm phương pháp vận hành:

```mermaid
graph TD
    accTitle: Sự Tổng hòa Các Yếu tố Khả thi Kiến trúc Hiện đại
    accDescr: Sơ đồ thể hiện sự kết hợp giữa Open Source, Cloud, Container và DevOps tạo nên tính khả thi của kiến trúc phân tán

    openSource["Open Source"] --> lowCost["Giảm Chi phí Hệ thống Phân tán"]
    cloudTech["Cloud & Virtualization"] --> lowCost
    containerTech["Containers & Orchestration"] --> lowCost
    devOpsOps["DevOps & Automation"] --> lowCost
    lowCost --> feasibleArch["Nhiều Kiến trúc Phân tán trở nên khả thi kinh tế"]
```

Tuy nhiên, "hiện đại" không đồng nghĩa với "tốt hơn". Với đội ngũ 3 kỹ sư xây dựng hệ thống phục vụ 10.000 người dùng với nghiệp vụ CRUD thông thường, áp dụng microservices là **over-engineering**.

Cấu trúc **Modular Monolith** trong bối cảnh đó mang lại hiệu quả vượt trội hơn. Sơ đồ dưới đây minh họa cách tổ chức các module trong một ứng dụng Spring Boot đơn lẻ:

```text
Spring Boot Monolith Application
│
├── Identity Module
├── Authentication Module
├── Student Domain Module
└── Academic Domain Module
```

---

## Đánh giá Kiến trúc dựa trên Trade-off

Thay vì tìm kiếm một thiết kế hoàn hảo trên lý thuyết, kiến trúc sư phân tích độ tương thích giữa bối cảnh và từng lựa chọn:

| Bối cảnh Hệ thống | Kiến trúc Gợi ý | Rationale & Trade-off |
| :--- | :--- | :--- |
| **Team nhỏ, domain đơn giản** | **Modular Monolith** | Tối ưu tốc độ phát triển, `latency` rất thấp, vận hành tinh gọn. |
| **Ranh giới domain rõ, quy mô team lớn** | **Microservices** | Triển khai và mở rộng độc lập, nhưng tăng `latency` mạng và độ phức tạp dữ liệu. |
| **Ngân sách hạ tầng hạn chế** | **Monolith** | Tối ưu khả năng tận dụng tài nguyên phần cứng. |
| **Năng lực DevOps tự động hóa mạnh** | **Event-Driven / Phân tán** | Khai thác tối đa khả năng mở rộng đàn hồi và chịu lỗi. |

---

## Liên quan

*   [Kiến trúc Phần mềm là Gì và Tư duy của Kiến trúc sư](01_what_is_architecture.md) — bài này triển khai cụ thể nguyên tắc **đặt bối cảnh lên trước công nghệ** trong khung tư duy tổng quan.
*   [Cohesion, Coupling và Connascence](../01_foundations/02_coupling_cohesion_connascence.md) — cùng trục **Trade-off theo bối cảnh**: mức độ tách rời hay gom nhóm phải xuất phát từ ràng buộc thực tế chứ không từ một công thức cố định.
*   [Polymorphism](../../design_patterns/oop/polymorphism.md) — **Abstraction & Decoupling** ở tầng OOP là công cụ kỹ thuật giúp hiện thực hóa ranh giới module ổn định mà kiến trúc phần mềm đặt ra.
*   [Builder Pattern](../../design_patterns/creational/builder.md) — cùng tư duy **Separation of Concerns**: Builder tách trách nhiệm xây dựng khỏi biểu diễn ở tầng đối tượng, còn kiến trúc phần mềm áp dụng nguyên lý đó ở tầng hệ thống.

---
[← Back to README](README.md)
