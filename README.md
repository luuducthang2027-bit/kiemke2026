# Kiểm kê vật tư thiết bị trạm Natcom 2026

Phiên bản hiện tại: 2.5.7 (16/12/2026).

| Tệp | Dùng để |
| --- | --- |
| index.html | Tool kiểm kê. Máy hiện trường lưu thành kiem-ke-natcom-offline.html; trên Apps Script dán vào tệp HTML tên Index. |
| Code.gs | Mã Apps Script của Google Sheet "kiểm kê 2026": nhận dữ liệu, tính Dashboard, trả phiên bản mới. |
| kiem-tra-tai.html | Trang kiểm tra nhiều máy đẩy cùng lúc (chỉ Phòng QLTS dùng). |
| CHANGELOG.md | Nhật ký thay đổi. |

## Cập nhật dữ liệu tồn kho
Phòng QLTS mở tool, bấm 📥 Nhập dữ liệu, nạp file tồn kho mới, rồi bấm ☁ Đưa dữ liệu lên máy chủ. Các máy kiểm kê tự tải bản mới khi có mạng.

## Phát hành bản mới
1. Tăng `VERSION` và `VDATE` trong index.html, ghi vào CHANGELOG.md.
2. Apps Script: dán Code.gs và tệp Index, chọn Triển khai > Quản lý triển khai > Sửa > Phiên bản mới.
3. Máy offline tự báo có bản mới khi có mạng và tải được ngay trong tool.
