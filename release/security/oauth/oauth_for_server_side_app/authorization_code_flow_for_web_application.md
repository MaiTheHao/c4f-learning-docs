# Authorization Code Flow cho Web Application (server-side)

## Table of Contents

- [1. Tổng quan về Authorization Code Flow cho Web Application](#1-tổng-quan-về-authorization-code-flow-cho-web-application)
- [2. Luồng hoạt động chi tiết](#2-luồng-hoạt-động-chi-tiết)
- [3. Phân tích từng bước thực hiện](#3-phân-tích-từng-bước-thực-hiện)
- [4. Tìm hiểu sâu về cơ chế PKCE cho Web Server](#4-tìm-hiểu-sâu-về-cơ-chế-pkce-cho-web-server)
- [5. Chi tiết các tham số kỹ thuật trong request](#5-chi-tiết-các-tham-số-kỹ-thuật-trong-request)
- [6. Cơ chế sử dụng Refresh Token](#6-cơ-chế-sử-dụng-refresh-token)
- [7. Tổng kết](#7-tổng-kết)
- [Related](#related)

Tài liệu này phân tích quy trình thực thi **Authorization Code Flow** kết hợp **PKCE** dành cho ứng dụng web chạy trên môi trường máy chủ (**Confidential Client**), giúp bảo vệ token tuyệt mật qua kết nối **Back Channel**.

---

## 1. Tổng quan về Authorization Code Flow cho Web Application

Đối với các ứng dụng web truyền thống chạy trên máy chủ backend (như Java Spring Boot, NodeJS, .NET), mã nguồn và `Client Secret` được lưu trữ an toàn đằng sau tường lửa.

Mục tiêu của **Authorization Code Flow** là:

*   Chèn người dùng vào quá trình đăng nhập qua trình duyệt để xác thực tập trung.
*   **Chỉ truyền tải Access Token qua Back Channel** trực tiếp giữa Web Server của bạn và **Authorization Server**, tuyệt đối không để token xuất hiện hoặc bị lưu lại trên trình duyệt của người dùng.

---

## 2. Luồng hoạt động chi tiết

Luồng được thực hiện qua các bước sau:

1.  Người dùng nhấn "Đăng nhập" trên trình duyệt.
2.  Web App backend sinh ngẫu nhiên `Code Verifier` và tính hash SHA256 thành `Code Challenge`.
3.  Backend chuyển hướng trình duyệt (HTTP 302) tới **Authorization Server** kèm `code_challenge`, `client_id` và `redirect_uri`.
4.  Trình duyệt gửi yêu cầu ủy quyền qua **Front Channel**.
5.  **Authorization Server** hiển thị trang đăng nhập và **Consent Screen** xin quyền.
6.  Người dùng đăng nhập và xác nhận cấp quyền.
7.  **Authorization Server** chuyển hướng (HTTP 302) kèm **Authorization Code**.
8.  Trình duyệt trả **Authorization Code** về `redirect_uri` của backend.
9.  Backend gửi HTTP POST qua **Back Channel** để đổi code lấy token, kèm `client_id`, `client_secret` và `code_verifier`.
10. **Authorization Server** xác thực `client_secret` và băm `code_verifier` để đối chiếu `code_challenge`.
11. **Authorization Server** trả về **Access Token** và **Refresh Token**.
12. Backend gọi API kèm **Access Token** trong header `Authorization: Bearer ...`.
13. **Resource Server** trả về dữ liệu được bảo vệ của người dùng.
14. Backend kết xuất dữ liệu lên giao diện thông qua trình duyệt.

### Bảng giải thích chi tiết luồng hoạt động

| Thành phần/Bước | Vai trò/Mô tả | Chi tiết |
| :--- | :--- | :--- |
| **Bước 2, 3** | Khởi tạo PKCE trên server | Web App backend tự sinh chuỗi bí mật tạm thời `Code Verifier` cho riêng request này và băm SHA256 thành `Code Challenge` gửi ở kênh trước. |
| **Bước 7, 8** | Authorization Code | Vé tạm thời dùng **một lần**, có thời hạn rất ngắn (thường dưới 1 phút), được gửi qua kênh trước. Kẻ tấn công dù đánh cắp được cũng không thể sử dụng. |
| **Bước 9, 10** | Xác thực qua Back Channel | App server gửi POST request trực tiếp lên **Authorization Server**. Server kiểm tra đồng thời tính hợp lệ của `Client Secret` và đối chiếu hash PKCE trước khi phát hành token. |

---

## 3. Phân tích từng bước thực hiện

Các bước vận hành thực tế của luồng diễn ra như sau.

### Bước 3.1: Khởi động luồng và sinh khóa bí mật PKCE

Khi người dùng nhấn nút Đăng nhập trên trình duyệt, ứng dụng Web backend sinh một chuỗi văn bản ngẫu nhiên có độ bảo mật cao (từ 43 đến 128 ký tự), gọi là **PKCE Code Verifier**.

![Mã hóa PKCE trên Web Server](assets/step_1_create_pkce_secret.png)

Web App server tính băm SHA256 một chiều của chuỗi này để tạo **Code Challenge**, đồng thời lưu trữ chuỗi gốc `Code Verifier` an toàn trong bộ nhớ session server của phiên làm việc.

### Bước 3.2: Chuyển hướng người dùng qua Front Channel

Ứng dụng chuyển hướng trình duyệt của người dùng đến cổng **Authorization Server** bằng các tham số công khai: `client_id`, `redirect_uri`, `scope` và `code_challenge`.

![Gửi yêu cầu qua Front Channel](assets/step_2_redirect_to_auth_server.png)

> [!NOTE]
> **Front Channel là gì?**
> **Front Channel** là con đường dùng thanh địa chỉ của trình duyệt người dùng để chuyển tiếp thông điệp. Vì là kênh chuyển tiếp công khai, thông tin gửi đi tại đây bắt buộc chỉ là thông tin không nhạy cảm, như hash PKCE thay vì chuỗi mật mã gốc.

![Mô phỏng Front Channel qua thanh địa chỉ](assets/front_channel_explanation.png)

### Bước 3.3: Người dùng xác thực và nhận Authorization Code

Người dùng đăng nhập tài khoản trực tiếp trên **Authorization Server** và phê duyệt cấp quyền cho ứng dụng.

Khi hoàn tất, server tạo ra **Authorization Code** dùng một lần và chuyển hướng trình duyệt người dùng quay lại `redirect_uri` của ứng dụng kèm mã này trên query string.

![Trả về Authorization Code qua Front Channel](assets/step_3_return_auth_code.png)

### Bước 3.4: Đổi mã lấy token qua Back Channel

Ngay khi ứng dụng Web backend nhận được **Authorization Code** từ request chuyển hướng của trình duyệt, nó lập tức thiết lập kết nối **Back Channel** để gửi POST request HTTPS trực tiếp đến **Authorization Server**.

Request gửi đi các thông tin tuyệt mật: **Authorization Code**, `client_id`, `client_secret` và chuỗi gốc `code_verifier`.

![Gửi POST request qua Back Channel đổi Token](assets/step_4_back_channel_exchange.png)

**Authorization Server** xác thực `client_secret`, băm `code_verifier` để đối chiếu với `code_challenge` ban đầu. Nếu khớp, server phát hành **Access Token** và gửi trực tiếp về backend.

### Bước 3.5: Gọi API lấy dữ liệu bảo mật

Sau khi nhận **Access Token**, ứng dụng khách lưu trữ token an toàn trên server backend và đính kèm vào header để gọi các API bảo mật của **Resource Server** mà người dùng không nhìn thấy token.

![Gọi API an toàn](assets/step_5_call_api_with_token.png)

---

## 4. Tìm hiểu sâu về cơ chế PKCE cho Web Server

Ban đầu, **PKCE** (RFC 7636) được thiết kế dành riêng cho **Public Client** (như Mobile App) vốn không thể bảo vệ **Client Secret**. Tuy nhiên, khuyến nghị bảo mật OAuth hiện đại (OAuth 2.1) quy định:

> [!IMPORTANT]
> **Bắt buộc phải áp dụng PKCE cho cả Confidential Client có Client Secret:**
> **PKCE** giúp ngăn chặn triệt để **Authorization Code Injection Attack** (kẻ tấn công hoán đổi mã ủy quyền của nạn nhân để đăng nhập tài khoản của họ vào phiên làm việc của hắn), mà chốt chặn `Client Secret` thông thường không thể phát hiện và xử lý được.

---

## 5. Chi tiết các tham số kỹ thuật trong request

### 5.1. Request xin mã ủy quyền ban đầu (GET)

Client chuyển hướng trình duyệt người dùng đến **Authorization Endpoint** với các tham số sau:

```text
https://auth.company.com/authorize?
    response_type=code
    &client_id=web-app-client-123
    &redirect_uri=https://web-app.com/callback
    &scope=read:profile write:orders
    &state=xyzSecureState987
    &code_challenge=E9Melhoa2OwvFrGMTJguCH5yOFDpwUYzFxSAXwT4_o
    &code_challenge_method=S256
```

### 5.2. Request đổi mã lấy token (POST)

Client gửi POST request với body dạng `application/x-www-form-urlencoded` trực tiếp đến **Token Endpoint** qua **Back Channel**:

```http
POST /token HTTP/1.1
Host: auth.company.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https://web-app.com/callback
&client_id=web-app-client-123
&client_secret=super-secret-password-xyz
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOyXfc
```

---

## 6. Cơ chế sử dụng Refresh Token

Nếu phản hồi của **Authorization Server** trả kèm `Refresh Token`, ứng dụng của bạn có thể dùng nó để tự động xin **Access Token** mới khi **Access Token** cũ hết hạn mà không làm gián đoạn trải nghiệm người dùng.

Request làm mới token gửi qua POST như sau:

```http
POST /token HTTP/1.1
Host: auth.company.com
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token
&refresh_token=tGzv3JOkF0XG5Qx2TlKWIA
&client_id=web-app-client-123
&client_secret=super-secret-password-xyz
```

---

## 7. Tổng kết

*   **Authorization Code Flow** là tiêu chuẩn vàng an toàn nhất cho các ứng dụng Web server-side.
*   **Bảo vệ hai lớp:** Kết hợp kiểm tra `Client Secret` trên **Back Channel** và băm đối sánh **PKCE** giúp loại bỏ các lỗ hổng tấn công trung gian.
*   **Nhiệm vụ tiếp theo:** Bài học kế tiếp khảo sát cách điều chỉnh luồng này để chạy trên môi trường trình duyệt cho **Single Page Application (SPA)** khi hoàn toàn thiếu vắng **Client Secret**.

---

## Related

*   [Bảo vệ Token trong Trình duyệt](../oauth_for_spa/protecting_token_in_browser.md): quan hệ nối tiếp, sau khi **Authorization Code Flow** phát hành **Access Token**, bài toán **lưu trữ token an toàn trong môi trường SPA** bắt đầu.
*   [Front Channel & Back Channel](../api_security_concepts/front_channel_and_back_channel.md): định nghĩa nền tảng cho khái niệm phân tách kênh truyền mà **Authorization Code Flow** vận dụng để bảo vệ **Access Token**.

---

[← Back to README](../README.md)
