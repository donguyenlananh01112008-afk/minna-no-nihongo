# にほんご Study Room – Minna no Nihongo I

## Cách đưa website lên mạng để thêm vào màn hình chính iPhone
Gói này là website PWA. Để nút “Thêm vào MH chính” hoạt động như một ứng dụng, website cần được đăng trên một địa chỉ HTTPS.

### Cách đơn giản bằng GitHub Pages
1. Đăng nhập hoặc tạo tài khoản GitHub.
2. Tạo repository mới, ví dụ `minna-study`.
3. Giải nén ZIP và tải toàn bộ 4 tệp/thư mục trong gói lên repository (index.html, manifest.webmanifest, sw.js, icon.svg).
4. Vào Settings → Pages → chọn Deploy from a branch → branch `main`, folder `/ (root)` → Save.
5. Chờ GitHub Pages xuất bản website. Mở địa chỉ HTTPS mà GitHub Pages cung cấp trên Safari iPhone.
6. Nhấn nút Chia sẻ (ô vuông có mũi tên) → kéo xuống → “Thêm vào MH chính” → “Thêm”.

Tiến độ học và điểm làm bài lưu cục bộ trên thiết bị/trình duyệt bằng localStorage. Nếu xóa dữ liệu Safari hoặc đổi thiết bị, dữ liệu có thể mất.

Lưu ý: Nội dung hiện tại là bộ khung ôn tập/tóm tắt trọng tâm và câu hỏi mẫu tự biên soạn, không phải bản sao đầy đủ của sách. Phần nghe cần bổ sung file âm thanh/đề cương của lớp để luyện đúng nội dung kiểm tra.
