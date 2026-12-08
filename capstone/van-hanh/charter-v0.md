# Charter quản trị dữ liệu CaseCo · v0 · Nhóm FTS4

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–6 từ fork Ngày 6, kể cả phần sửa theo phản hồi Checkpoint 1. Ngày 7 điền mục "Quản trị AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

- **Danh mục AI** ([danh-muc-ai.csv](../khung-ai/danh-muc-ai.csv)): 10 hệ thống AI (và 4 quy tắc viết tay), trong đó 4 là shadow AI (A11–A14). 2 hệ thống tác động nội bộ cao: A05 phát hiện cuốc gian lận và A10 DriverFast; theo Luật 134 không hệ thống nào ở mức `CAO` (3 `TRUNG_BINH`, 7 `THAP`, mức sơ bộ). Ưu tiên quản trị A10 trước vì ảnh hưởng cơ hội việc làm và nhãn lịch sử đã lệch (tỷ số duyệt theo khu vực 0,66, nhóm tuổi 0,77). Song song, xử lý ngay việc lộ dữ liệu qua A11 và A12 (rủi ro R07, R08 trong [risk-register.csv](../../ngay-07/risk-register.csv)).
- **Kiểm soát dùng lại từ Ngày 3–6** ([vong-doi.csv](../../ngay-07/vong-doi.csv)):
  - Định hình bài toán: cơ sở pháp lý và đồng ý theo mục đích (K6), DPIA (K7).
  - Dữ liệu: catalog và lineage (K1), quy tắc chất lượng (K2), phân loại trường (K3), ma trận truy cập (K4), lịch lưu giữ (K5), đồng ý (K6), yêu cầu của chủ thể (K8).
  - Xây dựng: lineage cột đặc trưng (K1), phân loại trường (K3).
  - Triển khai: ma trận truy cập (K4). Thu hồi: lịch lưu giữ và tiêu hủy (K5), yêu cầu của chủ thể (K8).
- **Kiểm soát mới riêng cho AI:** kiểm định công bằng, biến đại diện và độ bền trước phát hành (M1, giai đoạn Kiểm định); giám sát trôi dạt, khiếu nại và dừng khẩn cấp (M2, Giám sát); con người xem lại, đảo quyết định và giải thích lý do (M3, Triển khai).
- **Quy tắc datasheet** (mẫu: [datasheet.md](../../ngay-07/datasheet.md)): không tập dữ liệu nào được dùng để huấn luyện khi chưa có datasheet đủ 7 mục và có kết luận. Owner tập dữ liệu lập (với DriverFast: Trưởng phòng Tuyển dụng tài xế), Trưởng bộ phận Tuân thủ và Pháp chế duyệt trước mỗi phiên bản; kết luận `CHUA_DUNG_DUOC`, hoặc điều kiện chưa đạt, thì không huấn luyện.
- **Thuộc tính giữ riêng để kiểm định** ([quyet-dinh-thuoc-tinh.csv](../../ngay-07/quyet-dinh-thuoc-tinh.csv)): `gioi_tinh`, `tuoi`, `khu_vuc` không vào mô hình, chỉ dùng để đo tỷ lệ duyệt theo nhóm. `hon_nhan` bỏ hẳn.
- **Bốn yêu cầu kiểm được theo nguyên tắc OECD** ([yeu-cau-kiem-duoc.csv](../../ngay-07/yeu-cau-kiem-duoc.csv)):

| Mã (nguyên tắc) | Chỉ số | Ngưỡng | Owner | Nhịp kiểm |
|---|---|---|---|---|
| Y1 (quyền con người) | Tỷ số tỷ lệ duyệt thấp nhất / cao nhất theo giới tính, nhóm tuổi, khu vực | ≥ 0,80 ở mọi nhóm | Trưởng phòng Tuyển dụng tài xế | Mỗi phiên bản |
| Y2 (minh bạch) | Tỷ lệ thông báo từ chối có lý do chính và hướng dẫn khiếu nại | 100%; phản hồi trong 3 ngày làm việc | Trưởng phòng Tuyển dụng tài xế | Hằng tháng |
| Y3 (an toàn) | Độ lệch tỷ lệ duyệt và F1 trên 100 hồ sơ chấm lại | Lệch ≤ 5 điểm phần trăm; F1 ≥ 0,80 | Giám đốc Vận hành | Hằng tháng |
| Y4 (trách nhiệm giải trình) | Tỷ lệ hồ sơ từ chối được người duyệt lại; thời gian phúc khảo | 100%; ≤ 5 ngày làm việc | Trưởng phòng Tuyển dụng tài xế | Mỗi quyết định |
