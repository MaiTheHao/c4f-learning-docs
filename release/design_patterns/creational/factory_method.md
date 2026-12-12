# Factory Method Pattern

## Table of Contents

- [1. Điểm xuất phát: Simple Factory](#1-điểm-xuất-phát-simple-factory)
- [2. Ý đồ Thiết kế](#2-ý-đồ-thiết-kế)
- [3. Cấu trúc Thành phần](#3-cấu-trúc-thành-phần)
- [4. Ví dụ Triển khai](#4-ví-dụ-triển-khai)
- [5. Đánh giá Hệ quả](#5-đánh-giá-hệ-quả)

---

## 1. Điểm xuất phát: Simple Factory

Một hệ thống quản lý chó cần khởi tạo nhiều giống khác nhau, mỗi giống có tập tính riêng. Cách viết thẳng thắn nhất là dồn toàn bộ logic chọn giống vào một chỗ:

```text
if type == Đức  => chó Đức
else if type == Mỹ   => chó Mỹ
else if type == Nhật => chó Nhật
```

Cách này chạy đúng, nhưng vi phạm **Open/Closed Principle (OCP)**: mỗi lần thêm một giống chó mới, ta buộc phải mở lại chính đoạn mã điều phối để sửa. Simple Factory thường được gọi là "factory" nhưng không phải một design pattern trong GoF, vì nó không đẩy được sự biến đổi ra khỏi nơi sử dụng.

---

## 2. Ý đồ Thiết kế

**Factory Method** (còn gọi là **Virtual Constructor**) định nghĩa một giao diện tạo đối tượng ở lớp cha, nhưng để lớp con quyết định lớp cụ thể nào được khởi tạo. Lớp cha giữ nguyên khung xử lý, lớp con chỉ cắm vào phần "tạo ra sản phẩm".

Nhờ vậy, thêm một giống chó mới đồng nghĩa với việc thêm một cặp lớp mới, không đụng tới mã nguồn đang chạy.

---

## 3. Cấu trúc Thành phần

Sơ đồ UML dưới đây thể hiện quan hệ giữa Creator và các sản phẩm cụ thể:

![Sơ đồ UML của Factory Method](assets/factory_method_uml.png)

| Thành phần | Vai trò và Trách nhiệm |
| :--- | :--- |
| `Product` | Interface chung cho mọi sản phẩm do Creator tạo ra. |
| `ConcreteProduct` | Các lớp triển khai `Product`, đại diện cho từng loại sản phẩm cụ thể. |
| `Creator` | Khai báo phương thức factory `createProduct()` trả về `Product`, đồng thời chứa logic nghiệp vụ dùng sản phẩm đó. |
| `ConcreteCreator` | Ghi đè phương thức factory để trả về sản phẩm cụ thể; có thể tạo mới hoặc lấy từ cache/object pool. |

Trong ví dụ quản lý chó, `DogFactory` đóng vai `Creator`, còn `GermanDogFactory`, `AmericanDogFactory`, `JapaneseDogFactory` là các `ConcreteCreator` tương ứng với từng giống.

---

## 4. Ví dụ Triển khai

Đoạn mã dưới đây giữ nguyên khung `DogFactory` và để từng nhà máy con quyết định giống chó cụ thể:

```java
// Product
abstract class Dog {
    public abstract void bark();
}

// Concrete Products
class GermanDog extends Dog {
    @Override
    public void bark() {
        System.out.println("Woof! I'm a German Shepherd.");
    }
}

class AmericanDog extends Dog {
    @Override
    public void bark() {
        System.out.println("Woof! I'm an American Bulldog.");
    }
}

class JapaneseDog extends Dog {
    @Override
    public void bark() {
        System.out.println("Woof! I'm a Shiba Inu.");
    }
}

// Creator
abstract class DogFactory {
    public abstract Dog createDog();
}

// Concrete Creators
class GermanDogFactory extends DogFactory {
    @Override
    public Dog createDog() {
        return new GermanDog();
    }
}

class AmericanDogFactory extends DogFactory {
    @Override
    public Dog createDog() {
        return new AmericanDog();
    }
}

class JapaneseDogFactory extends DogFactory {
    @Override
    public Dog createDog() {
        return new JapaneseDog();
    }
}

public class Main {
    public static void main(String[] args) {
        DogFactory germanFactory = new GermanDogFactory();
        DogFactory americanFactory = new AmericanDogFactory();
        DogFactory japaneseFactory = new JapaneseDogFactory();

        Dog germanDog = germanFactory.createDog();
        Dog americanDog = americanFactory.createDog();
        Dog japaneseDog = japaneseFactory.createDog();

        germanDog.bark();
        americanDog.bark();
        japaneseDog.bark();
    }
}
```

---

## 5. Đánh giá Hệ quả

### Ưu điểm

- **Mở rộng theo chiều ngang:** thêm giống chó mới chỉ cần thêm một cặp lớp, không ảnh hưởng mã nguồn hiện hữu.
- **Dễ bảo trì:** mỗi nhà máy chỉ chịu trách nhiệm tạo một loại sản phẩm.
- **Tích hợp linh hoạt:** các nhà máy khác nhau dùng chung interface `DogFactory` nên có thể hoán đổi ở nơi gọi.

### Nhược điểm

- **Số lượng lớp tăng:** mỗi loại sản phẩm kéo theo một lớp factory riêng.
- **Hạn chế mở rộng theo chiều dọc:** muốn đổi cách tạo sản phẩm hoặc thêm phương thức vào `Creator` thì phải sửa toàn bộ `ConcreteCreator`.
- **Phân cấp sâu:** lạm dụng kế thừa để mở rộng dễ tạo ra cây lớp nhiều tầng, khó theo dõi.

---

[← Back to README](README.md)
