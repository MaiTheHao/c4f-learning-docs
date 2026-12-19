# OAuth vs OpenID Connect – Tổng hợp

## Table of Contents

- [1. Tư duy cốt lõi](#1-tư-duy-cốt-lõi)
- [2. Luồng hoạt động phân tách vai trò](#2-luồng-hoạt-động-phân-tách-vai-trò)
- [3. Hình mẫu "Thẻ phòng khách sạn"](#3-hình-mẫu-thẻ-phòng-khách-sạn)
- [4. So sánh trong kiến trúc phần mềm](#4-so-sánh-trong-kiến-trúc-phần-mềm)
- [5. Bảng đối chiếu kỹ thuật chi tiết](#5-bảng-đối-chiếu-kỹ-thuật-chi-tiết)
- [6. Phân tích thuật ngữ và cách ghi nhớ](#6-phân-tích-thuật-ngữ-và-cách-ghi-nhớ)
- [7. Tổng kết](#7-tổng-kết)

Tài liệu này cung cấp cái nhìn tổng quan, phân tích và phân biệt giữa hai tiêu chuẩn bảo mật phổ biến nhất hiện nay: **OAuth 2.0** và **OpenID Connect (OIDC)**.

![Phân biệt OAuth 2.0 và OpenID Connect](assets/oauth_vs_oidc.png)

---

## 1. Tư duy cốt lõi

Để hiểu rõ sự khác biệt giữa hai giao thức, hãy ghi nhớ định nghĩa ngắn gọn sau:

*   **OAuth 2.0**: Chỉ tập trung vào **Authorization**. Nó chỉ quan tâm đến việc *"Ứng dụng khách có quyền thao tác những tài nguyên gì?"* mà không cần biết người dùng cụ thể là ai.
*   **OpenID Connect (OIDC)**: Tập trung vào **Authentication**. Đây là một lớp mở rộng xây dựng trực tiếp trên nền tảng OAuth 2.0, bổ sung thông tin nhận dạng người dùng để ứng dụng biết *"Đây là ai?"*.

---

## 2. Luồng hoạt động phân tách vai trò

OIDC kết hợp song song với OAuth 2.0 để giải quyết cả hai bài toán: xác định danh tính bằng **ID Token** và ủy quyền truy cập API bằng **Access Token**. Luồng diễn ra qua các bước:

1.  Người dùng nhấn "Đăng nhập bằng Google".
2.  Ứng dụng khách gửi request yêu cầu xác thực và ủy quyền với `scope: "openid profile drive.readonly"`.
3.  **Authorization Server** hiển thị trang đăng nhập và **Consent Screen**.
4.  Người dùng chấp nhận cấp quyền.
5.  **Authorization Server** trả về mã mật mã, sau đó Ứng dụng đổi mã lấy token qua **Back Channel**. Kết quả gồm hai loại token:
    *   **ID Token**: thông tin người dùng như tên, avatar.
    *   **Access Token**: quyền hạn gọi API Google Drive.
6.  Ứng dụng gọi API kèm **Access Token** trong header `Authorization`.
7.  **Resource Server** trả về tệp tin Google Drive.
8.  Ứng dụng hiển thị avatar từ **ID Token** và danh sách tệp từ API.

### Bảng giải thích chi tiết luồng hoạt động

| Thành phần/Bước | Vai trò/Mô tả | Chi tiết |
| :--- | :--- | :--- |
| **Bước 2, 5** | **Scope** và cấp phát token | Yêu cầu scope chuẩn `openid` khiến server phát hành **ID Token**. Scope `drive.readonly` yêu cầu phát hành **Access Token**. |
| **ID Token (OIDC)** | Xác định danh tính người dùng | Chứa thông tin cá nhân dưới dạng **JWT** đã ký số, giúp ứng dụng hiển thị tên và ảnh đại diện ngay mà không cần gọi thêm API. |
| **Access Token (OAuth)** | Thẻ thông hành truy cập tài nguyên | Chuỗi ký tự ngẫu nhiên hoặc **JWT** được ứng dụng gửi lên API của **Resource Server** để đọc/ghi tệp tin của người dùng. |

---

## 3. Hình mẫu "Thẻ phòng khách sạn"

Hãy hình dung quy trình này như việc thuê phòng ở một khách sạn cao cấp:

| Thành phần | Trong khách sạn | Trong OAuth/OIDC |
| :--- | :--- | :--- |
| **Quầy lễ tân** | Nhân viên kiểm tra CMND/Hộ chiếu để xác minh danh tính, sau đó cấp thẻ từ. | **Authorization Server**: xác thực người dùng và cấp phát token. |
| **Thẻ phòng từ** | Thẻ chỉ mở các cửa phòng được phân quyền (phòng ngủ, phòng gym, thang máy) nhưng **không ghi** tên bạn là ai. | **Access Token**: chỉ chứa quyền hạn truy cập API, không chứa danh tính người dùng. |
| **Khóa cửa phòng** | Thiết bị khóa chỉ kiểm tra thẻ từ có mã hợp lệ để mở cửa, không quan tâm bạn là ai. | **Resource Server**: nhận **Access Token** để trả về dữ liệu bảo mật. |
| **Hồ sơ đăng ký** | Tên, hình ảnh, quốc tịch được ghi nhận tại quầy lễ tân khi check-in. | **ID Token** của OIDC: chứa thông tin nhận dạng người dùng như `sub`, `name`, `email`. |

> [!NOTE]
> Trong mô hình **OAuth 2.0**, cánh cửa API chỉ cần kiểm tra **Access Token** có hợp lệ hay không.
> Trong mô hình **OIDC**, ngoài thẻ mở cửa, ứng dụng khách còn nhận **ID Token** để biết chính xác người đang tương tác là ai.

---

## 4. So sánh trong kiến trúc phần mềm

*   **OAuth 2.0**: Giả sử một ứng dụng vẽ sơ đồ Mindmap muốn xuất tệp và lưu trực tiếp lên Google Drive của bạn. Ứng dụng chỉ cần nhận **Access Token** từ Google để gọi API lưu tệp; nó không cần biết tên đầy đủ hay email của bạn.
*   **OIDC**: Giả sử bạn truy cập một diễn đàn công nghệ và muốn đăng nhập nhanh bằng tài khoản Google. Diễn đàn cần biết tên, email và avatar để tạo tài khoản cục bộ và hiển thị giao diện, nên bắt buộc dùng **OIDC** để nhận **ID Token** chứa danh tính của bạn.

---

## 5. Bảng đối chiếu kỹ thuật chi tiết

Bảng dưới đây tóm tắt các khía cạnh kỹ thuật cốt lõi giữa OAuth 2.0 và OpenID Connect:

| Đặc điểm | **OAuth 2.0** | **OpenID Connect (OIDC)** |
| :--- | :--- | :--- |
| **Mục tiêu** | **Authorization**: cấp quyền truy cập API. | **Authentication**: nhận dạng người dùng. |
| **Vị trí kiến trúc** | Giao thức nền tảng độc lập. | **Identity Layer** nằm trên OAuth 2.0. |
| **Token chính** | **Access Token**, thường là chuỗi ngẫu nhiên hoặc **JWT**. | **ID Token**, bắt buộc là **JWT** đã ký số. |
| **Cách sử dụng** | Client gửi token đến **Resource Server** để xác thực. | Client giải mã token trực tiếp để lấy thông tin hiển thị UI. |
| **Scope tiêu chuẩn** | Tùy biến theo API, ví dụ `read`, `write`. | Có scope chuẩn hóa: `openid`, `profile`, `email`. |

---

## 6. Phân tích thuật ngữ và cách ghi nhớ

Để tránh nhầm lẫn giữa hai thuật ngữ, có thể phân tách ý nghĩa ngôn từ như sau:

### 6.1. Thuật ngữ OAuth

*   `O` = **Open**: giao thức tiêu chuẩn mở, dùng chung toàn cầu.
*   `Auth` = **Authorization**: tập trung vào quyền hạn truy cập tài nguyên.

### 6.2. Thuật ngữ OIDC

*   `OpenID` = định danh mở: tiêu chuẩn xác thực danh tính người dùng toàn cầu.
*   `Connect` = kết nối: liên kết danh tính đó trực tiếp với ứng dụng khách.

> [!TIP]
> **Mẹo ghi nhớ nhanh:**
> *   OAuth chứa chữ **"Auth"** → chỉ quan tâm đến **Authorization**, tức quyền hạn truy cập API.
> *   OIDC chứa chữ **"ID"** → chỉ quan tâm đến **Identity**, tức danh tính người dùng: bạn là ai.

---

## 7. Tổng kết

*   **OAuth 2.0** là nền tảng cốt lõi giải quyết bài toán cấp quyền truy cập tài nguyên API giữa các hệ thống mà không làm lộ mật khẩu người dùng.
*   **OpenID Connect** bổ sung lớp xác thực danh tính người dùng dựa trên chính cơ sở hạ tầng an toàn của OAuth 2.0.
*   Hiểu và phân biệt chính xác hai giao thức giúp kiến trúc sư thiết kế luồng đăng nhập **SSO** và phân quyền API chuẩn xác, tránh các lỗ hổng bảo mật do nhầm lẫn vai trò token.

---

[← Back to README](../README.md)
