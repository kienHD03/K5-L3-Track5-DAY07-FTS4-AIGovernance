# TEAM · Track 5 · Day 07

- **Tên nhóm:** FTS4
- **Lớp:** K5 · L3 · Track 5
- **Nhóm đọc chéo datasheet của chúng tôi:**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 7 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | `@kienHD03` | | | Chu trình 1 (`ngay-07/vong-doi.csv`), Chu trình 2 (`ngay-07/su-co.csv`), Chu trình 3 & điều kiện Y5–Y6 (`ngay-07/yeu-cau-kiem-duoc.csv`) |
| 2 | `@emvuthosan` | | | Trọn gói Lab A (`ngay-07/quyet-dinh-nguon.csv`, `ngay-07/quyet-dinh-thuoc-tinh.csv`, `ngay-07/datasheet.md`, `ket-qua/so-lieu-datasheet.md`) |
| 3 | `@LETHESHIYING` | | | Lab B Bước 7–8 (`ngay-07/khao-sat-phan-loai.csv`, `capstone/khung-ai/danh-muc-ai.csv`) |
| 4 | `@bngcVu` | | | Lab B Bước 9 (`ngay-07/risk-register.csv`), ghi chép (`ngay-07/lab-7.md`), Capstone (`capstone/van-hanh/charter-v0.md`), kiểm định tổng thể (`labkit`) |

## Vai trong ba chu trình và Lab 7

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to mô tả nguồn và sự cố, giữ giờ, đối chiếu khái niệm trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-07/lab-7.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · vòng đời AI | `@kienHD03` | `@emvuthosan` | `@LETHESHIYING` |
| Chu trình 2 · rủi ro AI | `@emvuthosan` | `@LETHESHIYING` | `@bngcVu` |
| Chu trình 3 · yêu cầu kiểm được | `@LETHESHIYING` | `@bngcVu` | `@kienHD03` |
| Lab 7 | `@emvuthosan`; `@LETHESHIYING` | `@kienHD03` | `@bngcVu` |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @kienHD03

- Việc đã làm: Hoàn thành bản đồ vòng đời AI (`ngay-07/vong-doi.csv`) với 8 kiểm soát Ngày 3–6 và 3 kiểm soát AI mới (`M1`–`M3`), phân tích 6 sự cố AI thực tế theo khung NIST và Luật 134 (`ngay-07/su-co.csv`), và chuyển hóa 6 yêu cầu kiểm được `Y1`–`Y6` phủ 5/5 nguyên tắc OECD (`ngay-07/yeu-cau-kiem-duoc.csv`).
- Điều học được: Kiểm soát quản trị dữ liệu cũ (Ngày 3–6) chủ yếu tập trung ở giai đoạn chuẩn bị dữ liệu và thu hồi, để trống giai đoạn kiểm định trước phát hành và giám sát vận hành; đồng thời nguyên tắc AI chỉ có giá trị quản trị khi gắn với chỉ số đo, ngưỡng số cụ thể và owner là chức danh nghiệp vụ.

### @emvuthosan

- Việc đã làm: Hoàn thành trọn Lab A cho DriverFast: quyết định nguồn (`ngay-07/quyet-dinh-nguon.csv`) loại S1A, S2, S3 và chỉ giữ S1B_APP có đồng ý riêng, lọc 23 hồ sơ phản đối còn 977 hồ sơ; phân loại 15 cột (`ngay-07/quyet-dinh-thuoc-tinh.csv`) với `gioi_tinh`, `tuoi`, `khu_vuc` ở `KIEM_DINH`, bỏ `ho_ten` (V = 1,00), `thiet_bi` (V = 0,33), `nam_kinh_nghiem`; xuất `ket-qua/so-lieu-datasheet.md` và viết đủ 7 mục `ngay-07/datasheet.md` với kết luận `DUNG_CO_DIEU_KIEN`, chuyển hai điều kiện thành Y5, Y6.
- Điều học được: Bỏ thuộc tính nhạy cảm khỏi mô hình chưa đủ để hết thiên lệch: nhãn do người gán đã mang thiên lệch (tỉnh lân cận chỉ được duyệt 38% so với 57% dù điểm test gần như bằng nhau, tỷ số 0,66) và biến đại diện như tên đệm, loại điện thoại hay ô kinh nghiệm bị trống vẫn "lộ" giới tính, tuổi; vì vậy phải giữ thuộc tính nhạy cảm riêng để kiểm định công bằng thay vì xóa hẳn.

### @LETHESHIYING

- Việc đã làm: Hoàn thành phân loại 14 phản hồi khảo sát trong `ngay-07/khao-sat-phan-loai.csv` (8 `CHINH_THUC`, 4 `SHADOW`, 1 `TRUNG_LAP`, 1 `TRANH_LUAN`) và cập nhật `capstone/khung-ai/danh-muc-ai.csv` với 10 hệ thống AI, gồm 4 công cụ shadow. Tôi đã chạy `kiem_khao_sat.py` và `kiem_danh_muc_ai.py` để kiểm tra định dạng; kết quả cũng cho thấy A05 và A10 có tác động nội bộ `CAO` dù mức theo luật được ghi là `THAP`.
- Điều học được: Tôi học được rằng cần phân loại hệ thống AI theo cách nó được sử dụng và mức độ con người can thiệp; cùng một công nghệ ở hai phòng ban có thể là hai cách dùng khác nhau. Khi bằng chứng còn thiếu, như bảng tính hồi quy hoặc việc hai chatbot A06 có cùng hệ thống kỹ thuật hay không, cần ghi rõ điều cần xác nhận thay vì kết luận chắc chắn. Mức rủi ro theo luật cũng cần được phân biệt với tác động thực tế lên người bị ảnh hưởng.

### @bngcVu

- Việc đã làm: Lập risk register (`ngay-07/risk-register.csv`) gồm 10 rủi ro, trong đó 4 rủi ro của DriverFast dùng số liệu Lab A và 4 rủi ro của công cụ shadow AI (A11–A14); hoàn thiện ghi chép `ngay-07/lab-7.md` và mục "Quản trị AI" của charter (bản nháp do trợ lý AI soạn); chạy `python -m labkit --capstone` để kiểm tra hình thức toàn bài.
- Điều học được: Mức rủi ro theo luật và tác động thật lên con người có thể khác xa nhau (DriverFast là `THAP` theo luật nhưng tác động `CAO` tới cơ hội việc làm), nên risk register nội bộ phải chấm theo khả năng và tác động; công cụ shadow AI như trợ lý lập trình hay chatbot miễn phí có điểm rủi ro cao ngang DriverFast.
