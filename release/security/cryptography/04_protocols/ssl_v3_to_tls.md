# SSLv3 và Bước chuyển sang TLS

## Table of Contents

- [SSLv3 và vị trí trong hệ sinh thái](#sslv3-và-vị-trí-trong-hệ-sinh-thái)
- [Mô hình xác thực và kết hợp mã hóa](#mô-hình-xác-thực-và-kết-hợp-mã-hóa)
- [Bắt tay SSLv3 qua bốn pha](#bắt-tay-sslv3-qua-bốn-pha)
- [Dẫn xuất khóa phiên](#dẫn-xuất-khóa-phiên)
- [SSL Record Protocol](#ssl-record-protocol)
- [Session và Connection](#session-và-connection)
- [Vì sao SSLv3 bị loại bỏ và bước chuyển sang TLS](#vì-sao-sslv3-bị-loại-bỏ-và-bước-chuyển-sang-tls)
- [Tổng kết](#tổng-kết)
- [Related](#related)

**SSLv3** là phiên bản đặt nền kiến trúc cho **TLS**, giao thức bảo mật dữ liệu trên socket mà các hệ thống hiện đại vẫn dùng. Bài này nhìn SSLv3 ở mức cấu trúc: các bên xác thực nhau thế nào, khóa phiên được dẫn xuất ra sao, record layer bảo vệ dữ liệu theo trình tự nào, và vì sao những lựa chọn đó bị thay thế trong TLS.

---

## SSLv3 và vị trí trong hệ sinh thái

**SSL** (Secure Sockets Layer) được thiết kế để bảo vệ dữ liệu trao đổi qua socket, phổ biến nhất là dữ liệu Web sau tiền tố `https://`. **SSLv3** là phiên bản định hình mô hình bắt tay và record layer mà **TLS** kế thừa; TLS sau đó được chuẩn hóa độc lập và tiếp tục tiến hóa qua các phiên bản 1.0, 1.1, 1.2 và 1.3. Ngày nay "SSL" thường được dùng như tên gọi quen miệng của TLS, nhưng trong bài này SSLv3 chỉ phiên bản cụ thể của giao thức cũ.

Về vị trí phân tầng, SSLv3 nằm trên tầng giao vận (TCP hoặc UDP) và dưới ứng dụng. Trong mô hình OSI, nó được xếp vào vùng **Session/Presentation Layer**; trong mô hình TCP/IP, nó là một lớp con nằm giữa tầng giao vận và tầng ứng dụng, hoặc được gộp vào **Application Layer**. Điểm khác biệt với **IPsec** là IPsec bảo vệ ở tầng mạng nên trong suốt với ứng dụng, còn SSLv3 bảo vệ ở tầng trên nên ứng dụng phải chủ động sử dụng giao thức.

---

## Mô hình xác thực và kết hợp mã hóa

SSLv3 kết hợp hai họ mã hóa: khóa bất đối xứng dùng trong bắt tay để xác thực và thiết lập bí mật phiên, còn khóa đối xứng bảo vệ dữ liệu sau khi bắt tay.

| Thành phần | Vai trò trong SSLv3 |
| :--- | :--- |
| **Xác thực một phía** | Mô hình phổ biến trên Web: server gửi chứng chỉ X.509 cho trình duyệt; người dùng thường xác thực bằng đăng nhập ứng dụng hoặc chỉ gửi chứng chỉ khi server yêu cầu |
| **Xác thực hai phía** | Server yêu cầu chứng chỉ client; cả hai bên kiểm tra chứng chỉ của nhau, tùy chọn |
| **Trao đổi khóa bất đối xứng** | RSA hoặc các biến thể Diffie-Hellman (Fixed, Ephemeral, Anonymous) để thỏa thuận bí mật phiên |
| **Mã hóa dữ liệu đối xứng** | Khóa phiên đối xứng bảo vệ từng bản ghi sau khi bắt tay |

Các họ thuật toán lịch sử xuất hiện trong SSLv3 đều đã lỗi thời:

| Vai trò | Họ thuật toán trong SSLv3 | Trạng thái |
| :--- | :--- | :--- |
| Mã hóa dữ liệu | `RC4`, `RC2`, `DES`, `3DES`, `IDEA` | Không khuyến nghị; `RC4`, `RC2`, `DES` và `IDEA` không còn dùng cho bảo vệ mới, `3DES` chỉ còn trong hệ thống legacy |
| Băm và MAC | `MD5`, `SHA-1` | Không khuyến nghị cho bảo vệ mới |

Biến thể **Anonymous Diffie-Hellman** không xác thực bên nào nên dễ bị **Man-in-the-Middle**; đây là lý do các bộ mã chỉ dùng anonymous DH bị loại khỏi thực tế.

---

## Bắt tay SSLv3 qua bốn pha

Trước khi truyền dữ liệu, hai bên chạy **SSL Handshake Protocol** gồm bốn pha, sử dụng 10 loại thông điệp Handshake (một số tùy chọn tùy tình huống):

| Pha | Mục tiêu | Thông điệp Handshake |
| :--- | :--- | :--- |
| **1. Thỏa thuận tham số** | Chốt phiên bản giao thức, giá trị ngẫu nhiên, Session ID, phương pháp nén và bộ mã | `hello_request` (tùy chọn), `client_hello`, `server_hello` |
| **2. Server xác thực** | Server gửi chứng chỉ và các tham số cần cho trao đổi khóa; có thể yêu cầu chứng chỉ client | `certificate`, `server_key_exchange` (tùy chọn, ví dụ khi dùng DH tạm thời), `certificate_request` (tùy chọn), `server_hello_done` |
| **3. Client trao đổi khóa và xác minh** | Client gửi chứng chỉ nếu được yêu cầu, gửi vật liệu trao đổi khóa và chữ ký xác minh | `certificate` (nếu được yêu cầu), `client_key_exchange`, `certificate_verify` (nếu client gửi chứng chỉ) |
| **4. Hoàn tất** | Hai bên chuyển sang tham số mã hóa mới và xác nhận toàn bộ handshake | `ChangeCipherSpec` (thông điệp của record layer), `finished` |

Thông điệp `finished` chứa giá trị băm hoặc MAC trên toàn bộ transcript handshake. Nó giúp hai bên xác nhận mình đã thấy cùng một chuỗi thông điệp, phát hiện sửa đổi hoặc hạ cấp (downgrade), và kết hợp với giá trị ngẫu nhiên mới của mỗi phiên để chống replay.

---

## Dẫn xuất khóa phiên

Sau khi trao đổi khóa, hai bên không dùng trực tiếp bí mật ban đầu mà dẫn xuất ra các khóa riêng cho từng mục đích:

1. **Pre-master secret**: với RSA key transport, client sinh một giá trị ngẫu nhiên (`48 byte`), mã hóa bằng khóa công khai của server rồi gửi trong `client_key_exchange`. Chỉ server có khóa bí mật mới giải mã được. Với Diffie-Hellman, hai bên tự tính được bí mật chung mà không gửi nó qua mạng.
2. **Master secret**: hai bên kết hợp pre-master secret với `ClientHello.Random` và `ServerHello.Random` qua hàm dẫn xuất để có `master_secret` (`48 byte`). Giá trị ngẫu nhiên từ cả hai phía ngăn kẻ tấn công ép hai phiên dùng chung bí mật.
3. **Khóa cho hai chiều**: từ master secret và các giá trị ngẫu nhiên, hai bên dẫn xuất sáu thành phần: hai khóa mã hóa, hai IV và hai khóa MAC, mỗi chiều một bộ.

Việc tách riêng khóa cho từng chiều và từng mục đích là nguyên tắc thiết kế quan trọng: mã hóa và xác thực không dùng chung khóa, và dữ liệu gửi đi không dùng chung khóa với dữ liệu nhận về.

---

## SSL Record Protocol

Sau bắt tay, mọi dữ liệu đều đi qua **SSL Record Protocol**. Mỗi bản ghi được xử lý theo trình tự:

1. **Phân mảnh** dữ liệu ứng dụng thành các khối tối đa `2^14` byte (`16 384` byte).
2. **Nén** nếu phương pháp nén đã thỏa thuận; SSLv3 không đặc tả phương pháp nén cụ thể nên mặc định không nén.
3. **Tính MAC** bằng hàm băm đã thỏa thuận (`MD5` hoặc `SHA-1`).
4. **Mã hóa** dữ liệu cùng MAC theo trình tự **MAC-then-Encrypt**.
5. **Gắn header** gồm `Content Type`, phiên bản (`3.0`) và độ dài.

Record layer phục vụ bốn loại nội dung:

| Content Type | Vai trò |
| :--- | :--- |
| **Handshake** | Các thông điệp bắt tay đã mô tả ở trên |
| **Change Cipher Spec** | Báo hiệu bên gửi chuyển sang bộ tham số mã hóa mới |
| **Alert** | Cảnh báo, thông báo lỗi hoặc đóng kết nối |
| **Application Data** | Dữ liệu ứng dụng như HTTP, SMTP hoặc dữ liệu tùy ý |

Điểm cần nhớ là MAC được tính trước khi mã hóa. Cách ghép **MAC-then-Encrypt** này chính là nơi phát sinh nhiều vấn đề bảo mật của SSLv3 khi kết hợp với các mode mã hóa khối dùng padding.

---

## Session và Connection

SSLv3 tách hai khái niệm thường bị dùng lẫn:

| Khái niệm | Ý nghĩa |
| :--- | :--- |
| **SSL Session** | Tập tham số bảo mật đã thỏa thuận: bộ thuật toán, chứng chỉ, bí mật phiên; tạo khi bắt tay đầy đủ |
| **SSL Connection** | Một kết nối giao vận cụ thể đang dùng các khóa dẫn xuất từ session |

Khi mở kết nối mới tới cùng một server, client có thể gửi lại Session ID để **session resumption** thay vì bắt tay đầy đủ. Hai bên giữ nguyên tập thuật toán đã thỏa thuận và bí mật phiên đã thiết lập, chỉ dùng hai giá trị `ClientHello.Random` và `ServerHello.Random` mới để dẫn xuất lại khóa mã hóa, IV và khóa MAC cho connection mới. Nhờ vậy connection mới không dùng lại đúng bộ khóa cũ, trong khi vẫn tiết kiệm chi phí xác thực chứng chỉ và trao đổi khóa.

---

## Vì sao SSLv3 bị loại bỏ và bước chuyển sang TLS

> [!WARNING]
> Không triển khai mới và không để SSLv3 bật trong cấu hình. SSLv3 đã bị loại bỏ vì lỗi cấu trúc và bộ thuật toán lỗi thời; hệ thống còn hỗ trợ nó có thể bị hạ cấp giao thức.

Các nguyên nhân chính:

- **MAC-then-Encrypt và padding lỗi**: lớp tấn công kiểu **POODLE** khai thác cách xử lý padding của mã hóa khối CBC trong SSLv3 để dần khôi phục bản rõ.
- **Thuật toán yếu**: `RC4` có thiên lệch thống kê, `DES` và `3DES` có khóa ngắn, `MD5` và `SHA-1` đã bị phá ở tính chống va chạm.
- **Thiếu AEAD và forward secrecy mặc định**: SSLv3 không có bộ mã **AEAD** tích hợp; các phương án trao đổi khóa tĩnh khiến lộ khóa dài hạn có thể giải mã cả những phiên đã ghi lại.
- **Rủi ro hạ cấp**: cơ chế thỏa thuận phiên bản và bộ mã cũ dễ bị ép xuống lựa chọn yếu hơn nếu cấu hình không chặt.

Bước chuyển sang TLS thay đổi dần từng trục:

| Trục | SSLv3 | TLS 1.2 | TLS 1.3 |
| :--- | :--- | :--- | :--- |
| **Bảo vệ bản ghi** | MAC-then-Encrypt, mã hóa khối CBC hoặc stream cipher | Có **AEAD** cho các bộ mã hiện đại, vẫn còn CBC trong hệ thống cũ | Chỉ dùng **AEAD** |
| **Trao đổi khóa** | RSA key transport hoặc DH tĩnh/tạm thời, không có forward secrecy mặc định | ECDHE/DHE cho **forward secrecy**; RSA key transport còn ở dạng legacy | Chỉ ephemeral DH/ECDHE, **forward secrecy** mặc định |
| **Xác thực** | Chứng chỉ server, chứng chỉ client tùy chọn | Chứng chỉ và chữ ký số | Chứng chỉ và chữ ký số, tách khỏi trao đổi khóa |
| **Hàm băm** | `MD5`, `SHA-1` | Hash mạnh hơn trong bộ mã hiện đại | Transcript hash và dẫn xuất khóa dùng hash mạnh |
| **Handshake** | Bốn pha, nhiều thông điệp | Cấu trúc tương tự, được tinh giản dần | Một vòng, mã hóa sớm sau `ServerHello` |

Chi tiết luồng TLS 1.2 và TLS 1.3, **forward secrecy** và vai trò chứng chỉ nằm ở bài [TLS: Bắt tay, Forward Secrecy và Vai trò của Chứng chỉ](./tls_handshake.md).

---

## Tổng kết

- SSLv3 là nền tảng kiến trúc của TLS, nằm trên tầng giao vận và dưới ứng dụng, khác IPsec ở chỗ ứng dụng phải chủ động dùng nó.
- SSLv3 kết hợp khóa bất đối xứng để xác thực và trao đổi khóa với mã hóa đối xứng để bảo vệ dữ liệu; các thuật toán lịch sử như `RC4`, `DES`, `MD5`, `SHA-1` đều đã lỗi thời.
- Handshake gồm bốn pha với 10 loại thông điệp; từ pre-master secret và hai giá trị ngẫu nhiên, hai bên dẫn xuất master secret và sáu thành phần khóa cho hai chiều.
- Record Protocol phân mảnh tối đa `2^14` byte, tính MAC rồi mã hóa theo **MAC-then-Encrypt**, và mang bốn loại bản ghi.
- Session có thể được tái sử dụng cho nhiều connection; connection mới dùng `Random` mới để dẫn xuất khóa mới.
- SSLv3 bị loại bỏ vì **MAC-then-Encrypt**, padding lỗi kiểu **POODLE**, thuật toán yếu, thiếu **AEAD** và **forward secrecy**; TLS 1.2/1.3 thay thế dần từng trục.

---

## Related

* [TLS: Bắt tay, Forward Secrecy và Vai trò của Chứng chỉ](./tls_handshake.md) — bước tiến lên TLS 1.2/1.3, **forward secrecy** và vai trò chứng chỉ hiện đại.
* [Mode of Operation và AEAD cho AES](../02_symmetric/aes_modes_aead.md) — đối chiếu mô hình **MAC-then-Encrypt** ở record layer của SSLv3 với **AEAD**.

---
[← Back to README](README.md)
