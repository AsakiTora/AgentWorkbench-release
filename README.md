<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/logos/lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="brand/logos/lockup-light.svg" />
    <img alt="Agent Workbench" src="brand/logos/lockup-light.svg" height="56" />
  </picture>
</p>

<p align="center">
  <strong>Nhiều CLI agent. Một không gian làm việc.</strong><br />
  Ứng dụng desktop cho Windows (và Linux) giúp điều phối các AI CLI agent theo project, dùng chung quy tắc/skill và theo dõi token cùng chi phí tại một chỗ.
</p>

<p align="center">
  <img alt="Platform: Windows & Linux" src="https://img.shields.io/badge/platform-Windows%2010%2F11%20%7C%20Linux-3355D1?style=flat-square" />
  <img alt="Desktop: Avalonia .NET 10" src="https://img.shields.io/badge/desktop-Avalonia%20(.NET%2010)-512BD4?style=flat-square" />
  <img alt="Core: Rust" src="https://img.shields.io/badge/core-Rust%202024-DEA584?style=flat-square" />
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-A6F0C9?style=flat-square" /></a>
</p>

<p align="center">
  <img alt="Agent Workbench Cover" src="brand/exports/cover-1200x630.png" width="760" />
</p>

---

**Agent Workbench** kết nối các CLI agent cài sẵn trên máy (**Codex**, **Claude Code**, **OpenCode**, **Antigravity**, **Gemini CLI**), tự động điều phối công việc theo điểm mạnh của từng model, theo dõi token/chi phí do CLI báo và chia sẻ chung một bộ quy tắc, skill, workflow, harness cho nhiều project.

- Tài liệu thiết kế và tiêu chí nghiệm thu: [spec.md](spec.md)
- Phạm vi từng giai đoạn: [Plans.md](Plans.md)
- Bộ nhận diện thương hiệu: [brand/README.md](brand/README.md)

## Tính năng nổi bật

- **Một màn hình cho mọi tác vụ:** gộp chat, task nền và phiên CLI chạy ngoài Workbench của cùng project; chạy song song nhiều tác vụ.
- **Tự điều phối model theo loại việc:** tự chọn `agent:model` theo bảng ưu tiên trong `library/routing.json` và tự chuyển sang model kế tiếp khi hết hạn mức hoặc CLI chưa kết nối.
- **Task nền & review chéo:** tiếp tục chạy ngay cả khi đóng cửa sổ, hỗ trợ gắn thêm agent review độc lập.
- **Thư viện dùng chung cho nhiều project:** đồng bộ `rules/` vào `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` và chọn `skills/`, `workflows/`, `harness/` trực tiếp trước khi gửi.
- **Theo dõi mức tiêu thụ & cập nhật CLI:** thống kê token vào/ra/cache và chi phí theo ngày, 7 ngày, 30 ngày, theo agent/model/project; kiểm tra và cập nhật phiên bản các CLI ngay trong ứng dụng.

## Yêu cầu hệ thống

### Windows (mục tiêu chính)
- **Hệ điều hành:** Windows 10 / Windows 11 (x64)
- **Runtime để chạy bản build desktop:** [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0)
- **Để build từ mã nguồn:**
  - [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
  - [Rust toolchain](https://rustup.rs/) (`cargo`, edition 2024)
  - PowerShell (`pwsh` hoặc Windows PowerShell)
- **CLI agent:** cài ít nhất một trong các CLI hỗ trợ (Codex, Claude Code, OpenCode, Antigravity, Gemini CLI).

### Linux
- **Để build từ mã nguồn:** .NET 10 SDK và Rust toolchain (`cargo`). Bản build Linux được đóng gói tự chứa (self-contained) kèm .NET.

## Cài đặt & Build

### Windows

Clone repo và chạy script build desktop:

```powershell
git clone https://github.com/AsakiTora/AgentWorkbench.git
cd AgentWorkbench
powershell -NoProfile -ExecutionPolicy Bypass -File ".\Build Desktop.ps1"
```

*(Hoặc dùng PowerShell 7: `pwsh -NoProfile -File './Build Desktop.ps1'`.)*

Script sẽ build phần lõi Rust (`target/release/agent-workbench.exe`), publish ứng dụng Avalonia vào `bin/desktop-<phiên-bản>/Agent Workbench.exe` và tạo shortcut **Agent Workbench.lnk** ngay tại thư mục gốc.

Để mở ứng dụng:
- Nhấp đúp **Agent Workbench.lnk**, hoặc
- Chạy **Start Agent Workbench.cmd** (tự ưu tiên mở bản desktop, nếu chưa build desktop sẽ mở menu terminal).

### Linux

```bash
git clone https://github.com/AsakiTora/AgentWorkbench.git
cd AgentWorkbench
./build.sh
```

Sau khi build xong, mở `bin/desktop-<phiên-bản>/Agent Workbench` hoặc file **Agent Workbench.desktop** do script tạo.

## Ứng dụng desktop

Giao diện Avalonia (.NET 10) gọi phần lõi Rust cho toàn bộ thao tác với CLI.

### Màn hình chính

- **Thanh trên:** chọn project (danh sách project gần đây hoặc **Mở…**), trạng thái CLI, token và chi phí trong ngày, thông báo bản cập nhật CLI, nút **Cài đặt**.
- **Cột Tác vụ:** gộp chat, task nền và phiên CLI mở ngoài Workbench của project. Chấm màu cho biết trạng thái. Lọc **Đang chạy** để chỉ xem việc đang làm. Nhiều tác vụ có thể chạy cùng lúc.
- **Giữa:** nội dung của tác vụ đang chọn. Ô nhập ở dưới có **Chat** hoặc **Task nền** (chạy tiếp khi đóng cửa sổ, có thể thêm agent review), chọn agent (**Tự điều phối** hoặc một CLI cụ thể), model, effort, **Skill** và **Cho phép sửa file** khi tự điều phối. Gửi tiếp trong một tác vụ đã xong sẽ nối vào phiên của CLI nếu có, nếu không sẽ dùng các tin nhắn gần nhất làm ngữ cảnh. Nhấn `Ctrl+Enter` để gửi.
- **Chi tiết** (bật/tắt được): trạng thái, token vào/ra/cache, chi phí CLI báo, từng bước, diễn biến điều phối (kèm lý do chọn model) và phân bổ ngữ cảnh của phiên Claude.

### Cài đặt

| Mục | Nội dung |
| --- | --- |
| Chung | Thư mục dữ liệu, thư mục log, thư viện dùng chung. |
| Kết nối CLI | Bật/tắt từng CLI, chọn file chạy hoặc tự nhận diện. |
| Cập nhật | Phiên bản trên máy so với bản hãng công bố; cập nhật khi bấm; tóm tắt thay đổi bằng AI khi cần. |
| Điều phối model | Thứ tự model cho từng loại việc, kèm điểm mạnh/yếu (`library/routing.json`). |
| Thư viện dùng chung | Quy tắc, skill, workflow, harness; đồng bộ quy tắc vào project. |
| Mức tiêu thụ | Theo ngày, 7 hoặc 30 ngày: theo agent và model, theo project, các bước gần đây. |
| Công cụ CLI | Chạy công cụ dòng lệnh khác (ví dụ Unity CLI) trong project. |

### Thư viện dùng chung

Thư mục `library/` gồm:

- `rules/`: `common.md` áp dụng cho mọi agent, cộng thêm `claude.md`, `agents.md` (Codex, OpenCode, Antigravity) hoặc `gemini.md`. **Đồng bộ quy tắc** ghi chúng vào `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` của project trong khối giữa `<!-- agent-workbench:rules:start -->` và `<!-- agent-workbench:rules:end -->`. Phần còn lại của file được giữ nguyên, nên CLI chạy ngoài Workbench cũng nhận cùng quy tắc.
- `skills/`, `workflows/`, `harness/`: chọn qua nút **Skill** trước khi gửi. Lượt chạy từ Workbench chỉ dùng skill của thư viện:
  - Claude Code chạy với `--disable-slash-commands`.
  - OpenCode tắt nạp skill từ thư mục Claude và thư mục ngoài.
  - Prompt cho mọi agent đều nhắc không dùng skill nào khác.
- `routing.json`: bảng điều phối. Mỗi loại việc (phân loại, chat, tra cứu, kiến trúc, lập kế hoạch, triển khai…) có một danh sách `agent:model` theo thứ tự ưu tiên. Model hết hạn mức hoặc chưa kết nối sẽ bị bỏ qua để chuyển sang model kế tiếp.

## Terminal CLI

Mở trực tiếp `target\release\agent-workbench.exe` để dùng menu terminal. Chọn **0** để thoát hoặc nhập `/exit` để trở lại menu từ cửa sổ chat.

Ví dụ lệnh PowerShell:

```powershell
cargo build --locked
$app = '.\target\debug\agent-workbench.exe'
& $app discover
& $app discover --all
& $app models codex
& $app catalog 'C:\Projects\MyApp'
& $app run --project . --agent codex --reviewer claude --prompt 'Phác thảo các bước kiểm tra một thay đổi README.'
& $app chat --project . --agent gemini
```

- `discover --all` liệt kê các tệp chương trình trên `PATH`. Adapter hội thoại hỗ trợ Codex, Claude Code, OpenCode, Gemini CLI và Antigravity.
- `rules <project> --library library [--sync]` xem hoặc ghi quy tắc dùng chung vào project.
- `models antigravity --details` in ID và tên hiển thị do Antigravity CLI trả về.
- `--model` và `--reviewer-model` nhận tên hoặc alias do CLI đó hỗ trợ.
- Nếu CLI cài ở vị trí khác, đặt biến môi trường `AGENT_WORKBENCH_<AGENT>_EXE` (ví dụ `AGENT_WORKBENCH_OPENCODE_EXE`) trỏ tới đường dẫn tuyệt đối của file thực thi. Trên Linux, ngoài `PATH`, Workbench còn tự tìm trong `~/.local/bin`, `~/.opencode/bin`, `~/.npm-global/bin`, `~/.bun/bin`.
- `catalog` đọc skill dự án và tài liệu quy trình. Thêm thư mục chứa skill bằng `--skill-root`. Chọn skill cụ thể bằng `run --skill path\to\SKILL.md` (lặp lại tham số để chọn nhiều skill). Chỉ chọn skill từ nguồn tin cậy vì nội dung được gửi cho CLI agent cùng prompt.

## Plugin và MCP

```powershell
& $app inventory plugins claude --project .
& $app inventory mcp codex --project .
& $app update --help
```

- `update claude <plugin-id>` cập nhật plugin đã chọn qua Claude Code.
- `update gemini <extension-name>` dùng hệ thống extension của Gemini.
- `update codex <marketplace-name>` làm mới nguồn Git marketplace do Codex quản lý.

Tham khảo tài liệu hợp đồng CLI: [Codex CLI](https://learn.chatgpt.com/docs/developer-commands?surface=cli) · [Claude Code CLI](https://code.claude.com/docs/en/cli-reference) · [Gemini CLI](https://geminicli.com/docs/cli/cli-reference/).

## Tiến độ, dữ liệu và chấm điểm

```powershell
& $app --data-dir C:\WorkbenchData --log-dir C:\WorkbenchLogs history
& $app --data-dir C:\WorkbenchData --log-dir C:\WorkbenchLogs rate <run-id> 4
& $app --data-dir C:\WorkbenchData --log-dir C:\WorkbenchLogs stats
```

Các lệnh chạy và chat in mã run, vai trò, model được yêu cầu và thời lượng. Mỗi bước có một JSON metadata. Cột tiền trong `stats` chỉ cộng giá trị CLI báo và ghi tỷ lệ có dữ liệu; model mặc định của CLI được ghi là `null` nếu chưa biết tên cụ thể.

## Cấu trúc thư mục

```text
AgentWorkbench/
├── src/                  # Lõi Rust (agent adapters, routing, sessions, cost, CLI)
├── desktop/              # Ứng dụng desktop Avalonia (.NET 10)
├── library/              # Thư viện dùng chung (rules, skills, workflows, harness, routing.json)
├── brand/                # Logo, icon Windows (.ico/.png), ảnh bìa và guideline
├── production/           # Feature maps và tài liệu sản phẩm
├── Build Desktop.ps1     # Script build & đóng gói cho Windows
├── Start Agent Workbench.cmd
├── build.sh              # Script build self-contained cho Linux
├── Cargo.toml            # Manifest phần lõi Rust
└── LICENSE               # Giấy phép MIT
```

## Giấy phép

Phát hành theo giấy phép [MIT](LICENSE).
