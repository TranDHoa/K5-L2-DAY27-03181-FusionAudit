# Quyết định bàn giao · Day 27

Nhóm 03181 — Nhánh A. Phạm vi: sequence 01–05. Kết luận: chưa Release toàn bộ lô; xử lý lại các lỗi đã xác nhận theo đơn vị nhỏ nhất và Hold các phần chưa đủ bằng chứng.

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| 01 | cam03, frame 8–19 | Rework (SNS) | 1.10° > 0.5°; frame 7 khớp, frame 8 lệch | Hiệu chuẩn lại; độ lệch đạt ngưỡng và hình chiếu xe đỗ/chạy khớp. |
| 01 | Track 3, frame 10–19 | Rework (LBL) | Kích thước tăng 25%; size CV 0.1111 | Sửa kích thước cuboid khớp vật thể và kiểm tính nhất quán qua frame. |
| 02 | Cặp cuboid nghi chồng lấn, frame 10 | Hold | 0 cờ tự động; 1 nghi vấn quan sát | Xác định hai ID, kiểm giao nhau 3D và loại trừ trùng nhãn; chỉ Release khi đủ bằng chứng. |
| 03 | cam05, frame 0–9 | Hold (nghi PRC/SNS) | Chênh moving-static 9.7 px > 6 px | Bổ sung residual riêng xe đỗ/chạy, nhật ký cam05 và kiểm timestamp; nếu xác nhận sync, Rework đúng đoạn. |
| 03 | Track 2, frame 6–9 | Rework (LBL) | Yaw jump 180° > 120° | Sửa hướng cuboid; xác nhận hướng đầu xe và tính liên tục. |
| 03 | Track 4 và 6, frame 11–12 | Rework (LBL) | 84 m/s mỗi track > 50 m/s | Sửa tính liên tục ID/vị trí; đối chiếu lại hai vật thể vì một số camera không nhìn rõ xe. |
| 04 | Track 5, frame 0–19 | Rework (LBL) | 9.50 × 1.77 × 1.50 m; dài vượt 6 m | Kiểm lớp và sửa chiều dài cuboid khớp xe thực. |
| 04 | Track 90, frame 4–11 | Rework (LBL; MDL nếu có bằng chứng nguồn prelabel) | < 10 điểm LiDAR trong 8 frame; frame 4 và 8 quan sát không thấy vật thể | Xác minh lại vật thể; loại bỏ hộp ma nếu xác nhận; kiểm nguồn nhãn và chạy QC sau xử lý. |
| 05 | cam01, frame 12–19 | Rework (SNS) | 0.75° > 0.5°; frame 11 khớp, frame 12 lệch | Hiệu chuẩn đúng đoạn, đối chiếu hình chiếu xe đỗ/chạy. |
| 05 | Track 3 và 8, frame 14–15 | Rework (LBL) | 95 m/s và 91 m/s > 50 m/s; ID chuyển xe ở frame 15 | Sửa Track ID và vị trí tại đoạn lỗi; kiểm các frame lân cận để xác định phạm vi ảnh hưởng. |
| 01–05 | Các camera/phạm vi chưa có bằng chứng trực tiếp (xem qc6.csv) | Hold | 0 cờ theo camera không đồng nghĩa không có lỗi | Kiểm bổ sung trong ngân sách hợp lệ hoặc ở vòng audit kế tiếp; xác minh các sửa đổi nhãn 3D trước khi Release. |

## Quy ước phiếu QC6

- 15 dòng = 5 sequence × 3 camera. `flags_confirmed` là số cờ có bằng chứng nhật ký gắn với camera đó, không phải tổng cờ toàn sequence. Cờ nhãn 3D có thể xuất hiện ở nhiều camera; không cộng các dòng QC6 để tính precision. Các cờ Track 3 sequence 01 và Track 3/8 sequence 05 vẫn được ghi riêng trong bảng quyết định vì nhật ký chưa đủ camera cho toàn bộ đối chiếu. `flags_false=0` là chưa ghi nhận cờ sai, không chứng minh camera sạch.
- `sync_signature=chua_kiem`: chưa đủ số đo đối chiếu xe đỗ/chạy để kết luận riêng từng camera. Rework vẫn áp dụng khi có lỗi nhãn hoặc calibration đã được xác nhận. Với Hold chưa kiểm, không ép gán nguyên nhân; PRC ở cam05 sequence 03 chỉ là nghi vấn cần xác minh.
- Mã nguyên nhân: LBL (gán nhãn), MDL (mô hình prelabel), SNS (cảm biến/calibration), PRC (quy trình/đồng bộ).
- 8/8 cờ practice và 3/3 holdout được đánh dấu đúng trong CSV; cờ sync practice thiếu nhật ký. Không tính recall. Giữ nguyên tag lock-d27 và ngưỡng khóa; yêu cầu chạy QC sau sửa chữa là điều kiện bàn giao tương lai, không phải chạy lại đánh giá holdout đã khóa.
- Nhật ký còn ID/camera thiếu và có track vượt ngân sách; cần đối chiếu và ghi nhận trung thực. Chưa được coi là đủ điều kiện submit.
