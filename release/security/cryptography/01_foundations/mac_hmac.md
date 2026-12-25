# MAC và HMAC: Xác thực Toàn vẹn bằng Khóa Bí mật

## Table of Contents

- [Bối cảnh: khoảng trống của Encryption](#bối-cảnh-khoảng-trống-của-encryption)
- [MAC là gì](#mac-là-gì)
- [Kết hợp MAC với mã hóa](#kết-hợp-mac-với-mã-hóa)
- [HMAC: xây dựng MAC từ hàm băm](#hmac-xây-dựng-mac-từ-hàm-băm)
- [Phân biệt MAC, HMAC và Chữ ký số](#phân-biệt-mac-hmac-và-chữ-ký-số)
- [Các lỗi triển khai phổ biến](#các-lỗi-triển-khai-phổ-biến)
- [Tổng kết](#tổng-kết)
- [Related](#related)

**Encryption** bảo vệ **confidentiality**, nhưng không tự nói cho bên nhận biết dữ liệu có bị sửa hay không và ai thực sự gửi nó. **MAC** lấp khoảng trống đó bằng khóa bí mật chung; **HMAC** là một cách xây dựng MAC từ hàm băm. Bài này giải thích cơ chế, cách ghép MAC với mã hóa, lý do nên ưu tiên **AEAD** và những lỗi triển khai thường gặp.

---

## Bối cảnh: khoảng trống của Encryption

Khi hai bên chỉ mã hóa dữ liệu, kẻ tấn công vẫn có thể lật bit trên bản mã. Với một số mode như **CTR** hoặc stream cipher, việc lật bit tạo ra thay đổi dự đoán được ở bản rõ sau giải mã. Bên nhận vẫn giải mã thành công và không nhận được tín hiệu nào cho biết dữ liệu đã bị can thiệp.

Encryption cũng không chứng minh được nguồn gốc. Ai có khóa công khai đều mã hóa được, còn với mã hóa đối xứng thì bất kỳ bên nào giữ khóa chung cũng tạo ra được bản mã. Vì vậy cần một cơ chế riêng cho **integrity** và **authentication**; bài [Encryption: Tổng quan và Cách chọn họ thuật toán](./encryption_overview.md) đã tách bốn mục tiêu này thành các dòng độc lập.

---

## MAC là gì

**MAC** (Message Authentication Code) là thuật toán nhận thông điệp `M` và khóa bí mật `K`, trả về một giá trị ngắn gọi là **tag**:

`Tag = MAC(M, K)`

Người gửi truyền `M || Tag`. Bên nhận dùng cùng khóa `K` để tính lại tag trên `M` nhận được và so sánh. Nếu khớp, dữ liệu không bị sửa và thông điệp đến từ một bên đang giữ khóa `K`.

| Thuộc tính | MAC có cung cấp không | Ghi chú |
| :--- | :--- | :--- |
| **Integrity** | Có | Phát hiện thông điệp bị sửa trong quá trình truyền |
| **Authentication** | Có, trong phạm vi các bên giữ khóa | Chứng minh thông điệp do ai đó có `K` tạo ra |
| **Confidentiality** | Không | `M` vẫn ở dạng rõ nếu không mã hóa |
| **Non-repudiation** | Không | Cả bên gửi và bên nhận đều giữ `K`, nên bên nào cũng tạo được tag hợp lệ |
| **Chống replay** | Không tự có | Cần nonce, timestamp hoặc số thứ tự ở tầng giao thức |

Một MAC an toàn phải chống **forgery**: kẻ tấn công không có `K` không thể tạo tag hợp lệ cho thông điệp mới, kể cả khi đã thấy nhiều cặp `M` và `Tag` hợp lệ trước đó. Tag có độ dài cố định, không phụ thuộc độ dài thông điệp.

---

## Kết hợp MAC với mã hóa

Khi cần cả bí mật lẫn toàn vẹn, người ta ghép encryption và MAC theo ba cách kinh điển:

| Cách ghép | Trình tự | Điểm mạnh và rủi ro |
| :--- | :--- | :--- |
| **Encrypt-then-MAC** | Mã hóa `M` thành `C`, tính MAC trên `C` (và header), gửi `C || Tag`; bên nhận kiểm tra tag trước khi giải mã | Tách rõ hai lớp; bản mã bị sửa bị từ chối trước khi chạm tới bộ giải mã, tránh nhiều tương tác với padding |
| **MAC-then-Encrypt** | Tính MAC trên `M`, rồi mã hóa cả `M` và tag | Từng phổ biến, ví dụ trong SSLv3; lỗi padding và thứ tự kiểm tra tạo ra lớp tấn công **padding oracle** |
| **Encrypt-and-MAC** | Mã hóa `M` và tính MAC trên `M` một cách độc lập | Tag có thể rò rỉ thông tin về bản rõ; bên nhận phải xử lý bản rõ trước khi xác thực |

Hệ thống mới nên dùng **AEAD** (Authenticated Encryption with Associated Data) thay vì tự ghép tay. AEAD tích hợp mã hóa và xác thực trong cùng một mode, trả về bản mã kèm tag và yêu cầu kiểm tra tag trước khi dùng dữ liệu; chi tiết ở bài [Mode of Operation và AEAD cho AES](../02_symmetric/aes_modes_aead.md).

Trong tài liệu cũ, **CBC-MAC** được mô tả như một MAC dựng từ mode CBC của mã hóa khối, gắn với DES khóa ngắn. Đây là di sản lịch sử và không được khuyến nghị cho thiết kế mới; cần MAC trên mã khối hiện đại thì dùng **HMAC** hoặc một cấu tạo đã được chuẩn hóa.

---

## HMAC: xây dựng MAC từ hàm băm

**HMAC** (Hash-based Message Authentication Code) là một cấu tạo cụ thể của **MAC** dùng hàm băm `H` và khóa bí mật `K`. HMAC không phải đối thủ của MAC mà là một họ MAC: nó biến một hàm băm không khóa thành cơ chế xác thực có khóa.

Cách trực giác là đưa khóa vào hàm băm, chẳng hạn `H(M || K)`. Cách này **không an toàn** khi triển khai trực tiếp với các hàm băm cấu trúc **Merkle–Damgård** như MD5, SHA-1 hay SHA-2. Với cấu trúc đó, kẻ tấn công biết `H(M || K)` và độ dài của `M || K` có thể tính tiếp `H(M || K || suffix)` mà không cần biết `K`; lớp tấn công này gọi là **length-extension attack**.

HMAC tránh lỗi đó bằng hai lớp băm có khóa:

`Tag = H((K' ⊕ opad) || H((K' ⊕ ipad) || M))`

Trong đó `K'` là khóa được chuẩn hóa về kích thước khối của hàm băm, `ipad` và `opad` là hai hằng số pad, còn `⊕` là phép XOR. Lớp băm bên trong xử lý thông điệp cùng khóa, lớp bên ngoài bọc kết quả bằng khóa một lần nữa; kẻ tấn công không thể nối thêm dữ liệu vào tag cuối vì thiếu khóa cho lớp ngoài.

Nhờ đi qua hàm băm, tag của HMAC luôn có độ dài cố định bất kể `M` dài bao nhiêu. Tên thuật toán thường ghi rõ hàm băm bên trong, ví dụ `HMAC-SHA256`. HMAC vẫn không cung cấp **confidentiality** và không cung cấp **non-repudiation** vì khóa được chia sẻ giữa hai bên.

---

## Phân biệt MAC, HMAC và Chữ ký số

| Tiêu chí | MAC / HMAC | Chữ ký số |
| :--- | :--- | :--- |
| **Loại khóa** | Một khóa bí mật chia sẻ giữa các bên | Cặp khóa private/public |
| **Non-repudiation** | Không, cả hai bên đều tạo được tag | Có, chỉ bên giữ private key tạo được chữ ký |
| **Chi phí** | Thấp, nhanh | Cao hơn nhiều do phép toán bất đối xứng |
| **Số bên xác minh** | Những bên có khóa chung | Bất kỳ ai có public key, kể cả người thứ ba |
| **Bối cảnh điển hình** | Bảo vệ bản ghi trong TLS, xác thực API giữa hai bên có khóa chung | Chứng chỉ, xác thực phần mềm, giao dịch cần quy trách nhiệm |
| **Ví dụ** | `HMAC-SHA256` | RSA-PSS, ECDSA |

---

## Các lỗi triển khai phổ biến

**1. So sánh tag không constant-time.** Dùng phép so sánh thoát sớm ngay khi gặp byte khác nhau sẽ làm thời gian phản hồi phụ thuộc vào số byte đã khớp. Kẻ tấn công đo thời gian để dò dần từng byte của tag. Luôn dùng hàm so sánh **constant-time** có sẵn trong thư viện mật mã.

**2. Dùng chung khóa cho mã hóa và MAC.** Một khóa vừa mã hóa vừa tính MAC dễ tạo tương tác không mong muốn giữa hai thuật toán và giữa các giao thức. Hãy dẫn xuất khóa riêng cho từng mục đích bằng KDF; với AEAD, việc tách khóa nằm trong thiết kế của mode.

**3. Xác minh tag sau khi đã giải mã hoặc xử lý dữ liệu.** Giải mã trước rồi mới kiểm tra tag mở đường cho **padding oracle** và các tác dụng phụ khi dữ liệu chưa được xác thực. Kiểm tra tag trước; chỉ giải mã và dùng dữ liệu sau khi xác thực thành công.

**4. Cắt ngắn tag tùy tiện.** Tag dài hơn thì chống giả mạo tốt hơn. Nếu giao thức cho phép tag ngắn hơn, phải tuân theo giới hạn đã được phân tích; tự ý rút ngắn làm giảm biên an toàn và dễ bị dò tag.

---

## Tổng kết

- **Encryption** thuần chỉ bảo vệ **confidentiality**; **integrity** và **authentication** cần cơ chế có khóa như **MAC** hoặc **AEAD**.
- **MAC** dùng khóa bí mật chung, tạo tag cố định để phát hiện sửa đổi và xác thực nguồn gốc trong phạm vi các bên có khóa; nó không bảo mật nội dung và không có **non-repudiation**.
- Khi ghép MAC với mã hóa, **Encrypt-then-MAC** an toàn hơn **MAC-then-Encrypt** và **Encrypt-and-MAC**; hệ thống mới nên chọn **AEAD** thay vì tự ghép.
- **HMAC** là một cách xây dựng MAC từ hàm băm; công thức `H(M || K)` chỉ là trực giác và dễ dính **length-extension attack**, còn HMAC dùng hai lớp băm với `ipad`/`opad`.
- Ba lỗi triển khai nghiêm trọng nhất là so sánh tag không **constant-time**, dùng chung khóa cho mã hóa và MAC, và xác minh tag sau khi đã giải mã.

---

## Related

* [Encryption: Tổng quan và Cách chọn họ thuật toán](./encryption_overview.md) — khoảng trống **integrity** và **authentication** mà encryption thuần không tự giải quyết.
* [Checksum, Hàm băm và Ranh giới Toàn vẹn Dữ liệu](./checksum_and_hash.md) — ranh giới giữa hash không khóa và **MAC** có khóa, cùng lý do hash không tự xác thực nguồn gốc.
* [Mode of Operation và AEAD cho AES](../02_symmetric/aes_modes_aead.md) — đối chiếu giữa MAC rời và tag tích hợp trong **AEAD**, nơi hệ thống mới nên ưu tiên.

---
[← Back to README](README.md)
