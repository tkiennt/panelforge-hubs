---
id: TASK-41
title: >-
  Thời kỳ nhân vật xuyên vai: Writer chọn/tạo nháp → Artist vẽ → Editor khoá →
  Producer mở sản xuất (Q40)
status: To Do
assignee: []
created_date: '2026-12-04T05:08:00Z'
labels:
  - bible
  - writer
  - artist
  - producer
  - era
dependencies: []
references:
  - TASK-28
documentation:
  - panelforge-hub/docs/note/plans/15_CHARACTER_ERA_PLAN.md
  - panelforge-hub/docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md
  - panelforge-hub/docs/note/plans/02_BIBLE_PLAN.md
priority: high
type: feature
ordinal: 326000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
"Thời kỳ" (era) của nhân vật = biến thể tạo hình (`BibleEntryRevision.StageName`, BR-15). Phần lõi đã có: Writer gắn bản cho chương và theo Panel (Q18/Q23, TASK-28), vòng đời Draft → ConceptSubmitted → CanonLocked (Editor xác nhận = khoá, Q20), Gate 1 chặn khi bất kỳ bản chương dùng chưa CanonLocked (Q21/Q23, `ChapterCastGate`). Nhưng luồng bị đứt ở 4 chỗ: Writer phải rời kịch bản sang màn Bible để tạo thời kỳ mới; Artist không có lối vào việc vẽ từ bàn vẽ và không được báo; hàng đợi vẽ bỏ sót thời kỳ chỉ dùng theo Panel; Model Sheet ở bàn vẽ ưu tiên ảnh cấp mục thay cho ảnh của đúng thời kỳ; Producer chỉ thấy một dòng "Series Bible" chứ không thấy chương cần thời kỳ nào ở trạng thái nào.

Quyết định Q40 (2026-12-04): việc vẽ đi qua hàng đợi Bible (không Assignment mới); tạo nháp thì báo Artist của series; form tạo = tên + tuổi + ghi chú (tuổi/ghi chú tuỳ chọn); sau Gate 1 giữ Q32 (không đổi thời kỳ trong chương đã chạy). Không đổi state machine, không thêm vai.

Plan: `panelforge-hub/docs/note/plans/15_CHARACTER_ERA_PLAN.md`. Thứ tự: ERA-BE trước (hợp đồng API ghi trong subtask), FE song song sau đó, QA cuối.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Writer chọn và tạo nháp thời kỳ cho chương hoặc Panel ngay trong bàn viết kịch bản, không rời màn
- [ ] #2 Artist được báo và thấy số việc vẽ tạo hình từ bàn vẽ, mở thẳng hàng đợi Bible
- [ ] #3 Editor khoá thời kỳ bằng màn duyệt Bible hiện có
- [ ] #4 Producer thấy danh sách thời kỳ chương cần kèm trạng thái và chỉ bấm Bắt đầu sản xuất được khi mọi thời kỳ đã khoá
- [ ] #5 Ở bàn vẽ, Artist thấy đúng thời kỳ và ảnh Canon của từng nhân vật trong Panel đang vẽ
- [ ] #6 Các subtask ERA-BE, ERA-FE-W, ERA-FE-A, ERA-FE-P, ERA-QA đều Done và đã merge vào trungkien sau khi user duyệt
<!-- AC:END -->
