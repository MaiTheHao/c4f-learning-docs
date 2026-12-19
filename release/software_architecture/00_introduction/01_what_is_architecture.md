# Kiến trúc Phần mềm là Gì và Tư duy của Kiến trúc sư

## Table of Contents

- [Bốn Chiều Cốt lõi của Kiến trúc Phần mềm](#bốn-chiều-cốt-lõi-của-kiến-trúc-phần-mềm)
- [Behavior và Structure](#behavior-và-structure)
- [Tư duy Kiến trúc và Ba Trụ cột Cốt lõi](#tư-duy-kiến-trúc-và-ba-trụ-cột-cốt-lõi)
- [Những Mâu thuẫn Thường gặp khi Ra quyết định](#những-mâu-thuẫn-thường-gặp-khi-ra-quyết-định)
- [Liên quan](#liên-quan)

---

## Bốn Chiều Cốt lõi của Kiến trúc Phần mềm

Kiến trúc phần mềm không đơn thuần là việc vẽ các sơ đồ tĩnh hay lựa chọn một framework. Chức năng chạy đúng hôm nay chưa đủ để một hệ thống sống lâu: hai sản phẩm cùng đáp ứng một danh sách tính năng vẫn có thể khác hẳn về tốc độ phản hồi, khả năng chịu tải, chi phí vận hành và mức độ dễ thay đổi.

Theo Mark Richards và Neal Ford trong *Fundamentals of Software Architecture*, kiến trúc phần mềm được định hình bởi bốn chiều cốt lõi:

**Architectural Style**: Hệ thống được tổ chức theo mô hình nào (layered, event-driven, microservices...)?
![Bốn chiều cốt lõi: Architectural Style](assets/architectural_style.png)
**Logical Components**: Hệ thống gồm những khối chức năng nào và chúng liên kết ra sao?
![Bốn chiều cốt lõi: Logical Components](assets/logical_components.png)
**Architectural Decisions**: Quy tắc nào là bất biến và mọi thành viên phải tuân theo?
![Bốn chiều cốt lõi: Architectural Decisions](assets/architectural_decisions.png)
**Architectural Characteristics**: Ngoài chức năng nghiệp vụ, hệ thống phải đạt những phẩm chất nào?
![Bốn chiều cốt lõi: Architectural Characteristics](assets/architectural_characteristics.png)

Bốn chiều này không tách rời nhau. Mọi lựa chọn về cấu trúc, ranh giới hay công nghệ đều chịu sự chi phối của **Architectural Characteristics** cùng những ràng buộc thực tế xung quanh hệ thống.

---

## Behavior và Structure

Robert C. Martin trong *Clean Architecture* phân biệt hai giá trị song hành của phần mềm:

| Giá trị | Trọng tâm | Tác động dài hạn |
| :--- | :--- | :--- |
| **Behavior** | Giúp hệ thống chạy đúng yêu cầu nghiệp vụ ở hiện tại. | Đáp ứng nhu cầu tức thời nhưng dễ lỗi thời khi yêu cầu đổi. |
| **Structure** | Giữ phần mềm luôn dễ thay đổi, mở rộng và bảo trì. | Quyết định tuổi thọ hệ thống và chi phí nhân lực trong nhiều năm tới. |

> [!IMPORTANT]
> **Structure** có giá trị dài hạn cao hơn **Behavior**, bởi mục tiêu hàng đầu của kiến trúc là tối thiểu hóa nhân lực cần để xây dựng và duy trì hệ thống xuyên suốt vòng đời.

### Ma trận Eisenhower: Behavior và Structure

Robert C. Martin vận dụng thành ngữ *"việc khẩn cấp hiếm khi thật quan trọng, việc quan trọng hiếm khi thật khẩn cấp"* để xếp hai giá trị phần mềm vào ma trận Khẩn cấp × Quan trọng:

| | Quan trọng | Không quan trọng |
| :--- | :--- | :--- |
| **Khẩn cấp** | (1) Sự cố production, lỗi nghiêm trọng | (3) Tính năng mới bị thúc ép gấp |
| **Không khẩn cấp** | (2) Kiến trúc, refactor, tài liệu | (4) Việc phù phiếm |

**Behavior** thường rơi vào ô (3): khẩn cấp nhưng không thật quan trọng. **Structure** nằm ở ô (2): quan trọng nhưng gần như không bao giờ khẩn cấp. Sai lầm phổ biến là đẩy việc ô (3) lên ô (1), khiến kiến trúc bị gạt sang bên để nhường chỗ cho tính năng. Đội phát triển cần chủ động bảo vệ tầm quan trọng của **Structure** trước áp lực khẩn cấp từ phía nghiệp vụ.

> [!NOTE]
> Điều này không có nghĩa hy sinh **Behavior**: tính năng vẫn phải bàn giao đúng hạn, nhưng không được lấy tính khẩn cấp làm cái cớ để bỏ mặc **Structure**.

---

## Tư duy Kiến trúc và Ba Trụ cột Cốt lõi

Phần lớn sự cố kiến trúc bắt nguồn từ tư duy rập khuôn, coi một giải pháp kỹ thuật là **"Silver Bullet"** và áp dụng bất chấp bối cảnh. Tư duy kiến trúc là năng lực đánh giá xem một thay đổi cục bộ sẽ tác động thế nào đến toàn hệ thống, dựa trên ba trụ cột bổ trợ lẫn nhau:

### 1. Hiểu biết Kỹ thuật

Lập trình viên thường cần **Technical Depth** (chuyên sâu vào một ngôn ngữ hoặc nền tảng cụ thể). Ngược lại, giá trị lớn nhất của kiến trúc sư nằm ở **Technical Breadth** (nắm đủ rõ ưu và nhược điểm của nhiều giải pháp khác nhau để nhìn thấy những phương án người khác bỏ lỡ).

![Mô hình Knowledge Pyramid](assets/knowledge_pyramid.png)

Theo mô hình **Knowledge Pyramid** (gồm những gì ta biết, những gì ta biết mình chưa biết và những gì ta không biết mình chưa biết), kiến trúc sư cần chủ động chấp nhận để một phần chuyên môn sâu cũ giảm bớt để mở rộng danh mục giải pháp. Khi giữ khư khư kinh nghiệm cũ hoặc tách rời thực tế triển khai, hai phản mẫu rất dễ xuất hiện:

- **Frozen Caveman:** Vẫn ra quyết định bằng các tiêu chí công nghệ đã lỗi thời.
- **Armchair Architect / Ivory Tower:** Chỉ vẽ sơ đồ trừu tượng mà không còn nắm rõ mã nguồn, mạng, bộ nhớ và vận hành thực tế.

Để tránh xa rời thực tế mà không rơi vào bẫy **Bottleneck Trap** (ôm đồm các tác vụ trọng yếu khiến cả đội phải chờ), kiến trúc sư nên để đội ngũ phát triển phụ trách **Critical Path** và tự tham gia vào các tác vụ nhỏ nhằm cảm nhận trực tiếp trở ngại trong quy trình và công cụ.

### 2. Hiểu biết Nghiệp vụ

Nếu hiểu biết kỹ thuật cho biết những lựa chọn nào tồn tại, thì hiểu biết nghiệp vụ cho biết nên chọn phương án nào và vì sao. Các bên liên quan thường trao đổi bằng **Business Drivers** (chi phí, `time to market`, sự hài lòng người dùng, định vị chiến lược), trong khi kiến trúc sư lại nói bằng **Architectural Characteristics** (`scalability`, `availability`, `fault tolerance`).

Nhiệm vụ của kiến trúc sư là chuyển hóa hai ngôn ngữ này cho nhau để tránh tình trạng **"lost in translation"**. Hiểu sâu miền nghiệp vụ đồng thời giúp phát hiện sớm các yêu cầu ngầm định không được ghi rõ trên tài liệu (chẳng hạn tính toàn vẹn dữ liệu trong hệ thống y tế hay tài chính) và nhận diện **Semantic Coupling** (sự gắn kết vốn có của chính bài toán nghiệp vụ).

### 3. Mở rộng Tầm nhìn Giải pháp

Tầm nhìn giải pháp giúp kiến trúc sư thoát khỏi thói quen dùng một công cụ quen thuộc cho mọi bài toán:

- **Phân biệt tầng kiến trúc và tầng thiết kế:** Nhận ra khi nào cần giải quyết một yêu cầu bằng cấu trúc hệ thống, khi nào chỉ cần xử lý trong mã nguồn.
- **Giữ không gian lựa chọn mở:** Tránh trói chặt nghiệp vụ cốt lõi vào chi tiết hạ tầng hay framework quá sớm để có thể thử nghiệm và điều chỉnh khi có thêm thông tin.
- **Cân bằng visionary và pragmatic:** Mọi quyết định đều phải đặt trong tương quan giữa tính dài hạn và năng lực vận hành thực tế của đội ngũ, hướng tới **Least Worst Architecture** (phương án dung hòa ít tệ nhất) tại điểm cân bằng **Sweet Spot**.

> [!TIP]
> Tư duy nền tảng này được cụ thể hóa thành ba quy luật bất biến và các thước đo cấu trúc cơ bản trong chương **01. Foundations**.

---

## Những Mâu thuẫn Thường gặp khi Ra quyết định

Không có một công thức duy nhất nào giải quyết mọi bài toán kiến trúc. Ngay cả các tài liệu kinh điển cũng tồn tại những góc nhìn mâu thuẫn nhau mà kiến trúc sư cần chủ động cân nhắc theo bối cảnh:

| Trục mâu thuẫn | Góc nhìn thứ nhất | Góc nhìn thứ hai |
| :--- | :--- | :--- |
| **Chi phí ưu tiên** | Tối ưu **Structure** để giảm chi phí phát triển và bảo trì dài hạn (*Clean Architecture*). | Chú trọng chi phí vận hành, phần cứng và `downtime` ngoài production (*Release It!*). |
| **Cách mô hình hóa nghiệp vụ** | Đặt **Entities** chứa quy tắc nghiệp vụ cốt lõi ở trung tâm cấu trúc. | Xác định thành phần theo hành động và luồng công việc để tránh **The Entity Trap** (*Fundamentals*). |
| **Thời điểm chốt quyết định** | Trì hoãn quyết định chi tiết lâu nhất có thể để giữ phương án mở. | Chốt đúng **Last Responsible Moment** (khi chi phí trì hoãn vượt quá lợi ích giảm rủi ro) để tránh **Analysis Paralysis**. |

---

## Liên quan

*   [Bối cảnh Trong Kiến trúc Phần mềm](02_architectural_context.md) — mở rộng trực tiếp nguyên tắc **đặt bối cảnh lên trước công nghệ** thông qua chi phí hạ tầng, mã nguồn mở và **DevOps**.
*   [Ba Quy luật Kiến trúc Bất biến](../01_foundations/01_laws_of_architecture.md) — hệ thống hóa tư duy **Trade-off**, bối cảnh **Why** và dải quang phổ **Sweet Spot** thành ba quy luật hành động cụ thể.
*   [Architectural Characteristics](../01_foundations/03_architectural_characteristics.md) — đi sâu vào chiều thứ tư của kiến trúc, nơi **Business Drivers** được chuyển hóa thành các phẩm chất **`-ilities`** đo lường được.

---
[← Back to README](README.md)
