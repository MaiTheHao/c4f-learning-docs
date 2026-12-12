# gRPC trong Thực tế: Streaming, Vận hành và Trade-off

## Table of Contents

- [Từ hợp đồng đến vận hành](#từ-hợp-đồng-đến-vận-hành)
- [Interceptor](#interceptor)
- [Load balancing và health checking](#load-balancing-và-health-checking)
- [Reflection và tooling](#reflection-và-tooling)
- [Bảo mật](#bảo-mật)
- [Trade-off: gRPC, REST và WebSocket](#trade-off-grpc-rest-và-websocket)
- [Khi nào không nên dùng gRPC](#khi-nào-không-nên-dùng-grpc)
- [Tổng kết](#tổng-kết)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## Từ hợp đồng đến vận hành

Sinh code từ `.proto` giải quyết phần hợp đồng, nhưng không giải quyết phần vận hành. Một hệ gRPC production cần trả lời những câu hỏi mà codegen không trả lời: ai được gọi method nào, call này đã đi qua những service nào, khi nào nên retry, làm sao biết một instance còn sống, làm sao debug một payload nhị phân, và làm sao triển khai phiên bản mới mà không phá client cũ.

Những vấn đề này được xử lý bằng một lớp hạ tầng và quy ước xung quanh gRPC: interceptor, load balancing, health checking, reflection, TLS, metadata, deadline và observability. Thiếu chúng, gRPC chỉ là một cách gọi hàm nhanh nhưng khó vận hành.

---

## Interceptor

**Interceptor** là middleware chạy quanh mỗi call. Nó tương tự filter trong HTTP nhưng gắn với vòng đời RPC:

- Client interceptor: gắn token, trace ID, logging, metrics, retry, timeout.
- Server interceptor: xác thực, phân quyền, logging, metrics, panic recovery, rate limiting.

Interceptor có thể xếp thành chuỗi; thứ tự quan trọng. Ví dụ, interceptor auth nên chạy trước interceptor business logic, còn interceptor logging có thể chạy ngoài cùng để ghi nhận cả lỗi auth.

Interceptor không phù hợp để quản lý kết nối TCP, TLS handshake hay cấu hình channel; đó là việc của channel credentials và transport. Nó cũng không thay thế authorization ở tầng nghiệp vụ: một interceptor có thể kiểm tra token, nhưng quyết định "user này có được xem order này không" vẫn phải nằm trong service.

---

## Load balancing và health checking

gRPC chạy trên HTTP/2 với kết nối dài hạn, nên load balancing không giống REST:

- **Client-side load balancing**: client biết danh sách endpoint và tự chọn instance, ví dụ `pick_first` hoặc `round_robin`. Cách này giảm một chặng mạng nhưng đẩy logic discovery vào client.
- **Proxy-side load balancing**: một proxy/LB hiểu gRPC nhận kết nối và phân phối stream. Cần LB hỗ trợ HTTP/2 và gRPC, không chỉ TCP.
- **Service discovery**: DNS, registry, hoặc xDS. Khi instance thay đổi, client/proxy cần cập nhật danh sách.
- **Health checking**: dùng gRPC Health Checking Protocol để biết service còn sống. LB có thể dựa vào health check thay vì chỉ TCP port.
- **Keepalive**: cấu hình keepalive để phát hiện kết nối chết, nhưng tránh ping quá dày gây tốn tài nguyên.
- **Retry/hedging**: chỉ retry các lỗi idempotent như `UNAVAILABLE`; không retry `INVALID_ARGUMENT`. Hedging gửi nhiều bản sao có thể tăng tải, cần cân nhắc.

Với microservices, load balancing thường đi kèm service mesh hoặc API gateway. Nếu chỉ dùng một LB TCP đơn giản, các stream dài có thể dồn vào một instance, làm mất cân bằng.

---

## Reflection và tooling

gRPC có **server reflection** cho phép client lấy descriptor của service mà không cần file `.proto` cục bộ. Điều này hữu ích cho `grpcurl`, Postman, debug và discovery nội bộ. Tuy nhiên, reflection có thể lộ schema và method; không nên bật công khai trên Internet nếu không có kiểm soát.

Tooling phổ biến:

| Công cụ | Vai trò |
| :--- | :--- |
| `protoc` | Biên dịch `.proto`, sinh code cho nhiều ngôn ngữ. |
| `buf` | Quản lý schema, lint, breaking-change detection. |
| `grpcurl` | Gọi gRPC service từ CLI, dùng reflection hoặc file proto. |
| Postman/Insomnia | Hỗ trợ gRPC request, streaming và metadata. |
| OpenTelemetry | Trace, metrics, logs cho gRPC call. |

Debug gRPC khó hơn REST vì payload nhị phân. Cần công cụ decode, logging có cấu trúc và trace xuyên service. Đừng chỉ dựa vào log text; hãy gắn trace ID vào metadata ngay từ client.

---

## Bảo mật

gRPC có sẵn tích hợp TLS và các cơ chế xác thực, nhưng cấu hình sai vẫn tạo lỗ hổng:

- **TLS**: dùng TLS cho mọi kết nối, kể cả nội bộ. Trong service mesh, mTLS thường được tự động hóa.
- **mTLS**: xác thực hai chiều giữa client và server; phù hợp môi trường zero-trust.
- **Token metadata**: gửi JWT/OAuth2 token qua metadata; server xác thực bằng interceptor. Token nên ngắn hạn và có audience rõ ràng.
- **ALTS**: cơ chế xác thực của Google Cloud cho gRPC; chỉ dùng trong môi trường hỗ trợ.
- **Authorization**: kiểm tra quyền theo method và tài nguyên, không chỉ "đã đăng nhập".
- **Input validation**: protobuf đảm bảo kiểu, không đảm bảo giá trị hợp lệ; phải validate business rules.
- **Deadline và rate limit**: bảo vệ server khỏi call treo và lạm dụng.
- **Reflection**: không bật public nếu không cần; giới hạn quyền truy cập.

gRPC không tự động an toàn hơn REST. Nó chỉ cung cấp primitive; cấu hình và mô hình đe dọa quyết định mức bảo mật.

---

## Trade-off: gRPC, REST và WebSocket

| Tiêu chí | REST/JSON | gRPC | WebSocket |
| :--- | :--- | :--- | :--- |
| **Mô hình** | Tài nguyên, request/response | RPC có hợp đồng | Kênh message song công |
| **Transport** | HTTP/1.1, HTTP/2, HTTP/3 | HTTP/2 | TCP sau HTTP Upgrade |
| **Payload** | Text, dễ đọc | Nhị phân, nhỏ gọn | Text/binary tùy ứng dụng |
| **Streaming** | Hạn chế, cần SSE/WebSocket | Bốn kiểu native | Full-duplex frame |
| **Browser** | Native | gRPC-Web + proxy | Native |
| **Caching** | HTTP cache tự nhiên | Không cache mặc định | Không có |
| **Hợp đồng** | OpenAPI tùy chọn | `.proto` bắt buộc | Không có chuẩn |
| **Tooling** | Rất phổ biến | Đang phát triển | Thư viện đa dạng |
| **Độ phức tạp vận hành** | Thấp đến trung bình | Trung bình đến cao | Cao |
| **Phù hợp** | Public API, CRUD, cache | Nội bộ, polyglot, streaming | Chat, real-time browser |

gRPC thường có lợi thế ở hiệu năng payload nhị phân, hợp đồng và streaming nội bộ, dù mức chênh lệch phụ thuộc workload. REST thắng gRPC ở khả năng cache, debug, tương thích browser và hệ sinh thái. WebSocket thắng cả hai ở kênh song công browser-native, nhưng thua ở ngữ nghĩa và vận hành.

---

## Khi nào không nên dùng gRPC

- **API công khai cho browser** không có proxy gRPC-Web: client không gọi được trực tiếp, và gRPC-Web vẫn hạn chế streaming.
- **CRUD đơn giản**: REST/JSON ít ma sát hơn, đặc biệt với đội ngũ chưa quen protobuf.
- **Cache/CDN là ưu tiên**: gRPC không tận dụng HTTP cache theo URL.
- **Cần debug bằng mắt**: payload nhị phân và status code riêng làm khó troubleshooting.
- **Client legacy hoặc đối tác** chỉ hỗ trợ HTTP/JSON.
- **Event-driven, replay, nhiều consumer**: dùng message broker thay vì RPC.
- **Upload/download file lớn**: gRPC streaming làm được, nhưng object storage + HTTP thường đơn giản hơn.
- **Đội ngũ chưa có hạ tầng HTTP/2/LB phù hợp**: chi phí vận hành có thể lớn hơn lợi ích.

gRPC là công cụ mạnh cho đúng bài toán, không phải mặc định cho mọi API. Một hệ thống lành mạnh thường dùng REST ở biên, gRPC giữa các service nội bộ, và WebSocket/SSE cho real-time.

---

## Tổng kết

- Interceptor, LB, health checking, reflection và TLS là lớp vận hành bắt buộc của gRPC.
- Load balancing gRPC cần hiểu HTTP/2 và kết nối dài hạn, không chỉ TCP.
- Reflection và tooling giúp debug nhưng cũng tạo bề mặt bảo mật cần kiểm soát.
- gRPC mạnh ở nội bộ, polyglot và streaming; yếu ở browser, cache và debug trực tiếp.
- Chọn gRPC khi hợp đồng, hiệu năng và streaming quan trọng hơn tính phổ quát của HTTP/JSON.

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [gRPC: Interceptors](https://grpc.io/docs/guides/interceptors/) | Middleware per-call |
| [gRPC: Deadlines](https://grpc.io/docs/guides/deadlines/) | Deadline và cancellation |
| [gRPC: Status Codes](https://grpc.io/docs/guides/status-codes/) | Mã lỗi và retry |
| [gRPC: Authentication](https://grpc.io/docs/guides/auth/) | TLS, mTLS, token |
| [gRPC: Health Checking](https://grpc.io/docs/guides/health-checking/) | Health Checking Protocol |
| [Microsoft Learn: gRPC vs REST](https://learn.microsoft.com/en-us/aspnet/core/grpc/comparison) | So sánh gRPC và REST |
| [CNCF: gRPC Project](https://www.cncf.io/projects/grpc/) | Trạng thái và hệ sinh thái |

---

## Liên quan

* [gRPC là gì và Vì sao nó Tồn tại](./01_what_is_grpc.md) — cùng trục **mô hình đến vận hành**: bài kia giải thích gRPC là gì, bài này nói vì sao nó khó chạy production.
* [Protocol Buffers và HTTP/2: Nền tảng của gRPC](./02_protocol_buffers_and_http2.md) — cùng câu hỏi **nền tảng kỹ thuật**: deadline, status code và streaming ở bài kia là nguyên liệu cho các quyết định vận hành ở đây.

---

[← Back to README](README.md)
