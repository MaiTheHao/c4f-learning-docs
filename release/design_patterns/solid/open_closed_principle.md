# Open Closed Principle (OCP)

## Table of Contents

- [Ví dụ](#ví-dụ)
- [Tại sao tạo nhiều file sinh ra boilerplate nhưng lại tối ưu hơn?](#tại-sao-tạo-nhiều-file-sinh-ra-boilerplate-nhưng-lại-tối-ưu-hơn)
- [Lợi ích](#lợi-ích)
- [Bổ sung: Góc nhìn Kiến trúc](#bổ-sung-góc-nhìn-kiến-trúc)

**Một thực thể phần mềm nên được mở để mở rộng nhưng đóng để sửa đổi.**

---

## Ví dụ

Giả sử có lớp `AreaCalculator` để tính diện tích các hình.

### Trường hợp sai

```java
public class AreaCalculator {
    public double calculateTotalArea(Object[] shapes) {
        double totalArea = 0;
        for (Object shape : shapes) {
            if (shape instanceof Rectangle) {...}
            if (shape instanceof Circle) {...}
            // Thêm hình mới phải sửa lớp này!
        }
        return totalArea;
    }
}
```

### Trường hợp đúng

```java
public interface Shape {
    double getArea();
}

public class Rectangle implements Shape {
    private double width, height;
    @Override
    public double getArea() { return width * height; }
}

public class Circle implements Shape {
    private double radius;
    @Override
    public double getArea() { return Math.PI * radius * radius; }
}

public class AreaCalculator {
    public double calculateTotalArea(Shape[] shapes) {
        double totalArea = 0;
        for (Shape shape : shapes) {
            totalArea += shape.getArea();
        }
        return totalArea;
    }
}
```

Ban đầu, nếu muốn thêm `Shape` chúng ta phải sửa lại source trong `AreaCalculator` bằng cách thêm `if-else`.

Bằng cách tạo interface `Shape` với method `getArea()`, các `ConcreteShape` chỉ cần triển khai `Shape` do đó khi thêm bất kỳ hình dạng nào thì miễn là implement của `Shape` thì `AreaCalculator` vẫn chạy mà không gây lỗi.

---

## Tại sao tạo nhiều file sinh ra boilerplate nhưng lại tối ưu hơn?

Mặc dù việc tách nhỏ class tạo ra nhiều file và sinh thêm boilerplate code (như khai báo interface, class triển khai con), nhưng đây là một sự đánh đổi cực kỳ xứng đáng để đổi lấy các giá trị cốt lõi:

1. **Giới hạn vùng ảnh hưởng (Blast Radius):** Nếu có lỗi phát sinh trong lớp mới được thêm vào, nó sẽ hoàn toàn bị cô lập và không làm ảnh hưởng đến các thành phần cũ đang chạy ổn định.
2. **Hạn chế xung đột mã nguồn (Git Conflict):** Nhiều lập trình viên có thể đồng thời thêm các tính năng mới bằng cách tạo các file khác nhau mà không chạm chung vào một file dẫn đến conflict khi merge code.
3. **Tối ưu hóa quy trình kiểm thử (Testing & CI/CD):** Không cần kiểm thử lại (regression test) các module cũ vì mã nguồn của chúng không hề bị tác động hay biên dịch lại.

### Sơ đồ tư duy so sánh thiết kế OCP

```mermaid
graph TD
    subgraph Bad_Design [Thiết kế Sai OCP - Gom chung]
        AC_Bad[AreaCalculator] -->|Chọc trực tiếp vào sửa logic| AC_Bad_Logic{if-else / instanceof}
        AC_Bad_Logic --> Shape_Rect[Rectangle]
        AC_Bad_Logic --> Shape_Circ[Circle]
        AC_Bad_Logic -.->|Sửa file cũ để thêm| Shape_Tri[Triangle]
        style AC_Bad stroke:#f66,stroke-width:2px
    end

    subgraph Good_Design [Thiết kế Đúng OCP - Tách File]
        AC_Good[AreaCalculator] -->|Gọi qua Abstraction| Shape_Interface([Shape Interface])
        Shape_Interface --> Rectangle[Rectangle Class]
        Shape_Interface --> Circle[Circle Class]
        Shape_Interface -.->|Chỉ tạo thêm file mới| Triangle[Triangle Class]
        style Shape_Interface stroke:#6c6,stroke-width:2px
    end
```

### Bảng phân tích chi tiết sự đánh đổi

| Tiêu chí | Gom chung 1 file (Sai OCP) | Chia nhiều file (Đúng OCP) |
| :--- | :--- | :--- |
| **Boilerplate** | Rất ít, viết code nhanh trong ngắn hạn. | Nhiều hơn, cần khai báo `interface` và lớp triển khai con. |
| **Blast Radius** | **Rộng**: Lỗi ở tính năng mới có thể làm hỏng tính năng cũ. | **Hẹp**: Lỗi bị cô lập hoàn toàn trong file mới. |
| **Merge Conflict** | **Cao**: Nhiều lập trình viên cùng sửa chung một file. | **Thấp**: Mỗi người làm việc trên một file độc lập. |
| **Bảo trì lâu dài** | Cực kỳ phức tạp khi số lượng class tăng lên. | Rất dễ bảo trì, dễ thay đổi hoặc gỡ bỏ tính năng cũ. |

---

## Lợi ích

-   Dễ mở rộng, không cần sửa code cũ.
-   Tăng khả năng bảo trì, giảm lỗi.
-   Thiết kế lỏng lẻo, các module ít phụ thuộc nhau.

---

## Bổ sung: Góc nhìn Kiến trúc

Nguyên tắc Mở Đóng, viết tắt là OCP, được Bertrand Meyer đưa ra vào năm 1988 và phát biểu rằng một thành phần phần mềm phải mở cho việc mở rộng nhưng phải đóng đối với việc sửa đổi. Nói cách khác, hành vi của một thành phần phần mềm phải có khả năng được mở rộng mà không cần phải chỉnh sửa chính thành phần đó. Đây chính là lý do nền tảng nhất khiến chúng ta nghiên cứu kiến trúc phần mềm, bởi vì rõ ràng nếu những mở rộng đơn giản về yêu cầu lại buộc phải thay đổi hàng loạt trên toàn hệ thống phần mềm, thì kiến trúc sư của hệ thống đó đã thất bại một cách ngoạn mục. Phần lớn những người học thiết kế phần mềm đều nhận ra OCP như một nguyên tắc dẫn dắt họ trong việc thiết kế các lớp và các mô-đun, nhưng nguyên tắc này còn mang ý nghĩa lớn hơn nữa khi chúng ta xét đến cấp độ các thành phần kiến trúc.

Về động lực tồn tại, OCP được đề xuất nhằm giải quyết vấn đề giòn gãy và chi phí bảo trì đắt đỏ của phần mềm, khi những thay đổi nhỏ về yêu cầu nghiệp vụ lại bắt buộc phải chỉnh sửa hàng loạt mã nguồn hiện có. Nguyên tắc đặt ra mục tiêu cốt lõi là bảo vệ các mã nguồn cũ đang hoạt động ổn định khỏi những chỉnh sửa trực tiếp, qua đó hạn chế tối đa nguy cơ phát sinh lỗi dây chuyền. Về cách ứng dụng, OCP được thực thi thông qua việc chia tách chức năng dựa trên nguyên do và thời điểm thay đổi, sau đó tổ chức các phụ thuộc nguồn thành một hệ thống phân cấp bảo vệ các thành phần chính sách cấp cao như Interactors khỏi tác động thay đổi của các chi tiết cấp thấp như giao diện người dùng hay cơ sở dữ liệu. Trong thiết kế hướng đối tượng, OCP thường được hiện thực hóa bằng tính đa hình kết hợp với các mẫu thiết kế như Strategy, Factory Method hoặc Template Method.

Về những đánh đổi, OCP đòi hỏi sự gia tăng mức độ trừu tượng hóa và độ phức tạp ban đầu của kiến trúc hệ thống. Việc đóng tuyệt đối một trăm phần trăm trước mọi sự thay đổi là điều không thể đạt được, do đó kiến trúc sư phải chấp nhận đánh đổi bằng cách dự đoán có chiến lược những loại thay đổi phổ biến nhất để thiết lập ranh giới cho phù hợp. Cần lưu ý thêm rằng Nguyên tắc Đơn trách nhiệm nói về các hàm và các lớp, nhưng nó còn tái xuất hiện dưới một hình thức khác ở hai cấp độ cao hơn. Ở cấp độ thành phần, nó trở thành Nguyên tắc Đóng chung. Còn ở cấp độ kiến trúc, nó trở thành Trục thay đổi, chịu trách nhiệm cho việc tạo ra các ranh giới kiến trúc.

---
[← Back to README](README.md)
