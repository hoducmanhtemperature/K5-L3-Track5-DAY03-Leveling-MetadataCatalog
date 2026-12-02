# Lineage · Doanh thu theo kênh

> Ví dụ hư cấu ở CaseCo. Owner của lineage này là owner của bảng doanh thu theo kênh (ghi trong `README.md`). Vẽ tay ở Lab 3, rồi so với `lineage-tu-dong.md` do `scripts/lineage.py --ghi` sinh ra.

Mọi tên trong sơ đồ phải có một dòng trong catalog (`README.md`).

```mermaid
flowchart LR
    su_kien_ung_dung --> chuyen_di
    chuyen_di --> stg_chuyen_di
    thanh_toan --> stg_thanh_toan
    stg_chuyen_di --> doanh_thu_theo_kenh
    stg_thanh_toan --> doanh_thu_theo_kenh
    doanh_thu_theo_kenh --> dashboard_doanh_thu
    dashboard_doanh_thu --> phan_bo_ngan_sach
```

| Bước | Bộ dữ liệu | Phép biến đổi | Có thể làm đổi con số? | Đổi thì ai phải được báo |
| --- | --- | --- | --- | --- |
| 1 | su_kien_ung_dung | Chuyển tiếp, không làm đổi con số | Không | Không áp dụng |
| 2 | chuyen_di | Ghi nhận trạng thái chuyến (`hoan_thanh`/`huy`) và giá cước theo đồng Việt Nam | Có | Trưởng khối Vận hành; Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Steward dữ liệu chuyến đi; Steward dữ liệu doanh thu |
| 3 | thanh_toan | Chuyển tiếp, không làm đổi con số | Không | Không áp dụng |
| 4 | stg_chuyen_di | Lọc giữ các chuyến `trang_thai = 'hoan_thanh'` trong `01_stg_chuyen_di.sql` | Có | Trưởng khối Vận hành; Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Steward dữ liệu doanh thu |
| 5 | stg_thanh_toan | Lọc giữ các giao dịch `trang_thai = 'thanh_cong'` trong `02_stg_thanh_toan.sql`, chưa kiểm tra hay quy đổi cột `don_vi` | Có | Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Steward dữ liệu doanh thu; Trưởng Data Engineering |
| 6 | doanh_thu_theo_kenh | Ghép `stg_chuyen_di` với `stg_thanh_toan` theo `chuyen_id` và cộng thẳng `SUM(t.so_tien)` theo ngày và kênh trong `03_doanh_thu_theo_kenh.sql` mà không quy đổi `don_vi` | Có | Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Steward dữ liệu doanh thu; Trưởng Data Engineering |
| 7 | dashboard_doanh_thu | Tổng hợp doanh thu theo tuần bắt đầu thứ Hai và tính `% thay_doi_pct` so với tuần trước trong `04_dashboard_doanh_thu.sql` | Có | Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Steward dữ liệu doanh thu |
| 8 | phan_bo_ngan_sach | Chia tỷ lệ ngân sách Marketing tuần kế tiếp theo tỷ trọng `doanh_thu_vnd` tuần gần nhất trong `05_phan_bo_ngan_sach.sql` | Có | Trưởng Marketing; Trưởng khối Tài chính; Trưởng nhóm Phân tích kinh doanh |

## Phân tích tác động

Nếu `thanh_toan` đổi, theo lineage của nhóm, các bộ dữ liệu bị ảnh hưởng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach`.

Người phải được báo trước: Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Steward dữ liệu doanh thu; Trưởng Data Engineering.

## Kết quả của mảng kỹ thuật

- Mức giảm −18,9% của kênh `doi_tac` ở tuần 2026-11-23 (từ 42.556.000 xuống 34.519.025 đồng dù số chuyến tăng 280 lên 294) là **lỗi dữ liệu**: từ tuần 2026-11-23, bảng `thanh_toan` có 67 dòng của đối tác `HK02` ghi `don_vi = 'nghin_VND'` (tổng `so_tien = 9.025`, tương ứng 9.025.000 đồng), nhưng `du-lieu/sql/03_doanh_thu_theo_kenh.sql` tính `COALESCE(SUM(t.so_tien), 0)` mà không nhân 1.000 khi `don_vi = 'nghin_VND'`, làm hụt 9.015.975 đồng (doanh thu thật là 43.535.000 đồng, tăng +2,3%, và tỷ trọng ngân sách thật của `doi_tac` là 25,5% thay vì 21,4%).
- Mức giảm −18,4% của kênh `doanh_nghiep` ở tuần 2026-11-16 (từ 30.393.000 xuống 24.801.000 đồng) là **dao động thị trường thật**: số chuyến giảm tương ứng từ 205 xuống 172 (−16,1%) và toàn bộ giao dịch trong `thanh_toan` đều có `don_vi = 'VND'`.

## So với lineage tự động

> Sau khi chạy `python3 scripts/lineage.py --ghi`, ghi ít nhất một điểm khác giữa sơ đồ vẽ tay ở trên
> và `lineage-tu-dong.md`, và vì sao công cụ không thấy (hoặc vì sao nhóm vẽ sai).

- Sơ đồ vẽ tay có 7 cạnh (gồm cạnh `su_kien_ung_dung --> chuyen_di`), còn `lineage-tu-dong.md` chỉ có 6 cạnh và không có `su_kien_ung_dung --> chuyen_di`. Lý do: `scripts/lineage.py` chỉ phân tích câu lệnh SQL trong `du-lieu/sql/0*.sql`, trong khi bảng `chuyen_di` được ghi từ luồng sự kiện `su_kien_ung_dung` bên trong mã nguồn ứng dụng đặt xe chứ không phải qua một file SQL.
