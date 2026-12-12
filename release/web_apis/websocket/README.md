# WebSocket: Kết nối Song công Thời gian thực

WebSocket là một giao thức và API cho phép client và server mở một kênh **song công (full-duplex)**, thường trên một kết nối TCP duy nhất, sau một lần bắt tay HTTP Upgrade. Khác với mô hình request/response của HTTP, sau khi kết nối được thiết lập, cả hai phía có thể gửi message bất kỳ lúc nào mà không cần khởi tạo một request mới. WebSocket ra đời để giải quyết bài toán thời gian thực mà polling và long polling không giải quyết tốt: chat, cộng tác trực tuyến, dashboard, game nhiều người chơi và thông báo tức thời. Bộ tài liệu này đi từ động lực ra đời, giao thức bắt tay và khung dữ liệu, tới cách vận hành, bảo mật, scale ngang và Trade-off trong thực tế.

---

## WebSocket là gì và Vì sao nó Tồn tại

Bài mở đầu đặt WebSocket vào bối cảnh HTTP vốn không giữ kết nối và không cho server chủ động đẩy dữ liệu. Từ polling, long polling, Comet đến các giải pháp plug-in thời kỳ đầu, tài liệu giải thích vì sao một giao thức chuẩn cho kênh song công là cần thiết, WebSocket được chuẩn hóa qua RFC 6455 năm 2011 như thế nào, và nó thực sự cung cấp gì. Bạn cũng sẽ thấy rõ những gì WebSocket **không** giải quyết: xác thực, reconnect, routing, caching hay ngữ nghĩa message đều phải do ứng dụng xây dựng. [Xem chi tiết WebSocket là gì và Vì sao nó Tồn tại](./01_what_is_websocket.md).

---

## Giao thức: Bắt tay, Khung dữ liệu và Kết nối

Bài thứ hai đi vào cơ chế ở mức bit và byte: HTTP Upgrade với `Sec-WebSocket-Key`/`Sec-WebSocket-Accept`, cấu trúc frame với FIN, opcode, mask và payload length, quy tắc client phải mask dữ liệu, fragmentation, các control frame Ping/Pong/Close, subprotocol và extension như `permessage-deflate`. Tài liệu cũng giải thích `wss://`, WebSocket trên HTTP/2 (RFC 8441) và HTTP/3 (RFC 9220), cùng những hệ quả cho proxy và load balancer. [Xem chi tiết Giao thức WebSocket](./02_protocol_and_handshake.md).

---

## WebSocket trong Thực tế: Vận hành, Bảo mật và Trade-off

Giao thức chỉ cho bạn khung dữ liệu; phần khó nằm ở ứng dụng. Bài cuối trình bày browser API và các sự kiện, xác thực qua cookie/token/subprotocol/first message, kiểm tra Origin, WSS, heartbeat, reconnect với exponential backoff, backpressure, sticky session và pub/sub để scale ngang. Tài liệu cũng chỉ ra khi nào WebSocket là lựa chọn sai, ví dụ CRUD request/response, server push một chiều, RPC nội bộ hoặc truyền media peer-to-peer giữa các trình duyệt, và tổng kết Trade-off giữa độ trễ thấp với độ phức tạp vận hành. [Xem chi tiết WebSocket trong Thực tế](./03_practice_and_tradeoffs.md).

---

[← Quay lại Web APIs](../README.md)
