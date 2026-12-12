# gRPC: RPC Hiệu năng cao trên HTTP/2

gRPC là một framework **Remote Procedure Call (RPC)** mã nguồn mở do Google phát triển, dùng **Protocol Buffers** làm ngôn ngữ định nghĩa giao diện và HTTP/2 làm transport. Thay vì trao đổi tài nguyên bằng JSON qua nhiều request rời rạc, gRPC cho phép client gọi một phương thức từ xa với hợp đồng kiểu mạnh, payload nhị phân, multiplexing và streaming hai chiều. Nó trở thành lựa chọn phổ biến cho giao tiếp service-to-service trong kiến trúc microservices, nơi độ trễ, throughput và tính nhất quán của hợp đồng quan trọng hơn khả năng đọc trực tiếp bằng mắt. Bộ tài liệu này đi từ động lực ra đời và bốn kiểu RPC, qua Protocol Buffers và HTTP/2, tới vận hành, bảo mật, gRPC-Web và Trade-off với REST hay WebSocket.

---

## gRPC là gì và Vì sao nó Tồn tại

Bài mở đầu đặt gRPC vào bối cảnh giao tiếp giữa các service: RPC truyền thống, giới hạn của REST/JSON khi gọi nội bộ, và nhu cầu về hợp đồng kiểu mạnh, độ trễ thấp và streaming. Từ Stubby bên trong Google đến lần open-source năm 2015 và hành trình CNCF, tài liệu giải thích gRPC là gì, bốn kiểu gọi unary/server streaming/client streaming/bidirectional streaming, và những gì nó **không** phải: không phải API browser-native, không thay thế mọi REST API, không chỉ là "REST nhanh hơn". [Xem chi tiết gRPC là gì và Vì sao nó Tồn tại](./01_what_is_grpc.md).

---

## Protocol Buffers và HTTP/2

Bài thứ hai mổ xẻ hai nền tảng kỹ thuật của gRPC. Protocol Buffers định nghĩa service và message trong file `.proto`, mã hóa nhị phân theo field number, và cho phép tiến hóa schema nếu tuân thủ quy tắc tương thích. HTTP/2 cung cấp framing nhị phân, multiplexing, HPACK, flow control và nhiều stream trên một kết nối, nhờ đó gRPC hỗ trợ streaming và giảm head-of-line blocking. Tài liệu cũng trình bày deadline, metadata, status code, gRPC-Web và transcoding HTTP/JSON. [Xem chi tiết Protocol Buffers và HTTP/2](./02_protocol_buffers_and_http2.md).

---

## gRPC trong Thực tế: Streaming, Vận hành và Trade-off

Hợp đồng đẹp không đủ để chạy production. Bài cuối đi qua interceptor, load balancing, health checking, reflection, TLS/mTLS, xác thực bằng metadata, tooling và debug. Phần Trade-off so sánh gRPC với REST và WebSocket trên các trục browser support, caching, streaming, độ phức tạp và năng lực đội ngũ, đồng thời chỉ ra khi nào nên chọn gRPC và khi nào nên giữ REST/JSON hoặc WebSocket. [Xem chi tiết gRPC trong Thực tế](./03_practice_and_tradeoffs.md).

---

[← Quay lại Web APIs](../README.md)
