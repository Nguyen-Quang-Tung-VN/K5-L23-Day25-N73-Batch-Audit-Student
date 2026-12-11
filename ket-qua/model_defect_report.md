# Báo cáo lỗi model · Nhóm N73

## 1. Tóm tắt

Nhóm phát hiện 4 lô cần sửa: `lo1` lệch vị trí trên mặt bằng, `lo3` có Cyclist ngược hướng, `lo4` có Car co nhỏ và `lo6` bay cao. Sau sửa, `lo1` không còn cảnh báo `L-XY`, `lo3` không còn `L-YAW`, `lo4` không còn `L-SIZE`, `lo6` đạt đáy box gần tham chiếu. `lo2` và `lo5` không có cảnh báo hàng loạt.

## 2. Lỗi theo class × khoảng cách × batch

| Batch | Class | < 15 m | 15–30 m | 30–50 m | Nguồn số |
|---|---|---:|---:|---:|---|
| lo1 | Car/Cyclist/Pedestrian | 0.263/0.321/0.324 m | 0.263/0.321/0.324 m | 0.263/0.321/0.324 m | `batch_report.json`, `batch_rule_xy` |
| lo3 | Cyclist | 7/17 = 41,2% | 7/17 = 41,2% | 7/17 = 41,2% | `batch_report.json`, `batch_rule_yaw` |
| lo4 | Car | 3,540/1,486/1,274 m | 3,540/1,486/1,274 m | 3,540/1,486/1,274 m | `batch_report.json`, `batch_rule_size` |
| lo6 | Car/Cyclist/Pedestrian | -1,230/-0,890/-0,852 m | -1,230/-0,890/-0,852 m | -1,230/-0,890/-0,852 m | `batch_report.json`, `batch_rule_base` |

Nguồn số là median toàn lô; khoảng cách không được tách vì script chưa có bảng theo khoảng cách. Nhóm cần xem thêm theo khoảng cách trước khi chốt lỗi model.

## 3. Nguyên nhân gốc

| Batch | Nguyên nhân (nhãn / model / cảm biến / quy trình) | Bằng chứng |
|---|---|---|
| lo1 | quy trình | `L-XY` lặp trên 3 class, sửa bằng dx=-0,3; dy=0,3 làm cảnh báo biến mất |
| lo3 | model | 7/17 Cyclist gần Car quay ngược; sửa 7 box làm tỷ lệ từ 41,2% về 0% |
| lo4 | model | Car lệch 3 chiều 13,2%/14,4%/14,8% so với các lô khác |
| lo6 | cảm biến | đáy box cả 3 class lệch cùng hướng; dz=-0,6 đưa đáy về -1,83/-1,49/-1,45 m |

## 4. So với Day 24

Day 24 nhóm đã gặp sai box từng lẻ, nhưng Day 25 có cùng một lỗi lặp trên nhiều box trong một lô. `lo4` có lỗi kích thước cả lô; `lo6` có lỗi độ cao cả lô. Các lỗi này khác box ma hoặc thiếu box vì chúng lặp theo phép biến đổi cố định.

## 5. Chưa xem

Nhóm chưa tách theo khoảng cách <15 m, 15–30 m và 30–50 m; chưa xác nhận camera cho `lo3` và `lo6`; chưa kiểm đủ 60 box QC trong báo cáo này. Các phần này cần bổ sung trước khi coi là bằng chứng cuối.
