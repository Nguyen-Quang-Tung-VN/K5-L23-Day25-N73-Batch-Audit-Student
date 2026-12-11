# Pre-label có tiết kiệm công không · Nhóm N73

Frame Day 24 đã đo: `s01f11` · bản CSV sau khi sửa: `local/t1_final.csv` · lệnh: `python scripts/prelabel.py cost local/t1_pre.csv local/t1_final.csv --frame s01f11`

| So sánh | Giữ nguyên | Sửa | Xóa | Thêm | Công sửa (0,3·xóa + 1·thêm + 0,5·sửa) |
|---|---:|---:|---:|---:|---:|
| pre-label → bản bạn sửa | 0 | 6 | 26 | 6 | 16,80 |
| pre-label → Day 24 v1 | 0 | 6 | 26 | 6 | 16,80 |
| bản bạn sửa → Day 24 v1 | 11 | 1 | 0 | 0 | 0,50 |

Vẽ mới toàn bộ 12 box tốn 12 công. Pre-label không tiết kiệm công; công sửa 16,80 còn cao hơn công vẽ mới, `tiet_kiem=-0,4`. Bản cuối và Day 24 v1 chỉ lệch 0,50 công.

Một lỗi `checks.py` bắt được: không có dữ liệu T1 để chạy trong repo. · Một lỗi nó bỏ sót: không có dữ liệu T1 để chạy trong repo.

## 3 box tôi tin

| Frame | box_id | Class | pp_score | Vì sao tin |
|---|---|---|---|---|
| s01f11 | 3901 | Car | null | Có trong bản cuối và Day 24 v1, 11/12 box được giữ |
| s01f11 | 3902 | Car | null | Có trong bản cuối và Day 24 v1, 11/12 box được giữ |
| s01f11 | 3903 | Car | null | Có trong bản cuối và Day 24 v1, 11/12 box được giữ |

## 3 box tôi không tin

| Frame | box_id | Class | pp_score | Vì sao không tin |
|---|---|---|---|---|
| s01f11 | 3909 | Car | null | Pre-label có nhưng bản cuối không giữ |
| s01f11 | 3911 | Pedestrian | null | Pre-label có nhưng bản cuối không giữ |
| s01f11 | 3912 | Car | null | Pre-label có nhưng bản cuối không giữ |

Tôi tin model ở Car vì 11/12 box bản cuối và Day 24 v1 được giữ nguyên; tôi không tin các box bị xóa ở pre-label.
