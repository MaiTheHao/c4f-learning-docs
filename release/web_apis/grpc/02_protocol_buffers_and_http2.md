# Protocol Buffers và HTTP/2: Nền tảng của gRPC

## Table of Contents

- [Protocol Buffers: hợp đồng và dữ liệu nhị phân](#protocol-buffers-hợp-đồng-và-dữ-liệu-nhị-phân)
- [Serialization và schema evolution](#serialization-và-schema-evolution)
- [HTTP/2: transport của gRPC](#http2-transport-của-grpc)
- [Streaming và vòng đời RPC](#streaming-và-vòng-đời-rpc)
- [Deadline, metadata và status code](#deadline-metadata-và-status-code)
- [gRPC-Web và transcoding](#grpc-web-và-transcoding)
- [Tổng kết](#tổng-kết)
- [Nguồn tham khảo](#nguồn-tham-khảo)
- [Liên quan](#liên-quan)

---

## Protocol Buffers: hợp đồng và dữ liệu nhị phân

**Protocol Buffers** là một cơ chế trung lập về ngôn ngữ và nền tảng để serialization dữ liệu có cấu trúc. Trong gRPC, nó đóng hai vai trò:

1. **IDL**: định nghĩa service, method, request và response trong file `.proto`.
2. **Wire format**: mã hóa message thành chuỗi byte nhị phân để truyền qua mạng.

Một định nghĩa service mô tả hợp đồng:

```protobuf
service OrderService {
  rpc GetOrder(GetOrderRequest) returns (Order);
  rpc WatchOrders(WatchOrdersRequest) returns (stream Order);
}

message GetOrderRequest {
  string id = 1;
}

message Order {
  string id = 1;
  string status = 2;
}
```

Các con số `1`, `2` là **field number**, không phải giá trị mặc định. Chúng là định danh của trường trên wire format. Field number từ `1` đến `536.870.911`, trong đó `19000-19999` được dành riêng cho Protocol Buffers. Field number không được thay đổi sau khi message đã được dùng, vì thay đổi sẽ phá vỡ khả năng đọc dữ liệu cũ.

So với JSON, protobuf:

- Nhỏ hơn vì không lặp lại tên trường.
- Parse nhanh hơn vì định dạng nhị phân có cấu trúc.
- Có kiểu mạnh và sinh code tự động.
- Khó đọc trực tiếp bằng mắt, cần tooling để decode.

---

## Serialization và schema evolution

Protobuf mã hóa mỗi trường thành một **tag** gồm field number và wire type, theo sau là payload. Nhờ field number, parser có thể bỏ qua các trường nó không biết, điều này cho phép tiến hóa schema theo hướng tương thích:

- **Thêm trường mới** với field number mới là thay đổi tương thích; client cũ bỏ qua trường đó.
- **Xóa trường** nên dùng `reserved` để không ai tái sử dụng field number hoặc tên.
- **Không đổi kiểu** của trường đã có, vì dữ liệu cũ có thể không đọc được.
- **Không tái sử dụng** field number đã xóa.
- **Không đổi tên** trường nếu đang dùng JSON mapping hoặc reflection.

Ví dụ đánh dấu trường đã xóa:

```protobuf
message Order {
  reserved 3, 4;
  reserved "legacy_status";

  string id = 1;
  string status = 2;
}
```

Schema evolution là một trong những lợi ích lớn nhất của gRPC, nhưng nó chỉ hoạt động nếu đội ngũ tuân thủ quy tắc. Một thay đổi phá vỡ schema có thể làm client cũ nhận dữ liệu sai hoặc crash, và lỗi thường chỉ xuất hiện ở production.

---

## HTTP/2: transport của gRPC

gRPC dùng HTTP/2 làm transport, không phải HTTP/1.1. HTTP/2 cung cấp những thứ gRPC cần:

| Tính năng HTTP/2 | Lợi ích cho gRPC |
| :--- | :--- |
| **Binary framing** | Truyền frame nhị phân hiệu quả, không cần parse text. |
| **Multiplexing** | Nhiều RPC cùng chạy trên một kết nối TCP, không bị head-of-line blocking ở tầng HTTP. |
| **HPACK header compression** | Giảm overhead của metadata lặp lại. |
| **Flow control** | Kiểm soát lượng dữ liệu giữa client và server. |
| **Streaming** | Hỗ trợ stream một chiều và hai chiều. |
| **Trailers** | Gửi status và metadata sau khi stream kết thúc. |

Mỗi RPC tương ứng với một **HTTP/2 stream**. Message gRPC được đóng gói trong frame HTTP/2 với một header nhỏ (compression flag và độ dài message), rồi chia thành các DATA frame. Metadata đi trong HEADERS; trạng thái cuối cùng đi trong trailers.

HTTP/2 giải quyết vấn đề head-of-line của HTTP/1.1 ở tầng ứng dụng: một RPC chậm không chặn các RPC khác trên cùng kết nối. Tuy nhiên, nếu transport bên dưới là TCP, mất gói vẫn có thể ảnh hưởng đến toàn bộ kết nối; HTTP/3 trên QUIC giải quyết vấn đề này ở tầng transport, nhưng gRPC over HTTP/3 chưa phổ biến bằng HTTP/2.

---

## Streaming và vòng đời RPC

Một RPC trong gRPC có vòng đời rõ ràng:

1. Client tạo call và gửi **initial metadata**.
2. Client gửi request message (hoặc nhiều message nếu client streaming).
3. Server xử lý và gửi response message (hoặc nhiều message nếu server streaming).
4. Một bên **half-close** để báo không gửi thêm message.
5. Server gửi **status** và **trailing metadata**.
6. Call kết thúc; client nhận status.

Với bốn kiểu RPC:

- **Unary**: một request, một response.
- **Server streaming**: một request, nhiều response; server đóng stream khi xong.
- **Client streaming**: nhiều request, một response; client half-close sau khi gửi hết.
- **Bidirectional**: cả hai bên gửi nhiều message độc lập; thứ tự trong mỗi chiều được giữ, nhưng hai chiều không đồng bộ.

gRPC đảm bảo thứ tự message trong một RPC. Nó không đảm bảo thứ tự giữa các RPC khác nhau. Hủy một call sẽ hủy stream tương ứng; server cần xử lý cancellation để giải phóng tài nguyên.

---

## Deadline, metadata và status code

**Deadline** là thời hạn tối đa cho một call. Client nên luôn đặt deadline, vì một call không có deadline có thể treo vô hạn khi server hoặc mạng gặp sự cố. Deadline được truyền qua HTTP/2 và server có thể dùng nó để hủy công việc. Khi hết hạn, client nhận `DEADLINE_EXCEEDED`; server thấy `CANCELLED`.

**Metadata** là các cặp key-value đi kèm call, tương tự header HTTP. Chúng dùng cho:

- Authorization token.
- Trace ID, correlation ID.
- Tenant ID, locale, feature flag.
- Thông tin phiên.

Quy ước: key là ASCII, không phân biệt hoa thường, không bắt đầu bằng `grpc-`; key nhị phân kết thúc bằng `-bin`. Metadata không dùng để chở payload lớn.

**Status code** của gRPC là một bộ mã riêng, không dùng trực tiếp HTTP status. Mỗi RPC trả về một code và message:

| Mã | Tên | Ý nghĩa điển hình |
| :--- | :--- | :--- |
| `0` | `OK` | Thành công. |
| `1` | `CANCELLED` | Call bị hủy, thường do client. |
| `2` | `UNKNOWN` | Lỗi không xác định. |
| `3` | `INVALID_ARGUMENT` | Tham số sai. |
| `4` | `DEADLINE_EXCEEDED` | Hết deadline. |
| `5` | `NOT_FOUND` | Không tìm thấy. |
| `6` | `ALREADY_EXISTS` | Đã tồn tại. |
| `7` | `PERMISSION_DENIED` | Không có quyền. |
| `8` | `RESOURCE_EXHAUSTED` | Hết tài nguyên hoặc quota. |
| `9` | `FAILED_PRECONDITION` | Trạng thái không hợp lệ. |
| `10` | `ABORTED` | Xung đột, thường do concurrency. |
| `11` | `OUT_OF_RANGE` | Giá trị ngoài phạm vi. |
| `12` | `UNIMPLEMENTED` | Chưa hỗ trợ. |
| `13` | `INTERNAL` | Lỗi nội bộ. |
| `14` | `UNAVAILABLE` | Tạm thời không sẵn sàng; có thể retry. |
| `15` | `DATA_LOSS` | Mất dữ liệu. |
| `16` | `UNAUTHENTICATED` | Chưa xác thực. |

Không phải mã nào cũng nên retry. `UNAVAILABLE` và đôi khi `RESOURCE_EXHAUSTED` có thể retry; `INVALID_ARGUMENT` thì không.

---

## gRPC-Web và transcoding

Trình duyệt không cho phép JavaScript truy cập frame và trailer của HTTP/2, nên gRPC thuần không gọi trực tiếp từ browser. Có hai giải pháp:

**gRPC-Web** dùng một proxy chuyển đổi giữa giao thức gRPC-Web của browser và gRPC thật ở backend. gRPC-Web hỗ trợ unary và server streaming; client streaming và bidirectional streaming thường không được hỗ trợ vì browser không expose đủ điều khiển HTTP/2. Server streaming có thể cần chế độ `grpcwebtext` tùy implementation, vì chế độ binary không phải lúc nào cũng hỗ trợ đầy đủ. Đây là lựa chọn khi cần gọi gRPC từ web mà vẫn giữ hợp đồng protobuf.

**JSON transcoding** cho phép gRPC service nhận request HTTP/JSON và trả JSON, thông qua annotation trong `.proto` hoặc một gateway. Cách này hữu ích cho public API hoặc client không hỗ trợ gRPC, nhưng làm mất một phần lợi ích về hiệu năng và streaming.

Cả hai đều là cầu nối, không phải gRPC native. Nếu client là trình duyệt và cần song công thật sự, WebSocket có thể phù hợp hơn; nếu chỉ cần gọi RPC đơn giản, REST/JSON có thể đơn giản hơn gRPC-Web.

---

## Tổng kết

- Protocol Buffers định nghĩa hợp đồng và mã hóa nhị phân; field number là chìa khóa của schema evolution.
- HTTP/2 cung cấp multiplexing, header compression, flow control và streaming cho gRPC.
- Mỗi RPC có vòng đời metadata, message, half-close, status và trailing metadata.
- Deadline và status code là phần bắt buộc của vận hành gRPC, không phải tùy chọn.
- gRPC-Web và JSON transcoding mở đường cho browser và client HTTP, nhưng có giới hạn về streaming và hiệu năng.
- Hiểu protobuf và HTTP/2 là điều kiện để debug gRPC ở mức sâu hơn "call bị lỗi".

---

## Nguồn tham khảo

| Nguồn | Nội dung sử dụng |
| :--- | :--- |
| [Protocol Buffers: Overview](https://protobuf.dev/overview/) | IDL, serialization, schema |
| [Protocol Buffers: Encoding](https://protobuf.dev/programming-guides/encoding/) | Wire format, field number, wire type |
| [gRPC: Core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/) | Channel, metadata, deadline, streaming |
| [gRPC: Deadlines](https://grpc.io/docs/guides/deadlines/) | Deadline và cancellation |
| [gRPC: Status Codes](https://grpc.io/docs/guides/status-codes/) | Bộ mã trạng thái |
| [gRPC-Web Protocol](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-WEB.md) | Giới hạn của gRPC-Web |
| [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html) | Multiplexing, HPACK, flow control |

---

## Liên quan

* [gRPC là gì và Vì sao nó Tồn tại](./01_what_is_grpc.md) — cùng trục **mô hình đến nền tảng**: bài kia giải thích gRPC là gì, bài này mổ xẻ protobuf và HTTP/2.
* [gRPC trong Thực tế: Streaming, Vận hành và Trade-off](./03_practice_and_tradeoffs.md) — cùng câu hỏi **nền tảng được vận hành thế nào**: hiểu deadline và status code ở đây là điều kiện để xử lý lỗi và scale ở bài kia.

---

[← Back to README](README.md)
