# Bảng đúng/sai của bộ kiểm tra · Day 27

- Nhóm: 03181
- Level: L2
- Nhánh thực hiện: A

## 1. Kết quả kiểm định Practice (Sequence 01–04)

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 | cam03, frame 8–19, lệch 1.10°. |
| moving_only | 03 | 1 | 1 | 1 | 0 | 1/1 | cam05, frame 0–9, moving-static 9.7 px; thiếu nhật ký đối chiếu. |
| size_plausible | 04 | 1 | 1 | 1 | 0 | 1/1 | Track 5, chiều dài 9.50 m, vượt ngưỡng 6 m. |
| size_drift | 01 | 1 | 1 | 1 | 0 | 1/1 | Track 3, frame 10–19, kích thước tăng 25%. |
| yaw_flip | 03 | 1 | 1 | 1 | 0 | 1/1 | Track 2, frame 6–9, góc yaw nhảy 180°. |
| implied_speed | 03 | 2 | 2 | 2 | 0 | 2/2 | Track 4 và 6, frame 11–12, vận tốc 84 m/s, dấu hiệu ID Swap. |
| no_support | 04 | 1 | 1 | 1 | 0 | 1/1 | Track 90, frame 4–11, thiếu điểm LiDAR và vật thể hỗ trợ. |
| **Tổng** | **01–04** | **8** | **8** | **8** | **0** | **8/8** | **100% theo trạng thái flags.** |

Cờ `moving_only` đã được đánh dấu đúng nhưng chưa có đầy đủ bằng chứng trong nhật ký.

## 2. Sequence sạch và ngưỡng đã chỉnh

Sequence 02 không phát sinh cờ QC tự động. Kiểm tra frame 10 trên cam03 cho thấy hình chiếu khớp với vật thể, nhưng có nghi vấn hai cuboid chồng lấn trong LiDAR.

Chưa đủ bằng chứng kết luận Sequence 02 sạch hoàn toàn. Nhóm giữ nguyên các ngưỡng đã lựa chọn và không điều chỉnh riêng cho sequence này.

## 3. Phân biệt đồng bộ và calibration

| Nội dung | Calibration | Synchronization |
| --- | --- | --- |
| Sequence | 01 | 03 |
| Camera | cam03 | cam05 |
| Frame lỗi | 8–19 | 0–9 |
| Số liệu QC | 1.10° | Moving-static 9.7 px |
| Ngưỡng | 0.5° | 6 px |
| Dấu hiệu | Xe đỗ và xe chạy có thể cùng lệch hình chiếu | Xe chạy lệch nhiều hơn xe đỗ |
| Nguyên nhân | SNS | Nghi SNS hoặc PRC |

Calibration được xác minh trên CVAT tại frame 7 và frame 8 của Sequence 01.

Synchronization có chênh lệch moving-static 9.7 px, vượt ngưỡng 6 px. Tuy nhiên, chưa ghi nhận đầy đủ Track ID và độ lệch pixel riêng của xe đỗ và xe chạy.

## 4. Kết quả Holdout (Sequence 05)

Nhóm khóa ngưỡng bằng tag `lock-d27`, chạy QC một lần trên Sequence 05 và không thay đổi threshold.

| Luật | Camera / Track | Frame | Cờ báo | Đúng | Sai | Precision | Giá trị |
| --- | --- | --- | ---: | ---: | ---: | --- | --- |
| calib_step | cam01 | 12–19 | 1 | 1 | 0 | 1/1 | 0.75° |
| implied_speed | Track 3 | 14–15 | 1 | 1 | 0 | 1/1 | 95 m/s |
| implied_speed | Track 8 | 14–15 | 1 | 1 | 0 | 1/1 | 91 m/s |
| **Tổng** | | | **3** | **3** | **0** | **3/3** | **100%** |

Quan sát CVAT xác nhận hình chiếu cam01 khớp tại frame 11 và bắt đầu lệch tại frame 12. Track 3 và Track 8 chuyển sang vật thể khác tại frame 15, phù hợp với lỗi ID Swap.

## 5. Tổng hợp kết quả

| Chỉ số | Practice | Holdout | Tổng |
| --- | ---: | ---: | ---: |
| Số sequence | 4 | 1 | 5 |
| Cờ phát hiện | 8 | 3 | 11 |
| Cờ đánh dấu đúng | 8 | 3 | 11 |
| Cờ đánh dấu sai | 0 | 0 | 0 |
| Precision theo flags | 8/8 | 3/3 | 11/11 |

Nhật ký hiện có 25 dòng, trong đó một số dòng cần bổ sung Track ID và camera. Track 2 của Sequence 03 và Track 90 của Sequence 04 có 4 dòng mỗi track, vượt giới hạn 3 lượt nếu đây đều là lượt mở ảnh riêng biệt.

## 6. Nhánh C: Recall

Không áp dụng vì nhóm thực hiện nhánh A và chưa có danh sách đầy đủ lỗi thực tế được xác minh độc lập.

## 7. Kết luận

Bộ QC phát hiện 11 cờ thuộc 7 loại lỗi trên 5 sequence. Kết quả Holdout cho thấy các ngưỡng đã khóa có khả năng phát hiện bất thường Calibration và ID Swap trên dữ liệu mới.

Nhóm đề xuất Rework đối với các lỗi đã xác nhận và Hold đối với những trường hợp chưa đủ bằng chứng. Hạn chế còn lại là kiểm tra cuboid chồng lấn, số liệu residual riêng của xe đỗ và xe chạy, cùng việc quản lý ngân sách mở ảnh.