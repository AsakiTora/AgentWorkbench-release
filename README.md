<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/logos/lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="brand/logos/lockup-light.svg" />
    <img alt="Agent Workbench" src="brand/logos/lockup-light.svg" height="56" />
  </picture>
</p>

<p align="center">
  <strong>Nhiều CLI agent. Một không gian làm việc.</strong><br />
  Ứng dụng desktop cho Windows giúp điều phối các AI CLI agent theo project, dùng chung quy tắc/skill và theo dõi token cùng chi phí tại một chỗ.
</p>

<p align="center">
  <a href="https://github.com/AsakiTora/AgentWorkbench-release/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/AsakiTora/AgentWorkbench-release?style=flat-square&color=2563EB&label=download" /></a>
  <img alt="Platform: Windows x64" src="https://img.shields.io/badge/platform-Windows%2010%2F11%20(x64)-3355D1?style=flat-square" />
  <img alt="Desktop: Tauri 2" src="https://img.shields.io/badge/desktop-Tauri%202%20%2B%20React-24C8DB?style=flat-square" />
  <img alt="Core: Rust" src="https://img.shields.io/badge/core-Rust%202024-DEA584?style=flat-square" />
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-A6F0C9?style=flat-square" /></a>
</p>

<p align="center">
  <img alt="Agent Workbench Cover" src="brand/exports/cover-1200x630.png" width="760" />
</p>

---

**Agent Workbench** kết nối các CLI agent cài sẵn trên máy (**Codex**, **Claude Code**, **OpenCode**, **Antigravity**, **Gemini CLI**), tự động điều phối công việc theo điểm mạnh của từng model, theo dõi token/chi phí do CLI báo và chia sẻ chung một bộ quy tắc, skill, workflow, harness cho nhiều project.

> Repo này là kênh phát hành chính thức (Releases) của **Agent Workbench**.

## Tải về & Cài đặt

### Windows 10 / 11 (x64)

1. Mở trang **[Releases mới nhất](https://github.com/AsakiTora/AgentWorkbench-release/releases/latest)**.
2. Tải file cài đặt `AgentWorkbench-Setup-<phiên-bản>-win-x64.exe`.
3. Chạy file cài đặt và làm theo hướng dẫn — bộ cài đã đóng gói tự chứa (**self-contained**), **không cần cài Rust hay Node.js**. Riêng công cụ Unity cần [.NET 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0).

### Cập nhật lên bản mới

Bản Tauri (từ 2.0) chưa tự cập nhật chính ứng dụng: tải bộ cài mới nhất ở trang [Releases](https://github.com/AsakiTora/AgentWorkbench-release/releases/latest) rồi chạy. Mục **Cài đặt → Cập nhật CLI & Model** chỉ cập nhật các CLI agent.

## Yêu cầu hệ thống

- **Hệ điều hành:** Windows 10 / Windows 11 (64-bit)
- **CLI agent:** cài ít nhất một trong các CLI hỗ trợ (**Codex**, **Claude Code**, **OpenCode**, **Antigravity**, **Gemini CLI**).
- **CodeGraph (tùy chọn):** cần cho đồ thị hàm gọi nhau; cài ngay trong ứng dụng (dùng npm).

## Tính năng nổi bật

- **Một màn hình cho mọi tác vụ:** gộp chat, task nền và phiên CLI chạy ngoài Workbench của cùng project; chạy song song nhiều tác vụ.
- **Tự điều phối model theo loại việc:** tự chọn `agent:model` theo bảng ưu tiên trong `library/routing.json` và tự chuyển sang model kế tiếp khi hết hạn mức hoặc CLI chưa kết nối.
- **Task nền & review chéo:** tiếp tục chạy ngay cả khi đóng cửa sổ, hỗ trợ gắn thêm agent review độc lập.
- **Thư viện dùng chung cho nhiều project:** đồng bộ `rules/` vào `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` và chọn `skills/`, `workflows/`, `harness/` trực tiếp trước khi gửi.
- **Công cụ cho dev Unity:** không gian Unity riêng khi mở project Unity, có trình biên dịch Roslyn chạy offline để kiểm tra lỗi compile mà không cần mở Unity Editor.
- **Tự sửa lỗi compile Unity:** đọc lỗi CS, giao agent sửa, Recompile rồi kiểm tra lại.
- **Thành phố code & phụ thuộc Unity:** xem project dạng 3D, tra file/hàm liên quan và asset Unity nào tham chiếu asset nào.
- **Vòng lặp harness:** lập kế hoạch → triển khai → review → test, có bảng Pipeline để theo dõi tác vụ cần xem lại.
- **Đính kèm & xem ảnh:** gửi ảnh, tệp, thư mục kèm prompt; vẽ và ghi chú lên ảnh trước khi gửi.
- **Theo dõi mức tiêu thụ & cập nhật CLI:** thống kê token vào/ra/cache và chi phí theo ngày, 7 ngày, 30 ngày, theo agent/model/project; kiểm tra và cập nhật phiên bản các CLI ngay trong ứng dụng.

## Ứng dụng desktop

### Màn hình chính

- **Thanh trên:** chọn project (danh sách project gần đây hoặc **Mở…**), trạng thái CLI, token và chi phí trong ngày, thông báo bản cập nhật, nút **Cài đặt**.
- **Cột Tác vụ:** gộp chat, task nền và phiên CLI mở ngoài Workbench của project. Chấm màu cho biết trạng thái. Lọc **Đang chạy** để chỉ xem việc đang làm. Nhiều tác vụ có thể chạy cùng lúc.
- **Giữa:** nội dung của tác vụ đang chọn. Ô nhập ở dưới có **Chat** hoặc **Task nền** (chạy tiếp khi đóng cửa sổ, có thể thêm agent review), chọn agent (**Tự điều phối** hoặc một CLI cụ thể), model, effort, **Skill** và **Cho phép sửa file** khi tự điều phối. Nhấn `Ctrl+Enter` để gửi.
- **Chi tiết** (bật/tắt được): trạng thái, token vào/ra/cache, chi phí CLI báo, từng bước, diễn biến điều phối (kèm lý do chọn model) và phân bổ ngữ cảnh.

### Cài đặt

| Mục | Nội dung |
| --- | --- |
| Chung | Thư mục dữ liệu, thư mục log, thư viện dùng chung. |
| Kết nối CLI | Bật/tắt từng CLI, chọn file chạy hoặc tự nhận diện. |
| MCP & Plugin | Quản lý MCP server và plugin của các CLI. |
| Môi trường & Python | Cấu hình Python và thư mục script dùng chung. |
| Cập nhật | Kiểm tra & cập nhật các CLI ngay trong ứng dụng. |
| Điều phối model | Thứ tự model cho từng loại việc, kèm điểm mạnh/yếu (`library/routing.json`). |
| Thư viện dùng chung | Quy tắc, skill, workflow, harness; đồng bộ quy tắc vào project. |
| Mức tiêu thụ | Theo ngày, 7 hoặc 30 ngày: theo agent và model, theo project, các bước gần đây. |
| Công cụ CLI | Chạy công cụ dòng lệnh khác (ví dụ Unity CLI) trong project. |
| Góp ý & Phản hồi | Gửi báo lỗi, đề xuất tính năng hoặc đánh giá trải nghiệm trực tiếp cho đội phát triển. |

## Góp ý & Báo lỗi

Bạn có thể gửi góp ý hoặc báo lỗi trực tiếp trong ứng dụng tại **Cài đặt → Góp ý & Phản hồi**.

## Giấy phép

Phát hành theo giấy phép [MIT](LICENSE).
