# Server-Sent Events: Kênh Đẩy Một Chiều trên HTTP

**Server-Sent Events (SSE)** là một định dạng stream một chiều trên HTTP, trong đó server giữ một response mở và gửi event xuống client ngay khi có dữ liệu, còn browser dùng API `EventSource` để parse, dispatch và tự động kết nối lại. SSE không phải một giao thức mới hay một message bus: nó là một `Content-Type` với framing theo dòng, được chuẩn hóa trong WHATWG HTML Living Standard, chạy trên chính hạ tầng HTTP mà ứng dụng đã có (cookie, CORS, load balancer, CDN). Bộ tài liệu này đi từ động lực ra đời, định dạng event và cơ chế reconnect, tới các bẫy vận hành ở proxy và HTTP/2, cách xác thực khi `EventSource` không cho đặt header, mô hình scale, bảo mật và Trade-off trong production.

---

## SSE là gì và Vì sao nó Tồn tại

Bài mở đầu đặt SSE vào bối cảnh HTTP vốn chỉ có request/response, nơi server không có kênh để chủ động đẩy dữ liệu. Từ polling, long polling và Comet, tài liệu giải thích cái giá của từng lối cũ, vì sao một định dạng stream chuẩn hóa cùng API `EventSource` là cần thiết, và SSE thực sự cung cấp gì. Bạn cũng sẽ thấy rõ những gì SSE **không** giải quyết: giao tiếp hai chiều, binary native, đảm bảo phân phối, hay xác thực bằng header tùy ý đều không nằm trong giao thức. [Xem chi tiết SSE là gì và Vì sao nó Tồn tại](./01_what_is_sse.md).

---

## Giao thức: Event Stream, Reconnect và Transport

Bài thứ hai mổ xẻ cơ chế từ một dòng text tới một `MessageEvent` trong browser: định dạng `text/event-stream`, bốn field `data`, `event`, `id`, `retry`, comment dùng làm heartbeat, các quy tắc parse và dispatch, cơ chế tự reconnect cùng `Last-Event-ID`, và khác biệt giữa 204 với các mã lỗi khác. Tài liệu cũng giải thích hành vi trên HTTP/1.1 so với HTTP/2, ba tầng buffer ở proxy và compression filter, cách xác thực bằng cookie, ticket ngắn hạn hay `fetch` + `ReadableStream`. [Xem chi tiết Giao thức SSE](./02_event_stream_and_transport.md).

---

## SSE trong Thực tế: Scale, Bảo mật và Trade-off

Định dạng đơn giản, nhưng vận hành ở quy mô lớn mới là phần khó. Bài cuối trình bày mô hình fan-out với pub/sub backplane và replay buffer, backpressure và slow consumer, reconnect storm khi deploy cùng chiến lược drain và jitter, các bẫy serverless và gateway có trần thời gian, và bề mặt bảo mật gồm CSRF, event stream injection, XSS qua `event.data`, token lộ trong URL. Tài liệu kết thúc bằng bảng quyết định khi nào SSE thắng WebSocket hay long polling, cùng Trade-off tổng thể. [Xem chi tiết SSE trong Thực tế](./03_practice_and_tradeoffs.md).

---

[← Quay lại Web APIs](../README.md)
