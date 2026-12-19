# User Consent trong OAuth 2.0

## Table of Contents

- [1. Mối hiểm họa khi thiếu bước Consent](#1-mối-hiểm-họa-khi-thiếu-bước-consent)
- [2. Vai trò cốt lõi của Consent trong kiến trúc OAuth](#2-vai-trò-cốt-lõi-của-consent-trong-kiến-trúc-oauth)
- [3. Bảo mật vượt trội và hỗ trợ MFA](#3-bảo-mật-vượt-trội-và-hỗ-trợ-mfa)
- [4. Khi nào có thể bỏ qua bước Consent?](#4-khi-nào-có-thể-bỏ-qua-bước-consent)
- [5. Tổng kết](#5-tổng-kết)

Tài liệu này phân tích vai trò cốt lõi của **Consent Screen** trong kiến trúc bảo mật OAuth 2.0, so sánh mức độ nguy hiểm của cơ chế đăng nhập truyền thống và hướng dẫn kịch bản áp dụng Consent tối ưu trong thực tế.

---

## 1. Mối hiểm họa khi thiếu bước Consent

Trước khi OAuth 2.0 trở thành tiêu chuẩn chung, các **Third-party App** thường yêu cầu người dùng nhập trực tiếp tên đăng nhập và mật khẩu của họ (ví dụ mật khẩu Gmail, Facebook) vào chính giao diện của ứng dụng đó để đồng bộ dữ liệu.

> [!CAUTION]
> **Rủi ro chí mạng của phương pháp thu thập mật khẩu trực tiếp:**
> 1.  **Lộ lọt thông tin:** Người dùng vô tình giao mật khẩu cho một bên thứ ba không rõ mức độ tin cậy. Ứng dụng này có thể âm thầm lưu lại mật khẩu dưới dạng bản rõ trong cơ sở dữ liệu.
> 2.  **Mất kiểm soát hoàn toàn:** Khi ứng dụng nắm giữ mật khẩu của người dùng, nó có toàn quyền kiểm soát tài khoản đó. Ứng dụng có thể xóa thư, gửi email rác, đổi mật khẩu mà người dùng không có cách nào ngăn chặn ngoại trừ việc đổi mật khẩu gốc.

Nhằm giải quyết rủi ro này, phiên bản OAuth ban đầu có hỗ trợ luồng **Resource Owner Password Credentials Grant** (gọi tắt là **Password Grant**), cho phép ứng dụng thu thập mật khẩu rồi gửi POST lên server để đổi lấy **Access Token**. Tuy nhiên, đặc tả bảo mật OAuth 2.0 hiện đại (OAuth 2.1) đã **khai tử hoàn toàn** luồng này vì nó đi ngược nguyên tắc an toàn cốt lõi.

---

## 2. Vai trò cốt lõi của Consent trong kiến trúc OAuth

![Màn hình đồng ý cấp quyền của ứng dụng](assets/user_consent_1.png)

![Màn hình đồng ý với phạm vi quyền hạn được hiển thị](assets/user_consent_2.png)

**Consent Screen** ra đời để tách biệt hoàn toàn thông tin xác thực của người dùng khỏi tầm kiểm soát của ứng dụng khách.

*   **Redirect-based Flow:** Thay vì hỏi mật khẩu, ứng dụng khách chuyển hướng trình duyệt của người dùng sang cổng xác thực an toàn của **Authorization Server**.
*   **Xác thực tập trung:** Người dùng đăng nhập trực tiếp trên **Authorization Server**. Ứng dụng khách hoàn toàn không nhìn thấy và không thể can thiệp vào quá trình đăng nhập này.
*   **Hiển thị minh bạch Scope:** Sau khi đăng nhập thành công, server hiển thị rõ danh sách quyền hạn mà ứng dụng khách đang yêu cầu (ví dụ *"Ứng dụng X muốn đọc danh sách tệp tin của bạn trên Google Drive"*). Người dùng có quyền nhấn đồng ý để tiếp tục hoặc từ chối để hủy bỏ kết nối.

> [!IMPORTANT]
> **Consent Screen** là chốt chặn đảm bảo người dùng **thực sự đang trực tiếp tương tác** trước thiết bị và có ý thức đồng ý cấp quyền truy cập tài nguyên cho ứng dụng khách tại thời điểm cụ thể đó.

---

## 3. Bảo mật vượt trội và hỗ trợ MFA

Một nhược điểm chí mạng của **Password Grant** là nó **không hỗ trợ hoặc rất khó triển khai các cơ chế xác thực nâng cao như MFA, Passwordless hoặc xác thực qua sinh trắc học**.

Nhờ việc đưa cổng xác thực và màn hình đồng ý về tập trung tại **Authorization Server**:

*   Bạn có thể bật **MFA** (SMS OTP, Google Authenticator, khóa bảo mật FIDO2) tại **Authorization Server** để bảo vệ tài khoản người dùng ngay lập tức.
*   **100% ứng dụng khách** kết nối qua **Authorization Server** sẽ tự động thừa hưởng khả năng xác thực **MFA** này mà nhà phát triển ứng dụng khách **không cần thay đổi hay bổ sung bất kỳ dòng mã nguồn nào**.

---

## 4. Khi nào có thể bỏ qua bước Consent?

Cổng xác thực chuyển hướng luôn là bắt buộc, tuy nhiên **Consent Screen** có thể được cấu hình linh hoạt để bỏ qua trong một số kịch bản:

*   **First-party App:** Nếu bạn xây dựng ứng dụng khách thuộc sở hữu của chính công ty bạn (ví dụ Mobile App ngân hàng kết nối tới hệ thống API ngân hàng của bạn, là **Confidential Client** chính chủ), bạn có thể bỏ qua bước hiển thị **Consent Screen** để tối ưu trải nghiệm người dùng vì không có rủi ro bị mạo danh bên thứ ba.
*   **Third-party App:** Đối với các đối tác hoặc ứng dụng ngoài hệ thống, **bắt buộc** phải hiển thị **Consent Screen** để người dùng tự bảo vệ quyền riêng tư dữ liệu cá nhân.

---

## 5. Tổng kết

*   **Không dùng Password Grant:** Tránh tuyệt đối việc xây dựng hoặc sử dụng các luồng thu thập mật khẩu trực tiếp trong ứng dụng.
*   **Chuyển hướng an toàn:** Sử dụng các redirect flow tiêu chuẩn để đẩy toàn bộ tác vụ đăng nhập và **MFA** về phía **Authorization Server** chuyên biệt.
*   **Bảo vệ quyền riêng tư:** Thiết kế và bật **Consent Screen** rõ ràng, minh bạch cho các **Third-party App** nhằm nâng cao uy tín bảo mật cho hệ thống.

---

[← Back to README](../README.md)
