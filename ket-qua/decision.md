# Quyết định cho 6 batch · Nhóm N73

Seed QC: `random.seed("N73")` · lệnh: `python scripts/qc_sample.py draw data --group N73 --fixed ket-qua --out ket-qua/qc.csv` · số box: 60

| Batch | Quyết định | Lỗi hàng loạt | Số lỗi `chinh` trong mẫu | Số lỗi `nang` | Nguyên nhân gốc | Số liệu |
|---|---|---|---|---:|---|---|
| lo1 | Release | L-XY đã sửa | 0 | 0 | quy trình | median XY 0,263/0,321/0,324 m; sau sửa không còn cảnh báo |
| lo2 | Release | L-NONE | 0 | 0 | - | batch_report không cảnh báo; QC 10/10 OK |
| lo3 | Release | L-YAW đã sửa | 0 | 0 | model | 7/17 Cyclist ngược; sau sửa 0/17 |
| lo4 | Release | L-SIZE đã sửa | 0 | 0 | model | Car 3,540 × 1,486 × 1,274 m; sau sửa 4,425 × 1,858 × 1,593 m |
| lo5 | Release | L-NONE | 0 | 0 | - | batch_report không cảnh báo; QC 11/11 OK |
| lo6 | Release | L-Z đã sửa | 0 | 0 | cảm biến | đáy -1,230/-0,890/-0,852 m; sau sửa -1,830/-1,490/-1,452 m |

Luật quyết định nhóm dùng: giữ luật trong README; lô sau sửa không còn lỗi hàng loạt, QC không thấy lỗi lặp, nên Release.
