# TK-2 · Cyclist ngược hướng lo3

- **Mã:** TK-2
- **Batch:** lo3
- **Mức:** chinh
- **Trạng thái:** mở
- **Kiểu:** L-YAW
- **Hiện tượng:** 7/17 Cyclist gần Car trong 8 m có lệch yaw >135°, tỷ lệ 41,2%.
- **Bằng chứng:** `batch_report.json`, `batch_rule_yaw`; `audit_log.csv` dòng 16–21.
- **Ví dụ:** `s01f33`, box p6; `s03f14`, p17; `s03f45`, p3.
- **Tác động:** 7 box Cyclist bị ngược hướng; ảnh hưởng hướng xe và tracking.
- **Đề nghị:** Kiểm lại quy tắc yaw của model đối với Cyclist.
- **Đã làm:** Đã quay 7 box bằng `dyaw=pi` trong `lo3_fixed.json`; tỷ lệ sau sửa là 0/17.
