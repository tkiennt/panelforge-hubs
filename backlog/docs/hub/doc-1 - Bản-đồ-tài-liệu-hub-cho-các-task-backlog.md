---
id: doc-1
title: Bản đồ tài liệu hub cho các task backlog
type: guide
created_date: '2026-11-29T14:42:37Z'
updated_date: '2026-12-15T06:13:55Z'
tags:
  - hub
  - index
---
> Nguồn chuẩn: `D:\FPT-STUDY\10_FALL-2026\SEP490\panelforge-hub\docs\` (hub commit `43ed10f`, 2026-11-29).
> Các tài liệu trong thư mục `hub` của backlog là bản rút gọn. Nếu khác hub thì theo hub. Muốn đổi quy tắc thì sửa ở hub, rồi cập nhật bản rút gọn.

## Thứ tự đọc
1. Task trong backlog.
2. Bản rút gọn liên quan (bảng dưới).
3. File gốc trong hub, đúng mục cần dùng. Không đọc hết Master Spec (khoảng 250 KB).

## Task nào đọc gì
| Task | Bản rút gọn trong backlog | File gốc trong hub |
|---|---|---|
| TASK-2, TASK-8.5 | Chốt chương, bàn giao và ấn bản | Master Spec Module 5, §5.2 · `note/plans/06_RELEASE_PLAN.md` |
| TASK-5, TASK-7.5, TASK-7.6, TASK-9 | Duyệt trang, phiếu sửa và cờ bóng thoại | Master Spec Module 3, BR-36, BR-39 · `note/plans/05_REVIEW_PLAN.md` · `note/plans/04_ARTWORK_PLAN.md` (ART-06) |
| TASK-7.7, TASK-8.7 | Chốt chương, bàn giao và ấn bản | Master Spec BR-34, Module 5 · `note/proposals/MULTILINGUAL_PUBLISHING_BACKEND_GAPS.md` |
| TASK-7.x, TASK-8.x và task FE khác | Quy tắc giao diện FE | `spec/DESIGN_RULES.md` · `standards/SYSTEM_DEFINITIONS_AND_COMPONENT_IMMUTABILITY.md` · `note/SIDEBAR_CONVENTION.md` |
| Mọi task | Quy tắc làm việc, test và git | `standards/MODULE_TEST_EXECUTION_MATRIX.md` · `standards/GIT_BRANCHING_AND_PROMOTION_MODEL.md` · `note/GIT_COMMIT_CONVENTION.md` |

Đường dẫn file gốc tính từ `panelforge-hub/docs/`. Master Spec: `V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md`.

## Tra cứu khi cần
- Thuật ngữ: `standards/PanelForge_Ubiquitous_Language_and_State_Glossary.md`
- Tên trạng thái: `standards/PanelForge_State_Machine_Naming_Standards.md`
- Kịch bản: `spec/CHAPTER_AND_SCRIPT_SPECIFICATION.md` · `note/plans/01_SCRIPT_PLAN.md`
- Bible: `note/plans/02_BIBLE_PLAN.md`
- Giao việc: `note/plans/03_ASSIGNMENT_PLAN.md`
- Kiến trúc BE: `architecture/clean-architecture-structure.md`
- Luồng và xử lý lỗi: `architecture/PANELFORGE_CORE_FLOWS_AND_EXCEPTION_HANDLING_GUIDE.md`
- Lưu trữ ảnh: `architecture/storage-strategy.md`
- Triển khai: `architecture/deployment-architecture.md`

Phần màn Producer và Editor (TASK-7, TASK-8) còn có đặc tả riêng ngoài hub: `SEP490/_scratch/.agy-runs/editor-ref/` và quy tắc chung `SEP490/_scratch/.agy-briefs/studio-ui-common.md`.

Từ 2026-12-15, các thư mục `.agy-runs/`, `.agy-briefs/`, `.agy-out/`, `_handoff/` ở gốc `SEP490` đã chuyển vào `SEP490/_scratch/`, còn `layout-html/` chuyển vào `SEP490/_local_references/notes/`. Đường dẫn cũ ghi trong ghi chú các task là lịch sử; tìm file ở vị trí mới.
