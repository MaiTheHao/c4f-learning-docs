# Giao thức SSE: Event Stream, Reconnect và Transport

## Table of Contents

- [Hợp đồng tối thiểu của một event stream](#hợp-đồng-tối-thiểu-của-một-event-stream)
- [Giải phẫu một event](#giải-phẫu-một-event)
- [Các quy tắc parse quan trọng](#các-quy-tắc-parse-quan-trọng)
- [Dispatch trong browser](#dispatch-trong-browser)
- [Reconnect và Last-Event-ID](#reconnect-và-last-event-id)
- [Heartbeat và keepalive](#heartbeat-và-keepalive)
- [HTTP/1.1 và HTTP/2](#http11-và-http2)
- [Proxy, CDN và nén](#proxy-cdn-và-nén)
- [Xác thực và CORS](#xác-thực-và-cors)
- [Khi EventSource không đủ](#khi-eventsource-không-đủ)
- [Tổng kết](#tổng-kết)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## Hợp đồng tối thiểu của một event stream

Một SSE stream là một response HTTP bình thường, chỉ khác ở ba điểm: content type, cách ghi dữ liệu và việc không kết thúc response.

- **Content type** phải là `text/event-stream`. Nếu server trả về loại khác, `EventSource` coi như lỗi và dừng.
- **Không có `Content-Length`** vì độ dài chưa biết tại thời điểm bắt đầu. Server dùng chunked transfer hoặc để kết nối đóng khi kết thúc.
- **Dữ liệu là UTF-8**, luôn luôn. Không có cách khai báo charset khác, và BOM ở đầu stream bị bỏ qua.

Response cũng nên có `Cache-Control: no-store` để tránh bị cache lại, và nên tránh nén cho content type này nếu hạ tầng không xử lý đúng.

Một điểm ít người biết: SSE không cần HTTP Upgrade, không cần header đặc biệt, không cần handshake. Về phía hạ tầng, nó chỉ là một request GET có response dài.

---

## Giải phẫu một event

Mỗi event là một nhóm dòng văn bản, kết thúc bằng một dòng trống. Mỗi dòng có dạng `field: value`. Bốn field được định nghĩa:

| Field | Vai trò | Ghi chú |
| :--- | :--- | :--- |
| `data` | Nội dung event | Nhiều dòng `data` được nối bằng newline |
| `event` | Tên loại event | Bỏ trống thì mặc định là `message` |
| `id` | Đánh dấu vị trí trong stream | Client lưu lại và gửi trong `Last-Event-ID` khi reconnect |
| `retry` | Thời gian chờ trước khi reconnect, tính bằng mili giây | Chỉ nhận chữ số ASCII |

Một dòng bắt đầu bằng dấu `:` là comment. Comment không tạo event, nhưng vẫn được gửi qua kết nối, nên được dùng làm heartbeat.

Đây là một stream hợp lệ với hai event và một heartbeat:

```text
: giữ kết nối sống

event: price
id: 1042
data: {"symbol":"ABC","price":31.5}

event: price
id: 1043
data: {"symbol":"ABC","price":31.7}
```

Vài chi tiết về cú pháp đáng nhớ:

- Dấu hai chấm phải theo sau tên field; khoảng trắng ngay sau dấu hai chấm bị bỏ, nên `data:abc` và `data: abc` cho cùng kết quả.
- Ký tự xuống dòng có thể là CRLF, CR hoặc LF; cả ba đều hợp lệ.
- Tên field phân biệt hoa thường, và field lạ bị bỏ qua hoàn toàn. Đây là cơ chế để giao thức tiến hóa mà không phá client cũ.

---

## Các quy tắc parse quan trọng

Phần lớn lỗi SSE trong thực tế đến từ việc giả định parser "chắc cũng hiểu ý mình". Sáu quy tắc dưới đây là hợp đồng thật:

1. **Chỉ dòng trống mới dispatch event.** Gom đủ `data` mà chưa có dòng trống thì chưa có event nào được gửi. Nếu stream kết thúc giữa event, phần dở bị bỏ.
2. **Nhiều dòng `data` được nối bằng newline.** Đây là cách gửi JSON nhiều dòng hoặc văn bản có cấu trúc mà không cần escape toàn bộ.
3. **`id` chứa ký tự NUL bị bỏ.** Nếu giá trị id không hợp lệ, client giữ id cũ thay vì ghi đè.
4. **`id:` rỗng reset con trỏ.** Sau đó, lần reconnect kế tiếp sẽ không gửi `Last-Event-ID`.
5. **`retry` chỉ nhận chữ số.** Giá trị không phải số bị bỏ qua, và thời gian chờ vẫn theo mặc định của browser.
6. **Event không có `id` vẫn thừa hưởng id gần nhất.** `lastEventId` không bị reset sau mỗi event, nó chỉ thay đổi khi gặp field `id`.

Quy tắc 5 và 6 giải thích một hành vi hay gây bối rối: nếu server chỉ gắn `id` cho một số event, các event sau vẫn mang id cũ. Điều này hữu ích khi id đại diện cho một mốc trong log, nhưng nguy hiểm nếu ứng dụng hiểu id là "định danh duy nhất của event".

---

## Dispatch trong browser

`EventSource` tạo ra một `MessageEvent` cho mỗi event hoàn chỉnh. Ba thuộc tính quan trọng:

- `data`: nội dung text, đã nối các dòng và cắt newline cuối.
- `lastEventId`: id hiện hành của stream tại thời điểm event.
- `origin`: origin của URL sau redirect, dùng cho kiểm tra bảo mật phía client.

Có hai cách lắng nghe, và chúng không tương đương:

| Cách | Nhận event nào |
| :--- | :--- |
| `source.onmessage` | Chỉ event không có field `event`, tức loại mặc định `message` |
| `source.addEventListener("price", ...)` | Chỉ event có `event: price` |

Đây là lỗi phổ biến khi kiểm thử: stream có event tên `message_start` nhưng handler chỉ gắn `onmessage`, nên không nhận được gì. Khi tích hợp với một API lạ, hãy đọc danh sách loại event trong tài liệu trước khi viết handler.

---

## Reconnect và Last-Event-ID

Reconnect là phần giá trị nhất và cũng dễ bị hiểu sai nhất của SSE.

Khi kết nối đứt, `EventSource` tự mở lại sau một khoảng chờ. Khoảng chờ này do browser quyết định, không do giao thức ấn định; đặc tả chỉ nói nó thường ở mức vài giây và browser **có thể** thêm exponential backoff. Server có thể đề xuất giá trị khác bằng field `retry`.

Khi mở lại, nếu client đã từng nhận event có `id`, nó gửi kèm header `Last-Event-ID`. Server dùng giá trị này để phát tiếp từ sau mốc đó. Toàn bộ phần replay do server làm; SSE không lưu event và không tự bù dữ liệu.

Ba nhánh kết thúc cần phân biệt rõ:

| Server trả về | Hành vi của `EventSource` |
| :--- | :--- |
| `204 No Content` | Ngừng reconnect. Đây là cách bảo client "hết chuyện rồi, đừng hỏi nữa". |
| `200` với `text/event-stream` | Tiếp tục stream, có thể kèm `Last-Event-ID`. |
| Mọi trường hợp khác (lỗi, sai content type, redirect lạ) | Fail và **không** tự reconnect. |

Nhánh thứ ba là cái bẫy lớn nhất. Trả `503` khi quá tải nghe có vẻ hợp lý, nhưng với `EventSource` nó là lệnh chấm dứt. Muốn client quay lại sau một khoảng, server nên trả `200`, gửi `retry` với giá trị mong muốn rồi đóng stream.

Vì backoff mặc định không đảm bảo jitter, một sự cố mạng có thể khiến hàng nghìn client reconnect cùng lúc. Bài thực tế sẽ đi vào chiến lược drain và jitter cho tình huống này.

---

## Heartbeat và keepalive

Một kết nối im lặng quá lâu sẽ bị cắt bởi proxy, load balancer, NAT hoặc chính browser. SSE giải quyết bằng comment line:

```text
: ping
```

Dòng này không tạo event, không ảnh hưởng handler, nhưng tạo lưu lượng đủ để giữ kết nối sống. Đặc tả gợi ý khoảng 15 giây một lần; con số thực tế phụ thuộc timeout của hạ tầng, nên nguyên tắc là **ngắn hơn timeout nhỏ nhất trên đường đi**.

Heartbeat còn là cách phát hiện kết nối chết. Nếu client không nhận được gì trong một khoảng dài hơn vài chu kỳ, ứng dụng có thể chủ động đóng và mở lại thay vì chờ TCP timeout.

---

## HTTP/1.1 và HTTP/2

SSE chạy trên cả hai phiên bản HTTP, nhưng hành vi rất khác.

Trên **HTTP/1.1**, mỗi stream chiếm một kết nối TCP. Khi không có HTTP/2, browser giới hạn số kết nối đồng thời cho mỗi origin, và giới hạn này áp dụng cho toàn bộ tab, không phải cho từng tab. Hệ quả: mở nhiều dashboard trong nhiều tab có thể làm cạn kết nối và khiến các request khác phải chờ. Đặc tả SSE có ghi chú riêng về vấn đề này và gợi ý các cách né, ví dụ dùng domain phụ hoặc chia sẻ một `EventSource` qua worker.

Trên **HTTP/2**, nhiều stream chia sẻ một kết nối TCP. Giới hạn chuyển từ "số kết nối" sang "số stream đồng thời", do client và server thương lượng. Con số thường được nhắc là khoảng 100, nhưng đây là giá trị cấu hình của từng cặp client-server, không phải hằng số của giao thức. HTTP/2 cũng có flow control theo từng stream, nên một client chậm không chặn các client khác trên cùng kết nối.

Cần phân biệt hai loại chi phí. HTTP/2 loại bỏ giới hạn phía browser, nhưng **không** loại bỏ chi phí phía server: mỗi client vẫn là một stream sống, vẫn chiếm bộ nhớ, vẫn cần được ghi dữ liệu. Multiplexing giúp browser dùng chung kết nối, không giúp server phục vụ ít client hơn.

---

## Proxy, CDN và nén

Đây là nơi SSE hỏng trong production nhiều hơn mọi chỗ khác, và lý do là có **ba tầng buffer độc lập**:

1. **Buffer của proxy** giữ response để tối ưu truyền tải.
2. **Compression filter** gom dữ liệu thành block trước khi nén, và không có tín hiệu "flush" rõ ràng cho stream.
3. **Application** không flush sau mỗi event.

Tầng thứ hai ít được chú ý nhất. Khi content type `text/event-stream` nằm trong danh sách được nén, dữ liệu nhỏ có thể bị giữ lại cho tới khi đủ block. Kết quả là event được tạo đúng nhịp nhưng người dùng chỉ thấy chúng xuất hiện thành từng cụm.

Cách phòng thủ thực dụng gồm ba việc, làm đồng thời:

- Cho upstream gửi header báo proxy không buffer, ví dụ `X-Accel-Buffering: no` với nginx.
- Tắt nén cho riêng location phục vụ stream, thay vì tắt nén toàn hệ thống.
- Gửi heartbeat đều đặn để kết nối không bị coi là idle.

Một chi tiết kiểm thử đáng nhớ: `curl -N` không gửi `Accept-Encoding`, nên nó có thể cho thấy stream chạy tốt trong khi browser thật bị buffer vì nén. Khi debug, phải kiểm tra bằng `curl --compressed -N` hoặc bằng chính browser.

Timeout cũng là biến số. Mỗi tầng có giới hạn riêng: proxy đọc, CDN giữ kết nối, gateway chờ response, serverless chạy function. Con số cụ thể thuộc về từng sản phẩm và thay đổi theo phiên bản, nên điều cần nhớ là **chuỗi timeout phải giảm dần từ ngoài vào trong**, và heartbeat phải ngắn hơn mắt xích nhỏ nhất.

---

## Xác thực và CORS

`EventSource` là một API rất hẹp: constructor chỉ nhận URL và một tùy chọn `withCredentials`. Không có chỗ để đặt `Authorization`, không có body, không có method khác ngoài GET. Đề xuất thêm header tùy ý đã được bàn từ năm 2016 và vẫn chưa có trong chuẩn.

Ba lối xác thực thực tế:

| Lối | Cách làm | Đánh đổi |
| :--- | :--- | :--- |
| **Cookie** | Dựa vào session cookie, bật `withCredentials` nếu khác origin | Đơn giản, nhưng phải xử lý CORS và CSRF đúng |
| **Ticket ngắn hạn** | Client đổi token lấy một ticket dùng một lần, gắn vào URL stream | Tránh lộ token dài hạn, nhưng thêm một round-trip |
| **Fetch + ReadableStream** | Tự gọi `fetch` với header đầy đủ, tự parse stream | Linh hoạt nhất, nhưng mất auto-reconnect của `EventSource` |

Với cookie, cần nhớ CORS không thay thế `SameSite` và ngược lại. Nếu frontend và backend khác origin, server phải trả `Access-Control-Allow-Origin` đúng origin và `Access-Control-Allow-Credentials: true`; nếu thiếu một trong hai, browser chặn đọc response dù request vẫn được gửi.

Với ticket trong URL, cần chấp nhận rằng URL có thể xuất hiện trong log, lịch sử proxy và công cụ phân tích. Ticket nên ngắn hạn, giới hạn một mục đích và gắn với phiên.

---

## Khi EventSource không đủ

`EventSource` thiếu ba thứ thường được cần: header tùy ý, method tùy ý và chiến lược retry tùy biến. Khi đó, có thể dùng `fetch` với `ReadableStream` để tự đọc stream và tự parse.

Đoạn dưới đây minh họa phần cốt lõi: đọc từng chunk, giải mã theo kiểu streaming và cắt event theo dòng trống.

```javascript
const response = await fetch("/events", {
  headers: { Authorization: `Bearer ${token}` },
});

const reader = response.body.getReader();
const decoder = new TextDecoder();
let buffer = "";

while (true) {
  const { value, done } = await reader.read();
  if (done) break;

  buffer += decoder.decode(value, { stream: true });
  const parts = buffer.split("\n\n");
  buffer = parts.pop();

  for (const part of parts) {
    handleEvent(parseEvent(part));
  }
}
```

Đổi lại sự linh hoạt này, ứng dụng phải tự làm những việc `EventSource` làm sẵn: reconnect, backoff, gửi `Last-Event-ID`, xử lý 204 và phân biệt lỗi tạm thời với lỗi vĩnh viễn. Nếu không cần header tùy ý, dùng `EventSource` vẫn là lựa chọn ít lỗi hơn.

---

## Tổng kết

- Một SSE stream là response `text/event-stream`, không có `Content-Length`, dữ liệu UTF-8, ghi dần và không đóng.
- Event gồm các dòng `field: value` kết thúc bằng dòng trống; bốn field là `data`, `event`, `id`, `retry`; comment dùng làm heartbeat.
- Chỉ dòng trống mới dispatch; event dở bị bỏ; `id` rỗng reset con trỏ; `retry` chỉ nhận chữ số.
- Reconnect là tự động, nhưng backoff phụ thuộc browser; `204` dừng hẳn, còn lỗi hoặc sai content type làm client fail vĩnh viễn.
- HTTP/1.1 giới hạn theo kết nối, HTTP/2 giới hạn theo stream; multiplexing không giảm chi phí phía server.
- Ba tầng buffer và nén là nguyên nhân phổ biến nhất khiến stream "chạy mà không thấy dữ liệu".
- `EventSource` không đặt được header tùy ý; cookie, ticket ngắn hạn hoặc `fetch` + `ReadableStream` là các lối đi thay thế.

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [WHATWG HTML: Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html) | Định dạng event, quy tắc parse, processing model, reconnect, ghi chú proxy |
| [MDN: Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events) | Field, giới hạn kết nối, ví dụ |
| [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html) | Multiplexing, flow control, stream |
| [nginx: proxy_buffering](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_buffering) | Hành vi buffer và `X-Accel-Buffering` |
| [nginx: gzip module](https://nginx.org/en/docs/http/ngx_http_gzip_module.html) | Buffer của compression filter |
| [OWASP WSTG: Server-Sent Events](https://wstg.owasp.org/latest/15-Client-side/20-Server-Sent_Events/) | Xác thực, CORS, injection |
| [Azure: fetch-event-source](https://github.com/Azure/fetch-event-source) | Giới hạn của `EventSource` và lối `fetch` thay thế |

---

## Liên quan

* [SSE là gì và Vì sao nó Tồn tại](./01_what_is_sse.md) — cùng trục **khái niệm đến giao thức**: bài kia giải thích động lực, bài này đi vào định dạng event và processing model.
* [SSE trong Thực tế: Scale, Bảo mật và Trade-off](./03_practice_and_tradeoffs.md) — cùng câu hỏi **cơ chế được vận hành thế nào**: reconnect và buffer ở đây là nguyên liệu cho các quyết định scale ở bài kia.
* [Giao thức WebSocket: Bắt tay, Khung dữ liệu và Kết nối](../websocket/02_protocol_and_handshake.md) — cùng trục **wire format**: WebSocket có frame và handshake riêng, SSE chỉ có dòng text trên HTTP.

---

[← Quay lại README](README.md)
