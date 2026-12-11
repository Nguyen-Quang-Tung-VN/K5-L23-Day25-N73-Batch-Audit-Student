# TK-1 · Lệch vị trí cả lô lo1

- **Mã:** TK-1
- **Batch:** lo1
- **Mức:** chinh
- **Trạng thái:** mở
- **Kiểu:** L-XY
- **Hiện tượng:** Tâm box lệch điểm LiDAR 0,263 m ở Car, 0,321 m ở Cyclist và 0,324 m ở Pedestrian.
- **Bằng chứng:** `batch_report.json`, `batch_rule_xy`; `audit_log.csv` dòng 2–8 mở 7 box.
- **Ví dụ:** `s01f29`, box p1–p7.
- **Tác động:** 220 box trong lo1 có cùng phép dịch; nếu Release không sửa, tâm box lệch mặt bằng.
- **Đề nghị:** Kiểm lại phép dịch đầu vào của model hoặc quy trình tạo pre-label.
- **Đã làm:** Đã sửa `dx=-0,3`, `dy=0,3` trong `lo1_fixed.json`; `batch_report_sau_sua.json` không còn `L-XY`.
