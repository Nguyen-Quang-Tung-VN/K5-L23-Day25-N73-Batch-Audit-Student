# TK-3 · Car co nhỏ lo4

- **Mã:** TK-3
- **Batch:** lo4
- **Mức:** nang
- **Trạng thái:** mở
- **Kiểu:** L-SIZE
- **Hiện tượng:** Median Car lo4 là 3,540 × 1,486 × 1,274 m, lệch 13,2%/14,4%/14,8% so với các lô khác.
- **Bằng chứng:** `batch_report.json`, `batch_rule_size`; `audit_log.csv` dòng 22–27.
- **Ví dụ:** `s02f06`, box p1–p6.
- **Tác động:** 135 box Car bị co kích thước; sai kích thước và IoU.
- **Đề nghị:** Kiểm lại hệ số co kích thước ở model hoặc quy trình tạo pre-label.
- **Đã làm:** Đã scale 1,25 cả ba chiều trong `lo4_fixed.json`; median sau sửa 4,425 × 1,858 × 1,593 m.
