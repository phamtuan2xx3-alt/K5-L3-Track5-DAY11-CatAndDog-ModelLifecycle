# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: DriverFast 2.0 đang ở giai đoạn VAN_HANH (ngưỡng duyệt 0.50); 8 ký tự đầu mã băm mô hình là `2d8267ed` (mã băm dữ liệu `804d5797`, mã nguồn `ce696694`, cấu hình `77ef76ff`, khớp `ket-qua/so-mo-hinh.json`).
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: Bước 2 (`PHAT_TRIEN->VAN_HANH`) do `NHOM_PT` gửi chỉ kèm `EV-KD` đã bị cổng từ chối và ghi vào lịch sử vì 4 lỗi: nhảy cóc từ `PHAT_TRIEN` sang `VAN_HANH` bỏ qua `KIEM_DINH`; vi phạm phân tách nhiệm vụ do người phát triển tự duyệt mô hình của mình; thiếu bằng chứng `EV-CN`, `EV-GS`; thiếu `--ghi-chu` nêu căn cứ quyết định.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: Bước 3 `CHU_HT` duyệt chuyển `PHAT_TRIEN->KIEM_DINH` dựa trên `EV-DS`, `EV-CB`, `EV-MC`; bước 4 `UB_AI` (Ủy ban Quản trị AI) duyệt chuyển `KIEM_DINH->VAN_HANH` cho hệ thống cấp 3 dựa trên `EV-KD` (báo cáo kiểm định độc lập), `EV-GS` (kế hoạch giám sát có ngưỡng và hành động) và `EV-CN` (thiết kế giám sát của con người).

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: …
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): …
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: …

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): …
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: …
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: …
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: …

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: TRONG_VONG; tuyển dụng ảnh hưởng trực tiếp sinh kế nên VH phải xem hồ sơ và căn cứ độc lập trước mọi quyết định cuối, có đủ thời gian và quyền từ chối đề xuất; mô hình chỉ hỗ trợ, không tự động từ chối ứng viên.
- Ai được đảo một đề xuất của mô hình: VH (nhân viên tuyển dụng) được đảo DUYET hoặc TU_CHOI sau khi kiểm tra hồ sơ; ghi quyết định cuối, lý do, người thực hiện và thời điểm vào nhật ký, chuyển ca tranh chấp cho CHU_HT; không sửa lại đề xuất gốc để che việc đảo.
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: CHU_HT chịu trách nhiệm tạm dừng dùng đề xuất trong tối đa 2 giờ từ khi phát hiện chạm ngưỡng; RR_AI được yêu cầu tạm dừng và chuyển cấp UB_AI nếu CHU_HT không đáp ứng. Với cấu hình không được duyệt phải chặn sử dụng ngay khi phát hiện, báo CHU_HT và RR_AI trong 1 giờ; UB_AI quyết định cho chạy lại hoặc ngừng dùng. Đây là SLA nội bộ đề xuất cho bài lab, chưa phải bằng chứng phê duyệt.
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: T1 = 0.29; T4 = 0.43, tăng 14 điểm phần trăm theo dòng “Tỷ lệ nhân viên đảo đề xuất” trong `ket-qua/theo-doi.md`. Nhân viên phải can thiệp nhiều hơn khi đầu vào bài kiểm tra thay đổi ở TD-03; tỷ lệ đảo thấp không tự chứng minh mô hình đúng vì nhân viên có thể làm theo gợi ý, cần kiểm tra mẫu với đánh giá độc lập.
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: Chỉ huấn luyện lại sau khi CHU_HT và KD xác minh suy giảm thực trên kết quả độc lập, rà nguyên nhân nguồn dữ liệu/nhãn/cấu hình và có dữ liệu đại diện được CHU_DL cùng DPO duyệt; KD kiểm định lại hiệu năng và công bằng trước khi UB_AI cho triển khai phiên bản mới. Không huấn luyện lại để chữa ngưỡng 0.58 chưa duyệt ở T6; trước hết khóa thay đổi và kiểm tra cấu hình 0.50 được duyệt. Đề xuất UB_AI ngừng dùng nếu không còn căn cứ dùng dữ liệu, rủi ro tác động không thể giảm hoặc kiểm định lại vẫn không đạt các ngưỡng đã được duyệt sau hai vòng khắc phục; trong thời gian đó xử lý thủ công và giữ quyền khiếu nại.

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): TAM_DUNG
- Ba việc phải làm, mỗi việc có người chịu và hạn: (1) CHU_HT tạm dừng dùng đề xuất ngay khi phát hiện cấu hình chưa duyệt, hoàn tất trong tối đa 2 giờ và chuyển sang nhân viên xét độc lập; NHOM_PT chỉ thực thi kỹ thuật, RR_AI giám sát và lưu nguyên nhật ký/cấu hình. (2) CHU_HT phối hợp VH rà toàn bộ hồ sơ T6 có đề xuất khác giữa ngưỡng 0.58 và 0.50 trong 2 ngày làm việc, ghi ảnh hưởng theo giới và quyết định cuối, liên hệ xét lại trường hợp bất lợi; RR_AI đối chiếu số lượng với điều tra của Tiệp và kiểm tra vết thay đổi. (3) RR_AI trình UB_AI trong 5 ngày làm việc gói kiểm định lại gồm nguồn điểm TD-03/TD-04, DI kèm cỡ mẫu và KTC, cấu hình được duyệt và kiểm thử khôi phục; chỉ mở lại sau khi UB_AI ký, KD xác nhận kết quả và giám sát có người chịu. Khôi phục ngưỡng không tự giải quyết chênh lệch công bằng ở T5/T6.

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: THAY_DOI_KHONG_DUYET; gần nhất T6, vì triển khai/cấu hình thực tế lệch bản kiểm soát làm thay đổi hành vi hệ thống. Đây là đối chiếu theo mã lab, không có nghĩa hai sự cố có cùng cơ chế kỹ thuật. [Lệnh SEC, đoạn 13–16](https://www.sec.gov/files/litigation/admin/2013/34-70694.pdf).
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: 97 email trước 9:30 sáng; thông điệp không được thiết kế như cảnh báo hệ thống nên nhân viên thường không đọc ngay, và quy trình ứng phó thiếu cơ chế dừng trước hoạt động bất thường. [Lệnh SEC, đoạn 19, 21 và 27](https://www.sec.gov/files/litigation/admin/2013/34-70694.pdf).
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): Gần 400.000 ứng viên New York; KHONG_VI_PHAM theo lựa chọn nhãn của bài, hiểu chính xác là điều tra không tìm thấy bằng chứng vi phạm cho vay công bằng do đối xử khác biệt hoặc tác động bất lợi. Kết luận này không xóa các thiếu sót về dịch vụ và minh bạch; một khiếu nại là tín hiệu cần điều tra, chưa đủ kết luận thống kê. [NYDFS, mục III.a, trang 6–7 của PDF](https://www.dfs.ny.gov/system/files/documents/2021/03/rpt_202103_apple_card_investigation.pdf).
- SR 11-7: ba thành phần của thẩm định mô hình: Đánh giá tính hợp lý về khái niệm và bằng chứng phát triển; giám sát liên tục gồm kiểm tra quy trình và đối chuẩn; phân tích kết quả gồm kiểm tra ngược. Trả lời theo văn bản SR 11-7 năm 2011 mà đề yêu cầu. [SR 11-7, mục V, trang 11 của PDF](https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107a1.pdf#page=11).
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: TY_LE_KHOP là chỉ số gần nhất vì so đề xuất với quyết định cuối của nhân viên, nhưng quyết định đó chưa phải kết quả năng lực thực và có thể bị gợi ý mô hình chi phối. Khi nhãn độc lập về muộn, chưa thể xác nhận hiệu năng hiện tại bằng phân tích kết quả; cần báo độ trễ/cỡ mẫu, kiểm tra sau khi nhãn về và dùng giám sát đầu vào, đầu ra, cấu hình cùng rà soát thủ công trong lúc chờ. [SR 11-7, mục V.3, trang 13–14 của PDF](https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107a1.pdf#page=13).
