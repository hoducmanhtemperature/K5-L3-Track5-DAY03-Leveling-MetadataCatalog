# TEAM · Track 5 · Day 03

- **Tên nhóm**: Leveling (1 thành viên)
- **Lớp**: K5-L3-Track5

## Thành viên và mảng trong Lab 3

Điền một dòng cho mỗi thành viên. Lab chia hai mảng: **nghiệp vụ** (thuật ngữ, catalog, golden record, hợp đồng) và **kỹ thuật** (chạy pipeline, lineage tự động, tìm lỗi). Một người làm quan sát viên giữ phiếu chấm.

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Mảng trong lab | Phần việc phụ trách |
|---:|---|---|---|---|---|
| 1 | @hoducmanhtemperature | | | Nghiệp vụ, Kỹ thuật, Quan sát viên | Chạy pipeline và lineage tự động, tìm lỗi đơn vị `nghin_VND` của HK02, soạn 10 thuật ngữ, lập catalog 11 bộ dữ liệu, vẽ lineage, viết golden record tài xế, data contract bảng `chuyen_di`, hoàn thiện charter, bảng trưởng thành và 3 phiếu kiểm tra nhanh |

## Vai trong ba ca

Vai đổi sau mỗi ca: **dẫn** (giữ nhịp, giữ câu hỏi), **ghi** (điền file kiểm tra nhanh), **trình bày** (nói thay nhóm), **phản biện** (tìm chỗ yếu trong lập luận).

| Ca | Dẫn | Ghi | Trình bày | Phản biện |
|---|---|---|---|---|
| Ca 1 · PHE | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |
| Ca 2 · Citigroup | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |
| Ca 3 · Target Canada | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được. Bài viết cá nhân nộp riêng trên LMS.

### @hoducmanhtemperature

- **Phần tôi đã đóng góp**: Thực hiện trọn vẹn cả hai mảng nghiệp vụ và kỹ thuật của Lab 3 và mốc trước Ngày 4: chạy `chay_pipeline.py` và `lineage.py`, đối chiếu SQL để chứng minh mức giảm −18,9% của kênh `doi_tac` là lỗi đơn vị `nghin_VND` trên 67 dòng `HK02`, hoàn thiện 10 thuật ngữ, catalog 11 bộ dữ liệu, lineage vẽ tay so với tự động, golden record tài xế, data contract `chuyen_di`, charter và bảng mức trưởng thành.
- **Điều tôi học được**: Một con số giảm gần 19% trên dashboard không thể kết luận là sụt giảm thị trường khi chưa truy ngược lineage tới nguồn và kiểm tra đơn vị dữ liệu; đồng thời lineage tự động từ SQL vẫn có thể bỏ sót các cạnh phát sinh trong mã nguồn ứng dụng (`su_kien_ung_dung --> chuyen_di`), nên cần kết hợp cả lineage tự động, catalog có owner nghiệp vụ và data contract có ngưỡng số đo được.

Fork của bài lab hiển thị công khai. Dùng tên GitHub và để trống hai cột họ tên, MSSV trong bản đẩy lên fork. Nếu lớp cần các thông tin này, điền vào bản riêng và gửi qua kênh do giảng viên chỉ định.
