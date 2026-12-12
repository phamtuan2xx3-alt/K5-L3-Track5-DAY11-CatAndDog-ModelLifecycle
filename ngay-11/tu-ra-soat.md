# Tự rà soát bài Ngày 11 · CatAndDog

Đây là đánh giá nội bộ do Tuấn tổng hợp, không phải nhận xét giảng viên hoặc biên bản đọc chéo của nhóm khác.

## Đối chiếu yêu cầu

| Phạm vi | Bằng chứng | Kết luận tự rà |
|---|---|---|
| Phần A | Năm cổng, tám vật tái hiện, bốn ngưỡng, nhật ký sáu tháng, sổ mô hình, báo cáo và ghi chép | Đã điền; bộ kiểm tra đối chiếu mức tháng và số báo cáo với kết quả đã đạt. |
| Phần B | Mục 0–5 và bốn báo cáo thống kê | Giả thuyết được commit trước kết quả; CUSUM và lực kiểm định đã có diễn giải, phân biệt ý nghĩa thống kê với mức tác động. |
| Bài tự chọn B | Mục 6–8 và `ket-qua/epic-tu-chon.md` | Có bảng nhầm lẫn, KTC, CUSUM và giới hạn dữ liệu gộp; làm rõ mốc ngày so với tuần. |
| Phần C | Tờ trả lời, ba báo cáo, cấu hình ký và biên bản sửa chữ ký | Có thử nghiệm sửa ngưỡng sau ký, ghi nhận chữ ký sai và khôi phục file hợp lệ; không coi mô phỏng HMAC là bộ nạp sản xuất hoàn chỉnh. |
| Capstone | Charter và ma trận tám kiểm soát | Ngưỡng đã khớp CSV; thời hạn dừng thống nhất 1 giờ; phân biệt chủ kiểm soát chuẩn bị hồ sơ với người ký phê duyệt. |
| Bài cá nhân Tuấn | `ngay-11/bai-ca-nhan-tuan.md` | Đã soạn phiếu ra lớp và bài FaceCheck; việc nộp LMS/giấy chưa được xác nhận. |

## Những điểm cần bảo vệ khi trình bày

- T4 đổi nguồn điểm và giảm tỷ lệ khớp; nhãn là quyết định nhân viên nên chỉ nêu nghi ngờ trôi khái niệm, chưa chứng minh suy giảm năng lực thực.
- T6 có 84 đề xuất khác khi đổi ngưỡng, không đồng nghĩa 84 quyết định cuối khác; so cả số tuyệt đối và tỷ lệ theo giới.
- DI điểm không đủ để kết luận công bằng: T5 có KTC chứa 0.80; T6 có toàn bộ KTC dưới mốc; cần xét cỡ mẫu, thành phần kinh nghiệm và giao thoa.
- CBPE có thể báo yên khi giả định điểm–nhãn hỏng; conformal không giữ bảo đảm dưới thay đổi phân phối, cũng không mặc nhiên bảo đảm từng nhóm.
- Chữ ký hợp lệ chỉ giúp kiểm soát xuất xứ/toàn vẹn theo chính sách; vẫn cần kiểm digest, cấu hình, danh tính người duyệt và quyền dừng.
- Kết quả kiểm tra tự động là kiểm tra hình thức và một số đối chiếu số, không phải điểm số hoặc xác nhận nghiệm thu của giảng viên.

## Phạm vi kế thừa

Chỉ chuyển nội dung Charter từ đúng repo Ngày 10 TTK, commit nguồn và mã băm đã ghi ở `ban-giao-tuan.md`. Không gom bài từ repo lab khác. Giữ trạng thái đề xuất/chờ duyệt của hồ sơ cũ; tình huống vận hành trong đề Ngày 11 không phải bằng chứng hồ sơ Ngày 10 đã được phê duyệt.

## Việc cần xác nhận bên ngoài

| Việc | Người theo dõi | Trạng thái và cách xử lý |
|---|---|---|
| Nhận xét giảng viên Checkpoint 2 | Tuấn | Chưa nhận được trong nguồn đã kiểm tra; khi có phản hồi đúng nhóm, đối chiếu từng ý, sửa và chạy lại kiểm tra phần liên quan. Không dùng bản tự rà này thay nhận xét. |
| Nhóm đọc chéo | Tuấn phối hợp lớp/giảng viên | Chưa được chỉ định; chỉ ghi tên và kết quả đọc chéo sau khi có nhóm thực hiện. |
| Nộp bài nhóm trên LMS | Mỗi thành viên | Repo đã được đẩy; mỗi người phải nộp link fork và kiểm tra xác nhận của LMS, chưa ghi là đã nộp. |
| Phiếu giấy và bài cá nhân | Từng thành viên | Tuấn đã có nội dung để nộp; hai bạn tự xác nhận nội dung cá nhân của mình. Chưa có bằng chứng nộp. |

Khi có nhận xét hoặc xác nhận nộp thực tế, cập nhật mục tương ứng bằng ngày và bằng chứng; không ghi trước là đã hoàn thành.
