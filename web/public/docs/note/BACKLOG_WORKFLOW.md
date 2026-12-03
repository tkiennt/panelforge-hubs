# Backlog.md SSOT và quy trình đồng bộ nhóm

## 1. Vị trí chuẩn

Backlog duy nhất của PanelForge nằm tại:

```text
SEP490/panelforge-hub/backlog/
```

Thư mục này được version-control trong repository `panelforge-hubs`. Không tạo `SEP490/backlog/` hoặc backlog riêng trong Backend, Frontend, Mobile và agent worktree.

## 2. Quy tắc bắt buộc cho AI Agent

1. Đầu phiên, liệt kê Backlog resources và đọc resource đầu tiên `backlog://workflow/overview`.
2. Nếu client không hỗ trợ resources, gọi `backlog.get_backlog_instructions()` với `instruction: overview`.
3. Tìm task hiện có trước khi tạo mới.
4. Đọc guide tương ứng trước khi tạo (`task-creation`), thực thi (`task-execution`) hoặc hoàn tất (`task-finalization`).
5. Chỉ dùng Backlog MCP/CLI. Không sửa trực tiếp Markdown trong `backlog/` vì có thể làm sai metadata, quan hệ task và lịch sử.
6. Mọi lệnh phải dùng project root/cwd là `panelforge-hub`.

## 3. Cấu hình MCP

Khi mở riêng repo `panelforge-hub`, dùng file `.mcp.json` trong repo.

Khi mở workspace cha `SEP490`, cấu hình server Backlog ở root workspace và trỏ cwd vào hub:

```json
{
  "mcpServers": {
    "backlog": {
      "command": "npx",
      "args": ["-y", "backlog.md", "mcp", "start", "--cwd", "panelforge-hub"]
    }
  }
}
```

Nếu client yêu cầu đường dẫn tuyệt đối, thay `panelforge-hub` bằng đường dẫn tuyệt đối tới repo hub trên máy đó. Khởi động lại MCP client sau khi đổi cấu hình.

## 4. Git workflow

- Các file cần commit: `backlog/config.yml`, `backlog/tasks/`, `backlog/drafts/`, `backlog/docs/`, `backlog/decisions/`, `backlog/milestones/` và `backlog/archive/` khi có dữ liệu.
- `backlog/.locks/` là dữ liệu runtime và bị ignore.
- Commit task thay đổi cùng commit triển khai tương ứng khi hợp lý; thay đổi điều phối độc lập dùng scope `tracker` hoặc `config`.
- Không push trực tiếp lên `main` hoặc `stg`. Push nhánh làm việc chỉ khi hoàn thành module lớn hoặc user yêu cầu trực tiếp.
- Trước khi push, kiểm tra `git status` để không đưa file ngoài phạm vi vào commit.

## 5. Kiểm tra nhanh sau khi clone/pull

```powershell
Test-Path panelforge-hub/backlog/config.yml
Get-ChildItem panelforge-hub/backlog/tasks -File | Measure-Object
```

Sau đó mở Backlog MCP và chạy tìm kiếm có giới hạn để xác nhận task đọc được.
