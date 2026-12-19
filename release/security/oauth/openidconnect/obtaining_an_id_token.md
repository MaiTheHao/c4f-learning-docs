# Quy trình thu nhận ID Token

## Table of Contents

- [1. Thu nhận ID Token cùng Access Token](#1-thu-nhận-id-token-cùng-access-token)
- [2. Vai trò bắt buộc của scope "openid"](#2-vai-trò-bắt-buộc-của-scope-openid)
- [3. Thu nhận ID Token qua Back Channel](#3-thu-nhận-id-token-qua-back-channel)
- [4. Thu nhận ID Token qua Front Channel (Implicit Flow) và rủi ro](#4-thu-nhận-id-token-qua-front-channel-implicit-flow-và-rủi-ro)
- [5. Các scope mở rộng để lấy thông tin người dùng](#5-các-scope-mở-rộng-để-lấy-thông-tin-người-dùng)
- [6. Lưu ý bảo mật quan trọng](#6-lưu-ý-bảo-mật-quan-trọng)
- [7. Tổng kết](#7-tổng-kết)

Tài liệu này hướng dẫn các phương thức cấu hình yêu cầu thu nhận **ID Token** từ **Authorization Server**, vai trò của scope `openid` bắt buộc, cơ chế tối ưu hóa xác thực ở **Back Channel** và danh sách các OIDC scope chuẩn hóa.

---

## 1. Thu nhận ID Token cùng Access Token

Trong phần lớn kịch bản thực tế, **Client** muốn thu nhận đồng thời cả hai loại token trong cùng một phiên đăng nhập:

1.  **Access Token:** Đính kèm khi gửi lên **Resource Server** để thực hiện tác vụ tài nguyên.
2.  **ID Token:** Giải mã trực tiếp để lấy thông tin cá nhân hiển thị lên giao diện người dùng cục bộ.

Phương thức tối ưu và an toàn nhất hiện nay là thực thi **Authorization Code Flow kết hợp PKCE** và đính kèm scope `openid`.

---

## 2. Vai trò bắt buộc của scope "openid"

Để báo cho **Authorization Server** biết ứng dụng khách muốn kích hoạt giao thức **OpenID Connect (OIDC)** để nhận **ID Token** thay vì chỉ phân quyền OAuth 2.0:

> [!IMPORTANT]
> **Scope "openid" là bắt buộc:**
> Bạn bắt buộc phải khai báo scope có tên chính xác là `openid` bên trong danh sách tham số `scope` của GET request ban đầu gửi lên **Authorization Endpoint**.
> Nếu thiếu scope `openid`, **Authorization Server** sẽ chỉ đối xử request như một luồng OAuth 2.0 thông thường và **tuyệt đối không trả về ID Token**.

---

## 3. Thu nhận ID Token qua Back Channel

Khi trình duyệt của người dùng được chuyển hướng quay lại SPA hoặc Web Server kèm **Authorization Code**:

*   Ứng dụng gửi POST request trực tiếp qua **Back Channel** để đổi **Authorization Code** lấy token.
*   **Authorization Server** trả về gói JSON chứa đồng thời cả hai token:

```json
{
  "access_token": "yT98s...OpaqueAccessToken",
  "token_type": "Bearer",
  "expires_in": 3600,
  "id_token": "eyJhbGciOiJSUzI1Ni...AnIDTokenJWT"
}
```

> [!TIP]
> **Tối giản hóa bước Signature Validation ở Back Channel:**
> Khi ứng dụng nhận **ID Token** trực tiếp từ **Back Channel** (gửi request HTTPS từ backend tới **Token Endpoint**), bạn có thể **bỏ qua bước xác thực chữ ký số** của **ID Token**.
> Kết nối HTTPS trực tiếp bảo đảm dữ liệu đến từ nguồn tin cậy 100%, nên bạn chỉ cần giải mã Base64URL phần Payload và đọc thông tin trực tiếp, giúp tối giản mã nguồn và loại bỏ sự phụ thuộc vào thư viện giải mã JWT phức tạp trên backend.

---

## 4. Thu nhận ID Token qua Front Channel (Implicit Flow) và rủi ro

Một phương thức thay thế cũ là gọi trực tiếp qua **Front Channel** bằng tham số `response_type=id_token` hoặc `response_type=id_token token` (**Implicit Flow**).

*   **Cơ chế:** **Authorization Server** trả thẳng **ID Token** về trình duyệt của người dùng trên URL redirect mà không qua bước đổi code trung gian.

> [!WARNING]
> **Nguy hiểm của Implicit Flow:**
> Việc truyền tải **ID Token** trực tiếp qua URL của **Front Channel** khiến token dễ bị lộ trong lịch sử duyệt web hoặc bị **Browser Extension** đánh cắp.
> Khác với **Back Channel**, nếu nhận **ID Token** qua **Front Channel**, **bước xác thực chữ ký số JWT bắt buộc phải thực hiện nghiêm ngặt** để chống tấn công mạo danh (**IdP Spoofing**). Luồng **Implicit Flow** hiện đã bị khuyến nghị loại bỏ hoàn toàn.

---

## 5. Các scope mở rộng để lấy thông tin người dùng

Bên cạnh scope `openid` bắt buộc để phát hành **ID Token** cơ bản (chỉ chứa metadata và ID người dùng `sub`), đặc tả OIDC định nghĩa 4 scope chuẩn hóa giúp xin thêm thông tin chi tiết của người dùng:

| OIDC Scope | Các claim tương ứng được thêm vào ID Token | Ý nghĩa dữ liệu |
| :--- | :--- | :--- |
| `profile` | `name`, `family_name`, `given_name`, `picture`, `preferred_username` | Thông tin hồ sơ cá nhân hiển thị công khai (tên, avatar). |
| `email` | `email`, `email_verified` | Địa chỉ email và trạng thái xác thực. |
| `address` | `address` | Địa chỉ thực tế của người dùng. |
| `phone` | `phone_number`, `phone_number_verified` | Số điện thoại liên lạc. |

---

## 6. Lưu ý bảo mật quan trọng

> [!CAUTION]
> **Rò rỉ PII:**
> Nhiều **Authorization Server** cấu hình mặc định sẽ **không đưa các thông tin nhạy cảm** (như địa chỉ, số điện thoại) trực tiếp vào **ID Token** để tránh phơi bày thông tin cá nhân trên trình duyệt.
> Thay vào đó, Client bắt buộc phải dùng **Access Token** gửi POST lên một API endpoint bảo mật của **Authorization Server** gọi là **UserInfo Endpoint** để nhận thông tin cá nhân dạng JSON sạch qua **Back Channel**.

---

## 7. Tổng kết

*   Luôn yêu cầu scope `openid` trong luồng **Authorization Code Flow kết hợp PKCE** để nhận **ID Token** an toàn qua **Back Channel**.
*   Sử dụng các scope mở rộng như `profile`, `email` một cách tinh gọn để lấy đúng và đủ thông tin cần thiết.
*   **Chuyên đề tiếp theo:** Tìm hiểu luồng nâng cao phối hợp song song cả **Front Channel** và **Back Channel** trong OIDC, gọi là **Hybrid OpenID Connect Flow**.

---

[← Back to README](../README.md)
