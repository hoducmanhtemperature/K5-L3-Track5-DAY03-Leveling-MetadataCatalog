# Lab 3 · Catalog và lineage cho CaseCo

> Ví dụ hư cấu ở CaseCo. Ghi chép của nhóm trong giờ lab, xuất từ trang lab-ngay-3.html.

**Nhóm:** Leveling
**Ngày:** 2026-12-02

## Phân công

| Mảng | Người làm |
| --- | --- |
| Nghiệp vụ: thuật ngữ, catalog, golden record | @hoducmanhtemperature |
| Kỹ thuật: chạy pipeline, lineage tự động, tìm lỗi | @hoducmanhtemperature |

## Câu hỏi kỹ thuật

1. Kênh nào có một tuần giảm khoảng 18%? Có mấy kênh như vậy?
   - Có 2 kênh giảm khoảng 18% trong kết quả `python3 scripts/chay_pipeline.py`: kênh `doanh_nghiep` giảm −18,4% ở tuần bắt đầu 2026-11-16 (từ 30.393.000 xuống 24.801.000 đồng) và kênh `doi_tac` giảm −18,9% ở tuần bắt đầu 2026-11-23 (từ 42.556.000 xuống 34.519.025 đồng).
2. Nếu `thanh_toan` đổi, những bảng nào phía sau bị ảnh hưởng?
   - Theo `python3 scripts/lineage.py --tac-dong thanh_toan`, có 4 bộ dữ liệu phía sau bị ảnh hưởng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, và `phan_bo_ngan_sach`.
3. Mức giảm nào là lỗi dữ liệu, mức nào là dao động thật? Bằng chứng:
   - Kênh `doi_tac` tuần 2026-11-23 (−18,9%) là **lỗi dữ liệu**: số chuyến tăng từ 280 lên 294 (+5%) nhưng cột `don_vi` trong `du-lieu/raw/thanh_toan.csv` có 67 dòng của đối tác `HK02` ghi `nghin_VND` (tổng `so_tien = 9.025`, tức 9.025.000 đồng), còn `du-lieu/sql/03_doanh_thu_theo_kenh.sql` cộng thẳng `COALESCE(SUM(t.so_tien), 0)` mà không quy đổi đơn vị, làm hụt 9.015.975 đồng (doanh thu thật là 43.535.000 đồng, tăng +2,3%). Kênh `doanh_nghiep` tuần 2026-11-16 (−18,4%) là **dao động thật**: số chuyến giảm tương ứng từ 205 xuống 172 (−16,1%) và mọi dòng đều có `don_vi = 'VND'`.
4. Ba định nghĩa “chuyến hoàn thành” cho ba con số nào?
   - Trong kỳ 2/11–29/11/2026: Định nghĩa A (Vận hành, `dinh-nghia-a.sql`, tài xế bấm kết thúc `trang_thai = 'hoan_thanh'` trong `chuyen_di`) ra **5.083**; Định nghĩa B (Tài chính, `dinh-nghia-b.sql`, thanh toán `thanh_cong` trừ hoàn tiền trong 7 ngày trong `thanh_toan`) ra **4.894**; Định nghĩa C (Marketing, `dinh-nghia-c.sql`, lượt `dat` không `huy` trong 120 giây đầu trong `su_kien_ung_dung`) ra **5.247**.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Thuật ngữ đủ ba thành phần | 20 | Đủ 10 thuật ngữ (gồm "Chuyến hoàn thành" và "Doanh thu theo kênh"), mỗi dòng có sự kiện, khoảng thời gian, hệ thống nguồn và phần không tính. |
| Người duyệt đúng tầng | 20 | Thuật ngữ dùng chung nhiều khối do Chủ tịch hội đồng dữ liệu ký; thuật ngữ một khối do trưởng khối tương ứng ký; không ghi "hội đồng". |
| Catalog có owner nghiệp vụ | 20 | Đủ 11/11 bộ dữ liệu có owner là chức danh nghiệp vụ, tách bạch owner, steward, custodian, cột dữ liệu cá nhân Có/Không và CDE. |
| Lineage và lỗi | 20 | Đủ 7 cạnh thật, không có cạnh sai; chỉ rõ kênh doi_tac là lỗi đơn vị `nghin_VND` (67 dòng HK02) còn doanh_nghiep là dao động thật, kèm bằng chứng SQL và so sánh với lineage tự động. |
| Hợp đồng kiểm tra được | 20 | Hợp đồng `chuyen_di` có đơn vị VND, 3 ngưỡng chất lượng bằng số (100%, >= 99,5%, 100%), báo trước 14 ngày và đủ 4 bên dùng nhận thông báo. |
| Tổng | 100/100 | |
