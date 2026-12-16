# Lên kèo! — HTML WebApp

Giao diện PC chuyển thể từ các frame mobile trong Figma Lenkeo. HTML, CSS và JavaScript thuần, không cần cài thư viện hoặc build.

## Chạy

Mở `index.html` bằng trình duyệt, hoặc dùng Live Server trong VS Code. Chọn “Xem thử giao diện PC” để vào hồ sơ ngay.

## Các màn hình

- `#login`, `#register`, `#forgot`, `#reset`: các bước tài khoản.
- `#profile`: hồ sơ, kèo của tôi và kèo đã hoàn thành.
- `#setup`: thông tin cá nhân, Valorant, trạng thái.
- `#create`: tạo kèo, thời gian, đối tượng, yêu cầu, phần thưởng.
- `#discover`: danh sách minh họa, tìm kiếm, lọc rank, lời mời kết bạn demo.
- `#wallet`: số dư và lịch sử giao dịch minh họa.

Giữ phong cách nền tối, tím nổi bật, thẻ rank Gold và các nhóm nội dung trong thiết kế. Bố cục desktop dùng sidebar, header và các vùng nội dung chia cột; tự thu gọn ở tablet và điện thoại.

## Giới hạn

Đây là frontend demo, chưa có backend, xác thực, gửi email hoặc thanh toán. Thông tin hồ sơ và kèo lưu trong localStorage; mật khẩu không lưu. Avatar Jett tải qua URL công khai từ Valorant API và có chữ J dự phòng khi offline. Font Be Vietnam Pro tải từ Google Fonts, có Arial dự phòng. Minh họa trang đăng nhập được dựng bằng CSS; chưa sử dụng asset xuất trực tiếp từ Figma.

Không dùng luồng đăng nhập demo làm xác thực thật trong sản phẩm.
