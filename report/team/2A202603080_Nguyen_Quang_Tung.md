# Báo cáo cá nhân · Nguyễn Quang Tùng

- MSSV: 2A202603080
- Vai: P1
- Phần việc: Team Lead, Infra/Pipeline, Fix Lot & Final Submission

## Tóm tắt

Mình phụ trách script batch, sửa lo1/lo3/lo4/lo6, kiểm tra checkpoint và tổng hợp diagnosis. Mình dùng `batch_report.json` để đối chiếu lô trước/sau sửa.

## Exit ticket

1. Lỗi cả lô khác lỗi một box ở chỗ cùng một phép đổi lặp trên nhiều box. Ví dụ lo4: median Car là 3,540 × 1,486 × 1,274 m, lệch 13,2%/14,4%/14,8% so với các lô khác.
2. Sau sửa, mình giữ phép sửa khi chỉ số cải thiện và script không còn cảnh báo. lo3: tỷ lệ Cyclist ngược giảm từ 7/17 = 41,2% về 0/17.
3. Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn Hold và ghi `qc_shortfall` trong `diagnosis.json`.
