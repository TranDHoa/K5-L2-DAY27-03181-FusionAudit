# Báo cáo cá nhân — Vũ Thị Thu Huyền

## 1. Thông tin thành viên

- Họ tên: Vũ Thị Thu Huyền
- MSSV: 2A202603115
- Email: 26ai.huyenvtt@vinuni.edu.vn
- Bí danh: P2
- Vai trò: Trưởng nhật ký kiêm trưởng QC.
- Nhóm: 03181 — L2 — Nhánh A.

## 2. Phần việc phụ trách và đóng góp cụ thể

- Thực hiện kiểm định Sequence 03 và Sequence 04 trên CVAT.
- Kiểm tra các bất thường về hướng, kích thước, Track ID và điểm LiDAR hỗ trợ cuboid.
- Ghi nhật ký kiểm định và cập nhật trạng thái xác minh trong các file flags.
- Phối hợp phân tích nguyên nhân gốc và đề xuất quyết định bàn giao.

**Ngưỡng đã tham gia kiểm chứng và con số làm căn cứ:**

- `yaw_jump_deg = 120`: Track 2 của Sequence 03 có bước nhảy yaw 180°.
- `v_max_car_ms = 50`: Track 4 và Track 6 của Sequence 03 có vận tốc bất thường 84 m/s.
- `car_size_range.l = [3.0, 6.0]`: Track 5 của Sequence 04 có chiều dài 9.50 m.
- `min_points = 10`: Track 90 của Sequence 04 thiếu điểm LiDAR hỗ trợ.
- `no_support_frames = 3`: Track 90 xuất hiện bất thường trong khoảng frame 4–11.

**Một cờ đã xem trên CVAT:**

- Sequence 04, Track 90, frame 4 và frame 8, camera cam01 và cam05.
- Cuboid không có điểm LiDAR bên trong và không quan sát thấy vật thể tương ứng trên camera.
- Kết luận: cờ `no_support` đúng, phù hợp với lỗi Ghost Box.
- Mã nguyên nhân đề xuất: LBL; có thể là MDL nếu xác định hộp đến từ mô hình tiền gán nhãn.

**Một lần thay đổi nhận định khi thấy số liệu mới:**

Khi kiểm tra Track 4 và Track 6 của Sequence 03, tại frame 11 chưa đủ bằng chứng đối chiếu vật thể trên camera. Sau khi kiểm tra frame 12, quan sát cho thấy Track ID có dấu hiệu chuyển sang vật thể khác. Kết hợp với vận tốc bất thường 84 m/s, nhận định được thu hẹp về lỗi ID Swap thay vì chỉ là sai vị trí cuboid.

**Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:**

Calibration ảnh hưởng đến hình chiếu của cả xe đỗ và xe chạy. Đồng bộ thời gian thường tạo độ lệch lớn hơn đối với xe đang di chuyển.

Sequence 03, cam05, frame 0–9 có chênh lệch moving-static 9.7 px theo QC tự động, phù hợp với dấu hiệu lỗi đồng bộ. Tuy nhiên, nhật ký đối chiếu trực quan và số đo riêng từng nhóm xe vẫn cần bổ sung.

## 3. Bằng chứng

- `flags_03.csv`: 4 cờ được đánh dấu xác nhận.
- `flags_04.csv`: 2 cờ được đánh dấu xác nhận.
- `audit_log.csv`: 16 dòng kiểm tra của P2.
- `check_report.md`: phối hợp tổng hợp kết quả kiểm định.
- `qc6.csv`, `decision.md`: phối hợp phân tích nguyên nhân và đề xuất quyết định QC.

Các lỗi chính đã kiểm tra:

| Sequence | Lỗi | Bằng chứng |
| --- | --- | --- |
| 03 | Synchronization | Chênh lệch moving-static 9.7 px theo QC |
| 03 | Yaw Flip | Track 2, góc yaw nhảy 180° |
| 03 | ID Swap | Track 4 và 6, vận tốc 84 m/s |
| 04 | Size Implausible | Track 5, chiều dài 9.50 m |
| 04 | Ghost Box | Track 90, thiếu điểm LiDAR và vật thể hỗ trợ |

Hạn chế: nhật ký của Track 2 và Track 90 có 4 dòng mỗi track, vượt giới hạn 3 lượt/track nếu tất cả đều là lượt mở ảnh riêng biệt. Cần đối chiếu số lượt thực tế và cải thiện kế hoạch lấy mẫu kiểm định.

## 4. Exit ticket

### Câu 1. Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?

Nhiều khả năng là lỗi đồng bộ thời gian giữa camera và LiDAR. Sự chênh lệch thời gian làm vật thể chuyển động thay đổi vị trí, trong khi xe đỗ gần như giữ nguyên.

Mã nguyên nhân: SNS hoặc PRC, tùy lỗi thuộc hệ thống cảm biến hay quy trình xử lý timestamp.

### Câu 2. Vì sao phải khóa ngưỡng trước khi chạy Sequence 05?

Khóa ngưỡng giúp ngăn việc tối ưu bộ QC theo dữ liệu kiểm tra. Sequence 05 phải được sử dụng như tập Holdout độc lập để đánh giá hiệu quả thực tế của các ngưỡng đã lựa chọn trên Sequence 01–04.

### Câu 3. Cờ implied_speed báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.

Hai nguyên nhân có thể:

- Gán nhầm Track ID giữa hai vật thể.
- Cuboid bị đặt sai vị trí tại một frame, tạo ra bước nhảy tọa độ lớn.

Chọn camera nhìn rõ vật thể tại frame có vận tốc bất thường. Đối chiếu vị trí cuboid, hình dạng xe và thông tin track ở frame liền trước đã có để xác định ID có chuyển sang xe khác hay chỉ sai vị trí nhãn.

Nếu chưa đủ bằng chứng thì ghi nhận nghi vấn và chọn Hold.