# ID Token là gì? Khái niệm về OpenID Connect

## Table of Contents

- [1. Giới thiệu về OpenID Connect](#1-giới-thiệu-về-openid-connect)
- [2. Bản chất của ID Token](#2-bản-chất-của-id-token)
- [3. Cấu trúc của ID Token (JWT)](#3-cấu-trúc-của-id-token-jwt)
- [4. Các claim tiêu chuẩn trong Payload](#4-các-claim-tiêu-chuẩn-trong-payload)
- [5. Tổng kết](#5-tổng-kết)

Tài liệu này cung cấp kiến thức nền tảng về **OpenID Connect (OIDC)**, bản chất và chức năng của **ID Token**, cấu trúc của **JSON Web Token (JWT)** và bảng phân tích các **Claim** định danh tiêu chuẩn.

---

## 1. Giới thiệu về OpenID Connect

Dù đặc tả gốc OAuth 2.0 giải quyết tốt bài toán phân quyền truy cập API bằng **Access Token**, nó bỏ trống mảnh ghép **Authentication**. Nhiều nhà phát triển trước đây đã lạm dụng **Access Token** để làm tính năng đăng nhập, dẫn đến các lỗ hổng bảo mật nghiêm trọng.

**OpenID Connect (OIDC)** ra đời năm 2014 như một **Identity Layer** xây dựng trực tiếp trên OAuth 2.0 nhằm:

*   Chuẩn hóa giao thức xác thực danh tính người dùng.
*   Cung cấp thông tin nhận dạng người dùng cho ứng dụng khách một cách an toàn và nhất quán.

---

## 2. Bản chất của ID Token

> [!NOTE]
> **Quy định bắt buộc của OIDC:**
> Trong khi `Access Token` của OAuth không được đặc tả quy định định dạng cụ thể nào (có thể là chuỗi ngẫu nhiên opaque string hoặc **JWT** tùy cài đặt của server), thì **ID Token của OpenID Connect bắt buộc phải là JSON Web Token (JWT)** được ký số.

**ID Token** hoạt động như một chiếc hộ chiếu kỹ thuật số do **Authorization Server** phát hành. Ứng dụng khách (**Client**) nhận **ID Token** có thể giải mã và đọc thông tin để hiển thị tên, email, avatar của người dùng lên giao diện ngay lập tức mà không cần gọi thêm API nào khác.

---

## 3. Cấu trúc của ID Token (JWT)

Do bắt buộc là **JSON Web Token (JWT)**, **ID Token** được chia thành 3 phần ngăn cách bởi dấu chấm (`.`): `Header.Payload.Signature`.

*   **Header:** JSON mã hóa Base64URL chứa metadata về thuật toán ký (ví dụ RS256, HS256) và định danh khóa công khai (`kid`) dùng để ký token.
*   **Payload:** JSON mã hóa Base64URL chứa thông tin nhận dạng người dùng và các tham số kiểm soát thời hạn của token.
*   **Signature:** Chữ ký mật mã được tạo bằng cách ký kết hợp `Header` và `Payload` bằng **Private Key** của **Authorization Server**, giúp Client xác minh tính toàn vẹn của token và chống giả mạo dữ liệu.

---

## 4. Các claim tiêu chuẩn trong Payload

Các thuộc tính bên trong Payload của JWT được gọi là **Claim**. Đặc tả OIDC định nghĩa các Claim tiêu chuẩn bắt buộc phải có để đảm bảo tính đồng bộ toàn cầu:

| Claim | Tên đầy đủ | Ý nghĩa kỹ thuật |
| :--- | :--- | :--- |
| `sub` | Subject | **Định danh duy nhất** của người dùng trong hệ thống **Authorization Server** (ví dụ ID tài khoản, username). Không bao giờ trùng lặp giữa hai người dùng khác nhau. |
| `iss` | Issuer | Định danh của máy chủ phát hành token, thường là một URL HTTPS. |
| `aud` | Audience | Đối tượng nhận token, bắt buộc phải trùng khớp với `client_id` của ứng dụng khách. |
| `iat` | Issued At | Thời điểm phát hành token dưới dạng Unix timestamp. |
| `exp` | Expiration Time | Thời điểm token hết hạn. Client phải từ chối sử dụng token nếu thời gian hiện tại vượt quá mốc này. |

Ngoài các claim hệ thống trên, tùy theo `scope` được người dùng phê duyệt, Payload của **ID Token** có thể chứa thêm thông tin cá nhân:

*   `name`: Tên đầy đủ của người dùng (ví dụ `"Mai Thế Hào"`).
*   `email`: Địa chỉ email.
*   `email_verified`: Boolean xác nhận email đã được xác minh.
*   `picture`: URL ảnh đại diện (avatar).

---

## 5. Tổng kết

*   **OIDC** là tiêu chuẩn quốc tế về xác thực danh tính xây dựng trên OAuth 2.0.
*   **ID Token** là một JWT chứa các claim nhận diện người dùng như `sub`, `name`, `email`, được ký số để chống giả mạo.
*   **Chuyên đề tiếp theo:** Phân tích khác biệt giữa **ID Token** và **Access Token** để tránh các lỗi thiết kế kiến trúc bảo mật thường gặp.

---

[← Back to README](../README.md)
