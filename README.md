# Cổng thông tin Oanh Sơn — V32 tích hợp icon Store

- Tích hợp biểu tượng Oanh Sơn STORE cho iPhone (Apple Touch Icon 180×180).
- Cập nhật icon PWA 192×192 và 512×512, favicon 32×32 và 64×64.
- Tên khi cài lên màn hình chính: Store.
- Giữ nguyên giao diện và các ứng dụng của bộ V31.

Triển khai: tải toàn bộ nội dung trong ZIP lên thư mục gốc của repository GitHub Pages.


## Tích hợp theo dõi doanh số & công nợ
Menu “THEO DÕI CÔNG NỢ & DOANH SỐ” mở phần mềm OANH SƠN SALES TRACKER được đóng gói tại `sales-tracker/index.html`. Giữ nguyên thư mục `sales-tracker` khi triển khai cổng thông tin.


## Bản sửa lỗi truy cập Công nợ & Doanh số (V38)
- Menu Công nợ & Doanh số hiện mở tệp `sales-tracker.html` ở thư mục gốc để tránh lỗi 404 khi GitHub Pages không phục vụ đúng thư mục con.
- Giữ lại `sales-tracker/index.html` làm bản dự phòng; hai tệp có cùng nội dung phần mềm.
- Khi cập nhật GitHub, tải lên/commit toàn bộ nội dung ZIP vào thư mục gốc repository, bao gồm cả `sales-tracker.html`.
