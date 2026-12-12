# Nền tảng HTTP của RESTful API

## Table of Contents

- [HTTP và REST: giao thức và kiến trúc](#http-và-rest-giao-thức-và-kiến-trúc)
- [Method: Safe và Idempotent](#method-safe-và-idempotent)
- [Status Code: ngôn ngữ của kết quả](#status-code-ngôn-ngữ-của-kết-quả)
- [Representation và Content Negotiation](#representation-và-content-negotiation)
- [Conditional Request và Caching](#conditional-request-và-caching)
- [Self-descriptive Message](#self-descriptive-message)
- [Ánh xạ ràng buộc REST lên HTTP](#ánh-xạ-ràng-buộc-rest-lên-http)
- [Tổng kết](#tổng-kết)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## HTTP và REST: giao thức và kiến trúc

REST không bắt buộc phải dùng HTTP. Fielding nói rõ trong luận án rằng REST không giới hạn giao tiếp vào một giao thức cụ thể; nó chỉ ràng buộc giao diện giữa các thành phần. Tuy nhiên, HTTP là giao thức hiện thực hóa **Uniform Interface** đầy đủ nhất và là nền tảng của gần như toàn bộ RESTful API trong thực tế. Hiểu HTTP ở mức ngữ nghĩa là điều kiện cần để hiểu vì sao một API được gọi là RESTful.

HTTP cung cấp đúng những thành phần mà Uniform Interface cần: một tập method thống nhất, một hệ thống status code mô tả kết quả, các header mang metadata, và **media type** mô tả định dạng representation. Nhờ đó, client, proxy, cache và gateway có thể xử lý thông điệp mà không cần biết nghiệp vụ cụ thể của từng API.

Cần phân biệt ba tầng:

| Tầng | Câu hỏi | Ví dụ |
| :--- | :--- | :--- |
| **Kiến trúc** | Hệ thống được tổ chức theo style nào? | REST |
| **Giao thức** | Thông điệp được truyền và hiểu theo quy tắc nào? | HTTP/1.1, HTTP/2, HTTP/3 |
| **Representation** | Dữ liệu được biểu diễn bằng định dạng nào? | JSON, XML, HTML, Protocol Buffers |

Một API dùng HTTP và JSON chưa chắc là REST. Một API REST có thể dùng HTTP/2 và JSON, hoặc HTTP/1.1 và XML. Nhãn "RESTful" nói về kiến trúc, không nói về định dạng dữ liệu hay phiên bản giao thức.

---

## Method: Safe và Idempotent

HTTP method không chỉ là "động từ cho đẹp". Mỗi method mang một ngữ nghĩa chuẩn, và ngữ nghĩa đó quyết định cách client, proxy và cache được phép xử lý request. Hai thuộc tính quan trọng nhất là **safe** và **idempotent**.

- **Safe** nghĩa là client không yêu cầu thay đổi trạng thái của resource. Đây là ngữ nghĩa của method, không phải lời hứa tuyệt đối rằng server không có side effect kỹ thuật (ví dụ ghi log).
- **Idempotent** nghĩa là gửi cùng một request N lần có cùng tác động lên resource như gửi một lần. Điều này không có nghĩa là response giống hệt nhau; nó chỉ nói về tác động cuối cùng.

| Method | Safe | Idempotent | Ngữ nghĩa chính | Dùng điển hình |
| :--- | :---: | :---: | :--- | :--- |
| `GET` | Có | Có | Lấy representation hiện tại của resource | Đọc dữ liệu |
| `HEAD` | Có | Có | Như `GET` nhưng không trả body | Kiểm tra tồn tại, metadata |
| `OPTIONS` | Có | Có | Hỏi các khả năng giao tiếp của resource | CORS, discovery |
| `PUT` | Không | Có | Thay thế trạng thái resource bằng representation gửi lên | Cập nhật toàn phần, tạo tại URI đã biết |
| `DELETE` | Không | Có | Xóa resource | Xóa dữ liệu |
| `POST` | Không | Không | Xử lý request theo ngữ nghĩa riêng của resource | Tạo mới, kích hoạt hành động |
| `PATCH` | Không | Không | Áp dụng một tập thay đổi lên resource | Cập nhật một phần |

Vì sao hai thuộc tính này quan trọng? Vì mạng không đáng tin. Client có thể timeout trước khi nhận response, proxy có thể retry, người dùng có thể bấm nút hai lần. Nếu một request `GET` bị retry, không có gì thay đổi. Nếu một request `PUT` bị retry, resource vẫn ở trạng thái mong muốn. Nếu một request `POST` tạo đơn hàng bị retry, bạn có thể có hai đơn hàng. Đây là lý do các hệ thống thanh toán thường thêm **idempotency key** cho `POST`, sẽ được trình bày ở bài thiết kế.

`PATCH` là trường hợp đặc biệt. Nó được định nghĩa trong RFC 5789, không nằm trong bộ method gốc của RFC 9110. Bản thân `PATCH` không được đảm bảo idempotent, vì một patch document có thể chứa phép toán như "tăng số lượng lên 1". Tuy nhiên, nếu patch document mô tả trạng thái đích thay vì phép biến đổi tương đối, nó có thể idempotent. Conditional request với `If-Match` là cách phổ biến để tránh ghi đè khi resource đã thay đổi.

---

## Status Code: ngôn ngữ của kết quả

Status code là cách HTTP nói kết quả của request mà không cần client đoán từ body. Chúng được chia thành năm lớp:

| Lớp | Ý nghĩa |
| :--- | :--- |
| `1xx` | Thông tin, request đang được xử lý |
| `2xx` | Thành công |
| `3xx` | Chuyển hướng hoặc yêu cầu client dùng representation đã cache |
| `4xx` | Lỗi phía client |
| `5xx` | Lỗi phía server |

Trong một RESTful API, việc chọn đúng status code quan trọng hơn việc chọn body đẹp. Dưới đây là những mã thường gặp và cách dùng:

| Mã | Tên | Khi dùng |
| :--- | :--- | :--- |
| `200` | OK | Request thành công và có body. |
| `201` | Created | Tạo resource mới thành công; nên kèm `Location` trỏ tới resource. |
| `202` | Accepted | Đã nhận request nhưng xử lý bất đồng bộ; chưa có kết quả cuối. |
| `204` | No Content | Thành công và không có body, thường dùng cho `DELETE` hoặc cập nhật không trả dữ liệu. |
| `301` | Moved Permanently | Resource đã chuyển vĩnh viễn sang URI mới. |
| `304` | Not Modified | Conditional request thành công; client dùng bản cache. |
| `400` | Bad Request | Request sai cú pháp hoặc thiếu dữ liệu bắt buộc. |
| `401` | Unauthorized | Chưa xác thực hoặc thông tin xác thực không hợp lệ. |
| `403` | Forbidden | Đã xác thực nhưng không có quyền. |
| `404` | Not Found | Resource không tồn tại hoặc không được công bố. |
| `409` | Conflict | Xung đột trạng thái, ví dụ tạo trùng hoặc cập nhật dựa trên phiên bản cũ. |
| `412` | Precondition Failed | Điều kiện trong `If-Match` hoặc `If-None-Match` không thỏa. |
| `415` | Unsupported Media Type | `Content-Type` không được hỗ trợ. |
| `422` | Unprocessable Content | Cú pháp đúng nhưng dữ liệu không vượt qua kiểm tra nghiệp vụ. |
| `429` | Too Many Requests | Vượt giới hạn tần suất. |
| `500` | Internal Server Error | Lỗi không mong đợi phía server. |
| `503` | Service Unavailable | Server tạm thời không sẵn sàng, thường kèm `Retry-After`. |

Ba lỗi phổ biến cần tránh:

- Trả `200 OK` kèm body báo lỗi. Điều này phá vỡ hợp đồng của HTTP và làm client, proxy, monitoring hiểu sai.
- Dùng `400` cho mọi lỗi nghiệp vụ. `400` nói request sai; lỗi validation thường phù hợp với `422`, lỗi xung đột với `409`.
- Dùng `401` khi người dùng đã đăng nhập nhưng thiếu quyền. Trường hợp đó là `403`.

---

## Representation và Content Negotiation

Một resource có thể có nhiều representation. **Content Negotiation** là cơ chế để client và server thống nhất dùng representation nào. Client gửi `Accept` để nói định dạng mong muốn; server trả `Content-Type` để nói định dạng thực tế.

```http
GET /orders/42 HTTP/1.1
Host: api.example.com
Accept: application/json

HTTP/1.1 200 OK
Content-Type: application/json
ETag: "a1b2c3"
Cache-Control: max-age=60

{"id":42,"status":"paid"}
```

Các header quan trọng:

| Header | Vai trò |
| :--- | :--- |
| `Accept` | Danh sách media type client chấp nhận, có thể kèm trọng số `q`. |
| `Content-Type` | Media type của body thực tế. |
| `Accept-Language` | Ngôn ngữ mong muốn cho nội dung. |
| `Accept-Encoding` | Kiểu nén client hỗ trợ. |
| `Vary` | Cho cache biết response thay đổi theo header nào. |

Trọng số `q` cho phép client xếp hạng lựa chọn. Ví dụ `Accept: application/json, text/html;q=0.8` nói rằng JSON được ưu tiên hơn HTML. Nếu server không có representation nào phù hợp, nó có thể trả `406 Not Acceptable`. Nếu response thay đổi theo `Accept`, server nên gửi `Vary: Accept` để cache không trả nhầm định dạng cho client khác.

Content Negotiation là lý do một API có thể phục vụ cùng lúc ứng dụng di động, trình duyệt và hệ thống tích hợp mà không cần nhân bản endpoint. Nó cũng là nền tảng cho versioning qua media type, sẽ được đề cập ở bài thiết kế.

---

## Conditional Request và Caching

HTTP cung cấp hai cơ chế liên quan nhưng khác nhau: **freshness** (dùng cache mà không cần hỏi server) và **validation** (hỏi server xem cache còn đúng không). Cả hai đều dựa trên **validator**, thường là `ETag` hoặc `Last-Modified`.

| Cơ chế | Vai trò |
| :--- | :--- |
| `ETag` | Định danh phiên bản của representation; có thể strong hoặc weak. |
| `Last-Modified` | Thời điểm representation được sửa lần cuối. |
| `If-None-Match` | Client hỏi: nếu phiên bản vẫn là ETag này thì trả `304`, đừng gửi body. |
| `If-Match` | Client yêu cầu: chỉ thực hiện nếu phiên bản hiện tại khớp; nếu không trả `412`. |
| `If-Modified-Since` | Phiên bản dùng thời gian của `Last-Modified`. |
| `304 Not Modified` | Server xác nhận cache còn đúng, không gửi body. |
| `Cache-Control` | Điều khiển thời gian sống, phạm vi cache và hành vi revalidation. |

Một luồng conditional `GET` điển hình:

1. Client gửi `GET` và nhận `200 OK` kèm `ETag: "a1b2c3"`.
2. Lần sau, client gửi `GET` kèm `If-None-Match: "a1b2c3"`.
3. Nếu resource chưa đổi, server trả `304 Not Modified` không có body.
4. Nếu resource đã đổi, server trả `200 OK` kèm ETag mới.

Đối với thao tác ghi, `If-Match` đóng vai trò **optimistic concurrency control**. Client gửi kèm phiên bản mà nó đã đọc; nếu người khác đã sửa resource trước đó, server trả `412` thay vì ghi đè âm thầm.

Các directive `Cache-Control` cần phân biệt:

- `max-age=60`: response còn tươi trong 60 giây.
- `public`: cache dùng chung được phép lưu.
- `private`: chỉ cache riêng của client được lưu.
- `no-cache`: được lưu nhưng phải revalidate trước khi dùng.
- `no-store`: không được lưu ở bất kỳ đâu.

Điểm dễ nhầm là `no-cache` không có nghĩa là "không cache"; nó có nghĩa là "cache nhưng phải kiểm tra lại". Muốn cấm lưu hoàn toàn, dùng `no-store`.

Caching là mảnh ghép quan trọng của REST vì nó biến **Stateless** từ một nhược điểm thành một lợi thế. Vì mỗi request độc lập và mang đủ thông tin, bất kỳ cache trung gian nào cũng có thể quyết định response có tái sử dụng được hay không mà không cần biết phiên của client.

---

## Self-descriptive Message

Một thông điệp HTTP tự mô tả khi nó chứa đủ metadata để thành phần nhận xử lý mà không cần thông tin ngoài băng. Cụ thể:

- **Request line** cho biết method và target resource.
- **Status line** cho biết kết quả.
- **Header** cho biết định dạng body, cache, xác thực, ngôn ngữ, nén.
- **Body** chứa representation, và `Content-Type` nói cách diễn giải body.

Nhờ tính tự mô tả, một proxy không cần hiểu nghiệp vụ vẫn có thể chuyển tiếp request; một cache có thể quyết định lưu hay không; một gateway có thể chuyển đổi định dạng; một công cụ kiểm thử có thể hiển thị thông điệp mà không cần tài liệu API. Đây là điều kiện để **Layered System** hoạt động ở quy mô Internet.

Tính tự mô tả cũng đặt ra yêu cầu với API designer: đừng giấu ngữ nghĩa trong tài liệu ngoài. Nếu client phải biết ngầm rằng `POST /orders/42` luôn có nghĩa là hủy đơn, thì thông điệp không còn tự mô tả. Hãy để method, URI, media type và status code nói lên ý nghĩa.

---

## Ánh xạ ràng buộc REST lên HTTP

Bảng dưới đây tóm tắt cách các ràng buộc REST được hiện thực hóa bằng HTTP:

| Ràng buộc REST | Cơ chế HTTP |
| :--- | :--- |
| **Client-Server** | Request/response giữa user agent và origin server, có thể qua intermediary. |
| **Stateless** | Mỗi request mang đủ thông tin xác thực và ngữ cảnh; server không giữ session context. |
| **Cache** | `Cache-Control`, `ETag`, `Last-Modified`, `304`, `Vary`. |
| **Uniform Interface** | Method chuẩn, status code, media type, URI. |
| **Layered System** | Proxy, gateway, CDN, `Via`, `Forwarded`. |
| **HATEOAS** | Liên kết và form trong representation; `Link` header; media type hỗ trợ hypermedia. |
| **Code-on-Demand** | Script hoặc code tải về, thường nằm ngoài phạm vi HTTP thuần. |

---

## Tổng kết

- HTTP là giao thức hiện thực hóa REST phổ biến nhất, nhưng REST không đồng nghĩa với HTTP.
- **Safe** và **idempotent** là ngữ nghĩa nền tảng quyết định cách retry, cache và proxy xử lý request.
- Status code là hợp đồng giữa client và server; trả sai mã làm hỏng khả năng quan sát và tự động hóa.
- **Content Negotiation** cho phép một resource có nhiều representation; **conditional request** và **caching** biến stateless thành lợi thế về hiệu năng.
- **Self-descriptive message** là điều kiện để các thành phần trung gian hoạt động mà không cần hiểu nghiệp vụ.
- Dùng đúng ngữ nghĩa HTTP quan trọng hơn việc đặt tên endpoint theo phong cách "REST".

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) | Method, status code, content negotiation, conditional request, self-descriptive message |
| [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html) | `Cache-Control`, freshness, validation, invalidation |
| [RFC 5789: PATCH Method](https://www.rfc-editor.org/rfc/rfc5789.html) | Ngữ nghĩa của `PATCH` và giới hạn idempotent |

---

## Liên quan

* [Sáu Ràng buộc của REST](./02_rest_constraints.md) — cùng trục **ràng buộc trừu tượng đến cơ chế cụ thể**: các ràng buộc ở bài kia được HTTP hiện thực hóa bằng method, status code và header.
* [Thiết kế RESTful API trong Thực tế](./04_design_conventions.md) — cùng câu hỏi **áp dụng ngữ nghĩa HTTP vào thiết kế**: bài này giải thích luật chơi, bài kia trình bày quy ước và mẫu thiết kế.

---

[← Back to README](README.md)
