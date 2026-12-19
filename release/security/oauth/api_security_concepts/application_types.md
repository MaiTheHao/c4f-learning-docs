# Các loại Client trong OAuth 2.0

## Table of Contents

- [1. Định nghĩa Client Type](#1-định-nghĩa-client-type)
- [2. Sự khác biệt cơ bản](#2-sự-khác-biệt-cơ-bản)
- [3. Ví dụ ứng dụng thực tế](#3-ví-dụ-ứng-dụng-thực-tế)
- [4. Ý nghĩa bảo mật đối với giao thức OAuth](#4-ý-nghĩa-bảo-mật-đối-với-giao-thức-oauth)
- [5. Client Secret và các cơ chế xác thực nâng cao](#5-client-secret-và-các-cơ-chế-xác-thực-nâng-cao)
- [6. Tổng kết](#6-tổng-kết)

Tài liệu này phân loại các **Client Type** trong đặc tả OAuth 2.0 dựa trên khả năng bảo vệ thông tin xác thực, đồng thời phân tích ý nghĩa của việc phân loại đối với cấu hình bảo mật trên **Authorization Server**.

---

## 1. Định nghĩa Client Type

Trong đặc tả OAuth 2.0 (RFC 6749 Section 2.1), **Client Type** được phân loại dựa trên khả năng duy trì tính bảo mật của thông tin xác thực (như **Client Secret**) trước người dùng và các tác nhân bên ngoài.

Hệ thống phân chia thành hai loại chính:

![Phân loại Confidential Client và Public Client](assets/client_types.png)

| Client Type | Đặc điểm mật mã cốt lõi |
| :--- | :--- |
| **Confidential Client** | Có khả năng lưu trữ và bảo vệ tuyệt mật các khóa bí mật mật mã (như **Client Secret**) mà không bị lộ ra bên ngoài. |
| **Public Client** | Hoàn toàn không có khả năng bảo mật các khóa bí mật. Mọi thông tin nhúng trong ứng dụng đều có thể bị đọc hoặc đảo ngược mã nguồn. |

---

## 2. Sự khác biệt cơ bản

### 2.1. Confidential Client

*   **Môi trường chạy:** Chạy trên các máy chủ server-side được kiểm soát an toàn bởi quản trị viên hệ thống.
*   **Đặc điểm:** Người dùng đầu cuối chỉ tương tác với giao diện hiển thị mà không có quyền truy cập vào mã nguồn, tệp cấu hình hay bộ nhớ RAM của máy chủ.
*   **Ví dụ:** Web Server (NodeJS backend, Java Spring Boot, ASP.NET, PHP Laravel), các dịch vụ Backend API ngầm.

### 2.2. Public Client

*   **Môi trường chạy:** Chạy trực tiếp trên thiết bị của người dùng đầu cuối hoặc các môi trường mở.
*   **Đặc điểm:** Người dùng đầu cuối nắm toàn quyền kiểm soát thiết bị, nên họ hoặc kẻ tấn công có thể dễ dàng dịch ngược mã nguồn, xem log, phân tích bộ nhớ RAM hoặc chặn bắt các request HTTP/HTTPS nội bộ.
*   **Ví dụ:** **Single Page Application** (React, Angular, Vue chạy trên trình duyệt), **Mobile App** (iOS, Android), ứng dụng Desktop, thiết bị IoT (Smart TV, Smart Home).

---

## 3. Ví dụ ứng dụng thực tế

Bảng dưới đây phân tích khả năng lưu trữ khóa bí mật của các nền tảng ứng dụng phổ biến:

| Nền tảng ứng dụng | Phân loại Client | Khả năng giữ bí mật? | Nguyên nhân kỹ thuật |
| :--- | :--- | :---: | :--- |
| **Java Spring Boot / NodeJS Server** | Confidential | **Có** | Chạy trên máy chủ Cloud, mã nguồn và biến môi trường (`ENV`) được khóa kín sau lớp tường lửa. |
| **ReactJS / VueJS (SPA)** | Public | **Không** | Toàn bộ mã nguồn JavaScript và dữ liệu trong `LocalStorage` bắt buộc phải tải về trình duyệt của khách hàng để thực thi. |
| **Mobile App (iOS / Android)** | Public | **Không** | Tệp nhị phân ứng dụng (`.apk`, `.ipa`) có thể bị decompile để trích xuất các chuỗi string thô. |
| **IoT / Smart Device** | Public | **Không** | Thiết bị vật lý nằm trong tay người dùng, có thể bị can thiệp phần cứng hoặc đọc bộ nhớ Flash. |

---

## 4. Ý nghĩa bảo mật đối với giao thức OAuth

Sự phân chia **Client Type** quyết định trực tiếp đến **chính sách cấp phát và xác thực token** của **Authorization Server**:

| Tiêu chí so sánh | **Confidential Client** | **Public Client** |
| :--- | :--- | :--- |
| **Xác thực Client** | **Bắt buộc**. Server yêu cầu gửi kèm **Client Secret** (hoặc chữ ký số) ở bước đổi code lấy token. | **Không thể xác thực**. Server không thể tin tưởng danh tính Client chỉ dựa vào **Client ID**. |
| **Rủi ro mạo danh** | **Rất thấp**. Chỉ ứng dụng thật mới nắm giữ **Client Secret** để đổi token. | **Rất cao**. Kẻ tấn công có thể lấy **Client ID** công khai để giả mạo ứng dụng gửi request. |
| **Chính sách bảo mật** | Linh hoạt. Cho phép cấp **Refresh Token** dài hạn, cấu hình CORS rộng rãi hơn. | **Nghiêm ngặt**. Yêu cầu áp dụng **PKCE** bắt buộc, hạn chế hoặc cấm cấp **Refresh Token** dài hạn. |

---

## 5. Client Secret và các cơ chế xác thực nâng cao

`Client Secret` hoạt động tương tự mật khẩu của ứng dụng. Đối với các hệ thống yêu cầu mức độ an toàn mật mã cao hơn, OAuth 2.0 hỗ trợ các hình thức xác thực thay thế:

*   **Mutual TLS (mTLS) - RFC 8705:** Xác thực hai chiều giữa Client và Server thông qua chứng chỉ số X.509 ở lớp truyền tải mạng.
*   **Private Key JWT - RFC 7523:** Client tự sinh một cặp khóa bất đối xứng. Khi xác thực, Client dùng **Private Key** để ký một JWT chứa các tuyên bố danh tính rồi gửi lên **Authorization Server**. Server dùng **Public Key** đã đăng ký trước của Client để xác minh. Phương pháp này loại bỏ hoàn toàn việc truyền khóa bí mật qua mạng.

---

## 6. Tổng kết

> [!WARNING]
> **Quy tắc bảo mật tối thượng:**
> Tuyệt đối không bao giờ nhúng `Client Secret` vào mã nguồn của **Mobile App**, **Single Page App**, hoặc bất kỳ **Public Client** nào khác. Bất kỳ ai cũng có thể reverse engineer hoặc decompile tệp tin nhị phân để đánh cắp khóa bí mật này.

*   Việc phân loại chính xác **Confidential Client** và **Public Client** là nền tảng để lựa chọn **Grant Type** chuẩn xác.
*   Với **Confidential Client**, luồng tiêu chuẩn là **Authorization Code Flow** truyền thống sử dụng **Client Secret**.
*   Với **Public Client**, luồng bắt buộc hiện nay là **Authorization Code Flow** kết hợp **PKCE** nhằm loại bỏ sự phụ thuộc vào **Client Secret**.

---

[← Back to README](../README.md)
