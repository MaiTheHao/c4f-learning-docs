# gRPC là gì và Vì sao nó Tồn tại

## Table of Contents

- [Bài toán: gọi hàm từ xa trong hệ phân tán](#bài-toán-gọi-hàm-từ-xa-trong-hệ-phân-tán)
- [gRPC là gì](#grpc-là-gì)
- [Bốn kiểu RPC](#bốn-kiểu-rpc)
- [Lịch sử: từ Stubby đến CNCF](#lịch-sử-từ-stubby-đến-cncf)
- [gRPC không phải là gì](#grpc-không-phải-là-gì)
- [Khi nào gRPC tỏa sáng](#khi-nào-grpc-tỏa-sáng)
- [Tổng kết](#tổng-kết)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## Bài toán: gọi hàm từ xa trong hệ phân tán

Khi một hệ thống tách thành nhiều service, các service phải gọi nhau. Cách tự nhiên nhất là mô phỏng lời gọi hàm: client gọi một phương thức trên server ở xa như thể phương thức đó nằm trong cùng tiến trình. Ý tưởng này có từ lâu, được hiện thực hóa qua **RPC (Remote Procedure Call)** và các công nghệ như XML-RPC, SOAP, CORBA hay Java RMI.

REST/JSON trở thành mặc định cho API công khai vì nó đơn giản, dễ đọc, dễ cache và tương thích rộng. Nhưng khi dùng REST/JSON cho giao tiếp nội bộ giữa hàng chục hoặc hàng trăm service, một số giới hạn xuất hiện:

- **Payload text** lớn hơn nhị phân, tốn băng thông và CPU để parse.
- **Hợp đồng lỏng**: OpenAPI là tùy chọn, không bắt buộc; client và server dễ lệch schema.
- **HTTP/1.1** chỉ xử lý một request tại một thời điểm trên mỗi kết nối, gây head-of-line blocking.
- **Streaming** không tự nhiên; muốn streaming phải dùng WebSocket, SSE hoặc chunked encoding.
- **Nhiều round-trip** cho các thao tác cần nhiều tài nguyên liên quan.

RPC hiện đại giải quyết những vấn đề này bằng hợp đồng kiểu mạnh, payload nhị phân và transport hỗ trợ multiplexing. gRPC là một trong những hiện thực thành công nhất của hướng tiếp cận đó.

---

## gRPC là gì

gRPC là một framework **RPC** mã nguồn mở do Google phát triển. Client có thể gọi một phương thức trên server ở xa như gọi một hàm local; thư viện gRPC lo phần đóng gói, truyền tải, serialization và xử lý lỗi.

Ba thành phần cốt lõi:

| Thành phần | Vai trò |
| :--- | :--- |
| **Protocol Buffers** | Ngôn ngữ định nghĩa giao diện (IDL) và định dạng serialization nhị phân mặc định. |
| **HTTP/2** | Transport cung cấp multiplexing, header compression, flow control và streaming. |
| **Code generation** | Từ file `.proto`, `protoc` sinh client stub và server skeleton cho nhiều ngôn ngữ. |

Một service được định nghĩa trong file `.proto`:

```protobuf
service OrderService {
  rpc GetOrder(GetOrderRequest) returns (Order);
  rpc WatchOrders(WatchOrdersRequest) returns (stream Order);
}

message GetOrderRequest {
  string id = 1;
}

message Order {
  string id = 1;
  string status = 2;
}
```

Từ định nghĩa này, gRPC sinh ra code cho client và server. Client gọi `GetOrder` như một phương thức; server implement interface tương ứng. Hợp đồng nằm trong `.proto`, không nằm trong tài liệu rời rạc.

Các khái niệm vận hành quan trọng:

- **Channel**: kết nối logic đến `host:port`, dùng để tạo stub. Channel quản lý kết nối HTTP/2 bên dưới.
- **Stub**: đối tượng client sinh từ `.proto`, cung cấp các phương thức RPC.
- **Metadata**: cặp key-value gửi kèm mỗi call, dùng cho auth, tracing, correlation ID.
- **Deadline**: thời hạn tối đa cho một call; hết hạn trả `DEADLINE_EXCEEDED`.
- **Status code**: bộ mã lỗi chuẩn của gRPC, không dùng HTTP status code trực tiếp.
- **Interceptor**: middleware chạy quanh mỗi call, dùng cho logging, auth, metrics, retry.

---

## Bốn kiểu RPC

gRPC hỗ trợ bốn kiểu gọi, tương ứng với bốn cách kết hợp request và response:

| Kiểu | Request | Response | Ví dụ |
| :--- | :--- | :--- | :--- |
| **Unary** | Một message | Một message | `GetOrder(id)` |
| **Server streaming** | Một message | Nhiều message | `WatchOrders()` trả về stream thay đổi |
| **Client streaming** | Nhiều message | Một message | Upload nhiều chunk, trả về kết quả tổng hợp |
| **Bidirectional streaming** | Nhiều message | Nhiều message | Chat, telemetry, điều khiển real-time |

Điểm khác biệt so với REST là streaming là **first-class**. Không cần WebSocket hay chunked encoding thủ công; stream nằm trong hợp đồng RPC và được HTTP/2 hỗ trợ trực tiếp.

---

## Lịch sử: từ Stubby đến CNCF

gRPC không ra đời từ khoảng trống. Nó là phiên bản mã nguồn mở của **Stubby**, hạ tầng RPC nội bộ của Google được dùng hơn một thập kỷ để nối các service trong data center. Stubby rất hiệu quả nhưng gắn chặt với hạ tầng Google và không dựa trên chuẩn công khai, nên khó open-source nguyên trạng.

Khi SPDY, HTTP/2 và các chuẩn mạng mở trưởng thành, Google quyết định xây lại Stubby trên nền tảng chuẩn và công bố **gRPC** vào ngày **26 tháng 2 năm 2015**, cùng với **proto3**. Phiên bản 1.0 đạt trạng thái production-ready vào tháng 8 năm 2016. gRPC gia nhập **CNCF** năm 2017 ở mức **Incubating** và vẫn được liệt kê ở mức đó.

Các mốc chính:

| Thời điểm | Sự kiện |
| :--- | :--- |
| Đầu thập niên 2000 | Stubby được Google sử dụng nội bộ; Stubby 1 khoảng 2005. |
| 26/02/2015 | gRPC được open-source, dựa trên HTTP/2 và Protocol Buffers. |
| 08/2016 | gRPC 1.0, sẵn sàng cho production. |
| 16/02/2017 | gRPC gia nhập CNCF ở mức Incubating. |

---

## gRPC không phải là gì

Hiểu đúng gRPC quan trọng không kém hiểu nó là gì:

- **Không phải API browser-native.** Trình duyệt không cho phép truy cập frame và trailer của HTTP/2, nên gRPC thuần không gọi trực tiếp từ JavaScript. Giải pháp là **gRPC-Web** qua proxy, hoặc transcoding sang HTTP/JSON.
- **Không thay thế mọi REST API.** REST vẫn tốt hơn cho API công khai, tài nguyên có thể cache, client đa dạng và yêu cầu dễ debug bằng mắt.
- **Không chỉ là "REST nhanh hơn".** gRPC có mô hình hợp đồng, status code, streaming và codegen riêng; nó không chỉ thay JSON bằng protobuf.
- **Không phải message broker.** gRPC là RPC đồng bộ hoặc streaming; nó không thay thế Kafka/RabbitMQ cho event-driven, lưu trữ hoặc replay.
- **Không schema-less.** `.proto` là hợp đồng bắt buộc; thay đổi schema cần quy trình tương thích.

---

## Khi nào gRPC tỏa sáng

gRPC phù hợp nhất khi bài toán có các đặc điểm sau:

- **Service-to-service nội bộ**: microservices, service mesh, backend phân tán.
- **Hợp đồng kiểu mạnh**: nhiều đội, nhiều ngôn ngữ, cần sinh code và kiểm tra kiểu.
- **Độ trễ thấp, throughput cao**: payload nhị phân, multiplexing, ít overhead.
- **Streaming**: server push, upload nhiều chunk, bidirectional real-time giữa service.
- **Polyglot**: client Java, Go, Python, C++, .NET cùng gọi một service.
- **Mobile backend**: ứng dụng native có thể dùng gRPC trực tiếp, dù cần cân nhắc kích thước và tooling.

gRPC không phù hợp khi:

- Client là trình duyệt và không có proxy gRPC-Web.
- API công khai cần cache, CDN, curl và debug bằng mắt.
- Bài toán chỉ là CRUD đơn giản.
- Hệ thống cần event-driven, replay, nhiều consumer độc lập.
- Đội ngũ chưa có kinh nghiệm với protobuf, HTTP/2 và hạ tầng LB tương ứng.

---

## Tổng kết

- gRPC là framework RPC dùng Protocol Buffers làm IDL và HTTP/2 làm transport.
- Nó giải quyết bài toán giao tiếp service-to-service về hợp đồng, hiệu năng và streaming.
- Bốn kiểu RPC: unary, server streaming, client streaming, bidirectional streaming.
- gRPC xuất phát từ Stubby, open-source năm 2015, đạt 1.0 năm 2016, gia nhập CNCF năm 2017.
- gRPC không phải API browser-native, không thay thế mọi REST API và không phải message broker.
- gRPC tỏa sáng ở nội bộ hệ phân tán; REST vẫn là lựa chọn mặc định cho public API.

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [gRPC Documentation: Introduction](https://grpc.io/docs/what-is-grpc/introduction/) | Định nghĩa, service, stub, code generation |
| [gRPC Documentation: Core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/) | Bốn kiểu RPC, channel, metadata, deadline, status |
| [gRPC Blog: gRPC Motivation and Design Principles](https://grpc.io/blog/principles/) | Nguồn gốc Stubby và động lực thiết kế |
| [Google Developers Blog: Introducing gRPC (26/02/2015)](https://developers.googleblog.com/2015/02/introducing-grpc-new-open-source-http2.html) | Ngày open-source và mục tiêu ban đầu |
| [CNCF: gRPC Project](https://www.cncf.io/projects/grpc/) | Trạng thái CNCF |
| [Protocol Buffers Documentation](https://protobuf.dev/overview/) | IDL và serialization |

---

## Liên quan

* [Protocol Buffers và HTTP/2: Nền tảng của gRPC](./02_protocol_buffers_and_http2.md) — cùng trục **từ mô hình đến cơ chế**: bài này giải thích gRPC là gì, bài kia mổ xẻ protobuf và HTTP/2.
* [gRPC trong Thực tế: Streaming, Vận hành và Trade-off](./03_practice_and_tradeoffs.md) — cùng câu hỏi **chạy gRPC trong production**: hợp đồng chỉ là khởi đầu, bài kia nói về LB, auth, tooling và Trade-off.
* [So sánh REST, gRPC và WebSocket](../comparison.md) — cùng câu hỏi **chọn phong cách nào**: gRPC chỉ là một lựa chọn trong bức tranh API tổng thể.

---

[← Back to README](README.md)
