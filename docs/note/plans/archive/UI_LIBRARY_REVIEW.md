# Chọn thư viện UI cho PanelForge FE

> **Đã lưu trữ 2026-12-25.** Đã làm xong, giữ để tra cứu.

> **Yêu cầu:** Kiên, 2026-12-23: tìm thư viện UI hợp với giao diện hiện có, làm song song với việc gỡ Lucian (plan [35](35_LUCIAN_REMOVAL_PLAN.md)).
> **Liên quan:** plan [33](../33_V3_UI_REDESIGN_PLAN.md) RDS-Q6 (dùng Radix hay React Aria cho phần lõi của Menu/Popover/Tooltip/Select), RDS-S2, RDS-05; plan 35 LQ-2.
> **Trạng thái:** Kiên chốt 2026-12-23: Base UI, UL-1..4 theo khuyến nghị (§5). Chưa cài gói nào; đưa vào sau LUC-4.

## 1. FE cần gì

- **Bản sắc tự có, phẳng:** nền trắng `--studio-canvas`, viền 1px, không bóng, không blur, mực cam, font Inter, chữ ≥ 12px (DESIGN_RULES, IDENTITY_REVIEW). Vì vậy **không dùng bộ có sẵn style** (MUI, Mantine, Chakra, Ant, HeroUI): bộ nào cũng mang theme riêng, đè lên sẽ tốn hơn tự viết.
- **Stack:** React 19, Tailwind v4 (`@theme`), token `studio-*`, Lucide. Đã có `@floating-ui/react` (chưa dùng), `motion`, `clsx`, `tailwind-merge`.
- **Đã có sẵn trong `shared/ui`:** Button, Badge, Alert, Field/Input, Modal, Drawer, ConfirmDialog, Tabs, Toast, DataTable, Skeleton, EmptyState, ProgressBar, Pagination, Sidebar. Phần này giữ nguyên, không cần thư viện.
- **Đang thiếu, khó làm đúng a11y nếu tự viết:** Popover, Menu (dropdown/context), Select tự vẽ (có dòng phụ, huy hiệu), Combobox (tìm thành viên, chương), Tooltip. Phần nào cũng cần focus trap, điều hướng bằng phím, định vị, ARIA. Đây là chỗ thật sự cần thư viện.

Kết luận: cần một **thư viện headless** (chỉ hành vi, không style), bọc vào `shared/ui` và style bằng token của mình.

## 2. Ứng viên

| | Base UI (`@base-ui/react`) | Radix (`radix-ui`) | React Aria Components | Ark UI | Tự làm: `popover` gốc + `@floating-ui/react` |
|---|---|---|---|---|---|
| Kiểu | Headless, component | Headless, component | Headless, component + hook | Headless, máy trạng thái Zag | Tự viết |
| Giấy phép | MIT | MIT | Apache-2.0 | MIT | — |
| Bảo trì | Đội làm Radix + MUI + Floating UI, bản 1.0 cuối 2025; shadcn/ui lấy làm mặc định từ 7/2026 | WorkOS; nhịp phát hành chậm lại từ 2024–2025, vẫn có bản vá | Adobe, rất đều | Chakra team | Mình tự giữ |
| Có Combobox/Autocomplete | Có | Không (phải ghép) | Có | Có | Phải tự viết |
| a11y, i18n | Tốt | Tốt | Tốt nhất (đọc màn hình, phím, RTL, ngày giờ theo locale) | Tốt | Phụ thuộc người viết |
| Hợp Tailwind v4 | Style qua `className`, thuộc tính `data-*` | `data-state` | `className` hàm theo state + plugin Tailwind | `data-*` | Toàn quyền |
| Gói thêm | 1 | 1 | 1 (nặng nhất) | 1 | 0 |
| Định vị nổi | Dùng Floating UI bên trong | Floating UI bên trong | Tự viết | Floating UI | Floating UI |

Nguồn đọc ở §6. Số liệu ngày tháng lấy từ changelog shadcn/ui và bài so sánh; nên xem lại docs chính thức trước khi cài.

## 3. Khuyến nghị: Base UI

**Chọn `@base-ui/react` làm phần lõi cho Popover, Menu, Select, Combobox, Tooltip**, bọc thành primitive trong `shared/ui` với props của mình (đúng mô hình adapter RDS-05). Lý do:

1. **Có đủ phần FE đang thiếu,** kể cả Combobox. Radix không có Combobox, nên chọn Radix vẫn phải tự ghép phần này.
2. **Được bảo trì tích cực,** hệ sinh thái đang dồn về đây (shadcn/ui mặc định Base UI). Radix chậm lại, rủi ro dài hạn cao hơn.
3. **Không mang style,** nên bản sắc phẳng giữ nguyên; style bằng `data-*` + token `studio-*` như các primitive hiện có.
4. **Nhẹ hơn React Aria** và API dạng component giống Radix, đọc quen. React Aria mạnh hơn về i18n ngày giờ, nhưng FE chưa có date picker hay luồng phức tạp cần tới mức đó.
5. **Dùng Floating UI bên trong,** nên quyết định LQ-2 (định vị bằng Floating UI) không mâu thuẫn.

**Không chọn:** bộ có style (lý do ở §1); shadcn/ui như một bộ hoàn chỉnh. shadcn chỉ là code copy vào repo, theme mặc định xám và có bóng, trái với DESIGN_RULES. Có thể dùng `shadcn` (base Base UI) làm **mẫu tham khảo** cách ghép, không cài nguyên khối.

**Phương án dự phòng:** React Aria Components, nếu sau này có date/time picker, lịch phát hành theo locale, hay nhu cầu a11y khắt khe hơn.

## 4. Gắn với việc đang chạy

- **LUC-2 (TASK-96.3)** đang tự viết `Popover` bằng `popover` gốc + `@floating-ui/react` (LQ-2). Giữ nguyên API đó; nếu Kiên chọn Base UI thì chỉ thay phần ruột của `Popover`, `ChapterSwitcher` và `NotificationBell` không phải sửa.
  - API đã làm ở nhánh `feature/luc-2-fe` (commit `94568cd8`), các props:
    - `trigger(props, { open })` và `children` (node, hoặc hàm `({ open, close })`).
    - `open?` và `onOpenChange?`; `open` có thể truyền vào để điều khiển từ ngoài hoặc để Popover tự giữ.
    - `placement?`: kiểu riêng `top|bottom|left|right` kèm `-start`/`-end`, mặc định `bottom-start`. `offset?` mặc định 6.
    - `initialFocusRef?`, `className?`, `role?`, `aria-label?`, `data-testid?`, `onKeyDown?`.

    Ruột hiện tại là `popover="auto"` cộng `useFloating`. Khi chuyển sang Base UI chỉ thay phần ruột này.
- **LUC-3** đã đổi `LucianPanelSelect` thành `PanelSelect`. Khi có Base UI, `PanelSelect` và `MemberSelect` chuyển sang `Select`/`Combobox` của Base UI.
- **Plan 33:** chọn Base UI thì RDS-Q6 đóng; RDS-S2 (Menu/Popover/Tooltip) và RDS-05 làm trên Base UI.

## 5. Quyết định (Kiên chốt 2026-12-23)

Chốt: UL-1 Base UI · UL-2 chỉ Popover/Menu/Select/Combobox/Tooltip · UL-3 sau LUC-4 · UL-4 cập nhật RDS-Q6.

| ID | Câu hỏi | Lựa chọn | Khuyến nghị (đã chốt) |
|---|---|---|---|
| UL-1 | Thư viện headless | Base UI · React Aria · Radix · không dùng, tự làm | **Base UI** |
| UL-2 | Phạm vi dùng | Chỉ Popover/Menu/Select/Combobox/Tooltip · thay cả Modal/Drawer/Tabs hiện có | **Chỉ năm loại đang thiếu.** Modal, Drawer, Tabs đã chạy, có test; chuyển sau khi có lý do |
| UL-3 | Thời điểm | Sau LUC-4 · ngay trong LUC-2 | **Sau LUC-4,** để không đổi cùng lúc hai lớp; LUC-2 vẫn xong với Floating UI |
| UL-4 | Cập nhật RDS-Q6 ở plan 33 thành "Base UI" | Có · Không | **Có**, khi Kiên chốt UL-1 |

- 2026-12-23 · TASK-90.36 · FE `feature/base-ui-fe` (03c4a43c..6a15820d, chưa merge): `@base-ui/react` 1.10.0; `Popover` đổi ruột sang Base UI, giữ API; thêm `Menu`, `SelectMenu` (tên khác vì Field đã có `Select` gốc), `Combobox`, `Tooltip`; lớp nổi tự portal vào `<dialog>` đang mở; `PanelSelect` dùng `SelectMenu`, `MemberSelect` dùng `Combobox`. Bundle +60,6 KB gzip (chunk `index` +151 KB thô). `@floating-ui/react` không còn file nào dùng.

## 6. Nguồn

- shadcn/ui changelog: [Base UI (1/2026)](https://ui.shadcn.com/docs/changelog/2026-01-base-ui), [Base UI mặc định (7/2026)](https://ui.shadcn.com/docs/changelog/2026-07-base-ui-default), [React Aria (7/2026)](https://ui.shadcn.com/docs/changelog/2026-07-react-aria)
- [Base UI vs React Aria Components (Untitled UI)](https://www.untitledui.com/blog/base-ui-vs-react-aria)
- [Headless UI alternatives: Radix vs React Aria vs Ark UI vs Base UI (LogRocket)](https://blog.logrocket.com/headless-ui-alternatives/)
- [Bàn về tương lai Radix (DEV Community)](https://dev.to/mashuktamim/is-your-shadcn-ui-project-at-risk-a-deep-dive-into-radixs-future-45ei)
- [radix-ui/primitives trên GitHub](https://github.com/radix-ui/primitives)
