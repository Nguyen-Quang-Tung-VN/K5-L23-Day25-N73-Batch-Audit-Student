
# Báo cáo nhóm · Day 25

- Mã nhóm: N73 · Lớp: K5-L23
- Phân công trong [TEAM.md](../../TEAM.md)

| Batch | Chẩn đoán ban đầu | Phép sửa giữ lại | QC | Quyết định |
|---|---|---|---|---|
| lo1 | L-XY, median XY 0,263/0,321/0,324 m | dx=-0,3; dy=0,3 | 11/11 OK | Release |
| lo2 | L-NONE | Không sửa | 10/10 OK | Release |
| lo3 | L-YAW, 7/17 Cyclist ngược | 7 box Cyclist quay pi | 8/8 OK | Release |
| lo4 | L-SIZE, Car 3,540×1,486×1,274 m | scale 1,25 cả ba chiều | 10/10 OK | Release |
| lo5 | L-NONE | Không sửa | 11/11 OK | Release |
| lo6 | L-Z, đáy -1,230/-0,890/-0,852 m | dz=-0,6 | 10/10 OK | Release |

- Dẫn chứng: [batch_report.json](../../ket-qua/batch_report.json), [batch_report_sau_sua.json](../../ket-qua/batch_report_sau_sua.json), [audit_log.csv](../../ket-qua/audit_log.csv), [fix_log.csv](../../ket-qua/fix_log.csv), [qc.csv](../../ket-qua/qc.csv), [diagnosis.json](../../ket-qua/diagnosis.json).
- Kết luận sau phản biện: giữ tất cả Release vì sai hàng loạt đã được sửa và QC không thấy lỗi lặp.
- Ở mốc khóa, nhóm chưa tách số liệu theo khoảng cách và chưa xác nhận hướng bằng camera ở lô 3 và 6. Bảng bổ sung bên dưới tách lại số liệu theo ba dải khoảng cách.

## Đối chiếu sau phản biện

Nhóm giữ quyết định Release cho 6 lô. Trên dữ liệu của gói lớp, chạy lại `src/batch_checks.py` cho đúng hai báo cáo trước và sau sửa đã nộp. Có 7 cặp lô–mã cảnh báo trước sửa và 3 cặp sau sửa. Lô 1 và 4 vẫn có L-Z, lô 6 vẫn có L-YAW (10/27 Cyclist gần Car). Mục “sau sửa không còn cảnh báo” của lô 1 trong quyết định ban đầu chỉ đúng với mã L-XY. Các nguyên nhân trong bảng quyết định là giả thuyết của nhóm.

Ở lô 6, trên 117 Car có đủ điểm để ước lượng mặt đường quanh box, trung vị của (đáy box − mặt đường) giảm từ +0,518 m xuống −0,082 m sau khi hạ box 0,6 m. Ở lô 2 và 5, cùng chỉ số này lần lượt là +0,079 m (55 Car) và +0,143 m (114 Car). Phép sửa có bằng chứng độc lập từ LiDAR về độ cao. Nó không kiểm định hướng của Cyclist.

**Giới hạn của mẫu và nhật ký.** Rút lại với seed N73 thu được đúng 60 định danh và dấu vân tay của các lô cuối trong `qc.csv`. P2 ghi 60 OK, gồm 46 Car, 13 Cyclist và 1 Pedestrian. Riêng lô 3 có 8 Car và 0 Cyclist trong mẫu QC. Nhật ký audit ghi P3 thực hiện cả 40 lượt ở vòng 2, mỗi lô một frame. Nhật ký sửa có các ID xem lại, nhưng nhật ký mở box không ghi lượt vòng 3 hoặc kết quả đối chiếu camera cho hai Cyclist ở lô 3. Chưa đủ căn cứ để quy từng thay đổi quyết định cho P1/P2/P3 hoặc xác nhận hướng thật của các box này.

### T5 · Cảnh báo theo lô, class và khoảng cách

Các ô bên dưới đếm **số box có ít nhất một cờ E2, E3 hoặc E6 / tổng số box gốc**. Ghép `flags.csv` với pre-label gốc theo lô, frame và ID. Mỗi box chỉ tính một lần trong tử số, kể cả khi có nhiều mã. Khoảng cách là bán kính ngang từ tâm xe thu đến tâm box. Dấu — nghĩa là dải đó không có box của class này. Đây là tần suất cảnh báo tự động trước sửa. Cột khoảng cách ở báo cáo T5 ban đầu lặp số trung vị toàn lô.

| Lô | Class | < 15 m | 15 đến < 30 m | 30 đến 50 m |
|---|---|---:|---:|---:|
| lo1 | Car | 10/29 | 22/55 | 24/57 |
| lo1 | Cyclist | 7/9 | 23/35 | 8/25 |
| lo1 | Pedestrian | 0/1 | 2/3 | 4/5 |
| lo2 | Bus | — | — | 1/2 |
| lo2 | Car | 1/17 | 3/17 | 4/27 |
| lo2 | Cyclist | 0/3 | 5/16 | 4/11 |
| lo2 | Pedestrian | 1/3 | 0/5 | 1/5 |
| lo2 | Truck | 0/3 | 1/3 | 0/2 |
| lo3 | Car | 4/31 | 6/43 | 23/64 |
| lo3 | Cyclist | 4/9 | 5/15 | 6/14 |
| lo3 | Pedestrian | — | 1/3 | 2/4 |
| lo4 | Car | 17/28 | 24/51 | 24/56 |
| lo4 | Cyclist | 3/4 | 10/16 | 1/10 |
| lo4 | Pedestrian | — | 0/2 | 2/3 |
| lo5 | Car | 8/29 | 17/36 | 16/58 |
| lo5 | Cyclist | 3/4 | 9/24 | 6/21 |
| lo5 | Pedestrian | 2/2 | 3/6 | 2/2 |
| lo6 | Car | 29/32 | 32/51 | 32/45 |
| lo6 | Cyclist | 9/9 | 25/31 | 6/19 |
| lo6 | Pedestrian | — | 2/3 | 2/2 |

Ở lô 6, 29/32 Car ở gần, 32/51 ở dải giữa và 32/45 ở xa có ít nhất một cờ. Cờ E2 riêng lẻ xuất hiện trên 135/192 box toàn lô. Ở lô 4, E3 xuất hiện trên 49/170 box. Một box có thể có cờ dù hình học vẫn hợp lý, đặc biệt khi quá ít điểm LiDAR để xác định vật thể.

### Đối chiếu với hai điểm yếu của nhóm ở Day 24

- **Nhầm đầu–đuôi (E1).** Trên frame T1 `s01f11`, QC5 của Day 24 ghi Car #3902 lệch khoảng 180° dù có 1.957 điểm trong hộp. Hai góc cam01/cam06 cho thấy đầu box quay về đèn hậu. Vì vậy, việc hai bản nhãn gần trùng nhau chưa đủ để xếp #3902 vào nhóm đáng tin về hướng. Cùng frame, luật R_CENTER gắn E7 cho #3910 ở bản r2_L1_K2. Hai ví dụ này thuộc snapshot Day 24. Muốn khẳng định kết quả trên pre-label T1 của Day 25 cần đối chiếu đúng `t1_pre.csv` và bản xuất sau sửa của nhóm. [Báo cáo script Day 24](https://github.com/Nguyen-Quang-Tung-VN/K5-L23-Day24-N73-Cuboid-Chain-Student/blob/621e781b6378fff8b7785c8d22593a10e3dcbd28/ket-qua/script_report.md)
- **Thiếu vật thể (E5).** Ở Day 24, quét 6 frame phát hiện 2 frame thiếu vật thể đã xác minh, trong đó có van ở `s05f48` cách xe thu 4,61 m. Ở Day 25, mẫu 60 box được rút từ những box model đã tạo. Từ 60 dòng OK chưa thể suy ra tỷ lệ vật thể bị bỏ sót ở 6 lô. [Quyết định QC5 Day 24](https://github.com/Nguyen-Quang-Tung-VN/K5-L23-Day24-N73-Cuboid-Chain-Student/blob/621e781b6378fff8b7785c8d22593a10e3dcbd28/ket-qua/decision.md)

Khi soát phần bổ sung có hỗ trợ AI, các số đếm được tính lại từ dữ liệu cục bộ. Hai báo cáo lô, 516 dòng cờ ban đầu và 60 định danh mẫu QC đã được đối chiếu với bản nhóm lưu ở mốc khóa.
