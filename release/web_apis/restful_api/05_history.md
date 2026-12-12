# Lịch sử RESTful API: Từ Web Nguyên thủy đến Hiện đại

## Table of Contents

- [Trước REST: Web nguyên thủy và bài toán mở rộng (1990-1999)](#trước-rest-web-nguyên-thủy-và-bài-toán-mở-rộng-1990-1999)
- [2000: Luận án Fielding và tên gọi REST](#2000-luận-án-fielding-và-tên-gọi-rest)
- [2000-2005: SOAP, các đặc tả WS và hai con đường](#2000-2005-soap-các-đặc-tả-ws-và-hai-con-đường)
- [2005-2010: Web 2.0, AJAX, JSON và Rails](#2005-2010-web-20-ajax-json-và-rails)
- [2008-2012: Richardson Maturity Model và nhãn RESTful](#2008-2012-richardson-maturity-model-và-nhãn-restful)
- [2011-2016: OpenAPI, microservices, GraphQL và gRPC](#2011-2016-openapi-microservices-graphql-và-grpc)
- [2014-2022: Chuẩn hóa lại HTTP](#2014-2022-chuẩn-hóa-lại-http)
- [2020s: REST có chết không?](#2020s-rest-có-chết-không)
- [Tổng kết: ba lớp lịch sử](#tổng-kết-ba-lớp-lịch-sử)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## Trước REST: Web nguyên thủy và bài toán mở rộng (1990-1999)

Web khởi đầu bằng một giao thức rất đơn giản. **HTTP/0.9**, được dùng từ khoảng năm 1990, chỉ truyền dữ liệu thô qua một kết nối: client gửi một dòng yêu cầu, server trả nội dung, không có header, không có status code, không có content type. Khi Web lớn lên, cách làm này nhanh chóng bộc lộ giới hạn: không phân biệt được định dạng, không mô tả được lỗi, không hỗ trợ cache hay content negotiation.

Năm 1993, **CGI** xuất hiện và cho phép máy chủ gọi các chương trình bên ngoài để sinh nội dung động. Đây là bước ngoặt: Web không còn chỉ phục vụ tài liệu tĩnh, mà có thể chạy logic phía server. Tuy nhiên, CGI vẫn là mô hình "trang" (page-oriented): mỗi tương tác tạo ra một trang mới, không có khái niệm API ổn định cho máy đọc.

Tháng 5 năm 1996, **HTTP/1.0** được công bố trong RFC 1945, bổ sung header, status code và content type. Tháng 1 năm 1997, **HTTP/1.1** ra đời trong RFC 2068, rồi được sửa đổi trong RFC 2616 vào tháng 6 năm 1999. HTTP/1.1 thêm kết nối bền, chunked transfer, cache và nhiều cơ chế khác, tạo nền tảng cho Web quy mô lớn.

Song song, nhu cầu gọi hàm từ xa qua Web bắt đầu xuất hiện. Năm 1998, **XML-RPC** do Dave Winer và UserLand phát triển, dùng HTTP `POST` với body XML chứa `methodCall` và `methodResponse`. Mục tiêu rất thực dụng: dễ hiểu, dễ triển khai, và thân thiện với firewall vì chỉ cần nhìn thấy `POST` với `Content-Type: text/xml`. XML-RPC là tổ tiên trực tiếp của SOAP.

Đến cuối thập niên 1990, Web đã có đủ thành phần của một hệ phân tán toàn cầu: trình duyệt, máy chủ, proxy, cache, DNS, và các tổ chức độc lập cùng tham gia. Nhưng nó vẫn thiếu một mô hình kiến trúc rõ ràng để giải thích vì sao những thành phần này phối hợp được, và để hướng dẫn các quyết định thiết kế tiếp theo. Khoảng trống đó là lý do luận án của Fielding ra đời.

---

## 2000: Luận án Fielding và tên gọi REST

Năm 2000, Roy Fielding bảo vệ luận án tiến sĩ tại Đại học California, Irvine với tiêu đề *Architectural Styles and the Design of Network-based Software Architectures*. Ông không phải người ngoài cuộc: ông là một trong những tác giả của HTTP/1.1 và đặc tả URI, đồng thời tham gia phát triển Apache HTTP Server. Chính vì vậy, luận án không phải một đề xuất lý thuyết suông; nó là nỗ lực hệ thống hóa những nguyên tắc đã giúp Web vận hành.

Chương 5 giới thiệu **Representational State Transfer** như một **Architectural Style** cho các hệ phân tán hypermedia. Fielding không phát minh ra một giao thức mới. Ông mô tả lại kiến trúc đã tồn tại, chỉ ra những ràng buộc nào đã tạo ra các tính chất tốt của Web, và đặt tên cho tập ràng buộc đó. Đây là điểm thường bị hiểu sai: REST là **mô hình mô tả** một kiến trúc đã thành công, không phải một sản phẩm được tung ra thị trường.

Sáu ràng buộc của REST là Client-Server, Stateless, Cache, Uniform Interface, Layered System và Code-on-Demand tùy chọn. Uniform Interface gồm bốn ràng buộc con, trong đó **HATEOAS** là ràng buộc khó nhất và cũng bị bỏ qua nhiều nhất. Fielding nhấn mạnh rằng REST được thiết kế cho các ứng dụng mạng sống lâu, trải qua nhiều tổ chức; các ràng buộc đánh đổi hiệu quả ngắn hạn lấy khả năng tiến hóa dài hạn.

Năm 2000 cũng là năm SOAP 1.1 được công bố dưới dạng W3C Note. Hai tài liệu ra đời gần như cùng lúc, nhưng đại diện cho hai cách nhìn khác nhau về tích hợp hệ thống: một bên là RPC/XML với hợp đồng chặt, một bên là hypermedia/HTTP với giao diện thống nhất. Lịch sử sau đó là cuộc đối thoại, và đôi khi là cuộc chiến, giữa hai cách nhìn này.

---

## 2000-2005: SOAP, các đặc tả WS và hai con đường

**SOAP 1.1** được công bố ngày 8 tháng 5 năm 2000 dưới dạng W3C Note, với sự tham gia của DevelopMentor, IBM, Lotus, Microsoft và UserLand. SOAP định nghĩa một **XML envelope** chứa header và body, cùng các quy tắc encoding và một quy ước RPC tùy chọn. Về mặt đặc tả, đây là một mô hình thông điệp XML; nhưng cách nó được dùng phổ biến nhất lại là RPC: gọi một thủ tục từ xa, nhận kết quả trong envelope.

**WSDL 1.1** ra đời tháng 3 năm 2001, bổ sung ngôn ngữ mô tả giao diện dịch vụ: endpoint, message, portType, binding. Với WSDL, client có thể sinh stub tự động từ mô tả dịch vụ. **UDDI** xuất hiện năm 2000 như một registry để đăng ký và tìm kiếm dịch vụ. Bộ ba SOAP, WSDL, UDDI tạo thành mô hình "publish, find, bind" đầy đủ cho điện toán dịch vụ.

Năm 2003, **SOAP 1.2** trở thành W3C Recommendation. Điểm đáng chú ý là SOAP 1.2 chủ động đẩy các vấn đề như reliability, security, correlation, routing và message exchange pattern ra khỏi phần lõi, để chúng được định nghĩa bởi các đặc tả mở rộng. Cách thiết kế này sinh ra họ đặc tả `WS-*`, gồm WS-Addressing, WS-ReliableMessaging, WS-Security, WS-Policy và nhiều đặc tả khác. Mỗi đặc tả giải quyết một vấn đề thật, nhưng tổng thể trở nên rất phức tạp.

Cái giá của mô hình SOAP/`WS-*` trong thực tế:

- **Payload phình to**: XML envelope, namespace, encoding và header lặp lại làm tăng kích thước thông điệp.
- **Coupling chặt**: WSDL mô tả từng operation; client sinh stub từ hợp đồng, nên thay đổi giao diện dễ phá vỡ client.
- **Khó cache và khó quan sát**: mọi thứ thường đi qua `POST`, nên HTTP cache, content negotiation và các intermediary mất tác dụng.
- **Tooling nặng**: stack `WS-*` đòi hỏi thư viện, cấu hình và kiến thức chuyên sâu; việc debug trở nên khó hơn.
- **Firewall và SOAPAction**: SOAP 1.1 dùng header `SOAPAction`, và nhiều firewall/proxy không xử lý tốt các thông điệp chỉ khác nhau ở header này.

Cần công bằng với SOAP: nó có những thứ REST không có sẵn, như WS-Security, WS-ReliableMessaging, giao dịch phân tán và hợp đồng hình thức. Trong môi trường doanh nghiệp có yêu cầu tuân thủ cao, SOAP vẫn là lựa chọn hợp lý trong nhiều năm. Nhưng với API công khai trên Internet, mô hình này ngày càng đắt đỏ so với lợi ích.

Trong khi đó, REST tiếp tục được thảo luận trong giới kiến trúc và bắt đầu được các công ty web áp dụng. Không có một "khoảnh khắc REST đánh bại SOAP"; đó là một quá trình chuyển dịch dần dần, diễn ra song song với sự trưởng thành của Web 2.0.

---

## 2005-2010: Web 2.0, AJAX, JSON và Rails

Thuật ngữ **Web 2.0** được phổ biến từ hội nghị Web 2.0 đầu tiên vào tháng 10 năm 2004 và bài viết *What Is Web 2.0?* của Tim O'Reilly tháng 9 năm 2005. Ý tưởng trung tâm là Web như một nền tảng, nơi người dùng tạo nội dung và ứng dụng cập nhật liên tục thay vì tải lại toàn bộ trang.

Tháng 2 năm 2005, Jesse James Garrett đặt tên cho kỹ thuật **AJAX** (Asynchronous JavaScript and XML) trong một bài viết nổi tiếng. AJAX cho phép trình duyệt gửi request nền và cập nhật một phần giao diện mà không reload trang. Đây là cú hích lớn cho API nhẹ: client cần dữ liệu có cấu trúc, không cần cả trang HTML.

**JSON** xuất hiện trên json.org năm 2001, do Douglas Crockford phổ biến như một định dạng trao đổi dữ liệu tối giản dựa trên cú pháp JavaScript. JSON được chuẩn hóa lần đầu trong RFC 4627 năm 2006, sửa đổi năm 2014 và trở thành Internet Standard trong RFC 8259 năm 2017. So với XML, JSON ngắn hơn, dễ đọc hơn với lập trình viên JavaScript, và dễ parse hơn trong trình duyệt. Đó là lý do JSON nhanh chóng thay thế XML trong các public API.

**Ruby on Rails** được trích ra từ Basecamp và phát hành lần đầu năm 2004. Đến phiên bản 1.2 vào tháng 1 năm 2007, Rails đưa **RESTful resource routing** vào làm mặc định, với `map.resources` ánh xạ CRUD sang `GET`, `POST`, `PUT`, `DELETE`. Đây là lần đầu tiên một framework web phổ biến biến REST từ lý thuyết luận án thành thực hành mặc định cho hàng nghìn lập trình viên. Rails không chỉ dạy người ta dùng HTTP method; nó dạy người ta tổ chức ứng dụng quanh resource.

Các công ty như Flickr, del.icio.us, Twitter và Amazon bắt đầu cung cấp API công khai theo phong cách HTTP + JSON. API trở thành sản phẩm, không chỉ là chi tiết kỹ thuật nội bộ. Đến cuối thập kỷ, "REST API" đã trở thành cách gọi mặc định cho public API, dù phần lớn không có hypermedia.

---

## 2008-2012: Richardson Maturity Model và nhãn RESTful

Năm 2008, Leonard Richardson trình bày một mô hình phân loại API theo mức độ tuân thủ REST tại hội nghị QCon. Martin Fowler phổ biến mô hình này trong bài viết năm 2010, và từ đó **Richardson Maturity Model** (RMM) trở thành công cụ quen thuộc để đánh giá API.

| Mức | Đặc điểm | Ví dụ |
| :--- | :--- | :--- |
| **Level 0** | Một endpoint duy nhất, mọi thao tác qua `POST` | SOAP, XML-RPC, API kiểu RPC |
| **Level 1** | Nhiều resource URI, nhưng vẫn dùng một method | `/orders/42` nhưng mọi thao tác là `POST` |
| **Level 2** | Dùng đúng HTTP method và status code | `GET`, `POST`, `PUT`, `DELETE` trên resource URI |
| **Level 3** | Hypermedia điều khiển application state | Response chứa link/form để client khám phá |

Điểm quan trọng: Fowler và Richardson đều nói RMM là **công cụ học tập**, không phải định nghĩa REST. Fielding còn đi xa hơn: Level 3 không phải là "mức cao nhất của REST", mà là **điều kiện tiên quyết** để gọi một API là REST. Theo cách hiểu của Fielding, một API dừng ở Level 2 không phải "REST mức 2"; nó chỉ là HTTP API.

Thực tế công nghiệp chọn Level 2. Đa số API công khai dùng resource URI và HTTP method đúng, nhưng không triển khai hypermedia. Lý do rất thực dụng: client biết trước API, tài liệu OpenAPI mô tả endpoint, tooling sinh code từ schema, và việc đi theo link làm tăng round-trip. HATEOAS có giá trị lý thuyết lớn nhưng chi phí triển khai cao trong các hệ thống có client do chính đội phát triển.

Từ đây, "RESTful" trở thành một nhãn tiếp thị. Nó có thể có nghĩa là "dùng HTTP method đúng", "trả JSON", "có URI đẹp", hoặc "không dùng SOAP". Sự mơ hồ này là nguồn gốc của phần lớn tranh cãi về REST trong thập kỷ tiếp theo.

---

## 2011-2016: OpenAPI, microservices, GraphQL và gRPC

Khi API công khai trở nên phổ biến, vấn đề mới xuất hiện: làm sao mô tả, tài liệu hóa và sinh code cho hàng trăm endpoint một cách nhất quán. Năm 2010, Tony Tam tại Wordnik tạo **Swagger** để tự động hóa tài liệu và SDK; công cụ này được open-source năm 2011. Swagger 2.0 ra đời năm 2014. Năm 2015, SmartBear hiến tặng đặc tả Swagger cho **OpenAPI Initiative** thuộc Linux Foundation; năm 2016, tên được đổi thành **OpenAPI Specification**. OpenAPI 3.0 ra mắt năm 2017, 3.1 năm 2021 và 3.2 năm 2025.

OpenAPI giải quyết một khoảng trống mà REST để lại: REST nói về kiến trúc, không nói về cách mô tả API. OpenAPI cung cấp hợp đồng máy đọc được cho endpoint, schema, tham số và response. Nó không làm API trở nên REST hơn, nhưng làm API dễ tích hợp hơn rất nhiều.

Năm 2014, Martin Fowler và James Lewis công bố bài viết **Microservices**, định nghĩa kiến trúc gồm các dịch vụ triển khai độc lập, giao tiếp qua cơ chế nhẹ, thường là HTTP API. REST trở thành mặc định cho giao tiếp giữa service, nhưng cũng bộc lộ giới hạn: giao tiếp kiểu request/response có thể "chatty", và HTTP/1.1 có overhead lớn khi số lượng service tăng.

Năm 2015 là năm của ba phản ứng công nghệ:

- **HTTP/2** (RFC 7540, tháng 5 năm 2015) giải quyết vấn đề hiệu năng của HTTP/1.1 bằng multiplexing và nén header.
- **gRPC** (công bố tháng 2 năm 2015) tận dụng HTTP/2 và Protocol Buffers để cung cấp RPC nhị phân, có kiểu mạnh, hỗ trợ streaming, phù hợp giao tiếp nội bộ hiệu năng cao.
- **GraphQL** (công bố năm 2015) chuyển quyền kiểm soát truy vấn về phía client, cho phép lấy đúng dữ liệu cần trong một round-trip, giải quyết vấn đề over-fetching và under-fetching của REST.

Cùng thời gian, **API gateway** trở thành hạ tầng chuẩn: Netflix Zuul năm 2013, Amazon API Gateway năm 2015. Gateway đảm nhận routing, xác thực, rate limiting, observability và biến đổi request/response, giúp các service phía sau giữ vai trò đơn giản hơn.

---

## 2014-2022: Chuẩn hóa lại HTTP

Trong khi thực hành API phát triển, nền tảng HTTP cũng được tái cấu trúc. Năm 2014, bộ RFC 7230-7235 thay thế RFC 2616, chia HTTP/1.1 thành các phần nhỏ hơn: message syntax, routing, conditional request, range request, caching, authentication. Cách chia này giúp đặc tả dễ bảo trì hơn, nhưng vẫn gắn chặt ngữ nghĩa với phiên bản HTTP/1.1.

Năm 2022, IETF công bố bộ RFC 9110-9114, một bước tiến quan trọng:

- **RFC 9110** định nghĩa **HTTP Semantics** độc lập với phiên bản giao thức.
- **RFC 9111** định nghĩa **HTTP Caching**.
- **RFC 9112** định nghĩa HTTP/1.1.
- **RFC 9113** định nghĩa HTTP/2.
- **RFC 9114** định nghĩa HTTP/3 trên QUIC.

Cách tổ chức này phản ánh một mô hình "một giao thức HTTP duy nhất, nhiều cách truyền tải". Ngữ nghĩa như method, status code, header và cache không còn phụ thuộc vào phiên bản. Đây là nền tảng lý thuyết chính xác hơn cho RESTful API: cùng một API có thể chạy trên HTTP/1.1, HTTP/2 hoặc HTTP/3 mà không đổi ngữ nghĩa.

Trước đó, năm 2017, JSON trở thành Internet Standard trong RFC 8259. Định dạng dữ liệu phổ biến nhất của RESTful API giờ đây có một chuẩn ổn định, thay vì chỉ là một quy ước.

---

## 2020s: REST có chết không?

Năm 2018, Tim Bray công bố bài viết *Post-REST*, khơi lại tranh luận rằng REST đã lỗi thời và sẽ bị thay thế bởi GraphQL, gRPC hoặc event-driven. Bài viết tạo ra nhiều phản hồi, nhưng dữ liệu khảo sát không ủng hộ luận điểm "REST đã chết".

Khảo sát **State of the API 2025** của Postman, với hơn 5.700 người trả lời, cho thấy REST xuất hiện ở khoảng 93% đội ngũ, webhooks khoảng 50%, WebSockets khoảng 35%, GraphQL khoảng 33%, còn gRPC ở mức thấp hơn đáng kể. Đáng chú ý, SOAP vẫn xuất hiện ở khoảng 25%, một lời nhắc rằng hệ thống doanh nghiệp không biến mất chỉ vì công nghệ mới xuất hiện. Cách đọc đúng là: REST là baseline, còn các style khác là lớp bổ sung cho những nhu cầu cụ thể, không phải sản phẩm thay thế.

GraphQL phù hợp khi client cần kiểm soát hình dạng dữ liệu trả về, khi có nhiều loại client với nhu cầu khác nhau, hoặc khi cần giảm số round-trip trong một đồ thị dữ liệu phức tạp. gRPC phù hợp cho giao tiếp nội bộ hiệu năng cao, streaming và hợp đồng kiểu mạnh giữa nhiều ngôn ngữ. REST vẫn phù hợp cho public API, tích hợp đối tác, tài nguyên có thể cache và các hệ thống cần sự đơn giản, ổn định.

Một xu hướng đáng chú ý là sự trở lại của hypermedia. **htmx** phát hành 1.0 năm 2020, cho phép xây dựng ứng dụng tương tác bằng HTML và hypermedia thay vì SPA + JSON. Đây không phải là REST theo nghĩa API, nhưng nó nhắc lại luận điểm của Fielding: hypermedia có thể là động cơ của application state nếu ta thiết kế đúng.

Đến năm 2026, bức tranh API là **polyglot**: REST/JSON cho public API, GraphQL cho truy vấn do client định hình, gRPC cho RPC nội bộ, event-driven cho xử lý bất đồng bộ. "REST is dead" là một khẩu hiệu tranh luận, không phải mô tả dữ liệu.

---

## Tổng kết: ba lớp lịch sử

Lịch sử REST thường bị kể như một đường thẳng: HTTP ra đời, Fielding định nghĩa REST, REST thắng SOAP, rồi GraphQL/gRPC đến thay thế. Cách kể đó bỏ qua ba lớp chồng lên nhau:

| Lớp | Thời gian | Nội dung |
| :--- | :--- | :--- |
| **Ý tưởng kiến trúc** | 2000 | Fielding mô tả REST như một style cho hệ phân tán hypermedia, với sáu ràng buộc. |
| **Chuẩn hóa giao thức** | 1996-2022 | HTTP/1.0, 1.1, 2, 3 và bộ RFC 9110-9114 định hình ngữ nghĩa ổn định. |
| **Thực hành công nghiệp** | 2005-nay | RESTful API trở thành HTTP + JSON + resource URI, thường dừng ở Level 2. |

Ba lớp này không thay thế nhau. Chúng giải thích vì sao cùng một từ "REST" lại mang nghĩa khác nhau trong luận án, trong tài liệu HTTP và trong một buổi phỏng vấn tuyển dụng. Hiểu lịch sử giúp phân biệt ba câu hỏi: **REST là gì về mặt kiến trúc**, **HTTP vận hành thế nào**, và **ngành công nghiệp đang làm gì**. Trộn ba câu hỏi này là nguồn gốc của phần lớn hiểu lầm.

REST không trở thành mặc định vì nó "thuần khiết" hơn SOAP. Nó trở thành mặc định vì nó khớp với cách Web vốn vận hành: HTTP có sẵn, cache có sẵn, proxy có sẵn, và resource là cách tự nhiên để mô tả dữ liệu. Đó là bài học lớn nhất từ lịch sử: công nghệ thắng không phải công nghệ đẹp nhất, mà là công nghệ giảm ma sát với hạ tầng đang tồn tại.

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [Fielding, luận án tiến sĩ, Chương 5 (2000)](https://roy.gbiv.com/pubs/dissertation/rest_arch_style.htm) | Định nghĩa REST, sáu ràng buộc, bối cảnh kiến trúc Web |
| [Fielding, *REST APIs must be hypertext-driven* (2008)](https://roy.gbiv.com/untangled/2008/rest-apis-must-be-hypertext-driven) | HATEOAS, tranh luận về nhãn REST |
| [RFC 1945: HTTP/1.0 (1996)](https://www.rfc-editor.org/rfc/rfc1945) | Mốc đầu của HTTP có header và status code |
| [RFC 2616: HTTP/1.1 (1999)](https://www.rfc-editor.org/rfc/rfc2616) | Chuẩn HTTP/1.1 được dùng trong hơn một thập kỷ |
| [W3C SOAP 1.1 Note (2000)](https://www.w3.org/TR/2000/NOTE-SOAP-20000508/) | Mô hình SOAP và RPC |
| [W3C WSDL 1.1 Note (2001)](https://www.w3.org/TR/2001/NOTE-wsdl-20010315) | Hợp đồng dịch vụ và sinh stub |
| [RFC 4627 (2006)](https://www.rfc-editor.org/rfc/rfc4627) và [RFC 8259 (2017)](https://www.rfc-editor.org/rfc/rfc8259) | Chuẩn hóa JSON |
| [Fowler, *Richardson Maturity Model* (2010)](https://martinfowler.com/articles/richardsonMaturityModel.html) | Các mức thực hành REST |
| [OpenAPI Initiative](https://www.openapis.org/) | Lịch sử Swagger/OpenAPI |
| [Postman, *State of the API 2025*](https://www.postman.com/state-of-api/2025/) | Dữ liệu adoption REST, GraphQL, gRPC |
| [RFC 9110-9114 (2022)](https://www.rfc-editor.org/rfc/rfc9110.html) | Tái cấu trúc HTTP semantics, caching và các phiên bản |

---

## Liên quan

* [REST là gì và Vì sao nó Tồn tại](./01_what_is_rest.md) — cùng câu hỏi **vì sao REST xuất hiện**: bài kia trình bày động lực kiến trúc, bài này đặt nó vào dòng chảy lịch sử.
* [Trade-off và Giới hạn của RESTful API](./06_tradeoffs.md) — cùng trục **REST trong bối cảnh cạnh tranh**: lịch sử cho thấy các style khác nổi lên để giải quyết áp lực cụ thể, bài kia so sánh trực tiếp các lựa chọn đó.

---

[← Back to README](README.md)
