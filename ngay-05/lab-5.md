# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm XuSo36

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1,00 | 0,14 | 0,25 | Không có (0 báo nhầm) |
| Sau khi sửa | EMAIL, SDT, CCCD, BIEN_SO, STK, THE (6 loại bắt buộc đều F1 1,00; dòng Tổng gồm cả HO_TEN, DIA_CHI chưa làm) | 1,00 | 0,70 | 0,83 | Không có (0 báo nhầm) |

- Bộ nhận diện nào khó nhất, vì sao: …
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): …
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): …

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | … | … | … |
| CCCD | … | … | … |
| STK | … | … | … |
| THE | … | … | … |
| HO_TEN | … | … | … |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: …
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: …
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: …

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | CẤP (`hanh_khach.ho_ten`: `DAY_DU`; `hanh_khach.so_dien_thoai`: `DAY_DU`) | Đồng ý — tổng đài viên có ticket và đang trong ca nên cần tên và số thật để gọi lại khách | Không sửa |
| Y02 | TỪ CHỐI (`tai_xe.so_cccd`: `KHONG` — mục đích `goi_lai_khach` không nằm trong danh sách cho phép) | Đồng ý — gọi lại khách không cần số CCCD của tài xế | Không sửa |
| Y03 | CẤP (`chuyen_di.diem_don_vi_do_kinh_do`: `TOKEN`; `chuyen_di.gia_cuoc_vnd`: `DAY_DU`) | Đồng ý — nhà khoa học dữ liệu chỉ nhận bản token hóa cho tọa độ Hạn chế và giá cước Nội bộ để huấn luyện mô hình giá trong ca | Không sửa |
| Y04 | CẤP (`hanh_khach.so_dien_thoai`: `TOKEN`; `chuyen_di.lich_su_chuyen`: `TOKEN`) | Đồng ý — dùng `TOKEN` cho phép nối bảng theo khách trong ca mà không lộ số điện thoại gốc hay danh tính thật | Không sửa |
| Y05 | CẤP (`hanh_khach.email`: `DAY_DU`; `hanh_khach.dong_y_tiep_thi`: `DAY_DU`) | Đồng ý — Marketing cần email và cờ đồng ý tiếp thị trong ca để gửi khuyến mãi đúng đối tượng đã đồng ý | Không sửa |
| Y06 | TỪ CHỐI (`chuyen_di.diem_don_vi_do_kinh_do`: `KHONG` — theo ma trận) | Đồng ý — Marketing không được truy cập dữ liệu vị trí nhạy cảm (lớp `HAN_CHE`) để gửi khuyến mãi | Không sửa |
| Y07 | CẤP (`tai_xe.anh_cccd`: `DAY_DU`; `tai_xe.so_cccd`: `DAY_DU`) | Đồng ý — vận hành tài xế có ticket duyệt hồ sơ và đang trong ca nên được xem ảnh và số CCCD để xác minh eKYC | Không sửa |
| Y08 | TỪ CHỐI (`tai_xe.khai_bao_suc_khoe`: `KHONG` — thiếu điều kiện `co_ticket, trong_ca`) | Đồng ý — truy cập ngoài ca, không có ticket, đồng thời mục đích xếp ca không được dùng dữ liệu sức khỏe nhạy cảm | Không sửa |
| Y09 | TỪ CHỐI (`ho_tro.noi_dung_chat`: `KHONG` — thiếu điều kiện `trong_ca`) | Đồng ý — tổng đài viên tra cứu khiếu nại ngoài ca bị chặn theo điều kiện ABAC (`trong_ca`) dù có ticket | Không sửa |
| Y10 | CẤP (`bao_cao.doanh_thu_theo_kenh_tuan`: `DAY_DU`) | Đồng ý — báo cáo tổng hợp theo tuần không chứa dữ liệu cá nhân (lớp `NOI_BO`), hợp lệ cho phân tích kênh trong ca | Không sửa |

- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: Tách giữa **Chủ sở hữu dữ liệu (Data Owner — Trưởng khối Vận hành / Trưởng khối Tài chính)** là người phê duyệt quyền truy cập dữ liệu `MAT`/`HAN_CHE` và ký lệnh xóa, với **Người quản trị kỹ thuật (Custodian — Data Engineering / IT)** là người giữ khóa token (`CASECO_KHOA_TOKEN`), cấu hình cấp quyền và chạy lệnh xóa nhưng không được tự phê duyệt quyền cho chính mình hoặc tự xem dữ liệu nghiệp vụ khi không có yêu cầu được duyệt. Tương tự, người duyệt hồ sơ tài xế (`van_hanh_tai_xe`) tách khỏi người phê duyệt thay đổi tài khoản nhận thu nhập (`Trưởng khối Tài chính`) để tránh gian lận chi trả.

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | … |
| AN_DANH | … |
| LUU_TRU_LANH | … |
| GIỮ PHÁP LÝ | … |

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: …
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: …
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: …
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: …

**Kết luận:** Chỉ mã hóa dữ liệu không đủ để đảm bảo an toàn và quyền riêng tư vì người có quyền hợp lệ hoặc cấu hình sai vẫn có thể làm lộ dữ liệu cá nhân. CaseCo cần kết hợp đồng bộ bốn lớp kiểm soát: (1) phân loại đúng 20 trường theo mức độ rủi ro và Nghị định 356/2025/NĐ-CP gắn với Owner là chức danh nghiệp vụ; (2) nhận diện và che/token hóa dữ liệu cá nhân theo đúng người nhận và mục đích sử dụng (tách người giữ khóa khỏi người nhận dữ liệu); (3) áp dụng ma trận truy cập mặc định từ chối kết hợp RBAC + ABAC (`co_ticket`, `trong_ca`, đúng mục đích) và tách nhiệm vụ giữa Owner và Custodian; và (4) quản trị vòng đời dữ liệu theo đúng sàn thời hạn pháp luật, tiêu hủy/ẩn danh khi hết hạn và tuyệt đối tôn trọng lệnh giữ pháp lý.
