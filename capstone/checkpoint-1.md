# Checkpoint 1 · Data Governance Charter · Nhóm XuSo36

> Phiếu tự kiểm trước khi nộp Checkpoint 1 (20% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng trong fork của nhóm
> (fork Ngày 2, 3, 4 hoặc 5) và một câu nhóm tự đánh giá. Không còn ô "…" trước khi chạy `python3 -m labkit --checkpoint-1`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Vai trò và RACI (Ngày 2) | [Lab hội đồng Ngày 2](https://github.com/mynameduyjob/K5-L3-Track5-Day02-Nhom2-GovernanceCouncil/blob/main/ngay-02/lab-hoi-dong.md) | Charter chép bảng RACI năm quyết định từ bài lab; nhóm cần đối chiếu bản fork trước khi nộp. |
| Glossary và catalog (Ngày 3) | [catalog/README.md](https://github.com/hoangngochieu10012000/K5-L3-Track5-DAY03-tudaitoinhan-MetadataCatalog/blob/main/capstone/catalog/README.md), [thuat-ngu.md](https://github.com/hoangngochieu10012000/K5-L3-Track5-DAY03-tudaitoinhan-MetadataCatalog/blob/main/capstone/thuat-ngu.md) | Charter nêu quy trình và mục tiêu đề xuất; baseline chưa thể xác nhận do thiếu catalog nguồn. |
| Quy tắc chất lượng, SLA, lineage cột (Ngày 4) | [quy-tac-cde.md](https://github.com/buiquyanh9-ai/K5-L3-Track5-DAY04-2A202603969-BuiDinhQuyAnh-DataQuality/blob/main/capstone/chat-luong/quy-tac-cde.md), [sla.csv](https://github.com/buiquyanh9-ai/K5-L3-Track5-DAY04-2A202603969-BuiDinhQuyAnh-DataQuality/blob/main/capstone/chat-luong/sla.csv), [lineage-cot.md](https://github.com/buiquyanh9-ai/K5-L3-Track5-DAY04-2A202603969-BuiDinhQuyAnh-DataQuality/blob/main/capstone/chat-luong/lineage-cot.md) | Charter tóm tắt 15 thẻ, SLA và lineage; các liên kết cần được nhóm xác nhận còn truy cập được. |
| Phân loại trường (Ngày 5) | `ngay-05/phan-loai-truong.csv` | Đủ 20 trường theo labkit; nhóm cần rà căn cứ và owner nghiệp vụ. |
| Ma trận truy cập (Ngày 5) | `ngay-05/ma-tran-truy-cap.csv` | Đủ 4 vai trò × 4 lớp; script cho kết quả nhất quán với 10 yêu cầu. |
| Lịch lưu giữ (Ngày 5) | `ngay-05/lich-luu-giu.csv` | Đủ 10 tập; kết quả mẫu tôn trọng ba legal hold, thời hạn pháp lý cần Pháp chế xác nhận. |

## Soát chéo owner

Cùng một CDE phải có cùng owner ở mọi nơi. Ghi owner nhóm dùng cho ba CDE ở từng file.

Nguồn: [RACI Ngày 2](https://github.com/mynameduyjob/K5-L3-Track5-Day02-Nhom2-GovernanceCouncil/blob/main/ngay-02/lab-hoi-dong.md) · [catalog Ngày 3](https://github.com/hoangngochieu10012000/K5-L3-Track5-DAY03-tudaitoinhan-MetadataCatalog/blob/main/capstone/catalog/README.md) · [owners.md Ngày 4](https://github.com/buiquyanh9-ai/K5-L3-Track5-DAY04-2A202603969-BuiDinhQuyAnh-DataQuality/blob/main/capstone/skills/caseco-dq-rule/references/owners.md) · [phan-loai-truong.csv](../ngay-05/phan-loai-truong.csv)

| CDE | RACI (Ngày 2) | Catalog (Ngày 3) | owners.md (Ngày 4) | phan-loai-truong.csv (Ngày 5) | Khớp? |
|---|---|---|---|---|---|
| gia_cuoc_vnd | Hai A: Trưởng khối Vận hành (đổi hệ số cước theo tuyến); Trưởng khối Tài chính (đổi đơn vị tiền hoặc cách tổng hợp doanh thu) | Trưởng khối Vận hành (owner bảng `chuyen_di`) | Trưởng khối Tài chính | Trưởng khối Vận hành | Không: Ngày 4 khác Ngày 3 và Ngày 5 |
| trang_thai | Không có dòng riêng; phân vai Ngày 2 ghi Trưởng khối Vận hành là owner dữ liệu chuyến đi | Trưởng khối Vận hành (owner bảng `chuyen_di`) | Trưởng khối Vận hành | Không có trường `trang_thai` trong 20 trường Ngày 5 | Có, ở mọi nơi có ghi |
| tai_xe_id / hồ sơ tài xế | Không có dòng nào trong RACI 5 quyết định | Trưởng nhóm Quản lý tài xế (`tai_xe_ung_dung`, `tai_xe_ho_so`) | Trưởng nhóm Quản lý tài xế | Trưởng khối Vận hành (các trường `tai_xe.*`) | Không: Ngày 5 khác Ngày 3, 4; RACI thiếu dòng |

## Điểm yếu nhất nhóm tự thấy

Điểm yếu lớn nhất là thiếu catalog và owners.md của Ngày 3–4 trong repo này nên chưa kiểm chứng được baseline catalog và tính nhất quán owner xuyên ngày. Cần bổ sung liên kết fork, xác nhận owner các CDE với nhóm, rồi cập nhật số đo; không suy diễn các bằng chứng đang thiếu.
