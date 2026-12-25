# Rà badge / pill

> **Đã lưu trữ 2026-12-25.** Thay bởi `DESIGN_RULES.md` và luật số chữ §9.10.

> Ngày: 2026-12-22 · Repo: `panelforge-fe` · Nhánh: `feature/feedback-ui` (cùng nhánh với [FEEDBACK_UI_AUDIT.md](FEEDBACK_UI_AUDIT.md))
> Trạng thái: **chờ Kiên duyệt §1–§3** trước khi sửa code.
> Nguồn: bài Kiên gửi về thay pill bằng kicker, chấm + chữ, metadata nối " · ", typography; `DESIGN_RULES.md` §4.11 (plan 23 BDG).

## 1. Quy tắc

Một pill phải có lý do tồn tại. Chỉ giữ pill khi nó là một trong ba thứ:

| Giữ (K) | Ví dụ |
|---|---|
| **K1** Trạng thái cần người xem hành động | "Chờ duyệt", "Cần sửa", "Quá hạn" |
| **K2** Số đếm cần chú ý | `CountChip` số việc chờ, số góp ý mở |
| **K3** Nhãn lọc / phân loại người dùng bấm hoặc quét | thẻ thể loại, ngôn ngữ bản dịch |

Còn lại đổi sang dạng nhẹ hơn:

| Đổi (R) | Thành | Ví dụ |
|---|---|---|
| **R1** Trạng thái chỉ để biết | chấm 6px + chữ, không viền, không nền | "Đã duyệt", "Đang vẽ" |
| **R2** Thông tin phụ | chữ `text-xs` xám, nối bằng " · " | "Chương 3 · 12 trang · 2 ngày trước" |
| **R3** Lặp lại điều đã thấy | bỏ | nhãn vai ngay cạnh tên vai |
| **R4** Tiêu đề nhóm / nhãn "Mới nhất" | kicker chữ thường `text-xs font-medium` | "Mới nhất", "Bản nháp" |
| **R5** Đánh dấu AI, khoá, chỉ xem | icon Lucide 14px + chữ, cùng màu ngữ nghĩa | `Sparkles` + "Dựa trên AI", `Lock` + "Kịch bản đã khoá" |

`appearance='solid'` chỉ dùng trên ảnh / thumbnail / canvas (cần tương phản trên nền ảnh), không dùng để báo "đang chọn" hay "khẩn".

## 2. Primitive (mở rộng, giữ API cũ)

- **B-P1** `Badge` thêm `appearance='plain'`: chấm + chữ, không viền, không nền (bật `dot` mặc định). Phục vụ R1; ba chỗ đang truyền `dot` mà vẫn ra pill (ChapterPhaseTabs:121/140, LetteringPropertyPanel:191, BibleEntityDetailModal:2119) đổi sang plain.
- R2, R4, R5 không cần primitive mới: là `<span>` chữ thường / icon + chữ.
- `tone='ai'` chỉ cho tính năng AI thật; StudioGovernanceBar:302 ("Chưa cấp quota") và ContributorStudioOverview:304 đổi tone.
- Pill tự dựng (TaskGridWorkCards:479/810, ChapterReviewsModal:182, PreviewLinksModal:628, SeriesCompactList:237/479, ChapterProvenanceModal:1503, PageHistoryPanel:202) đổi sang `StatusBadge` hoặc theo R.
- Đếm trung tính đang là `CountChip` (CommentPanelContent:431 bộ đếm ký tự, ChapterCardList:181, ChapterReviewView:1673) đổi thành chữ thường; MyWorkParts:148 và ScriptPoolView:121 đổi `Badge` → `CountChip`.
- Câu dài trong pill (ScriptEditorToolbar:120, các badge `wrap` ở admin) đổi thành icon + dòng chữ.

## 3. Tổng hợp

| Loại | Số |
|---|---|
| K1 giữ, trạng thái cần hành động | 113 |
| K2 giữ, số đếm cần chú ý | 39 |
| K3 giữ, nhãn phân loại | 29 |
| R1 → chấm + chữ | 64 |
| R2 → metadata " · " | 58 |
| R3 → bỏ | 8 |
| R4 → kicker | 14 |
| R5 → icon + chữ | 34 |
| DEV (gallery) | 7 |

181 giữ, 178 đổi. Không đụng file Writer (`src/roles/writer/`) và modal tạo series cá nhân vì phiên khác đang sửa; các dòng đó để sau.

Nhiều R nhất: BibleEntityDetailModal 14, ChapterReviewView 6, AiVersionGraphModal 6, ProducerSharedHeader 5, AdminUserDetailView 4, ChapterProvenanceModal 4, ScriptCommentCard 4.

## 4. Bảng đầy đủ

Paths are relative to `src`. Component abbreviations: B = `Badge`, SB = `StatusBadge`, CC = `CountChip`, span/div = hand-rolled pill.

| file:line | comp | text / key (vi) | screen | cat | reason |
|---|---|---|---|---|---|
| app/AppShell.tsx:765 | CC | nav count | shell nav | K2 | nav attention count |
| app/dev/UiGalleryView.tsx:314 | B dot | {tone} | dev gallery | DEV | primitive demo |
| app/dev/UiGalleryView.tsx:317 | B solid md | {tone} | dev gallery | DEV | primitive demo |
| app/dev/UiGalleryView.tsx:323 | SB | stageTask done | dev gallery | DEV | primitive demo |
| app/dev/UiGalleryView.tsx:324 | SB | Unknown | dev gallery | DEV | primitive demo |
| app/dev/UiGalleryView.tsx:325 | CC | 12 | dev gallery | DEV | primitive demo |
| app/dev/UiGalleryView.tsx:392 | CC | 2 | dev gallery | DEV | primitive demo |
| app/dev/UiGalleryView.tsx:446 | CC | 3 | dev gallery | DEV | primitive demo |
| app/FocusResubmitControl.tsx:42 | B warning+Lock | Editor đang duyệt | focus header | R5 | lock icon + text beside disabled resubmit |
| app/FocusWorkspaceLayout.tsx:341 | div pill | stage stepper strip | focus header | R4 | stepper wrapped in pill |
| app/FocusWorkspaceLayout.tsx:869 | CC | nav count | focus nav | K2 | nav attention count |
| app/FocusWorkspaceLayout.tsx:872 | CC | badge.count | focus nav | K2 | nav attention count |
| roles/admin/views/AdminAuditLogView.tsx:467 | B md | action label | admin audit table | K3 | action type scanned in log |
| roles/admin/views/AdminSalesView.tsx:427 | B md neutral | sales.type.* | admin sales table | R2 | tx type is metadata |
| roles/admin/views/AdminSalesView.tsx:437 | B md | txStatus.* | admin sales table | K1 | tx status column |
| roles/admin/views/AdminSalesView.tsx:648 | B md | Khớp/Lệch/Không lấy được SePay | admin reconcile table | K1 | mismatch needs action (Khớp → drop) |
| roles/admin/views/components/AdminUserTable.tsx:122 | B md danger | Đang khoá | admin users table | K1 | account state in list |
| roles/admin/views/components/AdminUserTable.tsx:126 | B md warning | Chưa xác minh | admin users table | K1 | account state in list |
| roles/admin/views/components/StudioPlansCard.tsx:199 | B md brand+Star | Gói nổi bật | admin plans card | R5 | star icon + text |
| roles/admin/views/components/StudioPlansCard.tsx:205 | B md neutral | Đã ẩn | admin plans card | R1 | visibility state |
| roles/admin/views/modules/ai-config/AiProvidersPanel.tsx:306 | B md warning | {providerType} | admin AI providers | R2 | type metadata (warning tone wrong) |
| roles/admin/views/modules/ai-config/AiProvidersPanel.tsx:351 | B md danger | Lỗi giải mã khoá | admin AI providers | K1 | error needs action |
| roles/admin/views/modules/ai-config/AiRoutesPanel.tsx:144 | B md warning | Chưa đặt | admin AI routes | K1 | route needs config |
| roles/admin/views/modules/ai-config/AiRoutesPanel.tsx:147 | B md danger | Đang tắt | admin AI routes | R1 | off state |
| roles/admin/views/modules/ai-config/AiUsageReportsPanel.tsx:397 | B md | usage status | admin AI usage table | K1 | status column |
| roles/admin/views/modules/details/AdminStudioDetailView.tsx:225 | B md warning | memberStatus.* | admin studio detail | R1 | pending membership |
| roles/admin/views/modules/details/AdminStudioDetailView.tsx:230 | B md danger | Đã khoá | admin studio detail members | K1 | locked member in list |
| roles/admin/views/modules/details/AdminUserDetailView.tsx:213 | B md danger | Đã khoá | admin user detail header | R1 | header state |
| roles/admin/views/modules/details/AdminUserDetailView.tsx:218 | B md warning | Chưa nhận lời mời | admin user detail header | R1 | header state |
| roles/admin/views/modules/details/AdminUserDetailView.tsx:223 | B md warning | Chưa xác thực | admin user detail header | R1 | header state |
| roles/admin/views/modules/details/AdminUserDetailView.tsx:312 | B md warning | memberStatus.* | admin user detail studios | R1 | membership state |
| roles/admin/views/modules/details/SystemHealthView.tsx:75 | B md+icon | Ổn định/Suy giảm/Không hoạt động | admin health | R1 | service health |
| roles/admin/views/modules/details/SystemHealthView.tsx:254 | B md+icon | {count} stuck/failed jobs | admin health | K2 | count needing attention |
| roles/admin/views/modules/EmailDeliveryLogCard.tsx:116 | B md | {count} thư lỗi trong 24 giờ | admin email logs | K2 | failure count (0 → drop) |
| roles/admin/views/modules/EmailDeliveryLogCard.tsx:267 | B md | Đã gửi/Lỗi | admin email log rows | K1 | row status |
| roles/admin/views/modules/EmailSettingsHistoryCard.tsx:75 | B md success | Đang dùng | admin email history | R3 | steady "current" marker |
| roles/admin/views/modules/EmailSettingsView.tsx:159 | B md | Đang dùng cấu hình này/Chưa cấu hình trong app | admin email settings | R1 | config state |
| roles/admin/views/modules/EmailTemplatesCard.tsx:226 | B md brand | Đã tuỳ chỉnh | admin email templates | R2 | metadata |
| roles/admin/views/modules/resources/ResourceMeters.tsx:77 | B md danger | Exhausted | admin resources | K1 | quota exhausted |
| roles/admin/views/modules/resources/ResourceMeters.tsx:84 | B md warning | NearLimit | admin resources | K1 | near limit |
| roles/admin/views/modules/resources/ResourceMeters.tsx:90 | B md success | Healthy | admin resources | R3 | normal state |
| roles/admin/views/modules/StorageReconcileCard.tsx:139 | B md success | Đã cập nhật dung lượng | admin storage | R1 | result state |
| roles/admin/views/modules/StorageReconcileCard.tsx:202 | B md danger | {missingFiles} | admin storage table | K2 | missing-file count |
| roles/artist/components/ArtistAiPageDraftCard.tsx:333 | B brand | Vá khung #{panel} | artist AI draft card | R2 | draft kind metadata |
| roles/artist/components/ArtistAiPageDraftCard.tsx:339 | B+icon | aiPage.status.* | artist AI draft card | K1 | draft status |
| roles/artist/components/ArtistAiPageDraftCard.tsx:348 | B neutral | Hàng đợi #{position} | artist AI draft card | R2 | queue metadata |
| roles/artist/components/ArtistAiPageDraftCard.tsx:361 | B warning | Đầu vào đã cũ | artist AI draft card | K1 | stale input |
| roles/artist/components/ArtistAiPageDraftCard.tsx:376 | B warning | Nội dung đã đổi | artist AI draft card | K1 | content changed |
| roles/artist/components/BibleModelSheetStudio.tsx:225 | B neutral | {category} | artist model sheet | R2 | category metadata |
| roles/artist/components/BibleModelSheetStudio.tsx:230 | B info | Biến thể: {variant} | artist model sheet | R2 | variant metadata |
| roles/artist/components/BibleModelSheetStudio.tsx:366 | B success | Đã nộp | artist model sheet | R1 | submitted state |
| roles/artist/components/desk/ArtistBottomPageStrip.tsx:183 | B warning | Lệch thiết kế | artist desk page strip | K1 | deviation on thumb |
| roles/artist/components/desk/ArtistCanvaSidebar.tsx:516 | B success | Đã chốt | artist desk sidebar | R5 | lock icon + text |
| roles/artist/components/desk/ArtistCanvaSidebar.tsx:964 | B brand | {page.stage} | artist desk page list | R2 | stage metadata |
| roles/artist/components/desk/ArtistCanvaSidebar.tsx:976 | B warning | Lệch thiết kế | artist desk page list | K1 | deviation in list |
| roles/artist/components/desk/ArtistCanvaSidebar.tsx:1502 | B success | Khớp {count} khung | artist desk template | R3 | matched = normal |
| roles/artist/components/desk/ArtistVisualConsistencyPanel.tsx:111 | CC | {deviations} | artist consistency | K2 | open deviations |
| roles/artist/components/desk/ArtistVisualConsistencyPanel.tsx:169 | B neutral | Bỏ qua | artist consistency | R1 | skipped state |
| roles/artist/components/desk/ArtistVisualConsistencyPanel.tsx:202 | B | self-check pass/warn | artist consistency | R1 | per-check result |
| roles/artist/components/desk/ArtistVisualConsistencyPanel.tsx:283 | B solid/soft | visualConsistency.status.* | artist consistency list | K1 | deviation status |
| roles/artist/components/desk/SplitPanelStrip.tsx:196 | B danger solid | Cần sửa | artist split strip | K1 | flagged panel |
| roles/artist/components/PanelLayoutControls.tsx:250 | B warning | Bố cục lệch ({count}) | artist layout | K1 | layout issues |
| roles/artist/modals/PageDetailModal.tsx:148 | B danger mono | {overdueText} | artist page modal | R3 | duplicates overdue alert |
| roles/artist/views/ArtistChapterSelectionView.tsx:168 | SB chapter | chapter status | artist chapter list | K1 | status to pick work |
| roles/artist/views/ArtistChapterSelectionView.tsx:255 | B warning | {pending design item} | artist chapter list | R2 | names; join " · " |
| roles/artist/views/ArtistDeskView.tsx:3984 | B danger solid | Sửa khung {panels} | artist desk | K1 | flagged panels |
| roles/artist/views/ArtistDeskView.tsx:4010 | B danger solid | Sửa khung {panels} | artist desk | K1 | flagged panels |
| roles/artist/views/ArtistDeskView.tsx:4362 | B | task status | artist desk task list | K1 | status in list |
| roles/editor/views/artwork-review/ArtworkNotesTab.tsx:86 | B | CR Open/Resolved/Verified | editor artwork notes | K1 | CR status |
| roles/editor/views/artwork-review/ArtworkNotesTab.tsx:103 | B danger | Lệch bước trước | editor artwork notes | R5 | reason marker |
| roles/editor/views/artwork-review/VisualChecksTab.tsx:132 | B | severity | editor visual checks | K1 | severity in list |
| roles/editor/views/artwork-review/VisualChecksTab.tsx:266 | B warning | Ảnh cũ | editor visual checks | R5 | stale marker |
| roles/editor/views/ChapterReviewView.tsx:1570 | B | review status | editor chapter review header | R1 | header state |
| roles/editor/views/ChapterReviewView.tsx:1574 | B warning | Đầu vào đã đổi | editor chapter review header | K1 | stale input |
| roles/editor/views/ChapterReviewView.tsx:1595 | div pill | 1 Editor → 2 … stepper | editor chapter review header | R4 | step numbers in pill |
| roles/editor/views/ChapterReviewView.tsx:1633 | CC | {openCrs} | editor toolbar | K2 | open CRs |
| roles/editor/views/ChapterReviewView.tsx:1673 | CC | {submissions} | editor toolbar | R2 | history count, not attention |
| roles/editor/views/ChapterReviewView.tsx:1729 | B success+icon | Đã duyệt | editor PageHeader | R1 | header state |
| roles/editor/views/ChapterReviewView.tsx:1855 | B danger+Flag | {count} góp ý sửa | editor panel list | K2 | open CRs per panel |
| roles/editor/views/ChapterReviewView.tsx:2268 | CC | open CRs | editor review tab | K2 | open count |
| roles/editor/views/ChapterReviewView.tsx:2300 | CC mono | {findings} | editor review tab | K2 | findings count |
| roles/editor/views/ChapterReviewView.tsx:3061 | B warning | Ảnh cũ | editor deviations | R5 | stale marker |
| roles/editor/views/ChapterReviewView.tsx:3277 | B warning | Ảnh cũ | editor deviations | R5 | stale marker |
| roles/editor/views/production/ChapterReviewTab.tsx:1247 | B neutral | Chưa rõ | editor review tab | R1 | unknown state |
| roles/editor/views/production/ChapterReviewTab.tsx:1251 | B neutral | Phân công cũ | editor review tab | R2 | legacy metadata |
| roles/editor/views/production/ChapterReviewTab.tsx:1268 | B ai | Cờ AI bản cuối | editor review page | R5 | sparkles + text |
| roles/editor/views/production/ChapterReviewTab.tsx:1278 | B warning | AI chưa sửa | editor review page | K1 | needs attention |
| roles/editor/views/production/PageReviewPanel.tsx:795 | B brand | Khung {num} | editor page review | R2 | frame list; join text |
| roles/editor/views/ReviewView.tsx:1043 | B warning | Đầu vào đã đổi | editor review header | K1 | stale input |
| roles/editor/views/ReviewView.tsx:1057 | B ai | Bước có AI | editor review header | R5 | AI marker |
| roles/editor/views/ReviewView.tsx:1067 | B ai | Dựa trên AI {refs} | editor review header | R5 | AI marker |
| roles/editor/views/ReviewView.tsx:1077 | B warning | previously downloaded AI | editor review header | K1 | disclosure warning |
| roles/editor/views/ReviewView.tsx:1089 | B ai | Cờ AI bản cuối | editor review header | R5 | AI marker |
| roles/editor/views/ReviewView.tsx:1099 | B warning | AI chưa sửa | editor review header | K1 | needs attention |
| roles/editor/views/scroll-review/ChapterAiMarksModal.tsx:196 | B ai | AI mark kind | editor AI marks | R5 | sparkles + text |
| roles/editor/views/series/BibleProductionTable.tsx:244 | B neutral | …inherited | editor bible prod table | R2 | inherited prefix text |
| roles/editor/views/series/BibleProductionTable.tsx:262 | B neutral | …inherited | editor bible prod table | R2 | inherited prefix text |
| roles/editor/views/series/BibleProductionTable.tsx:295 | B | Chưa định nghĩa/Chưa phân công | editor bible prod table | K1 | needs assignment |
| roles/editor/views/series/BibleProductionTable.tsx:300 | B success | …locked | editor bible prod table | R5 | lock icon + text |
| roles/editor/views/series/EditorSeriesOverview.tsx:772 | CC | {waiting} | editor series table | K2 | waiting count |
| roles/guest/landing/HeroCarousel.tsx:239 | span+BookOpen | format.* | guest hero | R2 | format metadata |
| roles/guest/landing/HeroCarousel.tsx:244 | span emerald | Đọc thử miễn phí | guest hero | R4 | marketing kicker |
| roles/guest/landing/reader/HeroRails.tsx:128 | B brand solid | Ch.{number} | guest rails cover | R2 | chapter no. metadata (solid on image OK) |
| roles/guest/landing/reader/PreviewCatalogSection.tsx:175 | span+clear | search result "{query}" | guest catalog | K3 | active filter chip |
| roles/guest/landing/reader/SeriesDetailPanel.tsx:176 | B success | Miễn phí | guest chapter list | K3 | price tag |
| roles/guest/landing/reader/SeriesDetailPanel.tsx:189 | B warning | {price}/Chương trả phí | guest chapter list | K3 | price tag |
| roles/letterer/views/LettererChapterSelectionView.tsx:139 | SB | Đã duyệt/Đã phát hành | letterer chapter list | R1 | steady state |
| roles/letterer/views/LettererChapterSelectionView.tsx:149 | SB | Kịch bản đã khoá | letterer chapter list | R1 | steady state |
| roles/letterer/views/LettererChapterSelectionView.tsx:153 | SB | chapter status | letterer chapter list | K1 | status to pick work |
| roles/producer/components/ChapterExportPanel.tsx:129 | B | export job status | producer export list | K1 | job status |
| roles/producer/modals/SeriesMembersModal.tsx:619 | B neutral | {role} | producer member picker | K3 | role in member list |
| roles/producer/modals/SeriesMembersModal.tsx:960 | B neutral | Publisher | producer member modal | R2 | role implied |
| roles/producer/views/chapter-production/ChapterEraTable.tsx:89 | B | era status | producer era table | K1 | table status column |
| roles/producer/views/chapter-production/PostProductionTab.tsx:275 | B solid/soft | Đã bàn giao/… | producer post-prod tab | R1 | state in tab; solid=selected misuse |
| roles/producer/views/chapter-production/PostProductionTab.tsx:306 | B solid/soft | edition state | producer post-prod tab | R1 | state in tab |
| roles/producer/views/chapter-production/PreProductionTab.tsx:74 | B success dot | Đã hoàn tất | producer pre-prod | R1 | done state |
| roles/producer/views/ProducerStudioOverview.tsx:1433 | B danger | {primaryDanger} | producer overview row | K1 | top risk |
| roles/producer/views/series-overview/ChapterPhaseTabs.tsx:121 | B dot | acceptanceState.* | producer phase tabs | R1 | already dot; drop pill |
| roles/producer/views/series-overview/ChapterPhaseTabs.tsx:140 | B dot | Series Bible: còn N | producer phase tabs | R1 | already dot; drop pill |
| roles/producer/views/SeriesRevenueView.tsx:677 | B | edition status | producer revenue table | K1 | table status column |
| roles/producer/views/StudioMembersView.tsx:643 | B warning | invited N days | producer members table | K1 | pending invite |
| roles/producer/views/StudioMembersView.tsx:647 | B warning | Quá tải | producer members table | K1 | overload |
| roles/publisher/components/MultilingualPublishingMatrix.tsx:283 | B dot | chờ phát hành | publisher matrix | K1 | only actionable cell (good) |
| roles/publisher/views/PublisherChapterManageView.tsx:468 | B | language status | publisher chapter manage | R1 | state by language name |
| roles/publisher/views/PublisherChapterManageView.tsx:494 | B | edition status | publisher chapter manage | R1 | state |
| roles/publisher/views/PublisherChapterManageView.tsx:504 | B warning | Chưa đặt giá | publisher chapter manage | K1 | needs pricing |
| roles/publisher/views/PublisherChapterManageView.tsx:806 | B solid+Eye/Lock | preview/paid | publisher page thumbs | R5 | icon on thumb enough |
| roles/publisher/views/PublisherDeskView.tsx:442 | B brand | Chờ duyệt | publisher desk | K1 | pending |
| roles/publisher/views/PublisherRevenueView.tsx:308 | B warning solid | {pendingCount} | publisher revenue table | K2 | pending count |
| roles/publisher/views/PublisherSeriesCatalogView.tsx:319 | B brand | {count} chờ duyệt | publisher catalog | K2 | pending count |
| roles/publisher/views/PublisherSeriesDetailView.tsx:569 | B brand | Chờ Publisher duyệt | publisher chapter list | K1 | pending action |
| roles/reader/components/StudioInvitationList.tsx:54 | span | {roleName} | reader invitations | R2 | role fallback text |
| roles/reader/components/StudioInvitationList.tsx:82 | CC | {invitations} | reader invitations | K2 | pending invites |
| roles/reader/views/ReaderPricingView.tsx:385 | B brand | Phổ biến | reader pricing | R4 | plan kicker |
| roles/reader/views/SeriesDetailView.tsx:190 | B success | Miễn phí | reader chapter list | K3 | price tag |
| roles/reader/views/SeriesDetailView.tsx:197 | B success+Unlock | Đã mở khoá | reader chapter list | R5 | unlock icon enough |
| roles/reader/views/SeriesDetailView.tsx:203 | B warning+Lock | price/locked | reader chapter list | K3 | price tag |
| roles/reader/views/SeriesDetailView.tsx:295 | B | Hoàn thành/Đang ra | reader series header | R2 | series metadata |
| roles/writer/components/script/ChapterCastEntityCard.tsx:166 | B | {sourceLabel} | writer cast card | R2 | source metadata |
| roles/writer/components/script/EraStatusBadge.tsx:22 | B | era status | writer cast card/stage modal | R1 | state |
| roles/writer/components/script/flow/QuickViewCard.tsx:136 | B md | Khung tranh/{category} | writer quick view | R2 | category metadata |
| roles/writer/components/script/flow/QuickViewCard.tsx:147 | B md ai+Lock | canon locked | writer quick view | R5 | lock icon + text |
| roles/writer/components/script/flow/QuickViewCard.tsx:159 | B md warning | Mã tạm | writer quick view | K1 | stub needs definition |
| roles/writer/components/script/flow/QuickViewCard.tsx:187 | B md | {stageName} | writer quick view | R2 | stage metadata |
| roles/writer/components/script/flow/ScreenplayFlowEditor.tsx:1071 | B warning | Chưa lưu phiên bản | writer editor toolbar | R1 | dirty state |
| roles/writer/components/script/flow/ScreenplayFlowEditor.tsx:1117 | CC | {openFindings} | writer editor toolbar | K2 | open findings |
| roles/writer/components/script/versions/ScriptVersionsDrawer.tsx:320 | B brand solid | Đã gửi duyệt | writer versions drawer | R1 | state |
| roles/writer/components/script/versions/ScriptVersionsDrawer.tsx:325 | B neutral | Mới nhất | writer versions drawer | R3 | "latest" steady |
| roles/writer/components/script/versions/ScriptVersionsDrawer.tsx:330 | B info | Nhập từ nguyên tác | writer versions drawer | R2 | source metadata |
| roles/writer/components/script/versions/ScriptVersionsDrawer.tsx:335 | B neutral | Khôi phục từ v{n} | writer versions drawer | R2 | source metadata |
| roles/writer/views/script-editor/PanelLinksColumn.tsx:53 | B ai | beat letter | writer panel links | K3 | beat code |
| roles/writer/views/script-editor/PanelLinksColumn.tsx:103 | B | canon status | writer panel links | R1 | state by entry |
| roles/writer/views/script-editor/ScriptConsistencyDrawer.tsx:50 | CC | {openFindings} | writer consistency | K2 | open count |
| roles/writer/views/script-editor/ScriptConsistencyDrawer.tsx:117 | B | severity | writer consistency list | K1 | severity |
| roles/writer/views/script-editor/ScriptConsistencyDrawer.tsx:171 | B neutral | finding status | writer consistency list | R1 | secondary state |
| roles/writer/views/script-editor/ScriptContextPanel.tsx:158 | B warning | Đã lỗi thời | writer context panel | K1 | stale summary |
| roles/writer/views/script-editor/ScriptContextPanel.tsx:206 | B | fact label | writer context panel | K3 | fact tags |
| roles/writer/views/script-editor/ScriptEditorToolbar.tsx:120 | B warning | Còn N góp ý…; không chặn Gate 1 | writer toolbar | R5 | sentence in pill |
| roles/writer/views/script-editor/ScriptPanelMode.tsx:169 | B neutral | Bản đã gửi v{n} | writer panel mode | R2 | version metadata |
| roles/writer/views/script-editor/ScriptStatusBanners.tsx:47 | B neutral | Kịch bản đã khoá | writer status Alert | R3 | duplicates Alert |
| roles/writer/views/script-editor/ScriptStoryStrip.tsx:206 | B md | thread title | writer story strip | K3 | thread tags |
| roles/writer/views/script-editor/ScriptStoryStrip.tsx:281 | B neutral+Lock | Đã khoá | writer story strip | R5 | lock icon + text |
| shared/components/InputFreshnessBadge.tsx:27 | B warning | Đầu vào đã đổi | shared (many) | K1 | stale input |
| shared/components/PanelFrameOverlay.tsx:247 | B danger solid | Cần sửa | canvas overlay | K1 | flag on image |
| shared/components/WorkspaceCoverPickerDialog.tsx:128 | span | Sẽ quay về ảnh mặc định | cover picker | R4 | caption, not a pill |
| shared/features/account/SessionsDialog.tsx:113 | B success | Phiên hiện tại | account sessions | R3 | current marker → "(phiên này)" |
| shared/features/ai-agents/AiAssistPanel.tsx:1240 | CC | {count} mục | AI assist | R2 | options count metadata |
| shared/features/ai-agents/AiAssistPanel.tsx:1537 | B success | Sẵn sàng duyệt | AI assist progress | R1 | state |
| shared/features/ai-agents/AiVersionGraphModal.tsx:456 | B ai | {tool} | AI graph | R5 | sparkles + text |
| shared/features/ai-agents/AiVersionGraphModal.tsx:462 | B brand | Vào bản cuối | AI graph | R5 | marker |
| shared/features/ai-agents/AiVersionGraphModal.tsx:529 | B ai | AI draft/thumbnail source | AI graph | R2 | source metadata |
| shared/features/ai-agents/AiVersionGraphModal.tsx:536 | B ai | AI download refs | AI graph | R5 | marker |
| shared/features/ai-agents/AiVersionGraphModal.tsx:549 | B warning | previously downloaded AI | AI graph | K1 | disclosure warning |
| shared/features/ai-agents/AiVersionGraphModal.tsx:828 | span emerald | Cùng một ảnh (SHA-256) | AI compare | R5 | check icon + text |
| shared/features/ai-agents/AiVersionGraphModal.tsx:899 | figcaption pill | {side label} | AI compare | R4 | caption label |
| shared/features/chapter-reader/ChapterReaderView.tsx:343 | B | Writer · Chỉ đọc | chapter reader header | R4 | role eyebrow |
| shared/features/chapter-reader/ChapterReaderView.tsx:530 | B danger+Flag | Có góp ý sửa | chapter reader list | K1 | rework flag |
| shared/features/chapter-reader/ChapterReaderView.tsx:614 | B danger | Cần sửa | chapter reader | K1 | rework |
| shared/features/collaboration/BibleReferenceDrawer.tsx:361 | B warning solid+Lock | canon locked | bible ref drawer | R5 | lock icon + text |
| shared/features/collaboration/MyWorkView.tsx:954 | B brand | Đang viết v{version} | my work header | R2 | version metadata |
| shared/features/collaboration/MyWorkView.tsx:981 | B | Quá hạn/Sắp đến hạn | my work card | K1 | due state |
| shared/features/collaboration/MyWorkView.tsx:1330 | CC | tab counts | my work tabs | K2 | counts |
| shared/features/collaboration/MyWorkView.tsx:1347 | B brand | {stage} | my work header | R2 | stage metadata |
| shared/features/collaboration/MyWorkView.tsx:1476 | B ai | Bible | my work list | K3 | category tag |
| shared/features/collaboration/TaskGridWorkCards.tsx:306 | B danger | Quá hạn | task grid | K1 | overdue |
| shared/features/collaboration/TaskGridWorkCards.tsx:470 | span | Lần nộp #{count} | task grid cell | R2 | attempt metadata |
| shared/features/collaboration/TaskGridWorkCards.tsx:479 | span | taskGrid.status.* | task grid cell | K1 | status; use StatusBadge |
| shared/features/collaboration/TaskGridWorkCards.tsx:807 | B neutral | {scope} | task grid card | R2 | scope metadata |
| shared/features/collaboration/TaskGridWorkCards.tsx:810 | span | taskGrid.status.* | task grid card | K1 | status; use StatusBadge |
| shared/features/collaboration/TaskGridWorkCards.tsx:815 | B brand dot | assigned to you to review | task grid card | K1 | your action |
| shared/features/collaboration/TaskGridWorkCards.tsx:825 | B warning | Đầu vào đã đổi | task grid card | K1 | stale input |
| shared/features/collaboration/TaskGridWorkCards.tsx:1104 | div pill | AI mark reviewed/pending | task grid submission | R5 | marker |
| shared/features/collaboration/TranslationEditionCard.tsx:60 | B | edition task status | translation card | K1 | status |
| shared/features/collaboration/TranslationEditionCard.tsx:73 | B danger | Quá hạn | translation card | K1 | overdue |
| shared/features/collaboration/WorkspaceOverview.tsx:201 | CC mono | {count} | workspace overview | K2 | section count |
| shared/features/contributor-series/ContributorSeriesOverview.tsx:403 | SB solid | chapterWaiting mine | contributor chapters | K1 | your turn |
| shared/features/contributor-series/ContributorSeriesOverview.tsx:436 | B danger | Quá hạn | contributor chapters | K1 | overdue |
| shared/features/language-edition/AssignTranslationButton.tsx:192 | B success | Đã mở | translation assign | R1 | state |
| shared/features/language-edition/ChapterLanguageEditions.tsx:292 | B | edition step | language editions list | K1 | step in list |
| shared/features/language-edition/EditionHandoverStatus.tsx:27 | B | handover state | edition handover | R1 | state |
| shared/features/language-edition/EditionPageAssignment.tsx:182 | B | {state} {count} | edition page summary | K2 | per-state counts |
| shared/features/language-edition/EditionPageAssignment.tsx:272 | B | page state | edition page list | K1 | state in list |
| shared/features/language-edition/TranslationDeskView.tsx:526 | B | edition step | translation desk header | R1 | header state |
| shared/features/language-edition/TranslationDeskView.tsx:531 | B warning | {count} tràn chữ | translation desk header | K2 | overflow count |
| shared/features/lettering/LetteringBalloonOverlay.tsx:663 | span amber | Lời thoại đã đổi | lettering canvas | K1 | stale text on canvas |
| shared/features/lettering/LetteringPropertyPanel.tsx:191 | B dot | linked/unlinked | lettering props | R1 | already dot; drop pill |
| shared/features/lettering/LetteringPropertyPanel.tsx:274 | B warning | Lời thoại đã đổi | lettering props | K1 | stale text |
| shared/features/my-todos/MyTodoList.tsx:486 | B brand | Làm trước | my todos | K1 | focus/pick work |
| shared/features/my-todos/MyTodoList.tsx:497 | B ai | Bible | my todos | K3 | category tag |
| shared/features/my-todos/MyTodoList.tsx:502 | B brand | {workspaceName} | my todos | R2 | studio metadata |
| shared/features/my-todos/MyTodoList.tsx:507 | B neutral | {role} | my todos | R2 | role metadata |
| shared/features/my-todos/MyTodoList.tsx:512 | B | Cần sửa/Cần duyệt/Chờ… | my todos | K1 | todo state |
| shared/features/my-todos/MyTodoList.tsx:529 | B | edition step | my todos | K1 | step |
| shared/features/my-todos/MyTodoList.tsx:534 | B warning | Bản gốc đã đổi | my todos | K1 | source outdated |
| shared/features/my-todos/MyTodoList.tsx:736 | B brand | Làm trước | my todos flat | K1 | focus flag |
| shared/features/my-todos/MyWorkParts.tsx:148 | B neutral | {items.length} | my work column header | K2 | count (use CountChip) |
| shared/features/my-todos/MyWorkParts.tsx:171 | B brand | {workspaceName} | my work card | R2 | studio metadata |
| shared/features/my-todos/RoleCountChips.tsx:17 | B neutral | {role} {count} | my work | K3 | role tags |
| shared/features/payments/PaymentLedger.tsx:368 | B neutral | Ví/TK nền tảng | payment ledger | R2 | account type metadata |
| shared/features/payments/PaymentLedger.tsx:387 | B warning+Clock | pending | payment ledger | K1 | pending |
| shared/features/payments/PaymentLedger.tsx:392 | B success+Check | approved | payment ledger | K1 | status column consistency |
| shared/features/payments/PaymentLedger.tsx:397 | B danger+X | rejected | payment ledger | K1 | failed |
| shared/features/production/ChapterCardList.tsx:181 | CC | {published} | chapter card list | R2 | total, not attention |
| shared/features/production/ContributorChapterFrame.tsx:415 | B brand | Việc của bạn: {count} | contributor chapter | K2 | my work count |
| shared/features/production/ContributorChapterFrame.tsx:717 | B | script status | contributor chapter | R1 | state by title |
| shared/features/production/ContributorChapterFrame.tsx:767 | B neutral | Đang chờ/Chờ {stage} | contributor chapter | R1 | waiting state |
| shared/features/production-workspace/ProducerSharedHeader.tsx:189 | B neutral+Book | Cấp bộ truyện | producer header | R4 | scope eyebrow |
| shared/features/production-workspace/ProducerSharedHeader.tsx:192 | B brand | {seriesFormat} | producer header | R2 | format metadata |
| shared/features/production-workspace/ProducerSharedHeader.tsx:201 | B | chapter lifecycle | producer header | R1 | header state |
| shared/features/production-workspace/ProducerSharedHeader.tsx:206 | B | script lock status | producer header | R1 | header state |
| shared/features/production-workspace/ProducerSharedHeader.tsx:235 | B+Calendar | Hạn: {date} | producer header | R2 | date (red text if overdue) |
| shared/features/provenance/ArtworkProvenanceTable.tsx:212 | B+icon | source label | provenance table | K3 | origin tag |
| shared/features/provenance/ChapterProvenanceModal.tsx:331 | B ai | Chỉ nền AI | provenance report | R5 | marker |
| shared/features/provenance/ChapterProvenanceModal.tsx:543 | CC | tab count | provenance tabs | R2 | info count |
| shared/features/provenance/ChapterProvenanceModal.tsx:931 | B ai+Image | Nháp ảnh AI | provenance draft trace | R4 | section label |
| shared/features/provenance/ChapterProvenanceModal.tsx:1060 | B ai+Bot | Từ đề xuất AI | provenance trace | K3 | origin tag |
| shared/features/provenance/ChapterProvenanceModal.tsx:1065 | B neutral+Shield | no AI detected | provenance trace | K3 | origin tag |
| shared/features/provenance/ChapterProvenanceModal.tsx:1070 | B warning+Info | unknown origin | provenance trace | K3 | origin tag |
| shared/features/provenance/ChapterProvenanceModal.tsx:1075 | B success+User | human origin | provenance trace | K3 | origin tag |
| shared/features/provenance/ChapterProvenanceModal.tsx:1503 | span | {event type} | provenance timeline | K3 | event type tag |
| shared/features/provenance/ChapterProvenanceModal.tsx:1575 | B | run status | provenance runs | K1 | failed runs |
| shared/features/provenance/ChapterProvenanceModal.tsx:1645 | B danger+icon | Mã lỗi: {code} | provenance runs | R2 | error code metadata |
| shared/features/provenance/PageHistoryPanel.tsx:202 | span | Thêm/Xoá/Đổi | page history diff | K3 | change type tag |
| shared/features/script-list/ScriptChapterList.tsx:116 | SB | Kịch bản đã khoá | script chapter list | R1 | steady state |
| shared/features/script-list/ScriptChapterList.tsx:137 | SB | chapter status | script chapter list | K1 | status in list |
| shared/features/script-pool/ScriptPoolView.tsx:121 | B | {rows.length} | script pool header | K2 | count (use CountChip) |
| shared/features/script-pool/ScriptPoolView.tsx:282 | B | {arc.title} | script pool rows | K3 | arc tag |
| shared/features/script-pool/ScriptPoolView.tsx:374 | B | script status | script pool rows | K1 | status in list |
| shared/features/script-review/ScriptCommentCard.tsx:242 | B neutral | Không xử lý trước khi khoá | script comment card | R5 | note |
| shared/features/script-review/ScriptCommentCard.tsx:247 | B warning | Dòng đã xoá | script comment card | R5 | marker |
| shared/features/script-review/ScriptCommentCard.tsx:252 | B neutral | Đã rút | script comment card | R1 | state |
| shared/features/script-review/ScriptCommentCard.tsx:257 | B | resolved Kept/Fixed | script comment card | R1 | state |
| shared/features/script-review/ScriptReviewSidePanel.tsx:179 | B info | Dòng đã bị xoá/Nội dung đã đổi | script review side | R5 | marker |
| shared/features/script-review/SubmittedScriptPane.tsx:434 | B neutral | {comments} | manuscript line | K2 | note count |
| shared/features/script-review/SubmittedScriptReview.tsx:458 | B neutral | Kịch bản đã khoá | script review header | R1 | state |
| shared/features/script-review/SubmittedScriptReview.tsx:461 | B warning | Chờ bạn duyệt | script review header | K1 | your action |
| shared/features/script-review/SubmittedScriptReview.tsx:698 | B neutral | Quần chúng | script cast list | K3 | entity type tag |
| shared/features/script-review/SubmittedScriptReview.tsx:702 | B | Đã có/Chưa có Canon | script cast list | K1 | missing canon (ready → R3) |
| shared/features/series-bible/AddRevisionModal.tsx:386 | B brand | Hoạ sĩ (Artist) | bible add revision | R2 | role implied |
| shared/features/series-bible/AddRevisionModal.tsx:391 | B warning | Biến thể mới | bible add revision | R4 | label |
| shared/features/series-bible/ArtistBibleOverview.tsx:208 | B danger solid | needs rework | artist bible queue | K1 | rework |
| shared/features/series-bible/ArtistBibleOverview.tsx:219 | B | item review status | artist bible queue | K1 | status in list |
| shared/features/series-bible/ArtistBibleOverview.tsx:247 | B warning | Chương đang chờ: Ch.X | artist bible queue | R2 | metadata |
| shared/features/series-bible/ArtistBibleOverview.tsx:375 | B warning | Có bản nháp v{n} | artist bible entities | R1 | draft state |
| shared/features/series-bible/ArtistEntryPanels.tsx:93 | B | Đạt chuẩn/Chưa khoá Canon | artist bible usage | K1 | unmet canon (Đạt → R3) |
| shared/features/series-bible/BibleArtistAssignments.tsx:77 | B brand | {workspaceName} | bible assignments | R2 | studio metadata |
| shared/features/series-bible/BibleEntityDetailModal.tsx:1609 | B | revision status | bible versions | K1 | status in list |
| shared/features/series-bible/BibleEntityDetailModal.tsx:1826 | B warning | Chưa định nghĩa | bible detail header | K1 | stub needs definition |
| shared/features/series-bible/BibleEntityDetailModal.tsx:1831 | B success+Users | Quần chúng | bible detail header | R5 | icon + text |
| shared/features/series-bible/BibleEntityDetailModal.tsx:1849 | B warning | Có bản nháp v{n} | bible detail header | R1 | draft state |
| shared/features/series-bible/BibleEntityDetailModal.tsx:1868 | B | artwork status | bible detail header | R1 | header state |
| shared/features/series-bible/BibleEntityDetailModal.tsx:1875 | B+User | your role | bible detail header | R2 | role implied |
| shared/features/series-bible/BibleEntityDetailModal.tsx:1932 | span+Lock | Chế độ chỉ xem | bible detail | R5 | lock icon + text |
| shared/features/series-bible/BibleEntityDetailModal.tsx:1952 | span+Lock | Chế độ chỉ xem | bible detail | R5 | lock icon + text |
| shared/features/series-bible/BibleEntityDetailModal.tsx:2028 | B neutral | Đến lượt bạn | bible detail | K1 | your turn |
| shared/features/series-bible/BibleEntityDetailModal.tsx:2091 | B neutral+Star | Mặc định | bible variants | R5 | star icon |
| shared/features/series-bible/BibleEntityDetailModal.tsx:2102 | B success+Lock | Chính thức | bible variants | R5 | lock icon |
| shared/features/series-bible/BibleEntityDetailModal.tsx:2119 | B warning dot | draft v{n} | bible variants | R1 | already dot |
| shared/features/series-bible/BibleEntityDetailModal.tsx:2214 | B | canon satisfied/not | bible usage list | K1 | unmet canon |
| shared/features/series-bible/BibleEntityDetailModal.tsx:2362 | B+Lock | Chế độ chỉ xem | bible detail | R5 | lock icon + text |
| shared/features/series-bible/BibleEntityDetailModal.tsx:2826 | B | drawing status | bible detail drawing | R1 | state |
| shared/features/series-bible/BibleEntityDetailModal.tsx:2900 | B success | Writer đã duyệt v{n} | bible detail | R1 | state |
| shared/features/series-bible/BibleEntityDetailModal.tsx:3084 | CC | {comments} | bible comments | K2 | count |
| shared/features/series-bible/BibleEntityDetailModal.tsx:3125 | B neutral | author role | bible comments | R2 | role after name |
| shared/features/series-bible/BibleEntityDetailModal.tsx:3141 | B success | Đã giải quyết | bible comments | R1 | state |
| shared/features/series-bible/BibleEntryDossierSummary.tsx:132 | B success | Đã giải quyết | bible dossier | R1 | state |
| shared/features/series-bible/BibleGlossaryPanel.tsx:243 | B brand | {language} | bible glossary header | R2 | language metadata |
| shared/features/series-bible/BibleGlossaryPanel.tsx:369 | span | {category} | bible glossary table | K3 | category tag |
| shared/features/series-bible/BibleGlossaryPanel.tsx:374 | B warning | Chưa chốt | bible glossary table | K1 | needs term |
| shared/features/series-bible/BibleGlossaryPanel.tsx:485 | span | {category} | bible glossary cards | K3 | category tag |
| shared/features/series-bible/BibleGlossaryPanel.tsx:519 | B warning | Chưa chốt | bible glossary cards | K1 | needs term |
| shared/features/series-bible/BibleGlossaryPanel.tsx:527 | B warning | Chưa chốt | bible glossary cards | K1 | needs term |
| shared/features/series-bible/BibleOverviewStatuses.tsx:60 | B | overview status | bible overview | K1 | status |
| shared/features/series-bible/BibleProductionStatus.tsx:26 | B | production status | bible board | K1 | status |
| shared/features/series-bible/ProducerBibleLayout.tsx:451 | B warning | {count} chờ | producer bible nav | K2 | pending count |
| shared/features/series-bible/ProducerBibleLayout.tsx:646 | B brand | {era range}/Toàn series | producer bible table | R2 | range metadata |
| shared/features/series-bible/SeriesBibleView.tsx:1344 | B success+manual dot | Đã khoá Canon | bible card grid | R1 | steady; manual dot duplicates `dot` |
| shared/features/series-bible/SeriesBibleView.tsx:1351 | B info+manual dot | concept submitted | bible card grid | K1 | card status |
| shared/features/series-bible/SeriesBibleView.tsx:1358 | B warning+manual dot | pending | bible card grid | K1 | card status |
| shared/features/series-bible/SeriesBibleView.tsx:1365 | B danger+manual dot | rework | bible card grid | K1 | card status |
| shared/features/series-bible/SeriesBibleView.tsx:1372 | B danger+manual dot | rework/rejected | bible card grid | K1 | card status |
| shared/features/series-bible/SeriesBibleView.tsx:2679 | B success | Đã khóa Canon | bible revision list | R1 | steady state |
| shared/features/series-bible/SeriesBibleView.tsx:2683 | B info | Chờ nét in | bible revision list | K1 | waiting work |
| shared/features/series-bible/SeriesBibleView.tsx:2687 | B danger | Cần sửa | bible revision list | K1 | rework |
| shared/features/series-collaboration/MyCollaborationsPanel.tsx:93 | B | collab.mine.* | collab panel | R1 | state |
| shared/features/series-collaboration/MyCollaborationsPanel.tsx:153 | B | collab status | collab list | K1 | status in list |
| shared/features/series-header/SeriesHeader.tsx:125 | B | {memberCount} | series header crew btn | R2 | count text in button |
| shared/features/series-list/SeriesCompactList.tsx:237 | span bad | {count} yêu cầu sửa | series list | K2 | open CRs |
| shared/features/series-list/SeriesCompactList.tsx:479 | span bad | {count} yêu cầu sửa | series list | K2 | open CRs |
| shared/features/series-reader/CommentPanelContent.tsx:212 | B | comment status | reader comments | K1 | status in list |
| shared/features/series-reader/CommentPanelContent.tsx:431 | CC | {chars} | reader composer | R2 | char counter, not chip |
| shared/features/series-reader/ReworkFromCommentModal.tsx:74 | B success+icon | approved | rework modal | R1 | state |
| shared/features/series-reader/ReworkFromCommentModal.tsx:81 | B warning+Clock | in review | rework modal | R1 | state |
| shared/features/series-reader/ReworkFromCommentModal.tsx:90 | B danger+Wrench | rework | rework modal | K1 | rework |
| shared/features/series-reader/ReworkFromCommentModal.tsx:95 | B neutral | {raw status} | rework modal | R1 | fallback state |
| shared/features/series-reader/SeriesReaderView.tsx:944 | CC | {openCount} | series reader | K2 | open count |
| shared/features/series-reader/SeriesReaderView.tsx:952 | SB | chapter status | series reader list | K1 | status in list |
| shared/features/series-reader/SeriesReaderView.tsx:1017 | SB | chapter status | series reader list | K1 | status in list |
| shared/features/series-reader/SeriesReaderView.tsx:1105 | B info | {stage} | series reader page header | R2 | stage metadata |
| shared/features/story/ChapterRows.tsx:38 | B | script status | story chapter rows | K1 | status in list |
| shared/features/story/ChapterRows.tsx:47 | B warning | Đã lỗi thời | story chapter rows | K1 | stale |
| shared/features/story/ChapterRows.tsx:50 | B ai | AI | story chapter rows | R4 | "AI" label |
| shared/features/story/ChapterStoryboardBoard.tsx:384 | B | {count} liên kết | storyboard | R2 | count metadata |
| shared/features/story/LinkBoard.tsx:245 | B | {count} liên kết | link board | R2 | count metadata |
| shared/features/story/StoryActivity.tsx:193 | B success | resolved by {name} | story activity | R2 | who metadata |
| shared/features/story/StoryActivity.tsx:270 | B warning | reverted | story activity | R1 | state |
| shared/features/story/StoryFacts.tsx:78 | B | migrated | story facts | R2 | source metadata |
| shared/features/story/StoryFacts.tsx:292 | B | migrated | story facts | R2 | source metadata |
| shared/features/story/StoryOutlineView.tsx:267 | B | arc status | story outline | R1 | state |
| shared/features/story/StoryTimeline.tsx:38 | B | {arc.title} | story timeline | K3 | arc tag |
| shared/features/story/ThreadList.tsx:68 | B | thread kind | story threads | K3 | kind tag |
| shared/features/story/ThreadList.tsx:69 | B | thread status | story threads | K1 | status |
| shared/features/story/ThreadList.tsx:99 | B | beat letter | story threads | K3 | beat code |
| shared/features/story/ThreadList.tsx:105 | B | narration mode | story threads | R2 | metadata |
| shared/features/story/ThreadList.tsx:140 | B ai+remove | {entry.name} | story threads | K3 | removable entity tag |
| shared/features/task-board/StageBadge.tsx:68 | B dot | {stage} | task board | K3 | stage tag |
| shared/features/task-board/TaskBoardColumns.tsx:203 | CC | {cells} | task board column | K2 | column count |
| shared/features/task-board/TaskBoardColumns.tsx:281 | CC | {lane tasks} | task board lane | K2 | lane count |
| shared/features/task-board/TaskBoardList.tsx:105 | B | task status | task board list | K1 | status |
| shared/features/task-board/TaskCard.tsx:146 | B danger+icon | rework | task card | K1 | rework |
| shared/features/task-board/TaskDetailDrawer.tsx:225 | B warning | Cổng duyệt | task drawer | R4 | label |
| shared/features/task-board/TaskDetailDrawer.tsx:230 | B | task status | task drawer header | R1 | header state |
| shared/features/task-board/TaskDetailDrawer.tsx:248 | B danger | Quá hạn | task drawer | K1 | overdue |
| shared/features/task-board/TaskDetailDrawer.tsx:256 | B danger | {count} yêu cầu sửa | task drawer | K2 | open CRs |
| shared/modals/ChapterReviewsModal.tsx:182 | span+icon | review status | chapter reviews modal | K1 | status (use StatusBadge) |
| shared/modals/PreviewLinksModal.tsx:628 | span mono | link status | preview links table | K1 | active/expired column |
| shared/modals/PreviewLinksModal.tsx:799 | B | feedback New/Noted… | preview feedback | K1 | status |
| shared/views/MyWorkHubView.tsx:209 | B danger | Panel {panels} | my work hub | K1 | flagged panels |
| shared/views/NotificationCenterView.tsx:609 | CC | {count} chưa đọc | notifications title | K2 | unread |
| shared/views/NotificationCenterView.tsx:681 | CC | {unread} | notifications tab | K2 | unread |
| shared/views/studio-overview/ContributorStudioOverview.tsx:304 | B ai+icon | {count} việc Bible | contributor overview | K2 | work count |
| shared/views/studio-overview/MembersTabContent.tsx:198 | B warning dot | Chờ xác nhận | members list | K1 | pending member |
| shared/views/studio-overview/MembersTabContent.tsx:211 | B danger+MailWarning | email failed | members list | K1 | needs resend |
| shared/views/studio-overview/StudioGovernanceBar.tsx:237 | B warning | Chưa cấp quota | studio governance | R1 | state |
| shared/views/studio-overview/StudioGovernanceBar.tsx:302 | B ai | Chưa cấp quota | studio governance | R1 | state (ai tone wrong) |
| shared/views/studio-overview/StudioGovernanceBar.tsx:374 | B warning | Chưa cấp quota | studio governance | R1 | state |
| shared/views/studio-overview/StudioScheduleTab.tsx:132 | span rose+icon | {count} quá hạn | studio schedule | K2 | overdue count |
| shared/views/studio-overview/StudioScheduleTab.tsx:137 | span | {count} trong tuần này | studio schedule | R2 | summary metadata |
| shared/views/studio-overview/StudioScheduleTab.tsx:140 | span | {count} chưa đặt lịch | studio schedule | R2 | summary metadata |
| shared/views/studio-overview/StudioScheduleTab.tsx:326 | B brand solid | Tuần này | studio schedule | R4 | group label |
| shared/views/TopUpPlansCard.tsx:71 | B brand | Phổ biến | top-up plans | R4 | plan kicker |
| shared/views/UserProfileView.tsx:803 | B | Đã bật/Chưa bật (2FA) | profile security | R1 | setting state |
| shared/views/WorkspaceListView.tsx:632 | B danger | {count} quá hạn | workspace shelf | K2 | overdue count |
| shared/views/WorkspaceListView.tsx:717 | B success | Studio đang chọn | studio directory | R3 | current marker |
| shared/views/WorkspaceListView.tsx:743 | B warning+icon | {count} chờ duyệt | workspace shelf | K2 | pending reviews |
| shared/views/WorkspaceShelfSections.tsx:74 | B warning | Chờ trả lời | workspace invitations | K1 | needs response |