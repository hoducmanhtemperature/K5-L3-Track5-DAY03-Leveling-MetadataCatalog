# Charter quản trị dữ liệu CaseCo · v0 · Nhóm Leveling

> Charter này lớn dần qua 13 ngày. Ngày 3 chỉ bắt buộc mục "Glossary & catalog". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Chép bảng RACI nhóm làm ở Ngày 2 vào đây ở Ngày 12.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Chủ tịch hội đồng dữ liệu (Trưởng văn phòng governance điều phối, các trưởng khối là owner của từng bộ dữ liệu trong mảng mình).
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): 11/11 bộ dữ liệu (100%) đo ngày 2026-12-02.
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): Duy trì độ phủ catalog 100% (100% bảng đưa vào báo cáo quản trị có đủ owner, mô tả đã duyệt và phân loại dữ liệu cá nhân) trước 2027-03-02, kèm chỉ số chất lượng 0% bộ dữ liệu xuất hiện trong lineage tự động mà thiếu dòng trong catalog và tỷ lệ thuật ngữ dùng chung có đủ 3 thành phần đạt 100%.
- Quy tắc mô tả do AI viết: Mọi mô tả do AI soạn phải mở đầu bằng thẻ `[AI, chưa duyệt]`; dòng còn thẻ này không được tính vào độ phủ "mô tả đã duyệt" cho đến khi steward của mảng kiểm tra, sửa và gỡ thẻ.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): Steward của mảng đề xuất bản nháp (`Nháp`) kèm sự kiện, khoảng thời gian, hệ thống nguồn và phần không tính; thuật ngữ dùng trong 1 khối do trưởng khối (owner) duyệt, thuật ngữ dùng chung nhiều khối do Chủ tịch hội đồng dữ liệu ký duyệt sang trạng thái `Đã duyệt` kèm số phiên bản và ngày hiệu lực; thay đổi nghĩa bắt buộc tăng phiên bản.
- Nhịp rà lại catalog và glossary: Rà soát hằng tháng đối với bảng mới và các cột CDE, và rà soát toàn diện mỗi quý trước kỳ họp Ban chỉ đạo dữ liệu.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: Có thể bị làm đẹp bằng cách gán đại tên phòng ban/IT làm owner, để AI sinh mô tả hàng loạt rồi xóa thẻ `[AI, chưa duyệt]` mà không kiểm chứng, hoặc cố tình bỏ bớt bảng ra khỏi catalog để nâng tỷ lệ %. Nhóm chặn bằng 3 lớp: chạy kiểm tra tự động `python3 -m labkit --ngay-4` (chặn owner là custodian/đơn vị và đối chiếu với `lineage-tu-dong.md`), bắt buộc ghi tên steward duyệt từng mô tả, và lấy mẫu kiểm tra ngẫu nhiên 20% dòng catalog mỗi quý trong phiên Hội đồng dữ liệu.

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4.

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

## Vòng đời và lưu giữ

Điền ở Ngày 8.
