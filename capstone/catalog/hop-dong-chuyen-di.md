# Data contract · Bảng dữ liệu chuyến đi (`chuyen_di`)

> Ví dụ hư cấu ở CaseCo. Hợp đồng giữa bên tạo dữ liệu và các bên dùng. Thay đổi hợp đồng là một quyết định: ghi vào `capstone/quyet-dinh/`.

**Bên tạo (owner):** Trưởng khối Vận hành
**Custodian:** Data Engineering
**Phiên bản:** 1.0
**Ngày hiệu lực:** 2026-12-02

## Schema và ý nghĩa

| Trường | Kiểu | Bắt buộc | Ý nghĩa |
| --- | --- | --- | --- |
| chuyen_id | văn bản | Có | Mã chuyến, duy nhất |
| hanh_khach_id | văn bản | Có | Mã hành khách |
| tai_xe_id | văn bản | | Mã tài xế; trống nếu hủy trước khi có tài xế nhận |
| kenh | văn bản | Có | ung_dung, doi_tac hoặc doanh_nghiep |
| doi_tac_id | văn bản | | Mã đối tác khi kenh là doi_tac |
| trang_thai | văn bản | Có | hoan_thanh hoặc huy |
| dat_luc | thời điểm | Có | Lúc khách đặt, giờ Việt Nam |
| ket_thuc_luc | thời điểm | | Lúc tài xế bấm kết thúc chuyến |
| gia_cuoc_vnd | số nguyên | | Giá cước khách phải trả cho chuyến hoàn thành, tính bằng đồng Việt Nam (VND), số nguyên dương; đã gồm phụ phí tuyến, chưa trừ chiết khấu khuyến mãi hoặc hoàn tiền |

## Chất lượng

| Quy tắc | Ngưỡng | Đo bằng |
| --- | --- | --- |
| gia_cuoc_vnd không âm và đúng đơn vị VND (số nguyên >= 0) | 100% | Truy vấn kiểm tra hằng đêm trước khi chạy `01_stg_chuyen_di.sql` |
| Chuyến `trang_thai = 'hoan_thanh'` có `gia_cuoc_vnd` và `ket_thuc_luc` không trống | >= 99,5% | Truy vấn đếm tỷ lệ bản ghi đầy đủ mỗi ngày do Steward đọc |
| `kenh` thuộc tập `{ung_dung, doi_tac, doanh_nghiep}` và `doi_tac_id` không trống khi `kenh = 'doi_tac'` | 100% | Kiểm tra ràng buộc danh mục tự động hằng đêm |

## Thay đổi

**Báo trước (ngày):** 14
**Báo qua:** Issue có nhãn hop-dong trên repo và email nhóm dữ liệu
**Ai duyệt thay đổi:** Chủ tịch hội đồng dữ liệu

## Bên dùng

| Bên dùng | Dùng vào việc gì | Người nhận thông báo |
| --- | --- | --- |
| Khối Tài chính | Ghép với thanh toán để tính bảng doanh thu theo kênh hằng ngày | Trưởng khối Tài chính |
| Khối Vận hành | Theo dõi số chuyến hoàn thành, tỷ lệ hủy và điều phối tài xế | Trưởng khối Vận hành |
| Marketing | Làm đầu vào cho phân bổ ngân sách theo kênh và chương trình khuyến mãi | Trưởng Marketing |
| Nhóm Phân tích kinh doanh | Làm mới dashboard doanh thu theo tuần cho ban điều hành | Trưởng nhóm Phân tích kinh doanh |
