# Cohesion, Coupling và Connascence

## Table of Contents

- [Ba Thước đo Cấu trúc Cốt lõi](#ba-thước-đo-cấu-trúc-cốt-lõi)
- [Connascence: Bản chất của Ràng buộc](#connascence-bản-chất-của-ràng-buộc)
- [Liên quan](#liên-quan)

---

## Ba Thước đo Cấu trúc Cốt lõi

Để đánh giá chất lượng tổ chức mã nguồn thay vì phán đoán cảm tính, _Fundamentals of Software Architecture_ hệ thống hóa ba đại lượng đo lường cốt lõi:

| Thước đo        | Trọng tâm đánh giá                                  | Câu hỏi kiến trúc then chốt                                                     |
| :-------------- | :-------------------------------------------------- | :------------------------------------------------------------------------------ |
| **Cohesion**    | Mức độ tập trung trách nhiệm bên trong một mô-đun.  | Các phần tử bên trong có cùng phục vụ một mục đích thống nhất không?            |
| **Coupling**    | Mức độ phụ thuộc lẫn nhau giữa các mô-đun.          | Sửa mô-đun này có bắt buộc phải sửa mô-đun khác không?                          |
| **Connascence** | Bản chất và cường độ ràng buộc giữa các thành phần. | Dạng ràng buộc nào đang gắn chặt hai thành phần, và giảm độ mạnh của nó ra sao? |

Ba thước đo này bổ trợ cho nhau thay vì thay thế nhau. **Cohesion** nhìn vào bên trong một mô-đun, **Coupling** nhìn vào đường nối giữa các mô-đun, còn **Connascence** đi sâu hơn một bậc: nó mô tả bản chất của sự ràng buộc để phân biệt phụ thuộc lành mạnh với phụ thuộc dễ gãy khi có thay đổi.

> [!TIP]
> Mục tiêu luôn là **High Cohesion** đi kèm **Loose Coupling**. Hai điều này không đạt được bằng cách chia nhỏ mã nguồn thật nhiều, mà bằng cách đặt ranh giới đúng chỗ để mỗi mô-đun giữ trọn một trách nhiệm và giao tiếp qua bề mặt hẹp nhất có thể.

---

## Connascence: Bản chất của Ràng buộc

Được Meilir Page-Jones đề xuất, **Connascence** cung cấp hệ thống từ vựng chính xác hơn để mô tả các dạng phụ thuộc. Hai thành phần đồng biến với nhau khi thay đổi ở thành phần này buộc thành phần kia phải đổi theo để hệ thống còn đúng.

Khác với **Coupling** chỉ đếm số lượng đường phụ thuộc, **Connascence** phân biệt rõ loại ràng buộc:

- **Ràng buộc tĩnh:** Thể hiện ngay trong mã nguồn như tên, kiểu dữ liệu, ý nghĩa của một giá trị hay vị trí tham số.
- **Ràng buộc động:** Chỉ lộ ra khi chạy như thứ tự thực thi, thời điểm và giá trị đồng bộ.

Ràng buộc động khó phát hiện hơn nên nguy hiểm hơn: nó không làm hỏng **Compile-time** mà chỉ phát sinh lỗi ở **Runtime**, khi chi phí sửa chữa đã cao hơn nhiều.

Jim Weirich hệ thống hóa cách xử lý **Connascence** thành hai quy tắc thực hành:

| Quy tắc              | Nội dung                                                 | Hệ quả thực hành                                                                                                |
| :------------------- | :------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------- |
| **Rule of Degree**   | Ưu tiên refactor **Connascence** mạnh về dạng yếu hơn.   | Thay các **magic number** rải rác bằng hằng số có tên (chuyển từ ràng buộc **Meaning** sang **Name**). |
| **Rule of Locality** | Khoảng cách càng xa, dạng **Connascence** phải càng yếu. | Trong cùng mô-đun có thể chấp nhận ràng buộc mạnh; qua ranh giới mô-đun hay service chỉ nên dùng dạng yếu nhất. |

> [!NOTE]
> Hai quy tắc này biến mục tiêu giảm **Coupling** thành một phép kiểm tra cụ thể: ràng buộc thuộc dạng nào, và cường độ đó có tương xứng với khoảng cách giữa hai đầu hay không?

Giá trị thực tiễn của **Connascence** nằm ở thứ tự ưu tiên. Hai phụ thuộc có cùng số lượng đường nối vẫn mang mức rủi ro rất khác nhau, nên xếp hạng theo độ mạnh và khoảng cách giúp kiến trúc sư biết ràng buộc nào cần xử lý trước thay vì refactor dàn trải.

---

## Liên quan

- [Bối cảnh Trong Kiến trúc Phần mềm](../00_introduction/02_architectural_context.md) — cùng trục **Trade-off theo bối cảnh**: mức độ tách rời hay gom nhóm phải xuất phát từ ràng buộc thực tế thay vì công thức cố định.
- [Ba Quy luật Kiến trúc Bất biến](01_laws_of_architecture.md) — vận dụng **First Law** ở tầng cấu trúc: đạt **High Cohesion** và **Loose Coupling** là bài toán cân bằng ranh giới giữa cô lập và chi phí phối hợp.
- [Architectural Characteristics](03_architectural_characteristics.md) — ba thước đo này là nền tảng trực tiếp để hiện thực hóa nhóm **Structural Characteristics** như **Modularity**, **Maintainability** và **Testability**.

---

[← Back to README](README.md)
