# SSE là gì và Vì sao nó Tồn tại

## Table of Contents

- [HTTP chỉ biết kéo, không biết đẩy](#http-chỉ-biết-kéo-không-biết-đẩy)
- [Ba lối cũ và cái giá của chúng](#ba-lối-cũ-và-cái-giá-của-chúng)
- [SSE xuất hiện](#sse-xuất-hiện)
- [SSE giải quyết những gì](#sse-giải-quyết-những-gì)
- [SSE không giải quyết những gì](#sse-không-giải-quyết-những-gì)
- [Quan hệ với HTTP streaming và Comet](#quan-hệ-với-http-streaming-và-comet)
- [Lịch sử chuẩn hóa](#lịch-sử-chuẩn-hóa)
- [Khi nào nên nghĩ tới SSE](#khi-nào-nên-nghĩ-tới-sse)
- [Tổng kết](#tổng-kết)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## HTTP chỉ biết kéo, không biết đẩy

HTTP được thiết kế quanh một nhịp rất đơn giản: client mở kết nối, gửi request, server trả response, rồi mọi thứ kết thúc. Mô hình này đủ cho trang tài liệu, hình ảnh và API CRUD, những bài toán mà client biết chính xác khi nào mình cần dữ liệu. Nó không đủ cho những bài toán mà **server biết thay đổi trước client**: một tin nhắn mới, một dòng log vừa sinh ra, một tác vụ vừa xong, một token vừa được mô hình ngôn ngữ sinh ra.

Trong mô hình request/response thuần, server không có cách nào chủ động gọi client. Muốn biết có gì mới, client phải hỏi lại. Khoảng cách giữa hai lần hỏi chính là độ trễ nhỏ nhất mà hệ thống có thể đạt được, và mỗi lần hỏi là một request HTTP đầy đủ với header, xác thực, định tuyến và log. Đây không phải vấn đề hiệu năng biên mà là vấn đề mô hình: **pull không thể thay thế push khi nguồn dữ liệu chủ động**.

---

## Ba lối cũ và cái giá của chúng

Trước khi có SSE, giới lập trình web giải quyết bài toán này bằng ba lối, mỗi lối đổi một loại chi phí lấy một loại lợi ích.

**Polling** là lối đơn giản nhất: client gọi lại theo chu kỳ cố định, ví dụ mỗi 3 giây. Nó dễ viết, dễ debug, chịu lỗi tốt, nhưng tạo ra hai loại lãng phí cùng lúc. Khi không có dữ liệu mới, request vẫn diễn ra và trả về rỗng. Khi có dữ liệu mới ngay sau lần hỏi trước, client vẫn phải chờ hết chu kỳ. Tăng tần suất để giảm độ trễ thì tăng tải; giảm tần suất để giảm tải thì tăng độ trễ. Không có điểm cân bằng nào tốt cho mọi thời điểm.

**Long polling** cải thiện bằng cách để server giữ request mở cho tới khi có dữ liệu hoặc tới timeout. Client nhận dữ liệu gần như ngay khi nó xuất hiện, rồi mở request mới. Độ trễ giảm mạnh, nhưng mỗi sự kiện vẫn cần một request và một response trọn vẹn, mỗi lần reconnect lại là một lần xác thực và định tuyến, và server phải quản lý số lượng lớn request đang treo. Khi sự kiện dày lên, long polling trở thành một dãy request nối đuôi nhau.

**Comet và HTTP streaming** đi xa hơn: server giữ một response mở và ghi dữ liệu dần xuống client, thay vì đóng response sau một message. Về bản chất đây là cách đúng, nhưng thời kỳ đó chưa có định dạng chuẩn. Mỗi ứng dụng tự đặt delimiter, tự parse, tự phát hiện mất kết nối, tự quyết định cách đánh dấu vị trí đã đọc. Proxy và trình duyệt có thể buffer response khiến dữ liệu không tới tay người dùng, và không có API chuẩn nào để làm việc này một cách nhất quán.

Cả ba lối đều dùng HTTP đúng theo cách nó được thiết kế, nhưng đều phải **giả lập** một kênh đẩy bằng các request lặp lại. Cái thiếu không phải là hạ tầng, mà là một hợp đồng chung: định dạng dữ liệu, cách parse, cách đánh dấu tiến độ và cách kết nối lại.

---

## SSE xuất hiện

Server-Sent Events chọn một hướng khác: thay vì giả lập đẩy bằng nhiều request, nó biến **một response HTTP thành một kênh đẩy có định dạng**. Server trả về `Content-Type: text/event-stream`, không khai báo `Content-Length`, và ghi từng event xuống khi chúng xảy ra. Kết nối được giữ mở cho tới khi một bên đóng.

Trên nền tảng đó, SSE thêm ba thứ mà Comet tự phát minh lại ở mỗi dự án:

- **Một định dạng dòng có luật rõ ràng**: mỗi event là một nhóm dòng `field: value`, kết thúc bằng một dòng trống. Bốn field được chuẩn hóa là `data`, `event`, `id` và `retry`.
- **Một API trình duyệt**: `EventSource` nhận URL, tự parse stream, tự dispatch `MessageEvent`, tự phát hiện mất kết nối và tự kết nối lại.
- **Một cơ chế resume**: server có thể gắn `id` cho từng event; khi reconnect, client gửi lại `Last-Event-ID` để server biết nên tiếp tục từ đâu.

Điểm cần nhấn mạnh: SSE không phải giao thức tầng transport mới. Nó không mở socket riêng, không thay đổi cách TCP hoạt động, không cần Upgrade handshake. Nó là **một content type cộng một bộ quy tắc parse**, chạy trên chính HTTP/1.1 hoặc HTTP/2. Chính vì vậy nó đi qua cookie, CORS, xác thực, load balancer và CDN giống như mọi response khác, một lợi thế vận hành rất lớn so với các giao thức cần hạ tầng riêng.

Một điểm dễ nhầm: SSE chỉ có một chiều. Kênh này để server gửi xuống client, không phải để client gửi lên. Nếu ứng dụng cần client nói chuyện liên tục với server, đó là bài toán của WebSocket hoặc của một request HTTP riêng.

---

## SSE giải quyết những gì

SSE phù hợp khi hội đủ ba điều kiện: dữ liệu đi **một chiều** từ server xuống, nội dung là **text**, và hệ thống muốn **tận dụng hạ tầng HTTP sẵn có**.

Cụ thể, nó cho ta:

- **Đẩy thật sự, độ trễ thấp**: server ghi event ngay khi có, không chờ chu kỳ polling.
- **Reconnect có sẵn**: `EventSource` tự kết nối lại khi mất mạng, và gửi kèm `Last-Event-ID`. Ứng dụng không phải viết vòng lặp reconnect cơ bản.
- **Ranh giới message rõ ràng**: dòng trống kết thúc event, nên không cần tự đặt delimiter.
- **Đi qua hạ tầng HTTP**: cookie, CORS, xác thực, proxy, CDN, load balancer đều hoạt động như với response thường.
- **Debug dễ**: stream là text, đọc được bằng mắt, kiểm tra được bằng `curl`.
- **Heartbeat tự nhiên**: một dòng comment đủ để giữ kết nối sống qua proxy mà không sinh event cho ứng dụng.

Những đặc tính này giải thích vì sao SSE là lựa chọn mặc định cho notification, dashboard cập nhật liên tục, log tail, thanh tiến trình và đặc biệt là **streaming token của các API mô hình ngôn ngữ lớn**, nơi server cần gửi từng mẩu text ngay khi sinh ra.

---

## SSE không giải quyết những gì

SSE rất mỏng, và sự mỏng này là có chủ đích. Cần phân biệt rõ nó **không** làm gì:

| Không phải | Hệ quả thực tế |
| :--- | :--- |
| **Kênh hai chiều** | Client không gửi event lên qua `EventSource`. Muốn gửi lên phải dùng request HTTP riêng hoặc WebSocket. |
| **Giao thức binary** | Stream luôn giải mã UTF-8, không chỉ định được charset khác. Dữ liệu nhị phân phải encode thành text. |
| **Message bus** | Không có ack, không lưu event, không đảm bảo phân phối. `Last-Event-ID` chỉ là con trỏ do client gửi lên, server phải tự giữ dữ liệu để replay. |
| **Cơ chế xác thực** | `EventSource` chỉ nhận URL và tùy chọn `withCredentials`, không đặt được header tùy ý. Xác thực phải giải bằng cookie, ticket ngắn hạn hoặc `fetch`. |
| **Bộ định tuyến message** | Không có khái niệm channel, topic hay subscription. Nếu cần, ứng dụng phải tự xây trên một stream hoặc dùng nhiều stream. |
| **Cơ chế chống mất event** | Reconnect chỉ nối lại kết nối. Việc bù các event đã lỡ là trách nhiệm của server và của logic replay. |

Nói cách khác, SSE là **transport**, không phải **log**, không phải **hàng đợi**, không phải **giao thức ứng dụng**. Mọi ngữ nghĩa về loại sự kiện, thứ tự, chống trùng, quyền truy cập đều nằm ngoài giao thức và thuộc về ứng dụng.

---

## Quan hệ với HTTP streaming và Comet

SSE và Comet dùng cùng một cơ chế nền: một response HTTP không kết thúc, dữ liệu được ghi dần. Khác biệt nằm ở chỗ SSE **chuẩn hóa** phần giao diện giữa server và client.

| Khía cạnh | Comet/HTTP streaming tự chế | SSE |
| :--- | :--- | :--- |
| Định dạng | Ứng dụng tự đặt delimiter | Chuẩn hóa `text/event-stream` |
| Parse | Tự viết parser | `EventSource` parse sẵn |
| Reconnect | Tự viết | Có sẵn, kèm backoff tùy browser |
| Resume | Tự đặt header/cursor | `id` + `Last-Event-ID` |
| Heartbeat | Tự đặt | Comment line |
| Ràng buộc | Tự do | Chỉ một chiều, chỉ UTF-8 |

Chính vì cùng nền tảng, các vấn đề vận hành của Comet vẫn còn nguyên với SSE: proxy có thể buffer, nén có thể giữ dữ liệu, load balancer có thể cắt kết nối theo timeout, và mỗi client vẫn chiếm một kết nối. Bài giao thức sẽ đi sâu vào những điểm này.

---

## Lịch sử chuẩn hóa

SSE ra đời khá sớm so với các chuẩn real-time khác. Ian Hickson viết bản đầu tiên năm 2004 với tên **Server Sent Events 1.0**, dùng một element `event-source` và MIME type riêng, khác xa bản ngày nay.

Quá trình chuẩn hóa đi qua W3C trong hơn một thập kỷ: Working Draft năm 2009, Last Call cuối năm 2009, Candidate Recommendation năm 2012, Recommendation năm 2015. Đến năm 2021, đặc tả này được W3C đánh dấu retired vì nội dung đã chuyển về **WHATWG HTML Living Standard**, nơi SSE nằm ở một mục riêng và tiếp tục được cập nhật cùng HTML.

Điều này có hệ quả thực tế khi tra cứu: nguồn đúng để đọc SSE ngày nay là WHATWG HTML Living Standard, không phải bản Recommendation cũ của W3C.

---

## Khi nào nên nghĩ tới SSE

Câu trả lời ngắn: khi server là bên duy nhất có chuyện để kể.

| Bài toán | SSE có phù hợp? |
| :--- | :--- |
| Thông báo, tin nhắn mới, trạng thái đơn hàng | Có |
| Dashboard, bảng giá, số liệu cập nhật liên tục | Có |
| Log tail, tiến trình tác vụ dài, streaming token từ LLM | Có |
| Chat hai chiều, game nhiều người chơi | Không, cần WebSocket |
| Truyền file, dữ liệu nhị phân, media | Không, cần giao thức khác |
| Đồng bộ trạng thái có đảm bảo thứ tự và chống mất | Không, cần message broker hoặc giao thức ứng dụng riêng |

Một quy tắc thực dụng: nếu bạn đang cân nhắc WebSocket nhưng nhận ra client chưa từng cần gửi gì lên ngoài vài request HTTP rời rạc, SSE thường là lựa chọn ít phức tạp hơn. Bài cuối của nhánh này sẽ đặt SSE cạnh WebSocket và long polling trên cùng một bảng quyết định.

---

## Tổng kết

- HTTP request/response không cho server chủ động đẩy dữ liệu; polling, long polling và Comet đều là cách giả lập kênh đẩy.
- SSE chuẩn hóa kênh đó thành một content type `text/event-stream` cộng API `EventSource`, chạy trên hạ tầng HTTP sẵn có.
- SSE mạnh ở đẩy một chiều, text, độ trễ thấp, reconnect có sẵn và khả năng đi qua proxy/CDN.
- SSE không phải kênh hai chiều, không phải binary transport, không phải message bus và không có cơ chế xác thực riêng.
- Đặc tả hiện hành nằm trong WHATWG HTML Living Standard, sau khi W3C retired bản Recommendation năm 2021.

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [WHATWG HTML: Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html) | Định nghĩa, interface `EventSource`, processing model, ghi chú tác giả |
| [MDN: Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events) | Tính một chiều, UTF-8, ví dụ sử dụng |
| [W3C: EventSource specification history](https://www.w3.org/standards/history/eventsource/) | Các mốc Working Draft, Recommendation, retired |
| [Ian Hickson: Server Sent Events 1.0 (2004)](https://hixie.ch/specs/html/server-sent-events/server-sent-events) | Bản đặc tả đầu tiên |

---

## Liên quan

* [Giao thức SSE: Event Stream, Reconnect và Transport](./02_event_stream_and_transport.md) — cùng trục **khái niệm đến cơ chế**: bài này giải thích vì sao SSE tồn tại, bài kia mổ xẻ định dạng event và processing model.
* [WebSocket là gì và Vì sao nó Tồn tại](../websocket/01_what_is_websocket.md) — cùng bài toán **server chủ động đẩy dữ liệu**: WebSocket chọn kênh song công, SSE chọn stream một chiều trên HTTP.
* [So sánh các phong cách Web API](../comparison.md) — cùng câu hỏi **chọn mô hình giao tiếp**: SSE là một lựa chọn trong bức tranh tổng thể, không đứng một mình.

---

[← Quay lại README](README.md)
