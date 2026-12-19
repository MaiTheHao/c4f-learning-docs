# Luồng Hybrid trong OpenID Connect (OIDC Hybrid Flow)

## Table of Contents

- [1. Giới thiệu về Hybrid Flow trong OIDC](#1-giới-thiệu-về-hybrid-flow-trong-oidc)
- [2. Các loại response_type trong OAuth và OIDC](#2-các-loại-response_type-trong-oauth-và-oidc)
- [3. Các chế độ Hybrid trong OIDC](#3-các-chế-độ-hybrid-trong-oidc)
- [4. Nguy cơ bảo mật khi dùng response_type chứa "token"](#4-nguy-cơ-bảo-mật-khi-dùng-response_type-chứa-token)
- [5. Luồng response_type=code id_token](#5-luồng-response_typecode-id_token)
- [6. Vai trò của claim c_hash chống Code Injection](#6-vai-trò-của-claim-c_hash-chống-code-injection)
- [7. Khuyến nghị bảo mật hiện đại: PKCE thay thế Hybrid](#7-khuyến-nghị-bảo-mật-hiện-đại-pkce-thay-thế-hybrid)
- [8. Tổng kết](#8-tổng-kết)

Tài liệu này phân tích cơ chế vận hành của **OIDC Hybrid Flow**, sự kết hợp các `response_type`, vai trò mật mã học của claim `c_hash` trong việc chống **Code Injection**, và khuyến nghị bảo mật hiện đại thay thế.

---

## 1. Giới thiệu về Hybrid Flow trong OIDC

Trong kiến trúc ứng dụng Web phức tạp, có những thời điểm **Client** muốn lấy thông tin định danh người dùng thật nhanh ở **Front Channel** để kết xuất ngay giao diện, nhưng vẫn muốn giữ quá trình cấp phát **Access Token** an toàn ở **Back Channel**.

Để giải quyết bài toán này, đặc tả OpenID Connect định nghĩa cơ chế **Hybrid Flow**, cho phép trả về các loại token khác nhau ở các bước chuyển tiếp khác nhau trong cùng một luồng giao dịch.

---

## 2. Các loại response_type trong OAuth và OIDC

Tham số `response_type` khai báo ở GET request ban đầu cho **Authorization Server** biết Client muốn nhận dữ liệu gì ở URL redirect:

*   `response_type=code`: Chỉ nhận **Authorization Code**.
*   `response_type=token`: Chỉ nhận **Access Token** qua **Front Channel**; thuộc **Implicit Flow** và đã bị cấm.
*   `response_type=id_token`: Chỉ nhận **ID Token** qua **Front Channel**; thuộc **OIDC Implicit**.

---

## 3. Các chế độ Hybrid trong OIDC

**Hybrid Flow** được kích hoạt khi kết hợp nhiều giá trị cách nhau bởi dấu cách (` ` hoặc `%20`) trong tham số `response_type`:

*   `response_type=code id_token`: Trả đồng thời **Authorization Code** và **ID Token** tại **Front Channel**.
*   `response_type=code token`: Trả **Authorization Code** và **Access Token** tại **Front Channel**.
*   `response_type=code id_token token`: Trả cả 3 dữ liệu tại **Front Channel**.

---

## 4. Nguy cơ bảo mật khi dùng response_type chứa "token"

> [!WARNING]
> **Cấm tuyệt đối các response_type chứa chữ "token":**
> Các nhóm làm việc của đặc tả OAuth và OIDC khuyến cáo **không bao giờ sử dụng** các chế độ hybrid chứa chữ `token` (như `code token` hay `code id_token token`).
> Nguyên nhân là chúng trả thẳng **Access Token** qua **Front Channel** (URL redirect), môi trường kém an toàn trên trình duyệt.

Nếu loại bỏ các luồng chứa `token`, luồng hỗn hợp duy nhất còn cân nhắc là **`response_type=code id_token`**.

---

## 5. Luồng response_type=code id_token

Luồng hỗn hợp trả **ID Token** sớm ở **Front Channel** và **Access Token** muộn ở **Back Channel** qua các bước:

1.  Người dùng nhấn "Đăng nhập".
2.  Trình duyệt gửi request ủy quyền tới **Authorization Server** với `scope: "openid profile"` và `response_type: "code id_token"`.
3.  **Authorization Server** hiển thị trang xác thực và **Consent Screen**.
4.  Người dùng chấp thuận cấp quyền.
5.  **Authorization Server** chuyển hướng (302) về Client kèm **Authorization Code** và **ID Token** qua **Front Channel**.
6.  Trình duyệt nhận code và **ID Token**.
7.  Client giải mã **ID Token** để hiển thị avatar, đồng thời **bắt buộc xác thực chữ ký số và claim `c_hash`**.
8.  Client gửi HTTP POST qua **Back Channel** kèm code và **Client Secret** để đổi **Access Token**.
9.  **Authorization Server** trả về **Access Token**.
10. Client gọi API bằng **Access Token**.
11. **Resource Server** trả dữ liệu API.

---

## 6. Vai trò của claim c_hash chống Code Injection

Khi nhận đồng thời **ID Token** và **Authorization Code** qua **Front Channel** ở bước 5 và 6, làm thế nào Client tin tưởng mã `code` nhận được là sạch và không bị kẻ tấn công đánh tráo trên trình duyệt?

Đặc tả OIDC đưa thêm claim **`c_hash`** vào Payload của **ID Token**:

```text
c_hash = Base64URL( Tả_nửa_phần_đầu( SHA256( authorization_code ) ) )
```

> [!IMPORTANT]
> **Quy trình bắt buộc đối với lập trình viên Client:**
> Khi nhận **ID Token** và code ở **Front Channel**:
> 1.  Client giải mã **ID Token** và tính hash SHA256 của chuỗi `code` nhận được.
> 2.  Cắt lấy nửa đầu của chuỗi hash (128 bit đầu tiên) rồi mã hóa Base64URL.
> 3.  Đối chiếu khớp 100% với claim `c_hash` trong **ID Token**.
> 4.  **Nếu không khớp:** Hủy bỏ toàn bộ giao dịch ngay lập tức vì code đã bị giả mạo hoặc tiêm vào (**Code Injection**).

---

## 7. Khuyến nghị bảo mật hiện đại: PKCE thay thế Hybrid

Giải thuật `c_hash` của **Hybrid Flow** đặt gánh nặng lập trình lớn lên nhà phát triển: họ phải tự viết code băm SHA256 và đối khớp thủ công chính xác. Nếu bỏ qua bước này, hệ thống sẽ mở toang cửa cho kẻ tấn công.

Do đó, các khuyến nghị bảo mật OAuth hiện đại đưa ra lời khuyên:

> [!TIP]
> **Chuyển đổi sang Authorization Code Flow kết hợp PKCE:**
> *   Thay vì dùng **Hybrid Flow** phức tạp, hãy sử dụng **Authorization Code Flow** tiêu chuẩn kết hợp **PKCE** với `response_type=code` và scope `openid`.
> *   **PKCE** giúp chốt chặn và xác thực mã ủy quyền **tự động ở phía Authorization Server** mà không cần lập trình viên Client tự tính `c_hash` thủ công.
> *   Client nhận đồng thời **Access Token** và **ID Token** qua kết nối **Back Channel** bằng HTTPS, loại bỏ việc phải viết mã xác thực chữ ký JWT phức tạp.

---

## 8. Tổng kết

*   **Hybrid Flow (`code id_token`)** lấy thông tin danh tính sớm ở **Front Channel** và **Access Token** an toàn ở **Back Channel**.
*   **Bảo vệ bằng `c_hash`:** Claim `c_hash` là vũ khí mật mã để Client tự phát hiện tấn công **Code Injection** khi chạy trên **Front Channel**.
*   **Khuyến nghị tối ưu:** Luôn ưu tiên **Authorization Code Flow kết hợp PKCE** để tận dụng khả năng bảo mật tự động của server, giúp mã nguồn Client ngắn gọn và an toàn.

---

[← Back to README](../README.md)
