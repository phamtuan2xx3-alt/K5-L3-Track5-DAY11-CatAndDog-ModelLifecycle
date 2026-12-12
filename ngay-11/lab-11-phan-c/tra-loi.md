# Tờ trả lời Lab 11 · Phần C (thưởng, tối đa +10)

> Thay mỗi `…`. Giữ nguyên chữ trước dấu `:`. Số lấy từ `ket-qua/phan-c-*.md`, giữ đúng 3 chữ số thập phân.

## 1 · CBPE

- Tháng CBPE ước lượng lệch nhất: T4, chênh ước lượng trừ thật +0.214 theo `ket-qua/phan-c-cbpe.md`.
- Độ chính xác ước lượng và thật của tháng đó: 0.780 và 0.566.
- Giả định CBPE bị vi phạm và thay đổi nào trong nhật ký gây ra: Quan hệ điểm–nhãn và hiệu chỉnh xác suất phải giữ như T1; TD-03 đổi bộ đề sang đề B làm ý nghĩa đầu vào đổi, nên ánh xạ đã hiệu chỉnh không còn đáng tin. Đây là dấu hiệu vi phạm giả định ổn định/không trôi khái niệm; nhãn của lab là quyết định nhân viên, chưa đủ xác nhận năng lực thực của ứng viên.
- CBPE có bắt được thay đổi ngưỡng T6 không, vì sao: Không xác định được thay đổi trái phép chỉ bằng CBPE; ước lượng 0.698 so với thật 0.664, chênh +0.034. Nó dùng đề xuất đang chạy để tính xác suất đúng nên có thể phản ánh thay đổi hiệu năng kỳ vọng, nhưng không biết ngưỡng 0.58 đã được duyệt chưa; cần kiểm cấu hình đã ký và nhật ký.

## 2 · Conformal

- q̂: 0.6767 theo file kết quả (làm tròn 3 chữ số là 0.677); giá trị thứ 721 trong 800 điểm hiệu chuẩn T1.
- Tháng độ phủ thấp nhất và độ phủ: T4; 0.741, thấp hơn mức mục tiêu 0.900.
- Nhóm giới có độ phủ thấp hơn ngay cả ở T1: Nữ 0.848 so với nam 0.911; độ phủ chung T1 0.902. Bảo đảm biên chung không bảo đảm từng nhóm; có thể hiệu chuẩn Mondrian theo nhóm khi đủ dữ liệu, vẫn cần giả định hoán đổi được trong nhóm.
- Vì sao bảo đảm 90% không còn đúng ở tháng đó: T4 đổi bộ đề TD-03 làm dữ liệu không còn hoán đổi được với T1, nên bảo đảm lý thuyết không áp dụng; độ phủ thực thấp phải đo khi nhãn về, không suy ra chỉ từ tập dự đoán.
- Tín hiệu nào của conformal có ngay khi chưa có nhãn: Tập hai nhãn là ca chưa chắc cần người xét; T4 có 257 ca, T6 366 ca. Tập rỗng cũng là tín hiệu cần xử lý nếu xuất hiện (kết quả lab đều 0); tỷ lệ tập hai nhãn không tự chứng minh hiệu năng tốt hoặc xấu.

## 3 · Ký số

- Tháng bị từ chối chạy: T6; ngưỡng vận hành 0.58 khác cấu hình 0.50 đã ký, các tháng T1–T5 được chấp nhận ở trạng thái file hợp lệ.
- Số quyết định bị lật: 84 đề xuất ở T6 so với ngưỡng đã ký; không đồng nghĩa 84 quyết định cuối của nhân viên bị đổi.
- Sửa ngưỡng trong file chữ ký thì kết quả là gì: Đã thử đổi `statement.predicate.cau_hinh_van_hanh.nguong_duyet` thành 0.58 và giữ HMAC cũ; script báo chữ ký SAI, cả T1–T6 bị TỪ CHỐI chạy. Đã khôi phục nguyên file hợp lệ và chạy lại; kết quả thử nghiệm được ghi trực tiếp tại câu trả lời này, báo cáo trạng thái đã khôi phục ở `ket-qua/phan-c-ky.md`. Khóa lab là khóa minh họa công khai, không phải bảo vệ triển khai thật.
- Một điểm OMS/Sigstore thật mạnh hơn HMAC của lab: Chữ ký bất đối xứng cho phép bên kiểm tra xác minh mà không giữ bí mật có thể dùng để ký lại; Sigstore còn gắn danh tính chứng thư và nhật ký minh bạch. HMAC dùng chung khóa nên bên biết khóa kiểm tra cũng có thể ký giả. Chữ ký hợp lệ chỉ chứng minh tính toàn vẹn/xuất xứ theo chính sách tin cậy, không chứng minh mô hình công bằng hay đúng.

## 4 · Đề xuất cho Ủy ban

- Kết hợp ba kỹ thuật vào quy trình giám sát thế nào, mỗi kỹ thuật nói rõ giới hạn: UB_AI ký duyệt gói mô hình và cấu hình; bộ nạp phải kiểm chữ ký, digest và ngưỡng trước khi cho chạy, sai thì chặn và báo CHU_HT/RR_AI. Trong vận hành, CBPE ước lượng hiệu năng khi nhãn muộn nhưng phải cảnh báo giả định hiệu chỉnh/không trôi khái niệm, không dùng nó để chứng nhận an toàn. Conformal chuyển tập hai nhãn/rỗng cho VH và theo dõi độ phủ theo nhóm khi nhãn về, không coi bảo đảm chung là bảo đảm nhóm hoặc còn hiệu lực dưới drift. RR_AI kết hợp ba tín hiệu với bốn ngưỡng Phần A, nhật ký thay đổi, cỡ mẫu và kiểm định B; CHU_HT dừng trong 1 giờ, UB_AI chỉ cho mở lại sau kiểm định và phê duyệt. Bổ sung kiểm tra digest bắt buộc khi triển khai thật: script minh họa hiện in lỗi digest nhưng điều kiện chấp nhận từng tháng chỉ xét chữ ký và ngưỡng, nên chưa phải bộ nạp an toàn hoàn chỉnh.
