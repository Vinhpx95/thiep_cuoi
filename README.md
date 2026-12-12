# Thiệp cưới online · Xuân Vinh & Thanh Hằng

Thiệp mời cưới, có 2 tab Nhà trai / Nhà gái cho phần thông tin tổ chức. Cấu trúc:

- `index.html` – trang thiệp
- `css/style.css` – giao diện
- `js/config.js` – **thông tin thiệp** (tên, ngày giờ, địa chỉ, tài khoản…) – chỉ cần sửa file này
- `js/main.js` – hiệu ứng & chức năng
- `assets/audio/` – nhạc nền, `assets/images/` – ảnh cưới

Xem trên GitHub Pages: `https://vinhpx95.github.io/thiep_cuoi/`

Gửi đích danh khách: thêm tên vào cuối link, ví dụ `https://vinhpx95.github.io/thiep_cuoi/#Anh-Tuấn`.

Xem thử trên máy: mở `index.html` bằng Chrome/Edge.

## Link gửi khách

- Khách nhà trai: `https://vinhpx95.github.io/thiep_cuoi/?nha=trai`
- Khách nhà gái: `https://vinhpx95.github.io/thiep_cuoi/?nha=gai`
- Kèm tên khách: `https://vinhpx95.github.io/thiep_cuoi/?nha=gai#Cô-Lan`

Thông tin riêng từng bên (lịch trình, địa chỉ, Zalo, tài khoản) nằm trong `sides` của `js/config.js`.
