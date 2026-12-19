# Giới hạn của môi trường trình duyệt

## Table of Contents

- [1. Giới thiệu](#1-giới-thiệu)
- [2. Giới hạn cố hữu của trình duyệt với OAuth cho SPA](#2-giới-hạn-cố-hữu-của-trình-duyệt-với-oauth-cho-spa)
- [3. Vấn đề bảo mật Client Secret](#3-vấn-đề-bảo-mật-client-secret)
- [4. Lỗ hổng XSS](#4-lỗ-hổng-xss)
- [5. Rủi ro từ thư viện và mã JavaScript bên thứ ba](#5-rủi-ro-từ-thư-viện-và-mã-javascript-bên-thứ-ba)
- [6. Nguy cơ từ Browser Extension](#6-nguy-cơ-từ-browser-extension)
- [7. Giới hạn trong khả năng lưu trữ an toàn](#7-giới-hạn-trong-khả-năng-lưu-trữ-an-toàn)
- [8. Chính sách khống chế rủi ro trên Authorization Server](#8-chính-sách-khống-chế-rủi-ro-trên-authorization-server)
- [9. Tổng kết](#9-tổng-kết)

Tài liệu này phân tích các thách thức bảo mật cố hữu của môi trường trình duyệt web, các lỗ hổng tấn công phổ biến như XSS hay rò rỉ mã nguồn, và cách những rào cản này định hình quyết định thiết kế OAuth 2.0 cho **Single Page Application (SPA)**.

---

## 1. Giới thiệu

**Single Page Application (SPA)** viết bằng React, Angular hoặc Vue đã trở thành tiêu chuẩn của thiết kế giao diện web hiện đại. Dù chạy trên nền tảng Cloud hay dịch vụ lưu trữ tĩnh như AWS S3, GitHub Pages, tất cả ứng dụng này đều phải chịu chung một ranh giới bảo mật nghiêm ngặt: **Browser Sandbox**.

---

## 2. Giới hạn cố hữu của trình duyệt với OAuth cho SPA

Bản chất của ứng dụng client-side chạy bằng JavaScript là toàn bộ mã nguồn, tài nguyên và trạng thái ứng dụng bắt buộc phải được tải xuống thiết bị của người dùng để thực thi. Điều này khiến SPA thuộc nhóm **Public Client**, không có khả năng bảo vệ bất kỳ khóa bí mật mật mã nào.

---

## 3. Vấn đề bảo mật Client Secret

> [!CAUTION]
> **Không có cách nào che giấu thông tin bí mật trong JavaScript:**
> Nhiều nhà phát triển cố gắng nhúng `Client Secret` hoặc API Key vào mã nguồn JavaScript, sau đó áp dụng **Obfuscation** hay mã hóa nông.
> Kẻ tấn công hoặc bất kỳ người dùng thông thạo kỹ thuật nào cũng có thể dễ dàng mở công cụ Inspect Element (F12), xem tab Network hoặc đọc tệp `.js` tải về để trích xuất khóa bí mật thô trong vài giây.

Do hoàn toàn thiếu vắng `Client Secret`, **Authorization Server** không thể áp dụng luồng xác thực Client truyền thống cho SPA, đặt ra yêu cầu chuyển sang giải pháp không dùng secret là **PKCE (Proof Key for Code Exchange)**.

---

## 4. Lỗ hổng XSS

Thách thức bảo mật tiếp theo trong trình duyệt là nguy cơ bị tấn công **XSS (Cross-Site Scripting)**.

> [!WARNING]
> **XSS là mối đe dọa hủy diệt đối với SPA:**
> Nếu kẻ tấn công khai thác thành công lỗ hổng XSS (ví dụ qua ô input không được làm sạch đầu vào), chúng có thể thực thi mã JavaScript độc hại ngay bên trong phiên làm việc hợp lệ của ứng dụng.
> Khi đó, kẻ tấn công có toàn quyền:
> 1.  Đọc toàn bộ **Access Token** hoặc **Refresh Token** lưu trong bộ nhớ trình duyệt.
> 2.  Âm thầm gửi request API giả mạo lên **Resource Server** thay mặt người dùng ngay cả khi không nhìn thấy token.

---

## 5. Rủi ro từ thư viện và mã JavaScript bên thứ ba

Để xây dựng một SPA hiện đại, chúng ta thường tích hợp hàng tá thư viện và dịch vụ JavaScript bên thứ ba như Google Analytics, mạng quảng cáo, SDK theo dõi lỗi như Sentry, chat widget hoặc CSS/UI Framework.

*   Mỗi tệp script bên thứ ba được nhúng trực tiếp vào trang web đều có chung quyền thực thi JavaScript ngang hàng với mã nguồn chính chủ.
*   Nếu bất kỳ máy chủ CDN của bên thứ ba nào bị tấn công, kẻ tấn công có thể tiêm mã độc vào thư viện và tự động kiểm soát ứng dụng của bạn để đánh cắp token người dùng từ xa.

---

## 6. Nguy cơ từ Browser Extension

Một rủi ro nằm ngoài tầm kiểm soát của nhà phát triển là các **Browser Extension** do người dùng tự cài đặt.

*   Nhiều extension như chặn quảng cáo, ví crypto hoặc công cụ dịch thuật yêu cầu quyền đọc và thay đổi toàn bộ dữ liệu trên website mà người dùng truy cập.
*   Mã độc cài trong các extension này có thể can thiệp vào bộ nhớ JavaScript của SPA để đánh cắp **Access Token**, trong khi các chính sách bảo mật máy chủ như **CSP (Content Security Policy)** hoàn toàn bất lực.

---

## 7. Giới hạn trong khả năng lưu trữ an toàn

Một hạn chế nghiêm trọng của môi trường trình duyệt là **không có bất kỳ cơ chế lưu trữ dữ liệu an toàn nào** chống được mã độc JavaScript.

| Phương thức lưu trữ | Khả năng truy cập từ JS | Mức độ an toàn trước XSS |
| :--- | :---: | :--- |
| **LocalStorage** | **Có** | **Rất nguy hiểm**. Mã độc XSS chỉ cần gọi `localStorage.getItem()` để lấy token. |
| **SessionStorage** | **Có** | **Rất nguy hiểm**. Dễ dàng bị đánh cắp tương tự LocalStorage. |
| **JS Memory** | **Có** | **Tương đối**. Khó đánh cắp hơn do nằm ngoài Storage, nhưng vẫn có thể bị chặn bắt bằng cách hook hoặc ghi đè API request. |
| **Cookie (HttpOnly, Secure)** | **Không** | **An toàn nhất**. JavaScript bị cấm đọc cookie này, triệt tiêu rủi ro XSS lấy trộm token. |

---

## 8. Chính sách khống chế rủi ro trên Authorization Server

Nhận thức rõ các rủi ro bảo mật cố hữu của trình duyệt, các **Authorization Server** hiện đại áp dụng chính sách nghiêm ngặt riêng cho SPA:

*   **Giới hạn thời gian sống của token:** **Access Token** cấp cho SPA thường có thời hạn rất ngắn (ví dụ 15 đến 30 phút) để hạn chế thiệt hại nếu bị rò rỉ.
*   **Refresh Token Rotation:** Mỗi khi Client dùng **Refresh Token** để lấy **Access Token** mới, **Authorization Server** lập tức hủy **Refresh Token** cũ và cấp token mới. Nếu kẻ tấn công dùng lại **Refresh Token** cũ đã bị đánh cắp, server phát hiện hành vi gian lận và khóa toàn bộ phiên làm việc của người dùng.

---

## 9. Tổng kết

*   **SPA là Public Client:** Tuyệt đối không nhúng hoặc lưu trữ **Client Secret** trên trình duyệt.
*   **Chống XSS chủ động:** Thiết lập **CSP** chặt chẽ, kiểm soát mã bên thứ ba và chọn phương thức lưu trữ token cẩn trọng.
*   **Lựa chọn mô hình tối ưu:**
    *   Nếu chạy SPA thuần túy, sử dụng **Authorization Code Flow** kết hợp **PKCE** và lưu token trong cookie bảo mật.
    *   Nếu cần an toàn tuyệt đối, chuyển sang mô hình **Backend-for-Frontend (BFF)** để giữ token hoàn toàn ngoài trình duyệt.

---

[← Back to README](../README.md)
