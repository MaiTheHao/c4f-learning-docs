# SSE trong Thực tế: Scale, Bảo mật và Trade-off

## Table of Contents

- [Khi nào SSE thắng WebSocket và long polling](#khi-nào-sse-thắng-websocket-và-long-polling)
- [Mô hình fan-out](#mô-hình-fan-out)
- [Resume và ordering](#resume-và-ordering)
- [Backpressure và slow consumer](#backpressure-và-slow-consumer)
- [Bảo mật](#bảo-mật)
- [Vận hành: reconnect storm và vòng đời kết nối](#vận-hành-reconnect-storm-và-vòng-đời-kết-nối)
- [Serverless và gateway](#serverless-và-gateway)
- [Adoption và Trade-off](#adoption-và-trade-off)
- [Tổng kết](#tổng-kết)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## Khi nào SSE thắng WebSocket và long polling

Ba lựa chọn này không cùng tầng. Long polling là một kỹ thuật giả lập đẩy bằng request lặp; SSE là một định dạng stream một chiều có chuẩn; WebSocket là một giao thức song công riêng. Câu hỏi đúng là bài toán cần **chiều giao tiếp** nào, **payload** gì và **hạ tầng** nào đã có.

| Tiêu chí | Long polling | SSE | WebSocket |
| :--- | :--- | :--- | :--- |
| Chiều | Server → client, qua request lặp | Server → client | Hai chiều |
| Transport | HTTP | HTTP | TCP sau Upgrade |
| Payload | Bất kỳ | Text UTF-8 | Text hoặc binary |
| Reconnect | Tự viết | Có sẵn | Tự viết |
| Resume | Tự viết | `Last-Event-ID` | Tự viết |
| Qua proxy/CDN | Tốt | Tốt, trừ buffer và timeout | Cần cấu hình |
| Chi phí server | Request ngắn, nhiều | Một kết nối sống mỗi client | Một kết nối sống mỗi client |
| Độ phức tạp ứng dụng | Thấp | Thấp | Cao |

Ba kết luận thực dụng:

- Nếu dữ liệu chỉ đi một chiều và là text, **SSE là mặc định**; long polling chỉ còn chỗ khi môi trường không cho giữ kết nối dài.
- Nếu cần client gửi liên tục với độ trễ thấp, **WebSocket** đúng hơn; đừng cố ghép hai chiều bằng hai stream SSE.
- Nếu chỉ cần cập nhật thưa, **polling thường** vẫn là lựa chọn rẻ nhất về vận hành; SSE chỉ đáng khi độ trễ hoặc tần suất đủ cao.

---

## Mô hình fan-out

SSE có một tính chất định hình toàn bộ kiến trúc: **mỗi client là một kết nối HTTP sống**. Với một server đơn lẻ, điều này đơn giản. Với nhiều instance sau load balancer, nó tạo ra câu hỏi: event được sinh ở instance A thì làm sao tới client đang nối vào instance B?

Câu trả lời tiêu chuẩn gồm bốn thành phần:

1. **Mỗi client một kết nối dài**, do một instance giữ.
2. **Pub/sub backplane** để mọi instance nhận được event, thường là Redis, NATS hoặc Kafka.
3. **Presence** để biết client nào đang ở instance nào, tránh gửi event cho người không còn kết nối.
4. **Replay buffer** để phục vụ `Last-Event-ID` khi client reconnect vào instance khác.

Có hai cách bố trí backplane, với Trade-off rõ ràng:

| Cách | Cơ chế | Đánh đổi |
| :--- | :--- | :--- |
| **Filter trước khi publish** | Chỉ publish cho session đang mở | Ít traffic, nhưng chi phí duy trì filter và TTL rất cao |
| **Broadcast rồi filter** | Publish cho mọi instance, mỗi instance tự lọc | Traffic backplane lớn hơn, nhưng logic đơn giản và dễ chịu lỗi |

Kinh nghiệm công bố từ các hệ thống lớn nghiêng về cách thứ hai: broadcast theo user hoặc tenant rồi lọc ở instance, vì chi phí duy trì bộ lọc chính xác thường lớn hơn chi phí traffic.

Một quyết định kiến trúc khác là **replay lấy từ đâu**. Ba lựa chọn phổ biến: một log dùng chung có thứ tự toàn cục, một stream riêng cho từng user, hoặc không replay mà gửi snapshot trạng thái mới. Lựa chọn thứ ba đơn giản nhất và thường đúng với dashboard, nơi trạng thái hiện tại quan trọng hơn lịch sử.

---

## Resume và ordering

`Last-Event-ID` chỉ là một chuỗi do server đặt. Toàn bộ ngữ nghĩa nằm ở cách server sinh và đọc nó.

| Kiểu id | Cách sinh | Phù hợp khi |
| :--- | :--- | :--- |
| **Số tăng dần toàn cục** | Log trung tâm cấp | Cần thứ tự toàn hệ thống, ít tenant |
| **Số tăng dần theo user** | Mỗi user một stream | Cần replay riêng, nhiều tenant |
| **Timestamp** | Thời điểm event | Chấp nhận trùng và lệch đồng hồ |
| **Không dùng id** | Không gắn id | Client luôn nhận snapshot mới sau reconnect |

Ba cạm bẫy cần xử lý:

- **Id không phải quyền truy cập.** Client có thể gửi bất kỳ chuỗi nào trong `Last-Event-ID`, kể cả id của user khác. Server phải kiểm tra quyền trước khi replay.
- **Id không đảm bảo không trùng.** Nếu event được phát lại từ nhiều nguồn, client có thể nhận trùng. Cần idempotency ở phía ứng dụng hoặc một id duy nhất cho mỗi event.
- **Id không đảm bảo thứ tự khi có nhiều partition.** Nếu backplane chia partition, thứ tự chỉ đúng trong một partition. Muốn thứ tự toàn cục phải trả giá bằng throughput.

Với dashboard và notification, cách đơn giản nhất thường đúng: không replay từng event, chỉ gửi trạng thái mới nhất khi client kết nối lại. Với log tail và audit trail, replay theo id là yêu cầu thật và cần thiết kế kỹ.

---

## Backpressure và slow consumer

SSE không có cơ chế backpressure ở tầng ứng dụng. Server ghi vào kết nối, và nếu client đọc chậm, dữ liệu phải đi đâu đó.

Chuỗi buffer trên đường đi gồm: buffer của ứng dụng, buffer của kernel, buffer của proxy, và cuối cùng là client. Mỗi tầng che giấu tình trạng chậm của tầng dưới, nên server có thể tưởng mọi thứ ổn trong khi client đã tụt lại rất xa.

Ba chiến lược xử lý, tăng dần theo độ phức tạp:

| Chiến lược | Cách làm | Phù hợp |
| :--- | :--- | :--- |
| **Cắt kết nối** | Đóng client khi queue vượt ngưỡng | Notification, dashboard; client sẽ reconnect và nhận trạng thái mới |
| **Bỏ event** | Giữ event mới nhất, bỏ event cũ | Số liệu realtime, nơi giá trị cũ không còn quan trọng |
| **Snapshot** | Gửi trạng thái đầy đủ thay vì bù từng event | Bảng điều khiển, trạng thái tổng hợp |

Điều không nên làm là để queue tăng không giới hạn. Một client mất mạng có thể giữ kết nối ở tầng TCP trong nhiều phút, trong khi ứng dụng tiếp tục ghi vào một queue không ai đọc. Đây là nguyên nhân phổ biến của tăng bộ nhớ từ từ rồi OOM.

Về phía giao thức, HTTP/2 có flow control theo stream nên có thể tạo áp lực ngược thật; HTTP/1.1 chỉ dựa vào TCP. Nhưng cả hai đều không thay thế được quyết định của ứng dụng về việc bỏ, gộp hay cắt.

---

## Bảo mật

SSE có bề mặt bảo mật rộng hơn vẻ ngoài của nó, vì nó là một kết nối sống lâu, nhận dữ liệu từ server và render ở client.

**Event stream injection.** Server thường ghi dữ liệu người dùng vào dòng `data:`. Nếu dữ liệu chứa CR hoặc LF, kẻ tấn công có thể chèn field mới, thậm chí cả một event giả. Sanitizer chỉ lọc LF thường bỏ sót CR đơn. Cách đúng là encode dữ liệu thành một dòng, ví dụ JSON không xuống dòng, hoặc loại bỏ cả CR và LF trước khi ghi.

**XSS qua `event.data`.** Client nhận text và thường render trực tiếp. Nếu dùng `innerHTML` hoặc template cho phép HTML, mọi nội dung từ server đều là vector tấn công. Điều này đặc biệt nguy hiểm khi stream là output của mô hình ngôn ngữ, vì nội dung do mô hình sinh có thể chứa HTML hoặc script. Luôn render bằng text node hoặc sanitize bằng thư viện đã kiểm chứng.

**CSRF.** `EventSource` là GET và trình duyệt tự gửi cookie. Nếu mở stream có tác dụng phụ (đăng ký kênh, khởi động job, ghi log), request cross-site có thể kích hoạt nó. Cần CSRF token hoặc kiểm tra `Origin` cho các endpoint đó.

**Token trong URL.** Vì `EventSource` không đặt được header, nhiều hệ thống gắn token vào query string. Token này xuất hiện trong log server, log proxy, lịch sử trình duyệt và công cụ phân tích. Nếu buộc phải dùng, hãy dùng ticket ngắn hạn, giới hạn một mục đích và gắn với phiên.

**Authorization theo từng event.** Một stream có thể sống lâu hơn một request thường. Kiểm tra quyền lúc mở kết nối là chưa đủ: quyền có thể bị thu hồi trong lúc stream đang mở. Cần kiểm tra lại trước khi gửi event quan trọng, hoặc giới hạn tuổi thọ stream để buộc xác thực lại.

Ngoài ra, stream riêng tư nên có `Cache-Control: no-store`, và nên giới hạn số kết nối đồng thời cho mỗi user để tránh một tài khoản mở hàng nghìn stream.

---

## Vận hành: reconnect storm và vòng đời kết nối

Reconnect là tính năng, nhưng ở quy mô lớn nó trở thành rủi ro vận hành. Khi deploy, toàn bộ instance cũ đóng kết nối gần như cùng lúc. Nếu client reconnect ngay và không có jitter, tải dồn vào instance mới trong vài giây.

Ba biện pháp thường được dùng cùng nhau:

- **Graceful drain**: instance cũ ngừng nhận kết nối mới, giữ kết nối hiện có thêm một khoảng rồi mới đóng.
- **Jitter**: server gửi `retry` khác nhau cho từng client, hoặc client tự randomize thời gian chờ. Đây là khuyến nghị thực hành, không phải hành vi được đặc tả bảo đảm.
- **Vòng đời hữu hạn**: ép mỗi stream có tuổi thọ tối đa, ví dụ vài chục phút, để load balancer phân bổ lại dần thay vì mọi kết nối cùng già.

Một lưu ý về backoff: đặc tả chỉ nói browser **có thể** thêm exponential backoff, không bắt buộc. Các đo đạc công bố cho thấy nhiều triển khai giữ khoảng chờ phẳng và không randomize. Vì vậy không nên thiết kế dựa trên giả định browser sẽ tự bảo vệ hệ thống.

Observability cho SSE cần những chỉ số khác API thường:

| Chỉ số | Ý nghĩa |
| :--- | :--- |
| Số kết nối đang mở | Tải thật của tầng fan-out |
| Tốc độ reconnect | Phát hiện sự cố mạng hoặc deploy |
| Thời gian từ lúc ghi event tới lúc client nhận | Phát hiện buffer |
| Tuổi trung bình của kết nối | Phát hiện stream bị treo |
| Số event bị bỏ do backpressure | Chất lượng trải nghiệm |

---

## Serverless và gateway

SSE cần một kết nối sống lâu, trong khi phần lớn hạ tầng serverless được thiết kế cho request ngắn. Đây là điểm va chạm kiến trúc, không phải lỗi cấu hình.

Ba tầng giới hạn thường gặp:

- **Function runtime**: thời gian chạy tối đa hữu hạn. Khi hết thời gian, function bị dừng và stream bị cắt giữa chừng; client nhận response đã bắt đầu nhưng body cụt.
- **API gateway**: nhiều sản phẩm mặc định buffer toàn bộ response, nên streaming chỉ hoạt động khi bật chế độ stream rõ ràng. Ngay cả khi bật, vẫn có trần thời gian và giới hạn về nén.
- **CDN**: có timeout đọc và timeout idle riêng, tính theo từng chặng giữa client, CDN và origin.

Các con số cụ thể khác nhau theo nhà cung cấp và thay đổi theo thời gian. Điều cần nhớ là **chuỗi timeout phải giảm dần từ ngoài vào trong**: client chờ lâu hơn CDN, CDN chờ lâu hơn gateway, gateway chờ lâu hơn function. Nếu ngược lại, tầng ngoài sẽ cắt kết nối trước khi tầng trong kịp kết thúc, và lỗi hiện ra ở nơi khó chẩn đoán nhất.

Với serverless, hai lối đi thực tế: dùng dịch vụ streaming chuyên dụng, hoặc chuyển tầng stream sang một service chạy trên máy ảo hoặc container giữ kết nối dài, còn phần xử lý sự kiện vẫn serverless.

---

## Adoption và Trade-off

Động lực adoption lớn nhất của SSE hiện nay là **streaming token từ các API mô hình ngôn ngữ lớn**. Các nhà cung cấp lớn dùng SSE làm transport mặc định cho chế độ streaming, vì nó đơn giản, đi qua hạ tầng HTTP sẵn có và đủ cho nhu cầu đẩy text một chiều. Một số còn bổ sung chế độ WebSocket cho các workflow cần nhiều vòng tool-call, nhưng SSE vẫn là mặc định.

Bảng Trade-off tổng thể:

| Khía cạnh | SSE | Hệ quả |
| :--- | :--- | :--- |
| Độ trễ | Thấp, không có round-trip lặp | Tốt cho notification và streaming |
| Độ phức tạp | Thấp ở client, trung bình ở hạ tầng | Proxy và nén là phần khó nhất |
| Scale | Mỗi client một kết nối | Cần backplane và quản lý kết nối |
| Chi phí | Chủ yếu là kết nối và băng thông | Rẻ hơn WebSocket về hạ tầng tuân thủ |
| Bảo mật | Phụ thuộc ứng dụng | Injection, XSS, CSRF đều phải tự xử lý |
| Tính hai chiều | Không có | Phải ghép với request HTTP hoặc WebSocket |
| Binary | Không native | Phải encode |
| Đảm bảo phân phối | Không có | Phải tự thiết kế replay và idempotency |

Kết luận thực dụng: SSE là lựa chọn tốt nhất khi bài toán là **một chiều, text, cần đi qua hạ tầng HTTP**, và khi đội ngũ chấp nhận đầu tư vào phần vận hành proxy cùng quản lý kết nối. Nó không thay thế WebSocket cho tương tác hai chiều, không thay thế message broker cho đảm bảo phân phối, và không thay thế WebRTC cho media.

---

## Tổng kết

- SSE thắng khi dữ liệu một chiều, text, và hạ tầng HTTP đã có; WebSocket thắng khi cần hai chiều; polling thắng khi cập nhật thưa.
- Kiến trúc fan-out cần mỗi client một kết nối, pub/sub backplane, presence và replay buffer.
- `Last-Event-ID` là con trỏ do server định nghĩa, không phải cơ chế bảo mật hay đảm bảo thứ tự.
- Backpressure phải được xử lý ở ứng dụng: cắt kết nối, bỏ event hoặc gửi snapshot.
- Bảo mật gồm event stream injection, XSS qua `event.data`, CSRF, token trong URL và authorization theo từng event.
- Reconnect storm khi deploy cần drain, jitter và vòng đời kết nối hữu hạn.
- Serverless và gateway có trần thời gian; chuỗi timeout phải giảm dần từ ngoài vào trong.
- Adoption hiện nay gắn mạnh với streaming token của các API LLM.

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [WHATWG HTML: Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html) | Reconnect, `Last-Event-ID`, heartbeat, giới hạn kết nối |
| [OWASP WSTG: Server-Sent Events](https://wstg.owasp.org/latest/15-Client-side/20-Server-Sent_Events/) | Injection, XSS, CSRF, token trong URL, authorization |
| [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html) | Flow control theo stream |
| [AWS: API Gateway response transfer mode](https://docs.aws.amazon.com/apigateway/latest/developerguide/response-transfer-mode.html) | Giới hạn thời gian và hành vi streaming |
| [AWS: Lambda Web Functions timeout](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-revisions-timeout.html) | Trần thời gian của function |
| [Cloudflare: Connection limits](https://developers.cloudflare.com/fundamentals/reference/connection-limits/) | Proxy read và idle timeout |
| [OpenAI: Streaming](https://platform.openai.com/docs/api-reference/streaming) | SSE là transport mặc định cho streaming |
| [Anthropic: Streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming) | Cấu trúc event và yêu cầu streaming |
| [Artera: Scalable SSE architecture](https://artera.io/blog/server-sent-events-architecture/) | Case study fan-out, backplane, replay |
| [AWS: Resilience for SSE over HTTPS](https://builder.aws.com/content/37s4EKZEFScKfd0lxYkfLnGZpHn/resilience-considerations-for-implementing-server-sent-events-over-https) | Drain, stagger retry, vận hành |

---

## Liên quan

* [Giao thức SSE: Event Stream, Reconnect và Transport](./02_event_stream_and_transport.md) — cùng câu hỏi **cơ chế đến vận hành**: reconnect, buffer và `Last-Event-ID` ở bài kia là nguyên liệu cho các quyết định scale ở đây.
* [WebSocket trong Thực tế: Vận hành, Bảo mật và Trade-off](../websocket/03_practice_and_tradeoffs.md) — cùng bài toán **real-time trong production**: WebSocket giải quyết song công, SSE giải quyết đẩy một chiều với ít phức tạp hơn.
* [WebRTC trong Thực tế: P2P, SFU và Trade-off](../webrtc/03_practice_and_tradeoffs.md) — cùng câu hỏi **chọn kênh theo loại tải**: SSE chỉ gánh text một chiều, WebRTC gánh media và dữ liệu độ trễ thấp.

---

[← Quay lại README](README.md)
