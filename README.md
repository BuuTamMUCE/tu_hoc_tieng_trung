# Tự Học Tiếng Trung 2.190 Ngày — GitHub Pages CDN + Tự Động Đồng Bộ YouTube (v15.9-Clean)

Phiên bản **v15.9-Clean** đồng bộ 100% với `Code_v15_9_Clean_DongBo.gs`:
- **Zero-Lag CDN:** Toàn bộ 2.190 ngày bài học (`data/year1.json`..`year6.json`), bộ đề thi thử quốc tế 6 cấp độ HSK/TOCFL (`data/mock_exams_6_levels.json`), danh sách video (`data/videos.json`) và trạng thái hệ thống (`data/system_capabilities.json`) tải tức thì từ GitHub Pages CDN (~0,1s).
- **Đồng bộ 2 chiều tự động:**
  1. Từ **Apps Script (`Code_v15_9_Clean_DongBo.gs`)** tự đẩy dữ liệu mới lên kho GitHub này qua Fine-Grained PAT mỗi khi giải nén ZIP hoặc chạy Nút 0.
  2. Từ **GitHub Actions (`.github/workflows/sync_youtube.yml`)** tự quét kênh YouTube định kỳ để cập nhật `data/videos.json` (gồm cả video bài học ngày và 6 video hướng dẫn `[HD-01]`..`[HD-06]`).

## Cấu trúc kho GitHub
- `index.html`: Giao diện WebApp Học Viên v15.9 (Giản thể ↔ Phồn thể, Học Ngược Trung → Việt, Flashcard FSRS, Tập Viết, Chấm Phát Âm, Shadowing, Thi Thử 6 Cấp Độ HSK/TOCFL, Trợ giảng AI).
- `data/year1.json` .. `data/year6.json`: Trọn bộ 2.190 ngày bài học & bài tập thực hành.
- `data/mock_exams_6_levels.json`: Bộ đề thi thử chuẩn quốc tế 6 cấp độ (HSK 1–6 / TOCFL A1–C2).
- `data/videos.json`: Bản đồ video bài học công khai & 6 video hướng dẫn `[HD-01..06]`.
- `data/channel_config.json`: Cấu hình kênh YouTube đã gắn sẵn ID kênh.
- `data/system_capabilities.json`: Trạng thái hiển thị tính năng WebApp (tự động cập nhật từ Apps Script).
- `assets/logos/`: Bộ 8 biểu tượng mạng xã hội & cộng đồng.
- `.github/workflows/sync_youtube.yml` & `scripts/sync_youtube.py`: Kịch bản GitHub Actions tự đồng bộ YouTube miễn phí 24/7.
- `.nojekyll`: Đảm bảo GitHub Pages phục vụ toàn bộ tệp tĩnh nhanh chóng.

## 3 Bước Cập Nhật Lên Kho `BuuTamMUCE/tu_hoc_tieng_trung`
1. Mở file `index.html`, tìm dòng `APPS_SCRIPT_URL` và dán đường dẫn Web App `/exec` của dự án Apps Script đã cài `Code_v15_9_Clean_DongBo.gs`.
2. Giải nén gói ZIP này và tải đè toàn bộ file/thư mục lên nhánh `main` của kho `BuuTamMUCE/tu_hoc_tieng_trung` (giữ nguyên thư mục `.github/workflows/` và tệp `.nojekyll`).
3. Trên Google Sheet, mở Menu → **🚀 0. NÂNG CẤP & ĐỒNG BỘ TOÀN HỆ THỐNG 1 CHẠM (v15.9-Clean)** (hoặc **⚡ Đẩy Dữ Liệu Học Tập & Thi Thử Lên GitHub Pages CDN**) để hệ thống tự đẩy `videos.json` và `system_capabilities.json` tươi mới nhất lên kho.
