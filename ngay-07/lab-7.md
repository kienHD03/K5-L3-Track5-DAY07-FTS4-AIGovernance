# Lab 7: ghi chép của nhóm

**Nhóm:** FTS4   **Thành viên có mặt:** `@kienHD03`, `@emvuthosan`, `@LETHESHIYING`, `@bngcVu`

## Ba câu hỏi
1. Nguồn dữ liệu nào nhóm tranh luận lâu nhất trước khi quyết định? Điều gì làm nhóm chốt? Khó quyết nhất là S1A_APP (900 hồ sơ, tương quan điểm test với nhãn +0,42, không ai phản đối), vì số liệu trông không kém S1B_APP (+0,40). Chốt `LOAI` vì điều khoản 2023–2024 chỉ ghi chung "cải thiện dịch vụ", không phải đồng ý cho mục đích huấn luyện; chất lượng nhãn tốt không thay được cơ sở pháp lý.
2. Số liệu nào trong ket-qua/so-lieu-datasheet.md làm nhóm bất ngờ nhất, và nó thay đổi quyết định nào? Tỷ lệ duyệt ở tỉnh lân cận chỉ 38% so với 57% ở nội và ngoại thành (tỷ số 0,66), trong khi điểm test gần như bằng nhau (73,0 so với 73,6). Con số này làm `khu_vuc` chuyển sang `KIEM_DINH` thay vì làm đặc trưng, và là một lý do kết luận `DUNG_CO_DIEU_KIEN` kèm điều kiện Y6.
3. Bỏ cột `gioi_tinh` có làm mô hình hết thiên lệch theo giới không? Dẫn một con số để trả lời. Không. Tên đệm tách từ `ho_ten` đoán được giới tính hoàn toàn (Cramér's V = 1,00) và việc `nam_kinh_nghiem` bị trống cũng lộ giới tính (V = 0,30). Dù đã bỏ cả hai cột, nhãn lịch sử vẫn duyệt nữ 48% so với nam 54% dù điểm test của nữ cao hơn (75,4 so với 73,2), nên vẫn phải giữ `gioi_tinh` riêng để đo kết quả mô hình.
4. Hệ thống nào có mức theo luật (NĐ 142) khác xa tác động nội bộ? Mục nào của Danh mục QĐ 33/2026 nhóm phải đọc kỹ phạm vi mới chốt được? A10 DriverFast (ảnh hưởng cơ hội việc làm) và A05 phát hiện cuốc gian lận (ảnh hưởng thu nhập tài xế) đều `THAP` theo luật dù tác động nội bộ `CAO`. Mục phải đọc kỹ phạm vi là VI.5 (chấm điểm hồ sơ): chỉ áp cho quản lý nhà nước, dịch vụ công thuộc Bộ Xây dựng, nên không bao gồm tuyển dụng tài xế của doanh nghiệp tư nhân.

## Câu hỏi nhóm mang sang Ngày 8
- DriverFast không thuộc Danh mục QĐ 33/2026 nên theo luật là THAP, dù tác động lên ứng viên là CAO. Nếu muốn đề xuất bổ sung tuyển dụng vào Danh mục (NĐ 142 Điều 7 khoản 2, Điều 8 khoản 1), cần bằng chứng gì? Nhân viên tuyển dụng có giám sát thực chất (Điều 8 khoản 2 điểm b) không?
  - Bằng chứng cần có: chênh lệch duyệt đo trên 977 hồ sơ (khu vực 0,66; nhóm tuổi 0,77); số ứng viên bị ảnh hưởng mỗi năm và khả năng khiếu nại, đảo quyết định (hai mục này nhóm chưa có số liệu).
  - Giám sát thực chất: chưa chứng minh được. Y4 yêu cầu 100% hồ sơ từ chối có người duyệt lại, nhưng chưa đo tỷ lệ người duyệt đổi đề xuất, thời gian xem mỗi hồ sơ, và mục tiêu rút thời gian xét từ 5 ngày xuống 1 ngày có thể khiến người duyệt bấm theo mô hình.

## Trợ lý AI đã dùng
- Claude Code soạn nháp bốn câu trả lời, câu hỏi mang sang Ngày 8 trong file này và mục "Quản trị AI" của `capstone/van-hanh/charter-v0.md`, dựa trên các file của nhóm trong repo. Nhóm đối chiếu lại với số liệu và slide trước khi nộp.
