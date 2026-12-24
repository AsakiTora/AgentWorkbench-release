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
- **CodeGraph (tùy chọn):** cho đồ thị hàm gọi nhau; cài ngay trong ứng dụng (cần npm).

## Tính năng nổi bật

- **Một màn hình cho mọi tác vụ:** hội thoại, tác vụ nền và phiên CLI mở ngoài Workbench của cùng project; chạy song song nhiều tác vụ.
- **Tự điều phối model theo loại việc:** chọn `agent:model` theo thứ tự ưu tiên trong `library/routing.json`, tự chuyển sang model kế tiếp khi hết hạn mức hoặc CLI chưa kết nối.
- **Vòng lặp harness:** lập kế hoạch → triển khai → review → test, có thể thêm agent review chéo.
- **Kiểm soát thay đổi:** xem diff, góp ý từng dòng, hoàn tác từng tệp đã sửa trong một lượt, chạy song song trong Git worktree riêng.
- **Thư viện dùng chung:** quy tắc, skill và MCP server cho nhiều project.
- **Công cụ Unity:** kiểm tra compile, chạy test, tự sửa lỗi, tra tham chiếu asset, xem báo cáo build.
- **Theo dõi hạn mức và chi phí:** hạn mức 5 giờ/tuần của CLI, token, cache và chi phí theo agent, model, project.

## Màn hình làm việc

### Thanh trên
Chọn project, chuyển nhanh project/worktree/tác vụ (`Ctrl+K`, có thể dán đường dẫn), đổi chế độ xem, xem hạn mức CLI, so sánh hai tác vụ cạnh nhau, bật khung Unity, mở Inspector, đổi giao diện sáng/tối, đặt lại bố cục và mở Cài đặt. Các khung có thể tách nổi, gắn lại, thu nhỏ hoặc phóng to.

### Tác vụ và hội thoại
- Danh sách tác vụ kèm trạng thái, lọc theo tên, nhánh hoặc CLI; tạo và gỡ Git worktree.
- Gửi lại, chạy lại với model khác, chép mã, đánh giá câu trả lời.
- **Rút bài học:** biến một phản hồi thành quy tắc dùng chung sau khi bạn duyệt.

### Ô lệnh
| Tùy chọn | Ý nghĩa |
| --- | --- |
| Chế độ | **Hỏi** (chỉ đọc), **Plan** (lập kế hoạch rồi chờ duyệt, hỗ trợ Auto, Claude, Codex) hoặc **Edit** (cho phép sửa tệp). |
| Agent, model, effort | **Tự điều phối (Auto)** hoặc một CLI cụ thể. |
| Tiết kiệm quota | **Eco**, **Balanced** hoặc **Max**. |
| Đính kèm | Ảnh, tệp, thư mục; gõ `@` để gắn file hoặc scene Unity. Ảnh có thể vẽ, đóng khung, ghi chữ trước khi gửi. |
| Lệnh `/` | Chọn skill, hoặc `/plan`, `/review`, `/diff`, `/compact`, `/clear`, `/fix`, `/worker`. |

Nhấn `Ctrl+Enter` để gửi; có nút dừng tác vụ đang chạy và tùy chọn nối tiếp phiên trước.

### Inspector
- **Diff:** tệp đã sửa, góp ý theo dòng, hoàn tác.
- **Timeline:** diễn biến từng bước, lọc trao đổi giữa agent và lỗi.
- **Context:** mức sử dụng ngữ cảnh do CLI báo.

### Pipeline
Ba cột **Đang thực thi**, **Chờ duyệt & Review** (chờ xác nhận, thất bại hoặc chưa đạt kiểm tra) và **Hoàn tất**.

### Mini HUD
Cửa sổ nhỏ hiển thị vòng hạn mức từng CLI, tốc độ tiêu thụ và các tác vụ đang chạy hoặc chờ duyệt.

## Công cụ Unity

Khung Unity dành cho project Unity. Phần cần Editor đang chạy dùng Unity CLI để kết nối.

- **Compile:** trạng thái Console trực tiếp, mở `Editor.log`, quét C# offline bằng Roslyn (lỗi và cảnh báo hiệu năng), có thể giới hạn theo thư mục trong `Assets/`.
- **Tự sửa lỗi biên dịch:** giao agent sửa, Recompile rồi kiểm tra lại.
- **Test:** chạy EditMode/PlayMode, đọc kết quả, gửi lỗi cho agent.
- **Ảnh:** so sánh ảnh trước/sau trong `Captures/`.
- **Tham chiếu & GUID:** tìm nơi dùng một asset, phát hiện GUID hỏng, lập chỉ mục MonoBehaviour/ScriptableObject.
- **Dự án:** phân tích asmdef, nhờ agent review thay đổi trong `ProjectSettings/` và `Packages/`.
- **Build:** build ở chế độ batch và đọc báo cáo dung lượng.

## Thành phố code

Xem project dạng 3D: khu code (càng cao càng nhiều class và hàm) và khu phụ thuộc Unity (càng cao càng nhiều nơi dùng). Tìm file, asset, class hoặc hàm; xem file nào dùng file nào; lọc asset không ai tham chiếu. Asset nạp bằng tên (`Resources.Load`, Addressables) cũng hiện là không ai tham chiếu, nên đừng xóa chỉ dựa vào bộ lọc.

Đồ thị hàm gọi nhau cần **CodeGraph**, chạy trên máy bạn, cài và lập chỉ mục ngay trong ứng dụng. Claude, Codex và OpenCode cũng tra cứu được chỉ mục này.

## Thư viện dùng chung

| Mục | Nội dung |
| --- | --- |
| Điều phối Model | Thứ tự model cho từng vai trò, điểm mạnh/yếu, đề xuất theo lịch sử hoặc phân phối lại bằng AI, sao lưu và khôi phục. |
| Quy tắc dùng chung | Đồng bộ vào `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`. |
| Thư viện Skill | Skill dùng chung, chọn bằng `/` trong khung chat. |
| Đồng bộ MCP | Đồng bộ MCP server dùng chung vào project. |
| Bản đồ code | Cài CodeGraph, lập chỉ mục, mở thành phố code. |

## Phân tích sử dụng

Token, tỷ lệ cache hit, số lượt chạy, chi phí quy đổi theo giá API so với phí thuê bao; xem theo ngày, 7, 30, 90 hoặc 365 ngày, lọc theo CLI. Có bảng kết quả theo vai trò và model, xuất lịch sử và xóa nhật ký cũ.

## Cài đặt

| Mục | Nội dung |
| --- | --- |
| Cài đặt chung | Thư mục dữ liệu, log, thư viện; giao diện; ngưỡng Auto-Compact; tự kiểm tra compile Unity; tự chọn skill; dùng plugin CLI; kiểm tra chéo; ngân sách token theo CLI. |
| Kết nối CLI | Bật/tắt từng CLI, tự nhận diện hoặc chọn tệp chạy, xem plugin/MCP của CLI. |
| Cập nhật CLI & Model | So phiên bản đang cài với bản mới nhất và cập nhật CLI. |
| Phản hồi | Gửi báo lỗi hoặc đề xuất; nội dung được gửi tới máy chủ phản hồi của dự án trên Cloudflare. |

## Dòng lệnh

Bộ cài kèm `agent-workbench.exe` cho terminal: menu chat, `run`, `history`, `stats`, `worktree`, `worker`, `codegraph`, `unity-assets`, `mcp-sync`. Xem đầy đủ bằng `agent-workbench.exe --help`.

## Góp ý & Báo lỗi

Gửi trực tiếp trong ứng dụng tại **Cài đặt → Phản hồi**.

## Giấy phép

Phát hành theo giấy phép [MIT](LICENSE).
