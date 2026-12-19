# Các vai trò trong OAuth 2.0

## Table of Contents

- [1. Tổng quan](#1-tổng-quan)
- [2. Các vai trò chính trong đặc tả OAuth 2.0](#2-các-vai-trò-chính-trong-đặc-tả-oauth-20)
- [3. Luồng hoạt động giữa các vai trò](#3-luồng-hoạt-động-giữa-các-vai-trò)
- [4. Lưu ý quan trọng về thiết kế hệ thống](#4-lưu-ý-quan-trọng-về-thiết-kế-hệ-thống)
- [5. Tại sao OAuth 2.0 an toàn hơn các phương pháp cũ?](#5-tại-sao-oauth-20-an-toàn-hơn-các-phương-pháp-cũ)
- [6. Tổng kết](#6-tổng-kết)

Tài liệu này phân tích 5 vai trò logic cốt lõi trong giao thức **OAuth 2.0**, cơ chế tương tác giữa chúng và lý do mô hình này mang lại mức độ bảo mật vượt trội so với các cơ chế xác thực truyền thống.

---

## 1. Tổng quan

Trước khi **OAuth 2.0** ra đời, các phương pháp xác thực API truyền thống như xác thực bằng tài khoản/mật khẩu trực tiếp hoặc chia sẻ session cookie thường đòi hỏi ứng dụng khách phải biết thông tin đăng nhập của người dùng. Điều này dẫn đến các rủi ro bảo mật nghiêm trọng: ứng dụng khách có thể lưu trữ mật khẩu dưới dạng bản rõ, hoặc lạm dụng quyền hạn của người dùng để thực hiện hành vi phá hoại.

OAuth 2.0 giải quyết vấn đề này bằng cơ chế ủy quyền dùng **Access Token** có thời hạn ngắn và giới hạn phạm vi quyền, đồng thời phân tách rõ ràng các vai trò logic trong kiến trúc hệ thống.

---

## 2. Các vai trò chính trong đặc tả OAuth 2.0

![Năm vai trò logic trong OAuth 2.0](assets/roles_permissions.png)

Đặc tả RFC 6749 định nghĩa 5 vai trò logic tham gia vào quy trình ủy quyền bảo mật:

| Vai trò | Mô tả nhiệm vụ |
| :--- | :--- |
| **Resource Owner** | Người dùng sở hữu tài nguyên dữ liệu và có quyền cho phép hoặc từ chối ứng dụng truy cập dữ liệu của mình. |
| **User Agent** | Trình duyệt hoặc thiết bị mà người dùng sử dụng để tương tác với ứng dụng khách và **Authorization Server** (ví dụ Google Chrome, Safari). |
| **OAuth Client** | Phần mềm yêu cầu truy cập tài nguyên thay mặt người dùng. Có thể chạy trên server (Web App), trình duyệt (SPA) hoặc thiết bị di động. |
| **Resource Server** | Nơi lưu trữ dữ liệu được bảo vệ của người dùng, nhận diện và xác thực **Access Token** để trả về dữ liệu. |
| **Authorization Server** | Nơi xác thực danh tính người dùng, xin cấp quyền qua **Consent Screen** và phát hành **Access Token** an toàn cho ứng dụng khách. |

---

## 3. Luồng hoạt động giữa các vai trò

Một quy trình ủy quyền tiêu chuẩn diễn ra theo các bước sau:

1.  **Resource Owner** yêu cầu đăng nhập hoặc kết nối dịch vụ trên **OAuth Client**.
2.  **OAuth Client** kích hoạt luồng kết nối.
3.  **OAuth Client** chuyển hướng **User Agent** đến **Authorization Server**, kèm **Client ID** và `scope`.
4.  **User Agent** gửi yêu cầu ủy quyền tới **Authorization Server**.
5.  **Authorization Server** hiển thị màn hình đăng nhập và **Consent Screen** xin cấp quyền cho **Resource Owner**.
6.  **Resource Owner** xác thực thành công và chấp nhận cấp quyền.
7.  **Authorization Server** trả **Authorization Code** về **User Agent** thông qua **Redirect URI**.
8.  **User Agent** chuyển tiếp **Authorization Code** về **OAuth Client**.
9.  **OAuth Client** gửi POST request qua **Back Channel** để đổi mã lấy **Access Token**, kèm **Client Secret**.
10. **Authorization Server** xác thực thành công và trả về **Access Token**.
11. **OAuth Client** gọi API của **Resource Server** kèm **Access Token** trong header.
12. **Resource Server** xác thực tính hợp lệ của **Access Token**.
13. **Resource Server** trả về dữ liệu được bảo vệ của người dùng.
14. **OAuth Client** hiển thị dữ liệu lên giao diện thông qua **User Agent**.

### Bảng giải thích chi tiết các bước trong luồng

| Thành phần/Bước | Vai trò/Mô tả | Chi tiết |
| :--- | :--- | :--- |
| **Bước 3, 7, 8** | **Front Channel** | Dữ liệu được truyền gián tiếp qua thanh địa chỉ trình duyệt (`User Agent`), giúp bảo vệ an toàn danh tính và thực hiện xác thực trực tiếp giữa người dùng và **Authorization Server**. |
| **Bước 9, 10** | **Back Channel** | **Client Secret** và **Authorization Code** được gửi trực tiếp qua kết nối HTTPS bảo mật từ Web Server của ứng dụng tới **Authorization Server**, hoàn toàn không đi qua trình duyệt của người dùng. |
| **Bước 11, 12, 13** | Xác thực token và cấp tài nguyên | **Resource Server** độc lập xác minh chữ ký số của token (nếu là **JWT**) hoặc gọi trực tiếp đến **Authorization Server** để đối chiếu hiệu lực trước khi trả dữ liệu. |

---

## 4. Lưu ý quan trọng về thiết kế hệ thống

> [!IMPORTANT]
> **Các vai trò trong OAuth 2.0 là khái niệm logic, không nhất thiết phải là các máy chủ vật lý độc lập:**
> *   Trong **Monolithic Architecture** quy mô vừa và nhỏ, **Authorization Server** và **Resource Server** có thể được tích hợp chung trên cùng một máy chủ vật lý và chung cơ sở dữ liệu.
> *   Trong **Microservices Architecture**, nhiều API dịch vụ khác nhau (đóng vai trò **Resource Server**) sẽ được bảo vệ tập trung bởi một **Authorization Server** duy nhất (ví dụ Keycloak, Okta) nằm phía sau API Gateway.

---

## 5. Tại sao OAuth 2.0 an toàn hơn các phương pháp cũ?

*   **Không chia sẻ thông tin đăng nhập:** **OAuth Client** tuyệt đối không bao giờ nhìn thấy hay lưu trữ tên đăng nhập/mật khẩu của người dùng. Mật khẩu chỉ được nhập trực tiếp tại giao diện bảo mật của **Authorization Server**.
*   **Principle of Least Privilege:** Thay vì có toàn quyền kiểm soát tài khoản, **Access Token** phát ra chỉ cho phép ứng dụng khách thực hiện một số hành động giới hạn thông qua **Scope**, và tự động hết hạn sau một khoảng thời gian ngắn được cấu hình trước.
*   **Revocation:** Người dùng hoặc quản trị viên hệ thống có thể chủ động hủy hiệu lực của một **Access Token** cụ thể từ xa mà không cần đổi mật khẩu tài khoản.

---

## 6. Tổng kết

*   Hiểu rõ 5 vai trò logic trong OAuth 2.0 là bước đầu tiên để xây dựng tư duy bảo mật hệ thống đúng chuẩn.
*   Sự phân tách rạch ròi giữa **Front Channel** và **Back Channel** giúp giảm thiểu tối đa nguy cơ bị nghe lén và giả mạo ứng dụng.
*   Các bài học tiếp theo đi sâu phân loại **Confidential Client** và **Public Client** để làm rõ vì sao mỗi loại ứng dụng phải áp dụng các cơ chế bảo mật khác nhau.

---

[← Back to README](../README.md)
