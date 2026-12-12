# Prototype Pattern

## Table of Contents

- [1. Động lực và Ý đồ Thiết kế](#1-động-lực-và-ý-đồ-thiết-kế)
- [2. Cấu trúc Thành phần](#2-cấu-trúc-thành-phần)
- [3. Ví dụ Triển khai](#3-ví-dụ-triển-khai)
- [4. Đánh giá Hệ quả](#4-đánh-giá-hệ-quả)

---

## 1. Động lực và Ý đồ Thiết kế

Khi một đối tượng đã được cấu hình xong, việc tạo thêm nhiều bản giống hệt nó thường tốn kém hơn việc sao chép. Điều này đặc biệt đúng với đối tượng được dựng từ nhiều bước, phụ thuộc dữ liệu bên ngoài, hoặc có cấu trúc lồng nhau sâu.

**Prototype** chỉ định loại đối tượng cần tạo bằng một thể hiện mẫu (prototype) đã tồn tại, rồi tạo bản mới bằng cách sao chép chính thể hiện đó. Hệ thống nhờ vậy không cần biết lớp cụ thể nào đang được nhân bản, và cũng không cần dựng thêm một cây phân cấp factory song song với cây sản phẩm.

---

## 2. Cấu trúc Thành phần

| Thành phần | Vai trò và Trách nhiệm |
| :--- | :--- |
| `Prototype` | Interface hoặc abstract class khai báo phương thức `clone()`. |
| `ConcretePrototype` | Triển khai `clone()` để tạo bản sao của chính nó. |
| `Client` | Giữ một prototype mẫu và yêu cầu nhân bản khi cần đối tượng mới, không cần biết lớp cụ thể. |

---

## 3. Ví dụ Triển khai

Đoạn mã dưới đây cho thấy một prototype trừu tượng cùng lớp cụ thể tự quyết định cách sao chép:

```java
// Prototype
public abstract class Animal implements Cloneable {
    public abstract Animal clone();
}

// Concrete Prototype
public class Dog extends Animal {
    private String name;

    public Dog(String name) {
        this.name = name;
    }

    @Override
    public Dog clone() {
        return new Dog(this.name);
    }

    public void bark() {
        System.out.println(name + ": gâu gâu!");
    }
}
```

`Dog.clone()` tạo đối tượng mới từ giá trị đã có thay vì chạy lại toàn bộ quy trình khởi tạo. Với cấu trúc lồng nhau, đây cũng chính là điểm cần quyết định giữa sao chép nông và sao chép sâu.

---

## 4. Đánh giá Hệ quả

### Ưu điểm

- Tạo đối tượng phức tạp nhanh, tránh lặp lại chi phí khởi tạo.
- Giảm phụ thuộc vào lớp khởi tạo cụ thể ở phía client.
- Thêm hoặc bớt cấu hình mẫu ngay tại **Runtime** mà không sửa mã nguồn.

### Nhược điểm

- Phải bảo đảm `clone()` sao chép đúng ngữ nghĩa (nông hay sâu).
- Trở nên phức tạp khi đối tượng chứa nhiều tham chiếu lồng nhau hoặc tài nguyên không sao chép được.

---

[← Back to README](README.md)
