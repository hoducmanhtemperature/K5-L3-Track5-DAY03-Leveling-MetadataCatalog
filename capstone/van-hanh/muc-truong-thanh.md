# Mức trưởng thành governance của CaseCo · Nhóm Leveling

> Chép điểm nhóm đã chấm ở Ngày 2 rồi cập nhật dòng **Metadata và glossary** theo [handout 08](../../docs/handouts/08-exit-ticket-va-reflection.md). Điểm 1–5. Mọi điểm từ 2 trở lên phải có bằng chứng là **đường dẫn tới một file trong repo** ("cho tôi xem"). Ngày 3 kiểm bằng chứng của dòng Metadata và glossary trong repo này; các dòng khác ghi đường dẫn ở repo Ngày 2.

| Chiều | Điểm (1–5) | Bằng chứng (đường dẫn file) | Bước tiếp theo |
|---|---|---|---|
| Vai trò | 2 | `ngay-02/lab-hoi-dong.md`, `capstone/van-hanh/raci.md` (repo Ngày 2) và `capstone/catalog/README.md` (11 bộ dữ liệu tách rõ owner, steward, custodian) | Mở rộng phân công owner và steward cho mọi bảng mới phát sinh trong các khối. |
| Cơ quan và quyết định | 2 | `capstone/quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md`, `capstone/quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md`, `capstone/van-hanh/so-do-governance.md` (repo Ngày 2) | Áp dụng biên bản có một người ký cho mọi thay đổi hợp đồng dữ liệu và thuật ngữ. |
| Chính sách và tiêu chuẩn | 2 | `capstone/chinh-sach/chinh-sach-su-dung-du-lieu-chuyen-di.md`, `capstone/chinh-sach/tieu-chuan-chat-luong-du-lieu-chuyen-di.md` (repo Ngày 2) và `capstone/catalog/hop-dong-chuyen-di.md` | Nhân rộng mẫu data contract sang bảng `thanh_toan` để chặn lỗi đổi đơn vị tiền tệ. |
| Metadata và glossary | 2 | `capstone/catalog/README.md` (11/11 bộ dữ liệu), `capstone/thuat-ngu.md` (10 thuật ngữ có sự kiện, khoảng thời gian, nguồn, người duyệt), `capstone/catalog/lineage-doanh-thu-theo-kenh.md`, `capstone/catalog/lineage-tu-dong.md`, `capstone/catalog/golden-record-tai-xe.md` | Tự động hóa kiểm tra độ phủ catalog và cảnh báo khi SQL sinh bảng mới chưa có owner/CDE để lên mức 3. |
| Chất lượng dữ liệu | 1 | Chưa có hệ thống đo và cảnh báo chất lượng tự động chạy hằng ngày (mới có điều kiện đơn lẻ và hợp đồng `capstone/catalog/hop-dong-chuyen-di.md`). | Triển khai kiểm tra tự động đơn vị tiền `don_vi = 'VND'` và ngưỡng chất lượng hằng đêm ở Ngày 4. |
| Bảo vệ dữ liệu cá nhân | 2 | `capstone/quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md`, `capstone/quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md` (repo Ngày 2) và cột `Dữ liệu cá nhân` trong `capstone/catalog/README.md` | Hoàn tất hồ sơ DPIA theo Điều 21 Luật 91/2025/QH15 và quy trình xử lý yêu cầu xóa dữ liệu. |

Chiều nhóm muốn nâng trước khi hết khóa, và vì sao: Chất lượng dữ liệu (từ mức 1 lên mức 3) cùng Metadata và glossary (từ mức 2 lên mức 3), vì lỗi đơn vị `nghin_VND` của đối tác HK02 cho thấy chỉ khi có cả lineage, data contract và kiểm tra tự động ngưỡng chất lượng hằng đêm thì doanh thu và ngân sách Marketing mới không bị sai lệch âm thầm.
