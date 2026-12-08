---
id: TASK-13
title: >-
  [Landing] Cải thiện landing, auth và reader theo Hallmark (playful manga, hero
  chia đôi)
status: Done
assignee: []
created_date: '2026-11-30T17:56:37Z'
updated_date: '2026-12-05T08:55:56Z'
labels:
  - fe
  - landing
  - hallmark
dependencies: []
references:
  - .agy-runs/editor-ref/LANDING_IMPROVEMENT_PLAN.md
  - .agy-runs/editor-ref/LANDING_HALLMARK_AUDIT_guest.txt
  - .agy-runs/editor-ref/LANDING_HALLMARK_AUDIT_reader.txt
priority: high
type: enhancement
ordinal: 242000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kế hoạch đầy đủ: .agy-runs/editor-ref/LANDING_IMPROVEMENT_PLAN.md (audit thô LANDING_HALLMARK_AUDIT_guest.txt / _reader.txt cùng thư mục).

Brief BA đã chốt 2026-12-01: độc giả và Studio ngang nhau, hai lối; CTA cam chính = "Mua gói & Mở Studio"; hero chia đôi (trái truyện nổi bật + Đọc thử, phải ảnh màn Studio + Mua gói); tone playful manga; song ngữ vi/en, có dark mode (data-theme=dark), không bịa số liệu; thứ tự Landing → Auth → Catalog/Series/Reader. Giữ truyện mẫu nhưng bỏ rating/lượt đọc bịa. Giữ copy "Chia sẻ doanh thu" và sửa spec.

Audit static (sloplint, genre playful): guest 198 FAIL / 7 REFLEX / 11 WARN; reader 46 FAIL / 9 WARN. Chưa chạy render tier.

Repo panelforge-fe nhánh trungkien. Skill: panelforge-fe/.claude/skills/hallmark. Quy ước: code trước test sau, không i18n:check, không push.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Các subtask P0–P3 đã xong
- [ ] #2 sloplint --render trên / không còn FAIL Floor
- [ ] #3 typecheck xanh, test landing/auth/reader liên quan xanh
<!-- AC:END -->
