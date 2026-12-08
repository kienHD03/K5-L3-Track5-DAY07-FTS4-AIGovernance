# Datasheet: tập huấn luyện mô hình DriverFast

> Mẫu theo Gebru và cộng sự, *Datasheets for Datasets* (Communications of the ACM, 2021), rút gọn còn 7 mục.
> Mỗi câu trả lời 1–3 câu, có con số khi có thể. Số liệu lấy từ ket-qua/so-lieu-datasheet.md sau khi chạy
> `python3 scripts/kiem_datasheet.py`. Xóa mọi dấu … khi điền xong.

**Nhóm:** FTS4
**Phiên bản tập dữ liệu:** v1 · chỉ giữ nguồn S1B_APP (2025–2026), 977 hồ sơ sau khi lọc 23 hồ sơ đã phản đối huấn luyện · lập ngày 08/12/2026

## 1. Động cơ
- Tập dữ liệu được lập để làm gì? Ai yêu cầu, ai bỏ tiền? Để huấn luyện DriverFast, mô hình đề xuất duyệt/từ chối hồ sơ tài xế nhằm rút thời gian xét từ 5 ngày xuống 1 ngày; do Phòng Tuyển dụng tài xế CaseCo yêu cầu và CaseCo cấp ngân sách.
- Mô hình học từ tập này sẽ đưa ra quyết định gì, cho ai? Mô hình đưa ra **đề xuất** duyệt hay từ chối cho từng ứng viên tài xế; quyết định cuối do nhân viên tuyển dụng xác nhận (Y4), nên tác động trực tiếp tới cơ hội việc làm của ứng viên.

## 2. Thành phần
- Mỗi dòng là gì? Có bao nhiêu dòng sau khi lọc? Mỗi dòng là một hồ sơ ứng tuyển tài xế nộp qua app CaseCo; sau khi chỉ giữ S1B_APP (1.000 hồ sơ) và bỏ 23 hồ sơ phản đối còn **977 hồ sơ**, nhãn `ket_qua` gồm 977 quyết định của nhân viên tuyển dụng.
- Tỷ trọng theo giới tính, nhóm tuổi, khu vực; nhóm nào dưới 15%? Nam 855 (88%), **Nữ 122 (12%)**; tuổi 30-39 43%, <30 27%, 40-49 26%, **50+ chỉ 40 hồ sơ (4%)**; nội thành 44%, ngoại thành 37%, tỉnh lân cận 20%. Hai nhóm dưới 15% là Nữ và 50+. Tỷ số tỷ lệ duyệt thấp nhất/cao nhất: giới 0,88; nhóm tuổi **0,77** (50+ duyệt 42% so với 55% dù điểm test 74,1 cao hơn 73,0); khu vực **0,66** (tỉnh lân cận duyệt 38% so với 57% dù điểm test 73,0 so với 73,6).
- Dữ liệu thiếu có dồn vào một nhóm không? Có: `nam_kinh_nghiem` trống ở **25% hồ sơ nữ** so với 3% hồ sơ nam; đây là cột duy nhất có dữ liệu thiếu.
- Có cột nào nhận diện được người, hay đoán được thuộc tính nhạy cảm (biến đại diện)? `ho_ten` nhận diện trực tiếp và tên đệm đoán được giới tính hoàn toàn (Cramér's V = **1,00**); `thiet_bi` đoán được nhóm tuổi (V = **0,33**); việc `nam_kinh_nghiem` bị trống liên quan tới giới tính (V = **0,30**). Ba cột này đều không vào mô hình; `loai_xe` (V ≤ 0,08) được giữ làm đặc trưng.

## 3. Thu thập
- Từng nguồn được thu thập thế nào, mục đích ban đầu là gì, có sự đồng ý cho việc huấn luyện không? S1A_APP (900 hồ sơ, 2023–2024) và S1B_APP (1.000 hồ sơ, 2025–2026) do ứng viên tự nộp qua app để xét tuyển; chỉ S1B có ô đồng ý riêng, không bật sẵn, cho "huấn luyện mô hình". S2_MOI_GIOI (450 hồ sơ) mua từ môi giới với giá 120 triệu đồng, mục đích không rõ, không có bằng chứng đồng ý; S3_DOI_TAC (250 hồ sơ) chuyển giao theo hợp đồng sáp nhập chỉ để "phục vụ vận hành".
- Nguồn nào bị loại, vì sao? Loại S1A (đồng ý chung chung "cải thiện dịch vụ", không cụ thể cho huấn luyện), S2 (không có căn cứ đồng ý, nhãn do môi giới gán có tương quan với điểm test chỉ **-0,11**) và S3 (vượt mục đích hợp đồng, tiêu chí tuyển của hãng cũ). Tổng cộng loại 1.600/2.600 hồ sơ, đã báo Pháp chế về S2 và S3.

## 4. Tiền xử lý và gán nhãn
- Nhãn `ket_qua` do ai gán, theo tiêu chí gì? Nhãn có thể mang thiên lệch nào của người gán? Nhãn là quyết định duyệt/từ chối của nhân viên tuyển dụng CaseCo; tương quan với điểm test chỉ **+0,40**, nên phần lớn quyết định dựa vào yếu tố khác năng lực đo được. Nhãn lặp lại thiên lệch của người duyệt: ứng viên tỉnh lân cận (38% so với 57%), nhóm 50+ (42% so với 55%) và nữ (48% so với 54%) bị duyệt thấp hơn dù điểm test bằng hoặc cao hơn, nên mô hình học từ nhãn này sẽ tái tạo thiên lệch đó như vụ Amazon.
- Nhóm đã lọc bỏ những dòng nào (ví dụ hồ sơ đã phản đối), bỏ cột nào? Lọc bỏ 23 hồ sơ `phan_doi_huan_luyen=co` và toàn bộ 1.600 hồ sơ của S1A, S2, S3. Bỏ 7 cột (`nguon`, `nam`, `ho_ten`, `thiet_bi`, `nam_kinh_nghiem`, `hon_nhan`, `phan_doi_huan_luyen`); giữ `ma_ho_so` làm khóa, 3 cột `tuoi`, `gioi_tinh`, `khu_vuc` ở KIEM_DINH, chỉ 3 đặc trưng `loai_xe`, `so_vi_pham`, `diem_bai_test` vào mô hình.

## 5. Mục đích sử dụng
- Được dùng cho việc gì? Huấn luyện và kiểm định DriverFast để **đề xuất** thứ tự ưu tiên xét hồ sơ tài xế, luôn có nhân viên tuyển dụng xác nhận cuối (100% hồ sơ từ chối được người duyệt lại, Y4), và đo công bằng trên 3 cột KIEM_DINH trước mỗi phiên bản.
- Không được dùng cho việc gì? (ít nhất 2 điều) (1) Không tự động từ chối ứng viên mà không có người xem xét lại; (2) không dùng để đánh giá, xếp hạng hay sa thải tài xế đang làm việc, hoặc chấm điểm tín dụng, bảo hiểm; (3) không bán, chia sẻ cho đối tác hay dùng để huấn luyện mô hình khác ngoài phạm vi đồng ý của S1B; (4) không dùng `gioi_tinh`, `tuoi`, `khu_vuc` làm đầu vào của bất kỳ mô hình tuyển chọn nào.

## 6. Phân phối
- Ai được truy cập tập này, ở dạng nào (dùng ma trận truy cập Ngày 5)? Có chia sẻ ra ngoài CaseCo không? Tập gồm dữ liệu cá nhân cơ bản gắn với ứng viên nên xếp lớp **MAT** (như `ho_ten` trong [`ngay-05/phan-loai-truong.csv`](https://github.com/kienHD03/K5-L3-Track5-Day05-FTS4-SecurityLifecycle/blob/d7d91ec4b911162aa34c6337422fbc5339e8baf2/ngay-05/phan-loai-truong.csv)); theo [`ngay-05/ma-tran-truy-cap.csv`](https://github.com/kienHD03/K5-L3-Track5-Day05-FTS4-SecurityLifecycle/blob/d7d91ec4b911162aa34c6337422fbc5339e8baf2/ngay-05/ma-tran-truy-cap.csv), `nha_khoa_hoc_du_lieu` chỉ nhận lớp MAT ở dạng **TOKEN** (`ma_ho_so` token hóa bằng khóa do Trưởng phòng An ninh thông tin giữ, không có `ho_ten`) và 3 cột KIEM_DINH chỉ ở dạng **TONG_HOP** theo nhóm; `van_hanh_tai_xe`, `marketing`, `tong_dai_vien` có quyền **KHONG** với lớp MAT nên không truy cập tập này (nhân viên tuyển dụng chỉ xem hồ sơ từng ứng viên qua quyền `CHE` + `co_ticket;trong_ca` cho mục đích `duyet_ho_so_tai_xe`). Ma trận Ngày 5 chỉ cho mục đích `huan_luyen_mo_hinh_gia`, nên phải thêm dòng mới cho mục đích huấn luyện DriverFast và được owner duyệt trước khi cấp quyền; không chia sẻ ra ngoài CaseCo.

## 7. Bảo trì
- Ai là owner của tập dữ liệu? Bao lâu cập nhật một lần? Owner là **Trưởng phòng Tuyển dụng tài xế** (Data Engineering chỉ là custodian); cập nhật mỗi quý và trước mỗi lần huấn luyện lại, mỗi lần chạy lại `kiem_datasheet.py` và tăng phiên bản datasheet.
- Khi ứng viên yêu cầu xóa hay phản đối, dữ liệu và mô hình được xử lý thế nào? Theo quy trình yêu cầu của chủ thể Ngày 6 (K8), trong thời hạn của Nghị định 356/2025 Điều 5: tra `ma_ho_so`, xóa hoặc gắn `phan_doi_huan_luyen=co` để hồ sơ bị lọc khỏi tập; phiên bản mô hình kế tiếp (huấn luyện lại tối đa sau 1 quý) không còn học từ hồ sơ đó, và nhật ký xử lý được lưu làm bằng chứng.

**Kết luận:** DUNG_CO_DIEU_KIEN

> Chọn một: DUNG_DUOC · DUNG_CO_DIEU_KIEN · CHUA_DUNG_DUOC. Nếu có điều kiện, viết điều kiện thành yêu cầu Y5, Y6
> trong ngay-07/yeu-cau-kiem-duoc.csv.

Lý do kết luận (2–3 câu): Chỉ S1B_APP có sự đồng ý hợp lệ cho huấn luyện, và sau khi lọc còn 977 hồ sơ, không còn hồ sơ phản đối nào, không còn thuộc tính nhạy cảm hay biến đại diện (V ≥ 0,2) nào trong đặc trưng. Nhưng nhãn lịch sử thiên lệch rõ (tỷ số duyệt theo khu vực 0,66 và nhóm tuổi 0,77, dưới 0,8) và nhóm nữ chỉ 12% (< 15%), nên chỉ được huấn luyện khi đạt Y5 (0 hồ sơ phản đối, mọi đặc trưng V < 0,20) và Y6 (nữ ≥ 15%, tỷ số duyệt theo khu vực ≥ 0,80 sau rà soát nhãn) trong `yeu-cau-kiem-duoc.csv`.
