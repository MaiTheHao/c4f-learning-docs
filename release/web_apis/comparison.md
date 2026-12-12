# So sánh REST, WebSocket, SSE, WebRTC và gRPC: Chọn Đúng Công cụ

## Table of Contents

- [Năm phong cách, năm bài toán](#năm-phong-cách-năm-bài-toán)
- [Ma trận so sánh](#ma-trận-so-sánh)
- [REST: tối ưu cho tài nguyên](#rest-tối-ưu-cho-tài-nguyên)
- [WebSocket: kênh song công](#websocket-kênh-song-công)
- [SSE: đẩy một chiều trên HTTP](#sse-đẩy-một-chiều-trên-http)
- [WebRTC: media và dữ liệu độ trễ thấp](#webrtc-media-và-dữ-liệu-độ-trễ-thấp)
- [gRPC: RPC có hợp đồng](#grpc-rpc-có-hợp-đồng)
- [Ba họ real-time khác nhau ở đâu](#ba-họ-real-time-khác-nhau-ở-đâu)
- [gRPC streaming và WebSocket khác nhau ở đâu](#grpc-streaming-và-websocket-khác-nhau-ở-đâu)
- [Cây quyết định](#cây-quyết-định)
- [Kết hợp trong một hệ thống](#kết-hợp-trong-một-hệ-thống)
- [Những hiểu lầm phổ biến](#những-hiểu-lầm-phổ-biến)
- [Tổng kết](#tổng-kết)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## Năm phong cách, năm bài toán

REST, WebSocket, SSE, WebRTC và gRPC thường bị đặt lên bàn cân như những lựa chọn thay thế nhau. Cách đặt vấn đề đó sai ngay từ đầu. Chúng nằm ở các tầng khác nhau và giải quyết các loại tải khác nhau:

- **REST** là một **Architectural Style** áp lên HTTP, tổ chức hệ thống quanh tài nguyên và request/response.
- **WebSocket** là một **giao thức** mở kênh message song công trên TCP, sau một HTTP Upgrade.
- **SSE** là một **định dạng stream một chiều** trên HTTP, cộng API `EventSource` để parse và reconnect.
- **WebRTC** là một **bộ tiêu chuẩn** cho media và dữ liệu độ trễ thấp, ưu tiên đường truyền peer-to-peer.
- **gRPC** là một **framework RPC** dùng Protocol Buffers và HTTP/2, cung cấp hợp đồng, codegen và streaming.

Vì vậy, câu hỏi đúng không phải "công nghệ nào tốt nhất", mà là "bài toán này cần mô hình giao tiếp nào". Một hệ thống có thể dùng cả năm: REST ở biên, gRPC giữa các service, SSE cho notification, WebSocket cho chat, WebRTC cho cuộc gọi video. Dữ liệu adoption cũng phản ánh sự chồng lấn này: khảo sát Postman 2025 cho phép một đội chọn nhiều pattern, nên REST 93%, WebSockets 35% và GraphQL 33% là tỷ lệ sử dụng, không phải thị phần loại trừ. SSE thường được đo lẫn trong nhóm real-time và không có con số thị phần riêng đáng tin.

---

## Ma trận so sánh

| Tiêu chí | REST | WebSocket | SSE | WebRTC | gRPC |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tầng trừu tượng** | Architectural Style trên HTTP | Wire protocol (RFC 6455) | Content type + API trên HTML | Bộ API + protocol suite | RPC framework trên HTTP/2 |
| **Transport** | HTTP/1.1, HTTP/2, HTTP/3 | TCP sau HTTP Upgrade | HTTP/1.1 hoặc HTTP/2 | UDP (TCP fallback qua TURN) | HTTP/2 |
| **Mô hình message** | Tài nguyên + method; JSON | Frame text/binary; ứng dụng tự định nghĩa | Event text có field chuẩn | RTP cho media, SCTP cho data | Message có kiểu; protobuf |
| **Chiều giao tiếp** | Request/response | Full-duplex | Server → client | Hai chiều giữa các peer | Request/response + streaming |
| **Streaming** | Không native | Luồng frame | Stream event một chiều | Media liên tục | Unary/server/client/bidirectional |
| **Browser** | Native | Native | Native | Native | Qua gRPC-Web + proxy |
| **Caching** | HTTP cache tự nhiên | Không có ngữ nghĩa cache | Có thể cache nhưng thường no-store | Không | Không mặc định |
| **Hợp đồng** | OpenAPI tùy chọn | Không có chuẩn | Định dạng event, không có schema | SDP thương lượng | `.proto` bắt buộc |
| **Payload** | Text, dễ đọc | Text/binary | Text UTF-8 | Media nhị phân, data tùy ý | Nhị phân |
| **Độ trễ** | Phụ thuộc round-trip | Thấp | Thấp, một chiều | Thấp nhất cho media | Thấp |
| **Chi phí hạ tầng** | Thấp | Trung bình (stateful) | Trung bình (mỗi client một kết nối) | Cao (TURN, SFU) | Trung bình (HTTP/2, LB) |
| **Scale** | Dễ, stateless | Khó, stateful | Trung bình, cần backplane | Khó, băng thông và relay | Trung bình |
| **Bảo mật** | TLS + HTTP auth | WSS + auth tùy ứng dụng | TLS + cookie/ticket | DTLS-SRTP bắt buộc | TLS/mTLS + metadata |
| **Observability** | Status, log, trace | Tự xây | Tự xây, cần đo buffer | Tự xây, cần đo QoS | Status code, interceptor |
| **Use case** | Public API, CRUD, cache | Chat, cộng tác, game | Notification, dashboard, LLM streaming | Gọi video, livestream, remote support | Nội bộ, polyglot, streaming |

---

## REST: tối ưu cho tài nguyên

REST mạnh nhất khi hệ thống được mô hình hóa bằng **tài nguyên** và client cần đọc/ghi chúng qua HTTP. Nó tận dụng được toàn bộ hạ tầng Web: cache, CDN, proxy, load balancer L7, công cụ debug, thư viện HTTP ở mọi ngôn ngữ.

Điểm mạnh:

- Tương thích rộng, gần như client nào cũng gọi được.
- Cache theo URL và conditional request.
- Dễ debug bằng mắt, dễ curl, dễ tài liệu hóa.
- Phù hợp public API, tích hợp đối tác, CRUD.
- Có thể mở rộng stateless.

Điểm yếu:

- Nhiều round-trip cho dữ liệu quan hệ phức tạp.
- Over-fetching/under-fetching.
- Không có streaming native.
- Hợp đồng lỏng nếu không dùng OpenAPI.
- Chatty khi gọi nội bộ giữa nhiều service.

REST không "chậm" một cách tuyệt đối. Với payload nhỏ, cache tốt và độ trễ mạng chiếm ưu thế, REST thường đủ nhanh và rẻ hơn về vận hành.

---

## WebSocket: kênh song công

WebSocket mạnh nhất khi cần một kênh **hai chiều, độ trễ thấp, tần suất cao** giữa browser và server. Nó giữ một kết nối TCP mở và gửi frame mà không cần request/response.

Điểm mạnh:

- Full-duplex thật sự.
- Độ trễ thấp, overhead frame nhỏ.
- Browser-native, không cần plug-in.
- Phù hợp chat, cộng tác, dashboard, game, trading.
- Có thể dùng subprotocol cho giao thức ứng dụng.

Điểm yếu:

- Không có request/response, status code, caching.
- Không có auth, reconnect, delivery semantics.
- Stateful, khó scale ngang.
- Bề mặt bảo mật lớn: CSWSH, XSS, message injection.
- Phải tự xây schema, routing, presence, pub/sub.
- Không có backpressure chuẩn.

WebSocket không thay thế REST. Nó chỉ thay thế **phần giao tiếp thời gian thực** mà REST không làm tốt.

---

## SSE: đẩy một chiều trên HTTP

SSE mạnh nhất khi server là bên duy nhất có dữ liệu mới và client chỉ cần nhận. Nó giữ một response HTTP mở, ghi event theo định dạng `text/event-stream`, và để `EventSource` lo phần parse, reconnect và resume.

Điểm mạnh:

- Đơn giản hơn WebSocket ở cả client và hạ tầng.
- Chạy trên HTTP thường: cookie, CORS, proxy, CDN đều dùng được.
- Reconnect và `Last-Event-ID` có sẵn.
- Text dễ debug, đọc được bằng mắt và bằng `curl`.
- Heartbeat bằng comment line, không sinh event cho ứng dụng.
- Phù hợp notification, dashboard, log tail, streaming token từ LLM.

Điểm yếu:

- Chỉ một chiều; client muốn gửi phải dùng request riêng.
- Chỉ UTF-8, không có binary native.
- Không có đảm bảo phân phối, không phải message bus.
- `EventSource` không đặt được header tùy ý, khó dùng bearer token.
- Mỗi client một kết nối sống, cần quản lý và backplane khi scale.
- Dễ hỏng vì buffer của proxy và compression filter.

SSE thường là lựa chọn đúng khi đội ngũ đang cân nhắc WebSocket nhưng nhận ra client chưa từng cần gửi gì lên ngoài vài request HTTP rời rạc.

---

## WebRTC: media và dữ liệu độ trễ thấp

WebRTC mạnh nhất khi nội dung là audio, video hoặc dữ liệu hai chiều tần suất cao, và độ trễ tương tác dưới một giây là yêu cầu thật. Nó dùng UDP, có cơ chế bù mất gói, ước lượng băng thông và mã hóa media mặc định.

Điểm mạnh:

- Độ trễ thấp nhất trong nhóm, phù hợp gọi thoại và video.
- Xử lý media chuyên sâu: codec, jitter buffer, echo cancellation.
- Media luôn mã hóa bằng DTLS-SRTP.
- Data channel cấu hình được ordered và reliability.
- Đi trực tiếp giữa các peer khi mạng cho phép, giảm tải server.

Điểm yếu:

- Phức tạp nhất: signaling, SDP, ICE, TURN, DTLS.
- Signaling không thuộc chuẩn, phải tự xây.
- Cần TURN cho một phần người dùng, kéo theo chi phí băng thông.
- Nhóm đông cần SFU hoặc MCU, là bài toán hạ tầng riêng.
- Không phù hợp broadcast 1 đến rất nhiều người xem.
- Khó debug hơn nhiều so với JSON trên HTTP.

WebRTC không thay thế WebSocket hay SSE. Nó chỉ thắng khi **media** và **độ trễ** là trung tâm của bài toán.

---

## gRPC: RPC có hợp đồng

gRPC mạnh nhất trong giao tiếp **service-to-service** nơi hợp đồng, hiệu năng và streaming quan trọng. Nó dùng protobuf để định nghĩa kiểu, HTTP/2 để multiplex, và codegen để giữ client/server đồng bộ.

Điểm mạnh:

- Hợp đồng kiểu mạnh, sinh code đa ngôn ngữ.
- Payload nhị phân, ít overhead.
- Multiplexing, flow control, streaming bốn kiểu.
- Deadline, metadata, status code chuẩn.
- Phù hợp microservices, polyglot, mobile backend.

Điểm yếu:

- Không gọi trực tiếp từ browser; cần gRPC-Web + proxy.
- Không cache theo HTTP.
- Debug khó hơn JSON.
- Schema coupling; thay đổi cần quy trình.
- Cần hạ tầng HTTP/2, LB và tooling phù hợp.
- Hệ sinh thái nhỏ hơn REST.

gRPC không thay thế REST cho public API. Nó thay thế REST/JSON ở những nơi hợp đồng và hiệu năng nội bộ quan trọng hơn tính phổ quát.

---

## Ba họ real-time khác nhau ở đâu

WebSocket, SSE và WebRTC đều được gọi là "real-time", nhưng chúng giải quyết ba bài toán khác nhau:

| Khía cạnh | WebSocket | SSE | WebRTC |
| :--- | :--- | :--- | :--- |
| **Đơn vị dữ liệu** | Frame tùy ý | Event text | RTP cho media, SCTP cho data |
| **Chiều** | Hai chiều | Một chiều | Hai chiều giữa các peer |
| **Transport** | TCP | HTTP | UDP |
| **Đi qua server** | Luôn luôn | Luôn luôn | Không, trừ TURN/SFU |
| **Media** | Không hỗ trợ native | Không | Có, kèm codec và jitter buffer |
| **Reconnect** | Tự xây | Có sẵn | ICE restart |
| **Bảo mật mặc định** | WSS nếu cấu hình | HTTPS nếu cấu hình | Bắt buộc DTLS-SRTP |
| **Chi phí hạ tầng** | Trung bình | Trung bình | Cao |
| **Phù hợp** | Chat, game, cộng tác | Notification, dashboard | Gọi video, livestream |

Nói ngắn gọn: **SSE là một chiều trên HTTP**, **WebSocket là hai chiều trên TCP**, **WebRTC là media trên UDP**. Chọn theo bản chất dữ liệu, không theo độ phổ biến.

---

## gRPC streaming và WebSocket khác nhau ở đâu

Cả hai đều hỗ trợ song công, nhưng chúng không cùng tầng:

| Khía cạnh | gRPC streaming | WebSocket |
| :--- | :--- | :--- |
| **Tầng** | RPC/IDL trên HTTP/2 | Giao thức khung trên TCP |
| **Hợp đồng** | `.proto` bắt buộc, message có kiểu | Không có; ứng dụng tự định nghĩa |
| **Đơn vị** | Method + stream của RPC | Kết nối + frame |
| **Ngữ nghĩa** | Status code, deadline, metadata | Không có; tự xây |
| **Browser** | Qua gRPC-Web; thường chỉ unary/server stream | Native |
| **Broadcast** | Không native; cần tự xây | Có thể tự xây trên nhiều kết nối |
| **Phù hợp** | Service-to-service, typed stream | Browser real-time, chat, fan-out |

Nói ngắn gọn: **gRPC streaming là một RPC có nhiều message**, còn **WebSocket là một kênh message** mà ứng dụng tự đặt ngữ nghĩa. Nếu hai service cần trao đổi dữ liệu có kiểu, có deadline và có lỗi chuẩn, gRPC streaming tốt hơn. Nếu browser cần một kênh tương tác tự do, WebSocket tốt hơn.

gRPC-Web là điểm cần lưu ý: nó không hỗ trợ client streaming và bidirectional streaming trong phần lớn triển khai, vì browser không expose đủ điều khiển HTTP/2. Vì vậy, nếu client là browser và cần song công thật sự, WebSocket thường là lựa chọn thực tế hơn.

---

## Cây quyết định

| Nếu bài toán là... | Chọn... | Vì sao |
| :--- | :--- | :--- |
| Public API, CRUD, cache, client đa dạng | REST | Tương thích, cache, tooling |
| Browser cần real-time hai chiều | WebSocket | Full-duplex, browser-native |
| Browser chỉ cần server push một chiều | SSE | Đơn giản hơn WebSocket, tự reconnect |
| Streaming token, log tail, tiến trình | SSE | Text một chiều, đi qua hạ tầng HTTP |
| Service-to-service có hợp đồng, streaming | gRPC | Protobuf, HTTP/2, deadline |
| Nội bộ polyglot, hiệu năng cao | gRPC | Codegen, nhị phân, multiplexing |
| Gọi video, audio, chia sẻ màn hình | WebRTC | Media độ trễ thấp, mã hóa mặc định |
| Livestream tương tác dưới một giây | WebRTC | Jitter buffer, congestion control |
| Broadcast 1 đến rất nhiều người xem | HLS/DASH qua CDN | Rẻ hơn WebRTC ở tầng phân phối |
| Event-driven, replay, nhiều consumer | Message broker | Không phải bài toán RPC/API đồng bộ |
| Cần cả năm | Kết hợp | REST biên, gRPC nội bộ, SSE/WebSocket real-time, WebRTC cho media |

Không có lựa chọn nào đúng cho mọi bài toán. Hãy liệt kê lực tác động: độ trễ, throughput, cache, browser, hợp đồng, kỹ năng đội ngũ, hạ tầng hiện có.

---

## Kết hợp trong một hệ thống

Một kiến trúc thực tế thường dùng nhiều phong cách:

- **REST ở biên**: public API, mobile, đối tác, CDN, cache.
- **gRPC ở trong**: giao tiếp giữa các microservice, service mesh, streaming nội bộ.
- **SSE cho notification và streaming một chiều**: trạng thái đơn hàng, log, token từ LLM.
- **WebSocket cho tương tác hai chiều**: chat, cộng tác, game.
- **WebRTC cho media**: gọi video, hỗ trợ khách hàng, livestream tương tác.
- **API gateway/BFF**: chuyển đổi giao thức, xác thực, rate limit, observability.

Ví dụ: một sàn thương mại điện tử có REST API cho client mua hàng, gRPC giữa service Order và Inventory, SSE cho trạng thái đơn hàng, WebSocket cho chat với nhân viên hỗ trợ, và WebRTC cho tính năng gọi video tư vấn. Mỗi phần chọn công cụ theo lực tác động của nó, không theo một tôn giáo công nghệ.

---

## Những hiểu lầm phổ biến

**"gRPC thay thế REST."** Không. gRPC mạnh ở nội bộ; REST vẫn là mặc định cho public API, browser và cache.

**"WebSocket thay thế REST."** Không. WebSocket không có request/response, status code, cache hay auth; nó chỉ giải quyết real-time.

**"SSE là WebSocket phiên bản nhẹ."** Không. SSE chỉ một chiều và chỉ text; nó không phải WebSocket thiếu tính năng mà là một công cụ khác cho một chiều dữ liệu khác.

**"SSE không scale vì giới hạn 6 kết nối."** Giới hạn đó thuộc HTTP/1.1 và tính theo browser, không phải theo server. HTTP/2 thay đổi bài toán, nhưng chi phí một kết nối sống cho mỗi client vẫn còn.

**"WebRTC là P2P thuần."** P2P là mục tiêu ưu tiên, không phải bảo đảm. TURN và SFU là phần bình thường của kiến trúc.

**"WebRTC tự signaling."** Không. Signaling nằm ngoài chuẩn và do ứng dụng tự xây.

**"gRPC luôn nhanh hơn REST."** Không hẳn. Với payload nhỏ, cache tốt hoặc độ trễ mạng chiếm ưu thế, khác biệt có thể không đáng kể. Benchmark phụ thuộc workload.

**"WebSocket là HTTP/2."** Không. WebSocket là giao thức riêng; nó có thể chạy trên HTTP/2 qua RFC 8441, nhưng không đồng nghĩa với HTTP/2.

**"REST không làm được real-time."** REST thuần là request/response, nhưng có thể kết hợp SSE, long polling hoặc WebSocket. Vấn đề là kiến trúc tổng thể, không phải nhãn REST.

**"Càng hiện đại càng tốt."** Công nghệ mới chỉ tốt khi khớp bài toán. Một hệ REST cộng SSE đơn giản, ổn định thường tốt hơn một hệ WebRTC phức tạp không cần thiết.

---

## Tổng kết

- Năm phong cách nằm ở các tầng khác nhau; chúng bổ sung, không thay thế nhau.
- REST tối ưu cho tài nguyên, cache và public API.
- WebSocket tối ưu cho kênh song công browser-native, độ trễ thấp.
- SSE tối ưu cho đẩy một chiều bằng text trên hạ tầng HTTP.
- WebRTC tối ưu cho media và dữ liệu độ trễ thấp giữa các peer.
- gRPC tối ưu cho RPC nội bộ có hợp đồng, hiệu năng và streaming.
- Chọn theo lực tác động của bài toán, không theo mức độ phổ biến.
- Một hệ thống lành mạnh thường kết hợp nhiều phong cách, với ranh giới rõ ràng.

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [RFC 6455: The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455.html) | Giao thức WebSocket |
| [WHATWG HTML: Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html) | Định dạng SSE, reconnect, `Last-Event-ID` |
| [W3C: WebRTC 1.0](https://www.w3.org/TR/webrtc/) | API, signaling ngoài chuẩn, bảo mật |
| [gRPC: Core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/) | Bốn kiểu RPC, channel, metadata, deadline |
| [gRPC-Web Protocol](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-WEB.md) | Giới hạn streaming của gRPC-Web |
| [MDN WebSockets API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API) | API và giới hạn browser |
| [MDN: Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events) | Giới hạn kết nối, hành vi browser |
| [Ably: gRPC vs WebSocket](https://ably.com/topic/grpc-vs-websocket) | So sánh khía cạnh vận hành |
| [Postman: State of the API 2025](https://www.postman.com/state-of-api/2025/) | Dữ liệu adoption REST, WebSocket, GraphQL |
| [Bitmovin: Video Developer Report 2025/2026](https://bitmovin.com/downloads/assets/bitmovin-9th-video-developer-report-2025-2026.pdf) | Tỷ lệ dùng WebRTC cho phân phối video |
| [CNCF Annual Survey 2025](https://www.cncf.io/reports/the-cncf-annual-survey-2025) | Mức sử dụng gRPC trong cloud-native |

---

## Liên quan

* [REST là gì và Vì sao nó Tồn tại](./restful_api/01_what_is_rest.md) — cùng câu hỏi **chọn mô hình giao tiếp**: REST là lựa chọn cho tài nguyên và cache trong bức tranh tổng thể.
* [WebSocket là gì và Vì sao nó Tồn tại](./websocket/01_what_is_websocket.md) — cùng câu hỏi **khi nào cần song công**: WebSocket là lựa chọn cho kênh real-time browser-native.
* [SSE là gì và Vì sao nó Tồn tại](./sse/01_what_is_sse.md) — cùng câu hỏi **khi nào chỉ cần đẩy một chiều**: SSE là lựa chọn tối giản trên hạ tầng HTTP.
* [WebRTC là gì và Vì sao nó Tồn tại](./webrtc/01_what_is_webrtc.md) — cùng câu hỏi **khi nào cần media độ trễ thấp**: WebRTC là lựa chọn cho tải media giữa các peer.
* [gRPC là gì và Vì sao nó Tồn tại](./grpc/01_what_is_grpc.md) — cùng câu hỏi **khi nào cần hợp đồng và streaming**: gRPC là lựa chọn cho RPC nội bộ hiệu năng cao.

---

[← Quay lại Web APIs](./README.md)
