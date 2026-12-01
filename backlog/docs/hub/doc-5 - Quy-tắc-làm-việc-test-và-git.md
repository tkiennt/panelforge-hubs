---
id: doc-5
title: Quy tắc làm việc, test và git
type: guide
created_date: '2026-11-29T14:42:38Z'
tags:
  - hub
  - workflow
  - testing
  - git
---
> Bản rút gọn từ hub commit `43ed10f` (2026-11-29). Nguồn: `.agents/AGENTS.md`, `note/plans/README.md` §2, `standards/MODULE_TEST_EXECUTION_MATRIX.md`, `standards/GIT_BRANCHING_AND_PROMOTION_MODEL.md`, `note/GIT_COMMIT_CONVENTION.md`, `scripts/agy/agy-rules.md`. Nếu khác hub thì theo hub.

## Repo và nhánh
- BE, FE, Mobile và hub là các repo riêng. Chạy git trong đúng repo hoặc worktree được giao.
- Nhánh làm việc chung của máy này là `trungkien`. Kiểm tra lại bằng `panelforge-hub/.agents/scripts/work_branch.ps1 -Action get`. Task ghi nhánh hoặc worktree riêng thì theo task.
- Một agent thì làm ở repo chính. Từ hai agent chạy song song thì mỗi agent dùng một worktree, trừ khi task đã chỉ định worktree.
- Không commit trực tiếp lên `stg` hoặc `main`, không force push. Agent không tự push hoặc promote.
- Chỉ push khi Kiên yêu cầu hoặc xong trọn một module lớn. TASK-7 và TASK-8 không push và không merge vào `trungkien` cho tới khi Kiên kiểm thử và cho phép.
- Worktree FE có thể dùng junction `node_modules`. Phải gỡ riêng junction trước khi xoá worktree, nếu không có thể mất `node_modules` của repo chính.

## Commit
- `<type>(<scope>): <mô tả>`: tiếng Anh, động từ mệnh lệnh, chữ thường, tối đa 72 ký tự, không có dấu chấm cuối.
- Type: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`. Không dùng mô tả chung chung như `fix bugs`, `update code`, `wip`.

## Kiểm tra
- Không chạy toàn bộ test. Chỉ chạy test khi Kiên hoặc task yêu cầu, hoặc để xác minh phần sửa phức tạp.
- Kiểm tra nhanh: BE `dotnet build`, FE `npm run typecheck`, Mobile `flutter analyze`.
- Lượt agy theo quy tắc riêng trong `scripts/agy/agy-rules.md`: tsc, eslint và test liên quan ở FE; build và test có filter ở BE; không chạy e2e.
- Runner trong hub: `.agents/scripts/run_module_tests.ps1 -Module <tên> -Target <backend|frontend|mobile>`. Trước khi dùng cho worktree, kiểm tra script đang chạy ở thư mục nào. Nếu không chắc thì chạy file test trực tiếp trong worktree.

| Phần đang sửa | Module test | Module liên quan |
|---|---|---|
| Duyệt, phiếu sửa | `review` | `artwork`, `script` |
| Bàn vẽ, bóng thoại | `artwork` | `assignment`, `review` |
| Lưới việc, màn Producer | `assignment` | `script`, `artwork` |
| Bàn giao, Publisher | `release` | `reader`, `auth` |
| Thông báo | `collaboration` | `assignment`, `review` |

TASK-9 chạm lưới việc, bóng thoại và duyệt, nên cần chọn test trong `assignment`, `artwork` và `review` theo file đã sửa.

## Phối hợp
- Trước khi code task dùng chung với nhóm, kiểm tra và nhận task ở §2 "Đang làm" của `tracking/TEAM_WORKBOARD.md`. Không nhận task trùng file chính với người khác. Backlog cá nhân này không thay bảng đó.
- Task có cả BE và FE: BE ghi hợp đồng API trước, FE nối API sau.
- Quyết định nghiệp vụ mới phải được Kiên chốt và ghi vào hub, không chỉ ghi trong backlog.
- Báo rõ phần chưa kiểm tra, test lỗi và commit đã tạo. Kết quả agy phải được xem diff trước khi chuyển task sang Done.
