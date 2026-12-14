# Báo cáo cá nhân — Trần Đức Hòa

## 1. Thông tin thành viên

- Họ tên: Trần Đức Hòa
- MSSV: 2A202603181
- Email: hoa06090204@gmail.com
- Bí danh: P1
- Vai trò: Trưởng guideline kiêm người chạy lệnh.
- Nhóm: 03181 — L2 — Nhánh A.

## 2. Phần việc phụ trách và đóng góp cụ thể

- Chuẩn bị dữ liệu, nâng cấp CVAT và tạo task kiểm định Camera–LiDAR.
- Phân tích Track Health của 41 track, lựa chọn threshold và chạy QC tự động trên Sequence 01–04.
- Kiểm định Sequence 01–02, khóa ngưỡng bằng tag `lock-d27` và thực hiện Holdout trên Sequence 05.
- Tổng hợp kết quả và quản lý repository GitHub.

**Ngưỡng đã đề xuất và con số làm căn cứ:**

- `moving_speed_ms = 1.0`: 25 track có vận tốc trung vị từ 0–0.75 m/s và 16 track từ 6.77–13.36 m/s.
- `size_cv = 0.05`: 38/41 track có CV bằng 0; Track 3 của Sequence 01 có CV bằng 0.1111.
- `yaw_jump_deg = 120`: 40/41 track không có bước nhảy yaw; Track 2 của Sequence 03 có bước nhảy 180°.
- Giữ nguyên ngưỡng calibration 0.5° theo tiêu chí đề bài.

**Một cờ đã xem trên CVAT:**

- Sequence 01, cam03, frame 7–8.
- Frame 7 có hình chiếu khớp với vật thể, frame 8 bắt đầu lệch.
- QC ghi nhận độ lệch 1.10°, vượt ngưỡng 0.5°.
- Kết luận: cờ `calib_step` đúng, nguyên nhân SNS.

**Một lần đổi ý khi thấy số liệu mới:**

Ban đầu Sequence 02 được xem là ứng viên dữ liệu sạch vì không có cờ tự động. Tuy nhiên, khi kiểm tra frame 10, tôi phát hiện nghi vấn hai cuboid chồng lấn trong LiDAR. Vì chưa đủ bằng chứng xác minh giao nhau thực tế, tôi chuyển sang đề xuất Hold đối với phạm vi nghi vấn thay vì Release toàn bộ sequence.

**Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:**

Calibration thường làm lệch hình chiếu của cả xe đỗ và xe chạy. Lỗi đồng bộ thời gian thường làm xe chạy lệch rõ hơn xe đỗ. Cần đối chiếu độ lệch pixel trên cùng camera và cùng khoảng frame.

## 3. Bằng chứng

- `track_health_01.csv` đến `track_health_04.csv`: phân tích 41 track.
- `thresholds.yaml`: lựa chọn và giải thích các ngưỡng.
- `flags_01.csv`, `flags_02.csv`: kiểm định dữ liệu thực hành.
- `flags_holdout.csv`: xác minh 3/3 cờ trên Sequence 05.
- `audit_log.csv`: các lượt kiểm tra của P1.
- `check_report.md`: tổng hợp kết quả kiểm định.
- `qc6.csv`, `decision.md`: phối hợp tổng hợp quyết định bàn giao.
- Tag `lock-d27`: khóa ngưỡng trước Holdout.

Kết quả Holdout: phát hiện đúng 3/3 cờ, gồm Calibration 0.75° và hai bất thường vận tốc 95 m/s, 91 m/s liên quan đến ID Swap.

## 4. Exit ticket

### Câu 1. Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?

Nhiều khả năng là lỗi đồng bộ thời gian giữa camera và LiDAR. Xe đỗ không thay đổi vị trí đáng kể, trong khi xe chạy đã di chuyển giữa hai thời điểm thu dữ liệu.

Mã nguyên nhân: SNS hoặc PRC. Cần kiểm tra timestamp và quy trình đồng bộ để xác định nguyên nhân chính xác.

### Câu 2. Vì sao phải khóa ngưỡng trước khi chạy Sequence 05?

Để bảo đảm Sequence 05 là tập kiểm tra độc lập, tránh điều chỉnh ngưỡng dựa trên kết quả kiểm tra và gây rò rỉ thông tin đánh giá. Việc khóa ngưỡng giúp đo khả năng tổng quát hóa và bảo đảm khả năng tái lập kết quả.

### Câu 3. Cờ implied_speed báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.

Hai nguyên nhân có thể:

- ID Swap: Track ID bị chuyển sang một chiếc xe khác.
- Sai vị trí cuboid: nhãn bị dịch chuyển bất thường dù vẫn thuộc cùng vật thể.

Mở ảnh tại frame xảy ra bước nhảy, đối chiếu cuboid với vật thể thật và thông tin track ở frame trước đã có. Nếu ID chuyển sang xe khác thì nghi ID Swap; nếu vẫn là cùng xe nhưng cuboid đặt sai vị trí thì nghi lỗi gán nhãn hình học.

Nếu một lượt mở ảnh không đủ bằng chứng, giữ trạng thái Hold.