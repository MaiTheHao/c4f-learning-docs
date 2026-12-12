# REST là gì và Vì sao nó Tồn tại

## Table of Contents

- [Bối cảnh: Web lớn nhanh hơn thiết kế của nó](#bối-cảnh-web-lớn-nhanh-hơn-thiết-kế-của-nó)
- [REST là một Architectural Style, không phải giao thức](#rest-là-một-architectural-style-không-phải-giao-thức)
- [REST làm gì: những tính chất nó tạo ra](#rest-làm-gì-những-tính-chất-nó-tạo-ra)
- [Giải phẫu khái niệm: Resource, Representation và State](#giải-phẫu-khái-niệm-resource-representation-và-state)
- [REST khác RESTful API ở đâu](#rest-khác-restful-api-ở-đâu)
- [Tổng kết](#tổng-kết)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## Bối cảnh: Web lớn nhanh hơn thiết kế của nó

Vào đầu thập niên 1990, Web là một tập hợp tài liệu siêu văn bản nối với nhau bằng liên kết, được phục vụ bởi những máy chủ đơn giản và đọc bởi nhiều loại trình duyệt khác nhau. Sau năm 1993, lượng người dùng, lượng nội dung và số lượng tổ chức tham gia tăng theo cấp số nhân. Không có cơ quan trung ương nào kiểm soát toàn bộ hệ thống: một trường đại học, một công ty hoặc một cá nhân đều có thể thêm máy chủ, proxy, cache mà không xin phép ai. Chính sự tự do đó tạo ra sức mạnh của Web, nhưng đồng thời khiến mọi thay đổi giao thức đều phải cân nhắc giữa việc thêm tính năng và việc phá vỡ những gì đang chạy.

Roy Fielding, một trong những tác giả của đặc tả HTTP/1.1 và URI, đã dành luận án tiến sĩ tại Đại học California, Irvine để trả lời một câu hỏi hẹp hơn nhưng sâu hơn: làm thế nào đánh giá thiết kế kiến trúc của phần mềm chạy trên mạng mà không bị cuốn vào chi tiết triển khai của từng máy chủ? Luận án năm 2000 mang tên *Architectural Styles and the Design of Network-based Software Architectures*; Chương 5 giới thiệu **Representational State Transfer**, viết tắt là **REST**, như một mô hình của kiến trúc Web đương thời.

> [!NOTE]
> REST không được tạo ra để đánh bại SOAP. SOAP 1.1 cũng xuất hiện vào năm 2000, còn REST là cách Fielding mô tả và hệ thống hóa những gì Web đã làm đúng trước đó. Cách kể "REST ra đời để thay thế SOAP" là một huyền thoại phổ biến, không phải lịch sử chính xác.

Vấn đề trung tâm của luận án là **anarchic scalability** và **independent deployment**. Anarchic scalability nghĩa là hệ thống vẫn phải hoạt động khi các thành phần nằm ngoài tầm kiểm soát của nhau, khi lưu lượng tăng bất thường hoặc khi dữ liệu đến từ nguồn không đáng tin. Independent deployment nghĩa là từng tổ chức có thể nâng cấp máy chủ, thay đổi nội dung hoặc triển khai phiên bản mới mà không cần chờ tất cả các bên còn lại. Mọi ràng buộc của REST đều xoay quanh hai yêu cầu này.

---

## REST là một Architectural Style, không phải giao thức

Trong luận án, **Architectural Style** được định nghĩa là một tập hợp có tên gồm các ràng buộc phối hợp với nhau, áp lên các phần tử của kiến trúc để tạo ra những tính chất mong muốn. REST là một **hybrid style**: nó kế thừa các ràng buộc từ nhiều style mạng khác nhau và bổ sung một ràng buộc mới về giao diện thống nhất giữa các connector. Nói cách khác, REST không mô tả một sản phẩm cụ thể; nó mô tả **hình dạng** mà một hệ thống nên có nếu muốn đạt được những tính chất nhất định.

Fielding xây dựng REST bằng phương pháp trừ dần: bắt đầu từ **null style**, một kiến trúc không có ràng buộc nào, rồi lần lượt thêm từng ràng buộc và quan sát tính chất mới xuất hiện. Mỗi ràng buộc loại bỏ một quyền tự do của nhà thiết kế, đổi lại hệ thống có thêm một phẩm chất. Đây là lý do không thể hiểu REST như một danh sách tính năng để tick chọn; các ràng buộc tương tác với nhau và chỉ phát huy đầy đủ tác dụng khi được áp dụng cùng nhau.

Ba điều REST **không** phải:

| Cách hiểu sai | Thực tế |
| :--- | :--- |
| REST là một giao thức | REST là một **Architectural Style**; HTTP là một giao thức có thể hiện thực hóa style đó. |
| REST là một chuẩn RFC | Không có RFC nào định nghĩa REST. RFC định nghĩa HTTP, URI và các định dạng dữ liệu; REST nằm ở tầng kiến trúc. |
| REST là JSON | JSON chỉ là một **Representation Format**. REST không bắt buộc JSON, XML, HTML hay bất kỳ định dạng cụ thể nào. |

Điều này không làm REST mơ hồ. Ngược lại, nó giải thích vì sao cùng một style có thể xuất hiện trong nhiều hệ thống rất khác nhau: từ trình duyệt web, API công khai của ngân hàng, đến các dịch vụ nội bộ dùng HTTP.

---

## REST làm gì: những tính chất nó tạo ra

REST không hứa hẹn một hệ thống nhanh nhất hay đơn giản nhất. Nó hứa hẹn những tính chất phù hợp với phần mềm mạng sống lâu, trải qua nhiều tổ chức và nhiều thế hệ client. Bốn tính chất nổi bật nhất là khả năng mở rộng, khả năng tiến hóa độc lập, khả năng quan sát và khả năng chịu lỗi cục bộ.

**Khả năng mở rộng** đến từ việc server không phải giữ trạng thái phiên của từng client, từ việc response có thể được cache ở nhiều tầng, và từ việc các thành phần trung gian có thể tham gia mà không cần hiểu toàn bộ hệ thống. **Khả năng tiến hóa độc lập** đến từ giao diện thống nhất: client và server không bị khóa vào cấu trúc nội bộ của nhau, nên một bên có thể thay đổi miễn là giữ đúng ngữ nghĩa giao diện. **Khả năng quan sát** đến từ thông điệp tự mô tả và từ việc mỗi request chứa đủ thông tin để hiểu nó. **Khả năng chịu lỗi cục bộ** đến từ kiến trúc phân tầng: một proxy hay cache hỏng không nhất thiết kéo cả hệ thống xuống.

Đổi lại, REST chấp nhận mất hiệu quả trong ngắn hạn. Giao diện thống nhất không tối ưu cho từng loại tương tác; stateless làm request lớn hơn; cache có thể trả dữ liệu cũ; phân tầng làm tăng độ trễ. Fielding gọi đây là kiểu thiết kế "trên quy mô hàng thập kỷ": mục tiêu là tuổi thọ và khả năng tiến hóa, không phải tốc độ của một lần gọi.

---

## Giải phẫu khái niệm: Resource, Representation và State

Tên gọi **Representational State Transfer** thường bị đọc quá nhanh thành "truyền state của resource". Cách đọc đó không sai hoàn toàn, nhưng bỏ sót điểm quan trọng: thứ được chuyển giao là **representation**, còn **state** trong tên gọi chủ yếu là **application state** nằm ở phía client, không phải trạng thái nội bộ của server.

| Khái niệm | Cách hiểu đúng | Ví dụ |
| :--- | :--- | :--- |
| **Resource** | Bất kỳ thông tin nào có thể được đặt tên; là một ánh xạ khái niệm tới một tập thực thể, không phải bản thân thực thể. | `/orders/42` đại diện cho khái niệm "đơn hàng 42", không phải một dòng trong database. |
| **Resource Identifier** | Tên dùng để tham chiếu resource, thường là URI. | `https://api.example.com/orders/42` |
| **Representation** | Một chuỗi byte kèm metadata mô tả byte đó; là ảnh chụp trạng thái hiện tại hoặc mong muốn của resource. | Một document JSON, XML hoặc HTML của đơn hàng 42. |
| **Connector** | Giao diện trừu tượng để truy cập resource và truyền representation. | Client, server, cache, resolver, tunnel. |
| **Component** | Thành phần đảm nhận một vai trò trong kiến trúc. | User agent, origin server, proxy, gateway. |

Một resource có thể có nhiều representation. Cùng một đơn hàng có thể được trả về dưới dạng JSON cho ứng dụng di động, HTML cho trình duyệt, hoặc PDF cho kế toán. Client không thao tác trực tiếp lên resource; nó gửi một representation để yêu cầu server thay đổi, hoặc nhận một representation để đọc trạng thái. Đây là ý nghĩa của ràng buộc **manipulation of resources through representations**.

Phần **State** trong tên gọi vận hành như sau: client giữ trạng thái của ứng dụng (đang ở trang nào, đã chọn gì, bước tiếp theo là gì). Server gửi representation chứa thông tin và các lựa chọn chuyển tiếp. Client chọn một lựa chọn, gửi request tiếp theo, và ứng dụng chuyển sang trạng thái mới. Fielding mô tả ứng dụng là "một cỗ máy di chuyển từ trạng thái này sang trạng thái khác bằng cách xem xét và chọn trong tập các chuyển tiếp có sẵn trong representation hiện tại". Đây chính là hạt nhân của **HATEOAS**, sẽ được phân tích kỹ ở bài sau.

> [!IMPORTANT]
> Đừng nhầm **application state** với **resource state**. Application state là trạng thái của phiên làm việc phía client; resource state là trạng thái của thế giới mà service công bố. Fielding đã nhấn mạnh sự khác biệt này trong phần bình luận bài viết năm 2008. Việc client đang ở bước thanh toán không làm thay đổi trạng thái của đơn hàng trên server.

---

## REST khác RESTful API ở đâu

Đây là điểm gây tranh cãi nhiều nhất trong toàn bộ chủ đề. Có hai cách dùng từ "REST" đang tồn tại song song.

Cách thứ nhất là **REST theo Fielding**, một tập ràng buộc đầy đủ, trong đó **HATEOAS** là điều kiện tiên quyết. Năm 2008, Fielding viết: "nếu engine of application state (và do đó là API) không được điều khiển bởi hypertext, thì nó không thể là RESTful và không thể là REST API. Chấm hết." Theo cách hiểu này, phần lớn cái được gọi là REST API trên thị trường không phải REST, mà là RPC khoác áo HTTP.

Cách thứ hai là **RESTful API trong thực hành công nghiệp**: dùng HTTP method đúng ngữ nghĩa, đặt URI theo resource, trả JSON, dùng status code hợp lý, nhưng không triển khai hypermedia. Cách này tương ứng với Level 2 trong **Richardson Maturity Model**, và nó là mặc định của phần lớn public API hiện nay.

Hai cách hiểu không nhất thiết mâu thuẫn về mặt kỹ thuật, nhưng chúng dẫn tới những kết luận khác nhau. Nếu đánh giá theo tiêu chuẩn của Fielding, gần như toàn bộ API hiện đại đều "không phải REST". Nếu đánh giá theo mục tiêu thực dụng (dễ dùng, dễ cache, dễ tiến hóa), một HTTP API không có HATEOAS vẫn có thể là lựa chọn đúng. Vấn đề nằm ở việc dùng cùng một nhãn cho hai thứ khác nhau, rồi tranh cãi về nhãn thay vì về Trade-off.

Trong bộ tài liệu này, cụm **RESTful API** được dùng theo nghĩa thực hành phổ biến, còn **REST theo Fielding** được dùng khi cần nhấn mạnh tiêu chuẩn kiến trúc đầy đủ. Sự phân biệt này sẽ được duy trì xuyên suốt các bài sau.

---

## Tổng kết

- REST là một **Architectural Style**, không phải giao thức, chuẩn RFC hay định dạng dữ liệu.
- Nó ra đời để mô tả và bảo toàn những tính chất đã giúp Web mở rộng: khả năng mở rộng, triển khai độc lập, khả năng quan sát và tiến hóa lâu dài.
- Ba khái niệm nền tảng là **Resource**, **Representation** và **State**; resource là khái niệm được đặt tên, representation là ảnh chụp được truyền đi, còn state trong tên gọi chủ yếu là application state phía client.
- REST theo Fielding yêu cầu đầy đủ sáu ràng buộc, trong đó HATEOAS là điều kiện tiên quyết; RESTful API trong thực tế thường dừng ở HTTP + JSON + resource URI.
- Giá trị của REST không nằm ở nhãn, mà ở việc chọn đúng mức ràng buộc cho bài toán và hiểu rõ cái giá phải trả.

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [Fielding, *Architectural Styles and the Design of Network-based Software Architectures*, Chương 5 (2000)](https://roy.gbiv.com/pubs/dissertation/rest_arch_style.htm) | Định nghĩa REST, sáu ràng buộc, Resource, Representation, State |
| [Fielding, *REST APIs must be hypertext-driven* (2008)](https://roy.gbiv.com/untangled/2008/rest-apis-must-be-hypertext-driven) | HATEOAS là điều kiện tiên quyết; ranh giới giữa REST và HTTP API |
| [Fielding, luận án, phần Abstract và Introduction](https://roy.gbiv.com/pubs/dissertation/abstract.htm) | Bối cảnh và mục tiêu của luận án |

---

## Liên quan

* [Sáu Ràng buộc của REST](./02_rest_constraints.md) — cùng trục **từ định nghĩa đến cơ chế**: bài này giải thích REST là gì, bài kia mổ xẻ từng ràng buộc tạo ra nó.
* [Lịch sử RESTful API](./05_history.md) — cùng câu hỏi **vì sao REST tồn tại**: bài này trình bày động lực kiến trúc, bài kia kể lại bối cảnh lịch sử và các lực đẩy qua từng thập kỷ.
* [So sánh REST, gRPC và WebSocket](../comparison.md) — cùng câu hỏi **chọn phong cách nào**: REST không tồn tại một mình mà nằm trong bức tranh API tổng thể.

---

[← Back to README](README.md)
