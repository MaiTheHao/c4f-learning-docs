# Liskov Substitution Principle (LSP)

## Table of Contents

- [Ví dụ](#ví-dụ)
- [3 Quy tắc Vàng bảo vệ Tính đúng đắn (Design by Contract)](#3-quy-tắc-vàng-bảo-vệ-tính-đúng-đắn-design-by-contract)
- [Lợi ích](#lợi-ích)
- [Bổ sung: Góc nhìn Kiến trúc](#bổ-sung-góc-nhìn-kiến-trúc)

**Các đối tượng lớp con có thể thay thế lớp cha mà không làm thay đổi tính đúng đắn của chương trình.**

---

## Ví dụ

### Trường hợp sai

```java
public class Bird {
    public void fly() { System.out.println("Tôi đang bay!"); }
}

public class Penguin extends Bird {
    @Override
    public void fly() {
        throw new UnsupportedOperationException("Chim cánh cụt không thể bay!");
    }
}

public class BirdShow {
    public void startShow(Bird bird) { bird.fly(); }
}
```

### Trường hợp đúng

```java
public class Bird {...}

public interface Flyable {
    void fly();
}

public class Sparrow extends Bird implements Flyable {
    @Override
    public void fly() { System.out.println("Chim sẻ đang bay!"); }
}

public class Penguin extends Bird {...}

public class BirdShow {
    public void startFlyingShow(Flyable flyingBird) { flyingBird.fly(); }
}
```

Ban đầu định nghĩa `Bird` phải biết bay, nhưng `Penguin` lại không biết bay dẫn đến lỗi `Penguin` là `Bird` nhưng không hoạt động như `Bird` được định nghĩa.

Bằng cách tạo interface `Flyable`, `Bird` giờ định chỉ định nghĩa thuộc tính không khẳng định khả năng bay do đó `Penguin` giờ đây là `Bird` và hoạt động như `Bird` được định nghĩa.

---

> [!NOTE]
> **Tính đúng đắn (Program Correctness) là gì?**
>
> "Tính đúng đắn" ở đây chính là sự nhất quán về mặt hành vi và logic của hệ thống (Behavioral Consistency). Nó đảm bảo rằng khi một lớp con thế chỗ lớp cha, chương trình phải tiếp tục chạy đúng theo kỳ vọng thiết kế:
>
> 1. Không bị crash hoặc ném ra ngoại lệ (Exceptions) bất ngờ mà lớp cha chưa từng khai báo (như trường hợp ném lỗi của `Penguin`).
> 2. Không làm thay đổi kết quả logic nghiệp vụ, gây ra lỗi ngầm (Silent Bugs) do phá vỡ các quy tắc bất biến của lớp cha (như ví dụ kinh điển về lớp con `Square` làm hỏng hành vi thay đổi kích thước độc lập của lớp cha `Rectangle`).

---

## 3 Quy tắc Vàng bảo vệ Tính đúng đắn (Design by Contract)

Để đảm bảo tính đúng đắn khi kế thừa, lớp con phải tuyệt đối tuân thủ giao ước (contract) của lớp cha:

1. **Tiền điều kiện (Preconditions) không được mạnh hơn:** Lớp con không được đòi hỏi nhiều điều kiện hơn lớp cha trước khi thực thi hàm. (Ví dụ: lớp cha nhận mọi số thực, lớp con không được từ chối số âm).
2. **Hậu điều kiện (Postconditions) không được yếu hơn:** Lớp con phải đảm bảo kết quả trả về chặt chẽ hoặc khắt khe tương đương lớp cha. (Ví dụ: lớp cha hứa trả về giá trị non-null, lớp con không được phép trả về `null`).
3. **Bất biến (Invariants) phải được bảo toàn:** Những trạng thái hoặc logic luôn luôn đúng ở lớp cha thì ở lớp con cũng phải luôn luôn đúng (Ví dụ: quy tắc đổi chiều rộng và chiều cao độc lập của hình chữ nhật không được phép bị phá vỡ ở hình vuông).

### Sơ đồ mối liên kết thay thế đúng chuẩn LSP

```mermaid
graph LR
    Client[Client / Caller] -->|Gọi qua giao ước| BaseClass[Lớp cha / Interface]
    BaseClass -->|Kế thừa & Giữ vững giao ước| SubClassA[Lớp con A: Sparrow]
    BaseClass -.->|Thế chỗ hoàn hảo| SubClassB[Lớp con B: Penguin - Không phá vỡ logic]
    
    style BaseClass stroke:#3498db,stroke-width:2px
    style Client stroke:#2ecc71,stroke-width:2px
```

### Bảng phân tích hành vi để duy trì LSP

| Thành phần/Bước | Vai trò/Mô tả | Chi tiết |
| :--- | :--- | :--- |
| **Tiền điều kiện** | Giao ước đầu vào (Input Contract) | Lớp con không được phép thu hẹp tập đầu vào hợp lệ của lớp cha. |
| **Hậu điều kiện** | Giao ước đầu ra (Output Contract) | Lớp con phải đảm bảo chất lượng đầu ra đúng hoặc khắt khe hơn lớp cha. |
| **Bất biến (Invariant)** | Quy tắc bất biến của đối tượng | Mọi đặc tính logic không đổi của lớp cha phải được giữ nguyên vẹn ở lớp con. |

---

## Lợi ích

-   Đảm bảo hệ thống phân cấp đúng đắn.
-   Tránh lỗi khi dùng lớp con thay lớp cha.
-   Tăng khả năng tái sử dụng.

---

## Bổ sung: Góc nhìn Kiến trúc

Nguyên tắc Thay thế Liskov, viết tắt là LSP, bắt nguồn từ định nghĩa nổi tiếng của Barbara Liskov năm 1988 về kiểu con, và có thể phát biểu ngắn gọn rằng để xây dựng những hệ thống phần mềm từ các thành phần có thể hoán đổi cho nhau, thì các thành phần ấy phải tuân thủ một hợp đồng cho phép chúng được thay thế lẫn nhau. Cụ thể hơn, trong lý thuyết đối tượng, nguyên tắc này nói rằng bất kỳ tính chất nào đúng với các đối tượng thuộc một kiểu T thì cũng phải đúng với các đối tượng thuộc bất kỳ kiểu con nào của T. Nói cách khác, một phương thức không có tác dụng phụ ở lớp cơ sở thì cũng phải không có tác dụng phụ ở lớp dẫn xuất, và một phương thức ném ra ngoại lệ E ở lớp cơ sở thì ở lớp dẫn xuất chỉ được phép ném ra ngoại lệ kiểu E hoặc các kiểu con của E mà thôi.

Về động lực tồn tại, LSP xuất phát từ lý thuyết kiểu dữ liệu của Barbara Liskov và Jeannette Wing, nhằm giải quyết bài toán đảm bảo tính nhất quán về hành vi khi áp dụng kế thừa hoặc triển khai giao diện. Nếu các đối tượng kiểu con không thể thay thế hoàn toàn cho các đối tượng kiểu cha mà vẫn giữ nguyên tính đúng đắn của chương trình, thì mã lệnh ở bên gọi sẽ bị ô nhiễm bởi hàng loạt câu lệnh kiểm tra kiểu dữ liệu cụ thể, chẳng hạn như những cấu trúc if else kiểm tra loại đối tượng, và điều đó làm sụp đổ tính mô-đun cùng khả năng mở rộng của toàn hệ thống.

Về cách ứng dụng, LSP được áp dụng ở cấp độ lớp để hướng dẫn việc thiết kế quan hệ kế thừa đúng đắn, đảm bảo lớp con không phá vỡ hợp đồng hành vi, không thêm vào những ngoại lệ bất ngờ và không nới lỏng các điều kiện tiên quyết mà lớp cơ sở đã cam kết. Khi bước lên cấp độ kiến trúc, LSP mở rộng thành nguyên tắc cho phép thay thế linh hoạt các thành phần, các mô-đun hoặc các dịch vụ, miễn là chúng phản hồi chung một giao diện REST hay một hợp đồng kết nối, mà không làm thay đổi hành vi của toàn bộ hệ thống. Nguyên tắc này có thể và nên được mở rộng lên cấp độ kiến trúc, bởi vì chỉ một vi phạm đơn giản về khả năng thay thế cũng đủ khiến kiến trúc của một hệ thống bị ô nhiễm bởi một lượng đáng kể các cơ chế phụ trợ không cần thiết.

Về những đánh đổi, việc áp dụng LSP yêu cầu phân tích hợp đồng và hành vi của đối tượng một cách khắt khe hơn, đôi khi buộc nhà phát triển phải loại bỏ những quan hệ kế thừa có vẻ tự nhiên về mặt ngữ nghĩa thực tế, chẳng hạn như trường hợp Hình vuông kế thừa Hình chữ nhật, để chuyển sang cấu trúc ủy nhiệm hoặc các giao diện trừu tượng độc lập.

---
[← Back to README](README.md)
