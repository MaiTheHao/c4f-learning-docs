# WebSocket là gì và Vì sao nó Tồn tại

## Table of Contents

- [HTTP không được thiết kế cho song công](#http-không-được-thiết-kế-cho-song-công)
- [WebSocket là gì](#websocket-là-gì)
- [WebSocket làm gì](#websocket-làm-gì)
- [Lịch sử: từ TCPConnection đến RFC 6455](#lịch-sử-từ-tcpconnection-đến-rfc-6455)
- [WebSocket không giải quyết những gì](#websocket-không-giải-quyết-những-gì)
- [Khi nào nên dùng WebSocket](#khi-nào-nên-dùng-websocket)
- [Tổng kết](#tổng-kết)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## HTTP không được thiết kế cho song công

HTTP là giao thức request/response. Client mở kết nối, gửi request, server trả response, rồi kết thúc hoặc giữ kết nối cho request tiếp theo. Trong mô hình này, server không thể chủ động gửi dữ liệu cho client khi không có request. Điều đó hoàn toàn ổn với trang web tĩnh và API CRUD, nhưng trở thành nút thắt khi ứng dụng cần dữ liệu thời gian thực: tin nhắn mới, giá cổ phiếu thay đổi, con trỏ chuột của người khác trong một tài liệu cộng tác, hoặc trạng thái trận đấu.

Trước khi WebSocket ra đời, các ứng dụng web giải quyết bài toán này bằng nhiều cách:

- **Polling**: client hỏi server theo chu kỳ. Đơn giản nhưng tạo lưu lượng vô ích và độ trễ bằng chu kỳ hỏi.
- **Long polling**: server giữ request mở cho đến khi có dữ liệu hoặc timeout. Giảm độ trễ nhưng vẫn tốn một request cho mỗi lần cập nhật, và giữ nhiều kết nối mở.
- **Comet/HTTP streaming**: server giữ một response mở và gửi dữ liệu dần. Cách này vấp phải buffer của proxy, giới hạn kết nối của trình duyệt và khó phân biệt ranh giới message.
- **Plug-in**: Flash XMLSocket hoặc Java applet mở socket thô, nhưng phụ thuộc vào plug-in và không phải giải pháp chuẩn của Web.

RFC 6202 (tháng 4 năm 2011) đã ghi lại vấn đề này: server không thể khởi tạo kết nối hoặc gửi response không được yêu cầu, nên người dùng phải polling; các kỹ thuật như Comet và long polling làm căng ngữ nghĩa gốc của HTTP và mang theo overhead header, độ trễ tối đa qua nhiều chặng mạng, giới hạn số kết nối đồng thời của trình duyệt và sự mong manh của proxy/cache. Giải pháp đơn giản hơn là **một kết nối TCP duy nhất cho lưu lượng hai chiều**. Đó chính là ý tưởng của WebSocket.

---

## WebSocket là gì

WebSocket là một giao thức cho phép client và server thiết lập một kênh **song công (full-duplex)**. Trong phiên bản phổ biến nhất, kênh này chạy trên một kết nối TCP duy nhất, bắt đầu bằng một **HTTP Upgrade handshake**: client gửi một request HTTP bình thường với header `Upgrade: websocket`; nếu server đồng ý, nó trả `101 Switching Protocols`, và từ thời điểm đó, hai bên nói chuyện bằng **frame WebSocket** thay vì HTTP message. Các biến thể sau này có thể bootstrap WebSocket trên một stream HTTP/2 hoặc HTTP/3, sẽ được trình bày ở bài giao thức.

Có hai thứ thường được gọi chung là "WebSocket":

| Thành phần | Vai trò | Đặc tả |
| :--- | :--- | :--- |
| **Giao thức** | Định nghĩa handshake, frame, masking, control frame, close handshake | RFC 6455 (IETF) |
| **API trình duyệt** | Cung cấp đối tượng `WebSocket` cho JavaScript | WHATWG WebSockets Living Standard (trước đây nằm trong HTML/Fetch) |

Về bản chất, WebSocket cố tình rất mỏng. RFC 6455 mô tả nó như "một lớp trên TCP" cộng thêm bốn thứ: mô hình bảo mật theo origin, địa chỉ URI/Host, cơ chế đóng gói message thành frame, và close handshake trong băng. Ngoài những thứ đó, giao thức không thêm ngữ nghĩa ứng dụng nào. Đây là điểm quan trọng: WebSocket không phải một API nghiệp vụ, không phải một hệ thống message, và không phải một giao thức RPC.

---

## WebSocket làm gì

WebSocket cung cấp một tập tính chất rất cụ thể, và mỗi tính chất đều có hệ quả thiết kế:

- **Song công thật sự**: sau handshake, cả client và server đều có thể gửi frame bất kỳ lúc nào. Không còn khái niệm "server chỉ trả lời khi được hỏi".
- **Kết nối liên tục**: một TCP connection được giữ mở cho toàn bộ phiên, giảm chi phí bắt tay và độ trễ so với hàng loạt request HTTP.
- **Overhead thấp**: frame header chỉ từ 2 đến 14 byte, thay vì một bộ HTTP header lặp lại cho mỗi message.
- **Ranh giới message**: WebSocket phân biệt frame và message, hỗ trợ text (UTF-8) và binary. Ứng dụng không phải tự đặt delimiter như khi dùng raw TCP stream.
- **Hỗ trợ trình duyệt**: API `WebSocket` có mặt native trong mọi trình duyệt hiện đại, không cần plug-in.
- **Bảo mật theo origin**: handshake mang `Origin`, cho phép server từ chối kết nối từ nguồn không mong muốn. Khi dùng `wss://`, toàn bộ kênh nằm trong TLS.
- **Mở rộng giao thức**: subprotocol cho phép hai bên chọn giao thức ứng dụng (STOMP, GraphQL over WebSocket, MQTT over WebSocket), extension cho phép nén hoặc các tính năng bổ sung.

Những tính chất này khiến WebSocket phù hợp với các bài toán có đồng thời ba đặc điểm: **hai chiều**, **tần suất cao** và **độ trễ thấp**. Chat, cộng tác thời gian thực, dashboard trực tiếp, game nhiều người chơi, bảng giá và thông báo đẩy là những ví dụ điển hình.

---

## Lịch sử: từ TCPConnection đến RFC 6455

WebSocket không xuất hiện như một đặc tả hoàn chỉnh ngay từ đầu. Năm 2008, Ian Hickson, khi làm việc trên HTML5/WHATWG, đã viết lại một bản nháp cũ tên **TCPConnection** và đổi tên thành **Web Sockets** trong một email ngày 6 tháng 7 năm 2008. Ý tưởng cốt lõi là một kênh song công cho script, đủ đơn giản để triển khai nhanh, đủ an toàn để không mở ra các cuộc tấn công qua giao thức, và có thể đi qua firewall bằng một HTTP Upgrade handshake trên port 80/443.

IETF thành lập nhóm làm việc **hybi** (BiDirectional or Server-Initiated HTTP) để chuẩn hóa giao thức. Kết quả là **RFC 6455**, công bố tháng 12 năm 2011, do Ian Fette và Alexey Melnikov biên tập. RFC 6455 vẫn là đặc tả gốc của WebSocket đến ngày nay, với các cập nhật bổ sung như RFC 7936, RFC 8307 và RFC 8441.

Quá trình trình duyệt hóa diễn ra không hoàn toàn suôn sẻ. Chrome 4 xuất hiện trên kênh dev/beta từ tháng 12 năm 2009 và bản stable đầu năm 2010, là trình duyệt đầu tiên hỗ trợ WebSocket ở giai đoạn tiền chuẩn. Firefox 4 và 5 từng tắt WebSocket mặc định vì một lỗ hổng giao thức liên quan đến cache poisoning, rồi bật lại từ Firefox 6, ban đầu với tiền tố `Moz`. Internet Explorer 10 (năm 2012) mới bổ sung hỗ trợ, trong khi IE9 trở về trước không có. Các phiên bản đầu còn dùng handshake tiền chuẩn như Hixie-76 hoặc HyBi-00, khác với version 13 của RFC 6455.

Về API, mã WebSocket ban đầu sống trong HTML Standard và Fetch Standard; đến năm 2021, nó được tách thành **WHATWG WebSockets Living Standard**. W3C cũng từng công bố một đặc tả API WebSocket, nhưng ngôi nhà hiện tại của API là WHATWG.

Hai bản RFC sau mở rộng WebSocket sang các phiên bản HTTP mới:

- **RFC 8441** (2018): WebSocket over HTTP/2, dùng extended `CONNECT` với `:protocol = websocket` để bootstrap một WebSocket trên một HTTP/2 stream.
- **RFC 9220** (2022): WebSocket over HTTP/3, cùng ý tưởng trên QUIC.

---

## WebSocket không giải quyết những gì

Đây là phần quan trọng nhất với người mới. WebSocket chỉ cung cấp **khung vận chuyển message**. Nó không cung cấp:

- **Request/response semantics**: không có method, status code, hay correlation ID tự động. Nếu bạn cần "gửi câu hỏi và chờ đúng câu trả lời", bạn phải tự đặt ID và tự ghép cặp.
- **Xác thực và phân quyền**: giao thức không định nghĩa auth. Handshake có thể mang cookie hoặc token, nhưng server phải tự xác thực, kiểm tra `Origin`, và phân quyền cho từng message hoặc từng kênh.
- **Reconnect và heartbeat tự động**: browser API không tự động reconnect. Ping/Pong là control frame của giao thức, nhưng JavaScript không có API gửi Ping trực tiếp; server có thể gửi Ping và trình duyệt tự trả Pong. Ứng dụng vẫn phải tự thiết kế heartbeat, timeout và backoff.
- **Delivery semantics**: không có đảm bảo giao message ngoài những gì TCP cung cấp. Không có persistence, replay, exactly-once hay thứ tự ứng dụng ngoài thứ tự TCP.
- **Caching**: không có cache, không có conditional request, không có CDN hiểu nội dung.
- **Routing, pub/sub, fan-out**: WebSocket chỉ là một kênh giữa hai peer. Muốn broadcast đến hàng nghìn client, phải tự xây hệ thống pub/sub và quản lý presence.
- **Backpressure chuẩn**: `bufferedAmount` là tín hiệu duy nhất; không có cơ chế flow control ở tầng ứng dụng. Producer nhanh có thể làm đầy bộ nhớ hoặc làm chậm cả kênh.
- **Đa kênh trên một kết nối**: WebSocket là một kênh message; nếu cần nhiều luồng độc lập, phải tự đặt multiplexing ở tầng ứng dụng.

Nói cách khác, WebSocket giải phóng bạn khỏi HTTP request/response, nhưng đồng thời lấy đi những thứ HTTP đã làm sẵn: status code, caching, auth framework, tooling, proxy hiểu ngữ nghĩa. Đó là Trade-off nền tảng của nó.

---

## Khi nào nên dùng WebSocket

WebSocket là lựa chọn tốt khi bài toán cần **kênh hai chiều, độ trễ thấp, tần suất cao, phiên dài** và client là trình duyệt hoặc ứng dụng có thể giữ kết nối.

| Bài toán | WebSocket có phù hợp? | Ghi chú |
| :--- | :--- | :--- |
| Chat, messaging | Có | Cần thêm auth, presence, delivery semantics |
| Cộng tác tài liệu | Có | Cần xử lý xung đột và thứ tự |
| Dashboard, bảng giá | Có | Có thể dùng SSE nếu chỉ một chiều |
| Game nhiều người chơi | Có | Cần tính toán latency và tick rate |
| Thông báo đẩy | Có | Cân nhắc push notification native |
| API CRUD | Không | REST/HTTP phù hợp hơn |
| Server push một chiều | Không nhất thiết | SSE đơn giản hơn |
| RPC nội bộ | Không | gRPC phù hợp hơn |
| Media peer-to-peer | Không | WebRTC phù hợp hơn |

Một quy tắc thực dụng: nếu bạn chỉ cần server gửi dữ liệu xuống client, **SSE** thường đơn giản hơn WebSocket vì nó dùng HTTP, tự reconnect và đi qua proxy tốt hơn. Nếu bạn cần hai chiều thật sự và tương tác liên tục, WebSocket mới đáng giá.

---

## Tổng kết

- WebSocket ra đời để giải quyết giới hạn request/response của HTTP trong các ứng dụng cần dữ liệu hai chiều thời gian thực.
- Nó là một giao thức mỏng: một TCP connection, HTTP Upgrade handshake, frame message, control frame và close handshake.
- WebSocket không cung cấp auth, reconnect, caching, routing hay delivery semantics; ứng dụng phải tự xây.
- Nó phù hợp với chat, cộng tác, dashboard, game và các kênh dữ liệu tần suất cao; không phù hợp với CRUD, RPC nội bộ hay media peer-to-peer.
- Giá trị lớn nhất của WebSocket là độ trễ thấp và tính song công; cái giá là độ phức tạp vận hành và bề mặt bảo mật.

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [RFC 6455: The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455.html) | Định nghĩa giao thức, handshake, frame, close handshake, design philosophy |
| [RFC 6202: Known Issues and Best Practices for Long Polling](https://www.rfc-editor.org/rfc/rfc6202.html) | Bài toán polling, long polling và giới hạn của HTTP |
| [WHATWG WebSockets Standard](https://websockets.spec.whatwg.org/) | API trình duyệt hiện hành |
| [MDN WebSockets API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API) | API, sự kiện, ví dụ thực hành |
| [websocket.org: The Road to WebSockets](https://websocket.org/guides/road-to-websockets/) | Lịch sử và quá trình trình duyệt hóa |

---

## Liên quan

* [Giao thức WebSocket: Bắt tay, Khung dữ liệu và Kết nối](./02_protocol_and_handshake.md) — cùng trục **từ khái niệm đến cơ chế**: bài này giải thích vì sao WebSocket tồn tại, bài kia mổ xẻ handshake và frame.
* [SSE là gì và Vì sao nó Tồn tại](../sse/01_what_is_sse.md) — cùng bài toán **server chủ động đẩy dữ liệu**: khi chỉ cần một chiều, SSE đơn giản hơn WebSocket rất nhiều.
* [So sánh các phong cách Web API](../comparison.md) — cùng câu hỏi **chọn phong cách nào**: WebSocket không tồn tại một mình mà nằm trong bức tranh API tổng thể.

---

[← Back to README](README.md)
