# Kiểm tra nhanh · Ca 3 · Target Canada (mùa thu 2012)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 3, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/target-canada-du-lieu-chu.md`.

**Nhóm:** Leveling (1 thành viên)
**Vai trong ca này:** @hoducmanhtemperature (kiêm trưởng nhóm · thư ký · người trình bày · người phản biện)

## 1. Lỗi nên bị chặn ở đâu?

| Lỗi | Lẽ ra phải chặn ở bước nào, bằng quy tắc gì |
| --- | --- |
| Inch thay vì cm | Chặn ngay cổng nhập dữ liệu nhà cung cấp (ingestion/data contract) bằng trường đơn vị bắt buộc `don_vi_do = 'cm'` và kiểm tra biên giá trị vật lý hợp lệ của từng nhóm hàng. |
| Sai thứ tự dài · rộng · cao | Chặn ở bước kiểm tra đầu vào bằng biểu mẫu ghi rõ nhãn từng chiều kèm quy tắc đối chiếu chéo (ví dụ thể tích thùng so với số đơn vị đóng gói và kiểm tra lấy mẫu tại kho nhận hàng). |
| Sai đơn vị tiền | Chặn ở cổng nhập và bước staging bằng ràng buộc cứng `don_vi = 'CAD'` (hoặc `VND` ở CaseCo) kèm quy tắc từ chối bản ghi không khớp tiền tệ thay vì cộng thẳng. |
| Dữ liệu giả để "cho qua" | Chặn bằng quy tắc phát hiện giá trị mặc định/giả (`0`, `1`, `9999`, trùng lặp bất thường) và quy trình ngoại lệ có owner duyệt thay vì cho nhân viên tự nhập đại để vượt kiểm tra. |

## 2. Nguồn sự thật

> "Nguồn sự thật" cho một sản phẩm (hoặc một tài xế ở CaseCo) nghĩa là gì? Một hai câu.

- "Nguồn sự thật" (golden record / system of record) là bản ghi chuẩn duy nhất được tổ chức thống nhất làm căn cứ chính thức cho từng thuộc tính của thực thể (tài xế hoặc sản phẩm), có quy tắc ưu tiên nguồn rõ ràng (survivorship) khi nhiều hệ thống ghi khác nhau và có một owner chịu trách nhiệm.

## 3. Áp vào CaseCo: tài xế Nguyễn Văn An

> Tài xế xuất hiện ở ba hệ thống. Với mỗi trường, hệ thống nào thắng và vì sao?

| Trường | Hệ thống ưu tiên 1 | Lý do |
| --- | --- | --- |
| Họ tên | Hồ sơ giấy tờ (`tai_xe_ho_so`) | Đã đối chiếu trực tiếp với CCCD/giấy tờ tùy thân, giữ đầy đủ dấu tiếng Việt; bản trên ứng dụng và thanh toán bị bỏ dấu hoặc in hoa. |
| Biển số | Hồ sơ giấy tờ (`tai_xe_ho_so`) | Đã đối chiếu giấy đăng ký xe và được cập nhật mới hơn bản tài xế tự khai trên ứng dụng (6/2025 so với 12/2024 ở TX0023). |
| Số điện thoại | Hệ thống thanh toán (`tai_xe_thanh_toan`) | Là nguồn cập nhật gần nhất (11/2026) và gắn với xác thực OTP giao dịch nhận tiền; Steward cần đồng bộ ngược lại sang Hồ sơ và Ứng dụng. |
| Tài khoản nhận tiền | Hệ thống thanh toán (`tai_xe_thanh_toan`) | Là hệ thống duy nhất lưu trữ và xác thực thông tin tài khoản ngân hàng để chi trả cho tài xế. |

## 4. Năm cam kết cho hợp đồng dữ liệu

> Mỗi cam kết phải kiểm tra được: có đơn vị, có ngưỡng bằng số, có số ngày báo trước.

1. Trường `gia_cuoc_vnd` (bảng `chuyen_di`) và `so_tien` (bảng `thanh_toan`) luôn ghi theo đơn vị đồng Việt Nam (`VND`), tỷ lệ đúng đơn vị và không âm đạt **100%** hằng đêm.
2. Tỷ lệ chuyến `trang_thai = 'hoan_thanh'` có đầy đủ `gia_cuoc_vnd` và `ket_thuc_luc` đạt **>= 99,5%** mỗi ngày.
3. Trường `kenh` thuộc đúng 3 giá trị `{ung_dung, doi_tac, doanh_nghiep}` và không trống `doi_tac_id` khi `kenh = 'doi_tac'`, đạt **100%**.
4. Mọi thay đổi schema, tên cột hoặc đơn vị tiền tệ phải được thông báo trước tối thiểu **14 ngày** qua issue nhãn `hop-dong` và email tới toàn bộ các bên dùng đã đăng ký.
5. Mọi vi phạm ngưỡng chất lượng làm sai lệch doanh thu kênh phải được cảnh báo trong vòng **24 giờ** và tạm dừng chạy `phan_bo_ngan_sach` cho tới khi Owner xác nhận đã khắc phục.
