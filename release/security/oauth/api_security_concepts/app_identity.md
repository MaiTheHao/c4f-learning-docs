# Định danh ứng dụng trong OAuth 2.0

## Table of Contents

- [1. Khái niệm định danh ứng dụng](#1-khái-niệm-định-danh-ứng-dụng)
- [2. Cơ chế định danh trong Authorization Code Flow](#2-cơ-chế-định-danh-trong-authorization-code-flow)
- [3. Giải pháp cho Public Client: PKCE](#3-giải-pháp-cho-public-client-pkce)
- [4. Vai trò bảo mật của Redirect URI](#4-vai-trò-bảo-mật-của-redirect-uri)
- [5. Tổng kết](#5-tổng-kết)

Tài liệu này phân tích khái niệm **Application Identity** và **Client Identity**, cách xác thực danh tính ứng dụng thông qua **Client Secret**, giải pháp bảo vệ luồng cho **Public Client** bằng **PKCE**, và vai trò bảo mật của **Redirect URI**.

---

## 1. Khái niệm định danh ứng dụng

Trong đặc tả OAuth 2.0, mỗi **OAuth Client** đăng ký vào hệ thống là một thực thể riêng biệt. Định danh này giúp người dùng nhận diện ứng dụng trên **Consent Screen**: *"Ứng dụng X muốn truy cập vào tài khoản của bạn"*.

Mỗi ứng dụng sau khi đăng ký sẽ được cấp một cặp thông tin mật mã:

*   `client_id`: chuỗi công khai dùng để xác định ứng dụng trong suốt các luồng đi qua mạng.
*   `client_secret`: đóng vai trò mật khẩu của ứng dụng, được dùng để chứng thực danh tính thực sự của Client với **Authorization Server**.

> [!IMPORTANT]
> Nếu một ứng dụng là **Public Client** (chẳng hạn ReactJS SPA hoặc ứng dụng iOS/Android) và không bảo vệ được `client_secret`, thì về mặt mật mã học, hệ thống **không có cách nào xác thực chắc chắn danh tính thực sự của ứng dụng đó** chỉ thông qua `client_id`. Vì `client_id` là công khai, bất kỳ ai cũng có thể sao chép nó để tạo request giả mạo.

---

## 2. Cơ chế định danh trong Authorization Code Flow

Trong luồng **Authorization Code Flow** tiêu chuẩn dành cho **Confidential Client**, **Client Secret** bảo vệ danh tính ứng dụng qua hai giai đoạn:

1.  **Giai đoạn 1 (Front Channel):** Ứng dụng gửi `client_id` cùng `redirect_uri` qua trình duyệt của người dùng đến **Authorization Server**. Người dùng đăng nhập và server trả về **Authorization Code** tạm thời (hiệu lực dưới 1 phút) qua thanh địa chỉ trình duyệt.
2.  **Giai đoạn 2 (Back Channel):** Ứng dụng lấy **Authorization Code**, gửi POST request trực tiếp từ backend đến **Authorization Server** để đổi lấy **Access Token**. Ứng dụng gửi kèm `client_secret` để xác thực danh tính.

> [!NOTE]
> **Vai trò của Client Secret tại Giai đoạn 2:**
> Nếu kẻ tấn công nghe lén và đánh cắp được **Authorization Code** ở Giai đoạn 1, hắn vẫn **thất bại** ở Giai đoạn 2 vì không có `client_secret` của ứng dụng thật để vượt qua bước xác thực trên **Authorization Server**.

---

## 3. Giải pháp cho Public Client: PKCE

![Minh họa cơ chế PKCE cho Public Client](assets/app_identity_pkce.png)

Đối với **Public Client** như Mobile App hay SPA, do không có `client_secret`, nếu áp dụng **Authorization Code Flow** truyền thống, kẻ tấn công đánh cắp được **Authorization Code** sẽ lập tức đổi được **Access Token** mà không gặp chốt chặn nào.

Để giải quyết lỗ hổng này, đặc tả **PKCE (Proof Key for Code Exchange - RFC 7636)** ra đời:

*   **Cơ chế:** Trước khi bắt đầu luồng, Client tạo một khóa bí mật ngẫu nhiên dùng một lần gọi là `Code Verifier`, rồi tính hash SHA256 của nó gọi là `Code Challenge`.
*   **Giai đoạn 1:** Client gửi `Code Challenge` kèm request ban đầu qua **Front Channel**.
*   **Giai đoạn 2:** Khi đổi **Authorization Code** lấy **Access Token** qua **Back Channel**, Client gửi kèm chuỗi gốc `Code Verifier`. **Authorization Server** băm SHA256 `Code Verifier` và đối chiếu với `Code Challenge` nhận ở Giai đoạn 1.

> [!IMPORTANT]
> **Vai trò thực sự của PKCE:**
> PKCE không xác thực danh tính thực của ứng dụng (nó không ngăn kẻ tấn công tạo ứng dụng giả mạo dùng cùng `client_id`). Tuy nhiên, PKCE đảm bảo rằng **chỉ ứng dụng khách đã bắt đầu yêu cầu (đã sinh ra Code Verifier) mới có quyền đổi Authorization Code lấy Access Token**, từ đó chặn đứng cuộc tấn công **Authorization Code Interception Attack**.

---

## 4. Vai trò bảo mật của Redirect URI

Khi không có `client_secret`, **Redirect URI** chính là chốt chặn định danh duy nhất còn lại để **Authorization Server** xác minh tính chính danh của ứng dụng.

### 4.1. Sự khác biệt giữa Web Domain và Custom URL Schemes

*   **HTTPS Web Domain (SPA/Web App):** Có tính duy nhất toàn cầu. Chỉ người sở hữu tên miền `https://example-app.com` mới có thể cấu hình DNS và triển khai mã nguồn trên tên miền đó. Kẻ tấn công không thể chiếm quyền nhận **Redirect URI** HTTPS hợp pháp của bạn trừ khi hệ thống DNS bị tấn công.
*   **Custom URL Schemes (Mobile Apps):** Hoàn toàn **không duy nhất**. Nếu ứng dụng đăng ký scheme `myapp://redirect`, kẻ tấn công có thể phát hành ứng dụng độc hại trên cùng điện thoại và đăng ký cùng scheme `myapp://` để đánh chặn **Authorization Code**.

### 4.2. Giải pháp kỹ thuật bảo mật hiện đại cho App di động

Nhóm làm việc OAuth khuyến cáo các nhà phát triển ứng dụng di động chuyển từ **Custom URL Schemes** sang:

*   **Universal Links** trên iOS.
*   **App Links** trên Android.

Cơ chế này bắt buộc hệ điều hành di động kiểm tra tệp tin chứng thực số (lưu tại `.well-known/apple-app-site-association` hoặc `.well-known/assetlinks.json`) trên tên miền HTTPS thực tế của nhà phát triển trước khi cho phép ứng dụng tiếp nhận đường dẫn chuyển hướng. Nhờ đó, **Redirect URI** của Mobile App trở thành định danh an toàn duy nhất toàn cầu.

> [!WARNING]
> **Ràng buộc đăng ký Redirect URI nghiêm ngặt:**
> **Authorization Server** bắt buộc kiểm tra **Exact Match** 100% giữa **Redirect URI** do Client truyền lên và danh sách **Redirect URI** đã khai báo lúc đăng ký ứng dụng. Tuyệt đối không cho phép **Wildcard** (như `*`) để tránh lỗ hổng **Open Redirect**, vốn cho phép kẻ tấn công chuyển hướng mã ủy quyền về server của hắn.

---

## 5. Tổng kết

*   **Client Secret** là mật khẩu định danh tối cao của **Confidential Client**, bắt buộc phải bảo vệ tuyệt mật trên môi trường server-side.
*   **Public Client** không thể có danh tính mật mã đáng tin cậy. Do đó, việc triển khai **PKCE** và bảo mật nghiêm ngặt cấu hình **Redirect URI** (dùng HTTPS Web Domain hoặc Universal Links/App Links) là ranh giới phòng thủ cuối cùng để bảo vệ hệ thống.

---

[← Back to README](../README.md)
