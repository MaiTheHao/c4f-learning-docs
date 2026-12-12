# Cơ chế WebRTC: Signaling, ICE và Media Transport

## Table of Contents

- [Vì sao signaling nằm ngoài chuẩn](#vì-sao-signaling-nằm-ngoài-chuẩn)
- [SDP offer/answer](#sdp-offeranswer)
- [ICE: tìm đường giữa hai peer](#ice-tìm-đường-giữa-hai-peer)
- [STUN và TURN](#stun-và-turn)
- [DTLS và SRTP](#dtls-và-srtp)
- [Data channel trên SCTP](#data-channel-trên-sctp)
- [API browser](#api-browser)
- [Codec và negotiation](#codec-và-negotiation)
- [Tổng kết](#tổng-kết)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## Vì sao signaling nằm ngoài chuẩn

Hai peer WebRTC không thể tự tìm thấy nhau. Chúng cần trao đổi ba loại thông tin trước khi có thể nói chuyện: mô tả phiên (media nào, codec nào, tham số nào), thông tin mạng (địa chỉ và cổng mà mỗi bên có thể nhận), và trạng thái phiên (ai gọi ai, khi nào kết thúc). Việc trao đổi này gọi là **signaling**.

WebRTC cố tình không định nghĩa signaling. Đặc tả W3C chỉ nói thông tin được trao đổi qua một kênh do ứng dụng cung cấp, thường bằng WebSocket hoặc HTTP. Có ba lý do cho lựa chọn này:

- **Signaling gắn chặt với ứng dụng**: nó cần xác thực, danh bạ, trạng thái online, hàng đợi cuộc gọi, tính cước. Không có một giao thức chung nào phù hợp cho mọi sản phẩm.
- **Signaling phải sống sót qua thay đổi**: một ứng dụng có thể đổi từ WebSocket sang HTTP long polling mà không muốn đổi toàn bộ tầng media.
- **Chuẩn hóa signaling sẽ kéo theo chuẩn hóa nghiệp vụ**, điều mà cả W3C và IETF đều muốn tránh.

Trong thực tế, ba lựa chọn signaling phổ biến:

| Lựa chọn | Ưu điểm | Khi nào dùng |
| :--- | :--- | :--- |
| **WebSocket** | Hai chiều, độ trễ thấp, hạ tầng quen thuộc | Mặc định cho ứng dụng web |
| **HTTP** | Đơn giản, chịu proxy tốt | Signaling thưa, ít tương tác |
| **SIP** | Tương thích tổng đài và PSTN | Khi cần đấu nối điện thoại truyền thống |

Điều quan trọng về bảo mật: signaling phải được bảo vệ. Nó mang fingerprint dùng để xác thực phiên media, nên nếu kẻ tấn công sửa được signaling, họ có thể chen vào giữa hai peer.

---

## SDP offer/answer

SDP là một định dạng văn bản mô tả phiên. Nó không phải giao thức truyền tải, chỉ là dữ liệu mà hai bên trao đổi.

Một phiên bắt đầu bằng **offer** từ bên khởi tạo: danh sách media muốn gửi và nhận, codec hỗ trợ, thông tin transport, khóa ICE và fingerprint. Bên kia trả **answer**: tập con của offer mà nó chấp nhận, cùng thông tin transport của mình.

| Thành phần trong SDP | Ý nghĩa |
| :--- | :--- |
| Media line | Mỗi dòng mô tả một track audio, video hoặc data |
| Codec | Danh sách codec và tham số đi kèm |
| ICE credentials | Tên đăng nhập và mật khẩu dùng cho connectivity check |
| Fingerprint | Hash của certificate DTLS, dùng xác thực peer |
| Direction | Gửi, nhận hay cả hai |

Mỗi peer giữ hai mô tả: `localDescription` và `remoteDescription`. Trong một phiên đang chạy, browser còn phân biệt mô tả **pending** và **current**, để một lần đàm phán mới không phá phiên đang hoạt động. Đây là lý do các thao tác như thêm track giữa cuộc gọi cần một vòng renegotiation thay vì sửa trực tiếp.

Về phía ứng dụng, luồng cơ bản trông như sau:

```javascript
// Bên gọi tạo offer và gửi qua signaling
const offer = await peerConnection.createOffer();
await peerConnection.setLocalDescription(offer);
signaling.send({ type: "offer", sdp: offer.sdp });

// Bên nhận tạo answer và gửi ngược lại
await peerConnection.setRemoteDescription(offer);
const answer = await peerConnection.createAnswer();
await peerConnection.setLocalDescription(answer);
signaling.send({ type: "answer", sdp: answer.sdp });
```

Trong ứng dụng thật, cần thêm xử lý **glare** (hai bên cùng gửi offer), hàng đợi candidate đến trước khi có remote description, và chiến lược renegotiation thống nhất. Đó là lý do nhiều đội dùng thư viện signaling thay vì tự viết.

---

## ICE: tìm đường giữa hai peer

Hai peer thường nằm sau NAT và firewall. Địa chỉ mà ứng dụng biết có thể không phải địa chỉ mà peer kia nhìn thấy. ICE là khung giải quyết bài toán này bằng cách **thu thập nhiều khả năng và thử từng cặp**.

Mỗi khả năng gọi là một **candidate**, thuộc bốn loại:

| Loại candidate | Nguồn | Ý nghĩa |
| :--- | :--- | :--- |
| **Host** | Giao diện mạng của máy | Địa chỉ nội bộ, chỉ dùng được trong cùng mạng |
| **Server-reflexive** | Học từ STUN | Địa chỉ công khai mà server thấy |
| **Peer-reflexive** | Học trong lúc kiểm tra | Địa chỉ mới phát hiện khi nhận gói từ peer |
| **Relayed** | Cấp bởi TURN | Địa chỉ của server relay, luôn đi được nhưng tốn băng thông |

Quá trình gồm ba bước. Hai bên **gather** candidate và gửi cho nhau qua signaling. Sau đó chúng **kiểm tra** từng cặp bằng gói STUN, xếp theo độ ưu tiên. Cuối cùng một bên, gọi là **controlling agent**, chọn cặp tốt nhất và **nominate**; bên kia chờ quyết định.

Ba chi tiết vận hành đáng nhớ:

- **Trickle ICE** gửi candidate ngay khi tìm thấy thay vì chờ gom đủ, giúp giảm thời gian thiết lập.
- **ICE restart** cho phép thử lại toàn bộ khi mạng đổi, ví dụ chuyển từ Wi-Fi sang 4G. Ứng dụng nên kích hoạt khi trạng thái kết nối chuyển sang failed.
- **ICE-Lite** là biến thể cho server chỉ cung cấp host candidate và không chủ động kiểm tra, thường dùng cho media server.

Điểm cần nhấn mạnh: ICE không đảm bảo tìm được đường trực tiếp. Nó chỉ đảm bảo **thử hết những đường có thể**. Khi mọi đường trực tiếp thất bại, candidate relayed qua TURN là lối thoát.

---

## STUN và TURN

Hai giao thức này thường bị gộp làm một, nhưng vai trò khác hẳn nhau.

**STUN** giúp một peer biết địa chỉ công khai của mình. Nó gửi một gói tới server, server trả lại địa chỉ và cổng mà nó quan sát được. STUN không mang media, không giữ trạng thái phiên, và rất nhẹ. Nó cũng được dùng cho chính các gói kiểm tra của ICE.

**TURN** là relay. Khi hai peer không thể kết nối trực tiếp, mỗi bên mở một kênh tới TURN server, và server chuyển tiếp mọi gói giữa hai kênh. Media vẫn được mã hóa đầu cuối bằng DTLS-SRTP nên TURN không đọc được nội dung, nhưng nó gánh toàn bộ băng thông.

| | STUN | TURN |
| :--- | :--- | :--- |
| Vai trò | Phát hiện địa chỉ công khai | Relay media |
| Mang media | Không | Có |
| Chi phí băng thông | Gần như không | Gấp đôi trên đường truyền |
| Bắt buộc | Gần như luôn cần | Cần cho một phần người dùng |
| Ảnh hưởng độ trễ | Không | Tăng nhẹ do đường đi vòng |

TURN trở thành bắt buộc trong ba tình huống: NAT đối xứng chỉ chấp nhận kết nối từ đích đã biết, firewall chặn UDP, và mạng doanh nghiệp chỉ cho phép đi ra qua proxy. Tỷ lệ người dùng cần TURN phụ thuộc mạng và topology; các con số công bố thường đến từ đo đạc cũ hoặc từ nhà cung cấp dịch vụ, nên chỉ nên dùng để lập kế hoạch dung lượng chứ không phải để cam kết.

Một lưu ý về chi phí: mỗi gói đi qua TURN tiêu tốn băng thông hai lần, một lần vào và một lần ra, cộng thêm chi phí mã hóa. Đó là lý do luôn ưu tiên đường trực tiếp và chỉ dùng relay khi không còn cách nào.

---

## DTLS và SRTP

WebRTC không có chế độ truyền media không mã hóa. Ngay sau khi ICE chọn được đường, hai peer bắt tay **DTLS** trên đường đó. Handshake này sinh ra khóa, và khóa đó được dùng cho **SRTP**, giao thức bảo vệ audio và video.

Ba điểm cần hiểu đúng:

- **Khóa sinh trên đường media**, không đi qua signaling. Signaling chỉ mang fingerprint để hai bên đối chiếu certificate.
- **Certificate là self-signed**, không dựa vào CA công khai. Niềm tin đến từ fingerprint trong SDP, nên signaling phải được bảo vệ toàn vẹn.
- **Data channel cũng nằm trong DTLS**, nên dữ liệu ứng dụng cũng được mã hóa mặc định.

Thứ tự thực tế là: ICE chọn đường, DTLS bắt tay, SRTP bảo vệ RTP và RTCP, SCTP bọc trong DTLS cho data channel. Nếu ai đó nói "WebRTC có thể tắt mã hóa để giảm CPU", câu trả lời là không, trừ khi thay đổi cả đặc tả.

Một giới hạn quan trọng: DTLS-SRTP bảo vệ trên **đường truyền**. Nếu media đi qua SFU, SFU phải giải mã để chuyển tiếp, nên nó thấy nội dung. Muốn mã hóa đầu cuối thật sự, cần thêm một lớp khóa ở tầng ứng dụng, thường dựa trên Encoded Transform.

---

## Data channel trên SCTP

WebRTC không chỉ truyền media. Nó còn có **data channel**, một kênh dữ liệu tùy ý giữa hai peer, chạy trên SCTP bọc trong DTLS.

Data channel cho phép chọn ngữ nghĩa truyền tải cho từng kênh:

| Thuộc tính | Giá trị | Ý nghĩa |
| :--- | :--- | :--- |
| **Ordered** | Có / không | Giữ thứ tự message hay cho phép đến lệch |
| **Reliability** | Đầy đủ / một phần | Retransmit tới khi tới nơi, hoặc giới hạn số lần |
| **Label** | Chuỗi | Tên kênh, dùng để phân biệt nhiều kênh |
| **Protocol** | Chuỗi | Gợi ý giao thức ứng dụng chạy bên trên |

Sự kết hợp này tạo ra những chế độ mà WebSocket không có. Đặt retransmission bằng 0 và bỏ ordered sẽ cho một kênh gần giống UDP: gói mất thì mất, không chờ, phù hợp cho trạng thái game. Giữ ordered và reliable sẽ cho một kênh giống TCP, phù hợp cho chat hoặc chuyển file.

Về API, data channel cố tình giống WebSocket: có `send`, có sự kiện message, có `bufferedAmount`. Nhưng transport khác căn bản:

| | WebSocket | RTCDataChannel |
| :--- | :--- | :--- |
| Transport | TCP qua server | SCTP trên DTLS/UDP, thường P2P |
| Địa chỉ | URL, origin | Không có URL hay origin |
| Ngữ nghĩa gói | Ordered, reliable | Cấu hình được |
| Đi qua server | Luôn luôn | Không, trừ khi qua TURN hoặc SFU |
| Chia sẻ với media | Không | Có thể chia sẻ congestion control với media |

Giới hạn thực tế: message quá lớn có thể gây head-of-line blocking nếu thiếu cơ chế interleaving, và kích thước tối đa phụ thuộc browser cũng như thông tin trong SDP. Với dữ liệu lớn, cần tự chia nhỏ và tự đánh số.

---

## API browser

Bốn nhóm API đủ để dựng một phiên:

| API | Vai trò |
| :--- | :--- |
| `getUserMedia` | Lấy audio, video từ thiết bị, kèm xin quyền |
| `getDisplayMedia` | Chia sẻ màn hình hoặc cửa sổ |
| `RTCPeerConnection` | Quản lý phiên: track, offer/answer, ICE, trạng thái |
| `RTCDataChannel` | Kênh dữ liệu tùy ý |

Bên trong `RTCPeerConnection` còn có các lớp transport có thể quan sát: `RTCIceTransport`, `RTCDtlsTransport`, `RTCSctpTransport`. Chúng hữu ích khi cần chẩn đoán vì cho biết lỗi nằm ở tầng nào.

Vài hành vi cần nhớ:

- `getUserMedia` chỉ chạy trong secure context, luôn cần người dùng cấp quyền, và browser phải hiển thị chỉ báo camera hoặc micro đang hoạt động.
- `RTCPeerConnection` không tự gửi offer đi đâu cả. Mọi trao đổi phải qua signaling do ứng dụng viết.
- Trạng thái kết nối có nhiều tầng: `iceConnectionState`, `connectionState`, `signalingState`. Mỗi tầng phản ánh một bước khác nhau, không thay thế nhau.

---

## Codec và negotiation

WebRTC bắt buộc browser hỗ trợ một bộ codec tối thiểu để đảm bảo hai browser khác nhà sản xuất vẫn nói chuyện được: VP8 và H.264 Constrained Baseline cho video, Opus và G.711 cho audio. Các codec khác như VP9, AV1 hay HEVC là tùy chọn và phụ thuộc phiên bản browser.

Negotiation diễn ra trong SDP: mỗi bên liệt kê codec mình hỗ trợ, hai bên chọn phần giao. Ứng dụng có thể tác động bằng cách đọc khả năng của thiết bị và đặt thứ tự ưu tiên mong muốn, nhưng không thể ép một codec mà bên kia không có.

Điều này giải thích vì sao chất lượng cuộc gọi khác nhau giữa các cặp thiết bị: cùng một ứng dụng, cùng mạng, nhưng tập codec giao nhau khác nhau. Với SFU, việc chọn codec còn bị ảnh hưởng bởi khả năng chuyển tiếp và các tính năng như simulcast.

---

## Tổng kết

- Signaling nằm ngoài chuẩn vì nó gắn với xác thực, nghiệp vụ và hạ tầng của từng ứng dụng; WebSocket là lựa chọn phổ biến nhất.
- SDP offer/answer mô tả phiên, không truyền dữ liệu; mỗi peer giữ local và remote description, có pending và current.
- ICE thu thập candidate và thử từng cặp; controlling agent chọn đường; ICE restart xử lý khi mạng đổi.
- STUN chỉ phát hiện địa chỉ, TURN relay media; TURN bắt buộc với NAT đối xứng và firewall chặn UDP.
- DTLS sinh khóa cho SRTP; media luôn mã hóa; fingerprint trong SDP là mắt xích tin cậy.
- Data channel trên SCTP cho phép chọn ordered và reliability, khác căn bản so với WebSocket.
- Codec được thương lượng qua SDP; chỉ một bộ tối thiểu là bắt buộc.

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [W3C: WebRTC 1.0](https://www.w3.org/TR/webrtc/) | Signaling ngoài chuẩn, API, ICE transport policy, bảo mật |
| [RFC 8445: ICE](https://datatracker.ietf.org/doc/rfc8445/) | Candidate, connectivity check, controlling agent, ICE restart |
| [RFC 5764: DTLS-SRTP](https://datatracker.ietf.org/doc/rfc5764/) | Keying material, bảo vệ RTP/RTCP |
| [RFC 8831: Data Channels](https://datatracker.ietf.org/doc/rfc8831/) | SCTP, ordered, reliability, so sánh WebSocket |
| [MDN: WebRTC protocols](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Protocols) | SDP, ICE, STUN, TURN, simulcast |
| [MDN: WebRTC connectivity](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Connectivity) | Luồng offer/answer và candidate |
| [MDN: Using data channels](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Using_data_channels) | Giới hạn message, bảo mật mặc định |
| [MDN: WebRTC codecs](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Formats/WebRTC_codecs) | Codec bắt buộc và tùy chọn |

---

## Liên quan

* [WebRTC là gì và Vì sao nó Tồn tại](./01_what_is_webrtc.md) — cùng trục **mô hình đến cơ chế**: bài kia giải thích WebRTC là gì, bài này mổ xẻ SDP, ICE, DTLS và data channel.
* [WebRTC trong Thực tế: P2P, SFU và Trade-off](./03_practice_and_tradeoffs.md) — cùng câu hỏi **cơ chế được triển khai thế nào**: ICE và TURN ở đây quyết định chi phí và topology ở bài kia.

---

[← Quay lại README](README.md)
