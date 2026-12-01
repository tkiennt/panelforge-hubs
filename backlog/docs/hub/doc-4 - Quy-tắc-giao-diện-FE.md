---
id: doc-4
title: Quy tắc giao diện FE
type: guide
created_date: '2026-11-29T14:42:37Z'
tags:
  - hub
  - frontend
  - ui
---
> Bản rút gọn từ hub commit `43ed10f` (2026-11-29). Nguồn: `spec/DESIGN_RULES.md`, `standards/SYSTEM_DEFINITIONS_AND_COMPONENT_IMMUTABILITY.md`, `.agents/AGENTS.md`. Nếu khác hub thì theo hub. TASK-7 và TASK-8 đọc thêm `.agy-briefs/studio-ui-common.md`.

## Màu và chữ
- Nền trang `bg-[#FAF9F5]` hoặc `bg-stone-50`, thẻ `bg-white`, viền `border-stone-200/80`. Không dùng `gray-*` hoặc `slate-*`.
- Cam: hành động chính. Tím: AI và Bible. Emerald: đã duyệt hoặc xong. Amber: chờ duyệt hoặc cảnh báo. Rose: lỗi hoặc cần sửa. Blue: đang làm. Stone: trung tính.
- Chữ nhỏ nhất `text-xs` (12px). Chữ phụ `text-stone-500`, không nhạt hơn mức dễ đọc.
- Chỉ dùng icon Lucide. Sparkles chỉ dùng cho tính năng AI thật.
- Không số liệu giả, gradient, glow hoặc đoạn giải thích thừa.

## Component dùng chung
- Dùng primitive ở `src/shared/ui/` trước: `PageHeader`, `SectionHeader`, `Card`, `Button`, `Badge`, `StatusBadge`, `Tabs`, `Modal`, `Drawer`, `ConfirmDialog`, `Alert`, `EmptyState`, `Skeleton`, `ProgressBar`... Kiểm tra component có trên nhánh trước khi import.
- Không tạo component trùng hoặc thêm thư mục UI chung khác.
- Thiếu biến thể thì thêm prop tuỳ chọn có mặc định vào primitive. Không đổi hành vi mặc định của màn cũ.
- `className` truyền vào primitive chỉ để chỉnh bố cục, không đổi màu, viền hoặc cỡ chữ.
- Trạng thái nghiệp vụ lấy màu từ `src/shared/lib/statusTone.ts`. Trạng thái mới phải có khoá i18n vi và en.
- Riêng các widget dashboard của TASK-7 và TASK-8: lấy màu từ `src/shared/ui/dashboard/statusTokens.ts` theo `studio-ui-common.md`.

## Sidebar
- Giữ 4 theme `paper`, `ink`, `ocean`, `plum` và bộ chuyển theme, kể cả khi merge.
- Trong `.pf-sidebar` dùng biến `--sb-*` và class `pf-sb-*`. Không đặt màu cố định như `bg-white` hoặc `text-stone-900`.

## Dữ liệu, quyền và i18n
- Gọi API qua `src/services/*.service.ts`, không gọi axios trong component.
- Không tự đặt tên trường DTO, không tự thêm vai trò, trạng thái hoặc quyền. Backend quyết định quyền.
- Vai trò cấp Studio: Producer, Member. Cấp Series: Producer, Writer, Artist, Letterer, Editor. Ngoài ra có Admin, Publisher, Reader.
- Điều kiện backend dùng để chặn duyệt thì giao diện phải khoá nút và hiện lý do trước (BR-36.5).
- Mọi chuỗi giao diện có đủ `src/locales/vi` và `src/locales/en`. Sửa locales thì chạy `npm run i18n:check`.
