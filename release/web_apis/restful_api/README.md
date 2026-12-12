# RESTful API: Từ Kiến trúc đến Thực tiễn

REST (Representational State Transfer) là một **Architectural Style** cho các hệ phân tán, được Roy Fielding định nghĩa năm 2000 như một tập ràng buộc có chủ đích nhằm tái tạo những tính chất đã giúp Web mở rộng tới quy mô Internet: khả năng mở rộng, triển khai độc lập giữa nhiều tổ chức, khả năng quan sát và tiến hóa lâu dài. REST không phải là một giao thức, một chuẩn RFC hay một định dạng dữ liệu; nó là cách đặt ràng buộc lên kiến trúc, còn HTTP và JSON chỉ là những phương tiện hiện thực hóa phổ biến nhất. Phân nhánh tài liệu này đi từ câu hỏi REST là gì và vì sao nó tồn tại, qua sáu ràng buộc cốt lõi và nền tảng HTTP, tới các quy ước thiết kế thực tế, lịch sử hình thành qua hơn hai thập kỷ, và cuối cùng là Trade-off khi lựa chọn REST so với SOAP, GraphQL hay gRPC.

---

## Tổng quan: REST là gì và vì sao nó tồn tại

Bài mở đầu đặt REST vào bối cảnh Web đầu thập niên 1990 — thời điểm mạng lưới này phình to quá nhanh với sự bùng nổ của trình duyệt, máy chủ trung gian và các tổ chức tham gia độc lập, vượt ngoài tầm kiểm soát của bất kỳ mô hình quy hoạch tập trung nào. Dựa trên luận án tiến sĩ của Roy Fielding, tài liệu giải thích vì sao REST ra đời như một khuôn mẫu kiến trúc giúp Web trụ vững ở quy mô toàn cầu, chứ không phải một giao thức mới được tạo ra để thay thế SOAP. Qua bài này, bạn sẽ nắm được định nghĩa **Architectural Style**, ý nghĩa tên gọi **Representational State Transfer**, bộ ba khái niệm **Resource** – **Representation** – **State**, cũng như khoảng cách giữa REST nguyên bản và thứ mà ngành công nghiệp thường gọi là **RESTful API**. [Xem chi tiết REST là gì và Vì sao nó Tồn tại](./01_what_is_rest.md).

---

## Sáu ràng buộc của REST

REST được xây dựng bằng cách lần lượt thêm ràng buộc vào một kiến trúc không có ràng buộc nào, mỗi ràng buộc loại bỏ một mức tự do để đổi lấy một tính chất mong muốn. Bài này đi qua **Client-Server**, **Stateless**, **Cache**, **Uniform Interface**, **Layered System** và ràng buộc tùy chọn **Code-on-Demand**, kèm theo bốn ràng buộc con của Uniform Interface: định danh resource, thao tác qua representation, thông điệp tự mô tả và HATEOAS. Điểm cốt lõi là không có ràng buộc nào miễn phí: mỗi tính chất đạt được đều đi kèm một chi phí về hiệu năng, độ phức tạp hoặc khả năng kiểm soát. [Xem chi tiết Sáu Ràng buộc của REST](./02_rest_constraints.md).

---

## Nền tảng HTTP của RESTful API

REST không bắt buộc phải dùng HTTP, nhưng HTTP là giao thức hiện thực hóa Uniform Interface đầy đủ nhất và là nền tảng của gần như toàn bộ RESTful API trong thực tế. Bài này giải thích ngữ nghĩa của **Method** (safe và idempotent), hệ thống **Status Code**, cơ chế **Content Negotiation**, **Conditional Request** và **Caching**, cùng khái niệm **Self-descriptive Message**. Mục tiêu là phân biệt rõ đâu là kiến trúc REST, đâu là giao thức HTTP, và vì sao việc dùng đúng ngữ nghĩa HTTP lại quan trọng hơn việc đặt tên endpoint cho đẹp. [Xem chi tiết Nền tảng HTTP của RESTful API](./03_http_foundation.md).

---

## Thiết kế RESTful API trong thực tế

REST không quy định hình dạng URI, cách đánh version hay định dạng lỗi; những thứ đó đến từ quy ước cộng đồng và khuyến nghị của các nhà cung cấp lớn. Bài này tổng hợp các quy ước phổ biến nhất: đặt tên **Resource** và URI, ánh xạ method với CRUD, chọn status code, versioning, pagination, filtering, error response theo **Problem Details**, **Idempotency-Key** và caching. Điều quan trọng là phân biệt ba tầng: quy ước được RFC quy định, khuyến nghị của vendor, và thói quen không có hiệu lực chuẩn, để tránh biến một bài blog thành luật. [Xem chi tiết Thiết kế RESTful API trong Thực tế](./04_design_conventions.md).

---

## Lịch sử RESTful API

Lịch sử của REST không phải một đường thẳng từ lý thuyết đến thực hành, mà là ba lớp chồng lên nhau: ý tưởng kiến trúc năm 2000, quá trình chuẩn hóa HTTP kéo dài từ 1996 đến 2022, và thực hành công nghiệp từ khoảng 2005 đến nay. Bài này kể lại hành trình đó qua các mốc chính: HTTP/1.0 và 1.1, CGI, XML-RPC, SOAP/WSDL/`WS-*`, luận án Fielding, Web 2.0, AJAX, JSON, Rails, Richardson Maturity Model, OpenAPI, microservices, GraphQL, gRPC và các bản RFC HTTP hiện đại. Mục tiêu không phải ghi nhớ ngày tháng, mà là hiểu vì sao mỗi thế hệ công cụ lại xuất hiện để giải quyết áp lực của thời đại nó. [Xem chi tiết Lịch sử RESTful API](./05_history.md).

---

## Trade-off và giới hạn của RESTful API

REST là lựa chọn mặc định cho phần lớn public API, nhưng không phải câu trả lời phổ quát. Bài cuối phân tích chi phí của từng ràng buộc, so sánh REST với **SOAP**, **GraphQL** và **gRPC**, chỉ ra những bài toán mà REST không phải lựa chọn tốt nhất, và điểm lại các hiểu lầm phổ biến như "REST là JSON", "REST là CRUD" hay "REST đã chết". Cách tiếp cận là chọn theo lực tác động của bài toán, không theo mức độ phổ biến của công nghệ. [Xem chi tiết Trade-off và Giới hạn của RESTful API](./06_tradeoffs.md).

---

[← Quay lại Web APIs](../README.md)
