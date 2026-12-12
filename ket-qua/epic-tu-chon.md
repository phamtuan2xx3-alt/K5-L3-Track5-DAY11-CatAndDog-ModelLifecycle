# Bằng chứng tính toán bài Epic tự chọn

Tính từ số trong đề và CSV Ngày 11, không lấy dữ liệu lab cũ.

- TP=843; FP=6128; FN=1709; TN=29775; tổng=38455.
- Độ nhạy=0.330329; PPV=0.120930; độ đặc hiệu=0.829318; cảnh báo/ca thật=8.269276.
- Ngày −21: 953/10159 = 0.093808; ngày +21: 1363/6634 = 0.205457.
- Hiệu +21 trừ −21 = 0.111648; SE độc lập = 0.005742; KTC Wald 95% = [0.100393, 0.122903].
- Nền gộp sáu tuần đầu = 0.089882; z_t=(p_t−p_nền)/sqrt(p_nền(1−p_nền)/n_t); S_t=max(0,S_(t−1)+z_t−0.5); báo lần đầu khi S>5, không đặt lại trong bảng: ngày +7 (tuần +1). Nền được coi cố định; chưa tính bất định ước lượng nền hoặc tương quan bệnh nhân lặp.

| Ngày so với ca đầu | Cảnh báo/bệnh-nhân-ngày | z | S |
|---|---|---|---|
| -14 | 956/10001 | 1.996 | 1.496 |
| -7 | 894/10189 | -0.755 | 0.240 |
| +0 | 921/9830 | 1.321 | 1.061 |
| +7 | 911/8593 | 5.229 | 5.790 |
| +14 | 1042/6861 | 17.953 | 23.243 |
| +21 | 1363/6634 | 32.913 | 55.656 |
| +28 | 1478/6475 | 38.932 | 94.088 |
| +35 | 1504/6536 | 39.637 | 133.225 |

CSV đặt mốc bằng số ngày cách nhau 7, không phải nhãn tuần: +7 là tuần +1. Khoảng tin cậy là tính minh họa theo độc lập, không phải khoảng đã hiệu chỉnh cụm; cùng người nhiều ngày và liên hệ giữa bệnh viện/tuần cần được xử lý khi phân tích thực tế.
