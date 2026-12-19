# Quy trình xác thực và sử dụng ID Token

## Table of Contents

- [1. Giới thiệu](#1-giới-thiệu)
- [2. Tại sao quy trình xác thực là bắt buộc?](#2-tại-sao-quy-trình-xác-thực-là-bắt-buộc)
- [3. Quy trình 5 bước xác thực ID Token chuẩn OIDC](#3-quy-trình-5-bước-xác-thực-id-token-chuẩn-oidc)
- [4. Trích xuất và tiêu thụ thông tin ID Token](#4-trích-xuất-và-tiêu-thụ-thông-tin-id-token)
- [5. Sự khác biệt về trách nhiệm xác thực: Front Channel và Back Channel](#5-sự-khác-biệt-về-trách-nhiệm-xác-thực-front-channel-và-back-channel)
- [6. Kịch bản cần xác thực lại token](#6-kịch-bản-cần-xác-thực-lại-token)
- [7. Tổng kết](#7-tổng-kết)

Tài liệu này hướng dẫn quy trình 5 bước xác thực **ID Token** chuẩn OIDC, giải pháp chống **Replay Attack** bằng claim `nonce`, khác biệt trách nhiệm kiểm tra giữa **Front Channel** và **Back Channel**, và cách tiêu thụ thông tin Claim an toàn.

---

## 1. Giới thiệu

Sau khi **Client** hoàn thành các bước yêu cầu và nhận **ID Token**, công việc tiếp theo là kiểm tra tính hợp lệ mật mã của token trước khi tin tưởng thông tin định danh bên trong để cho phép người dùng đăng nhập hệ thống.

---

## 2. Tại sao quy trình xác thực là bắt buộc?

**ID Token** là hộ chiếu định danh người dùng. Nếu ứng dụng khách bỏ qua bước xác thực mà trực tiếp giải mã đọc email hoặc ID trong Payload để cấp quyền đăng nhập cục bộ:

*   Kẻ tấn công có thể tự tạo một JWT giả mạo (tự ký bằng key của hắn, hoặc sửa email của nạn nhân trong Payload) và gửi trực tiếp lên endpoint đăng nhập của ứng dụng.
*   **Hậu quả:** Kẻ tấn công có thể đăng nhập vào bất kỳ tài khoản người dùng nào trong hệ thống, gây lỗ hổng mạo danh tài khoản.

---

## 3. Quy trình 5 bước xác thực ID Token chuẩn OIDC

Để đảm bảo tính chính danh của **ID Token**, Client bắt buộc thực thi quy trình kiểm tra gồm 5 bước:

### 3.1. Xác thực chữ ký số

*   **Mục tiêu:** Đảm bảo token được phát hành từ đúng **Authorization Server** hợp pháp và nội dung Payload không bị tráo đổi trên đường truyền.
*   **Cách làm:** Giải mã Header của JWT để lấy tham số `kid` (**Key ID**), truy vấn danh sách khóa công khai hợp pháp của **Authorization Server** qua **JWKS Endpoint** công khai, rồi dùng khóa công khai đó kết hợp thư viện bảo mật tiêu chuẩn để xác minh chữ ký.

> [!CAUTION]
> **Không tự viết code giải mã mật mã:**
> Luôn sử dụng thư viện giải mã và xác thực JWT tiêu chuẩn công nghiệp (như `jsonwebtoken`, `jose`). Tuyệt đối không tự viết code regex hoặc giải mã thủ công bước đối khớp chữ ký mật mã để tránh lỗi logic mật mã chí mạng.

### 3.2. Kiểm tra logic các claim hệ thống

Sau khi chữ ký số được xác minh, Client đối chiếu 4 claim logic bắt buộc trong Payload:

| Thứ tự | Claim cần check | Ràng buộc kiểm tra bắt buộc | Ý nghĩa bảo mật |
| :--- | :--- | :--- | :--- |
| **Bước 2** | `iss` (Issuer) | Phải **khớp 100%** với URL HTTPS định danh của **Authorization Server**. | Chặn kẻ tấn công tự phát hành token từ máy chủ giả mạo. |
| **Bước 3** | `aud` (Audience) | Phải **khớp 100%** với `client_id` của ứng dụng khách. | Chặn việc lấy token hợp lệ của ứng dụng này để đăng nhập trái phép vào ứng dụng khác. |
| **Bước 4** | `exp` (Expiration) | Thời gian hệ thống hiện tại **phải nhỏ hơn** mốc `exp`. | Chặn việc sử dụng lại token cũ đã hết hạn. |
| **Bước 5** | `nonce` | Giá trị `nonce` trong Payload **phải khớp 100%** với giá trị ngẫu nhiên đã lưu trong Session Client trước khi gửi request. | Chặn hoàn toàn **Replay Attack**. |

> [!IMPORTANT]
> **Chống Replay Attack bằng Nonce:**
> Khi ứng dụng gửi yêu cầu đăng nhập qua **Front Channel**, nó phải tự sinh một chuỗi ngẫu nhiên cryptographically secure gọi là `nonce`, lưu vào bộ nhớ session client và gửi lên **Authorization Server**.
> Khi xác thực **ID Token** nhận được, Client phải đối khớp 100% claim `nonce` trong Payload với giá trị đã lưu. Nếu thiếu bước này, kẻ tấn công có thể đánh cắp một **ID Token** cũ hợp lệ và gửi lại để giả mạo phiên làm việc của người dùng.

---

## 4. Trích xuất và tiêu thụ thông tin ID Token

Khi cả 5 bước xác thực đều vượt qua, ứng dụng khách có thể tin tưởng dữ liệu định danh bên trong **ID Token**:

*   Sử dụng định danh duy nhất `sub` làm khóa chính tạo liên kết tài khoản cục bộ.
*   Đọc claim `amr` (**Authentication Method Reference**) để kiểm tra người dùng đã đăng nhập bằng **MFA** hay chưa, từ đó quyết định nâng cao quyền truy cập của phiên làm việc.

---

## 5. Sự khác biệt về trách nhiệm xác thực: Front Channel và Back Channel

Trách nhiệm xác thực **ID Token** thay đổi tùy kênh truyền tải nhận token:

*   **Nhận qua Front Channel (Implicit Flow hoặc Hybrid Flow):** **Bắt buộc 100%** thực thi đầy đủ quy trình 5 bước trên, đặc biệt là xác thực chữ ký số qua JWKS, do môi trường trình duyệt công khai không đáng tin cậy.
*   **Nhận qua Back Channel (Authorization Code Flow):** Token được nhận trực tiếp qua kết nối HTTPS bảo mật từ máy chủ backend đến **Authorization Server**. Do kết nối HTTPS đã xác thực chứng chỉ đích, bạn **có thể bỏ qua bước xác thực chữ ký số** và chỉ cần giải mã Base64URL Payload để đọc thông tin, giúp giảm tải tài nguyên hệ thống.

---

## 6. Kịch bản cần xác thực lại token

*   **Không cần xác thực lại:** Nếu **ID Token** được tiêu thụ một lần sau khi đổi code để tạo session cookie cục bộ rồi bị hủy bỏ.
*   **Bắt buộc xác thực lại:** Nếu ứng dụng lưu trữ **ID Token** ở bộ nhớ ngoài (như LocalStorage, hoặc truyền **ID Token** giữa các **Microservices** nội bộ ở backend), **bắt buộc phải xác thực lại chữ ký số và thời hạn `exp` ở mỗi đầu nhận** trước khi xử lý logic.

---

## 7. Tổng kết

*   **Quy trình 5 bước** xác thực **ID Token** (`Signature`, `iss`, `aud`, `exp`, `nonce`) là bức tường phòng thủ bảo vệ danh tính người dùng trong hệ thống OIDC.
*   **Tận dụng Back Channel:** Sử dụng **Authorization Code Flow** để nhận **ID Token** qua **Back Channel** giúp đơn giản hóa logic xác thực mật mã trên Client.
*   Chúc mừng bạn! Chúng ta đã hoàn thành việc chuẩn hóa 18 bài học cốt lõi của chuyên đề **OAuth 2.0 & OpenID Connect**.

---

[← Back to README](../README.md)
