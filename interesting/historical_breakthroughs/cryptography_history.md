# Lịch sử và Bước ngoặt Mật mã

## Table of Contents

- [Mật mã cổ điển và bài học về khóa](#mật-mã-cổ-điển-và-bài-học-về-khóa)
- [Từ DES đến AES](#từ-des-đến-aes)
- [Kỷ nguyên khóa công khai và tấn công kênh kề](#kỷ-nguyên-khóa-công-khai-và-tấn-công-kênh-kề)
- [Hàm băm và giấu tin](#hàm-băm-và-giấu-tin)
- [Tổng kết](#tổng-kết)
- [Related](#related)

Lịch sử mật mã là chuỗi bài học về việc vì sao một hệ thống bị phá, chứ không chỉ là danh sách thuật toán nối tiếp nhau. Từ Caesar tới AES, qua Enigma, RSA và các tấn công kênh kề, sợi chỉ xuyên suốt là trọng tâm bảo mật dịch chuyển từ việc giấu thuật toán sang quản lý khóa, toán học và chất lượng triển khai. Bài này kể lại các bước ngoặt đó ở mức trực giác; chi tiết kỹ thuật nằm ở các bài trong nhánh `release/security/cryptography/`.

---

## Mật mã cổ điển và bài học về khóa

### Caesar: khóa dịch chuyển và không gian khóa bé

Julius Caesar dùng phương pháp mã hóa bằng cách dịch chuyển mỗi chữ cái trong bản rõ đi $k$ vị trí, chẳng hạn với $k = 3$ thì `A` thành `D` và vòng lại sau `Z`. Phương pháp này từng giúp che giấu nội dung bản tin trước đối thủ không quen mã hóa.

Nhưng khóa $k$ chỉ có 25 giá trị khác khóa rỗng. Kẻ phá mã chỉ cần thử hết 25 khả năng để tìm ra bản rõ có nghĩa. Không gian khóa quá nhỏ biến mã hóa thành bài toán vét cạn đơn giản, dù thuật toán có được giữ bí mật hay không.

### Vigenère: huyền thoại "không thể phá nổi" suốt ba thế kỷ

Mã hóa đơn bảng như Caesar để lại tần suất xuất hiện của chữ cái, nên kẻ phá mã có thể đoán chữ 'e' hay cụm từ phổ biến. Mã hóa đa bảng **Vigenère** dùng một cụm từ khóa lặp lại, khiến cùng một chữ cái trong bản rõ được biến đổi thành nhiều ký tự khác nhau trong bản mã. Nhờ đó tần suất chữ cái bị san phẳng, và phương pháp này từng được gọi là `"le chiffre indéchiffrable"` (mật mã không thể phá nổi) trong nhiều thế kỷ.

Đến thế kỷ 19, nhà khoa học người Anh **Charles Babbage** và sĩ quan Phổ **Friedrich Kasiski** nghiên cứu độc lập và tìm ra cách phá. Kasiski công bố phương pháp năm **1863**: tìm các cụm ký tự lặp lại trong bản mã để suy ra độ dài khóa, sau đó tách bản mã thành từng phần mã hóa đơn bảng để giải. Mọi mẫu lặp đều có giá trị thống kê, và việc lặp lại khóa tạo ra chính mẫu lặp đó.

### One-Time Pad: an toàn tuyệt đối và cái giá bất khả thi

**One-Time Pad** được **Joseph Mauborgne** đề xuất vào cuối Thế chiến thứ nhất. Nó dùng một khóa hoàn toàn ngẫu nhiên, dài đúng bằng bản tin và chỉ dùng một lần, kết hợp bằng phép XOR. Với mỗi bản mã, bất kỳ bản rõ nào cũng có thể là thông điệp gốc với một khóa phù hợp; kẻ tấn công có vô hạn thời gian cũng không xác định được đâu là bản rõ thật. Đây là **perfect secrecy** theo nghĩa toán học.

Cái giá là phải tạo, phân phối và bảo vệ một lượng khóa bằng đúng lượng dữ liệu. Nếu đã có kênh an toàn đủ để truyền khóa dài như vậy cho một lần dùng thì người ta có thể truyền thẳng bản rõ qua kênh đó. Vì vậy OTP gần như không có giá trị thực tế ngoài một số tình huống đặc biệt. Toán học phía sau OTP và kích thước khóa được trình bày kỹ hơn ở bài [Các con số trong mật mã](../../release/security/cryptography/01_foundations/cryptographic_sizes.md).

### Máy Enigma: toán học và khâu phân phối khóa

Trong giai đoạn đầu Thế chiến thứ hai, quân đội Đức dùng máy **Enigma** để mã hóa liên lạc. Enigma là máy mã hóa thay thế đa bảng với các rotor, tạo ra chu kỳ dài và ít lặp lại hơn Vigenère. Điểm yếu của nó không nằm ở toán học thuần túy mà còn ở quy trình vận hành: phân phối khóa, thói quen chọn khóa và các lỗi của người vận hành tạo ra mẫu có thể khai thác.

Các nhà toán học Ba Lan gồm Marian Rejewski, Jerzy Różycki và Henryk Zygalski đã phân tích cấu trúc Enigma và chế tạo tiền thân của **Bombe** trước khi nhóm **Bletchley Park** (trong đó có **Alan Turing**) phát triển công cụ và quy trình giải mã quy mô lớn. Công trình của họ góp phần quan trọng vào khoa học máy tính và điện toán, nhưng không nên quy gọn thành một cá nhân "phát minh ra máy tính lập trình được". Chiến tích phá Enigma là kết quả của toán học, lao động tập thể và việc khai thác yếu điểm trong phân phối khóa.

> [!NOTE]
> Enigma cho thấy một mật mã mạnh về cấu trúc vẫn có thể sụp đổ vì **key management** và quy trình vận hành. Đây là bài học lặp lại ở mọi thời đại mật mã.

---

## Từ DES đến AES

### Hiệu ứng avalanche trong DES

Chuẩn mã hóa **DES** được phát triển từ thập niên 1970 và trở thành chuẩn mã hóa khối phổ biến. Một tính chất sống còn của mã khối hiện đại là **hiệu ứng avalanche**: chỉ cần một thay đổi cực nhỏ ở đầu vào hoặc khóa cũng tạo ra biến đổi lớn ở đầu ra. Thí nghiệm trên DES cho thấy khi hai bản rõ hoặc hai khóa chỉ khác nhau đúng một bit, sau vài vòng xử lý số bit khác nhau ở đầu ra đã tăng nhanh, và sau toàn bộ các vòng thì bản mã khác nhau khoảng một nửa tổng số bit của khối.

Hiệu ứng này khiến kẻ phá mã không thể thu hẹp miền tìm kiếm bằng cách đoán rằng đầu vào gần giống thì đầu ra cũng gần giống. Nó là hệ quả của hai nguyên lý **confusion** và **diffusion** mà DES và các mã khối sau này đều cố gắng đạt tới.

### Cái kết của DES, Triple DES EDE và AES

DES có khóa chỉ dài 56 bit, tức không gian khóa khoảng $2^{56}$. Năm 1998, tổ chức **Electronic Frontier Foundation** chế tạo hệ thống máy tính song song trị giá khoảng 250.000 USD và phá được DES trong khoảng ba ngày. Điều đó chứng minh giới hạn của DES không còn phù hợp với phần cứng thương mại.

Để kéo dài tuổi thọ DES, người ta dùng **Triple DES** chạy DES ba lần theo trình tự Mã hóa – Giải mã – Mã hóa (**EDE**). Cách này tương thích ngược: nếu hai khóa trùng nhau thì hệ thống tự suy giảm về một DES đơn. Double DES không đủ an toàn vì bị tấn công **meet-in-the-middle**. Triple DES vẫn chậm và dần trở thành di sản.

Sau đó, cuộc thi chọn chuẩn mới chọn thuật toán **Rijndael** làm **AES**. AES-256 chưa có tấn công thực tế nào và có biên an toàn lớn, kể cả trước máy tính lượng tử với thuật toán Grover làm giảm một nửa biên độ hiệu dụng. Tuy nhiên, nói AES-256 "an toàn mãi mãi" là quá mạnh: mật mã không có bảo đảm tuyệt đối trước tiến bộ phân tích và năng lực tính toán tương lai. Bài học là chuẩn hóa luôn có tuổi thọ, và hệ thống cần lộ trình thay thế trước khi thuật toán cũ bị loại bỏ.

---

## Kỷ nguyên khóa công khai và tấn công kênh kề

### Diffie-Hellman và RSA: bước ngoặt khóa công khai

Năm 1976, **Whitfield Diffie** và **Martin Hellman** đưa ra bước đột phá về mã hóa khóa công khai, giải bài toán phân phối khóa mà mã hóa đối xứng mắc phải: hai bên chưa có bí mật chung vẫn có thể thiết lập một khóa chung qua kênh công khai. Cần nói rõ rằng trao đổi khóa **Diffie-Hellman** không tự cung cấp **non-repudiation** và không xác thực danh tính; nếu thiếu chữ ký số hoặc chứng chỉ, nó vẫn dễ bị **Man-in-the-Middle**.

Năm 1977, **Ron Rivest**, **Adi Shamir** và **Len Adleman** tại MIT xây dựng thuật toán **RSA** dựa trên hàm một chiều: nhân hai số nguyên tố lớn $p$ và $q$ để được $N$ thì dễ, còn phân tích ngược $N$ thành thừa số nguyên tố là rất khó. RSA mới là nền tảng cho chữ ký số, và chính chữ ký số đem lại khả năng quy trách nhiệm.

Về độ khó thực tế, năm 2005 các phòng thí nghiệm đã phân tích thành công **RSA-200**, một số có 200 chữ số thập phân tương đương **663 bit**. Mốc khóa `1024 bit` từng được coi là ngưỡng an toàn nay không còn đủ; theo bài [RSA](../../release/security/cryptography/03_asymmetric/rsa.md), cỡ modulus tối thiểu hiện tại là **2048 bit**. RSA cũng cho thấy một bài học khác: an toàn của khóa công khai phụ thuộc vào việc xác thực khóa công khai đó thuộc về ai, tức hạ tầng chứng chỉ và **PKI**.

### Timing Attack trên RSA

Không cần phá bài toán phân tích thừa số nguyên tố, kẻ tấn công có thể khai thác thời gian thực hiện phép giải mã của RSA. Trong thuật toán bình phương liên tiếp, mỗi bit của khóa bí mật $d$ bằng 1 đòi hỏi thêm một phép nhân modulo so với bit bằng 0, nên thời gian giải mã phụ thuộc vào khóa.

Kẻ tấn công gửi nhiều bản mã khác nhau (**chosen-ciphertext**) và đo thời gian giải mã để dần suy ra từng bit của $d$. Đây là lớp tấn công **side-channel**, không nhắm vào toán học mà nhắm vào cách hiện thực phép toán. Cách phòng thủ gồm triển khai **constant-time** để thời gian không phụ thuộc vào bí mật, và **blinding**: nhân bản mã với một giá trị ngẫu nhiên trước khi giải mã rồi khử ngẫu nhiên sau đó để làm nhiễu tín hiệu thời gian.

---

## Hàm băm và giấu tin

### Nghịch lý ngày sinh nhật

Hàm băm đóng vai trò như "dấu vân tay" của thông điệp: đầu vào dài tùy ý, đầu ra cố định và nhỏ. Vì không gian đầu vào vô hạn còn đầu ra hữu hạn nên về lý thuyết luôn tồn tại hai dữ liệu khác nhau có cùng giá trị băm. Câu hỏi là kẻ tấn công phải thử bao nhiêu thông điệp để tìm được chúng.

Bài toán ngày sinh nhật cho câu trả lời phản trực giác. Chỉ cần **23 người** trong một căn phòng là xác suất có hai người trùng ngày sinh đã lớn hơn 50%. Nhưng nếu hỏi xác suất có ai đó trùng đúng ngày sinh với **một người cố định**, cần tới **253 người** mới đạt hơn 50%. Sự chênh lệch giữa hai con số phản ánh đúng khác biệt giữa hai loại khó: **collision resistance** (tìm bất kỳ cặp va chạm nào) và **second-preimage resistance** (tìm vật thay thế cho một thông điệp đã biết). Với hàm băm $n$ bit, tấn công va chạm chỉ cần khoảng $2^{n/2}$ phép thử, còn tìm preimage cần khoảng $2^n$. Chi tiết kích thước đầu ra và mức an toàn tương ứng nằm ở bài [Các con số trong mật mã](../../release/security/cryptography/01_foundations/cryptographic_sizes.md).

### Giấu tin trong ảnh số (Steganography)

Mã hóa biến đổi dữ liệu để người khác không đọc được nội dung, nhưng không che giấu sự tồn tại của thông điệp. **Steganography** giải bài toán ngược lại: nhúng thông tin bí mật vào một vật mang bình thường sao cho người ngoài thậm chí không biết có thông điệp ở đó. Với ảnh bitmap RGB 24 bit, kỹ thuật **LSB** (Least Significant Bit) chỉ thay đổi bit cuối cùng trong chuỗi 8 bit biểu diễn mỗi kênh Đỏ, Xanh lá hoặc Xanh lam. Giá trị màu chỉ xê dịch một đơn vị, chẳng hạn từ 255 xuống 254, nên mắt người gần như không phân biệt được.

Cần hiểu đây chỉ là minh họa cho cơ chế che giấu. Steganography không thay thế encryption: che giấu sự tồn tại không bảo vệ nội dung nếu kẻ tấn công phát hiện ra; kỹ thuật LSB cũng dễ hỏng khi ảnh bị nén mất dữ liệu (JPEG), thay đổi kích thước hoặc cắt xén, và dung lượng giấu tin rất nhỏ. Muốn bảo vệ nội dung thì vẫn cần mã hóa; muốn che giấu sự tồn tại thì steganography phải được thiết kế chống phát hiện chứ không chỉ là thay bit cuối.

---

## Tổng kết

Sợi chỉ đỏ của lịch sử mật mã là sự dịch chuyển trọng tâm. Caesar thất bại vì không gian khóa bé; Vigenère thất bại vì cấu trúc lặp để lại mẫu thống kê; OTP an toàn tuyệt đối nhưng bất khả thi vì chi phí phân phối khóa; Enigma thất bại một phần vì quy trình quản lý khóa; DES bị phần cứng vét cạn; RSA mở ra kỷ nguyên khóa công khai nhưng đẩy bài toán sang xác thực khóa, độ khó phân tích thừa số và side-channel; nghịch lý sinh nhật quyết định kích thước đầu ra của hàm băm; còn steganography nhắc rằng che giấu sự tồn tại và bảo mật nội dung là hai mục tiêu khác nhau.

Không có thuật toán nào "an toàn mãi mãi". Một thiết kế mật mã đúng phải trả lời được bốn câu hỏi: khóa được sinh và phân phối ra sao, toán học có đủ mạnh không, tham số có còn biên an toàn trước năng lực tính toán hiện tại không, và triển khai có rò rỉ qua thời gian, lỗi báo cáo hay thao tác vận hành không.

---

## Related

* [Các con số trong mật mã: Kích thước khóa, khối, đầu ra và Mức an toàn](../../release/security/cryptography/01_foundations/cryptographic_sizes.md) — giải thích kỹ thuật phía sau **One-Time Pad**, kích thước khóa và nghịch lý sinh nhật.
* [RSA: Tính chất, Giới hạn và các Vấn đề Triển khai](../../release/security/cryptography/03_asymmetric/rsa.md) — nền tảng toán học, cỡ modulus và rủi ro **side-channel / timing attack** của RSA.

---
[← Back to README](README.md)
