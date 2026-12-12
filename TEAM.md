# TEAM · Track 5 · Day 11

- **Tên nhóm** CatAndDog (theo tên fork hiện tại)
- **Lớp** L3 · Track 5
- **Nhóm đọc chéo ma trận kiểm soát của chúng tôi** Chưa được chỉ định

## Thành viên

Thông tin thành viên theo yêu cầu của Tuấn; thông tin Tuấn được đối chiếu từ `TEAM.md` của lab Ngày 10. Phân công chi tiết và nguồn kế thừa: [PHAN_CONG.md](PHAN_CONG.md).

**Giới hạn phần lab cũ của Tuấn:** chỉ chuyển nội dung Charter từ repo `K5-L3-Track5-DAY10-TTK-FairnessAudit`, giữ mục Ngày 11; đọc phản hồi Checkpoint 2 đúng nhóm nếu có. Không gom bài từ các repo lab khác, không chép dữ liệu/mô hình/kết quả cũ. Chi tiết ràng buộc nguồn nằm trong PHAN_CONG.md.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | phamtuan2xx3-alt | Phạm Quang Tuấn | 2A202603824 | Toàn bộ phần kế thừa lab Ngày 2–10 và phản hồi Checkpoint 2; điều phối; báo cáo vòng đời mục 4–6; Phần B mục 0 và 5; Charter Ngày 11; tổng hợp báo cáo |
| 2 | BSFactor | Nguyễn Nam Khánh | 2A202603871 | Runner Phần A/B, sổ đăng ký và `ket-qua/`; báo cáo mục 1; Phần B mục 1–2; ghép tờ trả lời B và kiểm tra cuối |
| 3 | nguyenquangtiep | Nguyễn Quang Tiệp | 2A202603946 | Ngưỡng, nhật ký sáu tháng, điều tra T6; báo cáo mục 2–3; Phần B mục 3–4; ma trận tám kiểm soát |

## Vai trong ba chu trình và Lab 11

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-11/lab-11.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Cổng và bằng chứng | Phạm Quang Tuấn | Nguyễn Quang Tiệp | Nguyễn Nam Khánh |
| Chu trình 2 · Tái hiện quyết định | Nguyễn Nam Khánh | Phạm Quang Tuấn | Nguyễn Quang Tiệp |
| Chu trình 3 · Ngưỡng | Nguyễn Quang Tiệp | Nguyễn Nam Khánh | Phạm Quang Tuấn |
| Lab 11 | Nguyễn Quang Tiệp | Phạm Quang Tuấn | Nguyễn Nam Khánh |

## INDIVIDUAL

Tuấn bổ sung ở lượt hoàn thiện cuối: làm B mục 6–8, toàn bộ Phần C (CBPE/conformal/ký cấu hình), kiểm thử sửa chữ ký và khôi phục, tính KTC/CUSUM từ CSV Epic, soạn bài cá nhân và phiếu ra lớp. Đây là phần bổ sung của Tuấn, không ghi thay đóng góp cá nhân của hai bạn. Kết quả tính toán và thử nghiệm được lưu trong `ket-qua/`; chưa nộp LMS/phiếu giấy.

Trạng thái tổng hợp sau khi pull bài Khánh/Tiệp: đã ghép đủ báo cáo và hoàn thiện B mục 3–4; Tuấn thống nhất SLA dừng 1 giờ theo bảng ngưỡng, đối chiếu Charter và chạy lại ba bộ kiểm tra đều đạt. Các câu “còn chờ” trong ghi chép đóng góp bên dưới mô tả thời điểm bàn giao trước đó. B mục 3–4 được hoàn thiện trong lượt tổng hợp của Tuấn; không ghi thành Tiệp đã làm phần này.

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @phamtuan2xx3-alt

- Việc đã làm: Soạn năm cổng phê duyệt; chuyển duy nhất Charter từ repo Ngày 10 TTK và bổ sung vòng đời Ngày 11; viết báo cáo mục 4–6 với nguồn SEC/NYDFS/SR 11-7; đăng ký giả thuyết Phần B bằng commit riêng trước kết quả và phân tích sáu đoạn monitoring theatre. Chạy huấn luyện và theo dõi Ngày 11 để có bằng chứng cho tỷ lệ đảo đề xuất, chưa làm sổ đăng ký thay Khánh. Ngưỡng trong Charter là đề xuất chờ Tiệp đối chiếu; báo cáo mục 1–3 và kiểm tra toàn bài còn chờ bàn giao. Chi tiết: ngay-11/ban-giao-tuan.md.
- Điều học được: Tỷ lệ nhân viên đảo đề xuất tăng từ 0.29 ở T1 lên 0.43 ở T4 không tự chứng minh mô hình sai hay người đúng; cần kiểm tra nguồn điểm và kết quả độc lập. PSI đầu vào không giải thích được mọi thay đổi đầu ra, nên phải quản lý cả cấu hình, thẩm quyền dừng và bằng chứng tái hiện.

### @BSFactor

- Việc đã làm: Hoàn thiện `ngay-11/tai-hien.csv` (V1–V8, đạt `kiem_tai_hien.py`); đăng ký DriverFast 2.0 vào `ket-qua/so-mo-hinh.json` (mã băm `2d8267ed`), thử chuyển giai đoạn bị cổng từ chối (`NHOM_PT` tự duyệt nhảy cóc sang `VAN_HANH`) rồi đưa qua đúng cổng (`CHU_HT` duyệt `KIEM_DINH`, `UB_AI` duyệt `VAN_HANH`) và điền mục 1 trong `ngay-11/bao-cao-vong-doi.md`; chạy `scripts/ap_nguong.py` sinh `ket-qua/canh-bao.md` theo ngưỡng Tiệp chốt; chạy `scripts/kiem_dinh.py tat-ca` sau commit đăng ký trước mục 0 của Tuấn để sinh 4 file `ket-qua/phan-b-*.md`; viết mục 1–2 trong `ngay-11/lab-11-phan-b/tra-loi.md`; hoàn thiện `ngay-11/lab-11.md` và soát số liệu trong phần báo cáo của Tuấn. Còn chờ ghép mục 2–3 báo cáo và mục 3–4 Phần B trước vòng kiểm tra cuối.
- Điều học được: Sổ đăng ký mô hình lưu mã băm trọng số, ngưỡng duyệt và lịch sử từ chối cổng là điều kiện bắt buộc để phân biệt thay đổi cấu hình không được duyệt (như ngưỡng 0.58 ở T6) với trôi dữ liệu. Ở Phần B, phân vị 99 của PSI lớn nhất dưới H0 chỉ là 0.019 ở n = 800, cho thấy quy tắc kinh nghiệm 0.10/0.25 không gắn với α và p-value nhỏ không đồng nghĩa mức độ tác động như nhau; đồng thời kiểm định đồng thời 24 ô phải hiệu chỉnh đa kiểm định (Bonferroni/BH) để loại báo động sai như `T5 · Loại xe`.

### @nguyenquangtiep

- Việc đã làm: Xây dựng bốn ngưỡng giám sát, phân loại sáu tháng vận hành, điều tra thay đổi ngưỡng tại T6 và hoàn thiện tám kiểm soát vòng đời DriverFast. Đối chiếu số liệu trong bản kiểm thử cục bộ và bàn giao mục 2–3 báo cáo.
- Điều học được: PSI ổn định không loại trừ thay đổi trái phép. T6 có 84/800 đề xuất khác với ngưỡng được duyệt; tỷ lệ ảnh hưởng của nữ cao hơn nam dù số tuyệt đối thấp hơn. Cần theo dõi cả đầu vào, đầu ra và vết kiểm toán, đồng thời quy định người có quyền dừng.
