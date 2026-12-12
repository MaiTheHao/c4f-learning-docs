# Sáu Ràng buộc của REST

## Table of Contents

- [Ràng buộc là công cụ thiết kế, không phải danh sách tính năng](#ràng-buộc-là-công-cụ-thiết-kế-không-phải-danh-sách-tính-năng)
- [Client-Server: tách giao diện khỏi dữ liệu](#client-server-tách-giao-diện-khỏi-dữ-liệu)
- [Stateless: mỗi request phải tự đứng một mình](#stateless-mỗi-request-phải-tự-đứng-một-mình)
- [Cache: cho phép tái sử dụng response](#cache-cho-phép-tái-sử-dụng-response)
- [Uniform Interface: ràng buộc trung tâm](#uniform-interface-ràng-buộc-trung-tâm)
- [Bốn ràng buộc con của Uniform Interface](#bốn-ràng-buộc-con-của-uniform-interface)
- [HATEOAS: ràng buộc bị bỏ quên](#hateoas-ràng-buộc-bị-bỏ-quên)
- [Layered System: chỉ nhìn thấy tầng kế cận](#layered-system-chỉ-nhìn-thấy-tầng-kế-cận)
- [Code-on-Demand: ràng buộc tùy chọn](#code-on-demand-ràng-buộc-tùy-chọn)
- [Tổng kết: không có bữa trưa miễn phí](#tổng-kết-không-có-bữa-trưa-miễn-phí)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## Ràng buộc là công cụ thiết kế, không phải danh sách tính năng

Fielding xây dựng REST bằng cách bắt đầu từ **null style**, một kiến trúc không có ràng buộc nào, rồi lần lượt thêm từng ràng buộc. Mỗi lần thêm, ông quan sát hai thứ: tính chất mới xuất hiện và cái giá phải trả. Đây là phương pháp thiết kế bằng **trừ dần**, ngược với cách nhiều người hình dung: không phải "thêm tính năng để hệ thống tốt hơn", mà là "chấp nhận mất tự do để hệ thống có một phẩm chất cụ thể".

Vì vậy, sáu ràng buộc của REST không phải một checklist để tick cho đủ. Chúng là một gói Trade-off. Áp dụng một nửa số ràng buộc sẽ không cho bạn một nửa lợi ích; nó có thể cho bạn một hệ thống mang tên REST nhưng không có những tính chất khiến REST có giá trị.

| Ràng buộc | Tính chất chính | Giá phải trả điển hình |
| :--- | :--- | :--- |
| **Client-Server** | Tách giao diện khỏi dữ liệu, tiến hóa độc lập | Phải thiết kế giao diện mạng giữa hai bên |
| **Stateless** | Khả năng quan sát, chịu lỗi, mở rộng | Request lớn hơn, lặp lại dữ liệu xác thực |
| **Cache** | Giảm độ trễ, giảm tải server | Dữ liệu cũ, cần cơ chế vô hiệu hóa |
| **Uniform Interface** | Đơn giản hóa kiến trúc, tiến hóa độc lập | Kém hiệu quả cho tương tác không phải hypermedia |
| **Layered System** | Cô lập, cân bằng tải, đóng gói legacy | Tăng độ trễ, thêm tầng vận hành |
| **Code-on-Demand** (tùy chọn) | Mở rộng chức năng client | Giảm khả năng quan sát, rủi ro bảo mật |

---

## Client-Server: tách giao diện khỏi dữ liệu

Ràng buộc đầu tiên là tách **Client** khỏi **Server**. Client chịu trách nhiệm giao diện và trải nghiệm người dùng; server chịu trách nhiệm lưu trữ và xử lý dữ liệu. Nguyên tắc đứng sau là **Separation of Concerns**: mỗi bên chỉ tập trung vào một nhóm trách nhiệm, nên có thể tiến hóa mà không kéo theo bên kia.

Lợi ích đầu tiên là **portability**: giao diện có thể chạy trên nhiều nền tảng mà không cần thay đổi logic dữ liệu. Lợi ích thứ hai là **scalability**: server không phải gánh phần render, còn client có thể được phân tán tự nhiên. Lợi ích quan trọng nhất với Web là **independent evolution**: một tổ chức có thể nâng cấp server, một tổ chức khác có thể cập nhật client, miễn là giao diện giữa hai bên còn đúng ngữ nghĩa.

Đây là ràng buộc dễ bị coi là hiển nhiên, nhưng nó là nền móng. Nếu client và server bị nhúng chặt vào nhau, các ràng buộc còn lại gần như không thể phát huy tác dụng.

---

## Stateless: mỗi request phải tự đứng một mình

Ràng buộc **Stateless** yêu cầu mỗi request từ client phải chứa đủ thông tin để server hiểu và xử lý, không được dựa vào bất kỳ context nào đã lưu trên server từ request trước. Session state được giữ hoàn toàn ở phía client.

Ba tính chất được tạo ra:

- **Visibility**: một hệ thống giám sát chỉ cần nhìn vào một request là hiểu được bản chất của nó, không cần dựng lại lịch sử phiên.
- **Reliability**: khi một request thất bại, việc phục hồi đơn giản hơn vì không có trạng thái dở dang trên server.
- **Scalability**: server có thể giải phóng tài nguyên ngay sau khi trả response, không phải giữ session cho hàng triệu client.

Cái giá cũng rõ ràng. Dữ liệu dùng chung phải lặp lại trong từng request, làm tăng **per-interaction overhead**. Việc xác thực phải diễn ra lại mỗi lần, hoặc ít nhất phải kiểm tra token mỗi lần. Server mất một phần khả năng kiểm soát hành vi nhất quán, vì ứng dụng phụ thuộc vào việc nhiều phiên bản client cùng hiểu đúng ngữ nghĩa.

> [!NOTE]
> Stateless không có nghĩa là cấm cookie, token hay API key. Nó có nghĩa là server không được dựa vào **context đã lưu giữa các request**. Một JWT hay API key được gửi kèm mỗi lần vẫn hoàn toàn tương thích với Stateless, miễn là bản thân request chứa đủ thông tin để xác thực và xử lý.

---

## Cache: cho phép tái sử dụng response

Ràng buộc **Cache** yêu cầu dữ liệu trong response phải được đánh dấu rõ là cacheable hay non-cacheable, ngầm định hoặc tường minh. Nếu một response được đánh dấu cacheable, client hoặc bất kỳ cache trung gian nào có quyền tái sử dụng nó cho những request tương đương sau đó.

Lợi ích là giảm số lần tương tác, giảm độ trễ trung bình, giảm tải server và tăng hiệu quả sử dụng băng thông. Trong một hệ thống có nhiều client đọc cùng một tài nguyên, cache có thể loại bỏ phần lớn lưu lượng đến origin server.

Rủi ro là **staleness**: cache có thể trả dữ liệu cũ khác với dữ liệu mới nhất. Ràng buộc không ép hệ thống phải cache mọi thứ; nó chỉ yêu cầu mỗi response phải nói rõ mình có được cache hay không và trong điều kiện nào. HTTP hiện thực hóa điều này bằng `Cache-Control`, `ETag`, `Last-Modified` và các conditional request, sẽ được trình bày ở bài nền tảng HTTP.

---

## Uniform Interface: ràng buộc trung tâm

**Uniform Interface** là ràng buộc phân biệt REST với các style mạng khác. Thay vì thiết kế một giao diện riêng cho từng loại resource, REST áp dụng nguyên tắc **generality** để tất cả các thành phần giao tiếp qua cùng một giao diện chung. Nhờ đó, kiến trúc tổng thể đơn giản hơn, khả năng quan sát tăng, và các implementation được tách khỏi service mà chúng cung cấp.

Đổi lại, giao diện chung làm giảm hiệu quả. Thông tin được truyền theo một định dạng chuẩn hóa thay vì định dạng tối ưu cho từng ứng dụng. Fielding mô tả REST được thiết kế để hiệu quả cho **large-grain hypermedia data transfer**, trường hợp phổ biến của Web, nhưng không tối ưu cho các kiểu tương tác khác. Đây là Trade-off nền tảng: đổi hiệu quả cục bộ lấy khả năng tiến hóa toàn cục.

Uniform Interface không phải một ý tưởng trừu tượng. Nó được cấu thành từ bốn ràng buộc con, trình bày ngay sau đây.

---

## Bốn ràng buộc con của Uniform Interface

| Ràng buộc con | Nội dung | Hệ quả thực tế |
| :--- | :--- | :--- |
| **Identification of resources** | Mỗi resource quan trọng phải có một định danh ổn định. | URI trở thành tên của resource, không phải tên của thao tác. |
| **Manipulation through representations** | Client thao tác trên resource bằng cách gửi hoặc nhận representation. | Client không cần biết resource được lưu thế nào; server quyết định cách áp dụng thay đổi. |
| **Self-descriptive messages** | Mỗi thông điệp phải chứa đủ metadata để xử lý mà không cần thông tin ngoài băng. | Media type, method, status code và header đủ để proxy, cache và client hiểu. |
| **HATEOAS** | Representation chứa các liên kết hoặc form mô tả những chuyển tiếp khả dụng. | Client khám phá hành động tiếp theo thay vì hard-code URI. |

### Identification of resources

Resource phải có tên. Trong Web, tên đó là **URI**. Một URI tốt định danh một khái niệm, không định danh một thao tác. `/orders/42` là tên của một đơn hàng; `/getOrder?id=42` trộn lẫn định danh với hành vi. Việc tách định danh khỏi tương tác là điều kiện để resource có thể được tham chiếu, cache và liên kết từ nhiều nơi.

### Manipulation through representations

Client không bao giờ sửa trực tiếp resource trên server. Nó gửi một **representation** mô tả trạng thái mong muốn, hoặc nhận một representation mô tả trạng thái hiện tại. Server quyết định cách diễn giải representation đó. Đây là lý do một resource có thể có nhiều định dạng: JSON cho máy, HTML cho người, PDF cho lưu trữ.

### Self-descriptive messages

Mỗi thông điệp phải tự nói rõ nó là gì và cần được xử lý thế nào. Method cho biết ý định, status code cho biết kết quả, `Content-Type` cho biết định dạng body, các header khác mang metadata về cache, xác thực và nội dung. Nhờ tính tự mô tả, một proxy không cần hiểu nghiệp vụ vẫn có thể chuyển tiếp, cache hoặc kiểm tra thông điệp.

### HATEOAS

Đây là ràng buộc con bị hiểu sai và bị bỏ qua nhiều nhất, nên cần một mục riêng.

---

## HATEOAS: ràng buộc bị bỏ quên

**HATEOAS** là viết tắt của **Hypermedia as the Engine of Application State**. Nội dung của nó: representation trả về cho client không chỉ chứa dữ liệu, mà còn chứa các **hypermedia control** (liên kết, form, nút hành động) mô tả những chuyển tiếp mà client có thể thực hiện. Client không cần biết trước toàn bộ URI; nó khám phá API bằng cách đi theo các liên kết có trong representation.

Ví dụ, thay vì client hard-code:

```http
POST /orders/42/cancel
```

server trả về đơn hàng kèm liên kết:

```json
{
  "id": 42,
  "status": "pending",
  "_links": {
    "cancel": { "href": "/orders/42/cancel", "method": "POST" },
    "payment": { "href": "/orders/42/payment" }
  }
}
```

Client đọc `_links.cancel` và biết rằng đơn hàng này có thể hủy. Nếu server đổi URI hủy thành `/orders/42/actions/cancel`, client không cần sửa code, miễn là nó đi theo liên kết thay vì đoán URI.

Fielding coi đây là **điều kiện tiên quyết**, không phải tùy chọn. Trong bài viết năm 2008, ông viết: "nếu engine of application state không được điều khiển bởi hypertext, thì nó không thể là RESTful và không thể là REST API. Chấm hết." Ông cũng đưa ra các quy tắc liên quan: không cố định tên resource hoặc hierarchy, không để client phụ thuộc vào kiểu resource đặc thù, và cho phép client bắt đầu chỉ với một URI gốc cùng các media type chuẩn.

Vì sao HATEOAS có giá trị? Vì nó chuyển quyền kiểm soát namespace và luồng tương tác về phía server. Server có thể thêm, đổi hoặc loại bỏ hành động mà không phá client, miễn là client tuân theo liên kết. Đây chính là tính chất **independent evolution** ở mức sâu nhất.

Vì sao thực tế ít dùng? Vì client thường biết trước API, tài liệu OpenAPI mô tả endpoint, tooling sinh code từ schema, và việc đi theo liên kết làm tăng số round-trip và độ phức tạp. Với một API nội bộ có client do chính đội phát triển, HATEOAS thường bị coi là over-engineering. Đây là một Trade-off hợp lý, nhưng cần gọi đúng tên: đó là **HTTP API**, không phải REST đầy đủ theo Fielding.

---

## Layered System: chỉ nhìn thấy tầng kế cận

Ràng buộc **Layered System** yêu cầu mỗi thành phần chỉ được "nhìn thấy" tầng ngay cạnh nó, không được giả định về toàn bộ topology phía sau. Một client gọi proxy, proxy gọi gateway, gateway gọi origin server; mỗi bên chỉ cần biết giao diện của bên kế tiếp.

Lợi ích là **giới hạn độ phức tạp**: không ai phải hiểu toàn bộ hệ thống để tham gia. **Substrate independence** cho phép thay đổi implementation bên dưới mà không ảnh hưởng bên trên. Tầng trung gian có thể đảm nhận cân bằng tải, cache dùng chung, kiểm soát bảo mật, hoặc đóng gói hệ thống legacy.

Cái giá là **độ trễ và overhead** tăng theo mỗi tầng. Tuy nhiên, nếu các tầng có shared cache, lợi ích cache có thể bù đắp phần lớn chi phí. Đây là lý do Layered System và Cache thường đi cùng nhau trong các kiến trúc Web thực tế.

---

## Code-on-Demand: ràng buộc tùy chọn

**Code-on-Demand** cho phép server mở rộng chức năng của client bằng cách gửi code để client tải và thực thi, ví dụ applet hoặc script. Lợi ích là giảm số tính năng phải cài sẵn trong client và tăng khả năng mở rộng sau khi triển khai.

Đây là ràng buộc **tùy chọn** duy nhất trong REST. Lý do: code tải về làm giảm **visibility** và có thể bị chặn bởi firewall hoặc chính sách tổ chức. Một hệ thống vẫn có thể là REST nếu không dùng Code-on-Demand, miễn là các ràng buộc còn lại được đáp ứng. Sự tồn tại của một ràng buộc tùy chọn không phải mâu thuẫn; nó cho phép kiến trúc đạt lợi ích trong những vùng tin cậy, đồng thời tắt nó ở những vùng không an toàn.

Trong Web hiện đại, JavaScript chạy trong trình duyệt và WebAssembly là những ví dụ gần nhất với tinh thần này, dù phạm vi và mô hình bảo mật đã phức tạp hơn nhiều so với applet thập niên 1990.

---

## Tổng kết: không có bữa trưa miễn phí

Sáu ràng buộc của REST không độc lập. Stateless làm request lớn hơn, nhưng tạo điều kiện cho cache và cân bằng tải. Uniform Interface làm giảm hiệu quả cục bộ, nhưng tạo điều kiện cho client và server tiến hóa độc lập. Layered System thêm độ trễ, nhưng cho phép cache và bảo mật ở biên. HATEOAS là đỉnh cao của khả năng tiến hóa, nhưng cũng là ràng buộc khó triển khai nhất.

Vì vậy, câu hỏi đúng không phải "API này có phải REST không?" mà là "những tính chất nào của REST tôi thực sự cần, và tôi sẵn sàng trả giá nào để có chúng?". Một API dừng ở Level 2 của Richardson Maturity Model có thể là lựa chọn hoàn toàn hợp lý cho một sản phẩm có client do chính mình kiểm soát. Nhưng nếu mục tiêu là một giao diện công khai sống hàng thập kỷ, trải qua nhiều tổ chức và nhiều thế hệ client, các ràng buộc bị bỏ qua sẽ quay lại thành nợ kỹ thuật.

Fielding nói rõ: REST được thiết kế cho các ứng dụng mạng sống lâu, trải qua nhiều tổ chức. Nếu bạn không cần những ràng buộc đó, đừng dùng chúng, miễn là đừng gọi kết quả là REST API. Đây là một lời nhắc về sự trung thực trong ngôn ngữ kỹ thuật, không phải một lời nguyền rủa các API thực dụng.

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [Fielding, *Architectural Styles and the Design of Network-based Software Architectures*, §5.1-§5.2 (2000)](https://roy.gbiv.com/pubs/dissertation/rest_arch_style.htm) | Sáu ràng buộc, bốn ràng buộc con của Uniform Interface, định nghĩa Resource và Representation |
| [Fielding, *REST APIs must be hypertext-driven* (2008)](https://roy.gbiv.com/untangled/2008/rest-apis-must-be-hypertext-driven) | HATEOAS là điều kiện tiên quyết; các quy tắc hypertext |
| [Fowler, *Richardson Maturity Model* (2010)](https://martinfowler.com/articles/richardsonMaturityModel.html) | Các mức thực hành REST và giới hạn của mô hình |

---

## Liên quan

* [REST là gì và Vì sao nó Tồn tại](./01_what_is_rest.md) — cùng trục **định nghĩa đến cơ chế**: bài kia đặt nền khái niệm, bài này mổ xẻ các ràng buộc tạo nên REST.
* [Nền tảng HTTP của RESTful API](./03_http_foundation.md) — cùng câu hỏi **ràng buộc được hiện thực hóa thế nào**: các ràng buộc trừu tượng ở đây trở thành method, status code và header cụ thể trong HTTP.
* [Trade-off và Giới hạn của RESTful API](./06_tradeoffs.md) — cùng trục **cái giá của ràng buộc**: bài này liệt kê chi phí lý thuyết, bài kia so sánh với SOAP, GraphQL và gRPC trong thực tế.

---

[← Back to README](README.md)
