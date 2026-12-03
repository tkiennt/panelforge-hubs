---
id: TASK-14.4
title: SFXT-B3. [BE] Preset Series loại SoundEffect lưu đủ kiểu chữ SFX
status: To Do
assignee: []
created_date: '2026-12-03T04:15:01Z'
updated_date: '2026-12-03T04:16:05Z'
labels:
  - letterer
  - sfx
  - be
  - db
dependencies:
  - TASK-14.10
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
parent_task_id: TASK-14
priority: low
type: feature
ordinal: 158000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TypographyPreset hiện chỉ có font, cỡ, độ đậm, giãn dòng, căn lề. Thiếu màu, viền, hình bóng và dáng cong, nên không dùng được làm kiểu SFX dùng chung cho cả Series. Plan 14_SFX_TOOL_PLAN.md §3.1 (Thư viện SFX). Chờ Kiên chốt Q-T1 (dùng lại TypographyPreset hay bảng riêng, cấp Series hay Studio).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Preset SoundEffect lưu được một TextStyle đầy đủ đã qua Validated(); các cột cũ giữ nguyên
- [ ] #2 Danh sách preset lọc được theo UsageType
- [ ] #3 Producer/Editor của Series sửa được, Letterer chỉ đọc
- [ ] #4 Có migration và xUnit cho kiểm hợp lệ và quyền
<!-- AC:END -->
