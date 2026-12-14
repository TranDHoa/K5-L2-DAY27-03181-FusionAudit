# Bảng đúng/sai của bộ kiểm tra · Day 27

Nhóm: 03181 · P1: Trần Đức Hòa · P2: Huyền

## 1. Kết quả xác minh cờ

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 | cam03: frame 7 khớp, frame 8 bắt đầu lệch; QC ghi 1.10° > 0.5°. |
| moving_only | 03 | 1 | 0 | 0 | 0 | N/A | cam05, frame 0–9; QC ghi chênh lệch moving-static 9.7 px; chờ P2. |
| size_plausible | 04 | 1 | 0 | 0 | 0 | N/A | Track 5, dài 9.50 m; chờ P2. |
| size_drift | 01 | 1 | 1 | 1 | 0 | 1/1 | Track 3: frame 9 bình thường, frame 10 to bất thường; QC ghi tăng 25%. |
| yaw_flip | 03 | 1 | 0 | 0 | 0 | N/A | Track 2, frame 6–9; yaw jump tối đa 180° theo Track Health; chờ P2. |
| implied_speed | 03 | 2 | 0 | 0 | 0 | N/A | Track 4 và 6, frame 11–12; QC ghi 84 m/s; nghi vấn ID Swap, chờ P2. |
| no_support | 04 | 1 | 0 | 0 | 0 | N/A | Track 90, frame 4–11; QC ghi dưới 10 điểm LiDAR; chờ P2. |
| **Tổng** | **01–04** | **8** | **2** | **2** | **0** | **2/2** | **Kết quả tạm thời: đã xác minh 2/8 cờ.** |

Precision tạm thời: 2/2 = 100% trên các cờ P1 đã xác minh. Chưa phải precision cuối cùng của nhóm. Cần cập nhật hai cột checked/correct trong flags_01.csv tương ứng với kết quả này.

## 2. Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó

- Sequence 02: QC tự động báo 0 cờ. Tại frame 10, P1 quan sát hình chiếu camera đúng vị trí nhưng phát hiện nghi vấn hai cuboid chồng nhau trong LiDAR.
- Chưa đủ bằng chứng kết luận sequence sạch hoàn toàn hoặc có lỗi overlap/duplicate. Cần xác định hai Track ID và kiểm tra giao nhau thực tế.
- Giữ nguyên ngưỡng hiện tại, chưa điều chỉnh vì Sequence 02. Bộ luật đang bật chưa có kiểm tra overlap/duplicate chuyên biệt.

## 3. Phân biệt đồng bộ và calibration

- Calibration: Sequence 01, cam03, frame 7–8. P1 quan sát hình chiếu khớp tại frame 7 và bắt đầu lệch tại frame 8. QC ghi độ lệch 1.10°, vượt ngưỡng 0.5°.
- Synchronization: Sequence 03, cam05, frame 0–9. QC ghi chênh lệch moving-static 9.7 px; chưa xác minh bằng quan sát của P2.
- Xe đỗ: Track ID và residual (px) — chưa có số liệu.
- Xe chạy: Track ID và residual (px) — chưa có số liệu.
- Cần đối chiếu residual của hai nhóm trên từng camera. Calibration thường ảnh hưởng cả xe đỗ và xe chạy; lệch đồng bộ thường ảnh hưởng rõ hơn đến xe chạy. Chưa kết luận nguyên nhân gốc chỉ từ cờ tự động.

## 4. Nhánh C: Recall

Chưa tính recall: nhóm đang thực hiện nhánh A và chưa có đủ danh sách lỗi thực tế đã xác minh độc lập.

## 5. Phần còn thiếu

Bổ sung Track ID và camera thực tế còn trống trong audit_log.csv, ghi đủ từng lượt mở ảnh đã thực hiện, cập nhật sáu cờ của P2 và số đo residual trước khi khóa lock-d27.
