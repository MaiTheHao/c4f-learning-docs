# Builder Pattern

## Table of Contents

- [1. Động lực và Ý đồ Thiết kế](#1-động-lực-và-ý-đồ-thiết-kế)
- [2. Cấu trúc Thành phần](#2-cấu-trúc-thành-phần)
- [3. Ví dụ Triển khai](#3-ví-dụ-triển-khai)
- [4. Đánh giá Hệ quả](#4-đánh-giá-hệ-quả)
- [5. Liên quan](#5-liên-quan)

---

## 1. Động lực và Ý đồ Thiết kế

Một đối tượng có nhiều trường cấu hình thường dẫn tới constructor với hàng loạt tham số, trong đó phần lớn là tùy chọn. Cách viết đó vừa khó đọc ở nơi gọi, vừa dễ tạo ra các tổ hợp tham số vô nghĩa mà compiler không phát hiện được.

**Builder** tách quá trình lắp ráp đối tượng phức tạp khỏi biểu diễn cuối cùng của nó, để cùng một quy trình từng bước có thể tạo ra nhiều dạng sản phẩm khác nhau.

---

## 2. Cấu trúc Thành phần

| Thành phần | Vai trò và Trách nhiệm |
| :--- | :--- |
| `Builder` | Interface hoặc abstract class khai báo các bước lắp ráp sản phẩm. |
| `ConcreteBuilder` | Triển khai từng bước cho một loại sản phẩm cụ thể. |
| `Director` | Điều phối thứ tự gọi các bước lắp ráp, không biết chi tiết sản phẩm. |
| `Product` | Đối tượng cuối cùng được tạo ra. |

---

## 3. Ví dụ Triển khai

Đoạn mã dưới đây cho thấy `Computer` được lắp từng phần qua một builder trừu tượng, và lớp con quyết định cách hiện thực các bước:

```java
// Product
public class Computer {
    private String cpu;
    private String ram;
    private String storage;

    public Computer(String cpu, String ram, String storage) {
        this.cpu = cpu;
        this.ram = ram;
        this.storage = storage;
    }

    public void show() {
        System.out.println(cpu + " / " + ram + " / " + storage);
    }
}

// Builder
public abstract class ComputerBuilder {
    protected String cpu;
    protected String ram;
    protected String storage;

    public abstract ComputerBuilder setCPU(String cpu);
    public abstract ComputerBuilder setRAM(String ram);
    public abstract ComputerBuilder setStorage(String storage);
    public abstract Computer build();
}

// Concrete Builder
public class GamingComputerBuilder extends ComputerBuilder {
    @Override
    public ComputerBuilder setCPU(String cpu) {
        this.cpu = cpu;
        return this;
    }

    @Override
    public ComputerBuilder setRAM(String ram) {
        this.ram = ram;
        return this;
    }

    @Override
    public ComputerBuilder setStorage(String storage) {
        this.storage = storage;
        return this;
    }

    @Override
    public Computer build() {
        return new Computer(cpu, ram, storage);
    }
}
```

Việc trả về `this` ở mỗi bước cho phép nối chuỗi lệnh gọi, còn `build()` là điểm duy nhất chốt ra sản phẩm hoàn chỉnh.

---

## 4. Đánh giá Hệ quả

### Ưu điểm

- Lắp ráp đối tượng phức tạp theo từng bước rõ ràng.
- Thêm loại builder mới mà không sửa quy trình của `Director`.
- Tách biệt quá trình xây dựng khỏi biểu diễn sản phẩm.

### Nhược điểm

- Số lượng lớp tăng theo số loại sản phẩm.
- Trở nên dư thừa nếu đối tượng chỉ có vài trường đơn giản.

---

## 5. Liên quan

Builder chia sẻ cùng nguyên lý **Decoupling qua Abstract Interface** với [Polymorphism](../oop/polymorphism.md): Polymorphism dùng interface chung để tách phía gọi khỏi phía triển khai, còn Builder dùng `Builder` trừu tượng làm hợp đồng lắp ráp. Ở góc nhìn trách nhiệm, Builder là ví dụ điển hình của [Single Responsibility Principle](../solid/single_responsibility_principle.md) tại tầng tạo đối tượng: nó tách "biết cách lắp ghép" khỏi "biết mình là gì" của `Product`.

---

[← Back to README](README.md)
