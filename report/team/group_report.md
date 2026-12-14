# Báo cáo nhóm · Day 27 — Fusion Audit

## 1. Thông tin nhóm

- Tên nhóm: 03181
- Level: L2
- Số thành viên: 2
- Nhánh thực hiện: A
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md).

## 2. Tóm tắt ngưỡng và kết quả kiểm định

Nhóm thực hiện kiểm định 4 sequence thực hành với tổng cộng 41 track. Các ngưỡng được lựa chọn dựa trên phân bố vận tốc, kích thước cuboid, góc yaw và độ lệch hình chiếu.

| Tham số | Ngưỡng |
| --- | ---: |
| Calibration | 0.5° |
| Calibration min frames | 3 |
| Moving residual | 6 px |
| Moving speed | 1 m/s |
| Size CV | 0.05 |
| Yaw jump | 120° |
| Max car speed | 50 m/s |
| No support frames | 3 |
| Min points | 10 |

Ngưỡng được khóa tại tag `lock-d27` và giữ nguyên khi chạy Holdout.

### Kết quả kiểm định Practice

| Sequence | Cờ phát hiện | Cờ đánh dấu đúng | Lỗi chính |
| --- | ---: | ---: | --- |
| 01 | 2 | 2 | Calibration, Size Drift |
| 02 | 0 | 0 | Nghi vấn Cuboid Overlap khi kiểm tra mẫu |
| 03 | 4 | 4 | Synchronization, Yaw Flip, ID Swap |
| 04 | 2 | 2 | Size Implausible, Ghost Box |
| **Tổng** | **8** | **8** | **7 loại lỗi** |

- Precision theo kết quả trong file flags: 8/8 (100%).
- Nhật ký hiện có: 25/30 dòng, bao gồm các dòng Holdout dự thảo cần đối chiếu.
- Sequence 02 không có cờ tự động nhưng vẫn tồn tại nghi vấn cuboid chồng lấn, chưa đủ bằng chứng kết luận lỗi.
- Cờ Synchronization đã được đánh dấu đúng nhưng còn thiếu nhật ký và số liệu residual riêng cho xe đỗ và xe chạy.
- Hai track trong nhật ký Practice vượt giới hạn 3 lượt/track; cần ghi nhận trung thực hạn chế này.

Chi tiết: [thresholds.yaml](../../ket-qua/thresholds.yaml), [check_report.md](../../ket-qua/check_report.md) và [audit_log.csv](../../ket-qua/audit_log.csv).

## 3. Kết quả sequence kiểm tra (Sequence 05)

Nhóm chạy bộ QC một lần trên Sequence 05 sau khi tạo tag `lock-d27`, không thay đổi ngưỡng.

| Luật | Camera / Track | Frame | Giá trị | Kết quả |
| --- | --- | --- | --- | --- |
| calib_step | cam01 | 12–19 | 0.75° | Đúng |
| implied_speed | Track 3 | 14–15 | 95 m/s | Đúng |
| implied_speed | Track 8 | 14–15 | 91 m/s | Đúng |

Qua kiểm tra CVAT, hình chiếu camera cam01 khớp tại frame 11 và bắt đầu lệch từ frame 12. Hai Track ID 3 và 8 chuyển sang vật thể khác tại frame 15.

- Tổng số cờ: 3.
- Số cờ đúng: 3.
- Số cờ sai: 0.
- Precision Holdout: 3/3 (100%).
- Tổng số cờ Practice và Holdout: 11.

Kết quả cho thấy bộ ngưỡng đã khóa phát hiện được các bất thường Calibration và ID Swap trên sequence mới mà không cần điều chỉnh lại.

Chi tiết: [flags_holdout.csv](../../ket-qua/flags_holdout.csv).

## 4. Quyết định bàn giao và điều kiện

| Sequence | Đơn vị cần xử lý | Nguyên nhân | Quyết định | Điều kiện |
| --- | --- | --- | --- | --- |
| 01 | cam03, frame 8–19 | SNS | Rework | Hiệu chuẩn lại camera; độ lệch không vượt 0.5°. |
| 01 | Track 3, frame 10–19 | LBL | Rework | Hiệu chỉnh kích thước cuboid, loại bỏ mức tăng bất thường 25%. |
| 02 | Cuboid nghi vấn chồng lấn | Chưa xác định | Hold | Xác minh Track ID và mức giao nhau thực tế. |
| 03 | cam05, frame 0–9 | SNS/PRC | Hold | Kiểm tra đồng bộ thời gian và bổ sung bằng chứng residual xe đỗ/xe chạy. |
| 03 | Track 2, frame 6–9 | LBL | Rework | Sửa hướng cuboid bị lật 180°. |
| 03 | Track 4 và 6, frame 11–12 | LBL | Rework | Khôi phục tính liên tục của Track ID, loại bỏ bước nhảy 84 m/s. |
| 04 | Track 5, frame 0–19 | LBL | Rework | Hiệu chỉnh chiều dài cuboid 9.50 m theo vật thể thật. |
| 04 | Track 90, frame 4–11 | LBL | Rework | Xác minh và loại bỏ hộp ma không có vật thể hỗ trợ. |
| 05 | cam01, frame 12–19 | SNS | Rework | Hiệu chuẩn lại camera, xử lý độ lệch 0.75°. |
| 05 | Track 3 và 8, frame 14–15 | LBL | Rework | Khôi phục đúng Track ID và kiểm tra tính liên tục của quỹ đạo. |

**Quyết định chung: REWORK có điều kiện.** Các lỗi đã xác nhận cần được xử lý theo phạm vi nhỏ nhất. Những trường hợp chưa đủ bằng chứng tiếp tục giữ ở trạng thái Hold, không loại bỏ toàn bộ sequence.

Chi tiết: [qc6.csv](../../ket-qua/qc6.csv) và [decision.md](../../ket-qua/decision.md).

## 5. Tổng hợp đóng góp và phần nâng cao

| Thành viên | Đóng góp |
| --- | --- |
| Trần Đức Hòa (P1) | Chuẩn bị dữ liệu, nâng cấp CVAT, phân tích Track Health, lựa chọn threshold, chạy QC, xác minh Sequence 01–02 và 05, khóa ngưỡng, chạy Holdout và tích hợp kết quả. |
| Vũ Thị Thu Huyền (P2) | Xác minh Sequence 03–04, ghi nhật ký, nhận diện lỗi cuboid và Track ID, phối hợp phân tích nguyên nhân và tổng hợp quyết định QC. |

Nhóm thực hiện nhánh A, không triển khai phần nâng cao hoặc tính năng CVAT cộng điểm.

### Kết luận

Nhóm đã xây dựng quy trình kiểm định Camera–LiDAR từ phân tích Track Health, lựa chọn ngưỡng, QC tự động, xác minh thủ công đến Holdout Validation và quyết định bàn giao.

Bộ QC phát hiện tổng cộng 11 cờ trên 5 sequence. Các hạn chế còn lại gồm kiểm tra cuboid chồng lấn, bằng chứng định lượng Synchronization và quản lý ngân sách mở ảnh.

Hướng cải thiện tiếp theo là bổ sung luật kiểm tra Cuboid Overlap, Duplicate Annotation và hoàn thiện nhật ký kiểm định để nâng cao khả năng truy xuất bằng chứng.