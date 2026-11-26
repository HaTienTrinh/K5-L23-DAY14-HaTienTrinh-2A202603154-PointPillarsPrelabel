# Báo cáo Day 14 — Ha Tien Trinh — 2A202603154

- Mã học viên dùng với `--student`: `154`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ 0.1 lên khoảng 0.3–0.4); `min_points` tăng nhẹ (khoảng 5) có thể giúp thêm.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box thừa chiếm áp đảo. Với cấu hình gốc, tập A có 87 box dự đoán nhưng chỉ 49 vật thật; phải xóa 43 box, thêm 5, sửa 17 (chi phí 26.4). Riêng phần xóa đã là 43 × 0.3 = 12.9, gần một nửa chi phí. Trên ảnh, các box thừa chủ yếu nằm trên hàng cây, bồn cây và dải phân cách (s01f03 cam01, cam03, cam07); ở nhà chờ xe buýt, quanh cột và trụ trên vỉa hè, và trên xe máy dựng bên đường không có người (s02f22 cam01, cam03, cam05, cam07, cam08); dọc lan can và tường rào công trường hai bên đường (s04f15 cam05, cam06, cam08; trong BEV là một dãy box nhỏ chạy theo mép tường bên trái); và các box nhỏ ở xa, thưa điểm gần vòng 50 m. Đây là những box model không chắc chắn, nên nâng ngưỡng điểm sẽ cắt được nhiều box thừa. Vật bị sót chỉ có 5, nên còn dư địa để lọc mạnh hơn. Tuy nhiên mỗi vật bị sót tốn 1.0, đắt hơn ba lần một box thừa, nên nếu đặt ngưỡng quá cao (≥ 0.5) sẽ bắt đầu mất Pedestrian/Cyclist ở xa và chi phí tăng lại. Phần sửa (17) chủ yếu do model KITTI không có Truck/Bus và box lệch kích thước, nên `score_thr` và `min_points` gần như không giảm được phần này.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 43 | 5 | 17 | 26.4 |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_154/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_154/frames_B.txt --config d14_154/best_config.json --gt d14_154/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
