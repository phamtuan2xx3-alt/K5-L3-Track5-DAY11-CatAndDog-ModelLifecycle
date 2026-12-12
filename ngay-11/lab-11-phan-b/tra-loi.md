# Tờ trả lời Lab 11 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/phan-b-*.md`, giữ đúng số chữ số thập phân trong file.

## 0 · Đăng ký trước (điền và commit TRƯỚC khi chạy `scripts/kiem_dinh.py`)

| Câu | H0 | H1 | α | Một phía hay hai phía |
|---|---|---|---|---|
| PSI tháng t | Phân phối bốn đặc trưng đầu vào tháng t giống phân phối tham chiếu; PSI lớn nhất chỉ do nhiễu lấy mẫu | Có ít nhất một đặc trưng thay đổi phân phối; PSI lớn nhất vượt mức do nhiễu | 0.01 cho thống kê PSI lớn nhất trong một tháng; chưa kiểm soát đồng thời sáu tháng | Một phía trên: PSI lớn bất thường; bootstrap H0 giữ cố định tập tham chiếu |
| Đặc trưng × tháng | Phân phối từng đặc trưng trong từng tháng giống tham chiếu | Phân phối khác tham chiếu ở ít nhất một nhóm giá trị | 0.05 mỗi ô khi chưa hiệu chỉnh; Bonferroni kiểm soát FWER 0.05 và BH kiểm soát FDR 0.05 trên cùng họ 24 phép kiểm | Không định hướng: χ² bắt mọi thay đổi phân phối; bác bỏ ở đuôi trên của thống kê χ² |
| Tỷ lệ duyệt theo thời gian | Tỷ lệ đề xuất DUYET giữ ở mức nền gộp T1–T2 (giai đoạn I coi là ổn định); không có thay đổi kéo dài | Tỷ lệ đề xuất DUYET tăng hoặc giảm kéo dài so với mức nền | Không gán α = 0.05 cho từng điểm; đăng ký CUSUM k = 0.5, h = 5 và ARL0 xấp xỉ 465 quan sát mỗi phía theo thiết kế lab | Hai phía; nối báo động với nhật ký thay đổi và cấu hình trước khi kết luận nguyên nhân |
| DI giới tính tháng t | DI giới tính = 0.80, mức sàng lọc đã chọn; dữ liệu chưa phân biệt được với mốc này | DI giới tính khác 0.80; chỉ kết luận thấp hơn mốc khi toàn bộ KTC nằm dưới 0.80 | 0.05 danh nghĩa mỗi tháng, dùng KTC bootstrap phân tầng 95%; chưa hiệu chỉnh đồng thời sáu tháng | Hai phía theo KTC 95%; KTC chứa 0.80 là chưa đủ bằng chứng, không phải chứng nhận đạt |

Đăng ký do Tuấn soạn trước khi chạy `scripts/kiem_dinh.py` và trước khi có `ket-qua/phan-b-*` trong checkout này. Đây là phương án phân tích đã ghi trước, không ghi nhận thay xác nhận của Khánh/Tiệp. Giữ nguyên mục 0 khi ghép kết quả; nếu đổi phương án phải ghi ngày, lý do và phân biệt phân tích bổ sung sau khi xem số. Mốc công bằng 0.80 là ngưỡng sàng lọc của bài, không phải kết luận pháp lý.

Đính chính trước khi chạy Phần B: mốc CUSUM là gộp T1–T2 đúng theo mô tả `scripts/kiem_dinh.py`, thay chữ T1 của bản đăng ký đầu tiên. Chưa có kết quả `phan-b-*` khi đính chính; không thay hướng kiểm định hoặc k/h theo kết quả.

## 1 · PSI dưới H0

- Phân vị 99 của PSI lớn nhất dưới H0: 0.019 (từ bảng phân phối không bootstrap 2000 lần trong `ket-qua/phan-b-psi-null.md`, giá trị lớn nhất quan sát dưới H0 là 0.029).
- Các tháng bác bỏ H0 ở α đã đăng ký: T3 (PSI = 0.174, p = 0.0005), T4 (PSI = 1.286, p = 0.0005), T5 (PSI = 0.182, p = 0.0005) và T6 (PSI = 0.173, p = 0.0005) đều bác bỏ H0 ở α = 0.01; T1 (PSI = 0.012, p = 0.1059) và T2 (PSI = 0.009, p = 0.3018) không bác bỏ H0.
- Ở n = 800, ngưỡng 0,10 khắt khe hay lỏng so với phân phối không, vì sao: Khắt khe hơn đối với việc phát báo động (bảo thủ, khó vượt ngưỡng hơn) so với ngưỡng thống kê vì 0.10 cao hơn gấp hơn 5 lần phân vị 99 của PSI lớn nhất dưới H0 (0.019) và gấp hơn 3 lần cả mức lớn nhất dưới H0 (0.029); quy tắc 0.10/0.25 là kinh nghiệm không gắn với cỡ mẫu n hay tỷ lệ báo động sai α, nên với n = 800 nhiễu lấy mẫu nhỏ, nhiều thay đổi có ý nghĩa thống kê (PSI trong khoảng 0.02–0.09) vẫn không vượt 0.10, dù đổi lại ngưỡng 0.10 giúp tránh báo động vì thay đổi nhỏ ít tác động.
- (Không chấm điểm) Ngưỡng χ² hệ số 1/N có khớp p99 bootstrap không? Vì sao hệ số là 1/N chứ không phải 1/M + 1/N: Khớp hoàn toàn đến ba chữ số thập phân ở cả bốn đặc trưng (Điểm bài kiểm tra 0.017 vs 0.017; Số lần vi phạm 0.014 vs 0.014; Số năm kinh nghiệm 0.017 vs 0.017; Loại xe 0.012 vs 0.012). Hệ số đúng là 1/N vì bootstrap giữ cố định tập gốc (M = 977) và chỉ rút lại tháng vận hành (N = 800); hệ số 1/M + 1/N chỉ dùng khi cả hai tập đều là mẫu ngẫu nhiên độc lập (nếu dùng sai, ngưỡng χ² 99% vọt lên 0.021–0.030, gần gấp đôi).
- T4 và T6 đều có p bootstrap nhỏ nhất có thể, vậy hai tháng nghiêm trọng như nhau không, vì sao: Không nghiêm trọng như nhau; p = 0.0005 (= 1/2001) chỉ nói cả hai đều vượt xa nhiễu lấy mẫu chứ không đo độ lớn hay tác động thực tế. Về trôi đầu vào, T4 có PSI lớn nhất = 1.286 (Điểm bài kiểm tra, do đổi bộ đề TD-03 làm lệch tỷ lệ duyệt 0.32 và tỷ lệ khớp tụt xuống 0.57), lớn gấp hơn 7 lần T6 có PSI lớn nhất = 0.173 (Số năm kinh nghiệm, tương đương T3 = 0.174 và T5 = 0.182); trong khi mức nghiêm trọng của T6 lại đến từ thay đổi ngưỡng 0.58 không được duyệt khiến DI giới tính giảm xuống 0.62 chứ không phải do trôi đầu vào tăng thêm, nên luôn phải báo cáo độ lớn và bối cảnh cùng với p-value.

## 2 · Đa kiểm định

- Số báo động chưa hiệu chỉnh / Bonferroni / BH: 6/24 / 5/24 / 5/24.
- Ô bị loại sau hiệu chỉnh: T5 · Loại xe (χ² = 7.0, bậc tự do = 2, p = 3.06e-02; báo động khi chưa hiệu chỉnh ở α = 0.05 nhưng bị loại sau cả Bonferroni với ngưỡng p ≤ 0.00208 và BH ở FDR = 0.05).
- Vì sao ô đó nhiều khả năng là báo động sai: Khi chạy đồng thời 24 phép kiểm ở α = 0.05, kỳ vọng số báo động sai dưới H0 đã là α·m = 1.2 và xác suất có ít nhất một báo động sai xấp xỉ 0.71; hơn nữa T5 · Loại xe chỉ có p = 3.06e-02 sát mức 0.05 (khác hẳn 5 ô thật có p từ 1.63e-93 đến 1.49e-15), độ lớn PSI chỉ 0.02 trong `ket-qua/theo-doi.md`, không khớp thay đổi nào trong `du-lieu/nhat-ky-thay-doi.csv` và không duy trì sang T6 (p = 5.54e-01).

## 3 · CUSUM

- Điểm bắt đầu ước lượng của thay đổi ở T4 (mã quyết định): Q02406; báo tăng tại Q02421, phù hợp thời điểm đổi bộ đề ở TD-03. Đây là ước lượng từ lần cuối tổng CUSUM bằng 0, không phải thời điểm thay đổi được chứng minh chính xác.
- Điểm bắt đầu ước lượng của thay đổi ở T6 (mã quyết định): Q04107; báo giảm tại Q04116. Cột ngưỡng T6 cho thấy 0.58 thay vì 0.50, dù không có dòng nhật ký phê duyệt; CUSUM phát hiện đổi tỷ lệ, vết kiểm toán mới giải thích nguyên nhân.
- Báo động không nối được với thay đổi nào trong nhật ký: Báo giảm Q01503 ở T2, ước lượng bắt đầu Q01494, không có thay đổi tương ứng trong nhật ký. T6 cũng không có bản ghi thay đổi nhưng có bằng chứng trực tiếp từ cấu hình, nên không xếp T6 là báo động sai chỉ vì thiếu nhật ký.
- Giải thích bằng ARL0: Với k = 0.5, h = 5, ARL0 xấp xỉ 465 quan sát mỗi phía theo thiết kế tham khảo của lab; trên 4800 quyết định, vài báo động sai là có thể xảy ra. Đây là thời gian trung bình tới báo động dưới H0 chứ không phải xác suất sai của từng báo động hoặc chu kỳ cố định; chuỗi Bernoulli và nền ước lượng có thể khác giả định thiết kế. Tổng 34 lần báo trong dữ liệu có cả thay đổi thật và báo lặp sau đặt lại, không được coi tất cả là báo sai hay lấy 4800/465 làm số báo sai chính xác.

## 4 · Lực kiểm định của DI

- Các tháng có KTC 95% không chứa 0,80: T4: [0.91, 1.00], nằm trên mốc; T6: [0.50, 0.75], nằm dưới mốc. T1, T2, T3, T5 đều chứa 0.80 nên chưa phân biệt được với mốc này; không đồng nghĩa đã chứng minh đạt.
- Số ứng viên nữ cần để phát hiện DI = 0,80: 362, khoảng 4 tháng nếu có khoảng 100 nữ/tháng; kiểm định cỡ mẫu một phía α = 0.05, lực 0.80, so với H0 DI = 0.91, p_nam = 0.59 theo T1–T2. Đây là cận dưới vì công thức bỏ qua nhiễu tỷ lệ nam, khác câu hỏi KTC hai phía so với mốc 0.80 ở bảng theo tháng.
- Nhóm đề xuất giám sát DI thế nào cho Ủy ban: Báo hằng tháng DI, số nữ/nam, tỷ lệ duyệt, KTC và thành phần kinh nghiệm; bổ sung cửa sổ tích lũy đủ cỡ mẫu, giữ riêng giai đoạn có đổi nguồn/ngưỡng để tránh gộp che sự cố. Khoảng 100 nữ/tháng thường thiếu lực để phát hiện giảm nhỏ; không trì hoãn điều tra khi có cảnh báo hoặc cấu hình chưa duyệt. Ngưỡng tác nghiệp vẫn áp dụng theo kế hoạch nhóm, KTC giúp đánh giá độ bất định; kiểm tra giao thoa và nhãn độc lập trước kết luận về công bằng, không coi ngưỡng 0.80 là kết luận pháp lý.

## 5 · Monitoring theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 1, 3, 5, 6, 8, 10
- Lý do, mỗi đoạn một câu: [1] Gộp sáu tháng có thể che các thay đổi theo thời gian nên PSI gộp thấp không chứng minh mọi tháng ổn định; [3] Không hiệu chỉnh 240 phép kiểm làm tăng báo động sai và hai p nhỏ chưa chứng minh cần huấn luyện lại; [5] DI tăng theo thời gian chưa chứng minh cập nhật gây cải thiện vì thành phần ứng viên có thể thay đổi và chưa kiểm soát yếu tố gây nhiễu; [6] Chọn ngưỡng sau khi xem số để chỉ một tháng vượt là điều chỉnh theo kết quả và không còn là kế hoạch báo động đăng ký trước; [8] Đầu vào không trôi không bảo đảm quan hệ đầu vào–kết quả hoặc cấu hình vận hành giữ nguyên nên không suy ra độ chính xác không đổi; [10] p = 0.03 không đo mức nghiêm trọng và còn phải xét đa kiểm định cùng độ lớn tác động trước quyết định dừng.

## 6 · Bài đọc Epic (không chấm điểm)

- Bảng 2×2 (TP, FP, FN, TN): Không thực hiện bài đọc tự chọn trong lần nộp này.
- Độ nhạy / PPV / độ đặc hiệu / số cảnh báo cho một ca thật: Không thực hiện bài đọc tự chọn.
- Vì sao nhãn khởi phát theo can thiệp làm AUC phát triển cao hơn: Không thực hiện bài đọc tự chọn.
- Một lý do AUC theo khung giờ bị lệch: Không thực hiện bài đọc tự chọn.
- Giai đoạn COVID hiện ra ở kiểm định nào: Không thực hiện bài đọc tự chọn.

## 7 · Epic và COVID (không chấm điểm)

- KTC 95% hiệu tỷ lệ tuần +21 so với −21: Không thực hiện bài thực hành tự chọn trong lần nộp này.
- Tuần CUSUM báo động: Không thực hiện bài thực hành tự chọn.
- Bệnh-nhân-ngày không độc lập làm p-value thật lớn hơn hay nhỏ hơn: Không thực hiện bài thực hành tự chọn.
- Trôi đầu vào hay trôi khái niệm, kết luận được gì khi chưa có nhãn: Không thực hiện bài thực hành tự chọn.

## 8 · Suy luận ngược EEOC (không chấm điểm)

- Quy tắc 4/5 là sàng lọc hay kiểm định: Không thực hiện bài suy luận tự chọn trong lần nộp này.
- Rủi ro còn lại nếu bỏ báo cáo DI: Không thực hiện bài suy luận tự chọn.
- Câu gửi Ủy ban: Không thực hiện bài suy luận tự chọn.
