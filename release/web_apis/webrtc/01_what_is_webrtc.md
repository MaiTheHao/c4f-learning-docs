# WebRTC là gì và Vì sao nó Tồn tại

## Table of Contents

- [Vì sao cần một giao thức riêng cho real-time](#vì-sao-cần-một-giao-thức-riêng-cho-real-time)
- [WebRTC gồm những gì](#webrtc-gồm-những-gì)
- [Một phiên WebRTC nhìn từ trên xuống](#một-phiên-webrtc-nhìn-từ-trên-xuống)
- [Ai làm gì trong một phiên](#ai-làm-gì-trong-một-phiên)
- [Lịch sử ngắn](#lịch-sử-ngắn)
- [WebRTC không phải gì](#webrtc-không-phải-gì)
- [Khi nào nên và không nên dùng WebRTC](#khi-nào-nên-và-không-nên-dùng-webrtc)
- [Tổng kết](#tổng-kết)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## Vì sao cần một giao thức riêng cho real-time

Truyền video và audio không giống truyền tài liệu. Một file JSON đến chậm vài trăm mili giây vẫn hữu ích; một khung hình video đến chậm vài trăm mili giây thì trở thành hình ảnh giật, tiếng vọng và cuộc gọi không dùng được. Ba đặc tính của media real-time tạo ra khác biệt này:

- **Thời hạn rất ngắn**: dữ liệu chỉ có giá trị trong một khoảng thời gian nhỏ. Gói đến muộn coi như mất.
- **Chịu mất gói tốt hơn chịu trễ**: bỏ một khung hình và nội suy khung kế tiếp thường dễ chịu hơn chờ retransmission.
- **Nhịp đều quan trọng hơn thông lượng**: 20 mili giây một khung, đều đặn, tốt hơn vài khung dồn cục rồi im lặng.

TCP được thiết kế cho tính đúng đắn: mất gói thì retransmit, gói đến sai thứ tự thì chờ, và mọi stream trên cùng kết nối phải chờ nhau. Cơ chế này bảo đảm dữ liệu nguyên vẹn nhưng tạo ra **head-of-line blocking**, đúng thứ media real-time không thể chịu. WebSocket chạy trên TCP nên thừa hưởng toàn bộ giới hạn đó, dù nó giải quyết được bài toán server chủ động đẩy dữ liệu.

WebRTC chọn nền khác: UDP, kèm một tầng điều khiển đủ thông minh để bù mất mát, ước lượng băng thông, giữ nhịp phát và đồng bộ âm thanh với hình ảnh. Nó cũng mang theo những thứ mà một ứng dụng gọi video phải tự xây nếu dùng WebSocket: codec, jitter buffer, echo cancellation, điều chỉnh bitrate. Đó là lý do WebRTC không chỉ là một API, mà là cả một chồng giao thức.

---

## WebRTC gồm những gì

WebRTC là tên gọi chung của ba lớp, do hai tổ chức khác nhau định nghĩa:

| Lớp | Vai trò | Nơi định nghĩa |
| :--- | :--- | :--- |
| **Browser API** | `getUserMedia`, `RTCPeerConnection`, `RTCDataChannel` cho JavaScript | W3C |
| **Protocol suite** | ICE, DTLS, SRTP, SCTP, RTP và các định dạng liên quan | IETF |
| **Implementation** | Engine media và mạng bên dưới API | Mã nguồn mở, tích hợp trong browser |

Ba lớp này giải thích một nhầm lẫn phổ biến. Khi ai đó nói "WebRTC không hỗ trợ X", câu hỏi tiếp theo phải là: X thuộc lớp nào? Codec mới là việc của IETF và browser. API mới là việc của W3C. Còn media server, signaling hay xác thực không thuộc đặc tả nào cả, chúng là kiến trúc ứng dụng dựng trên WebRTC.

Điều quan trọng thứ hai: **signaling nằm ngoài chuẩn**. W3C nói rõ hai peer trao đổi thông tin phiên qua một kênh do ứng dụng tự chọn, thường là WebSocket hoặc HTTP. WebRTC định nghĩa cách hai peer nói chuyện sau khi đã tìm thấy nhau, không định nghĩa cách chúng tìm thấy nhau.

---

## Một phiên WebRTC nhìn từ trên xuống

Bỏ qua chi tiết, một phiên WebRTC đi qua năm chặng theo thứ tự:

1. **Capture**: mỗi bên lấy media từ camera, micro hoặc màn hình, kèm quyền truy cập do người dùng cấp.
2. **Signaling**: hai bên trao đổi mô tả phiên (SDP) và thông tin mạng (ICE candidate) qua server của ứng dụng.
3. **Kết nối mạng**: ICE thử nhiều đường đi giữa hai peer và chọn đường tốt nhất; khi mạng chặn trực tiếp, TURN làm trung gian.
4. **Bảo mật**: hai peer bắt tay DTLS trên đường đã chọn, sinh khóa cho SRTP.
5. **Truyền dữ liệu**: audio và video đi trong SRTP, dữ liệu ứng dụng đi trong data channel trên SCTP.

Điểm cần nhớ: **media không đi qua server signaling**. Server chỉ giúp hai bên tìm nhau; sau đó media đi trực tiếp hoặc qua TURN. Đây là khác biệt kiến trúc lớn so với WebSocket, nơi mọi message đều đi qua server.

---

## Ai làm gì trong một phiên

Một hệ thống WebRTC thực tế có nhiều thành phần hơn một ứng dụng Web thông thường:

| Thành phần | Vai trò | Có bắt buộc? |
| :--- | :--- | :--- |
| **Browser/client** | Capture, mã hóa, gửi và nhận media | Bắt buộc |
| **Signaling server** | Chuyển SDP và ICE candidate giữa các peer | Bắt buộc, do ứng dụng xây |
| **STUN server** | Giúp peer biết địa chỉ công khai của mình | Gần như luôn cần |
| **TURN server** | Relay media khi không thể kết nối trực tiếp | Bắt buộc cho một phần người dùng |
| **SFU/MCU** | Nhận và phân phối media cho nhóm đông | Tùy bài toán |

Sự phân chia này tạo ra một hệ quả vận hành quan trọng: chi phí của WebRTC không nằm ở CPU xử lý API mà ở **băng thông** và **hạ tầng relay**. Một ứng dụng chat dùng WebSocket chỉ cần một server; một ứng dụng gọi video cần signaling, STUN, TURN và có thể cả media server, mỗi thứ có mô hình scale riêng.

---

## Lịch sử ngắn

Ý tưởng WebRTC hình thành từ cuối thập niên 2000, khi Google tìm cách đưa giao tiếp thời gian thực vào browser mà không cần plug-in. Hai thương vụ quan trọng là Global IP Solutions, công ty sở hữu engine voice và video, và On2, công ty sở hữu công nghệ codec. Google công bố mã nguồn mở WebRTC vào tháng 5 năm 2011, cùng thời điểm IETF lập nhóm RTCWeb và W3C lập nhóm WebRTC.

Con đường chuẩn hóa dài hơn dự kiến. API và giao thức thay đổi qua nhiều vòng, browser triển khai không đồng đều, và các vấn đề tương thích kéo dài gần một thập kỷ. Đến tháng 3 năm 2025, WebRTC 1.0 mới đạt trạng thái W3C Recommendation. Sau đó, trọng tâm chuyển sang các phần mở rộng như Encoded Transform cho mã hóa đầu cuối, Screen Capture, SVC và MediaStream Recording; tên gọi "WebRTC NV" từng được dùng cho thế hệ API mới không còn là tên chính thức trong charter hiện hành.

---

## WebRTC không phải gì

| Không phải | Vì sao cần phân biệt |
| :--- | :--- |
| **Signaling protocol** | WebRTC không định nghĩa cách trao đổi offer/answer; ứng dụng phải tự chọn WebSocket, HTTP hay SIP. |
| **Codec** | WebRTC bắt buộc một số codec tối thiểu nhưng không định nghĩa codec mới; codec mới do IETF và browser quyết định. |
| **Media server** | SFU và MCU là kiến trúc ứng dụng, không thuộc đặc tả. Chọn SFU nào là quyết định vận hành. |
| **API server-side** | Đặc tả hướng tới user agent. Server chỉ là implementation, ví dụ Pion, mediasoup hay Janus. |
| **Giao thức P2P thuần** | P2P là mục tiêu ưu tiên, không phải bảo đảm. TURN và SFU là phần bình thường của kiến trúc. |
| **Giải pháp cho mọi real-time** | Chat text, notification hay đồng bộ trạng thái không cần WebRTC và không nên dùng nó. |

---

## Khi nào nên và không nên dùng WebRTC

WebRTC đáng giá khi độ trễ tương tác ở mức dưới một giây là yêu cầu thật, và khi nội dung là audio, video hoặc dữ liệu hai chiều tần suất cao.

| Bài toán | WebRTC có phù hợp? |
| :--- | :--- |
| Gọi video 1-1, họp nhóm nhỏ | Có |
| Livestream tương tác, đấu giá, đặt cược | Có |
| Telehealth, remote support có chia sẻ màn hình | Có |
| Game nhiều người chơi cần độ trễ thấp | Có, với data channel |
| Chat text, notification, dashboard | Không, WebSocket hoặc SSE đơn giản hơn |
| Phân phối video 1 đến rất nhiều người xem | Không, HLS/DASH qua CDN rẻ hơn nhiều |
| Truyền file lớn, request/response thông thường | Không, HTTP đủ và rẻ hơn |
| Đồng bộ trạng thái cần đảm bảo thứ tự tuyệt đối | Không, TCP hoặc message broker phù hợp hơn |

Một câu hỏi kiểm tra hữu ích: nếu người dùng chấp nhận trễ hai giây, WebRTC có còn cần thiết không? Nếu câu trả lời là không, gần như chắc chắn nên dùng công nghệ đơn giản hơn.

---

## Tổng kết

- WebRTC ra đời để giải quyết bài toán media real-time mà TCP, HTTP và WebSocket không giải quyết tốt.
- Nó là bộ tiêu chuẩn gồm browser API của W3C, protocol suite của IETF và implementation mã nguồn mở.
- Signaling nằm ngoài chuẩn; media đi trực tiếp hoặc qua TURN, không đi qua server signaling.
- Một phiên đi qua capture, signaling, ICE, DTLS rồi mới tới media và data channel.
- WebRTC 1.0 đạt W3C Recommendation năm 2025; trọng tâm hiện nay là các phần mở rộng.
- WebRTC không thay thế WebSocket, SSE hay HTTP; nó chỉ thắng khi media và độ trễ là trung tâm.

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [W3C: WebRTC 1.0](https://www.w3.org/TR/webrtc/) | Định nghĩa API, signaling ngoài chuẩn, trạng thái Recommendation |
| [WebRTC.org](https://webrtc.org/) | Tổng quan dự án, nền tảng hỗ trợ |
| [MDN: WebRTC API](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API) | Khái niệm, luồng kết nối, giao thức liên quan |
| [RFC 8445: ICE](https://datatracker.ietf.org/doc/rfc8445/) | Mục tiêu giảm latency, loss và chi phí vận hành |
| [RFC 8831: Data Channels](https://datatracker.ietf.org/doc/rfc8831/) | Data channel trên SCTP, use case |
| [CACM: WebRTC](https://cacm.acm.org/practice/webrtc/) | Bối cảnh lịch sử và động lực |
| [Google: Introducing WebRTC (2011)](https://webrtc.github.io/webrtc-org/blog/2011/05/03/introducing-webrtc-an-open-realtime-communications-project.html) | Thời điểm open-source và mục tiêu ban đầu |

---

## Liên quan

* [Cơ chế WebRTC: Signaling, ICE và Media Transport](./02_signaling_ice_and_media.md) — cùng trục **khái niệm đến cơ chế**: bài này giải thích WebRTC là gì, bài kia mổ xẻ SDP, ICE, DTLS và data channel.
* [So sánh các phong cách Web API](../comparison.md) — cùng câu hỏi **chọn mô hình giao tiếp**: WebRTC là lựa chọn theo loại tải, không theo mức độ phổ biến.

---

[← Quay lại README](README.md)
