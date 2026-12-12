# WebRTC trong Thực tế: P2P, SFU và Trade-off

## Table of Contents

- [Một cuộc gọi hai người khác một phòng hai trăm người](#một-cuộc-gọi-hai-người-khác-một-phòng-hai-trăm-người)
- [P2P mesh, SFU và MCU](#p2p-mesh-sfu-và-mcu)
- [SFU hoạt động thế nào](#sfu-hoạt-động-thế-nào)
- [Simulcast và SVC](#simulcast-và-svc)
- [Media server trong thực tế](#media-server-trong-thực-tế)
- [TURN và vận hành](#turn-và-vận-hành)
- [Bảo mật](#bảo-mật)
- [Use case và khi nào không nên dùng](#use-case-và-khi-nào-không-nên-dùng)
- [Trade-off tổng thể](#trade-off-tổng-thể)
- [Tổng kết](#tổng-kết)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## Một cuộc gọi hai người khác một phòng hai trăm người

WebRTC mô tả cách hai peer thiết lập và truyền dữ liệu. Nó không mô tả cách tổ chức một cuộc gọi nhiều người. Đó là lý do cùng một API nhưng hai bài toán vận hành hoàn toàn khác nhau.

Với hai người, đường trực tiếp giữa hai peer là đủ và rẻ nhất. Với hai trăm người, nếu mỗi người gửi media trực tiếp cho mọi người còn lại, mỗi máy phải upload hàng trăm luồng. Băng thông upload của một kết nối Internet thông thường không chịu nổi vài luồng video chất lượng cao, chưa nói tới hàng trăm. Đây là giới hạn vật lý, không phải giới hạn của WebRTC.

Bài toán đặt ra một câu hỏi kiến trúc: **ai chịu trách nhiệm nhân bản media?** Ba câu trả lời tương ứng với ba topology.

---

## P2P mesh, SFU và MCU

| | P2P mesh | SFU | MCU |
| :--- | :--- | :--- | :--- |
| **Media đi qua server** | Không | Có, nhưng không giải mã | Có, giải mã và trộn |
| **Upload mỗi publisher** | N−1 bản | 1 bản | 1 bản |
| **Download mỗi subscriber** | N−1 luồng | N−1 luồng, chọn layer | 1 luồng tổng hợp |
| **CPU server** | Không | Thấp, chủ yếu forwarding | Cao, decode và encode |
| **Băng thông server** | Không | Cao, tỉ lệ với số subscriber | Trung bình hơn |
| **Điều khiển từng track** | Có | Có | Mất, vì đã trộn |
| **Giới hạn thực tế** | Nhóm rất nhỏ | Trung bình đến lớn | Nhỏ đến trung bình |
| **Điểm hỏng** | Upload của từng peer | Egress của server | CPU của server |

**P2P mesh** đơn giản nhất về hạ tầng: không cần media server, chỉ cần signaling và STUN/TURN. Nhưng chi phí tăng theo bình phương số người tham gia, và chất lượng phụ thuộc thiết bị yếu nhất trong phòng. Tài liệu của các nhà cung cấp media server thường nêu con số thực tế chỉ khoảng hai đến ba peer cho video chất lượng cao.

**SFU** (Selective Forwarding Unit) là lựa chọn phổ biến cho nhóm vừa và lớn. Mỗi publisher gửi một bản lên server; server chuyển tiếp cho từng subscriber, chọn chất lượng phù hợp với điều kiện mạng của người đó. SFU không giải mã media nên CPU thấp, nhưng băng thông ra tỉ lệ với số subscriber.

**MCU** (Multiplexing Unit) giải mã tất cả luồng, trộn thành một luồng duy nhất rồi gửi cho từng người. Cách này tiết kiệm băng thông phía client và phù hợp thiết bị yếu, nhưng tốn CPU server và làm mất khả năng điều khiển từng track, ví dụ chỉnh âm lượng riêng của một người.

Trong thực tế hiện nay, SFU là điểm cân bằng được chọn nhiều nhất. MCU vẫn tồn tại ở các hệ thống hội nghị truyền thống hoặc khi cần tương thích thiết bị hạn chế.

---

## SFU hoạt động thế nào

SFU nghe đơn giản: nhận rồi gửi tiếp. Nhưng để làm đúng, nó phải giải quyết ba việc.

**Chọn luồng phù hợp.** Mỗi subscriber có điều kiện mạng riêng, thay đổi liên tục. SFU phải biết subscriber nào chịu được bao nhiêu băng thông và chọn layer tương ứng. Thông tin này đến từ báo cáo nhận của client và các cơ chế ước lượng băng thông ở tầng giao thức.

**Viết lại header.** Khi chuyển từ layer này sang layer khác, số thứ tự gói và timestamp phải được viết lại để client không thấy nhảy. Đây là chi tiết dễ làm hỏng hình ảnh nếu xử lý sai.

**Quản lý trạng thái phòng.** SFU phải biết ai đang publish gì, ai đang subscribe gì, ai vừa mất kết nối. Với hệ thống lớn, trạng thái này thường được đẩy sang một tầng điều phối riêng.

Điểm cần nhớ về chi phí: SFU không transcode nên CPU thấp hơn MCU, nhưng **băng thông ra tỉ lệ với số subscriber**. Với một phòng đông, chi phí chuyển từ CPU sang egress. Các benchmark công bố của nhà cung cấp thường cho thấy một máy chủ mạnh có thể phục vụ hàng trăm luồng 720p, nhưng con số phụ thuộc cấu hình, codec và mục đích sử dụng, nên chỉ nên xem là minh họa.

---

## Simulcast và SVC

Nếu publisher chỉ gửi một chất lượng, SFU buộc phải chọn giữa "mọi người nhận tốt" và "người mạng yếu bị giật". Hai kỹ thuật giải quyết vấn đề này.

**Simulcast** cho publisher gửi nhiều bản encode độc lập, ví dụ một bản độ phân giải cao, một bản trung bình và một bản thấp. SFU chọn bản phù hợp cho từng subscriber. Ưu điểm là đơn giản và tương thích rộng; nhược điểm là publisher tốn thêm băng thông upload và CPU encode.

**SVC** (Scalable Video Coding) cho publisher gửi một stream có nhiều layer, và SFU cắt bớt layer khi chuyển tiếp. Cách này tiết kiệm upload hơn simulcast, nhưng phụ thuộc codec và mức hỗ trợ của browser. VP8 chỉ hỗ trợ temporal layer, trong khi VP9 và AV1 hỗ trợ cả spatial layer.

| | Simulcast | SVC |
| :--- | :--- | :--- |
| Upload | Nhiều bản độc lập | Một stream nhiều layer |
| CPU publisher | Cao hơn | Thấp hơn |
| Phụ thuộc codec | Thấp | Cao |
| Chất lượng khi mạng đổi | Chuyển bản, có thể giật | Cắt layer, mượt hơn |
| Hỗ trợ browser | Rộng | Không đồng đều |

Trong thực tế, nhiều hệ thống dùng simulcast làm mặc định và bật SVC khi cả hai đầu hỗ trợ. Quyết định này ảnh hưởng trực tiếp tới chi phí băng thông và trải nghiệm khi mạng yếu.

---

## Media server trong thực tế

Ba sản phẩm mã nguồn mở thường được nhắc, với triết lý khác nhau:

| Sản phẩm | Mô hình | Phù hợp |
| :--- | :--- | :--- |
| **mediasoup** | Thư viện Node.js cộng worker C++; ứng dụng tự viết signaling và điều phối | Đội muốn kiểm soát kiến trúc, tự xây sản phẩm |
| **LiveKit** | SFU hoàn chỉnh kèm signaling, SDK và tính năng phòng | Đội muốn ra sản phẩm nhanh |
| **Janus** | Gateway đa mục đích, plugin cho từng giao thức | Cần cầu nối với SIP, RTSP hoặc hệ thống cũ |

Điểm chung: cả ba đều không giải mã media khi chỉ forward, đều hỗ trợ simulcast, và đều cần một tầng điều phối để scale ngang. Khác biệt nằm ở mức độ tự chủ so với mức độ tiện lợi.

Với recording, có hai lối: ghi ở client bằng MediaRecorder, hoặc ghi ở server bằng cách join như một participant hoặc dùng thành phần egress. Lối thứ hai đáng tin hơn nhưng tốn thêm tài nguyên, đặc biệt nếu cần trộn nhiều luồng thành một video.

---

## TURN và vận hành

TURN là thành phần dễ bị đánh giá thấp nhất. Nó không chỉ là "fallback khi P2P thất bại"; với một phần người dùng, nó là đường duy nhất.

Ba tình huống khiến TURN bắt buộc:

- NAT đối xứng, nơi mỗi kết nối ra dùng một cổng khác nhau và chỉ chấp nhận lưu lượng từ đích đã biết.
- Firewall doanh nghiệp chặn UDP ra ngoài.
- Mạng chỉ cho phép đi qua proxy, khiến kết nối trực tiếp không thể thiết lập.

Về dung lượng, các con số công bố thường được trích dẫn nhiều nhưng cần đọc kèm đơn vị đo:

| Con số | Đơn vị đo | Thời điểm |
| :--- | :--- | :--- |
| 22% | Trên mỗi conference | Đo năm 2016 |
| 17.7% | Trên mỗi cuộc gọi P2P đã kết nối, Chrome | Đo năm 2017 |
| Khoảng 4% | Trên mỗi cuộc gọi đi qua SFU | Cùng bộ dữ liệu 2017 |

Các đo đạc này đến từ một vài hệ thống cụ thể, không phải mẫu toàn cầu, và không có phép đo mới nào thay thế đáng tin. Vì vậy, dùng chúng để **lập kế hoạch dung lượng theo kịch bản**, không dùng như tỷ lệ cam kết.

Một điểm dễ bỏ sót: TURN không chỉ tốn băng thông mà còn tốn cả hai chiều. Mỗi gói đi từ client tới TURN rồi tới peer, nên egress của bạn tăng gấp đôi so với đường trực tiếp. Với ứng dụng có nhiều người dùng trong mạng doanh nghiệp, đây có thể là khoản chi lớn nhất trong toàn hệ thống.

---

## Bảo mật

WebRTC có mô hình bảo mật mạnh hơn phần lớn giao thức web khác, nhưng vẫn có những điểm cần chủ động xử lý.

**Media luôn mã hóa.** DTLS-SRTP là bắt buộc, không có chế độ plaintext. Tuy nhiên, nếu media đi qua SFU, SFU phải giải mã để forward, nên nó thấy nội dung. Mã hóa đầu cuối thật sự cần thêm một lớp khóa ở tầng ứng dụng, thường dựa trên Encoded Transform; đây là hướng đang được chuẩn hóa và có giới hạn về tương thích.

**Quyền truy cập thiết bị.** `getUserMedia` cần secure context, luôn hỏi người dùng và buộc browser hiển thị chỉ báo. Với iframe, cần cấu hình Permissions-Policy cho camera và micro, nếu không quyền sẽ bị chặn âm thầm.

**Lộ IP qua ICE.** Candidate chứa địa chỉ mạng, kể cả địa chỉ nội bộ. Browser hiện đại che địa chỉ nội bộ bằng tên mDNS, nhưng địa chỉ công khai vẫn có thể lộ. Khi cần giấu hoàn toàn, đặt `iceTransportPolicy` thành `relay` để chỉ dùng TURN; đánh đổi là mọi kết nối đều đi qua relay và chi phí tăng.

**Chia sẻ màn hình.** Dùng `getDisplayMedia`, cần thao tác người dùng, và nên hiển thị rõ đang chia sẻ gì. Đây là bề mặt riêng, không nên gộp chung với quyền camera.

**Signaling là mắt xích tin cậy.** Fingerprint trong SDP quyết định peer nào được chấp nhận. Nếu signaling bị sửa, kẻ tấn công có thể chen vào giữa. Vì vậy signaling phải dùng TLS, xác thực người dùng và kiểm tra quyền tham gia phòng.

---

## Use case và khi nào không nên dùng

| Bài toán | Vì sao WebRTC phù hợp |
| :--- | :--- |
| Gọi video 1-1, họp nhóm nhỏ | Độ trễ thấp, media đi trực tiếp |
| Livestream tương tác, đấu giá, đặt cược | Cần dưới một giây, có jitter buffer |
| Telehealth, tư vấn từ xa | Media hai chiều, chia sẻ màn hình |
| Remote support | Data channel cộng screen share |
| Game nhiều người chơi | Data channel unreliable, unordered |
| Chuyển file P2P | Data channel reliable, không qua server |

| Bài toán | Vì sao **không** nên dùng |
| :--- | :--- |
| Broadcast 1 đến rất nhiều người xem | HLS/DASH qua CDN rẻ hơn nhiều ở tầng phân phối |
| Chat text thuần, notification | WebSocket hoặc SSE đơn giản hơn, không cần ICE/TURN |
| Request/response thông thường | HTTP đủ, không cần dựng cả chồng giao thức |
| Đồng bộ trạng thái cần thứ tự tuyệt đối | TCP hoặc message broker phù hợp hơn |
| Người dùng trong mạng chặn UDP hoàn toàn | Mọi kết nối qua TURN, chi phí rất cao |
| Pipeline server-to-server | RTP thuần hoặc WebTransport hợp lý hơn |

Một câu hỏi kiểm tra hữu ích: nếu người dùng chấp nhận trễ hai giây, WebRTC có còn cần thiết không? Nếu câu trả lời là không, gần như chắc chắn nên dùng công nghệ đơn giản hơn.

---

## Trade-off tổng thể

| Tiêu chí | WebRTC | WebSocket | SSE | HTTP/REST |
| :--- | :--- | :--- | :--- | :--- |
| Transport | UDP | TCP | HTTP | HTTP |
| Độ trễ | Thấp nhất cho media | Thấp | Thấp, một chiều | Cao hơn |
| Xử lý mất gói | Bù mất mát, FEC/NACK | Retransmit, gây trễ | Retransmit | Retransmit |
| Media | Native, có codec và jitter buffer | Không | Không | Không |
| Hạ tầng cần | Signaling, STUN/TURN, có thể SFU | Một server | HTTP hiện có cộng backplane | HTTP hiện có |
| Chi phí chính | Băng thông TURN/SFU | Kết nối và server | Kết nối và backplane | Request |
| Độ phức tạp | Cao nhất | Trung bình | Thấp | Thấp |
| Debug | Khó | Trung bình | Dễ | Dễ |
| Firewall | Cần TURN khi UDP bị chặn | Tốt | Tốt | Tốt |

Checklist trước khi chọn WebRTC:

- Nội dung có phải media, hoặc dữ liệu hai chiều cần độ trễ dưới một giây?
- Có chấp nhận vận hành signaling, STUN, TURN và có thể cả SFU?
- Đã ước tính chi phí egress cho nhóm người dùng trong mạng doanh nghiệp chưa?
- Có phương án dự phòng khi UDP bị chặn không?
- Có yêu cầu mã hóa đầu cuối vượt qua SFU không, và đã tính tới giới hạn tương thích chưa?
- Đội ngũ có kinh nghiệm debug SDP, ICE và chất lượng media không?

Nếu có hai câu trả lời "không" trở lên, khả năng cao bài toán chưa cần WebRTC.

---

## Tổng kết

- P2P mesh chỉ hợp với nhóm rất nhỏ; SFU là điểm cân bằng cho nhóm vừa và lớn; MCU tốn CPU và mất điều khiển từng track.
- SFU forward mà không transcode, nhưng băng thông ra tỉ lệ với số subscriber; chi phí chuyển từ CPU sang egress.
- Simulcast và SVC giải bài toán mỗi subscriber một điều kiện mạng, với Trade-off về upload và tương thích codec.
- TURN là thành phần bắt buộc với một phần người dùng; các con số tỷ lệ cần đọc kèm đơn vị đo và thời điểm.
- Media luôn mã hóa bằng DTLS-SRTP, nhưng SFU thấy plaintext; E2EE cần thêm một lớp ở tầng ứng dụng.
- WebRTC không thay thế WebSocket, SSE hay HTTP; nó chỉ thắng khi media và độ trễ là trung tâm.

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [W3C: WebRTC 1.0](https://www.w3.org/TR/webrtc/) | `iceTransportPolicy`, bảo mật, trạng thái đặc tả |
| [RFC 8827: WebRTC Security Architecture](https://www.rfc-editor.org/info/rfc8827/) | Yêu cầu mã hóa media |
| [RFC 8828: IP Address Handling](https://www.rfc-editor.org/info/rfc8828/) | Host candidate, mDNS, lộ IP |
| [RFC 8831: Data Channels](https://datatracker.ietf.org/doc/rfc8831/) | Use case của data channel |
| [LiveKit: SFU internals](https://docs.livekit.io/reference/internals/livekit-sfu/) | Mesh, SFU, MCU; giới hạn peer |
| [LiveKit: Benchmark](https://docs.livekit.io/transport/self-hosting/benchmark/) | Chi phí egress và CPU, chỉ dùng minh họa |
| [mediasoup: Design](https://mediasoup.org/documentation/v3/mediasoup/design/) | Kiến trúc worker, multi-stream transport |
| [MDN: WebRTC protocols](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Protocols) | Simulcast, SVC, STUN, TURN |
| [webrtcHacks: TURN usage stats](https://webrtchacks.com/usage-stats/) | 22% conference, đo 2016 |
| [fippo: What kind of TURN server](https://medium.com/@fippo/what-kind-of-turn-server-is-being-used-d67dbfc2ff5d) | 17.7% P2P, 4% qua SFU, đo 2017 |
| [LUMND: TURN relay percentage](https://www.lumnd.com/insights/webrtc-turn-relay-percentage/) | Không có con số toàn cầu mới đáng tin |
| [Bitmovin: Video Developer Report 2025/2026](https://bitmovin.com/downloads/assets/bitmovin-9th-video-developer-report-2025-2026.pdf) | Tỷ lệ dùng WebRTC cho phân phối video |
| [W3C: Encoded Transform](https://w3c.github.io/mediacapture-insertable-streams) | Mã hóa đầu cuối khi có SFU |

---

## Liên quan

* [Cơ chế WebRTC: Signaling, ICE và Media Transport](./02_signaling_ice_and_media.md) — cùng câu hỏi **cơ chế đến kiến trúc**: ICE, TURN và DTLS ở bài kia là nguyên liệu cho các quyết định topology ở đây.
* [WebSocket trong Thực tế: Vận hành, Bảo mật và Trade-off](../websocket/03_practice_and_tradeoffs.md) — cùng bài toán **real-time trong production**: WebSocket gánh message, WebRTC gánh media, và hai bài toán vận hành khác nhau.
* [SSE trong Thực tế: Scale, Bảo mật và Trade-off](../sse/03_practice_and_tradeoffs.md) — cùng câu hỏi **chọn kênh theo loại tải**: SSE đủ cho text một chiều, WebRTC cần thiết khi media và độ trễ là trung tâm.

---

[← Quay lại README](README.md)
