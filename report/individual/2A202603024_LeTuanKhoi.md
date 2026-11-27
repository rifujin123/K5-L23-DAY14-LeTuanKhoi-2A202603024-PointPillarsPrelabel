# Báo cáo Day 14 — Lê Tuấn Khôi — 2A202603024

- Mã học viên dùng với `--student`: `024`
- `seed_tag` trong `frames_A.txt`: `0d038e9b72`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa: tăng `score_thr` từ 0.1 lên 0.3.
- Vì sao: Các dự đoán có độ tin cậy thấp sẽ bị lọc đi, nên có thể giảm số hộp thừa cần xóa. Tuy nhiên, cách này cũng có thể làm mất một số vật thể thật và khiến tôi phải thêm hộp.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 26 | 7 | 4 | 16.8 |
| `best_config.json` | 15 | 11 | 1 | 16.0 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ 0.1 lên 0.5.
- Kết quả leave-one-out: `s03f08`: chọn 0.5/0, chi phí 7.6 (tốt nhất 6.5); `s04f22`: chọn 0.5/0, chi phí 5.0 (tốt nhất 5.0); `s05f30`: chọn 0.1/10, chi phí 5.0 (tốt nhất 3.4). Các cặp là `score_thr`/`min_points`.
- Cấu hình chưa ổn định trên từng frame: hai trong ba lượt leave-one-out có chi phí cao hơn mức tốt nhất cho frame bị bỏ ra. Tôi chọn cấu hình có tổng chi phí thấp nhất trên tập A để thử trên tập B, nhưng chỉ có ba frame tune.

## 3. Trước/sau (bước 8)

![So sánh frame s05f30](../../d14_024/compare/s05f30.jpg)

- `scripts/pp_compare.py` báo giảm 5% chi phí sửa trên tập A, từ 16.8 xuống 16.0. Theo từng frame, chi phí lần lượt đổi từ 6.8 xuống 7.6, 5.0 xuống 5.0 và 5.0 xuống 3.4.
- Với `score_thr=0.3`, số hộp cần xóa giảm từ 26 xuống 25, nhưng số hộp cần thêm tăng từ 7 lên 8 và số hộp cần sửa giảm từ 4 xuống 3; tổng chi phí tăng từ 16.8 lên 17.0. Dự đoán giảm hộp thừa đúng, nhưng ngưỡng này không giảm tổng công sửa. Cấu hình 0.5 giảm số hộp xóa xuống 15 nhưng tăng số hộp thêm lên 11.

## 4. Tập B

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 35 | 6 | 1 | 17.0 |

- Khó khăn nhất ở tập B là các box của vật thể bị khuất trên ảnh 2D: khó phân biệt có xe hay không dù các điểm LiDAR trông rất giống xe.

## 5. Giới hạn

- Chỉ có 3 frame để tune, nên kết quả có thể không ổn định trên dữ liệu khác.
- Model huấn luyện trên KITTI không trực tiếp nhận biết Truck/Bus và có thể bỏ sót vật thể trên VF.
- Chi phí là thước đo theo công thức, không phải thời gian sửa thực tế.
