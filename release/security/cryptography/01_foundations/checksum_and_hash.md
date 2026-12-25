# Checksum, Hàm băm và Ranh giới Toàn vẹn Dữ liệu

## Table of Contents

- [Checksum và CRC](#checksum-và-crc)
- [Giới hạn của Checksum trước tấn công chủ động](#giới-hạn-của-checksum-trước-tấn-công-chủ-động)
- [Hàm băm mật mã](#hàm-băm-mật-mã)
- [Nghịch lý sinh nhật và hiệu ứng avalanche](#nghịch-lý-sinh-nhật-và-hiệu-ứng-avalanche)
- [Các họ hàm băm tiêu biểu](#các-họ-hàm-băm-tiêu-biểu)
- [Ứng dụng và hiểu lầm thường gặp](#ứng-dụng-và-hiểu-lầm-thường-gặp)
- [Ranh giới giữa Checksum, Hash, MAC và Chữ ký số](#ranh-giới-giữa-checksum-hash-mac-và-chữ-ký-số)
- [Tổng kết](#tổng-kết)
- [Related](#related)

Dữ liệu truyền qua mạng hoặc lưu trên đĩa có thể bị lỗi bit do nhiễu, và cũng có thể bị kẻ tấn công cố ý sửa. Hai bài toán này khác nhau về mục tiêu lẫn mô hình đe dọa. **Checksum** đủ để phát hiện lỗi ngẫu nhiên; còn **hàm băm mật mã** là nền tảng cho các cơ chế chống sửa đổi có chủ đích như **MAC** và chữ ký số. Bài này đi từ checksum, CRC tới tính chất của hàm băm, giới hạn của từng lớp và ranh giới giữa chúng.

---

## Checksum và CRC

**Checksum** giải quyết bài toán phát hiện lỗi ngẫu nhiên. Một bit dữ liệu có thể bị lật do nhiễu kênh truyền hoặc lỗi thiết bị. Với dữ liệu như ảnh bitmap, âm thanh hay gói tin đã nén, payload gần như ngẫu nhiên nên bên nhận khó tự phân biệt dữ liệu gốc với dữ liệu đã hỏng. Người gửi tính một đoạn mã ngắn từ dữ liệu, gắn vào cuối bản tin rồi gửi kèm. Bên nhận tính lại checksum trên dữ liệu nhận được và so sánh với giá trị đã nhận.

Phần thêm vào tạo **redundancy**: thay vì một chuỗi bit trông ngẫu nhiên, bản tin giờ có cấu trúc kiểm tra được. Nếu một bit dữ liệu đổi, checksum tính lại thường không còn khớp với giá trị gốc.

**CRC** (Cyclic Redundancy Check) là họ checksum phổ biến trong tầng liên kết và lưu trữ. Ở mức khái niệm, CRC xem dãy bit dữ liệu như một đa thức, chia cho một đa thức chia cố định bằng phép XOR, rồi lấy phần dư làm giá trị gửi kèm. Phía nhận thực hiện phép chia tương tự để kiểm tra.

CRC phát hiện hiệu quả các lỗi ngẫu nhiên thường gặp như lỗi một bit, lỗi cụm ngắn, mất hoặc chèn bit. Giới hạn cốt lõi là CRC **không phải cơ chế mật mã** và không được thiết kế để chống kẻ tấn công chủ động.

---

## Giới hạn của Checksum trước tấn công chủ động

Vì công thức CRC công khai và tuyến tính theo bit, kẻ tấn công dễ dàng tìm hai thông điệp khác nhau có cùng CRC. Kẻ đó sửa bản tin, tính lại checksum mới rồi gửi đi như dữ liệu hợp lệ; bên nhận kiểm tra vẫn thấy khớp.

Một hiểu lầm phổ biến là nối checksum vào thông điệp rồi mã hóa thì đã đủ an toàn. **Encryption** chỉ bảo vệ **confidentiality**, không tự tạo **integrity** hay **authentication**. Checksum không có khóa nên bất kỳ ai cũng tính lại được; còn bản thân mã hóa có thể bị sửa ở những mode không chống được thay đổi có chủ đích. Muốn phát hiện sửa đổi khi có kẻ tấn công chủ động, cần cơ chế có khóa như **MAC** hoặc **AEAD** (xem [MAC và HMAC](./mac_hmac.md)).

---

## Hàm băm mật mã

**Hàm băm mật mã** nhận thông điệp có độ dài tùy ý và trả về một giá trị ngắn có độ dài cố định, thường gọi là digest. Hàm băm không dùng khóa. Nó giống checksum ở chỗ đầu ra cố định, nhưng khác ở mục tiêu an toàn: phải đứng vững trước kẻ tấn công biết toàn bộ thuật toán, không chỉ trước nhiễu ngẫu nhiên.

Năm tính chất cốt lõi của một hàm băm mật mã:

| Tính chất | Câu hỏi kẻ tấn công đặt ra | Ý nghĩa |
| :--- | :--- | :--- |
| **Đầu vào tùy ý** | Có thể băm thông điệp dài bao nhiêu cũng được? | Mọi dữ liệu từ vài byte tới file lớn đều đi qua cùng một hàm |
| **Đầu ra cố định** | Digest dài bao nhiêu? | Luôn cùng một cỡ, không phụ thuộc độ dài đầu vào |
| **Preimage resistance** | Từ digest $h$, tìm $x$ sao cho $H(x) = h$? | Hàm một chiều: không thể suy ngược thông điệp gốc |
| **Second-preimage resistance** | Từ một $x$ đã biết, tìm $y \neq x$ có cùng digest? | Không thể thay thông điệp cụ thể bằng thông điệp khác mà giữ nguyên digest |
| **Collision resistance** | Tìm bất kỳ cặp $x \neq y$ nào có cùng digest? | Không thể tạo ra hai thông điệp khác nhau dùng chung một digest |

Cụm "không thể" ở đây có nghĩa là bất khả thi về mặt tính toán, không phải bất khả thi tuyệt đối. Vì đầu vào vô hạn và đầu ra hữu hạn nên về lý thuyết luôn tồn tại va chạm; yêu cầu của hàm băm mạnh là không ai tìm được chúng trong thời gian thực tế.

---

## Nghịch lý sinh nhật và hiệu ứng avalanche

Nếu hàm băm có đầu ra $n$ bit, kẻ tấn công có thể thử các thông điệp cho tới khi tìm được một **va chạm** (hai thông điệp khác nhau cùng digest). Theo **nghịch lý sinh nhật**, chỉ cần khoảng $2^{n/2}$ thông điệp là xác suất va chạm đã đáng kể, trong khi tìm **preimage** của một digest cho trước cần khoảng $2^n$ phép thử. Hệ quả là **collision resistance** chỉ còn một nửa số bit an toàn so với **preimage resistance**; bảng kích thước cụ thể và ví dụ **SHA-256** nằm ở bài [Các con số trong mật mã](./cryptographic_sizes.md), còn câu chuyện 23 người so với 253 người được kể ở [Lịch sử và Bước ngoặt Mật mã](../../../../interesting/historical_breakthroughs/cryptography_history.md).

**Hiệu ứng avalanche** bổ sung cho nghịch lý trên: đổi đúng một bit của đầu vào sẽ làm khoảng một nửa số bit của digest thay đổi. Hai thông điệp gần như giống hệt nhau cho hai đầu ra không có liên hệ nào nhìn thấy được. Nhờ vậy kẻ tấn công không thể thu hẹp miền tìm kiếm bằng cách đoán rằng đầu vào gần giống thì đầu ra cũng gần giống.

---

## Các họ hàm băm tiêu biểu

| Họ hàm băm | Vị trí hiện nay | Khuyến nghị |
| :--- | :--- | :--- |
| **MD5** | Từng rất phổ biến; va chạm đầy đủ được công bố năm **2004** | Không dùng cho bảo vệ mới, kể cả chữ ký số |
| **SHA-1** | Kế nhiệm MD5, đã có tấn công va chạm thực tế | Không dùng cho chữ ký số hay bảo vệ mới; chuyển sang **SHA-2** hoặc **SHA-3** |
| **SHA-2** | Họ gồm `SHA-256`, `SHA-512` và các biến thể | Khuyến nghị cho hệ thống mới |
| **SHA-3** | Họ dựa trên cấu trúc Keccak, thiết kế khác SHA-2 | Khuyến nghị; là lựa chọn thay thế độc lập về cấu trúc |

Việc một hàm băm bị phá ở tính chống va chạm không có nghĩa mọi ứng dụng của nó đều mất an toàn như nhau, nhưng nó loại hàm đó khỏi các thiết kế cần chống tạo va chạm có chủ đích như chữ ký số hay chứng thư. Với hệ thống mới, chọn **SHA-2** hoặc **SHA-3** theo thư viện và chuẩn đang dùng.

---

## Ứng dụng và hiểu lầm thường gặp

**Lưu mật khẩu.** Lưu digest của mật khẩu tốt hơn lưu mật khẩu gốc, nhưng **không nên lưu hash trơn**. Hàm băm mật mã được thiết kế để chạy nhanh, nên kẻ tấn công có thể thử hàng tỷ mật khẩu mỗi giây trên GPU và dùng **rainbow table**. Cách đúng là thêm **salt** ngẫu nhiên riêng cho từng mật khẩu rồi đưa qua **KDF** chậm, có thể điều chỉnh chi phí, như **Argon2**, **bcrypt**, **scrypt** hoặc **PBKDF2**.

**Kiểm tra file tải về.** Digest chỉ chứng minh file khớp với giá trị digest bạn đang có. Nếu digest nằm cùng trang web hoặc cùng máy chủ với file, kẻ tấn công có thể thay cả hai. Digest chỉ đáng tin khi đến từ kênh tin cậy, hoặc được xác thực bằng chữ ký số hay MAC.

**Commitment và đấu giá bí mật.** Bên tham gia có thể công bố digest của `giá trị || nonce` trước hạn, rồi mở giá trị và nonce sau đó. Tính **hiding** giúp chưa ai đoán được giá trị từ digest; tính **binding** khiến bên đó không thể đổi giá trị sau khi đã cam kết mà không tìm được va chạm.

**Chữ ký số.** Chữ ký số không ký trực tiếp toàn bộ thông điệp dài mà ký trên digest của nó (**hash-then-sign**), vì phép toán bất đối xứng chậm và giới hạn kích thước. Hàm băm giúp rút gọn dữ liệu; tính **non-repudiation** đến từ khóa bí mật chỉ người ký nắm giữ, không đến từ hàm băm. Chi tiết ở bài [RSA](../03_asymmetric/rsa.md).

> [!NOTE]
> Hàm băm không phải mã hóa: không có khóa, không có phép giải mã, và digest không chứa lại nội dung gốc. "Băm mật khẩu" không có nghĩa "mã hóa mật khẩu".

---

## Ranh giới giữa Checksum, Hash, MAC và Chữ ký số

| Cơ chế | Dùng khóa? | Mục tiêu chính | Chống kẻ tấn công chủ động? | Non-repudiation |
| :--- | :--- | :--- | :--- | :--- |
| **Checksum / CRC** | Không | Phát hiện lỗi ngẫu nhiên | Không | Không |
| **Hàm băm mật mã** | Không | Tóm tắt dữ liệu, kiểm tra toàn vẹn khi digest đã tin cậy | Không tự nó, vì ai cũng tính lại được | Không |
| **MAC** (ví dụ HMAC) | Khóa bí mật chia sẻ | **Integrity** và **authentication** giữa các bên có khóa | Có, nếu thiết kế và triển khai đúng | Không, vì cả hai bên đều tạo được tag |
| **Chữ ký số** | Cặp private/public key | Integrity, authentication và **non-repudiation** | Có | Có |

Điểm phân biệt quan trọng nhất là **khóa**. Checksum và hash không có khóa nên không thể chứng minh nguồn gốc; MAC dùng khóa chung nên xác thực được giữa các bên nhưng không chống chối bỏ; chữ ký số dùng khóa riêng nên một bên không thể phủ nhận thông điệp mình đã ký.

---

## Tổng kết

- **Checksum/CRC** tạo **redundancy** để bắt lỗi ngẫu nhiên, nhưng dễ bị tạo va chạm có chủ đích và không thay thế được **MAC** hay **AEAD**.
- **Hàm băm mật mã** có năm tính chất: đầu vào tùy ý, đầu ra cố định, **preimage resistance**, **second-preimage resistance** và **collision resistance**.
- **Nghịch lý sinh nhật** làm **collision resistance** chỉ còn khoảng một nửa số bit an toàn; **hiệu ứng avalanche** khiến thay đổi nhỏ ở đầu vào lan ra khoảng một nửa digest.
- **MD5** và **SHA-1** không còn dùng cho bảo vệ mới; hệ thống mới ưu tiên **SHA-2** hoặc **SHA-3**.
- Lưu mật khẩu cần **salt** và **KDF** chậm; kiểm tra file chỉ đáng tin khi digest đến từ kênh tin cậy hoặc được xác thực; **non-repudiation** của chữ ký số đến từ khóa bí mật, không từ hàm băm.

---

## Related

* [MAC và HMAC](./mac_hmac.md) — ranh giới giữa hash không khóa và **MAC** có khóa, nơi **integrity** và **authentication** được bảo vệ bằng bí mật chung.
* [Các con số trong mật mã: Kích thước khóa, khối, đầu ra và Mức an toàn](./cryptographic_sizes.md) — bảng kích thước đầu ra, **collision resistance** và ví dụ **SHA-256** nối tiếp phần nghịch lý sinh nhật.
* [RSA: Tính chất, Giới hạn và các Vấn đề Triển khai](../03_asymmetric/rsa.md) — ứng dụng hash trong **hash-then-sign** và nguồn gốc **non-repudiation** của chữ ký số.

---
[← Back to README](README.md)
