# Authorization Code Flow cho Single Page Application (SPA)

## Table of Contents

- [1. Tại sao cần PKCE cho ứng dụng SPA?](#1-tại-sao-cần-pkce-cho-ứng-dụng-spa)
- [2. Luồng hoạt động PKCE cho SPA](#2-luồng-hoạt-động-pkce-cho-spa)
- [3. Phân tích từng bước của luồng PKCE](#3-phân-tích-từng-bước-của-luồng-pkce)
- [4. So sánh: luồng Web Server và luồng SPA](#4-so-sánh-luồng-web-server-và-luồng-spa)
- [5. Chi tiết các tham số kỹ thuật trong request](#5-chi-tiết-các-tham-số-kỹ-thuật-trong-request)
- [6. Tổng kết](#6-tổng-kết)

Tài liệu này phân tích quy trình thực thi **Authorization Code Flow kết hợp PKCE** dành cho **Single Page Application (SPA)** chạy hoàn toàn trên trình duyệt (**Public Client**), giải pháp loại bỏ **Client Secret** mà vẫn bảo đảm an toàn trước nguy cơ đánh chặn.

---

## 1. Tại sao cần PKCE cho ứng dụng SPA?

Như đã tìm hiểu ở bài học trước, ứng dụng JavaScript SPA chạy trên trình duyệt là **Public Client**, hoàn toàn không có khả năng bảo mật `Client Secret`.

Nếu sử dụng **Authorization Code Flow** truyền thống mà không có **Client Secret**:

*   **Authorization Code** trả về trình duyệt qua URL redirect có thể bị rò rỉ qua lịch sử duyệt web, **Browser Extension** hoặc lỗ hổng **XSS**.
*   Do không yêu cầu **Client Secret** ở bước đổi code, kẻ tấn công chiếm được **Authorization Code** có thể dễ dàng gửi POST request lên **Authorization Server** để lấy **Access Token** của người dùng.

Để vá lỗ hổng này, **PKCE (Proof Key for Code Exchange - RFC 7636)** được tích hợp làm lớp bảo vệ động cho quá trình trao đổi code mà không cần **Client Secret**.

---

## 2. Luồng hoạt động PKCE cho SPA

Luồng trao đổi token chạy bằng JavaScript trên trình duyệt diễn ra qua các bước:

1.  Người dùng nhấn "Đăng nhập".
2.  SPA sinh ngẫu nhiên `Code Verifier` bí mật và tính hash S256 thành `Code Challenge`.
3.  SPA chuyển hướng trình duyệt đến **Authorization Server** kèm `code_challenge`, `client_id` và `redirect_uri`.
4.  **Authorization Server** hiển thị trang đăng nhập và **Consent Screen**.
5.  Người dùng đăng nhập và xác nhận cấp quyền.
6.  **Authorization Server** chuyển hướng trình duyệt về SPA kèm **Authorization Code**.
7.  SPA gửi HTTP POST qua **Back Channel** với **Authorization Code** và `code_verifier`, không gửi **Client Secret**.
8.  **Authorization Server** băm `code_verifier` để đối chiếu `code_challenge` ban đầu.
9.  **Authorization Server** trả về **Access Token** và **Refresh Token**.
10. SPA gọi API kèm **Access Token** trong header `Authorization: Bearer ...`.
11. **Resource Server** trả về dữ liệu được bảo vệ của người dùng.
12. SPA hiển thị dữ liệu lên giao diện.

### Bảng giải thích chi tiết luồng PKCE

| Thành phần/Bước | Vai trò/Mô tả | Chi tiết |
| :--- | :--- | :--- |
| **Bước 2** | Khởi tạo cặp khóa PKCE | Trình duyệt SPA sinh ngẫu nhiên chuỗi bí mật dùng một lần (`Code Verifier`) và băm SHA256 thành `Code Challenge` để gửi đi. |
| **Bước 6** | Trả Authorization Code | **Authorization Code** được gửi về SPA qua **Front Channel**, xuất hiện trên URL của trình duyệt. |
| **Bước 7, 8** | Xác thực qua Back Channel không dùng secret | SPA gửi POST request trực tiếp qua **Back Channel** để đổi code, kèm chuỗi gốc `Code Verifier`. **Authorization Server** băm và đối sánh trước khi cấp token. |

---

## 3. Phân tích từng bước của luồng PKCE

### Bước 3.1: Khởi động luồng và sinh khóa bí mật PKCE

Khi người dùng kích hoạt đăng nhập, ứng dụng JavaScript chạy trên trình duyệt sinh một mã bí mật dùng một lần cho phiên đăng nhập, gọi là **Code Verifier**.

Mã này sau đó được băm một chiều bằng SHA256 và mã hóa Base64URL để tạo thành **Code Challenge**.

### Bước 3.2: Chuyển hướng người dùng qua Front Channel

SPA chuyển hướng trình duyệt đến **Authorization Endpoint** kèm các tham số `client_id`, `redirect_uri`, `scope`, `code_challenge` và `code_challenge_method=S256`.

![Luồng chuyển hướng qua Front Channel](assets/spa_auth_code_flow_overview.png)

### Bước 3.3: Xác thực và trả Authorization Code

Người dùng đăng nhập và chấp thuận quyền trên giao diện của **Authorization Server**. Server chuyển hướng trình duyệt quay lại SPA kèm **Authorization Code** tạm thời trên URL.

### Bước 3.4: Đổi mã lấy token qua Back Channel

Mã JavaScript trong SPA bắt được **Authorization Code** từ URL, lập tức gửi HTTPS POST trực tiếp qua **Back Channel** đến cổng **Authorization Server** để đổi lấy **Access Token**.

> [!IMPORTANT]
> **Điểm khác biệt chí mạng:**
> Request đổi token này **tuyệt đối không gửi Client Secret** vì SPA không có secret. Thay vào đó, SPA gửi kèm chuỗi văn bản gốc **Code Verifier**.
> *   **Authorization Server** băm SHA256 `Code Verifier` nhận được và đối chiếu với `Code Challenge` mà Client đã khai báo ở Bước 3.2.
> *   Nếu khớp, server phát hành **Access Token**.
> *   Nếu kẻ tấn công đánh cắp **Authorization Code** trên trình duyệt và gửi request đổi token, hắn sẽ **bị từ chối lập tức** vì không biết chuỗi bí mật `Code Verifier` gốc nằm trong RAM của SPA hợp pháp.

---

## 4. So sánh: luồng Web Server và luồng SPA

Bảng dưới đây đối chiếu khác biệt kỹ thuật cốt lõi giữa hai luồng:

| Tiêu chí | **Web Server Flow (Confidential)** | **SPA Flow (Public)** |
| :--- | :--- | :--- |
| **Client Secret** | **Bắt buộc**, gửi qua **Back Channel**. | **Tuyệt đối không sử dụng**. |
| **PKCE** | **Khuyến nghị mạnh mẽ** (OAuth 2.1 bắt buộc). | **Bắt buộc 100%**. |
| **Xác thực Client** | Thực hiện được vì **Authorization Server** tin tưởng Client nhờ secret. | Không thể thực hiện, chỉ dựa vào tính duy nhất của **Redirect URI**. |
| **Nơi lưu trữ token** | Lưu an toàn trên Server Session hoặc Database. | Lưu trên trình duyệt (RAM, Cookie HttpOnly, LocalStorage). |

---

## 5. Chi tiết các tham số kỹ thuật trong request

### 5.1. Request xin mã ủy quyền qua Front Channel (GET)

SPA chuyển hướng trình duyệt đến **Authorization Endpoint** với request GET sau:

```text
https://auth.company.com/authorize?
    response_type=code
    &client_id=spa-react-client-456
    &redirect_uri=https://my-spa.com/callback
    &scope=openid profile email
    &state=secureState123
    &code_challenge=E9Melhoa2OwvFrGMTJguCH5yOFDpwUYzFxSAXwT4_o
    &code_challenge_method=S256
```

### 5.2. Request đổi mã lấy token qua Back Channel (POST)

SPA gửi POST request trực tiếp tới **Token Endpoint** qua **Back Channel** với body `application/x-www-form-urlencoded`:

```http
POST /token HTTP/1.1
Host: auth.company.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https://my-spa.com/callback
&client_id=spa-react-client-456
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOyXfc
```

---

## 6. Tổng kết

*   **Authorization Code Flow kết hợp PKCE** là chuẩn bảo mật cao nhất hiện nay cho SPA, thay thế hoàn toàn **Implicit Flow** cũ.
*   **Loại bỏ secret:** **PKCE** giải quyết bài toán xác thực giao dịch đổi code mà không cần lưu trữ hay gửi **Client Secret**.
*   **Thách thức kế tiếp:** Sau khi lấy được **Access Token** về trình duyệt, việc lưu trữ token ở đâu để chống **XSS** được phân tích sâu ở bài học tiếp theo.

---

[← Back to README](../README.md)
