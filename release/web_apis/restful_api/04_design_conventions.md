# Thiết kế RESTful API trong Thực tế

## Table of Contents

- [Từ ràng buộc đến quy ước](#từ-ràng-buộc-đến-quy-ước)
- [Resource và URI](#resource-và-uri)
- [Method và CRUD](#method-và-crud)
- [Status Code](#status-code)
- [Versioning](#versioning)
- [Pagination, Filtering và Sorting](#pagination-filtering-và-sorting)
- [Error Response](#error-response)
- [Idempotency](#idempotency)
- [Caching](#caching)
- [Ranh giới: chuẩn, khuyến nghị và thói quen](#ranh-giới-chuẩn-khuyến-nghị-và-thói-quen)
- [Tổng kết](#tổng-kết)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## Từ ràng buộc đến quy ước

REST định nghĩa kiến trúc, không định nghĩa chi tiết thiết kế. Không có RFC nào quy định URI phải dùng danh từ số nhiều, version phải nằm ở đâu, hay body lỗi phải có hình dạng gì. Những quy ước đó đến từ ba nguồn khác nhau:

1. **Chuẩn IETF** quy định ngữ nghĩa bắt buộc, ví dụ method an toàn, status code, conditional request và định dạng lỗi.
2. **Khuyến nghị của vendor** như Google API Improvement Proposals hoặc Microsoft Azure Architecture Center, có tính hệ thống nhưng chỉ áp dụng trong hệ sinh thái của họ.
3. **Thói quen cộng đồng** như danh từ số nhiều, URI versioning hay `limit`/`offset`, được lặp lại đủ nhiều để thành chuẩn de facto nhưng không có hiệu lực pháp lý.

Bài này trình bày một baseline thực dụng. Mục tiêu không phải áp đặt một luật duy nhất, mà giúp bạn phân biệt đâu là ràng buộc kỹ thuật thật sự và đâu là lựa chọn cần thống nhất trong đội.

---

## Resource và URI

REST khuyến khích mô hình hóa hệ thống bằng **Resource**, không bằng hành động. URI nên là danh từ, không phải động từ. Collection dùng danh từ số nhiều; một phần tử dùng định danh theo sau collection.

| Nên | Không nên | Lý do |
| :--- | :--- | :--- |
| `GET /orders` | `GET /getOrders` | URI định danh resource, không định danh thao tác. |
| `GET /orders/42` | `GET /orders?id=42` | Định danh một phần tử nên nằm trong path. |
| `GET /orders/42/items` | `GET /orderItems?orderId=42` | Quan hệ cha-con thể hiện được bằng hierarchy. |
| `POST /orders` | `POST /createOrder` | Method đã nói lên hành động tạo. |

Một số quy ước bổ sung:

- Dùng chữ thường và dấu gạch nối (`/order-items`) hoặc gạch dưới, miễn là thống nhất toàn hệ thống.
- Không thêm dấu `/` ở cuối URI nếu không cần; nếu có, hãy chọn một quy ước và giữ nguyên.
- Định danh nên **opaque** với client. Đừng để client suy ra ý nghĩa từ `/orders/42`; hôm nay 42 là số, mai có thể là UUID.
- Query parameter dùng cho filtering, sorting, pagination, không dùng để định danh resource.
- Với hành động không map tự nhiên vào CRUD, có thể dùng action endpoint như `POST /orders/42/cancel`. Đây là giải pháp thực dụng, không phải REST thuần, nhưng rõ ràng hơn việc nhồi mọi thứ vào `POST /orders/42` với một trường `action`.

---

## Method và CRUD

Ánh xạ method với CRUD là quy ước phổ biến nhất, nhưng không phải toàn bộ câu chuyện. Bảng dưới đây là baseline:

| Thao tác | Method | URI | Response thành công |
| :--- | :--- | :--- | :--- |
| Tạo mới | `POST` | `/orders` | `201 Created` kèm `Location` |
| Đọc một | `GET` | `/orders/{id}` | `200 OK` |
| Đọc danh sách | `GET` | `/orders` | `200 OK` |
| Thay thế toàn phần | `PUT` | `/orders/{id}` | `200 OK` hoặc `204 No Content` |
| Cập nhật một phần | `PATCH` | `/orders/{id}` | `200 OK` hoặc `204 No Content` |
| Xóa | `DELETE` | `/orders/{id}` | `204 No Content` |
| Hành động đặc thù | `POST` | `/orders/{id}/cancel` | `200 OK` hoặc `202 Accepted` |

Ba lưu ý quan trọng:

- `PUT` thay thế toàn bộ representation. Nếu client chỉ gửi một trường, các trường còn lại có thể bị xóa hoặc reset tùy server. Đừng dùng `PUT` cho cập nhật một phần.
- `PATCH` không mặc định idempotent. Nếu patch document chứa phép toán tương đối, retry có thể sai. Dùng `If-Match` để bảo vệ.
- `POST` không idempotent. Với thao tác tạo mới hoặc thanh toán, cần cơ chế idempotency riêng.

---

## Status Code

Status code là hợp đồng. Một API trả sai mã sẽ làm client, proxy, monitoring và retry logic hiểu sai. Bảng chọn nhanh:

| Tình huống | Mã nên dùng |
| :--- | :--- |
| Tạo mới thành công | `201 Created` + `Location` |
| Xử lý bất đồng bộ | `202 Accepted` |
| Thành công, không có body | `204 No Content` |
| Request sai cú pháp | `400 Bad Request` |
| Chưa xác thực | `401 Unauthorized` |
| Đã xác thực nhưng thiếu quyền | `403 Forbidden` |
| Resource không tồn tại | `404 Not Found` |
| Xung đột phiên bản hoặc trạng thái | `409 Conflict` |
| Precondition không thỏa | `412 Precondition Failed` |
| Dữ liệu sai nghiệp vụ | `422 Unprocessable Content` |
| Vượt rate limit | `429 Too Many Requests` |
| Lỗi server không mong đợi | `500 Internal Server Error` |
| Tạm thời không sẵn sàng | `503 Service Unavailable` + `Retry-After` |

Nguyên tắc: **4xx là lỗi do client, 5xx là lỗi do server**. Đừng trả `500` cho một request thiếu trường bắt buộc, và đừng trả `400` cho một lỗi database.

---

## Versioning

REST không quy định cách đánh version. Có ba chiến lược phổ biến:

| Chiến lược | Ví dụ | Ưu điểm | Nhược điểm |
| :--- | :--- | :--- | :--- |
| **URI path** | `/v1/orders` | Rõ ràng, dễ cache, dễ route, dễ nhìn thấy trong log | URI thay đổi khi lên version lớn |
| **Header** | `Accept: application/vnd.example.v1+json` | URI ổn định, tách version khỏi định danh | Khó thấy, khó cache, tooling kém hơn |
| **Query** | `/orders?version=1` | Dễ thêm, không đổi path | Không đẹp, dễ bị bỏ quên, cache phức tạp |

Với public API, **major version trong URI path** là lựa chọn phổ biến nhất vì dễ hiểu và dễ vận hành. Google API Improvement Proposal AIP-185 yêu cầu major version trong path (`v1`, không phải `v1.0`). Microsoft Azure Architecture Center liệt kê URI, query và header/media type, kèm lưu ý URI/query thân thiện với cache hơn header/media type.

Ba nguyên tắc quan trọng hơn việc chọn cách nào:

- **Đừng version quá sớm.** Version là lời hứa về tương thích; nếu chưa có client bên ngoài, hãy tiến hóa API một cách tương thích ngược.
- **Chỉ tăng major version khi có breaking change.** Thêm trường mới thường không phá vỡ client; đổi tên, xóa trường hoặc đổi ngữ nghĩa mới là breaking.
- **Ghi rõ chính sách hỗ trợ.** Version cũ sẽ bị bỏ khi nào, thông báo ra sao, có thời gian chuyển đổi bao lâu.

---

## Pagination, Filtering và Sorting

Collection lớn không thể trả hết trong một response. Có hai mô hình pagination:

| Mô hình | Ví dụ | Ưu điểm | Nhược điểm |
| :--- | :--- | :--- | :--- |
| **Offset/Limit** | `?limit=25&offset=50` | Đơn giản, dễ hiểu, dễ nhảy trang | Không ổn định khi dữ liệu thay đổi; offset lớn chậm |
| **Cursor/Token** | `?page_size=25&page_token=abc` | Ổn định, hiệu quả với dữ liệu lớn | Không nhảy trang tùy ý; token opaque |

Với API công khai hoặc dữ liệu thay đổi liên tục, cursor/token thường tốt hơn. Google AIP-158 yêu cầu collection trả về `page_size`, `page_token` và `next_page_token`, trong đó token phải opaque với client. Nếu dùng offset, hãy ghi rõ hành vi khi dữ liệu thay đổi giữa các trang.

Filtering và sorting nên dùng query parameter, có schema rõ ràng:

```http
GET /orders?status=paid&created_from=2026-01-01&sort=-created_at&limit=25
```

- Chỉ cho phép filter trên các trường được whitelist; không ghép chuỗi trực tiếp vào SQL.
- Quy ước dấu `-` cho descending (`sort=-created_at`) là phổ biến nhưng không phải chuẩn.
- Nếu có nhiều điều kiện phức tạp, có thể dùng một tham số `filter` với grammar riêng như Google AIP-160, hoặc nhiều tham số riêng lẻ như Microsoft Azure. Chọn một kiểu và tài liệu hóa grammar.

---

## Error Response

Một body lỗi tốt phải trả lời được ba câu: **loại lỗi là gì**, **xảy ra ở đâu**, và **làm sao để sửa**. Chuẩn phổ biến nhất là **Problem Details** trong RFC 9457, với media type `application/problem+json`.

```json
{
  "type": "https://api.example.com/problems/out-of-stock",
  "title": "Out of stock",
  "status": 409,
  "detail": "Product 42 has only 2 items left.",
  "instance": "/orders/1234",
  "trace_id": "4f8c2a1e"
}
```

| Trường | Ý nghĩa |
| :--- | :--- |
| `type` | URI định danh loại lỗi; nên trỏ tới tài liệu mô tả. |
| `title` | Mô tả ngắn, ổn định, dành cho con người. |
| `status` | Status code HTTP, phải khớp với response. |
| `detail` | Giải thích cụ thể cho lần lỗi này. |
| `instance` | URI của request hoặc đối tượng gây lỗi. |
| trường mở rộng | Ví dụ `errors`, `trace_id`, `retry_after`; RFC cho phép thêm. |

Ba lỗi thường gặp:

- Trả body lỗi khác nhau cho từng endpoint, khiến client phải viết nhiều parser.
- Trả stack trace hoặc thông tin nội bộ, tạo rủi ro bảo mật.
- Trả `200` kèm `{"success": false}`. Hãy để status code làm việc của nó.

---

## Idempotency

`POST` không idempotent, nên retry có thể tạo bản ghi trùng. Với thanh toán, đặt hàng hoặc gửi email, đây là lỗi nghiêm trọng. Giải pháp phổ biến là **Idempotency-Key**.

Luồng cơ bản:

1. Client sinh một khóa duy nhất cho mỗi thao tác logic, thường là UUID.
2. Client gửi `Idempotency-Key: <uuid>` kèm request.
3. Server lưu khóa cùng kết quả trong một khoảng thời gian (ví dụ 24 giờ).
4. Nếu nhận lại cùng khóa với cùng payload, server trả lại kết quả cũ thay vì xử lý lại.
5. Nếu cùng khóa nhưng payload khác, server trả `409 Conflict` để tránh nhầm lẫn.

Header này đang được thảo luận trong IETF draft `draft-ietf-httpapi-idempotency-key-header`, chưa phải chuẩn cuối. Dù vậy, cơ chế đã được dùng rộng rãi. Lưu ý rằng idempotency key không thay thế ràng buộc dữ liệu ở database; nó chỉ bảo vệ lớp API khỏi retry trùng.

---

## Caching

Caching là cách rẻ nhất để tăng hiệu năng, nhưng cũng là nguồn lỗi khó debug nhất. Baseline cho RESTful API:

- `GET` nên trả `ETag` hoặc `Last-Modified` để hỗ trợ conditional request.
- Response công khai có thể dùng `Cache-Control: public, max-age=300`.
- Response chứa dữ liệu người dùng phải dùng `private` hoặc `no-store`.
- Nếu response thay đổi theo `Accept`, gửi `Vary: Accept`.
- Sau thao tác ghi, URI liên quan nên được vô hiệu hóa cache (qua `ETag` mới hoặc `Cache-Control` phù hợp).

Đừng cache `GET` có side effect. Nếu một endpoint thay đổi dữ liệu, nó không nên là `GET`, bất kể tên gọi là gì.

---

## Ranh giới: chuẩn, khuyến nghị và thói quen

| Quy ước | Mức độ | Ghi chú |
| :--- | :--- | :--- |
| Ngữ nghĩa `GET`/`PUT`/`DELETE`, safe/idempotent | Chuẩn IETF | RFC 9110; vi phạm sẽ phá vỡ cache, proxy, retry. |
| Status code và lớp lỗi | Chuẩn IETF | RFC 9110; ý nghĩa đã được chuẩn hóa. |
| `Problem Details` | Chuẩn IETF | RFC 9457; không bắt buộc nhưng là định dạng lỗi phổ biến nhất. |
| Conditional request, `ETag`, `Cache-Control` | Chuẩn IETF | RFC 9110/9111. |
| Danh từ số nhiều, cấu trúc URI phân cấp | Thói quen cộng đồng | Không có RFC; hữu ích vì dễ đoán. |
| URI versioning | Thói quen/vendor | Phổ biến nhưng không bắt buộc; Google AIP khuyến nghị major version trong path. |
| `page_size`/`page_token` | Vendor guideline | Google AIP-158; nhiều API khác dùng `limit`/`offset`. |
| `Idempotency-Key` | Draft/vendor | Chưa phải chuẩn cuối; hữu ích cho `POST` có rủi ro trùng. |

---

## Tổng kết

- REST không quy định chi tiết thiết kế; quy ước đến từ chuẩn, vendor và cộng đồng.
- URI nên định danh resource bằng danh từ; method nên phản ánh hành động; status code phải trung thực.
- Versioning, pagination, error format và idempotency là những quyết định kiến trúc, không chỉ là chi tiết trình bày.
- Hãy chọn một bộ quy ước, viết thành tài liệu nội bộ, và giữ nhất quán; nhất quán quan trọng hơn "đúng chuẩn" trong nhiều dự án.
- Phân biệt rõ đâu là ràng buộc kỹ thuật và đâu là sở thích; đừng biến một bài blog thành luật.

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html) | Định dạng lỗi chuẩn |
| [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) | Method, status code, conditional request |
| [Google API Improvement Proposals](https://google.aip.dev/) | Resource naming, versioning, pagination, filtering |
| [Microsoft Azure Architecture Center: API design](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design) | Quy ước URI, method, versioning, pagination |
| [REST API Tutorial: Resource Naming](https://restfulapi.net/resource-naming/) | Quy ước đặt tên resource |
| [IETF draft: Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/html/draft-ietf-httpapi-idempotency-key-header) | Cơ chế idempotency cho `POST`/`PATCH` |

---

## Liên quan

* [Nền tảng HTTP của RESTful API](./03_http_foundation.md) — cùng trục **ngữ nghĩa đến quy ước**: bài kia giải thích luật của HTTP, bài này áp dụng vào thiết kế API cụ thể.
* [Trade-off và Giới hạn của RESTful API](./06_tradeoffs.md) — cùng câu hỏi **thiết kế nào phù hợp bài toán nào**: quy ước chỉ có nghĩa khi đặt trong bối cảnh Trade-off giữa REST và các lựa chọn khác.

---

[← Back to README](README.md)
