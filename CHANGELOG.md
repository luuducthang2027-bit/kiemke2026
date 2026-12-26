# Nhật ký thay đổi

| Phiên bản | Ngày | Thay đổi |
| --- | --- | --- |
| 2.5.7 | 26/12/2026 | Chọn nhiều ảnh: chỉ đọc mã vạch (nhanh, ảnh thu nhỏ 1600 px), mỗi ảnh tối đa 14 giây và dừng hẳn khi quá giờ, hiện số giây đang chạy; nút "Đọc chữ cho N ảnh còn lại" cho ảnh chưa ra serial. |
| 2.5.6 | 26/12/2026 | Bộ đọc chữ không tải được trong 25 giây thì bỏ qua thay vì treo; mỗi ảnh tối đa 15 giây. |
| 2.5.5 | 17/12/2026 | Nút In biên bản; PDF mở tab mới khi chạy trong Apps Script hoặc trên điện thoại. |
| 2.5.4 | 16/12/2026 | Mở link /exec là tự có mã mật và tự tải dữ liệu tồn kho, hiện thông báo lớn "Đang tải…" rồi "Đã tải xong". Dữ liệu mới trên máy chủ tự cập nhật nếu trạm đang mở chưa quét gì. Ô mã mật không hiện mã đã lưu. |
| 2.5.2 | 16/12/2026 | Kiểm tra mật khẩu Admin và đưa dữ liệu lên không phải chờ khóa ghi Sheet (trước đây bị treo khi Sheet đang bận). Báo đúng lỗi từ máy chủ. |
| 2.5.1 | 16/12/2026 | Admin chỉ cần mật khẩu Admin, không cần nhập mã mật Google Sheet trước. |
| 2.5.0 | 16/12/2026 | Quyền Admin: nút 🔒 Nhập dữ liệu (Admin) hỏi mật khẩu Admin (kiểm tra trên máy chủ, mật khẩu lưu trong Thuộc tính tập lệnh ADMIN_KEY, không nằm trong code). Admin nạp file xong, tool tự đưa dữ liệu lên máy chủ; máy khác tự tải, không phải nạp lại. Nút ☁ Tải dữ liệu từ máy chủ cho mọi người. |
| 2.4.0 | 16/12/2026 | Bộ đọc ảnh mới cho ảnh mờ, nhòe, tối, nghiêng: tách tem thành từng dải mã vạch và cắt sát, dựng lại mã vạch 1 chiều từ dải mờ, làm nét, ngưỡng cục bộ, xoay dọc. Không đọc được mã vạch thì đọc chữ (phóng to, Otsu, chỉnh nghiêng, xoay ±6°/±12°, giới hạn 6 giây mỗi lượt) và so gần đúng với serial của trạm; dòng đọc từ chữ được gắn nhãn 🔤 kiểm tra lại. Thử trên 84 ảnh: 67 đọc đúng, 0 đọc sai. |
| 2.3.0 | 16/12/2026 | Nút 🖼 Chọn nhiều ảnh và 📁 Chọn thư mục ảnh: đọc lần lượt mọi ảnh, gộp serial trùng, phân loại (thuộc trạm này, trạm khác, không có trong dữ liệu, đã quét), nút ✔ Thêm tất cả. Đọc được nhiều mã vạch trên một tem và tự chọn mã có trong dữ liệu (PN, MAC xếp riêng). OCR dùng lại một bộ đọc cho nhanh. |
| 2.2.0 | 15/12/2026 | Dữ liệu tồn kho chung trên máy chủ: Phòng QLTS nạp file 1 lần rồi bấm ☁ Đưa dữ liệu lên máy chủ (lưu nén trên Google Drive, thư mục KiemKe_DuLieu_TonKho); mọi máy chỉ nhập mã mật là tự tải về. Máy đang kiểm kê dở chỉ nhận thông báo, bấm cập nhật khi xong trạm. |
| 2.1.0 | 15/12/2026 | Số phiên bản trên đầu tool; tool báo khi có bản mới và tải bản mới từ Apps Script. Nút ❓ Hướng dẫn (Việt, Anh, Kreyòl). Dashboard có bảng Trạm đang kiểm kê dở (số ngày, người kiểm kê, liên hệ, tô đỏ quá 2 ngày); nhật ký phiên trong tab ẩn _Phien. Trang kiem-tra-tai.html và lệnh dọn dữ liệu thử. |
| 2.0.1 | 07/12/2026 | Bấm Hoàn thành là tự đẩy lên Google Sheet. |
| 2.0.0 | 04/12/2026 | Gộp bản 12 với các sửa lỗi: bỏ đúng dòng thanh lý (Windows-1252), gom mã tủ về mã trạm theo danh sách giao khoán, kiểm kê offline và tự đẩy khi có mạng, cảnh báo serial đã quét ở trạm khác. Code.gs: Dashboard ghi số, Tổng Số Trạm theo giao khoán, không nhân đôi dòng khi đổi chi nhánh. |
