# Quy trình đăng ký OAuth Client

## Table of Contents

- [1. Khái niệm đăng ký Client](#1-khái-niệm-đăng-ký-client)
- [2. Quy trình thực tế đăng ký](#2-quy-trình-thực-tế-đăng-ký)
- [3. Các metadata yêu cầu khi đăng ký](#3-các-metadata-yêu-cầu-khi-đăng-ký)
- [4. Bảo mật Redirect URI](#4-bảo-mật-redirect-uri)
- [5. Cấp phát Client ID và Client Secret](#5-cấp-phát-client-id-và-client-secret)
- [6. Lưu ý quan trọng khi sử dụng Client Secret](#6-lưu-ý-quan-trọng-khi-sử-dụng-client-secret)
- [7. Tổng kết](#7-tổng-kết)

Tài liệu này hướng dẫn quy trình đăng ký ứng dụng khách (**OAuth Client Registration**), các metadata cần thiết, vai trò mật mã học của **Client ID**/**Client Secret** và giải pháp bảo vệ **Redirect URI** trước các nguy cơ tấn công mạng.

---

## 1. Khái niệm đăng ký Client

Trước khi ứng dụng khách (**Client**) có thể bắt đầu bất kỳ luồng ủy quyền OAuth 2.0 nào với **Authorization Server**, nó bắt buộc phải được đăng ký danh tính chính thức trên máy chủ xác thực.

Quá trình đăng ký thực hiện hai nhiệm vụ cốt lõi:

1.  Khai báo các thuộc tính logic của ứng dụng (tên, tên miền, redirect URL).
2.  Nhận thông tin xác thực mật mã để máy chủ nhận diện ứng dụng trong suốt quá trình chạy.

---

## 2. Quy trình thực tế đăng ký

*   **Public SaaS API:** Các dịch vụ lớn như Google, GitHub, Twitter hỗ trợ cổng thông tin tự phục vụ riêng cho nhà phát triển (**Developer Portal**). Bạn chỉ cần tạo tài khoản Developer, tạo dự án mới, khai báo thông tin và nhận khóa xác thực ngay lập tức.
*   **Enterprise API:** Các dịch vụ lưu trữ nội bộ hoặc private API thường không hỗ trợ tự đăng ký. Bạn cần gửi yêu cầu cấu hình (thường qua tệp YAML, GitOps hoặc hệ thống ticket hỗ trợ) để admin cấu hình và cung cấp khóa bí mật an toàn.

---

## 3. Các metadata yêu cầu khi đăng ký

Khi đăng ký, **Authorization Server** sẽ yêu cầu bạn khai báo các metadata cơ bản:

*   **Application Name:** Tên thương hiệu hiển thị công khai trên **Consent Screen** để người dùng nhận diện ứng dụng.
*   **Application Logo:** Hiển thị trên giao diện xác thực của **Authorization Server**.
*   **Terms of Service & Privacy Policy URLs:** Đường dẫn chính sách bảo mật và điều khoản sử dụng, bắt buộc với các ứng dụng công khai để người dùng duyệt trước khi đồng ý cấp quyền.
*   **Client Type:** Khai báo rõ ứng dụng là *Confidential* (Web App server-side) hay *Public* (SPA/Mobile App) để server áp dụng chính sách cấp **Refresh Token** và bật CORS thích hợp.

---

## 4. Bảo mật Redirect URI

> [!IMPORTANT]
> **Redirect URI là thông số cấu hình tối quan trọng nhất khi đăng ký:**
> **Redirect URI** là địa chỉ máy chủ của bạn mà **Authorization Server** sẽ gửi người dùng quay trở lại kèm **Authorization Code** sau khi đăng nhập thành công.

### Ràng buộc bảo mật của Redirect URI

*   **Chống Open Redirect Attack:** Kẻ tấn công có thể cố tình gửi **Client ID** của ứng dụng bạn nhưng điền tham số redirect URI trỏ về server độc hại của hắn. Nếu **Authorization Server** không có whitelist đăng ký trước để đối chiếu, nó sẽ gửi thẳng **Authorization Code** về server của kẻ tấn công.
*   **Cấm tuyệt đối Wildcard:** Cấm các cấu hình lỏng lẻo như `https://*.example.com` hoặc `https://example.com/oauth/callback?*`. Kẻ tấn công có thể lợi dụng wildcard này để tiêm đường dẫn phụ độc hại và vượt qua bước kiểm tra regex của server.

---

## 5. Cấp phát Client ID và Client Secret

Sau khi hoàn tất đăng ký, **Authorization Server** trả về cặp thông tin xác thực mật mã:

*   `Client ID`: Chuỗi ký tự công khai duy nhất đại diện cho ứng dụng. Bạn có thể đưa **Client ID** vào mã nguồn, tệp JavaScript (SPA) hoặc nhúng trong URL chuyển hướng.
*   `Client Secret`: Chuỗi ký tự ngẫu nhiên có độ dài mật mã lớn, hoạt động như **mật khẩu của ứng dụng**. **Client Secret** chỉ được dùng ở kết nối **Back Channel** để xác thực danh tính thực của ứng dụng khi đổi **Authorization Code** lấy token.

---

## 6. Lưu ý quan trọng khi sử dụng Client Secret

> [!WARNING]
> **Quy tắc vàng về bảo vệ Client Secret:**
> *   Nếu ứng dụng là **Public Client** (Mobile App, JavaScript SPA), khi đăng ký **Authorization Server** sẽ chỉ cấp `Client ID` mà **không cấp `Client Secret`**.
> *   Nếu bạn vô tình nhận được **Client Secret** cho một SPA hoặc Mobile App, **tuyệt đối không được đưa nó vào mã nguồn**. Bất kỳ ai cũng có thể mở công cụ Inspect Element (F12) hoặc decompile tệp `.apk`/`.ipa` để đánh cắp secret trong vài giây.
> *   **Client Secret** chỉ được lưu trữ an toàn trong biến môi trường (`.env`) hoặc tệp cấu hình bảo mật ở Web Server backend của **Confidential Client**, nơi người dùng đầu cuối không có quyền truy cập trực tiếp.

---

## 7. Tổng kết

*   **Đăng ký chính xác:** Luôn khai báo chính xác thuộc tính ứng dụng, đặc biệt là **Client Type**, khi đăng ký trên **Authorization Server**.
*   **Whitelist tuyệt đối:** Đăng ký chính xác, cụ thể các **Redirect URI** (dùng giao thức HTTPS bảo mật) và tuyệt đối không dùng wildcard.
*   **Bảo mật khóa:** Bảo vệ **Client Secret** giống như mật khẩu cơ sở dữ liệu, chỉ sử dụng trên môi trường server-side an toàn.

---

[← Back to README](../README.md)
