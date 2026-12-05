---
id: TASK-41.3
title: >-
  ERA-FE-A. [FE] Artist: bàn vẽ hiện đúng thời kỳ + ảnh Canon theo Panel, lối
  vào "Tạo hình cần vẽ (N)"
status: Done
assignee: []
created_date: '2026-12-04T05:09:32Z'
updated_date: '2026-12-05T07:29:20Z'
labels:
  - fe
  - artist
  - era
  - executor:agy
dependencies:
  - TASK-41.1
references:
  - panelforge-fe/src/roles/artist/components/desk/PanelModelSheetBlock.tsx
  - panelforge-fe/src/roles/artist/components/desk/PanelModelSheetBlock.test.tsx
  - panelforge-fe/src/roles/artist/views/ArtistChapterSelectionView.tsx
  - panelforge-fe/src/app/AppShell.tsx
  - panelforge-fe/src/services/bible.service.ts
documentation:
  - panelforge-hub/docs/note/plans/15_CHARACTER_ERA_PLAN.md
  - D:/FPT-STUDY/10_FALL-2026/SEP490/.agy-briefs/era-fe-a.md
parent_task_id: TASK-41
priority: high
type: feature
ordinal: 329000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Executor: agy (FE hẹp, không chạy node/git; orchestrator chạy typecheck, i18n và commit). Chờ TASK-41.1 vì dùng `isPanelStage` của `GET /api/panels/{panelId}/bible` và `panelUsages` của design queue.

Vì sao: `PanelModelSheetBlock` (khối Model Sheet ở sidebar bàn vẽ) lấy ảnh theo thứ tự `entry.referenceImageUrl` → ảnh của bản, nên Panel hồi tưởng "Lúc nhỏ" vẫn hiện ảnh cấp mục (bản mặc định) — Artist vẽ sai thời kỳ. Nhãn "Flashback" được đoán từ tên biến thể. Artist cũng không có lối vào việc vẽ tạo hình từ màn của mình: badge điều hướng chỉ đếm bản chờ Editor duyệt.

Giao diện tối giản (Q40):
- Model Sheet mỗi nhân vật: ảnh = ảnh concept của đúng bản (`effectiveRevision.conceptImageUrl`), chỉ fallback về ảnh cấp mục khi bản không có ảnh. Dòng nhãn: "{Thời kỳ} · v{n}" + chip "Theo Panel" khi `isPanelStage`. Bỏ suy đoán theo tên.
- Màn chọn chương của Artist (`ArtistChapterSelectionView`): một dòng "Tạo hình cần vẽ (N)" khi N > 0 (đếm mục design queue ở trạng thái Draft hoặc ReworkRequired), bấm mở màn Bible (hàng đợi vẽ). Mỗi mục trong tooltip/danh sách ngắn ghi "Chương N" hoặc "Ch N · Trang p · Panel q" từ `waitingChapterNumbers`/`panelUsages`.
- Badge điều hướng mục Bible của vai Artist: "cần vẽ" khi N > 0 (vai Editor giữ "chờ duyệt").
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Panel có thời kỳ riêng hiện ảnh concept của đúng bản đó, không hiện ảnh cấp mục
- [x] #2 Nhãn Model Sheet ghi tên thời kỳ và số bản; chip Theo Panel chỉ hiện khi isPanelStage = true
- [x] #3 Màn chọn chương của Artist hiện Tạo hình cần vẽ (N) khi có việc và mở màn Bible khi bấm; N = 0 thì ẩn
- [x] #4 Badge điều hướng Bible của Artist hiện cần vẽ khi N > 0, badge của Editor không đổi
- [x] #5 Chuỗi giao diện đủ vi/en; cập nhật PanelModelSheetBlock.test.tsx cho ảnh và nhãn theo thời kỳ
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05: merged into FE trungkien 68236967 (Artist desk shows the right era and per-panel Canon, design queue entry). Local only, not pushed.
<!-- SECTION:NOTES:END -->
