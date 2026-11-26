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
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603259/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603259/frames_B.txt --config d14_2A202603259/best_config.json --gt d14_2A202603259/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- ...
