# Kiểm tra nhanh · Ca 2 · Citigroup (7/2024)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 2, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/citigroup-lineage.md`.

**Nhóm:** Leveling (1 thành viên)
**Vai trong ca này:** @hoducmanhtemperature (kiêm trưởng nhóm · thư ký · người trình bày · người phản biện)

## 1. Catalog khác lineage ở đâu?

> Mỗi thứ trả lời câu hỏi gì? Một câu cho mỗi thứ.

- Catalog: Trả lời tổ chức đang có những bộ dữ liệu nào, nằm ở đâu, nghĩa là gì, ai là owner/steward/custodian và có chứa dữ liệu cá nhân hay phần tử trọng yếu (CDE) hay không.
- Lineage: Trả lời một con số hoặc bộ dữ liệu đi từ nguồn nào qua những bước biến đổi nào tới báo cáo đích, bước nào làm đổi con số và khi nguồn đổi thì bảng/báo cáo nào phía sau bị ảnh hưởng.

## 2. Chọn phạm vi

> Nhóm chọn hướng A (từ dưới lên), B (từ trên xuống, bắt đầu từ dữ liệu trọng yếu) hay
> C (kiểm soát bù trước)? Bắt đầu với bao nhiêu phần tử dữ liệu trọng yếu, và là những cái nào?

- Chọn hướng **B (từ trên xuống, bắt đầu từ dữ liệu trọng yếu — CDE)** đi kèm kiểm soát bù cho báo cáo đang có rủi ro ngay, thay vì cố lập danh mục toàn bộ hệ thống từ dưới lên sẽ mất nhiều năm. Bắt đầu với các CDE trực tiếp đi vào báo cáo doanh thu và phân bổ ngân sách của CaseCo (khoảng 6–8 CDE: `chuyen_id`, `kenh`, `trang_thai`, `ket_thuc_luc`, `gia_cuoc_vnd`, `so_tien`, `don_vi`, `doanh_thu_vnd`).

## 3. Ai sở hữu lineage?

> Chức danh chịu trách nhiệm khi lineage sai hoặc lỗi thời.

- **Owner của bộ dữ liệu/báo cáo đích** (với CaseCo là **Trưởng khối Tài chính** cho `doanh_thu_theo_kenh` và **Trưởng nhóm Phân tích kinh doanh** cho `dashboard_doanh_thu`) chịu trách nhiệm (A) về tính đúng đắn của lineage nghiệp vụ; **Steward dữ liệu doanh thu** cập nhật và rà soát, còn **Trưởng Data Engineering** vận hành công cụ quét lineage tự động từ SQL.

## 4. Áp vào CaseCo: lineage doanh thu theo kênh

> Năm bước từ nguồn tới con số trên dashboard. Đánh dấu bước làm thay đổi con số và
> ghi ai cần được báo khi bước đó đổi.

| # | Bước | Đổi con số? | Báo cho ai |
| --- | --- | --- | --- |
| 1 | `chuyen_di` → `stg_chuyen_di` (`01_stg_chuyen_di.sql`, lọc `hoan_thanh`) | Có | Trưởng khối Vận hành, Trưởng khối Tài chính, Steward dữ liệu chuyến đi |
| 2 | `thanh_toan` → `stg_thanh_toan` (`02_stg_thanh_toan.sql`, lọc `thanh_cong`, giữ `so_tien` và `don_vi`) | Có | Trưởng khối Tài chính, Steward dữ liệu doanh thu, Trưởng Data Engineering |
| 3 | `stg_chuyen_di` + `stg_thanh_toan` → `doanh_thu_theo_kenh` (`03_doanh_thu_theo_kenh.sql`, ghép và cộng `SUM(t.so_tien)`) | Có | Trưởng khối Tài chính, Trưởng Marketing, Trưởng nhóm Phân tích kinh doanh, Steward dữ liệu doanh thu |
| 4 | `doanh_thu_theo_kenh` → `dashboard_doanh_thu` (`04_dashboard_doanh_thu.sql`, gom theo tuần và tính `% thay_doi_pct`) | Có | Trưởng nhóm Phân tích kinh doanh, Trưởng khối Tài chính, Trưởng Marketing |
| 5 | `dashboard_doanh_thu` → `phan_bo_ngan_sach` (`05_phan_bo_ngan_sach.sql`, tính tỷ trọng ngân sách tuần tới) | Có | Trưởng Marketing, Trưởng khối Tài chính, Trưởng nhóm Phân tích kinh doanh |
