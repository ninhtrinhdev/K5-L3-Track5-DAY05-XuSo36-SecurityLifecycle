# Charter quản trị dữ liệu CaseCo · v0 · Nhóm XuSo36

> Charter này lớn dần qua 13 ngày. **Checkpoint 1 (Ngày 5)** chấm bốn mục: Vai trò (RACI Ngày 2), Glossary & catalog (Ngày 3), Lineage và chất lượng dữ liệu (Ngày 4), Phân loại, truy cập và vòng đời (Ngày 5). Các mục Ngày 6 và Ngày 12 sẽ được hoàn thiện ở checkpoint tương ứng.

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Chép nguyên văn bảng RACI 5 quyết định từ [lab hội đồng Ngày 2](https://github.com/mynameduyjob/K5-L3-Track5-Day02-Nhom2-GovernanceCouncil/blob/main/ngay-02/lab-hoi-dong.md) (fork Nhóm 2).

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến | I | I | A | C | I | R |  | C |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh | I | I | C | A | C | R |  | C |
| Dùng số điện thoại hành khách cho SMS khuyến mãi |  | I | A |  | R | C | C | C |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C |  | R | C | C | I |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | I | C | I | I | I | C |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DE trưởng Data Engineering.

## Glossary & catalog

- **Owner chương trình catalog (chức danh):** Trưởng khối Vận hành điều phối catalog nghiệp vụ; Owner từng trường là chức danh nghiệp vụ nêu trong catalog, không phải nhóm kỹ thuật.
- **Baseline độ phủ đủ ba thuộc tính:** 11/11 dòng catalog đủ cả ba (owner 11/11 · mô tả đã duyệt 11/11 · dữ liệu cá nhân 11/11), đo bằng `python3 -m labkit` trên [fork Ngày 3](https://github.com/hoangngochieu10012000/K5-L3-Track5-DAY03-tudaitoinhan-MetadataCatalog/blob/main/capstone/catalog/README.md), chạy lại ngày 2026-12-04.
- **Mục tiêu sau 90 ngày:** Đề xuất 100% dòng catalog có đủ ba thuộc tính và được Owner xác nhận; theo dõi thêm tỷ lệ mẫu mô tả được Owner duyệt để tránh chỉ điền đủ ô. Đây là mục tiêu đề xuất, chưa phải kết quả đo.
- **Quy tắc mô tả do AI viết:** Gắn nhãn bản nháp, lưu nguồn và phiên bản; Steward kiểm tra với dữ liệu nguồn, Owner nghiệp vụ duyệt nội dung và trạng thái trước khi xuất bản. Không coi nội dung AI tạo là định nghĩa đã duyệt.
- **Luồng duyệt thuật ngữ:** Steward đề xuất thuật ngữ và định nghĩa; Owner nghiệp vụ liên quan duyệt; chỉ trạng thái `Đã duyệt` mới được dùng làm định nghĩa chuẩn, còn bản nháp/tranh luận phải ghi trạng thái và người chịu trách nhiệm.
- **Nhịp rà catalog và glossary:** Hàng quý và khi có thay đổi nguồn, quy trình nghiệp vụ hoặc định nghĩa chỉ số; lưu người rà, ngày rà và quyết định.
- **Nguy cơ làm đẹp chỉ số:** Có thể tăng độ phủ bằng mô tả rỗng hoặc đánh dấu dữ liệu cá nhân sai. Chặn bằng kiểm tra mẫu nội dung, đối chiếu trường nguồn, ghi lịch sử thay đổi và chỉ tính thuộc tính đã được Owner duyệt.

## Lineage và chất lượng dữ liệu

- **Owner chương trình chất lượng dữ liệu (chức danh):** Trưởng khối Tài chính theo phân công chương trình trong bài lab.
- **CDE trọng yếu và số quy tắc của mỗi CDE:** [15 thẻ](https://github.com/buiquyanh9-ai/K5-L3-Track5-DAY04-2A202603969-BuiDinhQuyAnh-DataQuality/blob/main/capstone/chat-luong/quy-tac-cde.md) gồm giá cước 3; trạng thái 2; mã tài xế 2; mã chuyến 1; thời điểm ghi nhận 2; thời điểm kết thúc 1; kênh 1; đơn vị thanh toán 1; khóa chuyến trong thanh toán 1; khóa thanh toán 1. Mỗi mã có một SELECT và một dòng SLA. DQ-R10 chỉ đo accuracy theo giả định nguồn đối soát độc lập đã được nghiệp vụ chấp nhận; trước đó chỉ là phép phát hiện chênh lệch.
- **Mức sự cố 1/2/3 và SLA khoanh vùng:** Khung 2/8/24 giờ liên tục áp dụng trong bài lab theo [skill sự cố](https://github.com/buiquyanh9-ai/K5-L3-Track5-DAY04-2A202603969-BuiDinhQuyAnh-DataQuality/blob/main/capstone/skills/caseco-dq-incident/SKILL.md). [sla.csv](https://github.com/buiquyanh9-ai/K5-L3-Track5-DAY04-2A202603969-BuiDinhQuyAnh-DataQuality/blob/main/capstone/chat-luong/sla.csv) có 15 dòng tương ứng thẻ/SQL; mức, thời hạn và hành động của từng mã được ghi cụ thể trong bảng SLA. Khoanh vùng khác thời hạn sửa xong; không đặt lại mốc phát hiện khi đổi mức.
- **Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao:** Chặn DQ-R01/R03/R04/R05/R07/R09/R10/R12/R15 vì ảnh hưởng khóa, phân loại hoặc số tiền/đặc trưng được tổng hợp. Cảnh báo DQ-R02/R06/R08/R11/R13/R14 để Owner đánh giá giả định và phạm vi trước xử lý. Cảnh báo vẫn phải được ghi nhận, không đồng nghĩa chấp nhận giá trị đúng. Áp dụng trong phạm vi và theo các giả định của từng thẻ; thay đổi phạm vi phải được rà lại trước khi chạy.
- **Lineage cột và thay đổi nguồn nguy hiểm nhất:** [Lineage](https://github.com/buiquyanh9-ai/K5-L3-Track5-DAY04-2A202603969-BuiDinhQuyAnh-DataQuality/blob/main/capstone/chat-luong/lineage-cot.md) ghi cạnh DIRECT/INDIRECT tới hai bảng cuối. Kịch bản đổi đơn vị thanh toán minh họa nguy cơ kiểm kiểu vẫn đạt nhưng tổng doanh thu sai; chưa xếp hạng thay đổi nguy hiểm nhất khi thiếu đánh giá tác động được nhóm duyệt.
- **Hợp đồng với bên cung cấp:** [Hợp đồng dự thảo](https://github.com/buiquyanh9-ai/K5-L3-Track5-DAY04-2A202603969-BuiDinhQuyAnh-DataQuality/blob/main/capstone/chat-luong/hop-dong-chat-luong.md) ghi kiểu, đơn vị, miền và liên kết quy tắc cho sáu cột. Thiết kế yêu cầu báo trước 7 ngày; đây là nội dung hợp đồng của bài lab, không phải chứng nhận đã ký với bên cung cấp.
- **Chi phí một lỗi theo quy tắc 1-10-100:** Ví dụ giả định: phát hiện sai quy ước tiền ngay lúc nhận dữ liệu có chi phí cơ sở C; phát hiện sau khi tổng hợp phải sửa dữ liệu và tính lại có thể tốn 10C; phát hiện sau khi quyết định kinh doanh đã dùng báo cáo có thể tốn 100C. Đây là minh họa tỷ lệ, không phải chi phí CaseCo đã đo. Ước lượng minh họa C = 100.000 VND công kiểm tra tại nguồn; sửa sau tổng hợp 1.000.000 VND; để lọt tới quyết định 10.000.000 VND. Đây là giả định so sánh, không phải chi phí đã đo; phải kiểm chứng trước khi dùng ngân sách.
- **Kết quả do trợ lý AI nháp được duyệt thế nào:** Dự thảo phải ghi nguồn/công cụ, phiên bản và giả định. Người học đối chiếu thẻ với Owner đã xác nhận, SQL với phạm vi/ngưỡng, sự cố với dữ kiện và log. Chỉ ghi kiểm thử Đạt khi có đầu ra và dấu vết tương ứng; không tự biến giả thuyết thành nguyên nhân gốc. Kiểm thử skill ở phòng thử ngoài repo; kiểm tra hình thức bằng labkit không thay cho duyệt nội dung.
- **Nhịp rà quy tắc và ngưỡng:** Rà hàng tuần và ngay khi thay đổi nguồn trong kế hoạch bài lab. Bản nháp yêu cầu đánh giá lại khi nguồn đổi schema, đơn vị, danh mục hoặc định nghĩa đặc trưng; lưu phiên bản và kết quả trước/sau. Owner chương trình điều phối và lưu bằng chứng rà soát; lịch trong kế hoạch không được coi là bằng chứng đã vận hành.

## Phân loại, truy cập và vòng đời

- **Bốn lớp và xử lý tối thiểu:** `CONG_KHAI` chỉ công bố bản đã duyệt; `NOI_BO` chỉ dùng trong hệ thống CaseCo và chia sẻ theo vai trò; `MAT` giới hạn theo mục đích, che hoặc token khi phân tích; `HAN_CHE` mã hóa khi lưu/truyền, mặc định không cấp và chỉ truy cập ngoại lệ có ticket, đúng ca, đúng mục đích. Không đưa dữ liệu `MAT`/`HAN_CHE` hoặc dữ liệu cá nhân lên trợ lý AI công cộng; chỉ dùng bản đã loại bỏ dữ liệu cá nhân và được duyệt theo chính sách.
- **Quan hệ với phân loại pháp lý:** Lớp nội bộ đo mức bảo vệ, không thay thế phân loại theo luật. Một trường `MAT` hay `HAN_CHE` có thể chứa dữ liệu cá nhân cơ bản hoặc nhạy cảm; `CONG_KHAI` không tự động làm dữ liệu cá nhân thành vô danh. Việc dữ liệu quan trọng/cốt lõi áp dụng cần Pháp chế đánh giá riêng theo phạm vi và tiêu chí pháp luật, không suy ra chỉ từ lớp nội bộ.
- **Duyệt trường mới:** Owner nghiệp vụ đề xuất lớp và mục đích; Steward cùng DPO rà soát dữ liệu cá nhân/căn cứ, Chủ tịch hội đồng dữ liệu phê duyệt trường `HAN_CHE` hoặc bất đồng. Đề xuất vận hành: hoàn tất trước khi thu thập hoặc đưa vào dùng; chưa có SLA thời gian được nhóm xác nhận.
- **Kiểm soát trạng thái phân loại:** Ma trận cấp `HAN_CHE` cho một số vai trò theo ticket và mục đích. Quy tắc mặc định từ chối, điều kiện ABAC và rà quyền định kỳ nêu trên là biện pháp giảm rủi ro; việc triển khai phải hạn chế theo từng trường, vì cấp quyền theo cả lớp có thể rộng hơn nhu cầu tối thiểu.
- **Mô hình truy cập:** RBAC kết hợp ABAC theo [ma trận truy cập](../../ngay-05/ma-tran-truy-cap.csv). Ví dụ: tổng đài viên chỉ tra cứu chat `HAN_CHE` khi có `co_ticket`, `trong_ca` và mục đích `tra_cuu_khieu_nai`.
- **Duyệt quyền Hạn chế và rà soát:** Owner nghiệp vụ duyệt theo ticket, mục đích và thời hạn; Chủ tịch hội đồng dữ liệu phê duyệt ngoại lệ/chính sách. Đề xuất rà quyền hàng quý và ngay khi đổi vai trò hoặc kết thúc ticket; chưa có nhật ký vận hành trong repo để xác nhận đã thực hiện.
- **Bảo vệ theo lớp:** Mọi lớp truyền qua kết nối mã hóa và lưu theo kiểm soát truy cập; `CONG_KHAI` dùng dữ liệu đã duyệt, `NOI_BO` giới hạn tài khoản nội bộ, `MAT` mã hóa và che/token khi hiển thị/phân tích, `HAN_CHE` mã hóa khóa quản lý tập trung, hiển thị đầy đủ chỉ theo phê duyệt và phân tích trên dữ liệu token hóa/giả danh khi phù hợp. Mã hóa không thay thế kiểm soát quyền.
- **Quản lý khóa:** Custodian Data Engineering/IT giữ khóa token và khóa mã hóa trong KMS/vault được kiểm soát, tách quyền khỏi người nhận dữ liệu; khóa không lưu trong repo. Dùng biến `CASECO_KHOA_TOKEN` cho bài lab; khóa mẫu chỉ để minh họa, không dùng vận hành.
- **Lưu giữ, xóa và legal hold:** Theo [lịch lưu giữ](../../ngay-05/lich-luu-giu.csv); Owner nghiệp vụ ký lệnh xóa sau khi Pháp chế xác nhận hết nghĩa vụ/hold, Custodian thực thi và lưu audit log/biên bản tại kho hồ sơ Governance/Pháp chế. Pháp chế đặt lệnh giữ; chỉ Pháp chế phối hợp Chủ tịch hội đồng dữ liệu gỡ bằng văn bản khi vụ việc kết thúc hợp lệ.
- **Câu hỏi chờ Pháp chế:** Nghị định 53/2022/NĐ-CP, Điều 27 khoản 3 có yêu cầu lưu nhật ký đăng nhập nội bộ CaseCo tối thiểu 12 tháng không, và có cần điều chỉnh lịch `log_dang_nhap` hiện tại không?

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.
