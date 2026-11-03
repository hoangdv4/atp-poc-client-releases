# Automated Deployment — bản phát hành

Repo này **chỉ chứa bản phát hành** của tool Automated Deployment (nâng cấp, đẩy cấu hình, chạy ATP cho thiết bị Juniper/Huawei). Mã nguồn nằm ở repo riêng, không công khai.

## Cài đặt

1. Vào [Releases](../../releases), tải `atp-client-{version}-setup.exe` của bản mới nhất.
2. (Nên làm) Kiểm sha256 so với file `.sha256` cùng tên:
   ```powershell
   Get-FileHash .\atp-client-X.Y.Z-setup.exe -Algorithm SHA256
   ```
3. Chạy `setup.exe` và làm theo trình cài (tiếng Anh). Cần quyền Administrator.

Bộ cài làm những việc sau:

- Cài chương trình vào `C:\Program Files\Automated Deployment`, tạo lối tắt trong Start Menu (lối tắt ngoài Desktop thì tùy chọn).
- Kiểm **Npcap**, cần để dò card mạng và cho nhánh ZTP. Máy chưa có Npcap thì bộ cài mở trang [npcap.com](https://npcap.com) để tải và cài. Mỗi lần mở, tool cũng kiểm lại Npcap.

Tool **luôn chạy quyền Administrator**, vì cả nhánh Console lẫn ZTP đều phải đổi IP card mạng. Tool luôn hiện nguyên lệnh `netsh` và chờ kỹ sư đồng ý trước khi đổi.

## Dữ liệu và cập nhật

- `config.json` và thư mục `data/` (cache kịch bản, kết quả, hàng đợi) nằm ở `%LOCALAPPDATA%\Automated Deployment`, theo từng user Windows.
- Khi có bản mới, tool báo trên giao diện:
  1. Bấm **Tải về**: tool tải `setup.exe` và kiểm sha256.
  2. Bấm **Cài đặt**: tool chạy bộ cài mới rồi tự mở lại.
- Cập nhật hay gỡ cài đặt đều **giữ nguyên** `config.json` và `data/`.

## Quy ước phát hành

| Mục | Quy ước |
|---|---|
| Tag | `vMAJOR.MINOR.PATCH` |
| Asset | `atp-client-{version}-setup.exe` và `atp-client-{version}-setup.exe.sha256` |
| Build | Tự động trên GitHub Actions (máy Windows sạch), mỗi bản ứng với một tag cùng tên ở repo mã nguồn |

Bộ cài và chương trình chưa ký số. Khi tải bằng trình duyệt hoặc chạy lần đầu, Windows SmartScreen có thể chặn: bấm "More info" → "Run anyway".
