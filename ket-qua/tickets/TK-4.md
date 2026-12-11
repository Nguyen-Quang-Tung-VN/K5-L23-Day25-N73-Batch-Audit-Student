# TK-4 · Độ cao cả lô lo6

- **Mã:** TK-4
- **Batch:** lo6
- **Mức:** nang
- **Trạng thái:** mở
- **Kiểu:** L-Z
- **Hiện tượng:** Đáy box median Car/Cyclist/Pedestrian là -1,230/-0,890/-0,852 m, cao hơn tham chiếu.
- **Bằng chứng:** `batch_report.json`, `batch_rule_base`; `audit_log.csv` dòng 35–41.
- **Ví dụ:** `s01f43`, box p1–p7.
- **Tác động:** 192 box bay cao; sai độ cao và va chạm mặt đất.
- **Đề nghị:** Kiểm lại calibration hoặc phép đổi trục z của model.
- **Đã làm:** Đã `dz=-0,6` trong `lo6_fixed.json`; đáy sau sửa -1,830/-1,490/-1,452 m.
