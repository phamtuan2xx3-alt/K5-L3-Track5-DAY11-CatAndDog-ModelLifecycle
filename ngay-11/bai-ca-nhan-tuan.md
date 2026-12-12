# Bài cá nhân · Phạm Quang Tuấn · 2A202603824

## Phiếu ra lớp — nội dung để nộp trên giấy

Tỷ lệ duyệt giảm khi cơ cấu người nộp không đổi chưa đủ kết luận trôi khái niệm. Tôi kiểm tra trước phiên bản, mã băm, ngưỡng và nhật ký thay đổi so với cấu hình đã được duyệt; sau đó kiểm tra lỗi pipeline và ý nghĩa các trường đầu vào. Nếu cấu hình lệch thì tạm dừng dùng đề xuất và khôi phục có kiểm tra/phê duyệt; nếu cấu hình đúng mới điều tra quan hệ đầu vào–kết quả bằng nhãn độc lập. Không huấn luyện lại ngay khi chưa rõ nguyên nhân.

## Bài sau buổi — FaceCheck (dưới 400 chữ)

Tôi chọn FaceCheck, hệ thống xác minh khuôn mặt tài xế. Các ngưỡng sau là đề xuất nội bộ để thảo luận, chưa phải chính sách đã được duyệt.

Hai chỉ số giám sát hằng tháng: tỷ lệ từ chối nhầm trên tập tài xế thật đã xác minh độc lập, cảnh báo từ 3%, dừng từ 5%; tỷ lệ chấp nhận nhầm trên bộ kiểm thử giả mạo được kiểm soát, cảnh báo từ 0,1%, dừng từ 0,5%. Mỗi báo cáo ghi mẫu số, khoảng tin cậy, thiết bị và nhóm được phép kiểm định. Không có mẫu giả mạo đủ lớn thì không kết luận an toàn chỉ vì chưa quan sát lỗi.

Nhãn của hồ sơ tranh chấp chỉ có sau khi nhân viên xác minh; đề xuất SLA hai ngày làm việc, chưa có bằng chứng về độ trễ thực tế. Trong lúc chờ, theo dõi tỷ lệ không xác minh được, chất lượng ảnh, lỗi SDK, phân bố điểm và sự thay đổi theo thiết bị. Các tín hiệu này không thay được tỷ lệ sai có nhãn; không khóa tài khoản chỉ dựa vào FaceCheck, phải có kênh xác minh khác.

Chủ hệ thống FaceCheck theo danh mục hiện hành được tạm dừng, tuyến Rủi ro AI được yêu cầu dừng. Đề xuất dừng trong một giờ khi chạm ngưỡng hoặc phát hiện cấu hình chưa duyệt; bằng chứng gồm log phiên bản, cấu hình ký, số ca sai, mẫu số, ảnh đã bảo vệ quyền truy cập và kết quả xác minh độc lập. Ủy ban quyết định mở lại sau kiểm định.

Hợp đồng dữ liệu phải bắt nhà cung cấp báo trước 14 ngày khi đổi SDK, mô hình, cách chuẩn hóa ảnh hoặc ý nghĩa điểm; có schema/version, mẫu kiểm thử tương thích, người nhận thông báo và quyền chặn/khôi phục bản cũ. Thay đổi khẩn cấp phải báo ngay trước khi áp dụng và có phê duyệt ngoại lệ; giữ bằng chứng, giới hạn ảnh theo mục đích và thời hạn được duyệt.

## Trạng thái nộp

Đã soạn nội dung; chưa nộp LMS và chưa thể thay việc nộp phiếu giấy. Bài cá nhân của Khánh/Tiệp do từng bạn tự xác nhận và nộp, không ghi thay là đã hoàn thành.
