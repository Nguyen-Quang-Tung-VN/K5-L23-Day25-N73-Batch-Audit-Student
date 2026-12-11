# Kế hoạch kiểm định · Nhóm N73

## 1. Giả thuyết (≥ 3, mỗi giả thuyết có cách bác bỏ)

- H1: Lô nào có trung vị đáy box Car lệch quá 0,3 m so với mặt đất tham chiếu -1,74 m có lỗi cả lô `L-Z`. Bác bỏ nếu mọi lô có |median_base - (-1,74)| ≤ 0,3 m hoặc lệch chỉ nằm trên ít hơn 2 box.
- H2: Lô nào có trung vị kích thước của một class lệch hơn 10% so với các lô khác cùng model hoặc ra ngoài Bảng 4.3 có lỗi `L-SIZE`. Bác bỏ nếu lệch chỉ là sai số tự nhiên, không lặp trên ít nhất 3 box trong cùng class.
- H3: Lô nào có Cyclist quay ngược hơn 30% so với Car gần nhất trong 8 m có dấu hiệu `L-YAW`. Bác bỏ nếu tỷ lệ ≤ 30% hoặc camera không xác nhận cùng hiện tượng trên ít nhất 2 box.

## 2. Thống kê sẽ tính (script)

| Chỉ số | Theo class | So với | Ngưỡng cảnh báo |
|---|---|---|---|
| Trung vị đáy box (z − h/2) | Car, Truck, Bus, Cyclist, Pedestrian | Mặt đất `ctx.ground_z` và đáy tham chiếu trong README | \|lệch\| > 0,3 m |
| Trung vị dài, rộng, cao và tỷ lệ nằm trong Bảng 4.3 | Từng class | Các lô còn lại và Bảng 4.3 | Lệch trung vị > 10% hoặc tỷ lệ ngoài bảng cao |
| Tâm box và tâm điểm LiDAR bên trong box | Từng class | `ctx.points_in` | Lệch tâm > 0,3 m |
| Cyclist quay ngược so với Car gần nhất trong 8 m | Cyclist | `ctx.neighbors` | Tỷ lệ > 30% |
| Tỷ lệ box theo mã E | Từng lô | Các lô còn lại | Cảnh báo chỉ khi lặp trên cùng class |

## 3. Ngân sách 40 lần mở box

| Batch | T1 đã mở | Vòng 2 | Vòng 3 | Dự phòng | Tổng |
|---|---:|---:|---:|---:|---:|
| lo1 | 0 | 6 | 0 | 1 | 7 |
| lo2 | 0 | 6 | 0 | 1 | 7 |
| lo3 | 0 | 6 | 0 | 0 | 6 |
| lo4 | 0 | 6 | 0 | 0 | 6 |
| lo5 | 0 | 6 | 0 | 1 | 7 |
| lo6 | 0 | 6 | 0 | 1 | 7 |
| **Cộng** | **0** | **36** | **0** | **4** | **40** |

Cách rút box: mỗi lô mở tối đa 3 box cảnh báo nặng nhất và 3 box ngẫu nhiên có seed `N73`; nếu script không cảnh báo, mở 3 box ngẫu nhiên để tránh bỏ sót. Dự phòng 4 lượt chỉ dùng cho lô có bằng chứng mơ hồ hoặc cần xác minh sau sửa.

## 4. Khi nào dừng, khi nào kết luận

- Script cảnh báo một batch: mở tối đa 6 box, xem góc nhìn bên và camera để xác nhận trước khi sửa cả batch.
- Coi batch không có lỗi hàng loạt khi không có cùng một mã `L-*` lặp trên ít nhất 3 box của cùng class và các lô khác không lệch rõ.
- Kết luận là lỗi hàng loạt khi cùng mã `L-*` lặp trên cùng class, độ lệch rõ hơn các lô khác, và ít nhất 2 box được xác nhận trực tiếp trên CVAT.
- Dừng ngay khi đã dùng hết 40 lượt hoặc khi 6 lô đều có bằng chứng đủ để kết luận; không mở thêm box chỉ để tăng số lần.

## 5. Thay đổi sau khóa (ghi giờ và lý do)

- 22:15: Đã dùng đúng 40 lượt mở box theo phân bổ lo1 7, lo2 7, lo3 6, lo4 6, lo5 7, lo6 7; ghi đầy đủ trong `audit_log.csv`. Lý do: kế hoạch ban đầu đã dành 36 lượt cho vòng 2 và 4 lượt dự phòng, tổng đúng 40.
