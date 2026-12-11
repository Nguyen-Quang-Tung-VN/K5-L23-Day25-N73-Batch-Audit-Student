# Ghi chú script · Nhóm N73

1. Quy tắc đo cả batch bắt được gì, với ngưỡng nào:
   - `batch_rule_base`: trung vị đáy box theo class, cảnh báo khi lệch hơn 0,30 m so với đáy tham chiếu trong README.
   - `batch_rule_size`: trung vị dài/rộng/cao theo class, cảnh báo khi cả ba chiều lệch hơn 10% so với median của các lô khác.
   - `batch_rule_xy`: trung vị độ lệch x và y giữa tâm box với tâm điểm LiDAR bên trong box, cảnh báo khi ít nhất hai class có độ lệch Euclid > 0,25 m.
   - `batch_rule_yaw`: tỷ lệ Cyclist quay ngược (>135°) so với Car gần nhất trong 8 m, cảnh báo khi có ít nhất 10 cặp và tỷ lệ > 30%.

2. Cảnh báo nhầm đã thấy:
   - `lo1` có `L-Z` trên Cyclist/Pedestrian nhưng phép sửa `L-XY` làm `L-XY` biến mất; độ lệch đáy còn lại là sai số tự nhiên của class, không đủ bằng chứng sửa thêm.
   - `lo4` có `L-Z` trên Cyclist nhưng `L-SIZE` trên Car là cảnh báo chính; tăng kích thước Car về median 4,425 × 1,858 × 1,593 m làm `L-SIZE` biến mất.
   - `lo6` có `L-YAW` 10/27 = 37%, nhưng sau sửa `dz=-0.6`, cảnh báo `L-YAW` không đổi; đây là cảnh báo nhầm do mẫu Cyclist gần Car không đủ để xác nhận hướng thực.

3. Thứ script không bắt được và cách nhóm bù bằng cách mở box:
   - Script không kiểm tra trực tiếp camera, vật che và box ma. Nhóm dùng 40 lượt mở box theo `audit_log.csv`, xem 7 box ở lo1, 7 box ở lo2, 6 box ở lo3, 6 box ở lo4, 7 box ở lo5 và 7 box ở lo6.
   - Khi mở box, nhóm đối chiếu góc nhìn bên/camera và kiểm `pp_id`; không kết luận lỗi cả lô chỉ dựa trên một box.
