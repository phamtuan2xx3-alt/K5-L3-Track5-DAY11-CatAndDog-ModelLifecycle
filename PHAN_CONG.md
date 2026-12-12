# Phân công ba người · Lab 11 · CatAndDog

Đây là kế hoạch thực hiện, chưa phải xác nhận đã hoàn thành bài. Nhóm gồm Tuấn (`phamtuan2xx3-alt`), Khánh (`BSFactor`), Tiệp (`nguyenquangtiep`).

## Thông tin cần từ lab trước

### Giới hạn nguồn kế thừa — áp dụng khi thực hiện

- **Nguồn duy nhất được lấy nội dung bài cũ:** repo local `../K5-L3-Track5-DAY10-TTK-FairnessAudit/`.
- **File duy nhất cần chép nội dung sang Ngày 11:** `capstone/van-hanh/charter-v0.md` của repo Ngày 10. Chuyển các mục tích lũy Ngày 2–10 đã có trong file này; giữ nguyên khung mục “Vòng đời mô hình” của Ngày 11 để làm tiếp. Không chép đè toàn bộ Charter làm mất mục Ngày 11.
- **Không mở rộng nguồn:** không tự tìm, gom hoặc chép từ các repo Ngày 1–9, Ngày 12 trở đi, Track khác hoặc nhóm khác. Nội dung Ngày 2–9 chỉ được kế thừa qua Charter Ngày 10 nói trên. Nếu thiếu, ghi rõ thiếu và báo Tuấn; không tự bù từ lab khác.
- **Chỉ đọc tham chiếu trong repo Ngày 10 khi cần:** model card, kiểm định công bằng và hồ sơ AI có sẵn tại đó. Không chuyển những file này, mô hình, cấu hình, thư mục `ket-qua/` hoặc dữ liệu cũ sang Ngày 11.
- **Liên kết bằng chứng cũ:** giữ nguồn gốc được Charter Ngày 10 dẫn; chỉ sửa đường dẫn để vẫn trỏ về hồ sơ cũ, không tải hoặc nhập thêm nội dung các lab được dẫn. Không coi liên kết có sẵn là cho phép mở rộng phạm vi thu thập.
- **Phản hồi Checkpoint 2:** chỉ đọc phản hồi đúng bài nộp Ngày 10 của nhóm nếu truy cập được; chưa có thì ghi chưa có. Không lấy phiếu tự kiểm hay nhận xét nhóm khác thay thế.
- **Ưu tiên đề Ngày 11:** dữ liệu, cấu hình và script chạy bài dùng bản trong repo hiện tại. Không nhập các con số Ngày 10 làm kết quả Ngày 11.

**Tuấn phụ trách toàn bộ phần liên quan lab cũ (Ngày 2–10):** tìm và rà hồ sơ nguồn, chuyển Charter, kiểm tra liên kết bằng chứng, đối chiếu tính nhất quán giữa các ngày, kiểm tra và xử lý nhận xét Checkpoint 2. Khánh và Tiệp chỉ nhận đầu vào đã được Tuấn bàn giao để làm Ngày 11; không phải tìm hoặc hoàn thiện bài cũ. Chỉ chuyển những nội dung đề Ngày 11 yêu cầu, không mặc định làm lại toàn bộ lab trước.

| Nội dung | Có cần chuyển sang Ngày 11? | Nguồn và việc cần làm |
|---|---|---|
| Charter tích lũy Ngày 2–10 | Có, yêu cầu trước buổi học và SUBMISSION.md | Tuấn lấy `capstone/van-hanh/charter-v0.md` từ repo Ngày 10, giữ mục “Vòng đời mô hình” của Ngày 11; rà hướng dẫn mẫu còn sót, sửa các liên kết tương đối để trỏ đúng fork cũ. |
| Nhận xét giảng viên Checkpoint 2 | Có, README yêu cầu đọc | Chưa tìm thấy nhận xét giảng viên trong các tài liệu local đã kiểm tra. `capstone/checkpoint-2.md` Ngày 10 là phiếu tự kiểm, không thay nhận xét giảng viên. Tuấn kiểm tra phản hồi trên LMS/fork khi có. |
| Model card, kiểm định Ngày 10 và hồ sơ AI Ngày 9 | Dùng để tham chiếu, không phải chép hết | `capstone/khung-ai/README.md` Ngày 11 nói rõ các file Ngày 9–10 giữ ở fork tương ứng; danh mục và xếp loại trong repo này là bản tham khảo lớp. |
| Mô hình, cấu hình v2 và kết quả chạy Ngày 10 | Không cần chuyển để chạy lab | Ngày 11 cung cấp `du-lieu/driverfast-v2.txt`, dữ liệu huấn luyện, nhật ký vận hành và script; huấn luyện lại theo handout 26. Không ghi đè dữ liệu lab bằng kết quả cũ. |
| Hồ sơ Ngày 2–9 | Kế thừa qua Charter Ngày 10 | Không cần chép lại toàn bộ các repo cũ. Khi dẫn bằng chứng cũ phải giữ nguồn và giới hạn của hồ sơ gốc. |

Nguồn local đã đọc: `../K5-L3-Track5-DAY10-TTK-FairnessAudit/TEAM.md`, `capstone/van-hanh/charter-v0.md`, `capstone/checkpoint-2.md` và `PHAN_CONG.md` trong repo Ngày 10. HEAD khi kiểm tra: `b7dbad00f959286c5574ec05fd0ba137b5641f97` (nội dung local có thể bao gồm thay đổi chưa commit).

Thông tin Tuấn ở TEAM Ngày 10: **Phạm Quang Tuấn — 2A202603824 — phamtuan2xx3-alt**. Thành viên Ngày 10 khác Ngày 11; không mang tên nhóm TTK hoặc phân công cũ sang nhóm mới.

Charter Ngày 10 ghi A10 còn `CHO_PHE_DUYET`, nội dung chính sách Ngày 10 còn là đề xuất và có hướng dẫn mẫu phía dưới. Khi kế thừa không đổi thành đã được duyệt. Tình huống DriverFast đã vào vận hành trong đề Ngày 11 là bối cảnh giả lập mới; không dùng nó để khẳng định hồ sơ Ngày 10 đã được ký.

## Phân công và bàn giao

| Người | Phần A và ba chu trình | Phần B | Capstone và kiểm tra |
|---|---|---|---|
| Tuấn | Gõ `cong-phe-duyet.csv`; soát `tai-hien.csv`; báo cáo mục 4–6, đọc nguồn gốc SEC/NYDFS/SR 11-7; tổng hợp `bao-cao-vong-doi.md` | Chủ trì thống nhất và commit riêng mục 0 trước mọi lệnh sinh kết quả B; viết mục 5 monitoring theatre | Toàn bộ phần kế thừa lab Ngày 2–10, hồ sơ và liên kết bằng chứng cũ, nhận xét Checkpoint 2; chuyển Charter và viết mục Ngày 11 dựa trên ngưỡng và ma trận đã chốt; soát chéo bài Tiệp |
| Khánh | Gõ `tai-hien.csv`; chạy huấn luyện, đăng ký và thử cổng từ chối; sinh `ket-qua/`; cung cấp mục 1 báo cáo; tổng hợp `lab-11.md` từ thảo luận nhóm | Sau commit mục 0 mới chạy `kiem_dinh.py`; viết mục 1–2; ghép `tra-loi.md` sau khi nhận phần của Tuấn và Tiệp | Chạy kiểm tra cuối, đối chiếu file kết quả; soát số trong báo cáo của Tuấn |
| Tiệp | Gõ đủ bốn dòng `nguong.csv`; điền `nhat-ky-giam-sat.csv`; điều tra T5/T6 bằng `tai_hien.py`; cung cấp mục 2–3 báo cáo | Viết mục 3 CUSUM và mục 4 lực kiểm định từ kết quả Khánh bàn giao | Điền tám dòng `ma-tran-kiem-soat.csv`; soát diễn giải thống kê của Khánh |

Một người ghép mỗi file chung: Tuấn giữ `bao-cao-vong-doi.md` và Charter; Khánh giữ `lab-11.md`, `ket-qua/` và tờ trả lời B; Tiệp giữ ngưỡng, nhật ký giám sát và ma trận. Người cung cấp nội dung gửi bản nháp để người ghép cập nhật; bàn giao quyền sửa tờ trả lời B từ Tuấn sang Khánh sau commit mục 0.

## Thứ tự thực hiện

1. Ba người xoay vai theo TEAM.md; chạy kiểm tra cổng, tái hiện và ngưỡng sau từng chu trình.
2. Tuấn cùng nhóm chốt H0/H1/α/chiều cho bốn câu Phần B, commit mục 0 trước khi Khánh chạy bất kỳ lệnh sinh `phan-b-*`.
3. Khánh huấn luyện và qua cổng theo handout; chạy `theo_doi.py`. Tiệp chốt chỉ số lệch tỷ lệ duyệt rồi Khánh chạy `ap_nguong.py`; bàn giao báo cáo cho cả nhóm.
4. Tiệp điều tra và điền nhật ký; Tuấn viết giám sát con người, đề xuất và đối chiếu ca thật; Khánh ghi lịch sử đăng ký. Tuấn ghép báo cáo, Khánh ghép ba câu ghi chép từ thảo luận.
5. Khánh chạy bốn phép kiểm Phần B sau mốc đăng ký trước; ba người viết các mục được giao rồi Khánh ghép một lượt. Không sửa giả thuyết để khớp kết quả.
6. Tiệp hoàn thiện ma trận; Tuấn hoàn thiện Charter; Khánh chạy tự kiểm. Mỗi thành viên tự ghi INDIVIDUAL theo việc thực tế.

Phần C không bắt buộc: nếu nhóm chọn làm, Khánh chạy và ghi kết quả ký số, Tiệp phân tích CBPE/conformal, Tuấn ghép giới hạn và đề xuất. Các bài đọc/thực hành số thật của Phần B ghi “không chấm điểm” để sau các mục bắt buộc.

## Tiêu chí bàn giao

- Số báo cáo khớp `ket-qua/`; mức sáu tháng khớp ngưỡng; tháng chạm mức dừng có người đủ quyền và hành động tương ứng.
- Không sửa `du-lieu/` và `scripts/`; không dùng IT/nhóm xây mô hình làm chủ kiểm soát hoặc người được dừng.
- Chạy `python -m labkit`, `python -m labkit --phan-b`, `python -m labkit --capstone`; xem cả nội dung vì labkit chỉ kiểm hình thức.
- Đẩy cả `ket-qua/` lên main của fork, không mở PR vào repo đề bài; mỗi người nộp link fork trên LMS. Chỉ báo sẵn sàng nộp sau khi các kiểm tra bắt buộc thực sự đạt.
- Nhóm đọc chéo và nhận xét giảng viên vẫn cần bổ sung khi có thông tin; không tự đặt tên hoặc nhận xét.
