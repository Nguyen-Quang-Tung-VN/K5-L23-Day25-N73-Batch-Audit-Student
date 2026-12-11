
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
- Điều nhóm bỏ sót: chưa tách bằng chứng theo khoảng cách <15 m, 15–30 m, 30–50 m; chưa xác nhận camera cho lo3 và lo6.
