# Tự Học Tiếng Trung 2.190 Ngày — GitHub Pages + Tự Động Đồng Bộ YouTube (v9.5)

## Cấu trúc kho GitHub (tải toàn bộ lên kho là chạy)
- `index.html`: Giao diện Học Viên v9.5 (tải bài tức thì ~0,1s từ thư mục `data/`, có Micro trực tiếp chấm phát âm & bộ gõ Pinyin chuẩn, kết nối Apps Script để đăng nhập & lưu điểm).
- `data/year1.json` … `data/year6.json`: Trọn bộ 2.190 ngày bài học & 6.248 thẻ từ vựng thực hành.
- `data/videos.json`: Danh sách video YouTube đã công khai (tự động cập nhật mỗi 2 giờ).
- `data/channel_config.json`: Cấu hình ID kênh YouTube của bạn.
- `.github/workflows/sync_youtube.yml` & `scripts/sync_youtube.py`: Kịch bản GitHub Actions tự quét kênh YouTube miễn phí 24/7.

## 4 bước cài đặt 1 lần chạy mãi mãi (3 phút)
1. **Điền 2 thông tin của bạn**:
   - Mở `index.html`, dán link Web App Apps Script vào dòng `const APPS_SCRIPT_URL = "..."` ở đầu file.
   - Mở `data/channel_config.json`, dán **Channel ID** kênh YouTube của bạn (dạng `UC...`, lấy trong YouTube Studio → Tùy chỉnh → Thông tin cơ bản hoặc trong trang `Cau_Hinh_He_Thong` ở Google Sheet mục `YOUTUBE_CHANNEL_ID`).
2. **Tải toàn bộ thư mục này lên kho GitHub** (đảm bảo có cả thư mục ẩn `.github/workflows/sync_youtube.yml`, `scripts/`, `data/` và `index.html`).
3. **Bật GitHub Pages**: Vào **Settings → Pages → Branch: `main` / `(root)` → Save**.
4. **Bật tự động quét YouTube mỗi 2 giờ**:
   - Vào tab **Actions** trên kho GitHub → bấm **I understand my workflows, go ahead and enable them** (nếu hỏi) → chọn **Tự Động Đồng Bộ Video YouTube Lên GitHub Pages** → bấm **Run workflow** để chạy thử lần đầu.
   - *(Mặc định không cần API Key vẫn tự lấy video mới qua YouTube RSS; nếu muốn quét toàn bộ hàng trăm video cũ trên kênh ngay lập tức, vào **Settings → Secrets and variables → Actions → New repository secret**, thêm `YOUTUBE_API_KEY` và `YOUTUBE_CHANNEL_ID`.)*
