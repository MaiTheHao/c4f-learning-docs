# Web APIs: REST, WebSocket, SSE, WebRTC và gRPC

**Web API** là giao diện mà một hệ thống công bố cho client bên ngoài sử dụng, và cách giao diện đó được thiết kế quyết định độ trễ, khả năng mở rộng, khả năng tiến hóa và độ phức tạp vận hành của toàn hệ thống. Năm phong cách phổ biến nhất hiện nay giải quyết năm lớp bài toán khác nhau: **REST** tối ưu cho tài nguyên và request/response trên nền HTTP, **WebSocket** mở một kênh song công liên tục cho dữ liệu thời gian thực, **SSE** đẩy sự kiện một chiều từ server xuống browser ngay trên HTTP, **WebRTC** truyền audio, video và dữ liệu với độ trễ thấp giữa các peer, còn **gRPC** dùng hợp đồng Protocol Buffers và HTTP/2 để gọi hàm từ xa với hiệu năng cao. Phân nhánh tài liệu này đi từ định nghĩa, động lực tồn tại và đặc điểm kỹ thuật của từng phong cách, tới cách vận hành trong thực tế, lịch sử hình thành và Trade-off khi lựa chọn giữa chúng.

---

## RESTful API

REST là một **Architectural Style** cho hệ phân tán, được Roy Fielding định nghĩa năm 2000 như một tập ràng buộc nhằm tái tạo những tính chất đã giúp Web mở rộng: stateless, cache, giao diện thống nhất và khả năng tiến hóa độc lập. Bộ tài liệu này đi từ câu hỏi REST là gì và vì sao nó tồn tại, qua sáu ràng buộc và nền tảng HTTP, tới các quy ước thiết kế thực tế, lịch sử hơn hai thập kỷ và Trade-off với các phong cách khác. [Xem chi tiết RESTful API](./restful_api/README.md).

---

## WebSocket

WebSocket ra đời để giải quyết giới hạn của mô hình request/response: một kết nối TCP duy nhất được giữ mở, sau một lần bắt tay HTTP Upgrade, cho phép cả hai phía gửi message bất kỳ lúc nào mà không cần polling. Bộ tài liệu này giải thích động lực ra đời, giao thức bắt tay và khung dữ liệu, cách dùng trong trình duyệt và server, các vấn đề bảo mật, xác thực, scale ngang, cùng những trường hợp WebSocket không phải lựa chọn tốt nhất. [Xem chi tiết WebSocket](./websocket/README.md).

---

## Server-Sent Events

SSE là cách đơn giản nhất để server chủ động đẩy dữ liệu xuống browser: một response HTTP giữ mở với định dạng `text/event-stream`, cộng với API `EventSource` tự parse, tự reconnect và tự gửi lại `Last-Event-ID` khi mất kết nối. Bộ tài liệu này giải thích vì sao SSE tồn tại bên cạnh polling và WebSocket, định dạng event và cơ chế resume, hành vi trên HTTP/1.1 và HTTP/2, các bẫy proxy và nén, cách xác thực khi `EventSource` không cho đặt header, cùng mô hình scale, bảo mật và Trade-off trong production. [Xem chi tiết Server-Sent Events](./sse/README.md).

---

## WebRTC

WebRTC là bộ tiêu chuẩn cho giao tiếp thời gian thực: browser API do W3C định nghĩa, chồng giao thức do IETF định nghĩa, và một implementation mã nguồn mở. Nó ưu tiên đường truyền peer-to-peer nhưng không bắt buộc P2P, luôn mã hóa media bằng DTLS-SRTP, và để signaling ra ngoài chuẩn. Bộ tài liệu này đi từ bài toán độ trễ mà HTTP và WebSocket không giải quyết, qua SDP, ICE, STUN, TURN, DTLS và data channel, tới topology P2P mesh, SFU, MCU, vận hành TURN, bảo mật và Trade-off khi so với các phong cách còn lại. [Xem chi tiết WebRTC](./webrtc/README.md).

---

## gRPC

gRPC là hệ thống RPC mã nguồn mở của Google, dùng **Protocol Buffers** làm IDL nhị phân và HTTP/2 làm transport, hỗ trợ unary, server streaming, client streaming và bidirectional streaming. Bộ tài liệu này đi từ bài toán giao tiếp service-to-service, kiến trúc và lịch sử của gRPC, cách Protocol Buffers và HTTP/2 phối hợp, tới deadline, metadata, load balancing, gRPC-Web, transcoding và Trade-off khi so với REST hay WebSocket. [Xem chi tiết gRPC](./grpc/README.md).

---

## So sánh và lựa chọn

Năm phong cách không loại trừ nhau; chúng thường cùng tồn tại trong một hệ thống, mỗi phong cách đảm nhận một loại giao tiếp. Tài liệu so sánh đặt REST, WebSocket, SSE, WebRTC và gRPC cạnh nhau trên các trục transport, chiều giao tiếp, streaming, browser support, caching, tooling, hiệu năng và độ phức tạp vận hành, kèm ma trận quyết định theo bài toán. [Xem chi tiết So sánh các phong cách Web API](./comparison.md).

---

[← Quay lại Release Docs](../README.md)
