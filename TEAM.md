# Team · Day 27 — Fusion Audit

## 1. Thông tin nhóm

- Tên nhóm: 03181
- Lớp / Level: L2
- Số thành viên: 2
- Nhánh thực hiện: A — Kiểm định bằng bộ QC có sẵn và lựa chọn ngưỡng dựa trên dữ liệu.
- Repository: https://github.com/TranDHoa/K5-L2-DAY27-03181-FusionAudit.git

## 2. Thành viên và phân công

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| ---: | --- | --- | --- | --- | --- |
| 1 | Trần Đức Hòa | 2A202603181 | hoa06090204@gmail.com | P1 | Trưởng guideline kiêm Technical Lead: chuẩn bị dữ liệu, phân tích Track Health, lựa chọn ngưỡng, chạy QC tự động, xác minh Sequence 01–02 và 05, khóa ngưỡng, tích hợp kết quả. |
| 2 | Vũ Thị Thu Huyền | 2A202603115 | 26ai.huyenvtt@vinuni.edu.vn | P2 | Trưởng nhật ký kiêm QC Lead: xác minh Sequence 03–04, quản lý nhật ký, phân tích nguyên nhân lỗi, tổng hợp QC6 và quyết định bàn giao. |

## 3. Phân chia dữ liệu

| Sequence | Phụ trách | Nội dung kiểm định |
| --- | --- | --- |
| 01 | P1 | Calibration và Size Drift |
| 02 | P1 | Kiểm tra âm tính, nghi vấn Cuboid Overlap |
| 03 | P2 | Synchronization, Yaw Flip và ID Swap |
| 04 | P2 | Size Implausible và Ghost Box |
| 05 — Holdout | P1 | Calibration và ID Swap |

Hai thành viên thực hiện kiểm định trên các máy CVAT riêng, phối hợp thông qua repository chung. Nhật ký được tổng hợp vào `ket-qua/audit_log.csv`.

Ngân sách kiểm định: tối đa 30 lượt mở ảnh toàn nhóm, 10 lượt mỗi sequence và 3 lượt mỗi track.

## 4. Ghi nhận T1 · Ba nhân chứng

Sequence 01, frame 0, camera cam03:
- Xe đỗ: Track 2, vận tốc trung vị 0.57 m/s, độ lệch hình chiếu 1.07 px.
- Xe chạy: Track 7, vận tốc trung vị 13.05 m/s, độ lệch hình chiếu 2.95 px.
- Nhân chứng đang bất đồng: Chưa phát hiện bất đồng đáng kể giữa hình chiếu cuboid và detection 2D tại frame 0. Cần đối chiếu LiDAR trực quan để xác nhận đầy đủ ba nguồn.
Qua quá trình kiểm định tiếp theo, nhóm phát hiện:
- Camera cam03 bắt đầu lệch hình chiếu từ frame 8; QC ghi nhận độ lệch 1.10°, vượt ngưỡng 0.5°. Nguyên nhân: SNS.
- Cuboid Track 3 tăng kích thước bất thường từ frame 10; QC ghi nhận mức tăng 25%. Nguyên nhân: LBL.
Nhóm đối chiếu ba nguồn bằng chứng gồm ảnh camera, point cloud LiDAR và cuboid 3D để xác định họ lỗi và nguyên nhân gốc.

## 5. Quy trình thực hiện

1. Chuẩn bị dữ liệu và tạo task CVAT.
2. Phân tích Track Health và lựa chọn threshold.
3. Chạy QC tự động trên Sequence 01–04.
4. Xác minh cờ lỗi và ghi nhật ký.
5. Khóa threshold bằng tag `lock-d27`.
6. Chạy Holdout Validation trên Sequence 05.
7. Phân tích nguyên nhân gốc, hoàn thiện QC6 và quyết định bàn giao.

## 6. Kết quả tổng quan

| Chỉ số | Kết quả |
| --- | ---: |
| Sequence thực hành | 4 |
| Sequence Holdout | 1 |
| Track trong tập thực hành | 41 |
| Cờ QC Practice | 8 |
| Cờ QC Holdout | 3 |
| Tổng số cờ | 11 |
| Precision Practice theo flags | 8/8 |
| Precision Holdout | 3/3 |

Kết quả Precision được tính trên các cờ đã đánh dấu xác nhận. Nhật ký và bằng chứng định lượng cần được đối chiếu đầy đủ, đặc biệt đối với lỗi Synchronization.

## 7. Báo cáo cá nhân

- `report/team/2A202603181_TranDucHoa.md`
- `report/team/2A202603115_VuThiThuHuyen.md`

Báo cáo tổng hợp nhóm:

- `report/team/group_report.md`