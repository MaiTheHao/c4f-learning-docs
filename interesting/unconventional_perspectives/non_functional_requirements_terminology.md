# Sức Sống Dai Dẳng của Thuật Ngữ Yêu Cầu Phi Chức Năng

## Table of Contents

- [Một Thuật Ngữ Tự Hạ Thấp](#một-thuật-ngữ-tự-hạ-thấp)
- [Nguồn Gốc Từ Phân tích Điểm Chức Năng](#nguồn-gốc-từ-phân-tích-điểm-chức-năng)
- [Điều Còn Lại Sau Lớp Bụi Thời Gian](#điều-còn-lại-sau-lớp-bụi-thời-gian)
- [Liên quan](#liên-quan)

Có những thuật ngữ không sai về mặt kỹ thuật nhưng vẫn âm thầm định hình cách một tổ chức đánh giá tầm quan trọng của công việc. **Non-Functional Requirements** (trong tiếng Việt thường được gọi là yêu cầu phi chức năng) là một ví dụ như vậy: nó ra đời để phân biệt với yêu cầu chức năng, nhưng cái tên lại tự hạ thấp chính những gì nó mô tả.

---

## Một Thuật Ngữ Tự Hạ Thấp

Nhiều tổ chức mô tả các **Architectural Characteristics** bằng những thuật ngữ khác nhau, phổ biến nhất là **Non-Functional Requirements** (**NFRs**). Thuật ngữ này xuất hiện để phân biệt các đặc tính kiến trúc với **Functional Requirements** (yêu cầu chức năng). Các tác giả của _Fundamentals of Software Architecture_ không thích cách gọi đó vì nó mang tính tự hạ thấp và có tác động tiêu cực về mặt ngôn ngữ: làm sao có thể thuyết phục đội ngũ dành đủ sự quan tâm cho một thứ vốn bị gọi là "phi chức năng"?

Một cách gọi phổ biến khác là **Quality Attributes**. Thuật ngữ này cũng bị phê bình vì hàm ý việc đánh giá chất lượng diễn ra sau khi sự việc đã rồi hơn là ngay từ khâu thiết kế. Nhóm tác giả ưa chuộng **Architectural Characteristics** hơn, vì nó mô tả những mối quan tâm mang tính sống còn đối với sự thành công của kiến trúc và của toàn bộ hệ thống mà không làm giảm đi tầm quan trọng của chúng.

Trong _Head First Software Architecture_ (O'Reilly, 2024), chính nhóm tác giả này gọi các đặc tính kiến trúc là những **capabilities** của hệ thống; ngược lại, **domain** đại diện cho **behavior** của hệ thống. Cách phân biệt này cho thấy tên gọi không chỉ là chuyện hình thức: **Behavior** trả lời hệ thống làm gì, còn **Capabilities** trả lời hệ thống vận hành và tồn tại như thế nào để thành công.

---

## Nguồn Gốc Từ Phân tích Điểm Chức Năng

Không phải ai cũng biết **Non-Functional Requirements** bắt nguồn từ đâu. Thuật ngữ này xuất hiện lần đầu trong các tài liệu kỹ thuật phần mềm vào cuối những năm 1970, cùng thời điểm với **Function Point Analysis** (phân tích điểm chức năng). Đây là một kỹ thuật ước lượng chia nhỏ các yêu cầu hệ thống thành các **function point**, mỗi điểm đại diện cho một đơn vị công việc nào đó.

Về lý thuyết, đội ngũ có thể cộng tất cả các function point lại vào cuối quá trình phân tích để có thông tin về dự án. Trên thực tế, phương pháp này chỉ tạo ra một vẻ ngoài có vẻ chắc chắn nhưng lại bị ám ảnh bởi tính chủ quan, giống như nhiều phương pháp ước lượng khác, và hiện không còn được sử dụng nữa.

Tuy vậy, một nhận thức sâu sắc vẫn còn ở lại với chúng ta từ thời kỳ đó: phần lớn công sức bỏ ra để tạo nên một hệ thống nằm ở các **capabilities** của hệ thống đó hơn là ở các yêu cầu nghiệp vụ. Người ta gọi những nỗ lực đó là **non-function points**, và chính điều này đã dẫn đến việc **Non-Functional Requirements** trở nên phổ biến.

---

## Điều Còn Lại Sau Lớp Bụi Thời Gian

Đôi khi có những thuật ngữ cứ "dính chặt" mãi không bỏ được, và **Non-Functional Requirements** dường như là một trong những thuật ngữ đặc biệt khó buông bỏ trong giới kiến trúc sư phần mềm. Nó vẫn còn rất phổ biến ở nhiều tổ chức, ngay cả khi mang sắc thái xem nhẹ những công việc quan trọng nhất.

Bài học không nằm ở việc tìm ra một cái tên đúng tuyệt đối. Vấn đề nằm ở chỗ ngôn từ định hình sự chú ý: gọi một thứ là "phi chức năng" dễ khiến nó bị xếp sau những tính năng nhìn thấy được, trong khi phần lớn nỗ lực kỹ thuật thực ra nằm ở chính các năng lực này. Vì vậy, trước khi đánh giá hay lựa chọn đặc tính kiến trúc, đội ngũ cần thống nhất một ngôn ngữ chung; ngay trong cùng một tổ chức, các nhóm khác nhau có thể hiểu rất khác nhau về cùng một từ như **Performance** hay **Learnability**.

Dù gọi là **Architectural Characteristics**, **Capabilities** hay **NFRs**, câu hỏi cốt lõi vẫn không đổi: ngoài việc hệ thống làm gì, nó phải vận hành và tồn tại như thế nào để thành công?

---

## Liên quan

*   [Architectural Characteristics](../../release/software_architecture/01_foundations/03_architectural_characteristics.md) — cùng chủ đề về các đặc tính kiến trúc: bài này kể lịch sử và cuộc tranh luận về tên gọi, còn bài kia trình bày tiêu chí nhận diện, phân nhóm và các trục **Trade-off**.

---

[← Back to README](README.md)
