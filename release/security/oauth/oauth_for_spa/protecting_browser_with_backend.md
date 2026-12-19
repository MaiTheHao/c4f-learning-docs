# Mô hình Backend-for-Frontend (BFF) bảo vệ trình duyệt

## Table of Contents

- [1. Giới thiệu](#1-giới-thiệu)
- [2. Rủi ro cố hữu khi lưu token trong JavaScript](#2-rủi-ro-cố-hữu-khi-lưu-token-trong-javascript)
- [3. Giải pháp: kiến trúc Backend-for-Frontend (BFF)](#3-giải-pháp-kiến-trúc-backend-for-frontend-bff)
- [4. Quy trình hoạt động chi tiết](#4-quy-trình-hoạt-động-chi-tiết)
- [5. Ưu điểm của mô hình BFF](#5-ưu-điểm-của-mô-hình-bff)
- [6. Tổng kết](#6-tổng-kết)

Tài liệu này phân tích kiến trúc **Backend-for-Frontend (BFF)**, giải pháp bảo mật dành cho **Single Page Application (SPA)**, giúp loại bỏ **Access Token** khỏi phạm vi hoạt động của JavaScript và bảo vệ người dùng trước các lỗ hổng tấn công trình duyệt.

---

## 1. Giới thiệu

Trong các bài học trước, chúng ta đã khảo sát các giải pháp lưu trữ **Access Token** trực tiếp bằng JavaScript trên trình duyệt (LocalStorage, RAM, Service Worker). Dù cải thiện tính bảo mật, các phương án này đều phải **Trade-off** bằng độ phức tạp lập trình và không thể kháng 100% lỗ hổng **XSS**.

Kiến trúc **Backend-for-Frontend (BFF)** ra đời: thay vì tìm cách bảo vệ token trên trình duyệt, chúng ta **giữ sạch trình duyệt bằng cách không bao giờ cung cấp token cho JavaScript**.

---

## 2. Rủi ro cố hữu khi lưu token trong JavaScript

Bất kỳ vùng nhớ nào mà mã JavaScript của SPA có quyền đọc ghi trực tiếp (như LocalStorage, SessionStorage, RAM) đều có thể bị đọc trộm nếu ứng dụng dính lỗ hổng **XSS** qua thư viện bên thứ ba hoặc extension độc hại.

> [!IMPORTANT]
> **Nguyên tắc bảo mật vàng:**
> Nếu JavaScript của ứng dụng không bao giờ nhìn thấy và không bao giờ nắm giữ **Access Token**, kẻ tấn công khai thác lỗi **XSS** sẽ hoàn toàn **bất lực** trong việc đánh cắp token của hệ thống.

---

## 3. Giải pháp: kiến trúc Backend-for-Frontend (BFF)

Mô hình BFF bổ sung một máy chủ backend trung gian (**BFF Server**) nằm giữa ứng dụng frontend SPA và thế giới API bên ngoài:

*   **Proxy:** SPA không gọi trực tiếp API của **Resource Server**. Mọi request API từ trình duyệt bắt buộc gửi qua **BFF Server**.
*   **Quản lý OAuth tập trung:** **BFF Server** đóng vai trò **Confidential Client**, trực tiếp thực thi toàn bộ **Authorization Code Flow**, nhận **Access Token**/**Refresh Token** và lưu trữ chúng tuyệt mật trong session an toàn trên bộ nhớ server.
*   **Thiết lập cookie bảo mật:** BFF trả về trình duyệt một **Session ID** duy nhất thông qua **HttpOnly Secure Cookie**.

---

## 4. Quy trình hoạt động chi tiết

Mô hình BFF vận hành qua các bước sau:

1.  Người dùng truy cập ứng dụng và nhấn "Đăng nhập".
2.  JavaScript SPA gọi **BFF Server** yêu cầu đăng nhập.
3.  **BFF Server** chuyển hướng (302) người dùng sang **Authorization Server** kèm `code_challenge` của PKCE.
4.  Người dùng đăng nhập và xác nhận cấp quyền trên **Consent Screen**.
5.  **Authorization Server** chuyển hướng (302) quay lại **BFF Server** kèm **Authorization Code**.
6.  **BFF Server** gửi HTTP POST qua **Back Channel** để đổi code, kèm **Client Secret** và `code_verifier`.
7.  **Authorization Server** trả về **Access Token** và **Refresh Token**.
8.  **BFF Server** lưu token trong session an toàn trên bộ nhớ server.
9.  **BFF Server** thiết lập cookie (`HttpOnly`, `Secure`, `SameSite=Strict`) chứa **Session ID**.
10. JavaScript SPA gửi request API tới **BFF Server**, trình duyệt tự động đính kèm cookie.
11. **BFF Server** giải mã **Session ID** để lấy **Access Token** tương ứng.
12. **BFF Server** chuyển tiếp request kèm **Access Token** trong header tới **Resource Server**.
13. **Resource Server** trả về dữ liệu tài nguyên.
14. **BFF Server** trả dữ liệu JSON sạch về cho SPA.

### Phân tích chi tiết quy trình BFF

1.  **Giai đoạn đăng nhập (bước 2 - 7):** Toàn bộ luồng đổi code lấy token thực hiện hoàn toàn qua **Back Channel** giữa BFF và **Authorization Server**. Trình duyệt JavaScript không can thiệp hay nhìn thấy **Access Token**.
2.  **Thiết lập cookie (bước 9):** BFF trả về cookie mã hóa **Session ID**. Thuộc tính `HttpOnly` ngăn JavaScript của SPA đọc cookie này, triệt tiêu rủi ro rò rỉ **Session ID** do **XSS**.
3.  **Proxy API (bước 10 - 14):** Khi SPA gọi API, trình duyệt tự động đính kèm cookie session lên BFF. BFF tra cứu **Access Token** trong RAM hoặc Redis, gắn **Access Token** vào header và thay mặt SPA gọi **Resource Server**.

---

## 5. Ưu điểm của mô hình BFF

> [!TIP]
> **Lá chắn kép chống XSS và CSRF:**
> Để chống nguy cơ tấn công **CSRF (Cross-Site Request Forgery)** khi dùng cookie bảo mật, bạn bắt buộc phải cấu hình cookie session với các cờ bảo mật:
> *   `HttpOnly`: Ngăn mã độc XSS đọc cookie.
> *   `Secure`: Chỉ cho phép truyền cookie qua HTTPS.
> *   `SameSite=Strict` hoặc `SameSite=Lax`: Chặn trình duyệt tự động gửi cookie khi request phát ra từ website bên thứ ba, triệt tiêu nguy cơ **CSRF**.

*   **Bảo vệ Client Secret:** **BFF Server** hoạt động trên môi trường đóng, cho phép cấu hình là **Confidential Client** để dùng `Client Secret` xác thực ứng dụng chặt chẽ hơn.
*   **Đơn giản hóa frontend:** Mã nguồn SPA JavaScript sạch sẽ, không cần viết logic băm **PKCE** phức tạp, không cần quản lý thời gian sống của token, chỉ cần gọi API thông thường qua cookie session.

---

## 6. Tổng kết

*   Mô hình **Backend-for-Frontend (BFF)** là giải pháp được khuyến nghị nhiều nhất trong đặc tả **OAuth for Browser-Based Apps** để bảo vệ SPA.
*   **Hạn chế:** Đòi hỏi duy trì và vận hành một máy chủ backend động (NodeJS, .NET, Java), không phù hợp với ứng dụng SPA lưu trữ tĩnh hoàn toàn trên AWS S3 hay GitHub Pages.
*   **Chuyên đề tiếp theo:** Mô-đun cuối chuyển sang **OpenID Connect (OIDC)** để khám phá cách xác thực danh tính người dùng bằng **ID Token**.

---

[← Back to README](../README.md)
