# Architectural Characteristics

## Table of Contents

- [Bản chất và Ba Tiêu chí Nhận diện](#bản-chất-và-ba-tiêu-chí-nhận-diện)
- [Explicit, Implicit và Composite](#explicit-implicit-và-composite)
- [Hai Nhóm Đặc tính Cốt lõi](#hai-nhóm-đặc-tính-cốt-lõi)
- [Đo lường và Quản trị](#đo-lường-và-quản-trị)
- [Các Trục Đánh đổi Cốt lõi](#các-trục-đánh-đổi-cốt-lõi)
- [Liên quan](#liên-quan)

---

## Bản chất và Ba Tiêu chí Nhận diện

Chức năng nghiệp vụ quy định hệ thống _phải làm gì_, còn **Architectural Characteristics** (thường gọi là **`-ilities`**) định nghĩa những phẩm chất ngoài nghiệp vụ quyết định hệ thống vận hành tốt ra sao và tồn tại bền vững thế nào.

Theo _Fundamentals of Software Architecture_, không phải mọi yêu cầu kỹ thuật đều là đặc tính kiến trúc. Một tiêu chí chỉ thực sự được xếp vào nhóm này khi thỏa mãn đồng thời ba điều kiện:

| Tiêu chí                    | Ý nghĩa                                                     | Ví dụ minh họa                                                                                                  |
| :-------------------------- | :---------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------- |
| **Phi nghiệp vụ**           | Nằm ngoài miền nghiệp vụ nhưng định hướng cách thiết kế.    | Không phải tính năng thanh toán, mà là độ tin cậy của luồng thanh toán.                                         |
| **Tác động cấu trúc**       | Buộc cấu trúc hệ thống phải thay đổi để đáp ứng.            | Vượt một ngưỡng `scalability` nhất định không thể giải quyết bằng mẹo code mà phải thay đổi mô hình triển khai. |
| **Sống còn với thành công** | Ảnh hưởng trực tiếp đến sự tồn tại và giá trị của sản phẩm. | Hệ thống phải giữ được dữ liệu chính xác và phục vụ ổn định khi tải tăng.                                       |

> [!IMPORTANT]
> **Chọn càng ít đặc tính càng tốt.** Mỗi đặc tính bổ sung đều kéo theo độ phức tạp và chi phí đánh đổi. Một kiến trúc thực tế chỉ nên tập trung vào một số ít đặc tính quan trọng nhất đối với bối cảnh của nó.

---

## Explicit, Implicit và Composite

Đặc tính kiến trúc xuất hiện trong yêu cầu dưới ba dạng khác nhau:

- **Explicit:** Được nêu rõ trong tài liệu yêu cầu hoặc cam kết kinh doanh (chẳng hạn lượng người dùng đồng thời dự kiến hoặc mục tiêu thời gian phản hồi).
- **Implicit:** Hiếm khi được viết thành văn bản nhưng là điều kiện tiên quyết để hệ thống sống sót (như `availability`, `reliability`, `security`). Kiến trúc sư phải tự khai phá nhóm này dựa trên hiểu biết về miền nghiệp vụ.
- **Composite:** Các mục tiêu kinh doanh rộng không thể đo trực tiếp mà phải phân rã thành những đặc tính cụ thể hơn. Ví dụ, **Agility** chỉ đo lường được khi tách thành `deployability`, `modularity` và `testability`.

---

## Hai Nhóm Đặc tính Cốt lõi

Để tránh xem **`-ilities`** như một danh sách tính từ rời rạc, ta có thể gom chúng thành hai nhóm chính:

### Operational Characteristics

Nhóm này mô tả cách hệ thống vận hành dưới tải thực tế và khi xảy ra sự cố:

| Đặc tính                             | Trọng tâm                                                                             |
| :----------------------------------- | :------------------------------------------------------------------------------------ |
| **Availability & Reliability**       | Duy trì khả năng phục vụ liên tục và vận hành đáng tin cậy theo thời gian.            |
| **Fault Tolerance & Recoverability** | Ngăn sự cố cục bộ lan thành sụp đổ dây chuyền và khôi phục nhanh sau lỗi.             |
| **Performance & Scalability**        | Đáp ứng nhanh về `latency`, `throughput` và mở rộng được năng lực xử lý khi tải tăng. |
| **Disposability**                    | Khởi động nhanh và dừng an toàn để thay thế phiên bản hoặc co giãn linh hoạt.         |

### Structural Characteristics

Nhóm này phản ánh chất lượng tổ chức bên trong của mã nguồn và đơn vị triển khai:

| Đặc tính                            | Trọng tâm                                                                           |
| :---------------------------------- | :---------------------------------------------------------------------------------- |
| **Modularity**                      | Chia tách hệ thống thành các phần có ranh giới logic rõ ràng.                       |
| **Maintainability & Extensibility** | Dễ chỉnh sửa, bổ sung tính năng mà không tạo ra hiệu ứng lan truyền ngoài ý muốn.   |
| **Deployability & Testability**     | Có thể kiểm thử và phát hành độc lập từng phần nhanh chóng và an toàn.              |
| **Portability**                     | Giảm phụ thuộc cứng vào môi trường thực thi cụ thể nhờ tách cấu hình khỏi mã nguồn. |

---

## Đo lường và Quản trị

Vì đặc tính kiến trúc dễ bị diễn giải mơ hồ và suy thoái dần (**structural decay**) khi dự án thêm tính năng, cần gắn chúng với cơ chế định lượng rõ ràng:

- **Đo lường cụ thể:** Không dừng ở giá trị trung bình mà cần kết hợp các chỉ số phản ánh ngoại lệ dưới tải thực tế (như phân vị `latency`).
- **Architectural Quantum:** Xác định phạm vi vận hành độc lập mà một bộ đặc tính áp dụng, tránh ép toàn hệ thống gánh cùng một chuẩn chất lượng đắt đỏ.
- **Architectural Fitness Functions:** Các cơ chế kiểm tra tự động nhằm phát hiện sớm khi thay đổi mới làm xói mòn những đặc tính kiến trúc đã cam kết.

> [!NOTE]
> Một đặc tính chỉ thực sự được bảo vệ khi có thước đo rõ ràng và được kiểm tra lặp lại tự động trong quy trình phát triển, thay vì chỉ nằm trong tài liệu thiết kế ban đầu.

---

## Các Trục Đánh đổi Cốt lõi

Theo **First Law** và **Third Law**, các đặc tính kiến trúc luôn tương tác và xung đột với nhau trên một dải quang phổ:

| Trục xung đột                   | Căng thẳng cần cân bằng                                                                                                                                                    |
| :------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Phân tích sớm vs. Trì hoãn**  | Cần xác định sớm những đặc tính định hình cấu trúc khó đảo ngược, nhưng không nên khóa chặt chi tiết công nghệ trước khi có đủ thông tin.                                  |
| **Reusability vs. Decoupling**  | Tái sử dụng càng nhiều thì phụ thuộc (**Coupling**) càng tăng; ở cấp độ hệ thống, ưu tiên **Maintainability** thường quan trọng hơn tái sử dụng tuyệt đối ở giai đoạn đầu. |
| **Granularity vs. Performance** | Chia nhỏ giúp tăng **Modularity** và **Maintainability**, nhưng lại làm tăng chi phí giao tiếp và độ phức tạp vận hành nếu vượt ngưỡng hợp lý.                             |
| **Service vs. Architecture**    | Tách dịch vụ chỉ mang lại lợi ích kiến trúc khi đi kèm ranh giới sạch; nếu không, chúng chỉ trở thành các lời gọi qua mạng đắt đỏ.                                         |

---

## Liên quan

- [Kiến trúc Phần mềm là Gì và Tư duy của Kiến trúc sư](../00_introduction/01_what_is_architecture.md) — **Architectural Characteristics** là một trong bốn chiều cốt lõi của kiến trúc và là cầu nối chuyển **Business Drivers** thành yêu cầu kỹ thuật.
- [Ba Quy luật Kiến trúc Bất biến](01_laws_of_architecture.md) — áp dụng trực tiếp **First Law** và **Third Law** để lựa chọn và cân bằng các đặc tính xung đột theo bối cảnh.
- [Cohesion, Coupling và Connascence](02_coupling_cohesion_connascence.md) — ba thước đo nền tảng giúp hiện thực hóa nhóm **Structural Characteristics** như **Modularity**, **Maintainability** và **Testability**.

---

[← Back to README](README.md)
