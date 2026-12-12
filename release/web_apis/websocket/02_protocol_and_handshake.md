# Giao thức WebSocket: Bắt tay, Khung dữ liệu và Kết nối

## Table of Contents

- [Từ HTTP đến WebSocket](#từ-http-đến-websocket)
- [Opening Handshake](#opening-handshake)
- [Khung dữ liệu](#khung-dữ-liệu)
- [Masking](#masking)
- [Fragmentation và control frame](#fragmentation-và-control-frame)
- [Subprotocol, extension và WSS](#subprotocol-extension-và-wss)
- [WebSocket trên HTTP/2 và HTTP/3](#websocket-trên-http2-và-http3)
- [Tổng kết](#tổng-kết)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## Từ HTTP đến WebSocket

Trong phiên bản phổ biến nhất (HTTP/1.1), WebSocket không thay thế HTTP ngay từ đầu. Nó mượn HTTP để **bắt tay**, rồi chuyển sang một giao thức khung riêng trên cùng kết nối TCP. Cách làm này có chủ đích: nó cho phép WebSocket đi qua port 80/443, proxy và firewall vốn đã được cấu hình cho HTTP, đồng thời tận dụng mô hình origin và TLS sẵn có.

Sau khi handshake thành công, kết nối không còn là HTTP nữa. Mọi thứ trao đổi sau đó là **frame WebSocket**, không có request line, status line hay header HTTP. Đây là lý do WebSocket nhẹ hơn nhiều so với long polling, nhưng cũng là lý do proxy và load balancer cần được cấu hình đúng để hiểu giai đoạn chuyển tiếp.

---

## Opening Handshake

Client bắt đầu bằng một HTTP/1.1 `GET` với các header đặc biệt:

```http
GET /chat HTTP/1.1
Host: server.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Origin: https://example.com
```

Server chấp nhận bằng `101 Switching Protocols`:

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

Các điểm cần nhớ:

- `Sec-WebSocket-Key` là một nonce ngẫu nhiên 16 byte, mã hóa Base64. Nó **không phải** khóa bảo mật hay token xác thực.
- `Sec-WebSocket-Accept` được tính bằng `Base64(SHA-1(key + "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"))`. Mục đích là xác nhận server thực sự hiểu WebSocket, không phải một HTTP server trả về trang HTML hay một proxy cache nhầm.
- Client phải kiểm tra status `101`, sự hiện diện và tính đúng của `Sec-WebSocket-Accept`, cùng các header `Upgrade`/`Connection`. Nếu sai, kết nối thất bại.
- `Origin` do trình duyệt gửi kèm; server nên kiểm tra để chống Cross-Site WebSocket Hijacking. Với client không phải trình duyệt, `Origin` có thể bị giả, nên nó không thay thế xác thực.
- `Sec-WebSocket-Version: 13` là phiên bản của RFC 6455. Các phiên bản tiền chuẩn như Hixie-76 hay HyBi-00 không còn tương thích.

---

## Khung dữ liệu

Sau handshake, mỗi message được chia thành một hoặc nhiều **frame**. Cấu trúc cơ bản của một frame:

| Trường | Độ dài | Ý nghĩa |
| :--- | :--- | :--- |
| `FIN` | 1 bit | Frame cuối của message hay chưa. |
| `RSV1-3` | 3 bit | Dành cho extension; mặc định phải bằng 0. |
| `opcode` | 4 bit | Loại frame: text, binary, continuation, close, ping, pong. |
| `MASK` | 1 bit | Frame có masking key hay không. |
| `Payload length` | 7 bit | Nếu 0-125 là độ dài trực tiếp; 126 dùng 16 bit tiếp theo; 127 dùng 64 bit tiếp theo. |
| `Masking key` | 0 hoặc 32 bit | Chỉ có khi `MASK=1`. |
| `Payload` | biến đổi | Dữ liệu thực tế. |

Các opcode chính:

| Opcode | Tên | Vai trò |
| :--- | :--- | :--- |
| `0x0` | Continuation | Frame tiếp theo của một message bị fragment. |
| `0x1` | Text | Payload là UTF-8 text. |
| `0x2` | Binary | Payload là dữ liệu nhị phân. |
| `0x8` | Close | Bắt đầu close handshake. |
| `0x9` | Ping | Kiểm tra liveness; bên nhận phải trả Pong. |
| `0xA` | Pong | Trả lời Ping, mang cùng payload. |

Các opcode `0x3-0x7` và `0xB-0xF` được dành riêng. Một frame text không hợp lệ nếu payload không phải UTF-8; bên nhận có thể đóng kết nối với mã lỗi phù hợp.

---

## Masking

Mọi frame do **client gửi lên server** phải được mask. Server phải đóng kết nối nếu nhận frame không mask từ client. Ngược lại, frame do server gửi xuống **không được mask**.

Masking hoạt động bằng một khóa 32 bit ngẫu nhiên cho mỗi frame. Byte thứ `j` của payload được XOR với byte thứ `j mod 4` của khóa. Masking không phải mã hóa: bất kỳ ai đọc được frame cũng có thể khôi phục payload nếu biết khóa. Mục đích của nó là chống lại các cuộc tấn công cache poisoning và làm cho dữ liệu client gửi không thể bị đoán trước bởi intermediary.

Điểm dễ nhầm: masking không bảo vệ nội dung khỏi người nghe lén. Muốn bảo mật, phải dùng `wss://` để bọc toàn bộ kết nối trong TLS.

---

## Fragmentation và control frame

Một **message** có thể gồm nhiều **frame**. Frame đầu tiên mang opcode `text` hoặc `binary` và `FIN=0`; các frame tiếp theo mang opcode `continuation` (`0x0`); frame cuối có `FIN=1`. Cách này cho phép gửi message lớn mà không cần buffer toàn bộ, và cho phép chèn control frame vào giữa các fragment.

Control frame có ba loại: `Close`, `Ping`, `Pong`. Chúng có các ràng buộc:

- Phải có `FIN=1`, không được fragment.
- Payload tối đa 125 byte.
- Có thể xuất hiện giữa các fragment của một message.

`Ping`/`Pong` dùng để kiểm tra kết nối còn sống. Bên nhận `Ping` phải trả `Pong` với cùng payload. Trình duyệt tự động trả Pong, nhưng JavaScript không có API gửi Ping trực tiếp; server thường là bên chủ động ping.

`Close` bắt đầu **close handshake**. Frame có thể chứa 2 byte mã đóng và một chuỗi lý do UTF-8. Bên nhận gửi lại `Close` nếu chưa gửi, sau đó đóng TCP. Một số mã phổ biến:

| Mã | Ý nghĩa |
| :--- | :--- |
| `1000` | Đóng bình thường. |
| `1001` | Bên gửi đi away, ví dụ server shutdown. |
| `1002` | Lỗi giao thức. |
| `1003` | Kiểu dữ liệu không được hỗ trợ. |
| `1007` | Payload không hợp lệ, ví dụ text không phải UTF-8. |
| `1008` | Vi phạm chính sách. |
| `1009` | Message quá lớn. |
| `1011` | Lỗi nội bộ server. |
| `3000-3999` | Dành cho ứng dụng đăng ký với IANA. |
| `4000-4999` | Dành cho ứng dụng tự định nghĩa. |

---

## Subprotocol, extension và WSS

**Subprotocol** cho phép client và server thống nhất một giao thức ứng dụng chạy bên trên WebSocket. Client gửi danh sách trong `Sec-WebSocket-Protocol`; server chọn một và trả lại đúng tên đó, hoặc không chọn. Ví dụ: `graphql-ws`, `stomp`, `mqtt`, `wamp`. Nếu không có subprotocol, hai bên phải tự biết định dạng message.

**Extension** mở rộng giao thức ở tầng frame. Cơ chế phổ biến nhất là `permessage-deflate` (RFC 7692), nén payload theo từng message. Extension được thương lượng qua `Sec-WebSocket-Extensions`. Nén giúp giảm băng thông nhưng có thể tạo ra các rủi ro kiểu CRIME/BREACH nếu nén dữ liệu nhạy cảm cùng dữ liệu do kẻ tấn công kiểm soát; không nên bật mặc định nếu không cần.

**WSS** là WebSocket chạy trên TLS. Client kết nối `wss://`, thực hiện TLS handshake trước, rồi mới gửi HTTP Upgrade bên trong kênh đã mã hóa. Mặc định `ws://` dùng port 80, `wss://` dùng port 443. Trong production, chỉ nên dùng `wss://`.

---

## WebSocket trên HTTP/2 và HTTP/3

WebSocket ban đầu được thiết kế cho HTTP/1.1. Khi HTTP/2 và HTTP/3 xuất hiện, việc mở một kết nối TCP riêng cho mỗi WebSocket làm mất lợi ích multiplexing của các giao thức mới. Hai RFC giải quyết vấn đề này:

- **RFC 8441** (2018): WebSocket over HTTP/2. Client gửi một `CONNECT` mở rộng với `:protocol = websocket` trên một stream. Không còn `Upgrade`/`Connection`, không cần `Sec-WebSocket-Key`/`Accept`; server trả `:status 200`, sau đó stream mang frame WebSocket. Nhiều WebSocket có thể chia sẻ một kết nối HTTP/2.
- **RFC 9220** (2022): WebSocket over HTTP/3. Cùng ngữ nghĩa extended `CONNECT`, nhưng chạy trên QUIC stream. Việc đóng stream dùng FIN/RST của HTTP/3.

Lợi ích là multiplexing, header compression và tận dụng hạ tầng HTTP/2/3. Hạn chế là không phải proxy, load balancer hay thư viện nào cũng hỗ trợ extended `CONNECT`; nhiều hệ thống vẫn dùng WebSocket trên HTTP/1.1. Khi thiết kế, cần kiểm tra khả năng của hạ tầng trước khi giả định HTTP/2/3 sẽ hoạt động xuyên suốt.

---

## Tổng kết

- WebSocket bắt đầu bằng HTTP Upgrade, sau đó chuyển sang frame nhị phân trên cùng kết nối TCP.
- Handshake dùng `Sec-WebSocket-Key`/`Accept` để xác nhận giao thức, không phải để xác thực người dùng.
- Frame có `FIN`, opcode, mask và payload length; client phải mask, server không được mask.
- Message có thể fragment; control frame Ping/Pong/Close có ràng buộc riêng và không được fragment.
- Subprotocol chọn giao thức ứng dụng; extension như `permessage-deflate` nén dữ liệu; `wss://` bọc toàn bộ kênh trong TLS.
- RFC 8441 và RFC 9220 đưa WebSocket lên HTTP/2 và HTTP/3, nhưng mức hỗ trợ hạ tầng vẫn không đồng đều.

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [RFC 6455: The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455.html) | Handshake, frame, masking, fragmentation, control frame, close code |
| [RFC 7692: Compression Extensions for WebSocket](https://www.rfc-editor.org/rfc/rfc7692.html) | `permessage-deflate` |
| [RFC 8441: Bootstrapping WebSockets with HTTP/2](https://www.rfc-editor.org/rfc/rfc8441.html) | WebSocket over HTTP/2 |
| [RFC 9220: Bootstrapping WebSockets with HTTP/3](https://www.rfc-editor.org/rfc/rfc9220.html) | WebSocket over HTTP/3 |
| [MDN: Writing WebSocket servers](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_servers) | Diễn giải handshake và frame ở góc nhìn lập trình |

---

## Liên quan

* [WebSocket là gì và Vì sao nó Tồn tại](./01_what_is_websocket.md) — cùng trục **khái niệm đến giao thức**: bài kia giải thích động lực, bài này đi vào handshake và frame.
* [WebSocket trong Thực tế: Vận hành, Bảo mật và Trade-off](./03_practice_and_tradeoffs.md) — cùng câu hỏi **giao thức được dùng thế nào**: frame chỉ là nguyên liệu, bài kia nói về auth, reconnect, scale và vận hành.
* [Giao thức SSE: Event Stream, Reconnect và Transport](../sse/02_event_stream_and_transport.md) — cùng trục **wire format của stream**: WebSocket có frame và handshake riêng, còn SSE là dòng text trên HTTP với luật parse cố định.

---

[← Back to README](README.md)
