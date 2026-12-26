# 40. Luồng màn hình sau đăng ký: Writer viết riêng và Artist, Letterer chờ lời mời

> Trạng thái: **Kiên chốt A+ ngày 2026-12-26** (§6). Làm theo §7, mỗi giai đoạn một session, mỗi session một worktree riêng. Q1–Q5 ở §8 theo đề xuất. Sau khi xong A+ thì gộp các commit mới của `origin/tam` vào `trungkien`.
> Đọc trên: BE và FE nhánh `trungkien` (FE HEAD `3748e8a2`), spec V3 §3 và §15, spec V2.6 D11 và Q67.

## 0. Câu hỏi gốc

Kiên hỏi: *"Nếu vai chỉ được gán khi vào dự án thì lúc chưa vào dự án người dùng là gì?"*

Code hiện tại trả lời như sau. **Tài khoản không có vai nghề.** Sáu vai lõi chỉ có khi người dùng là thành viên của một workspace. Khi chưa thuộc workspace nào, tài khoản là **Độc giả** (V2.6 D11) và chỉ dùng được khu `/catalog`.

Writer khác Artist và Letterer ở một điểm: Writer **tự tạo được workspace của mình** (không gian viết riêng), và có vai Writer ngay trong đó. Artist và Letterer phải chờ một Studio mời họ vào.

Vì vậy không cần vai trên tài khoản. Cái còn thiếu là **đường đi**: từ khu Độc giả hiện chưa có lối nào tới *Viết riêng* (§2, lệch L1).

## 1. Hiện trạng

### 1.1. Backend

| Điểm | Ở đâu | Nội dung |
|---|---|---|
| Vai hệ thống | `PanelForge.Domain/Enums/SystemRole.cs` | Chỉ có `User` và `Admin`. Publisher không còn là vai hệ thống |
| Vai nghề | `WorkspaceRole`, gắn ở `WorkspaceMember` | Producer, Writer, Artist, Letterer, Editor, Publisher. Mỗi workspace một vai |
| Đăng ký | `Features/Auth/Models/RegisterRequest.cs` | Hỏi email, mật khẩu, họ tên, số điện thoại. **Không hỏi vai** |
| Quyền mở Studio | `Entities/Identity/User.cs:50` `CanCreateStudio` | Có quyền này khi mua gói mở Studio (`PurchaseStudioPlanCommand.cs:92`) hoặc khi Admin cấp tay (`GrantStudioCreationPermissionCommand`). Từ Q67 không còn gói miễn phí |
| Tạo Studio | `Features/Workspaces/Commands/CreateWorkspace/…:44` | Phải có `CanCreateStudio`. Người tạo thành Producer |
| Viết riêng | `Features/Workspaces/Commands/CreatePersonalWorkspace/CreatePersonalWorkspaceCommand.cs:20-43` | Mọi `User` đều tạo được, trừ Admin. Mỗi người tối đa 1, quá thì `409 PERSONAL_WORKSPACE_EXISTS`. Người tạo vào với vai `Writer`, không phải Producer |
| Trang đầu sau đăng nhập | `Features/Auth/Queries/GetLandingContext/GetLandingContextQuery.cs:61-73` | Admin vào `AdminDashboard`. Có workspace vào `YourWorkspaces`. Có `CanCreateStudio` vào `StudioCreation`. Còn lại vào `PublicCatalog` |
| Mời vào Studio | `WorkspacesController` `POST {id}/members`, `pending-invitations`, `accept-invitation`, `reject-invitation` | Producer mời theo email kèm vai. Người được mời nhận lời ở khu Độc giả |
| Hợp tác | `Features/SeriesCollaborations/` | Đề nghị, Rút, Từ chối, Chấp nhận, *Gửi sang Studio*. Chấp nhận thì nhập bản sao `CoProduced` và thêm Writer vào Studio |

### 1.2. Frontend

| Điểm | Ở đâu | Nội dung |
|---|---|---|
| Sau đăng ký | `roles/guest/views/RegisterPage.tsx:137-149` | Đọc landing-context. Nếu là `PublicCatalog` thì vào `/catalog`, còn lại vào `/workspaces` |
| Sau đăng nhập | `App.tsx:951-965` | Giống trên. Thành viên Studio đi tiếp theo `resolveMemberLanding` |
| Xác định Độc giả | `app/readerAccount.ts:10-11` | Độc giả là tài khoản có `suggestedLanding === 'PublicCatalog'` |
| Chặn Độc giả | `app/routes.tsx:606-617` `ReaderGate`, gắn ở `routes.tsx:966` | Độc giả mở bất kỳ route Studio nào, kể cả `/workspaces`, đều bị chuyển về `/catalog` |
| Nút *Viết riêng* | `shared/views/WorkspaceListView.tsx:472-512` | **Chỉ có ở `/workspaces`**. Ẩn với Admin và với người đã có không gian riêng |
| Ra khỏi khu Độc giả | `App.tsx:1025-1049` | Có hai lối: nhận lời mời (`onReaderJoinedStudio`, sang `/catalog/welcome/:workspaceId` rồi vào Studio) và mua gói (`onStudioUnlocked`, sang `/workspaces?create=1`). **Viết riêng chưa có lối nào** |
| Lời mời ở khu Độc giả | `roles/reader/layout/SiteHeader.tsx:63`, `ReaderNotificationsView.tsx:28` | Độc giả thấy và nhận lời mời ngay trong `/catalog` |
| Chọn trang theo vai | `app/memberLanding.ts:18-22` | Không có workspace thì vào `/workspaces`. Là Writer ở đâu đó thì vào `/writer`. Có đúng 1 Studio thì vào tổng quan Studio đó. Có nhiều Studio: Producer vào `/workspaces`, vai khác vào `/my-work` |
| Không gian riêng | `app/routes.tsx:365` | `/workspaces/<personal>` chuyển sang `/writer`. Màn Series cá nhân là `roles/writer/views/WriterPersonalSeriesView.tsx` |
| Artist, Letterer | `roles/artist/views/`, `roles/letterer/views/` | Chỉ có màn chọn chương và bàn làm việc. **Không có màn soạn kịch bản**, cũng không có màn nào khi chưa có Studio |

### 1.3. Test `routes.contributor.test.tsx`

Tôi đã chạy riêng hai test về không gian viết riêng ở HEAD `3748e8a2`:

```
npx vitest run src/app/routes.contributor.test.tsx -t "viết riêng"
```

Kết quả: **2 passed**. Chúng không còn hỏng ở HEAD này; có lẽ đợt merge gần đây đã sửa.

Hai test này luôn coi người dùng không phải Độc giả (`renderAs(..., false)`), nên **không phủ** đường tài khoản mới không có workspace. Lỗ hổng L1 vì thế không làm test nào đỏ, và cần thêm test riêng (§5).

## 2. Chỗ lệch giữa spec và code

| Mã | Spec nói | Code làm | Hậu quả |
|---|---|---|---|
| **L1** | V3 §15.1 bước 1 (dòng 974): Writer bấm *Viết riêng* **ở màn danh sách workspace** | Tài khoản mới không có workspace là Độc giả, và `ReaderGate` chặn `/workspaces` | **Writer mới đăng ký không bắt đầu viết được.** Chỉ người đã thuộc một Studio mới thấy nút. E2E `e2e/specs/13-col-flow2-collab.spec.ts:154` tạo không gian riêng bằng gọi API (`personalWorkspace(page)`), nên không lộ lỗi |
| L2 | V2.6 D11 (dòng 81): Độc giả là người không thuộc Studio nào và không có quyền tạo Studio | Có không gian riêng thì landing trả `YourWorkspaces`, nên chủ không gian riêng không còn là Độc giả | Đúng ý đồ, nhưng D11 chưa ghi trường hợp này. Nên sửa câu định nghĩa |
| L3 | V3 §3 (dòng 129): *Viết riêng* ✅ cho cả 6 vai | Đúng như spec: mọi `User` trừ Admin | Hợp lý, vì tài khoản không có vai thì không chặn theo vai được. Nhưng ô "✅ Artist" dễ đọc thành "Artist có màn soạn kịch bản". Thực ra ai bấm *Viết riêng* cũng vào với vai Writer |
| L4 | §15.1: Writer có không gian riêng làm việc ngay | Màn chào sau khi nhận lời mời (`/catalog/welcome/:id`) có sẵn cho Artist và Letterer. Writer viết riêng thì chưa có màn chào nào | Thiếu một lối và một màn chào tương ứng |
| L5 | Q67 (dòng 94): *Viết riêng* vẫn miễn phí | Trang `/catalog/pricing` (`open-studio`) chỉ nói về mở Studio trả phí | Người muốn viết dễ tưởng phải trả tiền |

## 3. Tham chiếu bên ngoài

| Nền tảng | Cách làm | Điều rút ra cho PanelForge |
|---|---|---|
| WEBTOON Canvas | Có tài khoản là đăng truyện được ngay: vào trang Publish, đặt tên, chọn thể loại. Không có vai, không cần nhóm ([What is CANVAS?](https://webtoons.com/en/creators101/getstarted), [Publishing on CANVAS](https://help.line.me/LINE_WEBTOON/web/categoryId/20006012/3/pc?lang=en)) | Người sáng tác tự tạo truyện trước. Đây là mô hình *Viết riêng* |
| Figma | Bản nháp phải nằm trong một team; muốn làm riêng thì tạo team miễn phí. Vai (can edit, can view) gán **khi được mời vào team**, rồi áp xuống file trong team ([Updates to drafts](https://help.figma.com/hc/en-us/articles/18409526530967-Updates-to-how-drafts-work), [blog](https://www.figma.com/blog/updates-to-how-drafts-work/)) | Giống hệt PanelForge: không gian riêng cũng là một workspace, và vai gắn theo workspace, không gắn theo tài khoản |
| GitHub | Tài khoản cá nhân không có vai. Vai (owner, member) chọn khi mời vào organization. Có cả "outside collaborator": được vào vài repo mà không là thành viên org ([Roles in an organization](https://docs.github.com/en/organizations/managing-peoples-access-to-your-organization-with-roles/permissions-of-predefined-organization-roles)) | Xác nhận mô hình "vai theo nơi làm". Tương ứng với ê-kíp Series (BR-07) |
| Letterer, họa sĩ manga tự do | Họ nhận việc qua giới thiệu, bài test, hoặc gặp editor ở hội chợ. Họ có portfolio riêng chứ không có kho truyện riêng. Việc thường là work-for-hire ([Swet](https://swet.jp/members/article/manga_lettering_and_translation), [ANN forum](https://www.animenewsnetwork.com/bbs/phpBB2/viewtopic.php?p=2646874), [ANN Anime NYC guide](https://www.animenewsnetwork.com/convention/2025/all-the-news-and-reviews-from-anime-nyc/the-anime-nyc-guide-to-working-in-the-american-manga-industry/.228168)) | Artist và Letterer **không cần không gian riêng để làm việc**: họ chờ lời mời. Portfolio là việc có thì tốt, nằm ngoài phạm vi demo |

Kết luận: các nền tảng trên đều gắn vai theo nơi làm (team, org, Studio), không gắn theo tài khoản. Người sáng tác nội dung gốc thì tự tạo được nơi làm của mình ngay. Người làm theo đơn đặt hàng thì vào qua lời mời.

## 4. Các phương án

Cả ba phương án giữ 6 vai lõi, không thêm vai và không đổi `SystemRole`.

### Phương án A: giữ vai theo workspace, thêm lối *Viết riêng* ở khu Độc giả (khuyên dùng; bản cuối là A+ ở §6, việc làm ở §7)

Lúc chưa vào dự án, tài khoản vẫn là Độc giả. Thêm một lối *Bắt đầu viết truyện* trong khu `/catalog`, ở đầu trang, Hồ sơ và trang Gói. Có thể thêm một màn hỏi **"Bạn muốn làm gì?"** ngay sau đăng ký. Câu trả lời ở màn này chỉ để chọn trang đầu, **không lưu thành vai**.

```mermaid
flowchart TD
  R[Đăng ký và xác minh email] --> Q{Màn chọn mục đích<br/>chỉ để điều hướng, không lưu}
  Q -->|Đọc truyện| C[/catalog/]
  Q -->|Viết truyện| W1[POST /api/workspaces/personal<br/>vai Writer trong không gian riêng]
  W1 --> W2[/writer: tạo Series đầu tiên/]
  W2 --> W3[Soạn kịch bản]
  W3 --> W4[Đề nghị hợp tác với Studio]
  W4 -->|Producer chấp nhận| W5[Series CoProduced trong Studio<br/>Writer sửa được tên, mô tả]
  Q -->|Tôi là họa sĩ, letterer| AL1[/catalog: chờ lời mời<br/>chuông, Thông báo/]
  AL1 -->|Producer mời với vai Artist hoặc Letterer| AL2[/catalog/welcome/:id/]
  AL2 --> AL3[Studio, Bàn việc: chọn chương được giao]
  AL3 --> AL4[Bàn vẽ hoặc bàn chữ]
  Q -->|Mở Studio| P1[/catalog/pricing: mua gói/]
  P1 --> P2[/workspaces?create=1: vai Producer/]
  P2 --> P3[Tạo Series, mời ê-kíp]
  P3 -->|mời Writer| WS[Writer vào Series do Studio tạo<br/>không sửa thiết lập Series]
  P3 -->|mời Artist, Letterer| AL1
```

Màn đầu tiên khi chưa có Studio:

| Vai mong muốn | Màn đầu | Không gian riêng | Màn soạn kịch bản |
|---|---|---|---|
| Writer | `/writer` (sau khi bấm *Viết riêng*) | Có, vai Writer | Có, trong không gian riêng |
| Artist | `/catalog`, có lời mời ở chuông và Thông báo | Không | **Không**. Kịch bản là của Writer. Artist chỉ đọc kịch bản của chương được giao |
| Letterer | Như Artist | Không | Không |
| Producer | `/catalog/pricing`, rồi `/workspaces?create=1` | Không cần, Studio là nơi làm | Không (Q33) |

Writer vào Studio theo hai mô hình đã chốt. Code đã có cả hai và không phải đổi:

- **Mô hình 1, mang Series đi hợp tác.** Hệ thống nhập bản sao `CoProduced`. Writer sửa được tên và mô tả, tải được bìa (COL-16, `canEditBasics = true`). Không rút về được (COL-10).
- **Mô hình 2, làm trong Series do Producer tạo.** Producer mời Writer với vai Writer và thêm vào ê-kíp Series. Series có `OwnershipMode = Studio`, Writer sửa thiết lập Series thì nhận `403` (`canEditBasics = false`).
- Writer có cả hai loại Series thì `/writer` liệt kê cả hai, vì `memberLanding.ts:19` đã chuyển mọi Writer về `/writer`.

Artist hoặc Letterer vẫn bấm *Viết riêng* được, đúng như V3 §3 dòng 129. Khi đó họ vào không gian riêng với vai Writer, nên không có "màn soạn kịch bản của Artist". Ở màn chọn mục đích, nút *Viết truyện* chỉ hiện cho người chọn mục đích viết, nên không làm rối Artist và Letterer.

Việc cần làm:

- **BE:** không bắt buộc đổi gì. Tuỳ chọn: thêm `hasPersonalWorkspace` vào landing-context để FE khỏi gọi thêm một request.
- **DB:** không cần, **không có migration**.
- **FE:**
  - Thêm nút *Bắt đầu viết truyện* ở `SiteHeader` và Hồ sơ của khu Độc giả, gọi `createPersonalWorkspace`.
  - Thêm handler `onReaderStartedWriting` trong `App.tsx`, cạnh `onReaderJoinedStudio`. Handler gọi `readerAccount.markStudioMember()` rồi chuyển sang `/writer`.
  - Thêm màn chọn mục đích sau đăng ký, nằm trong `RegisterPage` hoặc là route `/catalog/welcome` không có id.
  - Trang `/catalog/pricing` thêm một dòng: "Chỉ viết kịch bản thì miễn phí".
  - Khi chưa có lời mời, khu Độc giả nói rõ "Studio sẽ mời bạn qua email này". Lời mời đã hiện sẵn.
  - Thêm i18n vi và en.
- **Công:** khoảng 0,5 đến 1 ngày FE.
- **Rủi ro demo:** thấp. Chỉ thêm lối vào và không đụng quyền BE. Điểm cần cẩn thận: gọi `markStudioMember()` trước khi chuyển trang, nếu không `ReaderGate` sẽ đá người dùng về `/catalog`.

### Phương án B: A cộng "nghề" trên hồ sơ tài khoản

Như A, nhưng câu trả lời ở màn chọn mục đích được lưu thành nghề trên hồ sơ (`User.PreferredCraft`, nullable, nhận một trong Writer, Artist, Letterer, Editor). **Nghề không cấp quyền gì**: quyền vẫn chỉ tính theo `WorkspaceRole`. Nghề dùng để:

- chọn trang đầu cho cả những lần đăng nhập sau, không chỉ ngay sau đăng ký;
- điền sẵn vai khi Producer mời theo email, và hiện nghề ở hồ sơ thành viên;
- Artist và Letterer thấy khu "Chờ lời mời" riêng thay cho trang chủ đọc truyện.

Sơ đồ như A. Khác ở chỗ sau đăng nhập, landing đọc thêm `PreferredCraft`.

Việc cần làm:

- **BE:** thêm cột vào `User` kèm lệnh sửa hồ sơ, trả cột này trong `UserDto` và landing-context.
- **DB:** **1 migration** (cột nullable, không phải chuyển dữ liệu).
- **FE:** như A, cộng thêm ô Nghề ở Hồ sơ và gợi ý vai trong hộp mời.
- **Công:** khoảng 1,5 đến 2 ngày.
- **Rủi ro:**
  - Trung bình. Thêm migration ngay trước demo, và máy deploy phải chạy migration.
  - Dễ bị hiểu nhầm là "vai tài khoản", đi ngược tinh thần D11 ("không thêm `SystemRole` mới").
  - Lợi ích chính (gợi ý vai khi mời) không có trong luồng demo.

### Phương án C: không gian riêng cho mọi nghề (portfolio)

Artist và Letterer cũng có không gian riêng: tải tranh mẫu, làm thử chữ, tạo hồ sơ để Studio tìm.

```mermaid
flowchart LR
  R[Đăng ký] --> K{Nghề}
  K -->|Writer| W[Không gian riêng chữ]
  K -->|Artist| A[Không gian riêng ảnh: portfolio]
  K -->|Letterer| L[Không gian riêng: mẫu chữ trên trang]
  A & L --> D[Danh bạ người làm tự do]
  D -->|Producer mời| S[Studio]
```

- **Đi ngược luật đã chốt:** COL-01 cấm tải ảnh ở không gian riêng. Ngoài ra còn đụng khoá R2, hạn mức và tiền lưu trữ theo `WorkspaceId`, cùng Q67 (chỉ *Viết riêng* là miễn phí).
- **Việc cần làm:**
  - BE: kho ảnh cá nhân, hạn mức, danh bạ, tìm kiếm.
  - DB: nhiều migration.
  - FE: thêm 3 đến 4 màn.
- **Công:** từ 1 tuần trở lên.
- **Rủi ro demo:** cao. Không khuyên dùng trong đợt này. Nếu cần thì ghi vào §15.4 "Chưa làm".

## 5. Đối chiếu bản thiết kế "Intent-First Routing" (bản dán vào ngày 2026-12-26)

Kiên đã đưa prompt cho một AI khác và dán lại bản thiết kế nhận được. Bản đó gồm 3 không gian `/catalog`, `/write`, `/studio/:id`; màn chọn khởi đầu; bộ định tuyến 7 tầng; chặn Artist và Letterer ở 2 tầng; lời mời 2 chiều; và đặc tả 7 màn của Writer. Dưới đây là đối chiếu từng điểm với code `trungkien` và spec V3.

Ký hiệu:
- **Giữ:** khớp với code hoặc spec, hoặc nên làm.
- **Sửa:** ý đúng nhưng làm theo cách đã có.
- **Bỏ:** trái luật đã chốt.
- **Sau:** việc mới, không làm trước demo.

### 5.1. Điều hướng và đăng ký

| # | Bản dán vào nói | Code và spec hiện có | Kết luận |
|---|---|---|---|
| T1 | Không thêm vai. Vai nghề chỉ nằm ở `WorkspaceMember` | Đúng như vậy: `SystemRole` chỉ có `User` và `Admin` | **Giữ** |
| T2 | Màn chọn khởi đầu có 3 lựa chọn: Viết truyện ngay, Đọc truyện, Mở Studio. Không có "Tôi là Artist, Letterer", chỉ có dòng nhỏ "Có lời mời?" | Chưa có. Bản 40 cũ (FE-3) đề xuất 4 lựa chọn | **Giữ**, và **sửa FE-3** thành 3 lựa chọn. Lý do: Artist và Letterer luôn vào qua lời mời nên không cần nút riêng. Dòng nhỏ dẫn tới Thông báo, vì lời mời đã hiện ở đó (`ReaderNotificationsView.tsx:28`) |
| T3 | Đổi URL thành `/write`, `/studio/:studioId` | Code đang dùng `/writer` và `/workspaces/:workspaceId` ở khoảng 160 chỗ trong `src`, kèm test và link trong thông báo | **Sửa:** giữ URL, chỉ đổi chữ trên giao diện thành "Bàn viết" và "Studio". Đổi URL làm vỡ link cũ và test, mà không giải quyết lỗi nào. Hai phiên khác (`writer-ui-fix`, phiên gộp FE) đang sửa đúng các route này |
| T4 | Cột `onboarding_completed_at` để biết đã qua màn chọn khởi đầu chưa | Chưa có cột này | **Bỏ** cột. Chỉ hiện màn chọn khởi đầu ngay sau khi đăng ký thành công (`RegisterPage.tsx:137`), nên tự nhiên chỉ một lần. Đăng nhập lại mà chưa có workspace thì vào `/catalog`, có sẵn nút *Viết truyện*. Không cần migration |
| T5 | Có lời mời đang chờ thì mở màn nhận lời mời **toàn màn hình**, chặn các việc khác | Lời mời hiện ở chuông và Thông báo trong khu Độc giả. Nhận lời thì sang `/catalog/welcome/:id` (`App.tsx:1025`) | **Sửa:** không chặn toàn màn hình, vì người có lời mời vẫn có thể muốn viết riêng. Thay bằng **dải báo ở đầu `/catalog`** và ở màn chọn khởi đầu |
| T6 | Đăng ký qua link mời thì tự nhận lời mời luôn | Producer mời một email chưa có tài khoản thì BE tạo tài khoản không mật khẩu và gửi OTP để đặt mật khẩu (`AddWorkspaceMemberCommand.cs:16-19`). Thành viên ở trạng thái `Pending`, phải bấm nhận | **Sau.** Luồng hiện tại vẫn đi được: đặt mật khẩu, đăng nhập, thấy lời mời, nhận. Tự nhận lời phải đổi BE và luật "tự chấp nhận" (`AddWorkspaceMemberCommand.cs:110`) |
| T7 | Bảng định tuyến 7 tầng | Đã có landing-context (`GetLandingContextQuery.cs:61-73`) và `memberLanding.ts:18-22`: Admin, Writer vào `/writer`, có 1 Studio, nhiều Studio | **Giữ** cách hiện có. Chỉ thêm tầng "có lời mời chờ" ở dạng dải báo (T5). Tầng "về không gian vừa dùng gần nhất" thì **Sau** |
| T8 | Thanh chuyển ngữ cảnh ở đỉnh: Đọc truyện, Bàn viết, Studio | `StudioSwitcher.tsx:70` đã có và đang bỏ không gian riêng ra khỏi danh sách. `SiteHeader` của khu Độc giả chưa có lối sang Bàn viết | **Sửa:** không làm khung mới. Thêm mục *Bàn viết* vào `SiteHeader` và một lối vào `StudioSwitcher` (hoặc menu tài khoản). Khung app vừa được phiên `luc-2-shell` sửa, không dựng lại |

### 5.2. Quyền

| # | Bản dán vào nói | Code và spec hiện có | Kết luận |
|---|---|---|---|
| T9 | Artist, Letterer ở Studio chỉ đọc kịch bản. Endpoint ghi kịch bản, cốt truyện, Bible chữ trả 403 | Đúng với BR-07, Q33 và V3 §3: cốt truyện chỉ Producer, Writer, Editor sửa; Artist, Letterer chỉ góp ý | **Giữ**, đã có. Không phải làm thêm |
| T10 | **Chặn ở tầng tài khoản:** người đang là Artist hoặc Letterer ở một Studio và chưa từng là Writer thì bị ẩn *Viết truyện*, và `POST personal` trả 403 | Spec V3 §3 dòng 129 cho mọi vai tạo không gian riêng. BE chỉ chặn Admin (`CreatePersonalWorkspaceCommand.cs:25`) | **Bỏ**, có 3 lý do. (1) Trái spec đã chốt. (2) Vô lý: một tài khoản mới đăng ký thì viết được, nhưng cũng người đó sau khi nhận lời mời làm Artist lại mất quyền viết. (3) Đây là suy ra "vai tài khoản" từ vai trong workspace, đúng thứ D11 tránh. Chỉ nên **ẩn bớt**: Artist, Letterer không thấy dải gợi ý viết ở Bàn việc, nhưng mục *Bàn viết* trong menu vẫn còn. Đây là câu hỏi Q3 cho Kiên |
| T11 | Không gian riêng không tính dung lượng. Chỉ giữ 2 ràng buộc: tối đa 1 không gian riêng, và giới hạn độ dài khi lưu | `CreateSeriesCommand.cs:55-74` không kiểm hạn mức khi tạo Series. Không gian riêng không tải được ảnh (COL-01) | **Giữ**, đã đúng. Không phải làm |
| T12 | Writer ở Series `CoProduced` sửa được tên, mô tả, bìa. Ở Series do Studio tạo thì 403 | Đã có: COL-16, cờ `canEditBasics` | **Giữ**, đã có |

### 5.3. Hợp tác

| # | Bản dán vào nói | Code và spec hiện có | Kết luận |
|---|---|---|---|
| T13 | Sau khi hợp tác, **khoá bản gốc** ở Bàn viết thành chỉ đọc kèm nút "Mở trong Studio" | Bản gốc không đổi và vẫn của Writer (COL-03, COL-10). Writer viết chương mới ở bản gốc rồi *Gửi sang Studio* (COL-12, COL-18, endpoint `send-to-studio`) | **Bỏ.** Khoá bản gốc làm hỏng *Gửi sang Studio* cho chương viết sau. Chỉ thêm nhãn "Đã hợp tác với <Studio>" trên thẻ Series, và đánh dấu từng chương đã ở Studio hay chưa (COL-18 đã yêu cầu) |
| T14 | Chấp nhận thì sao chép **các chương đã chọn** | Theo COL-12, chấp nhận thì nhập **mọi chương đã có kịch bản lưu**. Chương mẫu chỉ để Producer đọc thử | **Bỏ**, giữ COL-12 |
| T15 | Mỗi cặp (Series gốc, Studio) chỉ có 1 đề nghị `Pending`. Trạng thái gồm `Accepted` và `Rejected` | COL-06: một nguyên tác chỉ có tối đa 1 đề nghị `Pending` **hoặc** `Active` với mọi Studio. Code dùng `Pending`, `Active`, `Declined`, `Withdrawn` | **Bỏ**, giữ COL-06 và tên trạng thái hiện có |
| T16 | Tìm Studio đích theo tên hoặc mã | Hiện nhập email Producer. Một email ứng với nhiều Studio thì trả danh sách để chọn (`p1-col-contract`) | **Sửa:** giữ cách nhập email. Tìm theo tên sẽ lộ danh sách Studio cho mọi người dùng |
| T17 | Producer gửi lời mời ngược chiều, với 2 mục đích: "viết cho Series Studio" hoặc "mang truyện cá nhân vào hợp tác" | Mục đích (1) **đã có**: Producer mời email với vai Writer rồi thêm vào ê-kíp Series (mô hình b). Mục đích (2) chưa có | **Sau** cho mục đích (2). Trước demo: Producer muốn có truyện của Writer thì bảo Writer gửi đề nghị. Như vậy Producer không cần xem được Bàn viết của Writer |
| T18 | Producer "nhắn trao đổi" ngay trong đề nghị | Chưa có kênh nhắn tin. Theo COL-02, Producer chỉ đọc, không góp ý | **Sau** |
| T19 | Hộp thư Hợp tác `/collaborations` có 2 tab: Lời mời nhận được, Đề nghị đã gửi | Đã có `GET /series-collaborations/mine` (đề nghị của Writer) và hộp đề nghị ở phía Studio. Lời mời Studio nằm ở Thông báo | **Sửa:** không thêm route. Đề nghị đã gửi hiện trên thẻ Series ở `/writer`. Lời mời vẫn ở Thông báo |

### 5.4. Các màn của Writer

| # | Bản dán vào nói | Code và spec hiện có | Kết luận |
|---|---|---|---|
| T20 | Một khung Series dùng chung cho cá nhân và Studio, bật tắt từng khối theo ngữ cảnh. Ở không gian riêng thì ẩn Kho kịch bản, Ê-kíp, Gate 1, vùng ảnh | Đúng với V3 §15.1 bước 2. `WriterPersonalSeriesView`, `SeriesHeader` đã rẽ nhánh theo `isPersonalWorkspace` | **Giữ.** Phần này là việc của phiên `writer-ui-fix`. Plan 40 không lặp lại |
| T21 | Hộp tạo Series: bắt buộc tên; thể loại và định dạng tuỳ chọn | COL-19: hộp hỏi tên và tóm tắt; thể loại để trống; định dạng dùng mặc định, Producer đặt sau | **Giữ COL-19** |
| T22 | Không gian riêng không có nút *Gửi duyệt* | Spec ẩn Gate 1 ở không gian riêng. Chưa kiểm FE có ẩn *Gửi duyệt* không (`useScriptHeader.ts:62`) | **Kiểm** ở bước P2-4 |
| T23 | Số mục mỗi trang cụ thể (12 thẻ, 20 chương…) | Mỗi màn đang có cách phân trang riêng | Không đưa vào plan này. Đó là việc của plan UI (33) |

**Tóm lại:** ý chính của bản dán vào trùng với phương án A: vai theo workspace; Writer vào Bàn viết bằng một cú bấm; Artist và Letterer vào qua lời mời. Lấy thêm từ bản đó 3 ý: **màn chọn khởi đầu có 3 lựa chọn**, **dải báo khi có lời mời**, và **lối *Bàn viết* trên thanh đầu trang**. Bỏ 4 điểm trái luật đã chốt: T10, T13, T14, T15. Hoãn những gì phải thêm cột DB, thêm route mới hoặc làm luồng mới: T4, T6, T17, T18.

## 6. Khuyên dùng: phương án A mở rộng (A+)

A+ là phương án A cộng 3 ý lấy từ §5. Không đổi vai, không có migration, không đổi URL, BE không bắt buộc đổi.

```mermaid
flowchart TD
  R[Đăng ký 4 trường, xác minh email] --> I{Có lời mời đang chờ?}
  I -->|Có| B[Màn chọn khởi đầu<br/>kèm dải báo: Studio X mời bạn làm vai Y]
  I -->|Không| S[Màn chọn khởi đầu<br/>3 lựa chọn + dòng nhỏ: Được Studio mời?]
  B -->|Xem lời mời| N[/catalog/notifications/]
  N -->|Nhận| WC[/catalog/welcome/:id/] --> ST[Studio: Bàn việc theo vai]
  S & B -->|Viết truyện ngay, miễn phí| P[POST /api/workspaces/personal<br/>409 thì mở không gian đã có]
  P --> W[/writer: hộp tạo Series đầu tiên/]
  W --> SC[Soạn kịch bản]
  SC -->|khi sẵn sàng| CO[Đề nghị hợp tác: email Producer, chương mẫu, tick điều khoản]
  CO -->|Producer chấp nhận| CP[Series CoProduced ở Studio<br/>bản gốc vẫn sửa, chương mới Gửi sang Studio]
  S & B -->|Đọc truyện| C[/catalog: thanh đầu trang có Bàn viết, Mở Studio/]
  C -->|Bàn viết| P
  S & B -->|Mở Studio| PR[/catalog/pricing/] --> PS[/workspaces?create=1: Producer/]
  PS -->|mời Writer vào Series của Studio| WB[Writer viết, không sửa thiết lập Series]
  PS -->|mời Artist, Letterer| N
```

Mỗi vai sau khi đăng ký:

| Vai | Màn đầu | Việc đầu tiên | Không gian riêng | Màn soạn kịch bản |
|---|---|---|---|---|
| Writer | Màn chọn khởi đầu, rồi `/writer` | Tạo Series, viết chương 1 | Có, vai Writer, miễn phí, không tính dung lượng | Có |
| Artist | Màn chọn khởi đầu có dải báo lời mời, hoặc `/catalog` nếu chưa có lời mời | Nhận lời mời, rồi vào bàn vẽ của chương được giao | Không cần. Nếu tự bấm *Bàn viết* thì vào với vai Writer | Không. Chỉ đọc kịch bản của chương được giao |
| Letterer | Như Artist | Nhận lời mời, rồi vào bàn chữ | Như Artist | Không |
| Producer | Màn chọn khởi đầu, rồi `/catalog/pricing` | Mua gói, tạo Studio, tạo Series, mời ê-kíp | Không cần | Không (Q33) |

## 7. Kế hoạch thực hiện

Kế hoạch này chưa tạo task Backlog. Phiên này chỉ đọc code và viết đề xuất. Khi Kiên chốt thì tạo task bằng Backlog MCP, chạy với cwd là `panelforge-hub`.

### Giai đoạn 0: chốt và cập nhật spec (hub, khoảng 1 giờ)

| # | Việc | File |
|---|---|---|
| P0-1 | Kiên trả lời 5 câu hỏi ở §8 | Plan này |
| P0-2 | V3 §15.1 bước 1: *Viết riêng* có cả ở màn chọn khởi đầu và khu Độc giả. Thêm luật mới **COL-20**: "Màn chọn khởi đầu chỉ điều hướng, không lưu nghề; không chặn *Viết riêng* theo vai" | `docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md` |
| P0-3 | V3 §3 dòng 129: ghi thêm "người tạo vào với vai Writer". Ghi rõ Artist, Letterer không có màn soạn kịch bản (lệch L3) | Như trên |
| P0-4 | Sửa định nghĩa Độc giả trong D11: người có không gian riêng không còn là Độc giả (lệch L2) | `docs/V2.6/…` hoặc ghi chú ở V3 §2 |
| P0-5 | Thêm vào V3 §15.4 "Chưa làm": T6, T17, T18, portfolio | V3 §15.4 |

### Giai đoạn 1: mở lối viết (FE, khoảng 0,5 ngày). Lỗi demo, làm trước

| # | Việc | File chính | Xong khi |
|---|---|---|---|
| P1-1 | Viết hàm `startWriting()`: gọi `workspaceService.createPersonalWorkspace()`; gặp `409` thì lấy không gian đã có; gọi `readerAccount.markStudioMember()`; chuyển sang `/writer`. Truyền hàm qua `routes.tsx` giống `onReaderJoinedStudio` | `App.tsx:1025`, `app/routes.tsx` | Độc giả bấm thì vào `/writer`, `ReaderGate` không đá về |
| P1-2 | Thêm mục *Bàn viết* vào thanh đầu trang khu Độc giả. Chưa có không gian riêng thì gọi P1-1, có rồi thì mở `/writer` | `roles/reader/layout/SiteHeader.tsx` | Thấy ở mọi trang `/catalog` khi đã đăng nhập |
| P1-3 | Trang Gói thêm câu "Chỉ viết kịch bản thì miễn phí" kèm nút *Bàn viết* (lệch L5) | Trang `/catalog/pricing` | Có |
| P1-4 | i18n vi và en | `locales/{vi,en}/reader.json` | `i18n:check` qua |
| P1-5 | Test: Độc giả bấm *Bàn viết* thì vào `/writer`; gặp `409` thì vào không gian cũ | Test cạnh `routes.contributor.test.tsx` | Test mới qua, chạy riêng file |

### Giai đoạn 2: màn chọn khởi đầu và dải báo lời mời (FE, khoảng 0,5 đến 1 ngày)

| # | Việc | File chính | Xong khi |
|---|---|---|---|
| P2-1 | Route `/start` (hoặc `/catalog/start`), có 3 lựa chọn: *Viết truyện ngay*, *Đọc truyện*, *Mở Studio*, và dòng nhỏ "Được Studio mời? Xem lời mời". Dùng primitive ở `shared/ui`, theo DESIGN_RULES: nền trắng, không thẻ, một nút cam | Route mới, view mới ở `roles/guest/views/` | Có màn |
| P2-2 | Sau khi đăng ký thành công, landing là `PublicCatalog` thì vào `/start` thay cho `/catalog`. Đăng nhập lại thì giữ như cũ | `RegisterPage.tsx:137-149` | Chỉ đi qua màn này một lần |
| P2-3 | Dải báo "Studio X mời bạn làm vai Y" ở `/start` và đầu `/catalog`, đọc từ `getPendingInvitations` | `/start`, `ReaderLayout` | Có lời mời thì thấy ngay, không phải mở chuông |
| P2-4 | Kiểm T22: trình soạn ở không gian riêng không hiện *Gửi duyệt*. Nếu đang hiện thì **báo phiên `writer-ui-fix`**, không tự sửa | `useScriptHeader.ts:62` | Có kết luận |
| P2-5 | Mục *Bàn viết* trong `StudioSwitcher` hoặc menu tài khoản, để người đang ở Studio đi sang Bàn viết | `shared/components/StudioSwitcher.tsx:70` | Mọi Writer có không gian riêng đều đi qua lại được |
| P2-6 | i18n và test cho `/start` | `locales`, test mới | Qua |
| P2-7 | Sửa E2E `13-col-flow…`: bắt đầu từ đăng ký và đi qua giao diện, không tạo không gian riêng bằng API | `panelforge-fe/e2e/specs/13-col-flow2-collab.spec.ts` | E2E chạy qua trên DB local |

### Giai đoạn 3: sau demo (tuỳ chọn)

| # | Việc | Repo | Migration |
|---|---|---|---|
| P3-1 | Tự nhận lời mời khi đặt mật khẩu qua link mời (T6) | BE, FE | Không |
| P3-2 | Lời mời ngược chiều: Producer mời Writer mang truyện vào hợp tác (T17) | BE, FE | Có (thêm loại lời mời) |
| P3-3 | Nhắn trao đổi trong đề nghị (T18) | BE, FE | Có |
| P3-4 | Nghề trên hồ sơ (phương án B) để gợi ý vai khi mời | BE, FE | Có |
| P3-5 | Nhớ không gian dùng gần nhất để vào lại đúng chỗ (T7) | FE (lưu trên máy) | Không |

### Phối hợp giữa các phiên

- **Thứ tự:** Giai đoạn 1 đi trước Giai đoạn 2. Cả hai chỉ sửa FE, nằm trên `trungkien`.
- **Phiên `writer-ui-fix`** đang sửa màn Writer trên worktree riêng. Giai đoạn 1 và 2 tránh `roles/writer/`, chỉ sửa ở khu Độc giả, `App.tsx`, `routes.tsx`, `StudioSwitcher`. Điểm có thể chạm nhau là `routes.tsx`: nên chờ phiên gộp FE xong rồi mới làm.
- **Kiểm tra:** chỉ chạy typecheck, `i18n:check` và test của file mới, không chạy toàn bộ FE (AGENTS §3.6).
- **Rủi ro demo:** thấp. BE không đổi, không có migration, máy deploy chỉ cần build FE.

## 8. Câu hỏi cần Kiên chốt

**Đã chốt 2026-12-26:** Kiên chốt cả 5 câu theo đề xuất. Spec V3 ghi ở COL-Q4 (§2), COL-20 (§15.2), §3, §9, §15.1, §15.4.

1. **Có chốt A+ (§6) và bỏ các điểm T10, T13, T14, T15 của bản dán vào không?** Đề xuất: có.
2. **Màn chọn khởi đầu có 3 lựa chọn (bỏ "Tôi là họa sĩ, letterer") đúng không?** Đề xuất: đúng.
3. **Artist và Letterer có bị chặn *Viết riêng* không (T10)?** Đề xuất: không chặn, giữ V3 §3. Chỉ không hiện dải gợi ý viết ở Bàn việc của họ.
4. **Có giữ URL `/writer`, `/workspaces/:id` và chỉ đổi chữ hiển thị thành "Bàn viết", "Studio" không (T3)?** Đề xuất: có.
5. **Lời mời ngược chiều (Producer mời Writer mang truyện vào hợp tác) có cần trước demo không (T17)?** Đề xuất: không. Ghi vào §15.4 "Chưa làm".
