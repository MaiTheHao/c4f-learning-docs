# Chuyên đề: OAuth 2.0 & OpenID Connect (OIDC)

Chuyên đề này cung cấp lộ trình học tập từ nền tảng tới thực chiến về **OAuth 2.0** và **OpenID Connect (OIDC)**, hai trụ cột bảo mật trong kiến trúc hệ thống hiện đại, bảo mật API, **SSO** và hệ thống phân tán. Nội dung đi qua năm chặng: phân biệt bản chất ủy quyền của OAuth 2.0 với lớp xác thực danh tính của OIDC, nắm các khái niệm nền tảng như vai trò, loại client, consent và kênh truyền, rồi lần lượt áp dụng vào **Server-Side Web Application**, **Single Page Application (SPA)** và cuối cùng là xác thực danh tính bằng **ID Token** trong OIDC. Sau khi hoàn thành, bạn có thể chọn đúng luồng cho từng loại ứng dụng, nhận diện các lỗi cấu hình **Redirect URI**, lưu trữ token và đối sánh **ID Token** an toàn.

---

## Tổng quan

Bài mở đầu đặt nền cho toàn bộ chuyên đề bằng cách tách bạch **OAuth 2.0** cho ủy quyền truy cập API và **OpenID Connect** cho xác thực danh tính, đồng thời dùng ví dụ đời thực và bảng đối chiếu kỹ thuật để làm rõ khi nào dùng **Access Token**, khi nào cần **ID Token**. [Xem chi tiết OAuth vs OpenID Connect](./overview/oauth_vs_oidc.md).

---

## Khái niệm API Security cơ bản

Bài học về vai trò phân tích năm vai trò logic trong đặc tả OAuth 2.0, luồng phối hợp giữa chúng, và lý do mô hình ủy quyền bằng **Access Token** an toàn hơn việc chia sẻ mật khẩu trực tiếp. [Xem chi tiết Các vai trò trong OAuth 2.0](./api_security_concepts/roles_permissions.md).

Bài học về loại ứng dụng phân biệt **Confidential Client** với **Public Client** dựa trên khả năng bảo vệ thông tin xác thực, kèm bảng đối chiếu từng nền tảng và ảnh hưởng của việc phân loại tới chính sách cấp token. [Xem chi tiết Các loại ứng dụng Client](./api_security_concepts/application_types.md).

Bài học về **Consent** giải thích vì sao cần màn hình xin phép thay cho cơ chế thu thập mật khẩu, đồng thời nêu các trường hợp có thể bỏ qua bước này với ứng dụng chính chủ. [Xem chi tiết Sự đồng ý của người dùng](./api_security_concepts/user_consent.md).

Bài học về kênh truyền dữ liệu so sánh **Front Channel** và **Back Channel**, chỉ rõ rủi ro khi dữ liệu đi qua trình duyệt và vai trò của việc tách hai kênh trong thiết kế luồng OAuth hiện đại. [Xem chi tiết Front Channel & Back Channel](./api_security_concepts/front_channel_and_back_channel.md).

Bài học về định danh ứng dụng đi sâu vào **Client Identity**, vai trò của `client_id`, `client_secret`, cơ chế **PKCE** cho **Public Client** và ràng buộc bảo mật của **Redirect URI**. [Xem chi tiết Định danh ứng dụng](./api_security_concepts/app_identity.md).

Bài học về **OAuth Clients** nhìn từ góc độ nhà phát triển: các môi trường chạy thực tế của client, phân chia trách nhiệm giữa client và **Authorization Server**, và lộ trình các chuyên đề tiếp theo. [Xem chi tiết OAuth Clients](./api_security_concepts/oauth_clients.md).

---

## OAuth cho Server-Side Web Application

Bài học về đăng ký client hướng dẫn quy trình khai báo ứng dụng, các metadata bắt buộc, cách nhận **Client ID**/**Client Secret** và những ràng buộc bảo mật cho **Redirect URI**. [Xem chi tiết Đăng ký OAuth Client](./oauth_for_server_side_app/registering.md).

Bài học về luồng **Authorization Code Flow** cho **Web Application** phân tích chi tiết từng bước qua **Front Channel** và **Back Channel**, cơ chế **PKCE** bổ sung cho **Confidential Client**, các tham số HTTP và cách dùng **Refresh Token**. [Xem chi tiết Authorization Code Flow cho Web Application](./oauth_for_server_side_app/authorization_code_flow_for_web_application.md).

---

## OAuth cho Single Page Application (SPA)

Bài học về giới hạn của môi trường trình duyệt vạch rõ các rủi ro **XSS**, mã JavaScript bên thứ ba, **Browser Extension** độc hại và giới hạn lưu trữ token của **SPA**. [Xem chi tiết Giới hạn của môi trường trình duyệt](./oauth_for_spa/problem_with_browser_env.md).

Bài học về luồng **Authorization Code Flow** cho SPA trình bày cách kết hợp **PKCE** khi không có **Client Secret**, so sánh với luồng **Web Server** và cung cấp request mẫu qua **Front Channel** lẫn **Back Channel**. [Xem chi tiết Authorization Code Flow cho SPA](./oauth_for_spa/authorization_code_flow_for_spa.md).

Bài học về bảo vệ token trong trình duyệt so sánh **LocalStorage**, **SessionStorage**, cookie và các phương án nâng cao như **In-Memory**, **Service Worker**, **WebCrypto API** trước rủi ro **XSS**. [Xem chi tiết Các phương pháp bảo vệ token trong trình duyệt](./oauth_for_spa/protecting_token_in_browser.md).

Bài học về mô hình **Backend-for-Frontend (BFF)** giới thiệu kiến trúc giữ token ngoài phạm vi JavaScript bằng cookie **HttpOnly Secure**, kèm luồng hoạt động chi tiết và các cờ bảo mật chống **CSRF**. [Xem chi tiết Mô hình Backend-for-Frontend](./oauth_for_spa/protecting_browser_with_backend.md).

---

## OpenID Connect (OIDC)

Bài học đầu tiên về OIDC giải thích bản chất của **ID Token**, cấu trúc **JWT** ba phần và các claim định danh tiêu chuẩn như `sub`, `iss`, `aud`. [Xem chi tiết ID Token là gì](./openidconnect/what_is_id_token.md).

Bài học phân biệt **ID Token** và **Access Token** làm rõ khác biệt về mục tiêu, **Audience**, định dạng **JWT** và nguyên tắc đối xử **Access Token** như chuỗi opaque. [Xem chi tiết Phân biệt ID Token và Access Token](./openidconnect/how_id_token_diff_from_access_token.md).

Bài học về thu nhận **ID Token** hướng dẫn cấu hình scope `openid`, nhận token qua **Back Channel**, loại bỏ **Implicit Flow** và dùng các scope mở rộng như `profile`, `email`, `address`, `phone`. [Xem chi tiết Quy trình thu nhận ID Token](./openidconnect/obtaining_an_id_token.md).

Bài học về **OIDC Hybrid Flow** phân tích các tổ hợp `response_type`, rủi ro khi trả **Access Token** qua **Front Channel**, vai trò của claim `c_hash` chống **Code Injection** và khuyến nghị thay bằng **Authorization Code Flow** kết hợp **PKCE**. [Xem chi tiết Luồng Hybrid trong OpenID Connect](./openidconnect/hybrid_openid_connect_flow.md).

Bài học cuối về xác thực **ID Token** trình bày quy trình năm bước gồm kiểm tra chữ ký số, `iss`, `aud`, `exp`, `nonce`, khác biệt trách nhiệm giữa hai kênh truyền và cách xử lý claim `sub`, `amr`. [Xem chi tiết Quy trình xác thực và sử dụng ID Token](./openidconnect/validating_and_using_an_id_token.md).

---

[← Quay lại trang chủ](../../README.md)
