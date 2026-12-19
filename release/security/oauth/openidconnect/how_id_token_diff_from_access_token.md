# Phân biệt ID Token và Access Token

## Table of Contents

- [1. Mục tiêu và bản chất của Access Token](#1-mục-tiêu-và-bản-chất-của-access-token)
- [2. Mục tiêu và bản chất của ID Token](#2-mục-tiêu-và-bản-chất-của-id-token)
- [3. Khác biệt cốt lõi về Audience](#3-khác-biệt-cốt-lõi-về-audience)
- [4. Định dạng và tính Opaque](#4-định-dạng-và-tính-opaque)
- [5. Bảng so sánh tổng hợp chi tiết](#5-bảng-so-sánh-tổng-hợp-chi-tiết)
- [6. Tổng kết](#6-tổng-kết)

Tài liệu này phân tích khác biệt bản chất giữa **ID Token** và **Access Token** về mục tiêu thiết kế, **Audience**, tính **Opaque**, và tổng hợp bảng so sánh nhằm giúp kiến trúc sư phần mềm tránh các lỗi thiết kế bảo mật.

---

## 1. Mục tiêu và bản chất của Access Token

**Access Token** là một thẻ thông hành kỹ thuật số cấp cho **Client** để gọi các API bảo mật tại **Resource Server** thay mặt cho người dùng.

*   **Chức năng phân quyền:** Trả lời câu hỏi *"Ứng dụng này có quyền thực hiện hành động X (đọc/ghi) trên tài nguyên Y hay không?"*
*   **Nguyên tắc thiết kế Opaque:** Đối với ứng dụng khách, **Access Token** bắt buộc phải được đối xử như một **Opaque String** (hộp đen). Ứng dụng khách **không cần và tuyệt đối không được phép** cố gắng giải mã, phân tích hoặc đọc nội dung bên trong **Access Token**. Ứng dụng chỉ có một nhiệm vụ: đính kèm token vào header `Authorization` khi gọi API.

---

## 2. Mục tiêu và bản chất của ID Token

**ID Token** là một hộ chiếu kỹ thuật số cấp cho **Client** để xác thực và cung cấp thông tin nhận dạng của người dùng vừa đăng nhập.

*   **Chức năng xác thực:** Trả lời câu hỏi *"Người đang sử dụng ứng dụng này là ai? Tên, email, avatar của họ là gì?"*
*   **Thiết kế trong suốt:** **ID Token** được thiết kế để **ứng dụng khách trực tiếp giải mã, xác thực chữ ký và đọc thông tin** bên trong Payload (như các claim `sub`, `name`, `email`) nhằm kết xuất giao diện và tạo phiên làm việc cục bộ.

---

## 3. Khác biệt cốt lõi về Audience

Khác biệt mật mã học sâu sắc nhất giữa hai loại token nằm ở thuộc tính **Audience** (`aud` claim), xác định đối tượng hợp pháp có quyền đọc và kiểm tra token:

*   **Audience của ID Token là Client:** **Authorization Server** ký **ID Token** và chỉ định `aud` chính là `client_id` của ứng dụng. Ứng dụng khách trực tiếp giải mã và tiêu thụ token này.
*   **Audience của Access Token là Resource Server:** **Access Token** được phát ra để gửi tới **Resource Server**. Chỉ **Resource Server** mới có quyền giải mã và kiểm tra tính hợp lệ của token này.

> [!WARNING]
> **Lỗ hổng bảo mật do nhầm lẫn vai trò token:**
> Nhiều nhà phát triển mắc sai lầm khi lấy **ID Token gửi lên Resource Server** để xác thực quyền gọi API, hoặc lấy **Access Token giải mã để đọc danh tính** người dùng cục bộ.
> Việc sử dụng sai vai trò token phá vỡ các rào cản phân quyền, dẫn đến lỗ hổng leo thang đặc quyền hoặc mạo danh tài khoản.

---

## 4. Định dạng và tính Opaque

*   **ID Token:** Bắt buộc 100% tuân thủ định dạng **JSON Web Token (JWT)** đã được ký số theo đặc tả OIDC.
*   **Access Token:** Đặc tả OAuth 2.0 **không quy định định dạng cụ thể nào** cho **Access Token**.
    *   **Authorization Server** có thể cấp **Access Token** dưới dạng **Opaque Token** hoặc **Reference Token** (chuỗi ngẫu nhiên vô nghĩa). Khi đó **Resource Server** phải gọi ngầm về **Authorization Server** để kiểm tra hiệu lực.
    *   **Authorization Server** cũng có thể cấp **Access Token** dưới dạng **JWT** chứa chữ ký số (**Self-contained Token**) để **Resource Server** tự giải mã offline.
    *   **Nguyên tắc vàng:** Dù **Access Token** có là **JWT**, ứng dụng khách vẫn phải coi nó là opaque và tuyệt đối không được đọc nội dung bên trong.

---

## 5. Bảng so sánh tổng hợp chi tiết

Bảng dưới đây đối chiếu toàn diện hai loại token:

| Tiêu chí so sánh | **ID Token (OIDC)** | **Access Token (OAuth 2.0)** |
| :--- | :--- | :--- |
| **Mục đích sử dụng** | Authentication, trả lời *"Bạn là ai?"* | Authorization, trả lời *"Bạn có quyền làm gì?"* |
| **Đối tượng tiêu thụ (`aud`)** | **Client**. | **Resource Server**. |
| **Client có được đọc?** | **Có**. Client bắt buộc giải mã và đọc thông tin. | **Không**. Client phải đối xử như **Opaque String**. |
| **Định dạng bắt buộc** | Bắt buộc là **JWT**. | Tùy chọn: **Opaque String** hoặc **JWT**. |
| **Ví dụ đời thực** | Hộ chiếu hoặc chứng minh nhân dân cá nhân. | Thẻ từ mở cửa phòng khách sạn. |
| **Các claim đặc trưng** | `sub`, `name`, `email`, `picture`. | `scope` (như `read`, `write`). |

---

## 6. Tổng kết

*   **Không nhầm lẫn:** **Access Token** dành cho API; **ID Token** dành cho Client.
*   **Opaque Access Token:** Giữ nguyên tắc hộp đen đối với **Access Token** trên Client để tránh ràng buộc logic mã nguồn khi định dạng **Access Token** thay đổi trên server.
*   **Nhiệm vụ tiếp theo:** Bài học kế tiếp hướng dẫn cách Client cấu hình request để xin cấp đồng thời cả hai loại token từ **Authorization Server**.

---

[← Back to README](../README.md)
