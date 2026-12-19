# Giới thiệu về các loại OAuth Clients

## Table of Contents

- [1. Khái niệm OAuth Clients](#1-khái-niệm-oauth-clients)
- [2. Các môi trường chạy của Client](#2-các-môi-trường-chạy-của-client)
- [3. Tư duy phát triển Client và phát triển Server](#3-tư-duy-phát-triển-client-và-phát-triển-server)
- [4. Lộ trình các bài học tiếp theo](#4-lộ-trình-các-bài-học-tiếp-theo)
- [5. Tổng kết](#5-tổng-kết)

Tài liệu này cung cấp góc nhìn tổng quan về **OAuth Clients** từ phía nhà phát triển phần mềm, phân loại các môi trường ứng dụng thực tế và chuẩn bị nền tảng kiến thức trước khi đi vào chi tiết các luồng mật mã.

---

## 1. Khái niệm OAuth Clients

Trong đặc tả OAuth 2.0, thuật ngữ `Client` chỉ bất kỳ ứng dụng phần mềm nào có nhiệm vụ:

1.  Khởi tạo yêu cầu xác thực và xin cấp quyền từ người dùng.
2.  Nhận **Authorization Code** và đổi lấy **Access Token** từ **Authorization Server**.
3.  Sử dụng **Access Token** để gọi các API bảo mật tại **Resource Server** thay mặt cho người dùng đầu cuối.

---

## 2. Các môi trường chạy của Client

Mỗi môi trường chạy của client đặt ra các thử thách bảo mật riêng về khả năng lưu trữ thông tin nhạy cảm:

*   **Server-Side Web Application:** Ứng dụng chạy trên Web Server (ví dụ Spring Boot, NodeJS, Laravel) và có khả năng lưu trữ tuyệt mật **Client Secret** nhờ chạy đằng sau tường lửa của máy chủ.
*   **Trình duyệt (SPA):** **Single Page Application** chạy trực tiếp bằng JavaScript trên trình duyệt của người dùng (ví dụ React, Angular, Vue), hoàn toàn không thể giữ bí mật.
*   **Thiết bị di động và Native App:** Ứng dụng chạy trên iOS, Android, Desktop, không thể bảo vệ **Client Secret** an toàn tuyệt đối.
*   **Limited Input Device:** Các thiết bị IoT, Smart TV, Apple TV không có bàn phím đầy đủ hoặc không có trình duyệt tích hợp để thực hiện luồng redirect thông thường.

---

## 3. Tư duy phát triển Client và phát triển Server

> [!NOTE]
> **Phân chia trách nhiệm trong dự án:**
> *   **Trách nhiệm của Authorization Server:** Quyết định **Token Lifetime**, **Refresh Token Rotation** và **Approved Scopes**. Nhà phát triển Client chỉ nhận các tham số này và tuân thủ, không có quyền can thiệp hay thay đổi chúng từ phía Client.
> *   **Trách nhiệm của OAuth Client:** Đảm bảo lưu trữ **Access Token** an toàn trên môi trường chạy của mình, tự động gửi yêu cầu gia hạn token khi hết hạn, bảo vệ an toàn **Client Secret** (nếu là **Confidential Client**) và làm sạch đầu vào **Redirect URI**.

---

## 4. Lộ trình các bài học tiếp theo

Lộ trình các bài học thực chiến được phân chia rõ ràng:

1.  **Chuyên đề Server-Side Web Application:** Hướng dẫn đăng ký Client bảo mật và thực thi chi tiết **Authorization Code Flow** tiêu chuẩn có sử dụng **Client Secret**.
2.  **Chuyên đề Single Page Application (SPA):** Giải quyết bài toán bảo mật trình duyệt bằng **Authorization Code Flow** kết hợp **PKCE** và so sánh các phương pháp lưu trữ token như **HttpOnly Cookie** với **LocalStorage**.
3.  **Chuyên đề OpenID Connect (OIDC):** Tìm hiểu **ID Token**, cách thu nhận và xác thực danh tính người dùng trên Client.

---

## 5. Tổng kết

*   Mỗi môi trường ứng dụng (Web, SPA, Mobile, IoT) cần sử dụng **Grant Type** chuyên biệt để đảm bảo an toàn tối đa.
*   Nắm vững sự phân tách trách nhiệm giữa Client và **Authorization Server** giúp bạn viết code gọn gàng và tối ưu hiệu năng hệ thống.

---

[← Back to README](../README.md)
