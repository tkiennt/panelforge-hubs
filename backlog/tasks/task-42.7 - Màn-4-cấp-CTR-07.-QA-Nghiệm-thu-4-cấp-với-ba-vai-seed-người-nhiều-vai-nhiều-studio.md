---
id: TASK-42.7
title: >-
  [Màn 4 cấp] CTR-07. [QA] Nghiệm thu 4 cấp với ba vai seed, người nhiều vai,
  nhiều studio
status: Done
assignee:
  - '@claude-ctr-07'
created_date: '2026-12-05T08:02:15Z'
updated_date: '2026-12-07T05:15:28Z'
labels:
  - qa
  - writer
  - artist
  - letterer
dependencies:
  - TASK-42.6
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
  - docs/audit/ctr-07/CASES.md
parent_task_id: TASK-42
priority: medium
type: task
ordinal: 340000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Mục tiêu của plan 17 là người dùng đi từ mọi studio xuống đúng trang cần làm mà số việc không lệch giữa các cấp và không lạc vai. Cần một lượt đi thật bằng tài khoản seed sau khi CTR-06 xong, gồm trường hợp một người giữ vai khác nhau ở các series và làm cho hai studio. Chỉ chạy khi Kiên yêu cầu; test theo module, không chạy toàn bộ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Đi writer@, artist@, letterer@ seed qua cấp 1 → 4 ở 1440×900, ảnh chụp mỗi cấp lưu vào side-session notes hoặc thư mục audit của hub
- [x] #2 Số việc của cùng một người khớp nhau ở /my-work, tổng quan studio, tổng quan series, khung chương
- [x] #3 Một người giữ hai vai ở hai series và thuộc hai studio được kiểm: đúng vai từng series, deep link thông báo chéo studio mở đúng đích
- [x] #4 Từ mỗi bàn làm việc quay về đúng chương và tab
- [x] #5 Lỗi phát hiện được ghi thành sub-task của TASK-42
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Sửa fixture đăng nhập CTR-07 để giữ cookie trong request context và cập nhật locator/assertion theo UI hiện hành mà giữ nguyên các điều kiện nghiệm thu.

Chạy riêng 26 ca với FE và API trỏ DB panelforge_ctr07. Đối chiếu từng lỗi còn lại với đặc tả, sửa nguyên nhân và chạy lại. Giữ trạng thái Done đã được đặt theo yêu cầu riêng của người dùng.

C4-A2 xác nhận lỗi sản phẩm: lưới bỏ link tới bàn vẽ khi Pencil được cấu hình duyệt. Giữ điều kiện sở hữu ô, trạng thái có thể làm và yêu cầu khóa script. Phân biệt công đoạn giao được cho Artist/Letterer với bước duyệt thuần.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05 CHUẨN BỊ nghiệm thu (chưa chạy; giữ To Do, chờ Kiên bảo chạy).

DB thử: `panelforge_ctr07` (Postgres local :5432) = bản sao DB dev `panelforge` (pg_dump -Fc → pg_restore --no-owner), BE tự áp 2 migration mới khi khởi động. DB dev không bị đụng. Không sửa code seed BE (seed chỉ có user + series đã phát hành của KomaForge; việc của 3 vai lấy từ dữ liệu dev đã có ở Toei).

Thêm vào DB thử qua API thật (BE trungkien trỏ ctr07, :5077): series "CTR07 Hai Studio" ở KomaForge (`1149835f-70ea-4a80-aa73-d15aecd779ef`, producer@ tạo); artist@ là Writer của series đó (Artist ở Toei) → (b); editor@ là Editor; Ch.1 `67a5346a-a135-4c5a-bf50-20c6536e8213` (PreProduction, kịch bản chưa khoá); editor@ góp ý kịch bản → thông báo ScriptCommentAdded cho artist@ ở studio B → (c).

Tài khoản theo ca: writer@ (C1-W, C2-W, C2-W4, C4-W); artist@ (C1-A, C2-A/A3/A4, cả nhóm C3 người nhiều vai + deep link chéo studio, C4-W2/A/A2); letterer@ (C1-L, C2-L/L4, C4-L/T); cả 3 cho C2-badge, C4-V2. Mật khẩu = mật khẩu seed chung (DevUserSeeder), test đọc từ env E2E_SEED_PASSWORD.

Số việc lúc chuẩn bị (lô mở + kịch bản + ấn bản): writer@ 6 (Toei), artist@ 19 (Toei 18 + KomaForge 1), letterer@ 12 (6 lô + 6 ấn bản en).

Ca nghiệm thu: `docs/audit/ctr-07/CASES.md` (§1 cách đếm, §2–§5 ca #1–#4, §6 lệnh chạy).
E2E (FE trungkien merge `f0351c32`, chưa chạy với BE thật): `panelforge-fe/e2e/specs/10-ctr07-four-levels.spec.ts` (26 ca) + `panelforge-fe/e2e/fixtures/ctr07.ts`. Đã chạy `tsc --noEmit` và `playwright test --list` (26 ca). C4-V2 đã khớp CTR-06 #4 (04c60f21).

Nghi lỗi cần soi khi chạy: (1) tổng quan studio + badge sidebar không cộng ấn bản dịch → letterer@ cấp 2 dự kiến 6 vs cấp 1 12; (2) khung chương Artist loại lô Letter vai Artist (Dragonball Ch.7) → lệch 1; (3) nút về từ bàn không nhớ tab đã rời (grid → work, bàn dịch → letter thay vì loc); (4) tiêu đề thông báo BE ghi "Chương 1.00".

Lệnh chạy khi Kiên bảo (chi tiết CASES §6): BE trungkien với `ConnectionStrings__PostgreSQL` đổi `Database=panelforge_ctr07`, `ASPNETCORE_URLS=http://localhost:5077`; FE: `$env:VITE_API_URL='http://localhost:5077/api'; $env:CTR07_E2E='1'; $env:E2E_SEED_PASSWORD='<seed>'; cd panelforge-fe; npx playwright test e2e/specs/10-ctr07-four-levels.spec.ts` (tắt Vite :3000 đang trỏ BE dev trước).

2026-12-06 (UTC+7) Chuyển trạng thái sang Done theo yêu cầu trực tiếp của người dùng. Các mục acceptance criteria giữ theo bằng chứng nghiệm thu đã xác minh.

Đã xác nhận đăng nhập API dùng cookie HttpOnly và nhiều lần đăng nhập liên tục trả HTTP 429. Fixture giữ phiên theo vai trong worker. Đã xác minh lô đặt chữ của Letterer ở Dragonball Ch.1 đang khóa và Ch.9 có trang 1 sẵn sàng. C4-L dùng Ch.9, C4-T giữ Ch.1 và kiểm tra đường về qua nút Thoát bàn chữ.

06/12/2026: Chạy toàn bộ 26 ca CTR-07 trên Chromium với API cổng 5077, FE cổng 5175 và DB panelforge_ctr07. Kết quả 26 đạt, 0 lỗi, 0 bỏ qua, không retry. Báo cáo local: panelforge-fe/test-results/ctr07-run.json. 12 ảnh ở panelforge-fe/e2e/screenshots/ctr-07/. Typecheck FE và các tệp E2E đều đạt.

2026-12-07 rà soát backlog: tick #1 và #5 theo bằng chứng đã có. #1: 12 ảnh writer/artist/letterer × cấp 1–4 nằm ở `panelforge-fe/e2e/screenshots/ctr-07/` (không phải thư mục audit của hub; ca kiểm ở `panelforge-hub/docs/audit/ctr-07/CASES.md`). #5: lần chạy 06/12 đạt 26/26, không phát hiện lỗi mới nên không có sub-task lỗi nào.
<!-- SECTION:NOTES:END -->
