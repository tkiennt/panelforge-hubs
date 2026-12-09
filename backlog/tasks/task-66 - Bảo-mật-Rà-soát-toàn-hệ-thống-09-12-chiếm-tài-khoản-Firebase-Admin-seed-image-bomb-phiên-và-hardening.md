---
id: TASK-66
title: >-
  [Bảo mật] Rà soát toàn hệ thống 09/12: chiếm tài khoản Firebase, Admin seed,
  image bomb, phiên và hardening
status: Done
assignee:
  - '@claude'
created_date: '2026-12-09T03:22:22Z'
updated_date: '2026-12-09T05:28:42Z'
labels:
  - security
  - be
  - fe
  - mobile
  - deploy
dependencies:
  - TASK-63
priority: high
type: bug
ordinal: 428000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 09/12 yêu cầu tiếp tục kiểm tra bảo mật toàn hệ thống sau TASK-63 (IDOR). Rà soát chỉ đọc BE (xác thực, phiên, cấu hình, webhook; xử lý đầu vào), FE, mobile và phụ thuộc. Đã tự đọc code xác nhận các mục đánh dấu [XN].

CAO
1. [XN] Chiếm tài khoản qua đăng nhập Firebase: ExternalLoginCommand tìm user theo `FirebaseUid == uid || Email == email`, không kiểm claim email_verified, khớp cả user đã gắn uid khác rồi ConfirmEmail. Nếu bật provider Email/Password (hoặc provider không xác thực email) trên Firebase, kẻ tấn công tạo tài khoản Firebase bằng email nạn nhân (kể cả admin@...) và nhận phiên của nạn nhân (trừ khi bật 2FA).

TRUNG BÌNH
2. [XN] Môi trường dev/test công khai (deploy/staging api-dev, Seed__Demo=true) seed tài khoản Admin với mật khẩu ghi cứng trong DevUserSeeder → ai đọc repo cũng vào được Admin.
3. [XN] Image bomb: SetMyAvatar (mọi user, kể cả Reader tự đăng ký) và artwork/cover/Bible chỉ kiểm dung lượng + magic bytes rồi SKBitmap.Decode không giới hạn số điểm ảnh → PNG vài MB khai 40000×40000 làm API hết RAM; ảnh bomb đã lưu bị giải nén lại ở thumbnail, preview, catalog công khai, export.
4. [XN] BibleImageReader tra Asset theo GUID trong ReferenceImageUrl không lọc workspace → studio A đọc được ảnh của studio khác (gửi vào AI/kiểm nhất quán) nếu biết id asset.
5. Brute-force mật khẩu chỉ giới hạn theo IP (10/phút), không khoá theo tài khoản.
6. Đổi vai hệ thống / hạ Admin không thu hồi phiên: role nằm trong JWT tới khi hết hạn (60').
7. Logout không gửi refresh token (client Bearer/mobile) không thu hồi phiên; nên thu hồi theo session_id.
8. FE chưa có CSP; bản deploy nginx thiếu X-Frame-Options/nosniff (chỉ có ở public/_headers).

THẤP
9. Swagger luôn bật ở mọi môi trường; không HSTS/UseHttpsRedirection.
10. OTP lưu plaintext, so sánh không constant-time; 2FA không đếm lần sai theo tài khoản.
11. Lộ email tồn tại (register, reset, verify, timing login).
12. /api/auth/external-login không rate limit và trả nguyên thông báo lỗi Firebase.
13. Logout xoá cookie thiếu Secure/SameSite (AuthCookies.Clear không truyền Request).
14. Dùng chung khoá webhook SePay cho main và dev.
15. Bible data: URL không giới hạn kích thước; page rất lớn làm tràn Skip → 500; tên studio thô trong tiêu đề email mời.
16. FE còn code chết ghi token vào localStorage và ?redirect= không kiểm (chưa chạm được hôm nay); mobile còn fallback http:// và hàm lưu token preview trong SharedPreferences (không ai gọi).
17. npm: 4 cảnh báo high qua @grpc/grpc-js (kéo bởi firebase) — lỗi phía máy chủ gRPC Node, gần như không ảnh hưởng web. NuGet: không có gói lỗi.

Đã kiểm và ổn: BCrypt, JWT validate đủ, cookie HttpOnly/Secure, chống CSRF bằng header, CORS danh sách cố định, refresh token xoay vòng + phát hiện dùng lại, AccessTokenGuard, webhook SePay so sánh constant-time + idempotent, khoá AI mã hoá Data Protection và không trả ra client, không mass-assignment role, không SSRF/SQL injection/XXE/zip slip, upload chỉ PNG/JPEG/WebP theo magic bytes, không XSS (không dangerouslySetInnerHTML/markdown), mobile lưu token bằng flutter_secure_storage. .env chứa khoá Gemini của FE không bị git theo dõi và không vào bundle.

Chờ Kiên chọn nhóm cần sửa trước khi code.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Kiên chốt danh sách mục cần sửa và cách xử lý Admin seed trên môi trường dev
- [x] #2 Mỗi mục BE được sửa có test chứng minh chặn được kịch bản tấn công
- [x] #3 Mục không sửa được ghi lý do vào task
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
BE trong worktree sec-g1, merge local trungkien, không push.
1. ExternalLoginCommand: từ chối khi email_verified != true; chỉ gắn theo email khi user chưa có FirebaseUid; user có FirebaseUid khác uid → từ chối. FirebaseIdentityVerifier trả thêm EmailVerified. external-login thêm [EnableRateLimiting("auth")], không trả nguyên thông báo lỗi Firebase.
2. Image bomb: đọc kích thước header (SKCodec) trước khi decode, giới hạn số điểm ảnh; áp ở upload (AssetRules/handler) và ở SkiaImageThumbnailer.
3. BibleImageReader: tra Asset theo id chỉ trong workspace của series.
4. AssignUserRole / vô hiệu hoá user: thu hồi mọi refresh token (RefreshTokenRevocation).
5. LogoutCommand: không có refresh token thì thu hồi theo session_id của access token.
6. Test cho từng mục; chạy test Auth/Assets/Bible/Admin liên quan.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
09/12 Kiên chọn sửa nhóm 1: mục 1 (Firebase), 3 (image bomb), 4 (Bible asset), 6 (đổi vai thu hồi phiên), 7 (logout theo session), 12 (rate limit external-login). Mục 2 (Admin seed dev) chờ Kiên chọn cách xử lý.

09/12 Nhóm 1 xong, merge local vào BE trungkien 327737a2 (không push): c1e6e02d fix(auth) — Firebase chỉ ghép theo email khi email_verified và tài khoản chưa gắn uid, rate limit external-login, không trả lỗi Firebase thô; đổi vai hệ thống thu hồi mọi phiên (AssignUserRole thành ITransactionalCommand); logout không có refresh token thu hồi theo session_id. 75fb7071 fix(asset) — upload ảnh (artwork, Bible, cover chapter/series/workspace, ảnh series, cover bản dịch, avatar) từ chối header >100 MP; SkiaDecodeGuard kiểm kích thước trước mọi decode (thumbnail, ColorFraction, export, ghép chữ) nên cả ảnh bomb đã lưu cũng không giải nén; BibleImageReader chỉ đọc Asset cùng workspace của series. Header không đọc được không bị chặn lúc upload (17 file test dùng ảnh giả chỉ có magic bytes) mà để SkiaDecodeGuard chặn khi giải nén.

Test: 860 pass (Auth, Logout, Admin, Assets, Users, Bible, Consistency, Series, Workspaces, Chapters, Publisher, Exports, ImagePixelLimit). Lỗi còn lại không do thay đổi này: EditionBalloonChangeRequestTests (đã lỗi từ trước), HttpPipelineTests cần Postgres cục bộ (worktree không có chuỗi kết nối, 28P01) — chưa chạy được.

Còn lại: mục 2 Admin seed trên dev chờ Kiên chọn; nhóm 2 hardening (5, 8–11, 13, 15, 16) chưa làm; việc vận hành (14 khoá SePay riêng, giới hạn Firebase API key theo referrer, kiểm provider Firebase) do Kiên tự làm.

09/12 phiên public-routes (Kiên yêu cầu rà đường dẫn công khai sau đợt siết quyền): chạy thật bằng Playwright cô lập chưa đăng nhập — catalog, 'Truyện theo Studio', bảng giá gói Studio, trang series, chương miễn phí đều mở được; /api/catalog/* 200 cả khi cookie pf_access hỏng; Ví, thư viện, mở khoá, mua gói trả 401. Đợt siết quyền không chặn nhầm khách. Lỗi FE đã sửa (mục 16 một phần): ?redirect= sau đăng nhập bị bỏ (nay quay lại đúng trang, chỉ nhận đường dẫn nội bộ, chặn //host và /\host); đăng xuất ở trang riêng tư bật hộp đăng nhập thay vì về trang chủ. Thêm test: BE PublicReaderEndpointContractTests (chiều ngược của ratchet) + 2 test HTTP trong HttpPipelineTests (cần Postgres cục bộ, máy này sai mật khẩu nên chưa chạy, đã kiểm bằng curl); FE routes.public.test.tsx, AuthLayout.redirect.test.tsx. BE merge local trungkien cd11af3f.

FE merge local trungkien ab44d2e9 (fix 17445506), không push. Đã kiểm lại trên app chạy: Reader đăng nhập từ /login?redirect=/catalog/series/<id> quay về đúng trang series; đăng xuất ở /catalog/profile về / không bật hộp đăng nhập; sau đó khách vào /catalog/wallet vẫn được mời đăng nhập. Test FE: routes.public + AuthLayout.redirect xanh. Lỗi cũ không do việc này: PublicPreviewView.test chờ chữ 'RTL: Phải qua Trái' (locale đã đổi chữ thường), routes.producer.test 'opens the selected chapter in the existing desk' hết giờ cả trên trungkien gốc; typecheck đỏ ở SeriesBibleView.test.tsx (subtitleInput) do commit bible của phiên khác.

09/12 Hoàn tất Mục 2 (Admin seed) + Nhóm 2 hardening (5, 8, 9, 10, 11, 13, 15, 16):
- Mục 2 (BE): `DevUserSeeder.SeedAsync` chỉ seed tài khoản Admin khi truyền `Seed:AdminPassword` (`Seed__AdminPassword`) từ cấu hình/env; không còn dùng `DefaultPassword` cứng trong repo cho Admin.
- Mục 5 (BE): `SecurityAudit.IsLoginBlockedAsync` + `LoginCommandHandler` khoá tạm thời theo tài khoản sau 10 lần sai mật khẩu trong 15 phút (từ chối cả mật khẩu đúng) và luôn chạy `VerifyPassword` với dummy hash để chống timing leak.
- Mục 8 (FE): bổ sung `Content-Security-Policy` vào `public/_headers` và `nginx.conf`; đồng bộ `X-Frame-Options`, `X-Content-Type-Options: nosniff`, `Cross-Origin-Opener-Policy` vào `nginx.conf` (cả block asset).
- Mục 9 (BE): `Program.cs` chỉ bật Swagger khi `IsDevelopment()` hoặc `Swagger:Enabled=true`; bật `UseHsts()` và `UseHttpsRedirection()` khi khác Development (sau `UseForwardedHeaders`).
- Mục 10 (BE): `AuthSecrets.HashOtp` băm SHA-256 trước khi lưu OTP (Register, ForgotPassword, ResendVerification, AdminResendVerification, SendChangePasswordOtp, WorkspaceInvitation), `AuthSecrets.OtpMatches` so sánh bằng `CryptographicOperations.FixedTimeEquals`; bổ sung `IsTwoFactorBlockedAsync` + ghi `TwoFactorFailed` cho `DisableTwoFactorCommand` và `VerifyTwoFactorCommand.ConfirmSetupAsync`.
- Mục 11 (BE): `RegisterCommand`, `ResendVerificationEmailCommand`, `VerifyEmailCommand`, `ResetPasswordCommand` trả phản hồi đồng nhất, không lộ email đã tồn tại/đã xác thực.
- Mục 13 (BE): `AuthController` truyền `Request` vào mọi lời gọi `AuthCookies.Clear(Response, Request)` để giữ `Secure`/`SameSite` khớp khi xoá cookie.
- Mục 15 (BE): `BibleImageReader` giới hạn `MaxDataUrlLength` (~7 MB); `PaginationGuard.SafeSkip` chống tràn số `int` ở 13 query `.Skip(...)`; `EmailService` lọc CR/LF và ký tự điều khiển khỏi tiêu đề/giá trị mời studio.
- Mục 16 (FE & Mobile): xoá code ghi `token`/`refreshToken` vào `localStorage` ở `LoginPage.tsx`, `RegisterPage.tsx`, `App.tsx`; Mobile `ApiConfig` chặn fallback `http://` ở `kReleaseMode` (bắt buộc `https://` qua `API_BASE_URL`), xoá helper `RecentReviewToken` không dùng trong `PreferencesService`.
- Mục không sửa trong code (theo phân loại của task): Mục 14 (khoá SePay riêng dev/main là việc vận hành) và Mục 17 (`@grpc/grpc-js` từ `firebase` SDK phía Node, không ảnh hưởng trình duyệt).
- Kiểm tra: BE `dotnet test -c Release --filter "FullyQualifiedName~AuthCommandHandlerTests|FullyQualifiedName~SecurityHardeningGroup2Tests"` pass 74/74; Mobile `flutter analyze lib/services/api_config.dart lib/services/preferences_service.dart` 0 issues; FE `tsc --noEmit` không lỗi ở các file auth đã sửa (còn 5 lỗi cũ ở `ScriptEditorView.tsx`).
<!-- SECTION:NOTES:END -->
