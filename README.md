# TMS Requirements Management

Repository quản lý yêu cầu hệ thống TMS bằng GitHub Issues, Milestones, Projects và GitHub Actions.

## Quy ước phân loại
- **NEED**: nhu cầu/yêu cầu nghiệp vụ.
- **FEAT**: Epic/tính năng.
- **UC**: Use Case thuộc một FEAT.
- **FURPS+**: Functionality, Usability, Reliability, Performance, Supportability và các ràng buộc bổ sung.

## Issue templates
Chọn mẫu NEED, FEAT, UC hoặc BUG trong mục New issue. Mỗi UC phải ghi tham chiếu FEAT cha, ví dụ `Part of #12`.

## Traceability
Trong body của mỗi FEAT, duy trì task list liên kết đến UC con:
- [ ] #<issue-number> - UC: tên use case

Trong mỗi UC, ghi `Part of #<số-issue-FEAT>`.

Workflow **Check Traceability** chạy hàng tuần vào thứ Hai và có thể chạy thủ công tại Actions.

## Labels cần tạo
- Loại: `need`, `feat`, `use-case`
- Ưu tiên: `priority-high`, `priority-medium`, `priority-low`
- Trạng thái: `status-todo`, `status-in-progress`, `status-done`
- FURPS+: `furps-functionality`, `furps-usability`, `furps-reliability`, `furps-performance`, `furps-supportability`, `furps-plus`

## Milestones cần tạo
1. Phase 1 - Foundation & Core Requirements
2. Phase 2 - Main TMS Workflows
3. Phase 3 - Integration, Reporting & Release

## Project Kanban cần cấu hình
Tạo GitHub Project dạng Board với 6 cột: **Backlog**, **Ready**, **In Progress**, **In Review**, **Testing**, **Done**. Thêm toàn bộ Issues vào board.

Trong Project settings → Workflows:
- Auto-add to project: lọc repository này với label `use-case`.
- Item closed → Move to Done.

> Ghi chú: Tạo Labels, Milestones, GitHub Projects và Project Workflows không được hỗ trợ bởi quyền/API connector hiện tại; các mục trên được liệt kê để cấu hình thủ công.
