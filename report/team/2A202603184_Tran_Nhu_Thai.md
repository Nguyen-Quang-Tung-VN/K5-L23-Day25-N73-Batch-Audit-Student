# Báo cáo cá nhân · Trần Như Thái

- MSSV: 2A202603184
- Vai: P3
- Phần việc: 3D Quality Check & Error Diagnosis

## Tóm tắt

Mình phụ trách mở box CVAT, ghi 40 lượt vào `audit_log.csv`, đối chiếu camera/3D và viết phiếu lỗi.

## Exit ticket

1. Lỗi một box là lỗi lẻ, còn lỗi cả lô lặp theo một mã `L-*`; ví dụ lo1 `L-XY`, median XY 0,263/0,321/0,324 m trên 3 class.
2. Sau sửa, mình giữ phép sửa khi số liệu cải thiện trên box khác; lo1 dx=-0,3, dy=0,3 làm `L-XY` biến mất.
3. Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn Hold và ghi `qc_shortfall` trong `diagnosis.json`.
