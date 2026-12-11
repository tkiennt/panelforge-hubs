---
id: TASK-82
title: >-
  [AI ảnh] AIH. [FE] Ẩn mọi phần UI sinh ảnh AI còn sót sau cờ
  AI_IMAGE_UI_ENABLED
status: Done
assignee: []
created_date: '2026-12-11T05:46:32Z'
updated_date: '2026-12-11T06:38:03Z'
labels:
  - ai-image
  - fe
  - ui
dependencies: []
references:
  - TASK-55
priority: high
type: chore
ordinal: 494000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt 2026-12-11: luồng Series AI sinh ảnh (TASK-55, plan 19) nằm ngoài phạm vi. Code và API giữ nguyên, chỉ ẩn phần UI.

Cờ `AI_IMAGE_UI_ENABLED = false` (`src/shared/features/ai-agents/aiImageFeature.ts`) đã ẩn phần lớn lối vào (FE `5ac9ea39`, `b6cb47b4`). Rà nhanh ngày 2026-12-11 còn các chỗ chưa đi qua cờ:
- `roles/editor/views/ReviewView.tsx` (gọi `aiImageDrafts.service`)
- `shared/features/ai-agents/AiVersionGraphModal.tsx`
- `shared/features/collaboration/ArtworkPanel.tsx` (`sourceAiImageDraftId`)
- `roles/producer/views/StudioSettingsView.tsx:315` (khối `producer.settings.aiImage`)
- `shared/views/studio-overview/QuotaIncreaseRequestModal.tsx` (`AiImages`)

Model Sheet tải lên tay của Bible không phải AI sinh ảnh nên giữ nguyên. Chỉ ẩn phần sinh Model Sheet bằng AI.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Không còn nút, khối, nhãn, tab, route, thông báo hay đơn vị hạn mức nào về AI sinh ảnh hiện ra với Admin, Producer, Editor, Artist khi cờ tắt
- [x] #2 Mọi lối vào còn lại đi qua AI_IMAGE_UI_ENABLED hoặc isAiImageSeries; code chết không còn đường tới được gỡ như b6cb47b4; service và API giữ nguyên
- [x] #3 Danh sách chỗ đã ẩn (file:dòng) ghi vào notes; typecheck, i18n:check và test của các file đã sửa xanh; merge cục bộ trungkien, không push
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-11 (phiên aih) — nhánh FE `feature/aih-fe`, commit `59f8fa28` (worktree `panelforge-agent-aih`), CHƯA merge, chờ Orchestrator.

Đã ẩn (file:dòng sau commit):
- `roles/editor/views/ReviewView.tsx:357` cờ trang hasAiInFinal/hasUneditedAi; `:953` danh sách artwork để tính nhãn AI → ẩn 5 nhãn (Bước có AI, Dựa trên AI, Từng tải AI, Cờ AI bản cuối, AI chưa sửa) và nút + modal Đồ thị phiên bản AI.
- `roles/editor/views/production/ChapterReviewTab.tsx:173` cờ AI của trang → ẩn 2 nhãn và nút Đồ thị AI.
- `roles/producer/views/chapter-production/PostProductionTab.tsx:241` khối tóm tắt Cờ AI trước khi phát hành; `:469` chip AI trên ảnh trang.
- `shared/features/collaboration/ArtworkPanel.tsx:779` nhãn Nguồn AI / Thumbnail AI / Dựa trên AI / Từng tải AI trong lịch sử artwork.
- `shared/views/studio-overview/QuotaIncreaseRequestModal.tsx:66` lịch sử yêu cầu hạn mức bỏ dòng `AiImages`.
- `roles/admin/views/modules/ai-config/AiProvidersPanel.tsx:29,257,318,325` dòng model ảnh, nhãn cột (thêm key `colTextModel`), tuyến Image trong cột tuyến.
- Xoá 8 key chết `producer.settings.aiImage.{keyPolicyLabel,blockedTerms*,saveBlockedTerms,savedToast*,saveError}` (vi/en).

Không cần sửa: `StudioSettingsView.tsx:315` (panel chỉ còn tuyến Text nhờ `StudioAiRoutesDisclosure`), `AiVersionGraphModal` (chỉ mở từ 2 nút đã gate, giữ để bật lại cờ), thông báo `AiImageQuotaWarning` (service đã lọc), Model Sheet tải tay của Bible giữ nguyên, `SuggestionCard` kind Thumbnail (không còn nơi gọi `runThumbnail`).

Kiểm: typecheck 0 lỗi; i18n:check không có vi phạm mới; badge:check 7 lỗi hard đều ở file không sửa (AdminDashboardView, PanelStageModal, SeriesProductionStats, RoleCountChips) có sẵn trên trungkien; 78/78 test của ReviewView, ChapterReviewTab.viewModes, PostProductionTab, ArtworkPanel, AIConfigurationView, quotaUnits xanh (3 test đổi sang khẳng định đã ẩn). Chưa chụp ảnh 1440/375.

Còn lại (đề xuất): nhiều key i18n chết của AI ảnh (`features.aiStudio.*`, `production.producer.seriesSettings.ai*`, `seriesPipelineModal.ai*`, `navigation.nav.items.aiImages`, `workspace.studioHub.series.resourceAiImages`, `features.aiAgents.panelTools.thumbnail*`) chưa gỡ để tránh đụng file locale các làn đang sửa.

2026-12-11: Orchestrator OK merge. FE merge `7dfd62ab` (--no-ff `feature/aih-fe` → `trungkien`), typecheck sau merge 0 lỗi, không push. AC #2 còn phần gỡ key i18n chết của AI ảnh: Orchestrator chốt làm sau khi các làn merge (giao agy qua `.agy-briefs/aih-1.md`). Task giữ In Progress tới khi xong phần đó.

2026-12-11: Orchestrator audit đạt, chuyển Done. Key `producer.settings.aiImage.{blockedTerms*,keyPolicy*,savedToast*,saveError}` đã gỡ trong `59f8fa28`. Việc sau (không thuộc AC): gỡ các key i18n chết khác của AI ảnh liệt kê ở trên, làm sau khi các làn merge, giao agy qua `.agy-briefs/aih-1.md`.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Gate toàn bộ phần UI AI sinh ảnh còn sót qua AI_IMAGE_UI_ENABLED: nhãn nguồn AI và nút Đồ thị AI ở ReviewView/ChapterReviewTab, cờ AI ở PostProductionTab, nhãn AI trong ArtworkPanel, dòng AiImages trong lịch sử yêu cầu hạn mức, model ảnh/tuyến Image ở Admin AiProvidersPanel. Service và API giữ nguyên. FE commit 59f8fa28, merge 7dfd62ab vào trungkien, không push.
<!-- SECTION:FINAL_SUMMARY:END -->
