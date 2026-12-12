# Tổng Quan OOP & Lịch Sử Programming Paradigms

## Table of Contents

- [Vì Sao Phải Có Nhiều Paradigm](#vì-sao-phải-có-nhiều-paradigm)
- [Programming Paradigm Là Gì](#programming-paradigm-là-gì)
- [Các Thời Kỳ Chồng Lấn](#các-thời-kỳ-chồng-lấn)
- [Mỗi Paradigm Giải Quyết Vấn Đề Gì](#mỗi-paradigm-giải-quyết-vấn-đề-gì)
- [Vì Sao Paradigm Mới Không Xóa Bỏ Paradigm Cũ](#vì-sao-paradigm-mới-không-xóa-bỏ-paradigm-cũ)
- [OOP Trong Dòng Tiến Hóa](#oop-trong-dòng-tiến-hóa)
- [Liên quan](#liên-quan)

---

## Vì Sao Phải Có Nhiều Paradigm

Một chương trình cùng lúc tồn tại ở hai dạng: đoạn văn bản mà người viết sửa, và tiến trình đang chạy bên trong máy. Hai dạng này không tự khớp nhau. Khi chương trình chỉ vài chục dòng, người viết giữ được trong đầu ánh xạ giữa dòng lệnh và trạng thái máy. Khi chương trình lên hàng nghìn dòng, ánh xạ đó vỡ, và mọi paradigm từ đó về sau đều là một cách vá lại chỗ vỡ ấy.

Ví dụ rõ nhất là `goto`. Với `goto`, muốn biết chương trình đang ở đâu phải đọc toàn bộ luồng nhảy, vì văn bản không còn tọa độ nào mô tả tiến trình. Structured programming sửa đúng điểm đó: chỉ cho phép các khối lồng nhau, mỗi khối một cửa vào và một cửa ra, nên vị trí thực thi suy ra được từ vị trí trong văn bản.

Các paradigm sau lặp lại cùng một động tác với hướng khác nhau: chúng rút ngắn khoảng cách giữa cách mô tả chương trình và hình dạng thật của vấn đề. Khi cách mô tả cũ không còn mô tả nổi vấn đề mới, một paradigm mới xuất hiện.

---

## Programming Paradigm Là Gì

**Programming paradigm** là một tập ràng buộc về cách phân rã chương trình: cái gì được đặt tên, cái gì được giữ trạng thái, các phần nói chuyện với nhau bằng gì, và việc gắn hành vi xảy ra lúc **Compile-time** hay **Runtime**.

Định nghĩa này cố tình nói về ràng buộc thay vì nói về công cụ. Một paradigm không phải thư viện hay cú pháp; nó là tập luật khiến một số cách viết trở nên tự nhiên và một số loại lỗi trở nên khó xảy ra hơn. Đổi paradigm là đổi loại lỗi ta phải đối mặt, không phải đổi cú pháp ta phải gõ.

Thuật ngữ này vào giới lập trình qua bài giảng Turing của Floyd, và được dùng ở dạng số nhiều ngay từ đầu: các paradigm cùng tồn tại, chứ không kế tục nhau như các giai đoạn lịch sử.

---

## Các Thời Kỳ Chồng Lấn

Mỗi thanh dưới đây bắt đầu từ lúc paradigm đó có hiện thực chạy được và kéo dài đến nay:

```mermaid
gantt
    title Các Paradigm Chồng Lấn Nhau Theo Thời Gian
    dateFormat YYYY
    axisFormat %Y
    todayMarker off
    Machine + Assembly        :asm, 1950, 2026
    Functional                :fp, 1958, 2026
    OOP                       :oop, 1967, 2026
    Structured                :sp, 1968, 2026
    Modular + ADT             :mod, 1972, 2026
    Logic                     :lp, 1972, 2026
    Concurrent + Distributed  :con, 1978, 2026
    Event-driven              :evt, 1980, 2026
    Data-oriented             :dod, 2010, 2026
    AI-assisted               :ai, 2021, 2026
```

Mép trái của mỗi thanh là mốc paradigm đó xuất hiện, và không thanh nào kết thúc. Hình tổng thể là một bậc thang, không phải một dãy nối tiếp: càng về sau càng nhiều paradigm cùng chạy, chứ không phải paradigm cũ bị thay thế.

> [!NOTE]
> Độ dài thanh không đo mức phổ biến. Một paradigm có thể ra đời sớm rồi thu mình trong phạm vi hẹp hàng chục năm trước khi lan ra, và một paradigm phổ biến vẫn có thể chỉ còn được dùng ở một góc của hệ thống.

---

## Mỗi Paradigm Giải Quyết Vấn Đề Gì

| Thời kỳ | Paradigm | Vấn đề khiến nó xuất hiện | Cách nó đóng khoảng cách | Vai trò còn lại đến nay |
| :--- | :--- | :--- | :--- | :--- |
| 1950s | **Machine & Assembly** | Địa chỉ tuyệt đối: chèn một dòng là mọi vị trí lệnh và dữ liệu phải tính lại. | Thay số bằng ký hiệu, để bộ dịch tự tính vị trí và tự dời chỗ khi mã thay đổi. | Nền của mọi tầng biên dịch, vẫn lộ ra trong kernel và hệ nhúng. |
| 1950s | **Functional** | Phép gán và trạng thái biến đổi làm chương trình khó suy luận theo từng phần. | Xem chương trình là hợp thành của các hàm thuần, giá trị không đổi sau khi tạo. | Trở thành bộ tính năng chuẩn trong ngôn ngữ phổ thông. |
| 1960s | **OOP** | Hệ thống gồm nhiều thực thể sống độc lập, vòng đời khác nhau, tương tác liên tục. | Gom trạng thái và hành vi vào một thực thể, gắn hành vi tại **Runtime**. | Mô hình tổ chức chủ đạo của ứng dụng doanh nghiệp. |
| 1960s | **Structured** | `goto` khiến văn bản không còn mô tả được tiến trình đang chạy tới đâu. | Chỉ cho phép khối lồng nhau, một cửa vào và một cửa ra. | Thành chuẩn mực mặc định của mọi ngôn ngữ về sau. |
| 1970s | **Modular + ADT** | Phân rã theo bước xử lý làm một thay đổi thiết kế lan khắp hệ thống. | Che quyết định dễ đổi sau một giao diện, gắn dữ liệu với tập phép toán hợp lệ. | Thành `module`, `package`, `interface` và generic. |
| 1970s | **Logic** | Tri thức viết tay dưới dạng thủ tục: thêm một luật là phải sửa luồng điều khiển. | Khai báo sự thật và luật, để bộ suy diễn tự chọn cách áp dụng. | Còn trong rules engine, truy vấn dữ liệu và bộ giải ràng buộc. |
| 1970s | **Concurrent + Distributed** | Nhiều luồng cùng ghi một vùng trạng thái sinh ra lỗi không tái hiện được. | Tách tiến trình độc lập, trao đổi bằng thông điệp thay vì vùng nhớ chung. | Thành ràng buộc bắt buộc khi một nhân CPU không còn nhanh thêm. |
| 1980s | **Event-driven** | Vòng lặp tuần tự không trả lời được lượng đầu vào đến bất định và đồng thời. | Đảo chiều điều khiển: đăng ký handler, để vòng lặp sự kiện gọi lại. | Mô hình mặc định của giao diện người dùng và I/O mạng. |
| 2010s | **Data-oriented** | Đồ thị object rải rác trong bộ nhớ khiến CPU chờ cache nhiều hơn tính toán. | Tổ chức dữ liệu theo trường và theo lô để duyệt tuần tự. | Kỷ luật hiệu năng trong game, mô phỏng và xử lý dữ liệu lớn. |
| 2020s | **AI-assisted** | Chi phí nhớ và gõ lại API lớn hơn phần logic thật sự cần viết. | Chuyển ý định sang ngôn ngữ tự nhiên, để mô hình sinh bản nháp. | Đang định hình, chưa đổi mô hình tính toán của chương trình. |

Đọc theo cột thứ ba, cả mười dòng là một câu chuyện duy nhất: cách mô tả cũ hết khớp với hình dạng vấn đề, và paradigm mới ra đời để vá đúng chỗ hết khớp đó.

---

## Vì Sao Paradigm Mới Không Xóa Bỏ Paradigm Cũ

Không paradigm nào bị khai tử. Nó chỉ chuyển sang một vai trò khác, và có bốn kiểu chuyển vai thường gặp:

- **Thành thói quen nền tảng.** Structured programming không còn là trường phái để chọn theo, vì khối lồng nhau đã là mặc định của mọi ngôn ngữ.
- **Thành cơ chế con.** Modular và ADT sống tiếp trong cú pháp `module`, `interface` và generic, nơi người viết dùng hằng ngày mà không gọi tên paradigm.
- **Thành phong cách trong ngôn ngữ đa paradigm.** Hàm thuần, lambda và stream dần có mặt trong ngôn ngữ phổ thông, nên chọn functional không còn đồng nghĩa với đổi ngôn ngữ.
- **Thành công cụ chuyên dụng.** Logic programming rời dòng chính nhưng vẫn là lựa chọn đúng cho rules engine và bộ giải ràng buộc; data-oriented vẫn là kỷ luật bắt buộc khi hiệu năng là ràng buộc cứng.

Chính vì vậy **multi-paradigm** không phải một thỏa hiệp mà là trạng thái bình thường. Một bài toán thật thường cần bộ khái niệm khác nhau ở từng phần, nên ngôn ngữ phải chứa nhiều paradigm cùng lúc thay vì chọn một.

> [!IMPORTANT]
> Có những paradigm không nối tiếp mà cắt ngang. **Concurrent**, **Distributed** và **Event-driven** không thay paradigm nền, chúng áp lên trên như một ràng buộc bổ sung. **AI-assisted** còn đi xa hơn: nó đổi người viết chương trình, không đổi chương trình tính toán cái gì. Vì thế bảng phía trên nên đọc như các hướng vá khác nhau, không phải các bậc thang kế tiếp.

---

## OOP Trong Dòng Tiến Hóa

OOP xuất hiện từ hai bài toán khác nhau, và chính điều đó khiến định nghĩa OOP đến nay vẫn còn tranh cãi. Nhánh thứ nhất cần mô tả hệ thống gồm nhiều loại thực thể tương tác, mỗi thực thể có vòng đời riêng. Nhánh thứ hai cần một môi trường máy tính cá nhân mở rộng được bằng cách gửi thông điệp cho các thực thể đang chạy. Nhánh đầu sinh ra class và kế thừa; nhánh sau sinh ra messaging và late binding. Phần lớn tranh luận "OOP là gì" là tranh luận giữa hai nhánh này.

Tài liệu này tiếp cận OOP qua bốn khái niệm mà cả hai nhánh đều dùng: **Object**, **State**, **Behavior** và **Interaction**. Bốn khái niệm đó là nền cho toàn bộ phần còn lại: cách các lớp quan hệ với nhau, bốn thuộc tính cốt lõi, rồi SOLID và các mẫu GoF.

---

## Liên quan

- [Mối Quan Hệ Giữa Các Lớp](./class_relationships.md) — cùng trục **ranh giới giữa các thực thể**: paradigm modular và OOP ra đời để đặt ranh giới đúng chỗ, còn bài đó nói cách chọn dạng quan hệ cho từng ranh giới.
- [Đa Hình (Polymorphism)](./polymorphism.md) — cùng trục **biến tư duy thành hành vi**: late binding là cơ chế khiến tư duy object không chỉ là cách đặt tên mà là cách chương trình thật sự chạy.

---

[← Back to README](README.md)
