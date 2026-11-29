# 阮必成 (Nguyễn Tất Thành) | Trang giới thiệu cá nhân

Trang web giới thiệu cá nhân một trang (single-page), viết bằng HTML + CSS + JavaScript thuần, không cần thư viện hay bước build. Triển khai trên GitHub Pages.

## Tính năng

- Giao diện responsive, hiển thị tốt trên điện thoại và máy tính
- Chế độ tối / sáng, tự nhận theo cài đặt hệ thống và ghi nhớ lựa chọn của người dùng
- Các mục: Giới thiệu, Học vấn và kinh nghiệm, Ngôn ngữ và kỹ năng
- Nội dung bằng tiếng Trung phồn thể (zh-Hant)

## Cấu trúc thư mục

```
.
├── index.html   # Trang chính (toàn bộ HTML, CSS, JS nằm trong file này)
└── README.md    # Tài liệu này
```

## Chạy thử trên máy

Mở thẳng `index.html` bằng trình duyệt, hoặc chạy server cục bộ:

```bash
python3 -m http.server 8000
# rồi mở http://localhost:8000
```

## Triển khai lên GitHub Pages

1. Tạo repository trên GitHub và đẩy `index.html` cùng `README.md` lên nhánh `main`.
2. Vào **Settings → Pages**.
3. Ở mục **Source**, chọn **Deploy from a branch**, nhánh `main`, thư mục `/ (root)`.
4. Chờ khoảng 1 phút, trang sẽ có tại `https://<tên-github>.github.io/<tên-repo>/`.

> GitHub Pages chỉ tự động nhận file có tên **`index.html`**. Vì vậy file `index-v2.html` cũ đã được đổi tên thành `index.html`.

## Tùy chỉnh

- **Link GitHub**: trong `index.html`, tìm nút "GitHub 主頁" và thay `https://github.com/` bằng link hồ sơ của bạn.
- **Màu sắc**: chỉnh các biến CSS trong khối `:root` (chế độ tối) và `:root[data-theme="light"]` (chế độ sáng).
- **Nội dung**: sửa trực tiếp văn bản trong các thẻ `<section>`.

## Nhật ký sửa lỗi (từ index-v2.html)

| # | Lỗi | Cách sửa |
|---|-----|----------|
| 1 | Nút "GitHub 主頁" trỏ tới trang chủ GitHub chung | Thêm chú thích TODO; cần thay bằng link cá nhân |
| 2 | Link `target="_blank"` thiếu `rel`, có rủi ro bảo mật | Thêm `rel="noopener noreferrer"` |
| 3 | Chữ trên nút chính màu trắng, độ tương phản thấp ở chế độ tối | Thêm biến `--btn-text` (chữ tối ở dark, chữ trắng ở light) |
| 4 | `transition` áp cho mọi phần tử (`*`) gây giật và chậm khi hover | Chỉ áp transition cho các phần tử cần thiết |
| 5 | Chế độ sáng / tối không được nhớ, tải lại trang là mất | Lưu vào `localStorage`, có xử lý lỗi khi bị chặn |
| 6 | Không theo cài đặt sáng / tối của hệ thống | Đọc `prefers-color-scheme` khi lần đầu vào |
| 7 | Trang nhấp nháy tối rồi sáng khi tải | Đặt theme bằng script nhỏ trong `<head>` trước khi render |
| 8 | Nút đổi theme dùng `onclick` nội tuyến, thiếu nhãn truy cập | Dùng `addEventListener`, thêm `type="button"` và `aria-label` |
| 9 | Logo `href="#"` làm nhảy lên đầu và đổi URL | Đổi thành `#top` kèm cuộn mượt |
| 10 | Thiếu meta description, favicon, theme-color | Đã bổ sung |
| 11 | Không có viền focus khi dùng bàn phím | Thêm `:focus-visible` |
| 12 | Tên tiếng Việt không đánh dấu ngôn ngữ | Thêm `lang="vi"` |
| 13 | Tiêu đề lớn tràn trên màn hình nhỏ | Thêm media query cho màn hình dưới 480px |

## Giấy phép

© 2026 阮必成 (Nguyễn Tất Thành). Bảo lưu mọi quyền.
