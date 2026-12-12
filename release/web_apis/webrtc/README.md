# WebRTC: Truyền thông Thời gian thực giữa các Peer

**WebRTC** là bộ tiêu chuẩn cho giao tiếp audio, video và dữ liệu với độ trễ thấp giữa các trình duyệt và thiết bị: phần API do W3C định nghĩa, phần giao thức do IETF định nghĩa, và một implementation mã nguồn mở làm nền cho mọi browser hiện đại. WebRTC ưu tiên đường truyền trực tiếp peer-to-peer nhưng không bắt buộc P2P, luôn mã hóa media bằng DTLS-SRTP, và cố tình để signaling ra ngoài chuẩn. Bộ tài liệu này đi từ bài toán độ trễ mà HTTP và WebSocket không giải quyết, qua SDP, ICE, STUN, TURN, DTLS và data channel, tới topology P2P mesh, SFU, MCU, vận hành TURN, bảo mật và Trade-off khi so với các phong cách còn lại.

---

## WebRTC là gì và Vì sao nó Tồn tại

Bài mở đầu đặt WebRTC vào bối cảnh truyền thông thời gian thực trước năm 2011: phụ thuộc plug-in, chất lượng thấp, khó cài đặt và khó cập nhật. Tài liệu giải thích WebRTC gồm những tầng nào (browser API, protocol suite, implementation), hành trình từ GIPS tới mã nguồn mở năm 2011 và W3C Recommendation năm 2025, cùng một phiên WebRTC nhìn từ trên xuống: capture, signaling, ICE, DTLS, rồi media và data. Bạn cũng sẽ thấy rõ những gì WebRTC **không** phải: không phải signaling protocol, không phải codec, không phải media server, không phải API server-side. [Xem chi tiết WebRTC là gì và Vì sao nó Tồn tại](./01_what_is_webrtc.md).

---

## Cơ chế: Signaling, ICE và Media Transport

Bài thứ hai đi vào chuỗi thiết lập kết nối: vì sao signaling nằm ngoài chuẩn và các lựa chọn WebSocket, HTTP hay SIP; SDP offer/answer mô tả phiên như thế nào; ICE thu thập candidate và thử từng cặp ra sao; STUN khác TURN ở đâu và khi nào TURN là bắt buộc; DTLS handshake sinh khóa cho SRTP và fingerprint xác thực peer; data channel trên SCTP hỗ trợ reliable hay unreliable, ordered hay unordered. Tài liệu cũng điểm qua API browser và cách codec được thương lượng ở mức khái niệm. [Xem chi tiết Cơ chế WebRTC](./02_signaling_ice_and_media.md).

---

## WebRTC trong Thực tế: P2P, SFU và Trade-off

Một cuộc gọi hai người và một phòng họp hai trăm người là hai bài toán kiến trúc khác nhau. Bài cuối so sánh P2P mesh, SFU và MCU trên các trục băng thông, CPU, số peer và chất lượng; giải thích SFU forward mà không transcode, vai trò của simulcast và SVC; đi qua vận hành TURN, media server, recording; và phân tích bề mặt bảo mật gồm quyền camera/mic, lộ IP qua ICE, `iceTransportPolicy: relay`, giới hạn của E2EE khi có SFU. Tài liệu kết thúc bằng use case điển hình, những trường hợp **không** nên dùng WebRTC và Trade-off tổng thể. [Xem chi tiết WebRTC trong Thực tế](./03_practice_and_tradeoffs.md).

---

[← Quay lại Web APIs](../README.md)
