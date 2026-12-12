# Singleton Pattern

## Table of Contents

- [1. Động lực và Ý đồ Thiết kế](#1-động-lực-và-ý-đồ-thiết-kế)
- [2. Hai cách khởi tạo cơ bản](#2-hai-cách-khởi-tạo-cơ-bản)
- [3. An toàn Đa luồng](#3-an-toàn-đa-luồng)
- [4. Đánh giá Hệ quả](#4-đánh-giá-hệ-quả)

---

## 1. Động lực và Ý đồ Thiết kế

Một số tài nguyên trong ứng dụng chỉ được phép tồn tại đúng một thực thể: bộ điều phối luồng, bộ nhớ đệm cấu hình, kết nối tới một thiết bị phần cứng. Nếu mỗi nơi trong mã nguồn tự khởi tạo tài nguyên ấy, hệ thống sẽ có nhiều bản sao tranh chấp nhau và không còn cách nào kiểm soát trạng thái chung.

**Singleton** giải quyết bài toán đó bằng hai việc: chặn mọi con đường khởi tạo từ bên ngoài (constructor `private`), và mở ra một phương thức tĩnh duy nhất để lấy về instance dùng chung.

---

## 2. Hai cách khởi tạo cơ bản

### 2.1. Lazy Singleton

Instance chỉ được tạo ở lần gọi `getInstance()` đầu tiên. Đoạn mã dưới đây minh họa dạng triển khai tối giản:

```java
public class App {
    private static App instance;

    private App() {}

    public static App getInstance() {
        if (instance == null) {
            instance = new App();
        }
        return instance;
    }
}
```

- **Ưu điểm:** chỉ cấp phát khi thực sự cần, tiết kiệm tài nguyên lúc khởi động.
- **Nhược điểm:** chưa an toàn trong môi trường đa luồng.

### 2.2. Eager Singleton

Instance được tạo ngay khi lớp được nạp. Đoạn mã dưới đây là dạng triển khai tương ứng:

```java
public class App {
    private static final App instance = new App();

    private App() {}

    public static App getInstance() {
        return instance;
    }
}
```

- **Ưu điểm:** đơn giản và thread-safe nhờ cơ chế nạp lớp.
- **Nhược điểm:** lãng phí tài nguyên nếu instance không bao giờ được dùng tới.

---

## 3. An toàn Đa luồng

Lazy Singleton ở mục 2.1 có một khe hở: hai luồng cùng đi qua kiểm tra `instance == null` trước khi luồng nào kịp gán giá trị, và cả hai đều tạo instance. Có hai cách xử lý phổ biến.

**Double Check Locking** chỉ khóa khi instance chưa tồn tại, nhờ vậy chi phí đồng bộ không nằm trên đường đi nóng:

```java
public static App getInstance() {
    if (instance == null) {
        synchronized (App.class) {
            if (instance == null) {
                instance = new App();
            }
        }
    }
    return instance;
}
```

**Synchronized Method** khóa toàn bộ phương thức, dễ đọc nhưng mọi lời gọi đều phải xếp hàng:

```java
public static synchronized App getInstance() {
    if (instance == null) {
        instance = new App();
    }
    return instance;
}
```

> [!NOTE]
> Trong Java, `enum` với một hằng số duy nhất là cách triển khai gọn nhất và an toàn trước cả reflection lẫn tuần tự hóa (serialization). Đây là lựa chọn mặc định đáng cân nhắc trước khi tự viết cơ chế khóa thủ công.

---

## 4. Đánh giá Hệ quả

### Ưu điểm

- Đảm bảo duy nhất một instance, kiểm soát được tài nguyên dùng chung.
- Cung cấp một điểm truy cập toàn cục nhất quán.

### Nhược điểm

- Khó kiểm thử đơn vị vì instance không thể thay bằng mock.
- Tạo **Tight Coupling** ngầm: các lớp gọi `getInstance()` phụ thuộc vào Singleton mà không thể hiện rõ trong chữ ký hàm.
- Phụ thuộc ẩn: nhìn vào constructor của một lớp, không thể biết nó đang dùng tài nguyên toàn cục nào.
- Không thực sự duy nhất nếu ứng dụng nạp cùng một lớp bằng nhiều class loader (ví dụ trong môi trường ứng dụng web).
- Trạng thái toàn cục dễ bị thay đổi từ bất kỳ đâu, sinh ra lỗi khó truy vết.

---

[← Back to README](README.md)
