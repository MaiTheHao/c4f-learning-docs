# Trade-off và Giới hạn của RESTful API

## Table of Contents

- [REST không miễn phí](#rest-không-miễn-phí)
- [Chi phí của từng ràng buộc](#chi-phí-của-từng-ràng-buộc)
- [REST và SOAP](#rest-và-soap)
- [REST và GraphQL](#rest-và-graphql)
- [REST và gRPC](#rest-và-grpc)
- [Khi nào không nên dùng REST](#khi-nào-không-nên-dùng-rest)
- [Những hiểu lầm phổ biến](#những-hiểu-lầm-phổ-biến)
- [Tổng kết](#tổng-kết)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## REST không miễn phí

REST thường được trình bày như "cách đơn giản để làm API". Điều đó đúng trong nhiều trường hợp, nhưng chỉ khi bài toán khớp với các giả định của REST. REST được thiết kế cho các hệ phân tán hypermedia sống lâu, nơi client và server thuộc nhiều tổ chức khác nhau. Khi bài toán lệch khỏi giả định đó, cái giá của REST có thể lớn hơn lợi ích.

Bài này không nhằm chứng minh REST là lựa chọn tồi. Mục tiêu là đặt REST cạnh các lựa chọn khác trên cùng một mặt phẳng Trade-off, để quyết định dựa trên lực tác động của bài toán thay vì mức độ phổ biến của công nghệ.

---

## Chi phí của từng ràng buộc

Mỗi ràng buộc trong REST mua một tính chất bằng một cái giá. Bảng dưới đây tóm tắt những cái giá thường bị bỏ qua:

| Ràng buộc | Lợi ích | Cái giá thực tế |
| :--- | :--- | :--- |
| **Client-Server** | Tách giao diện khỏi dữ liệu, tiến hóa độc lập | Phải duy trì giao diện mạng; client và server có thể lệch phiên bản |
| **Stateless** | Dễ scale, dễ quan sát, dễ phục hồi | Request lớn hơn; xác thực lặp lại; khó thu hồi token tức thời |
| **Cache** | Giảm độ trễ, giảm tải | Dữ liệu cũ; cần vô hiệu hóa đúng; debug khó |
| **Uniform Interface** | Đơn giản hóa, tăng khả năng tiến hóa | Kém hiệu quả cho tương tác không phải hypermedia; dễ lạm dụng method |
| **Layered System** | Cô lập, cân bằng tải, bảo mật biên | Thêm độ trễ; thêm tầng vận hành; khó trace |
| **HATEOAS** | Client không phụ thuộc URI; tiến hóa linh hoạt | Client phức tạp hơn; thêm round-trip; tooling kém; ít người dùng |

Điểm quan trọng là các chi phí này **cộng dồn**. Một API vừa stateless, vừa layered, vừa HATEOAS sẽ có nhiều round-trip và overhead hơn một API RPC tối giản. Đổi lại, nó có khả năng tiến hóa và mở rộng tốt hơn. Không có câu trả lời đúng cho mọi trường hợp.

---

## REST và SOAP

SOAP không phải "REST phiên bản cũ". Nó là một mô hình tích hợp khác, với những điểm mạnh riêng.

| Tiêu chí | RESTful API | SOAP/`WS-*` |
| :--- | :--- | :--- |
| **Định dạng** | JSON, XML, HTML, tùy media type | XML envelope cố định |
| **Hợp đồng** | OpenAPI tùy chọn, thường mô tả sau | WSDL mô tả trước, sinh stub |
| **Giao thức** | Thường HTTP | HTTP, SMTP, JMS, nhiều transport khác |
| **Caching** | Tận dụng HTTP cache | Hạn chế, thường không cache được |
| **Bảo mật** | TLS, OAuth, API key | WS-Security, SAML, WS-Policy |
| **Giao dịch phân tán** | Không có chuẩn tích hợp | WS-AtomicTransaction, WS-ReliableMessaging |
| **Tooling** | Nhẹ, đa dạng | Nặng, phụ thuộc stack |
| **Phù hợp** | Public API, mobile, tích hợp đối tác | Doanh nghiệp legacy, hợp đồng chặt, yêu cầu `WS-*` |

SOAP mạnh ở những nơi cần hợp đồng hình thức, bảo mật cấp thông điệp, giao dịch phân tán và tương thích với hệ thống cũ. REST mạnh ở nơi cần đơn giản, cache, throughput và tích hợp nhanh. Trong nhiều doanh nghiệp, cả hai cùng tồn tại: SOAP cho hệ thống lõi, REST cho lớp API mới.

Điều không nên làm là chọn REST chỉ vì nó "hiện đại", rồi tự xây dựng lại WS-Security, WS-ReliableMessaging và hợp đồng dịch vụ bằng tay. Nếu bài toán thực sự cần những thứ đó, SOAP hoặc một giải pháp messaging chuyên dụng có thể là lựa chọn tốt hơn.

---

## REST và GraphQL

GraphQL ra đời để giải quyết một điểm yếu cụ thể của REST: client không kiểm soát được hình dạng dữ liệu trả về. Với REST, mỗi endpoint trả một representation cố định; client cần ít dữ liệu thì bị **over-fetching**, cần nhiều dữ liệu thì phải gọi nhiều endpoint và bị **under-fetching**.

| Tiêu chí | REST | GraphQL |
| :--- | :--- | :--- |
| **Truy vấn** | Nhiều endpoint, mỗi endpoint một shape | Một endpoint, client chọn field |
| **Over-fetching** | Thường gặp | Giảm mạnh |
| **Round-trip** | Có thể nhiều | Thường một request cho một graph |
| **Caching** | HTTP cache tự nhiên | Khó cache theo URL; cần persisted query hoặc cache riêng |
| **Versioning** | URI/header version | Schema tiến hóa, deprecated field |
| **Phân quyền** | Theo endpoint | Theo field, phức tạp hơn |
| **Real-time** | WebSocket hoặc SSE riêng | Subscription tích hợp |
| **Độ phức tạp** | Thấp đến trung bình | Cao hơn ở server và query planner |

GraphQL phù hợp khi:

- Có nhiều loại client (web, mobile, partner) với nhu cầu dữ liệu khác nhau.
- Dữ liệu có quan hệ phức tạp, cần lấy theo đồ thị trong một round-trip.
- Frontend cần lặp nhanh mà không chờ backend thêm endpoint.
- Cần subscription cho dữ liệu thời gian thực.

Cái giá của GraphQL:

- **Query complexity**: client có thể gửi truy vấn sâu, gây quá tải; cần giới hạn depth, complexity và rate limit.
- **N+1 resolver**: dễ xảy ra nếu không dùng DataLoader hoặc batch.
- **Caching**: mất lợi ích cache theo URL của HTTP; cần giải pháp bổ sung.
- **Authorization**: phân quyền theo field phức tạp hơn theo endpoint.
- **Observability**: một endpoint duy nhất làm khó theo dõi theo tài nguyên.

GraphQL không thay thế REST cho mọi bài toán. Với API công khai đơn giản, REST thường dễ hiểu, dễ cache và dễ vận hành hơn.

---

## REST và gRPC

gRPC là hệ thống RPC của Google, dùng **Protocol Buffers** làm IDL nhị phân, chạy trên HTTP/2 và sinh client/server stub cho nhiều ngôn ngữ. Nó được thiết kế cho giao tiếp service-to-service hiệu năng cao.

| Tiêu chí | REST/JSON | gRPC |
| :--- | :--- | :--- |
| **Payload** | Text (JSON), dễ đọc | Binary (protobuf), nhỏ và nhanh |
| **Transport** | HTTP/1.1, HTTP/2, HTTP/3 | HTTP/2 (chủ yếu) |
| **Streaming** | Hạn chế, cần WebSocket/SSE | Client streaming, server streaming, bidirectional |
| **Hợp đồng** | OpenAPI tùy chọn | `.proto` bắt buộc, sinh code |
| **Đa ngôn ngữ** | Tốt, nhưng không đồng nhất | Rất tốt, codegen chuẩn |
| **Browser** | Hỗ trợ native | Cần gRPC-Web hoặc proxy |
| **Debug** | Dễ đọc bằng mắt | Cần tooling giải mã |
| **Phù hợp** | Public API, tích hợp đối tác | Nội bộ, low latency, high throughput |

gRPC phù hợp khi:

- Giao tiếp nội bộ giữa các microservice, nơi hiệu năng và độ trễ quan trọng.
- Cần streaming hai chiều hoặc truyền dữ liệu lớn.
- Nhiều ngôn ngữ cùng tham gia, cần hợp đồng kiểu mạnh.
- Payload lớn và băng thông là chi phí đáng kể.

Cái giá của gRPC:

- **Browser support** hạn chế; cần gRPC-Web, proxy hoặc một lớp REST ở biên.
- **Debug khó hơn** vì payload nhị phân.
- **Hợp đồng chặt** làm thay đổi schema khó hơn; cần quy trình versioning nghiêm ngặt.
- **Hạ tầng** phải hỗ trợ HTTP/2 và load balancing phù hợp.

Trong kiến trúc thực tế, một mô hình phổ biến là **REST ở biên, gRPC ở trong**: client bên ngoài dùng REST/JSON, các service nội bộ dùng gRPC. Đây là cách tận dụng ưu điểm của cả hai mà không ép một công nghệ làm mọi việc.

---

## Khi nào không nên dùng REST

REST không phải lựa chọn tốt nhất cho mọi bài toán. Một số trường hợp nên cân nhắc giải pháp khác:

| Bài toán | Lựa chọn phù hợp hơn | Lý do |
| :--- | :--- | :--- |
| Giao tiếp hai chiều thời gian thực | WebSocket, SSE | REST là request/response, không phù hợp push liên tục |
| RPC nội bộ hiệu năng cao | gRPC | Nhị phân, streaming, hợp đồng kiểu mạnh |
| Client cần tự chọn shape dữ liệu | GraphQL | Giảm over/under-fetching, một round-trip |
| Xử lý bất đồng bộ, event-driven | Message broker (Kafka, RabbitMQ) | REST không phải mô hình event |
| Truyền file lớn, streaming | Object storage, tus, S3 multipart | HTTP API thông thường không tối ưu |
| Cache tĩnh toàn cầu | CDN + static file | Không cần logic API |
| Hệ thống legacy dùng `WS-*` | SOAP/`WS-*` | Tương thích hợp đồng và bảo mật hiện có |

Điều quan trọng là không chọn công nghệ theo cảm tính. Hãy liệt kê lực tác động: độ trễ, throughput, tính nhất quán, khả năng tiến hóa, kỹ năng đội ngũ, hạ tầng hiện có. REST thường thắng ở public API vì nó giảm ma sát với HTTP, cache và proxy. Nó thường thua ở giao tiếp nội bộ hiệu năng cao hoặc bài toán event-driven.

---

## Những hiểu lầm phổ biến

**"REST là JSON."** Sai. JSON chỉ là một representation format. REST có thể dùng XML, HTML, Protocol Buffers hoặc bất kỳ media type nào.

**"REST là CRUD."** Sai. CRUD là một tập con của các thao tác thường gặp. REST bao gồm cả hành động, tìm kiếm, streaming và các tương tác không map trực tiếp vào bốn thao tác cơ bản.

**"REST là HTTP."** Sai. HTTP là giao thức phổ biến nhất hiện thực hóa REST, nhưng REST không bắt buộc HTTP. Fielding nói rõ REST không giới hạn giao tiếp vào một giao thức cụ thể.

**"Stateless nghĩa là không được dùng cookie hay token."** Sai. Stateless nghĩa là server không dựa vào context lưu giữa các request. Token gửi kèm mỗi request vẫn tương thích.

**"HATEOAS là tùy chọn."** Theo Fielding, không. HATEOAS là điều kiện tiên quyết để gọi một API là REST. Trong thực hành công nghiệp, nó thường bị bỏ qua, nhưng khi đó nên gọi là HTTP API thay vì REST API.

**"Càng nhiều endpoint càng RESTful."** Sai. Số lượng endpoint không nói lên mức độ REST. Điều quan trọng là resource được mô hình hóa đúng, method được dùng đúng ngữ nghĩa và giao diện thống nhất.

**"REST đã chết."** Dữ liệu không ủng hộ. Khảo sát State of the API 2025 của Postman cho thấy REST xuất hiện ở khoảng 93% đội ngũ, trong khi GraphQL khoảng 33%, webhooks khoảng 50% và gRPC thấp hơn đáng kể. Các style khác bổ sung, không thay thế.

**"REST luôn đơn giản hơn."** Không hẳn. Với một bài toán cần truy vấn dữ liệu phức tạp, GraphQL có thể đơn giản hơn cho client. Với giao tiếp nội bộ hiệu năng cao, gRPC có thể đơn giản hơn về hợp đồng và streaming. "Đơn giản" phụ thuộc vào phía nào đang gánh độ phức tạp.

---

## Tổng kết

- REST là một gói Trade-off, không phải một bộ tính năng miễn phí.
- Stateless, Cache, Uniform Interface, Layered System và HATEOAS đều có chi phí riêng; càng nhiều ràng buộc, hệ thống càng tiến hóa tốt nhưng càng phức tạp và kém hiệu quả trong ngắn hạn.
- SOAP vẫn phù hợp cho một số bài toán doanh nghiệp; GraphQL phù hợp cho truy vấn do client định hình; gRPC phù hợp cho RPC nội bộ hiệu năng cao.
- REST vẫn là mặc định cho public HTTP API, nhưng không phải lựa chọn phổ quát.
- Câu hỏi đúng là "bài toán này cần tính chất gì, và tôi sẵn sàng trả giá nào?", không phải "công nghệ nào đang thịnh hành?".

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [Fielding, *REST APIs must be hypertext-driven* (2008)](https://roy.gbiv.com/untangled/2008/rest-apis-must-be-hypertext-driven) | HATEOAS, giới hạn của REST, quan điểm về mục đích sử dụng |
| [Fowler, *Richardson Maturity Model* (2010)](https://martinfowler.com/articles/richardsonMaturityModel.html) | Các mức thực hành và giới hạn của mô hình |
| [Postman, *State of the API 2025*](https://www.postman.com/state-of-api/2025/) | Dữ liệu adoption REST, GraphQL, gRPC |
| [GraphQL Foundation](https://graphql.org/learn/) | Mô hình truy vấn, subscription, trade-off |
| [gRPC Documentation](https://grpc.io/docs/what-is-grpc/introduction/) | RPC nhị phân, HTTP/2, streaming |
| [W3C SOAP 1.2](https://www.w3.org/TR/soap12-part1/) | Mô hình messaging và `WS-*` |

---

## Liên quan

* [Sáu Ràng buộc của REST](./02_rest_constraints.md) — cùng trục **cái giá của ràng buộc**: bài kia giải thích từng ràng buộc, bài này đặt chúng lên bàn cân với các lựa chọn khác.
* [Thiết kế RESTful API trong Thực tế](./04_design_conventions.md) — cùng câu hỏi **chọn quy ước nào**: Trade-off ở đây quyết định quy ước nào đáng theo, quy ước nào chỉ là thói quen.
* [Lịch sử RESTful API](./05_history.md) — cùng trục **vì sao các lựa chọn thay thế xuất hiện**: lịch sử cho thấy GraphQL và gRPC ra đời để giải quyết áp lực cụ thể, không phải để thay thế REST.

---

[← Back to README](README.md)
