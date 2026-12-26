# Architectural Characteristics

## Table of Contents

- [Bản chất và Ba Tiêu chí Nhận diện](#bản-chất-và-ba-tiêu-chí-nhận-diện)
- [Explicit, Implicit và Composite](#explicit-implicit-và-composite)
- [Ba Nhóm Đặc tính Cốt lõi](#ba-nhóm-đặc-tính-cốt-lõi)
- [Đo lường và Quản trị](#đo-lường-và-quản-trị)
- [Least Worst Architecture và Các Trục Đánh đổi](#least-worst-architecture-và-các-trục-đánh-đổi)
- [Liên quan](#liên-quan)

---

## Bản chất và Ba Tiêu chí Nhận diện

Trong khi **Domain Requirements** quy định hệ thống _phải làm gì_, thì **Architectural Characteristics** (thường gọi là **`-ilities`**, **Non-Functional Requirements** hay **Quality Attributes**) quy định hệ thống vận hành và tồn tại như thế nào để đạt được thành công. Tên gọi của nhóm đặc tính này có lịch sử riêng và từng gây tranh luận; câu chuyện đó được kể trong bài [Sức Sống Dai Dẳng của Thuật Ngữ Yêu cầu Phi Chức Năng](../../../interesting/unconventional_perspectives/non_functional_requirements_terminology.md). Điểm cần làm trước khi đánh giá là thống nhất một ngôn ngữ chung, bởi ngay trong cùng một tổ chức, các nhóm khác nhau có thể hiểu rất khác nhau về cùng một từ như **Performance** hay **Learnability**.

Một giải pháp phần mềm luôn đồng thời gồm **Domain Requirements** và **Architectural Characteristics**:

![Hình 4-1: Một giải pháp phần mềm gồm cả yêu cầu nghiệp vụ và đặc tính kiến trúc](assets/domain_requirements_and_characteristics.png)

Theo _Fundamentals of Software Architecture_, không phải mọi yêu cầu kỹ thuật đều là đặc tính kiến trúc. Một tiêu chí chỉ thực sự được xếp vào nhóm này khi thỏa mãn đồng thời ba điều kiện:

![Ba tiêu chí nhận diện đặc tính kiến trúc](assets/architectural_characteristics_criteria.png)

| Tiêu chí | Ý nghĩa | Ví dụ minh họa |
| :--- | :--- | :--- |
| **Phi nghiệp vụ** | Nằm ngoài miền nghiệp vụ, mô tả năng lực của hệ thống thay vì logic nghiệp vụ. | Không phải tính năng thanh toán, mà là độ tin cậy của luồng thanh toán. |
| **Tác động cấu trúc** | Buộc cấu trúc kiến trúc phải thay đổi, không chỉ xử lý bằng chi tiết ở tầng mã nguồn. | Một mức **Security** cơ bản có thể xử lý bằng mã hóa trong code, nhưng **Scalability** vượt ngưỡng **Monolith** bắt buộc phải chuyển sang cấu trúc phân tán. |
| **Sống còn với thành công** | Ảnh hưởng trực tiếp đến sự tồn tại và giá trị của sản phẩm. | Hệ thống phải giữ được dữ liệu chính xác và phục vụ ổn định khi tải tăng. |

> [!IMPORTANT]
> **Chọn càng ít đặc tính càng tốt.** Mỗi đặc tính được hỗ trợ đều kéo theo độ phức tạp và chi phí đánh đổi. Một kiến trúc thực tế chỉ nên tập trung vào một số ít đặc tính quan trọng nhất đối với bối cảnh của nó.

---

## Explicit, Implicit và Composite

Đặc tính kiến trúc xuất hiện trong yêu cầu dưới ba dạng khác nhau:

- **Explicit:** Được ghi rõ trong tài liệu yêu cầu hoặc cam kết kinh doanh (ví dụ số lượng người dùng đồng thời dự kiến hoặc SLA cụ thể).
- **Implicit:** Hiếm khi được khách hàng viết thành văn bản nhưng mặc định phải có để hệ thống sống sót, như `availability`, `reliability`, `security`, `maintainability`, `observability` và `modularity`. Kiến trúc sư phải chủ động khai phá nhóm này dựa trên hiểu biết về miền nghiệp vụ.
- **Composite:** Các mục tiêu kinh doanh rộng không thể đo trực tiếp bằng một chỉ số duy nhất mà phải phân rã thành những đặc tính cụ thể hơn. Ví dụ, **Agility** là tổ hợp của `deployability`, `modularity` và `testability`; **User Satisfaction** được cấu thành từ `performance`, `availability`, `fault tolerance`, `testability`, `deployability`, `agility` và `security`.

---

## Ba Nhóm Đặc tính Cốt lõi

Để tránh xem **`-ilities`** như một danh sách tính từ rời rạc, có thể gom chúng thành ba nhóm theo phạm vi tác động.

### Operational Characteristics

Nhóm này mô tả cách hệ thống vận hành dưới tải thực tế và khi xảy ra sự cố:

![Bảng 4-1: Các đặc tính kiến trúc Operational thường gặp](assets/operational_architectural_characteristics.png)

| Đặc tính | Trọng tâm |
| :--- | :--- |
| **Availability** | Tỷ lệ thời gian hệ thống hoạt động bình thường (chẳng hạn 24/7) và khả năng duy trì truy cập cho người dùng. |
| **Performance** | Tốc độ xử lý và `response time`; thường được đánh giá qua `stress testing`, `peak analysis` và các giá trị ngoại lai (`outliers`, `max response time`) thay vì chỉ nhìn vào giá trị trung bình. |
| **Scalability & Elasticity** | **Scalability** là khả năng hệ thống tiếp tục vận hành tốt khi lượng người dùng hoặc request tăng lên; **Elasticity** nhấn mạnh khả năng co giãn tài nguyên linh hoạt theo các đợt tăng đột biến (`spikes`). |
| **Fault Tolerance & Stability** | Khả năng xử lý các điều kiện biên hoặc lỗi hạ tầng (mất mạng, mất điện, dịch vụ phụ thuộc bị chậm) mà không gây sập dây chuyền. |
| **Recoverability & Continuity** | Tốc độ khôi phục hệ thống và dữ liệu sau thảm họa (qua backup, phần cứng dự phòng) và mức độ liên tục của nghiệp vụ trong thời gian khắc phục. |

_Release It!_ nhấn mạnh rằng chi phí sửa lỗi và thời gian downtime khi vận hành thực tế lớn hơn nhiều so với chi phí phát triển ban đầu. Các mẫu thiết kế bảo vệ tính ổn định gồm **Timeouts**, **Circuit Breaker** (ngắt mạch khi điểm tích hợp gặp sự cố), **Bulkheads** (cô lập khoang để tránh hỏng hóc lan truyền) và **Fail Fast**. Bên cạnh đó, phương pháp 12-Factor hiện thực hóa khả năng phục hồi và thay thế nhanh qua **Disposability**: tiến trình khởi động nhanh trong vài giây và tắt máy êm ái (`graceful shutdown`) khi nhận tín hiệu dừng, để không làm mất dữ liệu đang xử lý.

### Structural Characteristics

Nhóm này phản ánh chất lượng tổ chức bên trong của mã nguồn và đơn vị triển khai:

![Bảng 4-2: Các đặc tính kiến trúc Structural](assets/structural_architectural_characteristics.png)

| Đặc tính | Trọng tâm |
| :--- | :--- |
| **Maintainability** | Mức độ dễ dàng khi sửa lỗi, cải tiến và thích nghi với thay đổi. Theo _Clean Architecture_, phần mềm có hai giá trị là **Behavior** và **Structure**, trong đó **Structure** quan trọng hơn vì nó giữ cho phần mềm luôn "mềm" (dễ thay đổi). Mục tiêu tối thượng của kiến trúc là giảm nỗ lực con người cần thiết để xây dựng và bảo trì hệ thống, hạn chế chi phí "đào bới" mã nguồn (`spelunking`) và rủi ro gây lỗi mới khi sửa code. |
| **Modularity, Cohesion & Coupling** | **Modularity** là cách nhóm các thành phần liên quan lại với nhau. **Cohesion** đo mức liên quan nội tại trong một mô-đun (tốt nhất là **Functional Cohesion**); **Coupling** đo sự phụ thuộc giữa các mô-đun; **Connascence** mô tả bản chất ràng buộc, ưu tiên ràng buộc tĩnh (như phụ thuộc tên hoặc kiểu dữ liệu) hơn ràng buộc động (như phụ thuộc thứ tự thực thi hay thời điểm). Ở cấp độ hướng đối tượng, **Law of Demeter** giúp giảm ghép nối giữa các phương thức, thu hẹp giao diện và tăng khả năng che giấu thông tin (`information hiding`). |
| **Testability & Deployability** | Khả năng kiểm thử và phát hành độc lập từng phần nhanh chóng, an toàn. Kiến trúc có **Coupling** cao tạo ra hiệu ứng gợn sóng khi thay đổi, cản trở nghiêm trọng việc tích hợp và triển khai liên tục. Theo _Clean Architecture_, kiến trúc tốt phải độc lập với framework, UI và cơ sở dữ liệu để các quy tắc nghiệp vụ có thể kiểm thử độc lập. |
| **Portability & Configurability** | Khả năng chạy trên nhiều nền tảng hoặc môi trường khác nhau. Phương pháp 12-Factor tách biệt hoàn toàn cấu hình khỏi mã nguồn (lưu trong biến môi trường), quản lý phụ thuộc tường minh và duy trì **Dev/Prod Parity** để môi trường phát triển giống production nhất có thể. |
| **Extensibility & Leverageability** | Mức độ dễ dàng thêm tính năng mới (**Extensibility**) hoặc dùng lại các thành phần chung giữa nhiều sản phẩm (**Leverageability** / **Reuse**). |

### Cross-Cutting Characteristics

Nhóm này cắt ngang nhiều tầng và nhiều chức năng, thường xuất phát từ yêu cầu bảo mật, pháp lý hoặc trải nghiệm người dùng:

![Bảng 4-4: Các đặc tính kiến trúc Cross-Cutting](assets/cross_cutting_architectural_characteristics.png)

| Đặc tính | Trọng tâm |
| :--- | :--- |
| **Security, Authentication, Authorization & Privacy** | Mã hóa dữ liệu lưu trữ và truyền tải, xác minh danh tính, kiểm soát quyền truy cập theo từng tầng và che giấu dữ liệu nhạy cảm ngay cả với quản trị viên nội bộ. |
| **Legal, Auditability & Archivability** | Đáp ứng các quy định như GDPR, HIPAA hay Sarbanes-Oxley (SOX), ràng buộc vùng lưu trữ dữ liệu (`region-based privacy`), lưu vết và xóa dữ liệu theo chu kỳ. |
| **Usability, Accessibility & Supportability** | Mức độ dễ học và hoàn thành mục tiêu của người dùng, khả năng hỗ trợ người khuyết tật, cùng hệ thống logging và giám sát phục vụ gỡ lỗi. |

---

## Đo lường và Quản trị

Vì đặc tính kiến trúc dễ bị diễn giải mơ hồ và suy thoái dần (**structural decay**) khi dự án thêm tính năng, cần gắn chúng với cơ chế định lượng rõ ràng:

- **Đo lường cụ thể:** Không dừng ở giá trị trung bình mà cần kết hợp các chỉ số phản ánh ngoại lệ dưới tải thực tế (như phân vị `latency` hoặc `max response time`).
- **Architectural Quantum:** Một đơn vị triển khai độc lập, có độ gắn kết chức năng cao và ghép nối tĩnh bên ngoài thấp (ví dụ một microservice kèm cơ sở dữ liệu riêng). Nhờ chia theo **Quantum**, phần giao diện khách hàng có thể tối ưu cho `scalability` và `availability`, trong khi phần kế toán hoặc hậu cần (**Back-office**) lại tối ưu cho `security`, `data integrity` và `auditability`.
- **Architectural Fitness Functions:** Các cơ chế kiểm tra tự động nhằm phát hiện sớm khi thay đổi mới làm xói mòn những đặc tính kiến trúc đã cam kết.

> [!NOTE]
> Một đặc tính chỉ thực sự được bảo vệ khi có thước đo rõ ràng và được kiểm tra lặp lại tự động trong quy trình phát triển, thay vì chỉ nằm trong tài liệu thiết kế ban đầu.

---

## Least Worst Architecture và Các Trục Đánh đổi

**First Law** của kiến trúc phần mềm phát biểu rằng mọi thứ trong kiến trúc phần mềm đều là **Trade-off**. Tăng cường bảo mật bằng mã hóa nhiều lớp gần như chắc chắn làm giảm hiệu năng; tăng tính linh hoạt thường đánh đổi với hiệu năng. Mục tiêu thực tế không phải là thiết kế hoàn hảo mà là **Least Worst Architecture** (phương án dung hòa ít tệ nhất giữa các ràng buộc). Hình ảnh chiến hạm Vasa chìm ngay khi hạ thủy vì bị chất quá nhiều súng và boong tàu cho thấy cái giá của việc cố gắng hỗ trợ mọi đặc tính cùng lúc: thiết kế trở nên quá phức tạp và mong manh.

Thay vì ôm đồm, kiến trúc sư nên giới hạn danh sách đặc tính dẫn dắt (thường khoảng 7 đặc tính) và cùng các bên liên quan chốt **Top 3** đặc tính quan trọng nhất để làm kim chỉ nam cho mọi quyết định đánh đổi. Các trục xung đột thường gặp:

| Trục xung đột | Căng thẳng cần cân bằng |
| :--- | :--- |
| **Phân tích sớm vs. Tránh tối ưu sớm** | _Release It!_ nhấn mạnh việc thiết kế cho **Stability** và năng lực chịu tải ngay tại các điểm đòn bẩy kiến trúc từ đầu, vì một thiết kế ổn định cao thường có chi phí triển khai tương đương một thiết kế kém ổn định. Ngược lại, _Continuous Delivery_ cảnh báo hai thái cực: không nên ngây thơ cho rằng mọi vấn đề năng lực sẽ sửa sau, nhưng cũng không nên viết code tối ưu hóa phức tạp sớm làm mất đi sự rõ ràng của mã nguồn khi chưa có bài kiểm thử cụ thể chứng minh giá trị. |
| **Reusability vs. Decoupling** | Tái sử dụng càng nhiều thì phụ thuộc (**Coupling**) càng tăng; ở cấp độ hệ thống, ưu tiên **Maintainability** thường quan trọng hơn tái sử dụng tuyệt đối ở giai đoạn đầu. |
| **Granularity vs. Performance (Local NFR vs. Global NFR)** | Chia nhỏ giúp tăng **Modularity** và **Maintainability**, nhưng lại làm tăng chi phí giao tiếp và độ phức tạp vận hành nếu vượt ngưỡng hợp lý. _Microservice Trade-offs_ chỉ ra một mâu thuẫn đặc thù: điều chỉnh **Granularity** của một microservice để tối ưu **Local NFR** cho riêng nó có thể làm suy giảm mức độ thỏa mãn **Global NFR** của cả hệ thống (ví dụ tăng độ phức tạp giao tiếp mạng). |
| **Service vs. Architecture** | Tách dịch vụ chỉ mang lại lợi ích kiến trúc khi đi kèm ranh giới sạch; nếu không, chúng chỉ trở thành các lời gọi qua mạng đắt đỏ. |

Một điểm dễ gây bất đồng là thuật ngữ. _Continuous Delivery_ vẫn dùng **Non-Functional Requirements** và **Quality Attributes** gắn với phương pháp đánh giá **ATAM** (**Architectural Tradeoff Analysis Method**), trong khi _Fundamentals of Software Architecture_ phản đối cụm "phi chức năng" vì dễ gây hiểu nhầm rằng chúng kém quan trọng. Ngay trong cùng một tổ chức, các nhóm cũng có thể hiểu khác nhau về cùng một từ, nên việc xây dựng **Ubiquitous Language** phải đi trước mọi đánh giá đặc tính.

---

## Liên quan

- [Kiến trúc Phần mềm là Gì và Tư duy của Kiến trúc sư](../00_introduction/01_what_is_architecture.md) — **Architectural Characteristics** là một trong bốn chiều cốt lõi của kiến trúc và là cầu nối chuyển **Business Drivers** thành yêu cầu kỹ thuật.
- [Ba Quy luật Kiến trúc Bất biến](01_laws_of_architecture.md) — áp dụng trực tiếp **First Law** và **Third Law** để lựa chọn và cân bằng các đặc tính xung đột theo bối cảnh.
- [Cohesion, Coupling và Connascence](02_coupling_cohesion_connascence.md) — ba thước đo nền tảng giúp hiện thực hóa nhóm **Structural Characteristics** như **Modularity**, **Maintainability** và **Testability**.

---

[← Back to README](README.md)
