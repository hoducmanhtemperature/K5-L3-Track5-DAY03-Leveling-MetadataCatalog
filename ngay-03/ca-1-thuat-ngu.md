# Kiểm tra nhanh · Ca 1 · Public Health England (7/2020)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 1, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/phe-dinh-nghia-tu-vong.md`.

**Nhóm:** Leveling (1 thành viên)
**Vai trong ca này:** @hoducmanhtemperature (kiêm trưởng nhóm · thư ký · người trình bày · người phản biện)

## 1. Ba phương án, mỗi phương án một câu

| Phương án | Định nghĩa "ca tử vong do COVID" (sự kiện + cửa sổ thời gian + nguồn) |
| --- | --- |
| A · giữ nguyên | Người có kết quả xét nghiệm dương tính với COVID-19 và tử vong vào bất kỳ thời điểm nào sau đó (không có giới hạn cửa sổ thời gian), đối chiếu từ hệ thống xét nghiệm PHE và hồ sơ tử vong NHS/đăng ký hộ tịch. |
| B · 28 ngày | Người có kết quả xét nghiệm dương tính với COVID-19 và tử vong trong vòng 28 ngày kể từ ngày lấy mẫu dương tính đầu tiên, đối chiếu từ hệ thống xét nghiệm PHE và hồ sơ tử vong. |
| C · 60 ngày | Người có kết quả xét nghiệm dương tính với COVID-19 và tử vong trong vòng 60 ngày kể từ ngày lấy mẫu dương tính (hoặc có ghi COVID-19 trên giấy chứng tử sau 60 ngày), tổng hợp từ hệ thống xét nghiệm PHE và giấy chứng tử. |

## 2. Dữ liệu sai hay định nghĩa sai?

> Một hai câu: hệ thống của PHE có ghi sai ca tử vong nào không, hay vấn đề nằm ở chỗ khác?

- Hệ thống của PHE không ghi sai ca tử vong; vấn đề nằm ở **định nghĩa thiếu cửa sổ thời gian** (tính mọi ca tử vong sau xét nghiệm dương tính vô thời hạn, kể cả khi người bệnh đã khỏi và tử vong vì nguyên nhân khác nhiều tháng sau), khiến cùng một dữ liệu gốc cho ra con số khác hẳn các vùng khác ở Vương quốc Anh.

## 3. Ai ký định nghĩa?

> Tên chức danh (không phải phòng ban) của người duyệt, và vì sao không phải đội dữ liệu.

- **Giám đốc Y tế (Chief Medical Officer) / Bộ trưởng Y tế** ký duyệt định nghĩa dùng chung cấp quốc gia, không phải đội dữ liệu, vì chọn cửa sổ 28 ngày hay 60 ngày là quyết định chuyên môn y tế công cộng và chính sách ảnh hưởng đến cách hiểu dịch bệnh và so sánh giữa các vùng; đội dữ liệu chỉ là custodian thực thi và kiểm chứng số liệu.

## 4. Áp vào CaseCo: "chuyến hoàn thành"

> Viết một định nghĩa đủ ba thành phần cho CaseCo. Ba con số ở Phụ lục 3 (5.083, 4.894, 5.247)
> khác nhau vì sao? Định nghĩa của nhóm cho ra con số nào?

- Định nghĩa: Chuyến đi mà tài xế đã bấm kết thúc chuyến (`trang_thai = 'hoan_thanh'`) theo mốc `ket_thuc_luc` trong kỳ báo cáo (2/11–29/11/2026) từ bảng nguồn `chuyen_di`; không tính chuyến bị hủy (`trang_thai = 'huy'`).
- Con số và lý do: Định nghĩa này cho ra **5.083** (Định nghĩa A của Vận hành). Ba con số khác nhau vì mỗi khối đếm một sự kiện và nguồn khác nhau: **5.083** (Vận hành, `chuyen_di`: tài xế bấm kết thúc), **4.894** (Tài chính, `thanh_toan`: trừ thêm 112 thanh toán thất bại và 77 hoàn tiền trong 7 ngày), và **5.247** (Marketing, `su_kien_ung_dung`: đếm lượt đặt không hủy trong 2 phút đầu nên cộng cả 164 chuyến hủy sau 2 phút).
