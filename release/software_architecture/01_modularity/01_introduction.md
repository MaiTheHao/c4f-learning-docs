# Modularity Trong Kiến trúc Phần mềm

## Table of Contents

- [Bản chất và Định nghĩa của Modularity](#bản-chất-và-định-nghĩa-của-modularity)
- [Bốn Lăng kính Nhìn Modularity](#bốn-lăng-kính-nhìn-modularity)
- [Modularity Giải quyết Vấn đề gì](#modularity-giải-quyết-vấn-đề-gì)
- [Phân biệt Modularity và Granularity](#phân-biệt-modularity-và-granularity)
- [Ba Trụ cột Đo lường Modularity](#ba-trụ-cột-đo-lường-modularity)
- [Connascence: Bản chất của Ràng buộc](#connascence-bản-chất-của-ràng-buộc)
- [Liên quan](#liên-quan)

---

## Bản chất và Định nghĩa của Modularity

Trong tác phẩm kinh điển *Composite/Structured Design* (1978), Glenford J. Myers từng nhận định:

> "95% of the words [written about software architecture] are spent extolling the benefits of “modularity” and little, if anything, is said about how to achieve it."

Các nền tảng công nghệ và ngôn ngữ lập trình khác nhau cung cấp nhiều cơ chế đóng gói và tái sử dụng mã nguồn khác nhau. Một mô-đun có thể là `class`, `package`, `namespace`, `component`, `assembly`, hay bất kỳ đơn vị trừu tượng nào hỗ trợ gom nhóm mã nguồn có liên quan. Tuy nhiên, việc định nghĩa mô-đun một cách tường minh thường rất mơ hồ và thiếu tính nhất quán.

Từ góc nhìn vật lý học, các hệ thống phần mềm mô phỏng những hệ thống phức tạp luôn có xu hướng trôi về trạng thái **entropy**. Trong hệ thống vật lý, năng lượng phải được liên tục bổ sung để duy trì trật tự. Tương tự trong phần mềm, kiến trúc sư phải không ngừng tiêu hao năng lượng quản trị cấu trúc để duy trì tính toàn vẹn của các ranh giới mô-đun hóa, bởi sự ngăn nắp và tính gắn kết không bao giờ tự nhiên diễn ra.

---

## Bốn Lăng kính Nhìn Modularity

Khái niệm mô-đun được định nghĩa dưới nhiều góc nhìn bổ trợ lẫn nhau. Mỗi lăng kính trả lời một câu hỏi khác nhau trên cùng một ranh giới, và sự hội tụ của chúng tạo nên một định nghĩa đủ chặt để dùng trong quyết định kiến trúc.

### Nguyên lý Tổ chức

Mark Richards và Neal Ford, trong *Fundamentals of Software Architecture*, định nghĩa Modularity là một **nguyên lý tổ chức** mô tả việc gom nhóm logic các đoạn mã có liên quan lại với nhau, biểu đạt qua cơ chế đóng gói của ngôn ngữ như `package` trong Java hay `namespace` trong .NET. Điểm cốt lõi của lăng kính này là tính mô-đun thuần túy mang tính logic: nó không phụ thuộc vào việc nền tảng có bắt buộc chia cắt vật lý mã nguồn thành các tệp riêng biệt hay không.

Hệ quả là ranh giới mô-đun tồn tại ở hai tầng độc lập. Ở tầng **logic**, ranh giới được biểu đạt bằng `package`, `namespace` hay `class`. Ở tầng **vật lý**, ranh giới đó kết tinh thành những đơn vị đóng gói và triển khai độc lập như thư viện, container image hay service. Hai tầng này không nhất thiết trùng khớp: một hệ thống có thể mô-đun hóa rất chặt chẽ ở tầng logic nhưng vẫn triển khai như một khối duy nhất (Modular Monolith), hoặc ngược lại.

### Đơn vị Phát triển và Triển khai Độc lập

Robert C. Martin, trong *Clean Architecture*, xem mô-đun hay component là **đơn vị triển khai** nhỏ nhất của hệ thống. Một kiến trúc mô-đun tốt cho phép **independent developability** và **independent deployability**, để các đội nhóm phát triển và triển khai song song mà không làm ảnh hưởng đến các phần khác.

Lăng kính này đưa ra phép thử thực dụng nhất: nếu hai phần mã nguồn buộc phải phát hành cùng nhau trong mọi tình huống, chúng thuộc về cùng một mô-đun. Ranh giới chỉ có ý nghĩa khi nó thực sự chặn được sự lan truyền của thay đổi sang phần còn lại của hệ thống.

### Ranh giới Hành vi và API Sạch

Jez Humble và David Farley, trong *Continuous Delivery*, định nghĩa thành phần là cấu trúc mã nguồn quy mô vừa và lớn, cung cấp hành vi thông qua các giao diện API được xác định rõ ràng và tuân thủ **Law of Demeter**. Hai mục đích đi kèm: che giấu hoàn toàn cài đặt bên trong, và phân tách những phần mã nguồn có **rates of change** khác nhau.

Đây là lăng kính giải thích vì sao ranh giới mô-đun phải được đặt theo trục biến động chứ không theo trục chức năng thuần túy. Khi hai phần thay đổi với nhịp khác nhau bị nhốt chung một mô-đun, mỗi lần phần này đổi đều kéo theo rủi ro cho phần kia; tách chúng ra giới hạn phạm vi ảnh hưởng của biến động.

### Phân tách Mối quan tâm Đo lường được

Các nghiên cứu thực nghiệm về hệ phân tán định nghĩa mô-đun hóa là sự phân chia phần mềm thành các khối tích hợp nhằm đáp ứng những chức năng riêng biệt, và đo chất lượng của cách chia đó bằng bốn đại lượng: **separation of concerns**, **coupling**, **cohesion** và kích thước mã nguồn.

Giá trị của lăng kính này nằm ở tính kiểm chứng. Nó biến mô-đun hóa từ một khẩu hiệu thành tập chỉ số có thể theo dõi trong pipeline, và cho phép so sánh hai phương án thiết kế bằng số liệu thay vì cảm nhận.

| Lăng kính | Nguồn tiêu biểu | Câu hỏi trọng tâm |
| :--- | :--- | :--- |
| **Nguyên lý Tổ chức** | *Fundamentals of Software Architecture* | Mã nguồn được gom nhóm logic theo trục nào? |
| **Đơn vị Phát triển & Triển khai** | *Clean Architecture* | Thay đổi này có buộc phải phát hành lại toàn hệ thống? |
| **Ranh giới Hành vi & API Sạch** | *Continuous Delivery* | Phần nào thay đổi cùng nhịp, và cài đặt nào bị che giấu sau interface? |
| **Phân tách Mối quan tâm** | Nghiên cứu thực nghiệm | Separation of concerns, coupling và cohesion đang ở mức nào? |

> [!IMPORTANT]
> **Mô-đun là sự gom nhóm logic của các đoạn mã có liên quan mật thiết với nhau, được biểu đạt qua cơ chế đóng gói của ngôn ngữ nhằm tạo ranh giới tổ chức, kiểm soát Coupling và duy trì trật tự cho hệ thống.**
>
> Bốn lăng kính không mâu thuẫn mà trả lời bốn câu hỏi khác nhau trên cùng một ranh giới: gom ở đâu, phát hành thế nào, che giấu cái gì và đo bằng gì.

---

## Modularity Giải quyết Vấn đề gì

Modularity không phải là mục tiêu tự thân, mà là công cụ để kiểm soát những lực luôn kéo hệ thống về phía hỗn loạn khi quy mô mã nguồn và đội ngũ tăng lên. Bốn lợi ích dưới đây là lý do cấu trúc mô-đun trở thành yêu cầu bắt buộc thay vì một lựa chọn thẩm mỹ.

- **Kiểm soát Software Entropy**: Ranh giới mô-đun ngăn hệ thống trượt dần thành *Big Ball of Mud* hay *Spaghetti Code* khi hàng trăm thay đổi nhỏ tích tụ theo thời gian.
- **Isolate Changes**: Một chỉnh sửa chỉ lan truyền trong phạm vi mô-đun chứa nó, thay vì kích hoạt một làn sóng sửa lỗi dây chuyền trên toàn hệ thống.
- **Independent Developability và Deployability**: Nhiều đội ngũ có thể phát triển song song trên các mô-đun khác nhau mà không giẫm chân lên nhau, và có thể triển khai lại một mô-đun mà không phải dựng lại toàn bộ ứng dụng.
- **Maintainability và Testability**: Mô-đun có ranh giới rõ ràng dễ đọc, dễ kiểm thử đơn vị độc lập và dễ tái sử dụng ở ngữ cảnh khác.

> [!NOTE]
> Modularity không miễn phí. Mỗi ranh giới được dựng lên đều kéo theo chi phí giao tiếp, indirection và công sức duy trì tính nhất quán giữa các mô-đun. Giá trị của nó chỉ xuất hiện khi lợi ích về cô lập thay đổi lớn hơn chi phí quản trị ranh giới đó.

---

## Phân biệt Modularity và Granularity

Hai khái niệm **Modularity** và **Granularity** thường xuyên bị dùng lẫn lộn trong quá trình thiết kế hệ thống:

| Khái niệm | Bản chất Kỹ thuật | Trọng tâm Quyết định |
| :--- | :--- | :--- |
| **Modularity** | Hành vi chia tách hệ thống thành các phần nhỏ hơn có ranh giới rõ ràng. | Ranh giới phân chia logic và cơ chế đóng gói. |
| **Granularity** | Kích thước và phạm vi cụ thể của từng phần được chia tách. | Điểm cân bằng kích thước (quá thô hay quá mịn). |

Modularity trả lời câu hỏi *hệ thống được chia ở đâu*, còn Granularity trả lời câu hỏi *chia đến mức nào*. Một hệ thống hoàn toàn có thể mô-đun hóa đúng nguyên tắc nhưng vẫn thất bại vận hành nếu mỗi mô-đun bị băm quá nhỏ, bởi khi đó số lượng đường giao tiếp tăng nhanh hơn giá trị mà ranh giới mang lại.

> [!WARNING]
> Nguyên lý cốt lõi của Mark Richards: *"Embrace modularity, but beware of granularity."*
>
> Việc xác định độ mịn không hợp lý sẽ tạo ra mạng lưới phụ thuộc chằng chịt, dẫn đến các phản mẫu kiến trúc nguy hiểm như **Spaghetti Architecture**, **Distributed Monolith**, hoặc **Big Ball of Distributed Mud**.

---

## Ba Trụ cột Đo lường Modularity

Để định lượng và kiểm soát tính mô-đun hóa thay vì phán đoán cảm tính, các tác giả của cuốn sách *Fundamentals of Software Architecture* đã hệ thống hóa và đưa ra ba đại lượng đo lường cốt lõi:

| Thước đo | Trọng tâm Đánh giá | Câu hỏi Kiến trúc Then chốt |
| :--- | :--- | :--- |
| **Cohesion** | Mức độ tập trung trách nhiệm bên trong một mô-đun. | Các phần tử bên trong mô-đun có cùng phục vụ một mục đích thống nhất hay không? |
| **Coupling** | Mức độ phụ thuộc lẫn nhau giữa các mô-đun khác nhau. | Thay đổi bên trong mô-đun này có lan truyền và bắt buộc thay đổi mô-đun khác không? |
| **Connascence** | Bản chất và mức độ gắn kết ràng buộc giữa các thành phần. | Dạng ràng buộc nào đang gắn chặt hai thành phần, và làm sao để giảm thiểu độ mạnh của ràng buộc đó? |

Ba thước đo này bổ trợ cho nhau thay vì thay thế nhau. **Cohesion** nhìn vào bên trong một mô-đun, **Coupling** nhìn vào đường nối giữa các mô-đun, còn **Connascence** đi sâu hơn một bậc: nó không chỉ đếm số lượng phụ thuộc mà còn mô tả *bản chất* của sự ràng buộc, nhờ đó phân biệt được một phụ thuộc lành mạnh với một phụ thuộc sẽ phát nổ mỗi khi có thay đổi (phân tích chi tiết ở mục [Connascence](#connascence-bản-chất-của-ràng-buộc)).

> [!TIP]
> Mục tiêu tối ưu luôn là **High Cohesion** đi kèm **Loose Coupling**. Hai mục tiêu này không đạt được bằng cách chia nhỏ mã nguồn nhiều hơn, mà bằng cách đặt ranh giới đúng chỗ để mỗi mô-đun giữ trọn một trách nhiệm và giao tiếp với bên ngoài qua bề mặt hẹp nhất có thể.

---

## Connascence: Bản chất của Ràng buộc

Được Meilir Page-Jones đề xuất, **Connascence** cung cấp hệ thống từ vựng tinh xảo hơn để mô tả các dạng phụ thuộc trong lập trình hướng đối tượng. Hai thành phần được gọi là đồng biến nếu sự thay đổi ở thành phần này bắt buộc thành phần kia phải thay đổi theo để duy trì tính đúng đắn của toàn hệ thống.

Khác với Coupling chỉ đo số lượng đường phụ thuộc, Connascence mô tả *loại* ràng buộc và mức độ khó chịu của nó. Một ràng buộc tĩnh thể hiện ngay trong mã nguồn như tên, kiểu dữ liệu, ý nghĩa của một giá trị hay vị trí tham số; một ràng buộc động chỉ lộ ra khi chạy như thứ tự thực thi, thời điểm và giá trị đồng bộ. Ràng buộc động khó phát hiện hơn nên cũng nguy hiểm hơn: nó không làm hỏng compile-time mà chỉ nổ ở runtime, khi việc sửa đã đắt hơn nhiều.

Jim Weirich hệ thống hóa việc xử lý Connascence thành hai quy tắc:

| Quy tắc | Nội dung | Hệ quả Thực hành |
| :--- | :--- | :--- |
| **Rule of Degree** | Luôn ưu tiên refactor các dạng Connascence mạnh về dạng yếu hơn. | Thay số ma thuật rải rác bằng một hằng số có tên: chuyển từ ràng buộc theo *Meaning* sang *Name*. |
| **Rule of Locality** | Khoảng cách càng lớn, dạng Connascence bắt buộc phải càng yếu. | Trong cùng một mô-đun có thể chấp nhận ràng buộc mạnh; qua ranh giới mô-đun hay service chỉ được dùng dạng yếu nhất. |

> [!NOTE]
> Hai quy tắc này biến câu "giảm Coupling" thành một phép kiểm tra cụ thể: ràng buộc này thuộc dạng nào, và dạng đó có tương xứng với khoảng cách giữa hai đầu hay không?

Giá trị thực tiễn của Connascence nằm ở thứ tự ưu tiên. Hai phụ thuộc có cùng số lượng đường nối vẫn có thể có mức rủi ro rất khác nhau, nên việc xếp hạng theo độ mạnh và khoảng cách giúp kiến trúc sư biết ràng buộc nào cần cắt trước thay vì refactor dàn trải.

---

## Liên quan

*   [Bối cảnh Trong Kiến Trúc Phần Mềm](../00_introduction/01_architectural_context.md) — cùng nguyên lý **Trade-off theo bối cảnh**: Modularity chỉ là phương tiện, và việc chọn mức độ mô-đun hóa phải xuất phát từ ràng buộc thực tế của hệ thống chứ không từ một công thức cố định.
*   [Architectural Characteristics Trong Kiến Trúc Phần Mềm](../02_architectural_characteristics/01_introduction.md) — **Modularity** là một **Structural Characteristic** trong khung phân loại đặc tính kiến trúc, nên hai bài chia sẻ cùng trục **ranh giới cấu trúc và khả năng tiến hóa của hệ thống**.
*   [Component Trong Kiến Trúc Phần Mềm](../03_components/01_introduction.md) — cùng trục **ranh giới cấu trúc**: Modularity gom mã nguồn thành mô-đun logic, còn Component nâng ranh giới đó lên thành đơn vị triển khai được.

---
[← Back to README](README.md)
