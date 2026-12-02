# Catalog dữ liệu CaseCo

> Ví dụ hư cấu ở CaseCo. Owner của file này: steward dữ liệu. Bắt đầu ở Lab 3 (Ngày 3), cập nhật suốt khóa.

Catalog trả lời: có dữ liệu gì, ở đâu, của ai, nghĩa là gì. Lineage nằm ở các file `lineage-*.md` cùng thư mục.

Quy tắc, kiểm tra tự động sẽ báo lỗi nếu sai:

- Owner là **một chức danh**, không phải một đơn vị. IT và Data Engineering là custodian, không làm owner.
- Cột “Dữ liệu cá nhân” ghi **Có** hoặc **Không**.
- Mỗi bộ dữ liệu xuất hiện trong một sơ đồ lineage phải có một dòng ở đây.
- Mô tả do AI viết mà chưa ai duyệt: mở đầu bằng `[AI, chưa duyệt]`. Dòng đó chưa được tính là đã có mô tả.

| Bộ dữ liệu | Mô tả | Owner | Steward | Custodian | Dữ liệu cá nhân | CDE | Nguồn tạo ra |
| --- | --- | --- | --- | --- | --- | --- | --- |
| su_kien_ung_dung | Nhật ký sự kiện ứng dụng đặt xe: đặt, nhận, đón, kết thúc, hủy | Trưởng đội ứng dụng đặt xe | Steward dữ liệu chuyến đi | Trưởng Data Engineering | Có | chuyen_id, loai, luc | Ứng dụng đặt xe |
| chuyen_di | Bảng dữ liệu chuyến đi, mỗi chuyến một dòng gồm kênh, trạng thái và giá cước | Trưởng khối Vận hành | Steward dữ liệu chuyến đi | Trưởng Data Engineering | Có | chuyen_id, kenh, trang_thai, ket_thuc_luc, gia_cuoc_vnd | Ứng dụng đặt xe |
| thanh_toan | Giao dịch thanh toán từ hệ thống thanh toán theo chuyến và đối tác | Trưởng khối Tài chính | Steward dữ liệu doanh thu | Trưởng Data Engineering | Không | chuyen_id, doi_tac_id, so_tien, don_vi, trang_thai | Hệ thống thanh toán |
| stg_chuyen_di | Bảng staging lọc các chuyến có trạng thái hoàn thành từ bảng chuyến đi | Trưởng khối Vận hành | Steward dữ liệu chuyến đi | Trưởng Data Engineering | Có | chuyen_id, kenh, ket_thuc_luc, gia_cuoc_vnd | du-lieu/sql/01_stg_chuyen_di.sql |
| stg_thanh_toan | Bảng staging lọc các giao dịch thanh toán thành công từ hệ thống thanh toán | Trưởng khối Tài chính | Steward dữ liệu doanh thu | Trưởng Data Engineering | Không | chuyen_id, doi_tac_id, so_tien, don_vi | du-lieu/sql/02_stg_thanh_toan.sql |
| doanh_thu_theo_kenh | Tổng hợp số chuyến hoàn thành và tổng tiền thanh toán theo ngày và kênh | Trưởng khối Tài chính | Steward dữ liệu doanh thu | Trưởng Data Engineering | Không | ngay, kenh, so_chuyen, doanh_thu_vnd | du-lieu/sql/03_doanh_thu_theo_kenh.sql |
| dashboard_doanh_thu | Dashboard tổng hợp doanh thu theo tuần bắt đầu thứ Hai và phần trăm thay đổi | Trưởng nhóm Phân tích kinh doanh | Steward dữ liệu doanh thu | Trưởng Data Engineering | Không | tuan_bat_dau, kenh, doanh_thu_vnd, thay_doi_pct | du-lieu/sql/04_dashboard_doanh_thu.sql |
| phan_bo_ngan_sach | Tỷ lệ phân bổ ngân sách Marketing tuần tới theo tỷ trọng doanh thu tuần gần nhất | Trưởng Marketing | Steward dữ liệu doanh thu | Trưởng Data Engineering | Không | kenh, doanh_thu_vnd, ty_le_ngan_sach_pct | du-lieu/sql/05_phan_bo_ngan_sach.sql |
| tai_xe_ung_dung | Hồ sơ tài xế do tài xế tự khai trên ứng dụng; có bản ghi trùng mã `-B` | Trưởng nhóm Quản lý tài xế | Steward dữ liệu tài xế | Data Engineering | Có | tai_xe_id, ho_ten, sdt, bien_so | Ứng dụng tài xế |
| tai_xe_ho_so | Hồ sơ tài xế đã đối chiếu giấy tờ | Trưởng nhóm Quản lý tài xế | Steward dữ liệu tài xế | Data Engineering | Có | tai_xe_id, ho_ten, sdt, bien_so | Nhóm Quản lý tài xế |
| tai_xe_thanh_toan | Thông tin nhận tiền của tài xế trong hệ thống thanh toán | Trưởng nhóm Quản lý tài xế | Steward dữ liệu tài xế | Data Engineering | Có | tai_xe_id, sdt, tai_khoan_nhan_tien | Hệ thống thanh toán |

Cột CDE: ghi tên các cột là phần tử dữ liệu trọng yếu (sai thì ảnh hưởng lớn, hoặc vào báo cáo quan trọng), ví dụ `gia_cuoc_vnd`.
