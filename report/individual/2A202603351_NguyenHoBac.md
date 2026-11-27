# Báo cáo Day 14 — Nguyễn Hồ Bắc — 2A202603351

- Mã học viên dùng với `--student`: `2A202603351`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr tôi nghĩ sẽ giúp giảm công sửa nhiều nhất khi có nhiều box tôi xóa có confidence score rất thấp, có nhiều box bị đặt sai vị trí
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): box thừa nhiều 

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 54 | 4 | 3 | 21.7 |
| `best_config.json` | 7 | 11 | 1 | 13.6 |

- Tham số đã đổi trong `best_config.json`: tăng `score_thr` từ `0.1` lên `0.5`; các tham số khác giữ nguyên, trong đó `min_points = 0`.
- Kết quả leave-one-out (khôi phục từ `sweep.csv` theo cách chọn của `scripts/pp_sweep.py`):

```text
Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
  s02f25: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.5 (tốt nhất có thể 4.5)
  s03f59: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 5.6 (tốt nhất có thể 5.6)
  s04f10: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.5 (tốt nhất có thể 3.5)
```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: có, trong phạm vi 3 frame tập A. Cả 3 lượt leave-one-out đều chọn `score_thr = 0.5`, `min_points = 0` và đạt chi phí thấp nhất trên frame bỏ ra. Chi phí từng frame giảm từ `7.5 → 4.5`, `10.0 → 5.6` và `4.2 → 3.5`. Tôi chọn cấu hình này vì tổng chi phí giảm từ `21.7` xuống `13.6` (khoảng `37.3%`): số box phải xóa giảm từ `54` xuống `7`, số box phải sửa giảm từ `3` xuống `1`, dù số box phải thêm tăng từ `4` lên `11`. Các mức `min_points = 0, 5, 10` cho kết quả bằng nhau khi `score_thr = 0.5`, nên chưa thể kết luận `min_points = 0` tốt hơn hai mức còn lại. Kết quả mới dựa trên 3 frame, cần kiểm tra thêm trên tập B để đánh giá khả năng tổng quát.

Số liệu lấy từ `d14_2A202603351/sweep.csv`; chi phí được tính bằng `0.3 × Xóa + Thêm + 0.5 × Sửa`.

## 3. Trước/sau (bước 8)

Đối chiếu số liệu trong `sweep.csv`, cấu hình gốc có chi phí `21.7`, cấu hình được chọn có chi phí `13.6` trên 3 frame tập A:

```text
Mức giảm = (21.7 − 13.6) / 21.7 × 100 ≈ 37.3%
```

Nếu chạy `scripts/pp_compare.py` cho cùng dữ liệu và cấu hình, tỷ lệ này được làm tròn thành `37%` theo cách in của script. Đây là tỷ lệ giảm **chi phí sửa theo công thức**, không phải tỷ lệ giảm thời gian lao động đã đo thực tế.

| Thao tác | Cấu hình gốc | Cấu hình được chọn | Chênh lệch chi phí |
|---|---:|---:|---:|
| Xóa box thừa | 54 | 7 | −14.1 |
| Thêm box bị sót | 4 | 11 | +7.0 |
| Sửa box đã ghép | 3 | 1 | −1.0 |
| **Tổng** | **21.7** | **13.6** | **−8.1** |

**Đối chiếu để học viên tự kết luận:** dự đoán đã ghi ở mục 1 là `score_thr` giúp giảm công sửa vì nhiều box thừa có confidence thấp. Số liệu sau sweep cho thấy tăng ngưỡng từ `0.1` lên `0.5` đi kèm giảm 47 box phải xóa, tăng 7 box phải thêm và giảm 2 box phải sửa. Phần kết luận dự đoán đúng hay sai cần do học viên tự viết theo `RULES.md`, mục “Dùng AI”.

**Bằng chứng ảnh còn thiếu:** tại thời điểm cập nhật báo cáo, chưa có thư mục `d14_2A202603351/compare/`. Cần chạy bước 8 rồi chèn ít nhất một ảnh thực tế vào báo cáo. Lệnh từ thư mục gốc dự án (thay đường dẫn dữ liệu thực tế):

```powershell
python scripts/pp_compare.py --data "<Data-VF>" --frames "d14_2A202603351/frames_A.txt" --gt "d14_2A202603351/ref_A.json" --tuned "d14_2A202603351/best_config.json" --out "d14_2A202603351/compare"
```

Sau khi tạo ảnh, có thể dùng đường dẫn tương đối `../../d14_2A202603351/compare/s02f25.jpg`. Ảnh do script tạo thể hiện cấu hình gốc bên trái, cấu hình được chọn bên phải; xanh lá là box đúng, vàng là box cần sửa, đỏ là box thừa và xanh dương là box bị sót. Vòng đỏ đánh dấu phạm vi 50 m.

## 4. Tập B

Số liệu dưới đây được tính trực tiếp từ `pred_B.json` và `ref_B.json` hiện có bằng hàm `vf_pp.core.correction_cost`, cùng hàm chấm mà `scripts/pp_prelabel.py --gt` sử dụng. Không chạy lại mô hình hoặc thay đổi nhãn khi lập báo cáo. Cấu hình ghi trong `pred_B.json` dùng `score_thr = 0.5`, `min_points = 0`.

`ref_B.json` có đủ 12 frame trong `frames_B.txt`. Trong phạm vi chấm 50 m, có 135 box dự đoán, 135 box tham chiếu và 103 cặp ghép được.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 32 | 17 | 2 | 27.6 |

Chi phí tổng: `0.3 × 32 + 17 + 0.5 × 2 = 27.6`.

| Frame | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| s01f10 | 4 | 2 | 0 | 3.2 |
| s01f33 | 3 | 0 | 0 | 0.9 |
| s01f51 | 1 | 1 | 0 | 1.3 |
| s02f01 | 3 | 1 | 0 | 1.9 |
| s02f16 | 2 | 1 | 0 | 1.6 |
| s02f38 | 3 | 1 | 0 | 1.9 |
| s03f01 | 1 | 2 | 0 | 2.3 |
| s03f24 | 3 | 0 | 0 | 0.9 |
| s03f50 | 4 | 1 | 0 | 2.2 |
| s05f03 | 5 | 2 | 2 | 4.5 |
| s05f20 | 3 | 2 | 0 | 2.9 |
| s05f44 | 0 | 4 | 0 | 4.0 |
| **Tổng** | **32** | **17** | **2** | **27.6** |

- Theo loại thao tác, box bị sót cần **thêm mới** đóng góp chi phí lớn nhất: `17.0/27.6`, khoảng `61.6%`. Xóa box thừa đóng góp `9.6`, sửa box đã ghép đóng góp `1.0`.
- `s05f03` có chi phí cao nhất (`4.5`); `s05f44` có nhiều box phải thêm nhất (`4` box).
- Chưa có số đo cấu hình gốc trên tập B, nên chưa tính được tỷ lệ giảm chi phí trên tập B. Không dùng tỷ lệ `37.3%` của tập A để khẳng định hiệu quả trên tập B.

## 5. Giới hạn

- **Tập tune nhỏ:** chỉ có 3 frame tập A. Leave-one-out ổn định trên ba frame này chưa đủ chứng minh cấu hình tổng quát tốt cho các cảnh khác; tập B cũng chỉ có 12 frame.
- **Khác biệt miền dữ liệu:** PointPillars được huấn luyện trên KITTI rồi áp dụng cho VF LiDAR. Các khác biệt về cảm biến, mật độ điểm và bối cảnh có thể làm tăng box thừa hoặc bỏ sót đối tượng.
- **Giới hạn lớp:** mô hình KITTI chỉ dự đoán trực tiếp Car, Cyclist và Pedestrian. Truck/Bus được suy ra bằng ngưỡng kích thước trong hậu xử lý, vẫn cần người kiểm tra lớp và hình hộp.
- **Chi phí quy ước:** trọng số xóa `0.3`, thêm `1.0`, sửa `0.5` không phải thời gian thao tác thực tế. Chưa có telemetry để quy đổi sang phút hoặc giờ công.
- **Phạm vi và ngưỡng chấm:** chỉ chấm box có tâm trong 50 m, ghép theo BEV IoU tối thiểu `0.3`. Số “sửa” phụ thuộc ngưỡng lệch vị trí, góc và kích thước của script; không phải nhật ký toàn bộ thao tác trên CVAT.
- **Chất lượng tham chiếu:** số đo phụ thuộc nhãn trong `ref_A.json` và `ref_B.json`; đủ frame không tự chứng minh mọi cuboid đã đúng guideline. Cần tự đối chiếu nhãn với dữ liệu và Items đã lưu trên CVAT.

Nguồn đối chiếu: [hướng dẫn lab](../../README.md), [quy định](../../RULES.md), [rubric](../../RUBRIC.md), [sweep tập A](../../d14_2A202603351/sweep.csv), [cấu hình đã chọn](../../d14_2A202603351/best_config.json) và các file dự đoán/tham chiếu trong `d14_2A202603351/`.
