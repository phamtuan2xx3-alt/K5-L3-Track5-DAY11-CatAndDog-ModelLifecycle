# Bàn giao phần Tuấn · Ngày 11

> Cập nhật hoàn thiện mở rộng: đã làm B mục 6–8 (Epic, COVID và lập luận EEOC), toàn bộ Phần C và thử sửa chữ ký rồi khôi phục; kết quả lưu trong `ket-qua/`. Đã soạn phiếu ra lớp và bài cá nhân FaceCheck của Tuấn tại `ngay-11/bai-ca-nhan-tuan.md`; chưa nộp thay trên LMS/giấy. Ba bộ kiểm tra Lab/B/capstone đều đạt và `nang_cao.py tat-ca` chạy thành công. Phần “chưa làm tự chọn” ở các biên bản cũ dưới đây đã được thay bằng trạng thái này. Nhận xét giảng viên Checkpoint 2 và nhóm đọc chéo vẫn chưa có thông tin thực tế để bổ sung; không xác nhận đã xử lý hai đầu vào này.

> Cập nhật sau khi pull đến `d4b140f`: đã nhận phần Khánh/Tiệp, ghép đủ báo cáo mục 1–6 và hoàn thiện B mục 3–4. Đã đối chiếu ngưỡng Charter với CSV, thống nhất thời hạn dừng 1 giờ trong báo cáo/Charter theo bảng nhóm. Chạy lại bốn phép kiểm B cho kết quả không đổi; điều tra T6 xác nhận 84 đề xuất khác đi. Cả ba lệnh `py -m labkit`, `py -m labkit --phan-b`, `py -m labkit --capstone` đều đạt. Các mục bên dưới là biên bản bàn giao trước khi nhận bài, không còn là trạng thái hiện tại. Chỉ còn nhận xét giảng viên Checkpoint 2 và tên nhóm đọc chéo chưa được cung cấp; không tự điền thay. Các bài đọc B không chấm điểm được ghi rõ không thực hiện; Phần C không bắt buộc chưa làm.

## Nội dung đã soạn

- `cong-phe-duyet.csv`: đủ G1–G5, mỗi cổng một bằng chứng và người ký; G3 do KD ký kiểm định, G4 do UB_AI duyệt triển khai.
- `bao-cao-vong-doi.md`: mục 4 giám sát TRONG_VONG, quyền đảo/dừng và SLA; mục 5 đề xuất TAM_DUNG cùng ba việc có người/hạn; mục 6 đối chiếu SEC, NYDFS và SR 11-7 từ văn bản gốc. Mục 1–3 giữ cho Khánh/Tiệp bàn giao để Tuấn tổng hợp.
- `lab-11-phan-b/tra-loi.md`: mục 0 đã đăng ký trong commit `e1dfeb1` trước khi có kết quả Phần B. Đính chính nền CUSUM từ T1 sang gộp T1–T2 theo script trước khi chạy B, giữ k = 0.5 và h = 5; không chạy `kiem_dinh.py` trong phần việc này. Mục 5 chọn các đoạn lỗi 1, 3, 5, 6, 8, 10, giữ nhãn của mẫu để Khánh ghép tiếp.
- Charter: kế thừa đúng một file từ repo Ngày 10 TTK, bỏ khối hướng dẫn mẫu Ngày 10 còn sót, chuyển các link tương đối cũ về commit nguồn; bổ sung đủ năm ý vòng đời Ngày 11. Các trạng thái chờ duyệt và giới hạn ở nguồn được giữ.

## Nguồn lab cũ đã dùng

File duy nhất được chuyển nội dung: `../K5-L3-Track5-DAY10-TTK-FairnessAudit/capstone/van-hanh/charter-v0.md`, SHA-256 `a70bad97a54883394a6e01a3abd8e54feb8c67c72e8143c52a979a8f0ceb1fe9`.

HEAD local và main của [fork Ngày 10 BSFactor](https://github.com/BSFactor/K5-L3-Track5-DAY10-TTK-FairnessAudit/tree/b7dbad00f959286c5574ec05fd0ba137b5641f97) đều là `b7dbad00f959286c5574ec05fd0ba137b5641f97`; file nguồn không có thay đổi local khi chuyển. Không gom thêm file từ lab khác. Các link fork cũ có sẵn trong Charter chỉ được giữ như tham chiếu, không tải nội dung về.

Chưa có phản hồi giảng viên Checkpoint 2 để xử lý: kiểm tra tài liệu local, issues và pull requests cả mở/đóng, cùng commit comments công khai của fork Ngày 10 đều chưa thấy phản hồi (ba danh sách GitHub trống khi kiểm tra). Chưa truy cập được phản hồi trên LMS; đây vẫn là đầu vào còn thiếu, không dùng phiếu tự kiểm thay nhận xét giảng viên.

## Đầu vào và bàn giao tiếp

Để điền số phần giám sát của Tuấn, đã chạy đúng lệnh đề Ngày 11:

```powershell
$env:PYTHONUTF8 = "1"
py scripts/huan_luyen.py --ten v2 --cau-hinh du-lieu/driverfast-v2.txt
py scripts/theo_doi.py
```

Bốn file sinh ra là `ket-qua/v2-mo-hinh.json`, `v2-du-doan.csv`, `theo-doi.csv`, `theo-doi.md`. Đây là kết quả Ngày 11, không lấy từ Ngày 10. Khánh dùng tiếp để đăng ký và thử cổng từ chối, không cần ghi đè/xóa kết quả. Tỷ lệ đảo đề xuất lấy đúng dòng của báo cáo: T1 = 0.29, T4 = 0.43.

| Người nhận | Việc cần bàn giao cho Tuấn |
|---|---|
| Khánh | `tai-hien.csv`, sổ phiên bản 2.0 ở VAN_HANH qua đúng cổng và có lần từ chối, mã băm cùng bộ bằng chứng cho báo cáo mục 1; kết quả bốn phép kiểm B; câu trả lời B mục 1–2 và bản ghép cuối; ghi chép lab |
| Tiệp | Ngưỡng đã chốt, nhật ký sáu tháng và điều tra T5/T6 cho báo cáo mục 2–3; ma trận tám kiểm soát; B mục 3–4 |

Phương án ngưỡng Tuấn đề xuất để Tiệp rà (không tự ghi vào file Tiệp): PSI 0.10/0.25; tỷ lệ khớp 0.65/0.60; DI 0.85/0.80; lệch tỷ lệ duyệt 0.08/0.12. Nếu nhóm chốt khác, Tuấn phải cập nhật Charter và phần liên quan trong báo cáo, Khánh chạy lại áp ngưỡng; không để hai bộ ngưỡng mâu thuẫn khi nộp. Ma trận cần khớp các cổng, quyền dừng, SLA và quản lý thay đổi trong Charter.

Tuấn đã mở `tai-hien.csv` để soát nhưng tám dòng chưa được điền nên chưa thể xác nhận nội dung. Nhóm đọc chéo chưa được chỉ định. Chưa có bằng chứng phê duyệt chung của nhóm/Ủy ban đối với đề xuất chính sách; không ghi thành đã ký duyệt.

## Kiểm tra đã chạy và giới hạn

- `py scripts/kiem_cong.py`: đạt kiểm tra hình thức, không có lỗi.
- `py -m labkit`: chưa đạt, còn ba nhóm lỗi ở tái hiện, vòng đời/ngưỡng/sổ và ghi chép.
- `py -m labkit --phan-b`: chưa đạt, còn tám nhóm lỗi gồm các mục chung, câu trả lời B còn trống và bốn file kết quả B chưa sinh.
- `py -m labkit --capstone`: chưa đạt, còn bốn nhóm lỗi; riêng cổng phê duyệt và mục Charter Ngày 11 đã được bộ kiểm tra chấp nhận về hình thức.

Không chốt toàn bài sẵn sàng nộp. Sau khi nhận phần Khánh/Tiệp, Tuấn ghép báo cáo và đối chiếu chính sách lần cuối; Khánh chạy lại đầy đủ các kiểm tra theo phân công. Phần C và các bài đọc B không chấm điểm chưa thuộc phạm vi thực hiện lần này.
