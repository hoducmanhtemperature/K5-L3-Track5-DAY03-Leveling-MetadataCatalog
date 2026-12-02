# Golden record · Tài xế

> Ví dụ hư cấu ở CaseCo. Ba hệ thống cùng giữ thông tin tài xế: `tai_xe_ung_dung`, `tai_xe_ho_so`, `tai_xe_thanh_toan`. File này ghi quy tắc chọn nguồn (survivorship) cho từng trường.

**Owner của dữ liệu tài xế:** Trưởng nhóm Quản lý tài xế
**Steward:** Steward dữ liệu tài xế

| Trường | Nguồn ưu tiên 1 | Nguồn ưu tiên 2 | Khi hai nguồn mâu thuẫn |
| --- | --- | --- | --- |
| Họ tên | Hồ sơ giấy tờ | Ứng dụng tài xế | Luôn lấy bản có dấu đầy đủ từ Hồ sơ giấy tờ đã đối chiếu CCCD (ví dụ Hoàng Thị An); không lấy bản không dấu hay in hoa từ ứng dụng hoặc hệ thống thanh toán. |
| Số điện thoại liên lạc | Hệ thống thanh toán | Hồ sơ giấy tờ | Chọn nguồn cập nhật gần nhất đã xác thực OTP (Hệ thống thanh toán cập nhật 11/2026: 09xx xxx 802), đồng thời Steward mở ticket xác nhận với tài xế và đồng bộ sang Hồ sơ và Ứng dụng trong 5 ngày làm việc. |
| Biển số xe | Hồ sơ giấy tờ | Ứng dụng tài xế | Luôn lấy theo Hồ sơ giấy tờ đã đối chiếu đăng ký xe (cập nhật 6/2025: 51A-xxx.12, mới hơn bản tự khai 12/2024 trên ứng dụng); mọi đổi biển số phải cập nhật hồ sơ giấy tờ trước khi mở trên ứng dụng. |
| Tài khoản nhận tiền | Hệ thống thanh toán | Hồ sơ giấy tờ | Chỉ Hệ thống thanh toán lưu và xác thực tài khoản ngân hàng (Ngân hàng C); nếu tên chủ tài khoản lệch với Họ tên trong Hồ sơ giấy tờ thì tạm giữ chi trả và Steward đối chiếu trong 2 ngày làm việc. |

## Bản ghi trùng

Ứng dụng tài xế có các mã kết thúc bằng `-B`: cùng một người đăng ký hai lần. Quy tắc gộp của nhóm:

- Gộp 5 bản ghi đuôi `-B` (`TX0007-B`, `TX0031-B`, `TX0058-B`, `TX0084-B`, `TX0102-B`) vào mã gốc không có `-B` sau khi đối chiếu trùng họ tên, số điện thoại và biển số với `tai_xe_ho_so`; giữ mã gốc làm mã chính, chuyển toàn bộ lịch sử chuyến đi từ mã `-B` sang mã gốc rồi đánh dấu mã `-B` ngừng hoạt động (không xóa vật lý để giữ dấu vết kiểm toán); Steward dữ liệu tài xế đề xuất và Trưởng nhóm Quản lý tài xế phê duyệt.
