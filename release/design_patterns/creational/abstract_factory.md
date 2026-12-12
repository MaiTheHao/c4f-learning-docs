# Abstract Factory Pattern

## Table of Contents

- [1. Động lực và Ý đồ Thiết kế](#1-động-lực-và-ý-đồ-thiết-kế)
- [2. Cấu trúc Thành phần](#2-cấu-trúc-thành-phần)
- [3. So sánh với Factory Method](#3-so-sánh-với-factory-method)
- [4. Đánh giá Hệ quả](#4-đánh-giá-hệ-quả)

---

## 1. Động lực và Ý đồ Thiết kế

Một hệ thống quản lý hạ tầng cloud thường phải làm việc với nhiều nhà cung cấp, và mỗi nhà cung cấp có cách triển khai riêng cho từng loại tài nguyên: máy chủ (Server), lưu trữ (Storage), mạng (Network). Vấn đề không nằm ở việc chọn một lớp cụ thể, mà ở chỗ các tài nguyên trong cùng một hệ sinh thái phải tương thích với nhau.

`Abstract Factory` (còn gọi là **Kit**) cung cấp một giao diện để tạo ra cả một họ sản phẩm liên quan hoặc phụ thuộc lẫn nhau, mà nơi gọi không cần chỉ định lớp cụ thể. Đổi nhà cung cấp đồng nghĩa với đổi factory, toàn bộ họ sản phẩm đi theo và vẫn nhất quán.

---

## 2. Cấu trúc Thành phần

Sơ đồ UML dưới đây thể hiện một abstract factory sinh ra nhiều họ sản phẩm song song:

![Sơ đồ UML của Abstract Factory](assets/abstract_factory_uml.png)

Nếu chỉ dùng **Factory Method**, mỗi loại sản phẩm cần một cây factory riêng:

- `ServerFactory` → `AWSServerFactory`, `AzureServerFactory`, `GCPServerFactory`
- `StorageFactory` → `AWSStorageFactory`, `AzureStorageFactory`, `GCPStorageFactory`
- `NetworkFactory` → `AWSNetworkFactory`, `AzureNetworkFactory`, `GCPNetworkFactory`

Cách này làm số lớp tăng theo cấp số nhân và không bảo đảm các sản phẩm được chọn thuộc cùng một nhà cung cấp.

Với **Abstract Factory**, chỉ cần một factory cho mỗi nhà cung cấp:

- `CloudFactory` đóng vai trò `AbstractFactory` với các phương thức `createServer()`, `createStorage()`, `createNetwork()`.
- `AWSFactory`, `AzureFactory`, `GCPFactory` triển khai `CloudFactory`.
- Mỗi factory con tạo ra một họ sản phẩm nhất quán: `AWSFactory` → `AWSServer`, `AWSStorage`, `AWSNetwork`, và tương tự cho các nhà cung cấp còn lại.

---

## 3. So sánh với Factory Method

Hai mẫu này chia sẻ phần lớn hệ quả, chỉ khác nhau ở đơn vị sản phẩm: một sản phẩm đơn lẻ so với cả một họ sản phẩm.

| Tiêu chí | Abstract Factory | Factory Method |
| :--- | :--- | :--- |
| **Đơn vị sản phẩm** | Một họ sản phẩm liên quan. | Một sản phẩm đơn lẻ. |
| **Cơ chế mở rộng** | Thêm nhà cung cấp mới bằng một factory mới. | Thêm sản phẩm mới bằng một cặp lớp creator/product. |
| **Mở rộng theo chiều ngang** | Dễ, miễn là không thêm loại sản phẩm mới. | Dễ. |
| **Mở rộng theo chiều dọc** | Khó: thêm loại sản phẩm buộc sửa interface và mọi factory. | Khó: sửa `Creator` và toàn bộ lớp con. |
| **Số lượng lớp** | Nhiều, nhân theo số nhà cung cấp và số loại sản phẩm. | Nhiều, nhân theo số loại sản phẩm. |

---

## 4. Đánh giá Hệ quả

### Ưu điểm

- **Mở rộng theo chiều ngang:** thêm nhà cung cấp mới chỉ cần thêm một concrete factory.
- **Đồng nhất sản phẩm:** các sản phẩm trong cùng một họ được tạo bởi cùng một factory nên luôn tương thích.
- **Dễ bảo trì:** thay đổi cách tạo sản phẩm của một họ chỉ ảnh hưởng factory tương ứng.

### Nhược điểm

- **Khó mở rộng theo chiều dọc:** thêm loại sản phẩm mới buộc phải sửa interface và toàn bộ concrete factory hiện có.
- **Số lượng lớp lớn:** mỗi họ sản phẩm cần một concrete factory riêng.

---

[← Back to README](README.md)
