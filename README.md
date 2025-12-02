# Giới thiệu ứng dụng Coin Manager

**Coin Manager** là công cụ hỗ trợ quản lý – theo dõi – vận hành nhiều phiên đào coin cùng lúc một cách trực quan và tự động. Ứng dụng được thiết kế dành cho người cần kiểm soát hàng loạt máy đào nhưng vẫn muốn mọi thứ gọn gàng, ngăn nắp và hạn chế thao tác tay thủ công.

---

## 🔧 Tính năng nổi bật

### ✔ Tự dò máy đào
Chỉ cần chọn **thư mục gốc**, ứng dụng tự động quét và phát hiện các máy được đánh số (1, 2, 3, …) có chứa file `coin.cmd`, sau đó hiển thị thành danh sách rõ ràng.

### ✔ Khởi chạy từng máy chỉ bằng một nút
Mỗi dòng hiển thị tên máy kèm nút **Chạy**. Khi nhấn, app tự mở cửa sổ CMD mới cho đúng máy tương ứng.

### ✔ Theo dõi trạng thái ĐANG ĐÀO theo thời gian thực
Coin Manager tự kiểm tra tiến trình đang chạy:  
- Nếu CMD còn hoạt động → hiện trạng thái **"coin đang đào"**  
- Nếu CMD đã tắt → trạng thái biến mất ngay lập tức  

Bạn chẳng cần kiểm tra thủ công nữa.

### ✔ Tự động sắp xếp cửa sổ CMD siêu gọn
App gom toàn bộ các cửa sổ CMD đang chạy và chia layout dạng **lưới tự động** theo số lượng.  
Cửa sổ không chồng nhau, không lệch, không mất góc – tất cả được xếp đẹp chuẩn như đóng gói bằng thuật toán.

### ✔ Ghi nhớ thư mục khởi động
Ứng dụng có thể ghi nhớ **đường dẫn base** để lần sau mở lên là chạy luôn, không cần nhập lại (tuỳ chọn **“Không hỏi lại”**).

### ✔ Giao diện tối hiện đại
Sử dụng thư viện **CustomTkinter** với theme **dark-blue cao cấp**, dễ đọc, dễ thao tác.

---

## 🎯 Coin Manager dành cho ai?

- Chủ hệ thống nhiều máy đào, mỗi máy nằm trong một thư mục riêng.  
- Người cần bật/tắt và giám sát các tiến trình coin liên tục.  
- Người muốn giảm thao tác và giữ giao diện gọn sạch.  
- Người thích cảm giác **“quản lý cả dàn máy chỉ với vài cú click”**.
