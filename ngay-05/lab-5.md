# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm XuSo36

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1,00 | 0,14 | 0,25 | Không có (0 báo nhầm) |
| Sau khi sửa | EMAIL, SDT, CCCD, BIEN_SO, STK, THE (6 loại bắt buộc; F1 tổng trên tập dev theo script) | 1,00 | 0,70 | 0,83 | Không có (0 báo nhầm) |

- Bộ nhận diện nào khó nhất, vì sao: `STK` và `CCCD` (cùng là dãy 9–14 chữ số nên rất dễ nhầm với mã đơn khiếu nại 12 số bắt đầu bằng 0, mã giao dịch 16 số hoặc hotline `1900 6868`). Nhóm phải đặt điểm khởi đầu thấp hơn ngưỡng `0,5` và kết hợp `ngu_canh`, `loai_tru`, cùng kiểm tra `ma_tinh_cccd` (cho `CCCD`) và `luhn` (cho `THE`). Ngoài ra `HO_TEN` và `DIA_CHI` khó nhận diện bằng regex thuần vì không có định dạng cố định nên thực tế cần mô hình NLP/NER.
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): Khi che dữ liệu trước khi chia sẻ, bỏ sót dữ liệu cá nhân đắt hơn báo nhầm vì làm rò rỉ thông tin nhạy cảm. Dù trên tập dev đạt 0 báo nhầm cho 6 loại bắt buộc, nhóm chấp nhận rủi ro báo nhầm nhỏ ở các dãy 9–14 chữ số đứng gần từ khóa `tài khoản` / `chuyển khoản` (ví dụ mã tham chiếu giao dịch bị che thành `<STK>`) vì không làm hỏng mục đích phân tích nội dung chat.
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): `Nhóm` tự xây dựng dựa trên hướng dẫn Presidio-style trong Handout 13 (mẫu regex, điểm, ngữ cảnh, loại trừ, kiểm tra `luhn` và `ma_tinh_cccd`) và tinh chỉnh trực tiếp qua kiểm thử trên `du-lieu/chat_dev.csv`.

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | `token` | Nhà khoa học dữ liệu | Cần nối bảng `chat_ho_tro` với `chuyen_di` theo khách hàng mà không lộ số điện thoại thật; cùng số ra cùng mã `TK_SDT_...` |
| CCCD | `thay:<CCCD>` | Nhà khoa học dữ liệu / Tổng đài viên | Không ai cần giá trị số CCCD trong chat để phân tích hay tra cứu chung; thay bằng nhãn giúp giữ ngữ cảnh câu mà không lộ chữ số nào |
| STK | `thay:<STK>` | Nhà khoa học dữ liệu / Tổng đài viên | Số tài khoản ngân hàng là dữ liệu nhạy cảm, không cần nối bảng trong tập chat; thay bằng nhãn để tránh rò rỉ tài chính |
| THE | `che:4` | Tổng đài viên / Hỗ trợ thanh toán | Giữ 4 số cuối thẻ (khớp trường `so_the_4_so_cuoi` và chuẩn PCI-DSS) để tổng đài đối chiếu giao dịch với khách mà không thấy 16 số thẻ |
| HO_TEN | `thay:<HO_TEN>` | Nhà khoa học dữ liệu | Không cần tên thật để phân tích nội dung hỗ trợ; thay bằng nhãn giúp bảo vệ danh tính (lưu ý bộ nhận diện hiện chưa bật regex cho `HO_TEN`) |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: Toán tử **`token`** (HMAC-SHA256 với khóa bí mật) làm được vì nó **tất định** — cùng một số điện thoại sau chuẩn hóa sẽ ra cùng một mã `TK_SDT_...`, nên nối bảng và đếm theo khách được. Toán tử `thay` đổi mọi số điện thoại thành cùng một chuỗi `<SDT>` nên mất khả năng phân biệt các khách hàng khác nhau. Vì token tất định cho phép liên kết nhiều tập dữ liệu với nhau, nhóm chỉ dùng `token` cho đúng trường cần nối (`SDT`), không dùng cho `CCCD`, `STK` hay `THE`.
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: Khóa `CASECO_KHOA_TOKEN` do **Custodian (Data Engineering / IT — bộ phận quản trị khóa/KMS)** giữ ngoài repo và tách biệt hoàn toàn với người nhận dữ liệu (nhà khoa học dữ liệu không được giữ khóa). Nhân viên tổng đài bình thường làm việc trên bản che (`CHE`), và chỉ được thấy số thật (`DAY_DU`) khi **khách hàng mở yêu cầu hỗ trợ (`co_ticket`) và tổng đài viên đang trong ca làm việc (`trong_ca`)** để gọi lại xử lý sự cố.
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: **Không được dán vào trợ lý AI công cộng.** Dù 6 loại bắt buộc đã được che/token hóa, bản đã che vẫn thuộc lớp **`MAT`** (không phải `CONG_KHAI`) vì hai lý do: (1) `SDT` dùng `token` tất định nên vẫn là **dữ liệu cá nhân đã giả danh** (có thể suy ngược nếu kết hợp nguồn dữ liệu bổ sung), và (2) kiểm tra thực tế 15 dòng đầu `ket-qua/chat_kiem_da_che.csv` cho thấy vẫn còn sót `HO_TEN` thật (ví dụ tên chủ tài khoản, tên tài xế) do bộ nhận diện chưa bật `HO_TEN`/`DIA_CHI`.

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | CẤP (`hanh_khach.ho_ten`: `DAY_DU`; `hanh_khach.so_dien_thoai`: `DAY_DU`) | Đồng ý — tổng đài viên có ticket và đang trong ca nên cần tên và số thật để gọi lại khách | Không sửa |
| Y02 | TỪ CHỐI (`tai_xe.so_cccd`: `KHONG` — mục đích `goi_lai_khach` không nằm trong danh sách cho phép) | Đồng ý — gọi lại khách không cần số CCCD của tài xế | Không sửa |
| Y03 | CẤP (`chuyen_di.diem_don_vi_do_kinh_do`: `TOKEN`; `chuyen_di.gia_cuoc_vnd`: `DAY_DU`) | Đồng ý — nhà khoa học dữ liệu chỉ nhận bản token hóa cho tọa độ Hạn chế và giá cước Nội bộ để huấn luyện mô hình giá trong ca | Không sửa |
| Y04 | CẤP (`hanh_khach.so_dien_thoai`: `TOKEN`; `chuyen_di.lich_su_chuyen`: `TOKEN`) | Đồng ý — dùng `TOKEN` cho phép nối bảng theo khách trong ca mà không lộ số điện thoại gốc hay danh tính thật | Không sửa |
| Y05 | CẤP (`hanh_khach.email`: `DAY_DU`; `hanh_khach.dong_y_tiep_thi`: `DAY_DU`) | Đồng ý — Marketing cần email và cờ đồng ý tiếp thị để gửi khuyến mãi đúng đối tượng đã đồng ý; ma trận hiện chỉ yêu cầu `trong_ca`, không yêu cầu ticket | Không sửa |
| Y06 | TỪ CHỐI (`chuyen_di.diem_don_vi_do_kinh_do`: `KHONG` — theo ma trận) | Đồng ý — Marketing không được truy cập dữ liệu vị trí nhạy cảm (lớp `HAN_CHE`) để gửi khuyến mãi | Không sửa |
| Y07 | CẤP (`tai_xe.anh_cccd`: `DAY_DU`; `tai_xe.so_cccd`: `DAY_DU`) | Đồng ý — vận hành tài xế có ticket duyệt hồ sơ và đang trong ca nên được xem ảnh và số CCCD để xác minh eKYC | Không sửa |
| Y08 | TỪ CHỐI (`tai_xe.khai_bao_suc_khoe`: `KHONG` — thiếu điều kiện `co_ticket, trong_ca`) | Đồng ý — truy cập ngoài ca, không có ticket, đồng thời mục đích xếp ca không được dùng dữ liệu sức khỏe nhạy cảm | Không sửa |
| Y09 | TỪ CHỐI (`ho_tro.noi_dung_chat`: `KHONG` — thiếu điều kiện `trong_ca`) | Đồng ý — tổng đài viên tra cứu khiếu nại ngoài ca bị chặn theo điều kiện ABAC (`trong_ca`) dù có ticket | Không sửa |
| Y10 | CẤP (`bao_cao.doanh_thu_theo_kenh_tuan`: `DAY_DU`) | Đồng ý — báo cáo tổng hợp theo tuần không chứa dữ liệu cá nhân (lớp `NOI_BO`); mục đích phân tích kênh được cho phép, ma trận chỉ yêu cầu trong ca | Không sửa |

- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: Tách giữa **Chủ sở hữu dữ liệu (Data Owner — Trưởng khối Vận hành / Trưởng khối Tài chính)** là người phê duyệt quyền truy cập dữ liệu `MAT`/`HAN_CHE` và ký lệnh xóa, với **Người quản trị kỹ thuật (Custodian — Data Engineering / IT)** là người giữ khóa token (`CASECO_KHOA_TOKEN`), cấu hình cấp quyền và chạy lệnh xóa nhưng không được tự phê duyệt quyền cho chính mình hoặc tự xem dữ liệu nghiệp vụ khi không có yêu cầu được duyệt. Tương tự, người duyệt hồ sơ tài xế (`van_hanh_tai_xe`) tách khỏi người phê duyệt thay đổi tài khoản nhận thu nhập (`Trưởng khối Tài chính`) để tránh gian lận chi trả.

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | 223.724.000 |
| AN_DANH | 1.104.000 |
| LUU_TRU_LANH | 0 |
| GIỮ PHÁP LÝ | 1.989.000 |
| GIỮ trong hạn | 97.231.000 |

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: `chuyen_di` (hợp đồng vận tải điện tử): Nghị định 158/2024/NĐ-CP, Điều 7 khoản 6 và Điều 18 khoản 2 điểm c — tối thiểu **36 tháng** (3 năm); `du_lieu_gsht`: Thông tư 71/2024/TT-BCA, Điều 11 khoản 5 — tối thiểu **12 tháng** (1 năm); `hinh_anh_lai_xe`: Thông tư 71/2024/TT-BCA, Điều 11 khoản 5 — tối thiểu **3 tháng**. Tập `diem_gps_tho` thu từ ứng dụng điện thoại của tài xế, **không phải thiết bị giám sát hành trình (GSHT) gắn trên xe**, nên không chịu sàn 12 tháng của Thông tư 71/2024/TT-BCA và chỉ giữ 3 tháng theo mục đích điều tra lỗi định vị rồi xóa.
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: Các tập `anh_cccd_tai_xe`, `anh_khuon_mat_tai_xe`, `chat_ho_tro`, `ghi_am_tong_dai` không có sàn luật chuyên ngành cụ thể (đặt thời hạn theo mục đích nghiệp vụ và nghĩa vụ thông báo/hủy theo Luật Bảo vệ quyền lợi người tiêu dùng 19/2023/QH15 Điều 16, 17, 20), cùng `log_dang_nhap` và `chuyen_di`. Câu hỏi gửi Pháp chế: (1) thời hạn nội bộ đề xuất cho ảnh CCCD (24 tháng), ảnh khuôn mặt (12 tháng), chat (12 tháng) và ghi âm (6 tháng) có phù hợp để công khai trong chính sách quyền riêng tư không; (2) `log_dang_nhap` nội bộ có bắt buộc theo sàn 12 tháng của Nghị định 53/2022/NĐ-CP Điều 27 khoản 3 không; (3) Nghị định 218/2026/NĐ-CP và 319/2026/NĐ-CP có làm thay đổi thời hạn lưu `chuyen_di` hay không.
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: Dữ liệu đang bị giữ pháp lý (`chat_ho_tro` 2022, `ghi_am_tong_dai` 2022, `du_lieu_gsht` 2022 — tổng 1.989.000 dòng) là chứng cứ phục vụ vụ kiện tai nạn tháng 8/2022 đang xét xử; tự ý xóa dù quá hạn lưu giữ thông thường sẽ hủy chứng cứ và gây rủi ro pháp lý nghiêm trọng. Chỉ **Pháp chế** (phối hợp **Chủ tịch hội đồng dữ liệu**) mới có quyền ký văn bản gỡ lệnh giữ pháp lý sau khi vụ việc kết thúc hợp pháp (như lệnh giữ `anh_cccd_tai_xe` năm 2020 đã hết hiệu lực ngày 30/06/2025).
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: **Data Owner** (chức danh nghiệp vụ: Trưởng khối Vận hành hoặc Trưởng khối Tài chính, sau khi Pháp chế xác nhận không còn lệnh giữ pháp lý) là người ký lệnh xóa; **Custodian (Data Engineering / IT)** thực thi xóa kỹ thuật và lưu **biên bản tiêu hủy / nhật ký xóa (audit log)** tại kho hồ sơ tuân thủ của Văn phòng Governance / Pháp chế để phục vụ kiểm toán.

**Kết luận:** Chỉ mã hóa dữ liệu không đủ để đảm bảo an toàn và quyền riêng tư vì người có quyền hợp lệ hoặc cấu hình sai vẫn có thể làm lộ dữ liệu cá nhân. CaseCo cần kết hợp đồng bộ bốn lớp kiểm soát: (1) phân loại đúng 20 trường theo mức độ rủi ro và Nghị định 356/2025/NĐ-CP gắn với Owner là chức danh nghiệp vụ; (2) nhận diện và che/token hóa dữ liệu cá nhân theo đúng người nhận và mục đích sử dụng (tách người giữ khóa khỏi người nhận dữ liệu); (3) áp dụng ma trận truy cập mặc định từ chối kết hợp RBAC + ABAC (`co_ticket`, `trong_ca`, đúng mục đích) và tách nhiệm vụ giữa Owner và Custodian; và (4) quản trị vòng đời dữ liệu theo đúng sàn thời hạn pháp luật, tiêu hủy/ẩn danh khi hết hạn và tuyệt đối tôn trọng lệnh giữ pháp lý.
