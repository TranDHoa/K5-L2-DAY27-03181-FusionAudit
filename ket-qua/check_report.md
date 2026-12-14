# Bảng đúng/sai của bộ kiểm tra · Day 27

Nhóm: 03181 · P1: Trần Đức Hòa · P2: Vũ Thị Thu Huyền · Nhánh A

## 1. Kết quả xác minh cờ practice (sequence 01–04)

Số liệu trong bảng lấy từ các cột checked/correct của các file flags đã ghi nhận. Cờ moving_only được đánh dấu yes/yes nhưng chưa có nhật ký cam05 tương ứng; cần đối chiếu trước khi coi là đã có đủ bằng chứng.

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 | cam03: frame 7 khớp, frame 8 bắt đầu lệch; 1.10° > 0.5°. |
| moving_only | 03 | 1 | 1 | 1 | 0 | 1/1 | Theo flags; cam05 frame 0–9, moving-static 9.7 px > 6 px. Thiếu nhật ký đối chiếu. |
| size_plausible | 04 | 1 | 1 | 1 | 0 | 1/1 | Track 5, frame 0–19, 9.50 × 1.77 × 1.50 m; P2 thấy khung quá dài tại frame 10. |
| size_drift | 01 | 1 | 1 | 1 | 0 | 1/1 | Track 3, frame 9 bình thường, frame 10 to bất thường; tăng 25% so với mốc. |
| yaw_flip | 03 | 1 | 1 | 1 | 0 | 1/1 | Track 2, frame 6–9; yaw jump 180°; P2 quan sát đảo hướng tại frame 6. |
| implied_speed | 03 | 2 | 2 | 2 | 0 | 2/2 | Track 4 và 6, frame 11–12, 84 m/s mỗi track; P2 ghi nhận dấu hiệu đổi ID, một số góc nhìn thiếu vật thể đối chiếu. |
| no_support | 04 | 1 | 1 | 1 | 0 | 1/1 | Track 90, frame 4–11, dưới 10 điểm LiDAR; P2 quan sát frame 4 và 8 không có vật thể/điểm hỗ trợ. |
| **Tổng** | **01–04** | **8** | **8** | **8** | **0** | **8/8** | Theo trạng thái CSV; bằng chứng moving_only chưa đầy đủ. |

Precision ghi nhận theo flags: 8/8 (100%). Đây không phải chứng nhận toàn bộ dữ liệu sạch, cũng không phải recall. Cờ moving_only chưa đủ nhật ký và cần rà soát kết luận yes/yes nếu không có bằng chứng bổ sung.

## 2. Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó

- Sequence 02: 0 cờ tự động. P1 kiểm tra frame 10, cam03: hình chiếu đúng, có nghi vấn cuboid chồng nhau trong LiDAR. Chưa xác nhận giao nhau thực tế hoặc trùng nhãn.
- Giữ nguyên threshold practice: không có lần điều chỉnh nào vì sequence 02 được ghi nhận. Bộ luật hiện tại chưa có kiểm tra overlap/duplicate riêng.
- 41 track practice: 25 track tốc độ 0–0.75 m/s, 16 track tốc độ 6.77–13.36 m/s, ngưỡng moving_speed_ms = 1.0. Size CV 38/41 bằng 0, hai track 0.0208 và 0.021, một track 0.1111; giữ size_cv = 0.05. 40/41 track yaw jump = 0°, một track 180°; giữ yaw_jump_deg = 120. Giữ calib_deg = 0.5 theo tiêu chí lô.

## 3. Phân biệt đồng bộ và calibration

| Sequence / camera | Khoảng frame | Bằng chứng tự động | Bằng chứng quan sát | Nguyên nhân |
| --- | --- | --- | --- | --- |
| 01 / cam03 | 8–19 | calib_step 1.10° | Frame 7 khớp; frame 8 bắt đầu lệch | SNS |
| 03 / cam05 | 0–9 | moving-static 9.7 px | Chưa có nhật ký cam05 cho hai nhóm xe | Nghi SNS/PRC |
| 05 / cam01 | 12–19 | calib_step 0.75° | Frame 11 khớp; frame 12 bắt đầu lệch | SNS |

Calibration: hình chiếu có thể lệch hệ thống với cả xe đỗ và xe chạy. Sync: độ lệch tăng theo chuyển động. Cần bổ sung ID và residual (px) riêng của xe đỗ và xe chạy theo cùng camera, cùng khoảng frame từ dữ liệu local. Không quy đổi độ lệch góc thành số residual đo thực tế và không xem 9.7 px là residual của riêng một xe.

## 4. Holdout Validation (sequence 05)

- Tag lock-d27: `d512c6af3316b1aa7f06a517f36ef17820a7e540`. Lệnh git diff lock-d27 -- ket-qua/thresholds.yaml không báo khác biệt trước khi chạy.
- Đã chạy QC một lần với ngưỡng khóa; Task 59, 20 frame, 3 camera, 10 track.

| Luật | Cờ báo | Đã xem | Đúng | Sai | Precision | Bằng chứng |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 1 | 1 | 1 | 0 | 1/1 | cam01 frame 12–19, 0.75° > 0.5°; frame 11 khớp, 12 lệch. |
| implied_speed | 2 | 2 | 2 | 0 | 2/2 | Track 3: 95 m/s; Track 8: 91 m/s; frame 14–15; P1 thấy cả hai track chuyển sang xe khác ở frame 15. |
| **Tổng** | **3** | **3** | **3** | **0** | **3/3** | Theo flags và nhận xét P1. |

Tổng practice + holdout: 11 cờ, 11 cờ đánh dấu đúng, 0 cờ đánh dấu sai (11/11 theo CSV). Cờ sync practice vẫn cần hoàn thiện bằng chứng. Không chạy lại holdout, không sửa ngưỡng hoặc di chuyển tag.

## 5. Nhánh C: Recall

Không tính recall vì nhóm làm nhánh A, chưa có ground truth hoặc danh sách đầy đủ lỗi được xác minh độc lập. Nghi vấn overlap ở sequence 02 không được tính là false negative cho đến khi xác minh.

## 6. Nhật ký và giới hạn

- 21 dòng practice được giữ nguyên; bổ sung dự thảo 4 dòng holdout (mỗi frame một dòng, frame 14/15 ghi cả hai track trong finding). Cần xác nhận đây đúng là số lượt mở ảnh thực tế; nếu mở riêng camera khác thì ghi đúng thực tế.
- Nhật ký dự thảo: 25 dòng, không đồng nghĩa đã xác minh đúng 25 lượt mở ảnh. Track 2 sequence 03 và Track 90 sequence 04 đang có 4 dòng/track, vượt mốc 3 theo cách đếm của labkit. Sequence 03 có 10 dòng. Đối chiếu lượt mở thực tế; chỉ sửa dòng ghi trùng nếu thực sự trùng, không xóa lượt đã mở.
- Cần bổ sung ID/camera còn trống ở nhật ký P1, nhật ký sync cam05 nếu đã thực sự mở, và số px riêng hai nhóm xe. Nếu vượt ngân sách, báo cáo trung thực. Nhóm hai người cần Coach chấp thuận ngoại lệ so với yêu cầu 4–5 người.
- Hồ sơ này là bản cập nhật sau tag; giữ nguyên snapshot đã khóa, không thay lịch sử tag.
