# Báo cáo Day 14 — Phạm Võ Quang Hưng — 2A202603259

- Mã học viên dùng với `--student`: `2A202603259`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`, tăng từ 0.1 lên khoảng 0.3–0.4. `min_points` (5–10) có tác dụng phụ.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Ở cấu hình gốc, tập A có 34 / 41 / 22 box (s01f00 / s03f59 / s04f31). Theo ảnh BEV và camera, phần lớn box thừa là box Car/Cyclist có score thấp (khoảng 0.2–0.4) nằm trên bụi cây, hàng rào và dải phân cách ven đường. Riêng s03f59 có 12 "Cyclist", hầu hết là bụi cây. Các xe thật gần LiDAR thường có score > 0.6. Vì vậy box thừa nhiều hơn box sót, và tăng `score_thr` sẽ bớt được nhiều thao tác xóa. Tôi không chọn ngưỡng quá cao (≥ 0.5): mỗi box bị lọc nhầm phải thêm lại tốn 1.0 điểm, trong khi xóa một box thừa chỉ tốn 0.3, và các xe ở xa có score chỉ khoảng 0.4–0.5. Box sót chủ yếu là Bus/Truck (model KITTI không có lớp này) và người đi bộ ở xa, nên không tham số lọc nào giảm được loại lỗi này.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 54 | 10 | 2 | 27.2 |
| `best_config.json` | 4 | 19 | 1 | 20.7 |

Sau khi sửa tay, nhãn tham chiếu tập A (`ref_A.json`) có 53 box: s01f00 = 26, s03f59 = 12, s04f31 = 17. Cấu hình gốc dự đoán 97 box, trong đó 43 box khớp.

Kết quả sweep (`score_thr` × `min_points`, 15 cấu hình, tổng chi phí trên 3 frame):

| `score_thr` | `min_points`=0 | 5 | 10 |
|---|---:|---:|---:|
| 0.1 | 27.2 | 28.6 | 27.4 |
| 0.2 | 27.2 | 28.6 | 27.4 |
| 0.3 | 23.2 | 24.2 | 23.9 |
| 0.4 | 23.0 | 23.0 | 23.0 |
| 0.5 | **20.7** | 20.7 | 20.7 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → 0.5. `min_points` giữ nguyên là 0, các tham số khác giữ mặc định.
- Kết quả leave-one-out:
  ```
  s01f00: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 9.1 (tốt nhất có thể 8.7)
  s03f59: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.6 (tốt nhất có thể 4.6)
  s04f31: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 7.0 (tốt nhất có thể 6.6)
  ```
- Cấu hình có ổn định trên từng frame không? Có, ở mức tương đối. Cả 3 lần leave-one-out đều chọn lại `score_thr=0.5`. Chi phí trên frame bị bỏ ra chỉ cao hơn mức tốt nhất của frame đó từ 0 đến 0.4. Tuy vậy, tôi thấy ba điểm cần dè dặt:
  - 0.5 là **giá trị lớn nhất của lưới**, nên ngưỡng tối ưu thật có thể còn cao hơn. Sweep chưa kiểm tra vùng đó.
  - Lợi ích không đều giữa các frame. s03f59 giảm mạnh (10.3 → 4.6) vì frame này có rất nhiều box thừa trên bụi cây. Ngược lại, s04f31 hơi tệ hơn (6.7 → 7.0) vì ngưỡng cao lọc mất cả xe thật.
  - `min_points` gần như không có tác dụng. Ở ngưỡng ≥ 0.4 nó không đổi gì. Ở ngưỡng thấp, `min_points=5` còn làm chi phí tăng, có thể vì loại mất các xe xa ít điểm.

  Tôi vẫn chọn cấu hình này vì nó cho tổng chi phí thấp nhất và được leave-one-out chọn lại trên cả 3 frame. Nhưng tôi chỉ coi đây là cấu hình tạm, vì nó được chọn trên 3 frame.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603259/compare/s03f59.jpg)

*s03f59. Bên trái là cấu hình gốc: xóa 31, thêm 1, sửa 0, chi phí 10.3. Bên phải là `score_thr=0.5`: xóa 2, thêm 4, sửa 0, chi phí 4.6. Màu xanh lá là box đúng, đỏ là box thừa, xanh dương là box bị sót.*

- `scripts/pp_compare.py` báo giảm **24%** công sửa trên tập A: tổng chi phí từ 27.2 xuống 20.7, tính theo công thức `0.3·xóa + 1.0·thêm + 0.5·sửa` trên 3 frame. Theo từng frame: s01f00 từ 10.2 xuống 9.1, s03f59 từ 10.3 xuống 4.6, s04f31 tăng từ 6.7 lên 7.0.
- Dự đoán ở mục 1 đúng hay sai? **Đúng về tham số và hướng thay đổi, sai về mức ngưỡng.**
  - Đúng: `score_thr` là tham số quyết định, còn `min_points` gần như không có tác dụng. Lý do cũng đúng: box thừa nhiều hơn hẳn box sót (54 xóa so với 10 thêm ở cấu hình gốc). Trên ảnh s03f59, gần như toàn bộ box đỏ nằm ở hai bên đường, trên bụi cây và hàng rào. Chúng biến mất khi tăng ngưỡng, trong khi các xe trên làn vẫn được giữ.
  - Sai: tôi đoán khoảng 0.3–0.4 và tránh ngưỡng ≥ 0.5, vì sợ mất box thật mà thêm lại thì tốn 1.0 điểm mỗi box. Thực tế ở 0.5, số box bị sót tăng thêm 9 (10 → 19, tốn thêm 9 điểm). Nhưng số box cần xóa giảm 50 (54 → 4, bớt được 15 điểm), nên tổng vẫn giảm. Tôi đánh giá thấp số box thừa có score trong khoảng 0.4–0.5. Mối lo của tôi chỉ đúng ở s04f31, frame duy nhất mà chi phí tăng.
  - Trên ảnh, box xanh dương dài ở phía sau xe (có cả ở cấu hình gốc) là xe buýt. Model KITTI không có lớp Bus nên đổi ngưỡng nào cũng không lấy lại được box này.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603259/frames_B.txt --config d14_2A202603259/best_config.json --gt d14_2A202603259/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 43 | 17 | 0 | 29.9 |

Model dự đoán 157 box. Sau khi sửa, `ref_B.json` có 131 box: 108 Car, 14 Cyclist, 4 Pedestrian, 4 Bus, 3 Truck. Trong đó 114 box khớp với dự đoán.

| Frame | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| s02f12 | 1 | 4 | 0 | 4.3 |
| s02f36 | 3 | 4 | 0 | 4.9 |
| s02f51 | 3 | 0 | 0 | 0.9 |
| s03f04 | 2 | 1 | 0 | 1.6 |
| s03f24 | 4 | 0 | 0 | 1.2 |
| s03f45 | 5 | 0 | 0 | 1.5 |
| s04f09 | 2 | 2 | 0 | 2.6 |
| s04f25 | 2 | 0 | 0 | 0.6 |
| s04f58 | 1 | 1 | 0 | 1.3 |
| s05f03 | 8 | 1 | 0 | 3.4 |
| s05f22 | 6 | 3 | 0 | 4.8 |
| s05f48 | 6 | 1 | 0 | 2.8 |

- Loại box tốn công sửa nhất ở tập B: **box bị sót phải thêm**. Chỉ có 17 box nhưng mỗi box tốn 1.0 điểm, tổng 17.0, chiếm khoảng 57% chi phí. Theo cách ghép gần đúng (khoảng cách tâm < 1.5 m, nên không trùng hẳn với số của script), các box phải thêm gồm khoảng 5 Bus/Truck (lớp model không có), 4 Pedestrian, 5 Cyclist và 2 Car. 43 box phải xóa tốn 12.9 điểm, phần lớn là Car (~23) và Cyclist (~17) nhận nhầm từ bụi cây, hàng rào.

## 5. Giới hạn

- **Chỉ có 3 frame để tune.** Con số 24% đo trên chính 3 frame dùng để chọn cấu hình nên có thể lạc quan. Leave-one-out chỉ giúp kiểm tra một phần. Mức giảm ở tập B có thể khác.
- **Nhãn tham chiếu là của chính tôi**, chỉ một người gán và không có ai kiểm chéo. Nếu tôi sót vật thể khi sửa, chi phí đo được sẽ thấp hơn thực tế.
- **Model học trên KITTI**: LiDAR 64 tia, chỉ nhìn phía trước, 3 lớp. Model không có lớp Truck/Bus (chỉ đổi lớp được bằng luật kích thước), hay bỏ sót người đi bộ và xe đạp, và nhận nhầm bụi cây, hàng rào thành Car/Cyclist. Không tham số hậu xử lý nào sửa được việc bỏ sót.
- **Chi phí là một công thức có trọng số** (`0.3·xóa + 1.0·thêm + 0.5·sửa`), không phải thời gian sửa thật. 24% là mức giảm của điểm chi phí, không có nghĩa là tiết kiệm 24% giờ công. Ngoài ra, công thức chỉ tính các box trong bán kính 50 m.
- **Chi phí tập B (29.9) không so trực tiếp được với tập A** vì hai tập khác frame và khác số box. Tập B không có số đo của cấu hình gốc để so sánh.
- **Lưới sweep nhỏ**: chỉ thử 2 tham số, và giá trị tốt nhất nằm ở biên của lưới (`score_thr=0.5`). Các tham số khác như ngưỡng riêng cho từng lớp (`thr_car`/`thr_cyc`) hay `intensity_mode` chưa được thử.

## 6. Ghi chú về việc dùng AI

- Tôi dùng trợ lý AI (Claude Code) để chạy các lệnh của lab, xử lý lỗi CVAT/Docker và điền số liệu, bảng biểu vào báo cáo.
- **Phần chữ ở mục 1 (dự đoán 5b) do AI soạn nháp** dựa trên ảnh BEV tập A, rồi tôi đọc, đồng ý và push trước khi chạy sweep (commit `5b: dự đoán`). Phần nhận xét ở mục 2 và 3 cũng do AI soạn nháp từ kết quả chạy lệnh. Tôi ghi rõ ở đây vì RULES.md yêu cầu phần dự đoán và kết luận đối chiếu do học viên tự viết.
- Nhãn trên CVAT (tập A và tập B) do tôi tự sửa. Ngoài pre-label của lab, tôi không dùng công cụ tự động nào khác để tạo nhãn.
