# Luồng kiểm tra bảo mật và đường dẫn

Workflow `Security Checks` (`.github/workflows/security.yml`) có trong cả BE `PanelForge_FA26SE251` và FE `panelforge-fe`. Nó chạy khi push lên `main`, `dev`, `deploy`, `trungkien`, khi mở PR vào `main`/`dev`, mỗi thứ Hai lúc 02:00 UTC, và khi bấm chạy tay. Job nào đỏ là PR chưa được merge.

Các danh sách đã duyệt hoạt động như **chốt chặn một chiều**. Thêm một mục mới (endpoint công khai, route công khai, ngoại lệ lỗ hổng) sẽ làm CI đỏ cho tới khi người review thêm mục đó vào danh sách, kèm lý do. Khi gỡ một mục khỏi code thì phải xoá dòng tương ứng trong danh sách.

## BE: `PanelForge_FA26SE251`

| Job | Kiểm gì | Ở đâu |
|---|---|---|
| `api-authorization` | Mọi action HTTP đều có `[Authorize]`, `[RequireWorkspaceRole]` hoặc `[AllowAnonymous]` | `test/.../API/ControllerAuthorizationCoverageTests.cs` |
| | Endpoint công khai nằm trong `ReviewedAnonymousEndpoints` | `test/.../API/ApiSecurityRatchetTests.cs` |
| | Endpoint nhận ID tài nguyên (`{seriesId}`, `{chapterId}`...) mà chỉ có `[Authorize]` nằm trong `ReviewedResourceEndpointsWithoutWorkspaceRole`, vì handler phải tự kiểm phạm vi để chống IDOR | như trên |
| | Endpoint `Admin*` / `api/admin/*` chỉ cho vai trò `Admin`; mọi SignalR hub đều có `[Authorize]` | như trên |
| | Các test quyền theo module (`*PermissionTests`, `*AuthorizationTests`) | `test/.../API/` |
| `dependencies` | Gói NuGet (kể cả gói gián tiếp) không có lỗ hổng High/Critical | `scripts/check-vulnerable-packages.ps1` |
| `secrets` | Commit mới không lộ khoá hay mật khẩu (gitleaks, bộ luật mặc định) | `.gitleaks.toml` |

Chạy ở máy:

```powershell
dotnet test test/PanelForge.UnitTests --filter "FullyQualifiedName~ApiSecurityRatchetTests|FullyQualifiedName~ControllerAuthorizationCoverageTests"
```

```powershell
powershell -File scripts/check-vulnerable-packages.ps1
```

## FE: `panelforge-fe`

| Job | Kiểm gì | Ở đâu |
|---|---|---|
| `routes` | Route không nằm dưới `<PrivateRoute>` nằm trong `PUBLIC_ROUTES`. Route studio (`/workspaces/:workspaceId...`) có cổng vai trò (`guard(...)`, `RequireWorkspaceRole`, `AdminRoute`, `ByRole`) hoặc nằm trong `STUDIO_ROUTES_WITHOUT_ROLE_GATE`. Không có route trùng | `scripts/check-routes.mjs` (`npm run security:routes`) |
| | Mọi hàm `build*Url` trong `src/app/routePaths.ts` trỏ tới route có thật | `src/app/routePaths.routes.test.ts` |
| `dependencies` | `npm audit --omit=dev` không có lỗ hổng high/critical ngoài `REVIEWED_ADVISORIES` | `scripts/check-deps.mjs` (`npm run security:deps`) |
| `secrets` | Commit mới không lộ bí mật. Firebase web `apiKey` được bỏ qua vì đây là định danh công khai | `.gitleaks.toml` |

Chạy ở máy: `npm run security`.

Ẩn route ở FE chỉ là trải nghiệm người dùng; quyền thật luôn được kiểm ở API (BR, `panelforge-security`).

## Khi CI đỏ

- **Endpoint/route công khai mới:** nếu không cố ý, thêm `[Authorize]`/`[RequireWorkspaceRole]` (BE) hoặc đặt route dưới `<PrivateRoute>`/`guard(...)` (FE). Nếu cố ý, rà các điểm: dữ liệu trả ra có riêng tư không, có giới hạn tần suất không, có token ký không. Sau đó thêm vào danh sách kèm chú thích.
- **Endpoint theo ID chỉ có `[Authorize]`:** kiểm handler có xác minh người gọi thuộc studio/series đó (`IsSeriesMemberAsync`, `IsOwnerOrProducerAsync`, `AiSeriesAccess`...). Có rồi thì thêm vào danh sách; chưa có thì sửa handler.
- **Lỗ hổng thư viện:** FE chạy `npm audit fix`; BE nâng gói hoặc ghim bản vá trong `.csproj`. Chỉ ghi ngoại lệ khi bản sửa phá vỡ hoặc lỗ hổng không chạm tới môi trường chạy thật, và ghi rõ lý do cùng ngày rà lại.
- **Bí mật bị lộ:** thu hồi và tạo lại khoá trước, sau đó mới xoá khỏi code. Xoá khỏi code không thu hồi được khoá đã nằm trong lịch sử git.

Ngoại lệ hiện có (2026-12-07): FE `GHSA-m9gg-hp2v-232j` (`@grpc/grpc-js` qua `firebase`). Đã kiểm `dist/` không chứa grpc-js, và FE không dùng Firestore. Bản sửa duy nhất là hạ `firebase` xuống 9.14 (đổi bản chính), nên cần rà lại khi nâng `firebase`.
