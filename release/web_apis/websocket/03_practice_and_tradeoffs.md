# WebSocket trong Thực tế: Vận hành, Bảo mật và Trade-off

## Table of Contents

- [Giao thức chỉ là một nửa câu chuyện](#giao-thức-chỉ-là-một-nửa-câu-chuyện)
- [Browser API](#browser-api)
- [Xác thực](#xác-thực)
- [Bảo mật](#bảo-mật)
- [Vòng đời kết nối](#vòng-đời-kết-nối)
- [Backpressure và hiệu năng](#backpressure-và-hiệu-năng)
- [Scale ngang](#scale-ngang)
- [Khi nào không nên dùng WebSocket](#khi-nào-không-nên-dùng-websocket)
- [Tổng kết](#tổng-kết)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## Giao thức chỉ là một nửa câu chuyện

RFC 6455 cố tình định nghĩa WebSocket ở mức tối thiểu: một kênh frame giữa hai peer. Nó không định nghĩa message schema, không có request/response, không có auth, không có reconnect, không có routing và không có delivery semantics. Điều này giống như được cấp một ống nước nhưng phải tự lắp hệ thống đường ống.

Trong một ứng dụng nhỏ, ta có thể tự đặt vài quy ước: mỗi message là JSON, có trường `type`, có `request_id` nếu cần phản hồi. Trong một hệ thống lớn, những quy ước này trở thành một giao thức ứng dụng thực sự, cần tài liệu, versioning, kiểm thử và observability. Đây là chi phí lớn nhất của WebSocket, và là lý do nhiều đội chọn SSE hoặc REST cho những bài toán không thực sự cần song công.

---

## Browser API

API WebSocket trong trình duyệt rất nhỏ:

| Thành phần | Vai trò |
| :--- | :--- |
| `new WebSocket(url, protocols)` | Mở kết nối; `protocols` là subprotocol tùy chọn. |
| `readyState` | `CONNECTING`, `OPEN`, `CLOSING`, `CLOSED`. |
| `open` | Kết nối đã sẵn sàng. |
| `message` | Nhận dữ liệu; `event.data` là string hoặc Blob/ArrayBuffer. |
| `error` | Lỗi kết nối hoặc lỗi giao thức. |
| `close` | Kết nối đóng; `code` và `reason` cho biết lý do. |
| `send(data)` | Gửi text hoặc binary. |
| `close(code, reason)` | Bắt đầu close handshake. |
| `bufferedAmount` | Số byte đang chờ gửi; tín hiệu duy nhất về backpressure. |
| `protocol`, `extensions` | Subprotocol và extension đã thương lượng. |

Ba giới hạn quan trọng của API trình duyệt:

- **Không đặt được header tùy ý** trong handshake. Đây là lý do các cơ chế auth dựa trên custom header không dùng được trực tiếp.
- **Không gửi được Ping frame** từ JavaScript. Trình duyệt tự trả Pong khi nhận Ping, nhưng không expose API ping. Server thường là bên chủ động.
- **Không có backpressure thực sự**. `bufferedAmount` chỉ là con số; ứng dụng phải tự quyết định dừng, giảm tần suất hoặc bỏ message.

---

## Xác thực

WebSocket không có cơ chế xác thực. Handshake là HTTP, nên nó mang theo cookie và một số header, nhưng browser không cho phép set header tùy ý. Các lựa chọn thực tế:

| Cách | Ưu điểm | Nhược điểm |
| :--- | :--- | :--- |
| **Cookie** | Trình duyệt tự gửi; tích hợp với session hiện có | Có thể bị Cross-Site WebSocket Hijacking nếu không kiểm tra `Origin`; khó dùng cho cross-origin |
| **Token trong query string** | Dễ triển khai | Lộ trong access log, proxy log, browser history; không nên dùng cho token dài hạn |
| **Token trong subprotocol** | Không lộ trong URL; hoạt động với browser | Lạm dụng header dành cho mục đích khác; khó đọc và bảo trì |
| **Token trong message đầu tiên** | OWASP khuyến nghị cho browser; không lộ URL | Cần trạng thái "chưa xác thực" và timeout; server phải chặn message khác trước khi auth |
| **Ticket ngắn hạn** | Token một lần, thời gian sống ngắn; an toàn hơn token dài hạn | Cần endpoint cấp ticket và lưu trạng thái |

Dù chọn cách nào, server phải:

- Kiểm tra `Origin` theo allowlist.
- Dùng `wss://` trong production.
- Xác thực token/cookie và phân quyền cho từng kênh hoặc từng message, không chỉ lúc kết nối.
- Kiểm tra lại session định kỳ với kết nối sống lâu; token hết hạn không nên tiếp tục có hiệu lực.
- Không tin bất kỳ dữ liệu nào từ client, kể cả `Origin` nếu client không phải trình duyệt.

---

## Bảo mật

WebSocket mở ra một bề mặt tấn công mới vì nó là kết nối lâu dài, có trạng thái, và thường đi qua các lớp bảo vệ chỉ hiểu HTTP handshake.

**Cross-Site WebSocket Hijacking (CSWSH)** là rủi ro đặc thù. Nếu server dùng cookie để xác thực và không kiểm tra `Origin`, một trang web độc hại có thể mở WebSocket đến server của bạn bằng cookie của người dùng, rồi đọc hoặc gửi dữ liệu. Đây là biến thể của CSRF nhưng qua WebSocket. Biện pháp: kiểm tra `Origin` nghiêm ngặt, dùng `SameSite` cookie, cân nhắc token trong message đầu tiên, và không dựa vào cookie một mình.

Các rủi ro khác:

- **XSS**: nếu kẻ tấn công chạy được JavaScript trong trang, nó có thể mở WebSocket với quyền của người dùng. WebSocket không làm XSS tệ hơn, nhưng cũng không bảo vệ khỏi nó.
- **Message injection**: validate schema, giới hạn kích thước (ví dụ 64 KB), rate limit, không dùng `eval`, kiểm tra kiểu dữ liệu và quyền trên từng message.
- **Replay**: dùng nonce, timestamp hoặc message ID nếu nghiệp vụ nhạy cảm.
- **Nén**: `permessage-deflate` có thể tạo ra rủi ro kiểu CRIME/BREACH nếu nén dữ liệu nhạy cảm cùng dữ liệu do kẻ tấn công kiểm soát; chỉ bật khi cần và hiểu rõ.
- **Tunneling**: đừng dùng WebSocket để tunnel arbitrary TCP (ví dụ database protocol); một lỗ XSS có thể leo thang thành truy cập sâu.
- **Logging**: access log HTTP chỉ ghi handshake, không ghi frame. Cần log sự kiện kết nối, auth, lỗi giao thức, rate limit, nhưng không log nội dung nhạy cảm.
- **WAF/proxy**: nhiều WAF chỉ kiểm tra handshake, không kiểm tra frame; cần lớp kiểm tra ứng dụng.

---

## Vòng đời kết nối

Một kết nối WebSocket có thể sống hàng giờ, nên vòng đời cần được thiết kế cẩn thận:

1. **Heartbeat**: server gửi Ping định kỳ; client tự trả Pong. Nếu không có Pong trong timeout, đóng kết nối. Heartbeat cũng giữ cho proxy không đóng kết nối idle; nhiều proxy mặc định đóng sau khoảng 60 giây không có dữ liệu.
2. **Reconnect**: client phát hiện `close` hoặc lỗi mạng, chờ theo exponential backoff kèm jitter để tránh reconnect storm, rồi thử lại.
3. **Resume**: nếu ứng dụng cần không mất message, dùng resume token hoặc last event ID để server gửi bù dữ liệu sau khi kết nối lại.
4. **Idempotency**: message gửi lại có thể trùng; dùng message ID hoặc idempotency key ở tầng ứng dụng.
5. **Graceful shutdown**: khi deploy, server gửi `Close` với mã phù hợp, ngừng nhận message mới, chờ client đóng hoặc timeout, rồi mới tắt. Tránh đóng đột ngột làm hàng loạt client reconnect cùng lúc.
6. **Close code**: dùng mã chuẩn cho lỗi giao thức, policy, message quá lớn; mã ứng dụng cho lỗi nghiệp vụ.

---

## Backpressure và hiệu năng

WebSocket không có flow control ở tầng ứng dụng. TCP có flow control, nhưng nó chỉ bảo vệ đường truyền, không bảo vệ bộ nhớ của ứng dụng. Nếu server sản xuất message nhanh hơn client tiêu thụ, `bufferedAmount` tăng, bộ nhớ tăng, và cuối cùng kết nối bị đóng hoặc tiến trình bị OOM.

Các chiến lược:

- Theo dõi `bufferedAmount` và ngừng gửi khi vượt ngưỡng.
- Gộp message (coalescing) hoặc bỏ message cũ nếu chỉ cần trạng thái mới nhất.
- Dùng hàng đợi có giới hạn ở server; khi đầy, trả lỗi hoặc đóng kết nối có kiểm soát.
- Với dữ liệu lớn, cân nhắc WebSocketStream hoặc WebTransport, vốn có backpressure tốt hơn.
- Đo lường: số kết nối, message/giây, độ trễ, `bufferedAmount`, tỷ lệ lỗi, thời gian sống trung bình.

WebSocket không tự động nhanh. Với payload nhỏ và tần suất thấp, HTTP/2 hoặc SSE có thể đơn giản và đủ nhanh hơn. Lợi thế của WebSocket nằm ở tần suất cao, hai chiều và độ trễ thấp, không phải ở một con số benchmark chung.

---

## Scale ngang

Đây là phần khó nhất khi đưa WebSocket lên production. Mỗi kết nối gắn với một tiến trình server trong suốt thời gian sống, nên không thể cân bằng tải theo từng request như REST.

Các thành phần thường cần:

| Thành phần | Vai trò |
| :--- | :--- |
| **Connection gateway** | Nhận kết nối, xác thực, giữ socket, định tuyến đến service phía sau. |
| **Sticky session** | Giữ client quay lại đúng instance khi handshake hoặc fallback; không giải quyết fan-out. |
| **Pub/sub backplane** | Redis Pub/Sub, NATS, Kafka để chuyển message giữa các instance. |
| **Presence store** | Lưu trạng thái online/offline với TTL, thường bằng Redis. |
| **Connection registry** | Biết client nào đang ở instance nào để gửi đúng chỗ. |
| **Load balancer** | Hỗ trợ HTTP Upgrade, idle timeout đủ dài, không buffer frame. |

Lưu ý về pub/sub: Redis Pub/Sub là at-most-once, không durable; nếu subscriber mất kết nối đúng lúc publish, message mất. Cần replay hoặc đảm bảo giao message thì dùng Redis Streams, NATS JetStream hoặc Kafka. Presence nên là lease/TTL trong store dùng chung, không phải biến trong bộ nhớ của một pod.

Khi scale, cần tính đến giới hạn file descriptor, bộ nhớ cho mỗi kết nối, chi phí TLS handshake, và thời gian deploy. Một node chết có thể làm hàng nghìn client reconnect cùng lúc; cần jitter và graceful drain.

---

## Khi nào không nên dùng WebSocket

| Bài toán | Lựa chọn tốt hơn | Lý do |
| :--- | :--- | :--- |
| CRUD, request/response | REST/HTTP | WebSocket không có status code, caching, tooling |
| Server push một chiều | SSE | Đơn giản hơn, tự reconnect, đi qua HTTP tốt hơn |
| RPC nội bộ có hợp đồng | gRPC | Typed, streaming, deadline, codegen |
| Media peer-to-peer | WebRTC | WebSocket không tối ưu cho media |
| Tần suất thấp, vài phút một lần | Long polling/AJAX | WebSocket là overkill |
| Event-driven, nhiều consumer | Message broker | WebSocket không phải hệ thống message |

WebSocket là công cụ đúng cho một lớp bài toán hẹp: tương tác hai chiều, tần suất cao, độ trễ thấp, client có thể giữ kết nối. Ngoài lớp đó, nó thường là lựa chọn đắt hơn cần thiết.

---

## Tổng kết

- WebSocket chỉ cung cấp kênh frame; auth, reconnect, routing, delivery semantics và observability là việc của ứng dụng.
- Browser API nhỏ và có giới hạn: không custom header, không ping từ JavaScript, không backpressure thực sự.
- Xác thực nên dùng cookie + Origin allowlist hoặc token trong message đầu tiên; luôn dùng `wss://` và phân quyền theo message/kênh.
- Vòng đời cần heartbeat, reconnect backoff, resume và graceful shutdown.
- Scale ngang cần connection gateway, pub/sub backplane và presence store; sticky session chỉ là một phần.
- WebSocket không thay thế REST, SSE, gRPC hay WebRTC; nó chỉ thắng ở kênh song công tần suất cao.

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [RFC 6455: The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455.html) | Handshake, frame, control frame, close handshake |
| [MDN WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket) | API trình duyệt, sự kiện, `bufferedAmount` |
| [OWASP WebSocket Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html) | CSWSH, Origin, auth, validation, logging |
| [NGINX: WebSocket proxying](https://nginx.org/en/docs/http/websocket.html) | Cấu hình Upgrade và idle timeout |
| [Google Cloud Run: Using WebSockets](https://cloud.google.com/run/docs/triggering/websockets) | Stateful connection, scale ngang, pub/sub |
| [Spring Framework: WebSockets](https://docs.spring.io/spring-framework/reference/web/websocket.html) | Kiến trúc ứng dụng, subprotocol, lựa chọn WebSocket |

---

## Liên quan

* [Giao thức WebSocket: Bắt tay, Khung dữ liệu và Kết nối](./02_protocol_and_handshake.md) — cùng câu hỏi **nền tảng giao thức**: hiểu frame, masking và control frame là điều kiện để debug các vấn đề vận hành ở đây.
* [SSE trong Thực tế: Scale, Bảo mật và Trade-off](../sse/03_practice_and_tradeoffs.md) — cùng bài toán **real-time trong production**: SSE giải quyết đẩy một chiều với ít phức tạp hơn, và đó là lựa chọn đúng cho phần lớn notification.
* [WebRTC trong Thực tế: P2P, SFU và Trade-off](../webrtc/03_practice_and_tradeoffs.md) — cùng câu hỏi **kênh nào cho tải nào**: WebSocket gánh message, WebRTC gánh media, và chi phí vận hành khác hẳn nhau.

---

[← Back to README](README.md)
