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
| `best_config.json` | 11 | 10 | 16 | 21.3 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.5` (`min_points` giữ 0)
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```
  s01f03: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 11.3 (tốt nhất có thể 10.4)
  s02f22: cấu hình chọn {'score_thr': '0.4', 'min_points': '5'} → 7.1 (tốt nhất có thể 5.9)
  s04f15: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.1 (tốt nhất có thể 4.0)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Tương đối ổn định nhưng chưa chắc chắn. Leave-one-out chọn `score_thr=0.5` ở 2/3 lần; lần bỏ s02f22 ra thì chọn `0.4` (`min_points=5`). Hai cấu hình này gần như ngang nhau trên cả tập A (21.3 so với 21.5), chỉ khác cách đánh đổi: `0.5` xóa ít hơn (11 so với 20) nhưng sót nhiều hơn (10 so với 7). Tôi vẫn chọn `0.5` vì: (1) chi phí thấp nhất trên tập A; (2) trên mỗi frame bị bỏ ra, cấu hình chọn từ hai frame còn lại vẫn tốt hơn cấu hình gốc (11.3 < 12.8, 7.1 < 8.5, 4.1 < 5.1; tổng 22.5 so với 26.4), tức là việc tăng `score_thr` có ích cả trên frame không dùng để tune; (3) khoảng cách giữa cấu hình chọn và tốt nhất có thể nhỏ ở s01f03 và s04f15 (≤ 0.9). Rủi ro: chỉ có 3 frame, s02f22 lệch 1.2 so với tốt nhất, và `0.5` là giá trị cao nhất trong lưới nên chưa biết chi phí còn giảm hay đã tăng lại ở ngưỡng cao hơn. Với tập B, tôi phải rà kỹ vật bị sót (nhất là Pedestrian/Cyclist và xe sát xe ego) vì cấu hình này đổi box thừa lấy box sót.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_154/compare/s02f22.jpg)

- `scripts/pp_compare.py` báo giảm 19% công sửa trên tập A (26.4 → 21.3; s01f03 12.8 → 11.3, s02f22 8.5 → 5.9, s04f15 5.1 → 4.1).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Đúng một phần.
  - **Đúng tham số và hướng:** `score_thr` là tham số giảm công sửa chính. Số box cần xóa giảm từ 43 xuống 11, tiết kiệm 32 × 0.3 = 9.6, đúng như nhận định box thừa chiếm áp đảo. Phần sửa gần như không đổi (17 → 16), đúng như dự đoán rằng phần này do Truck/Bus và box lệch kích thước, không lọc được bằng ngưỡng.
  - **Sai mức ngưỡng:** tôi đoán 0.3–0.4 và cho rằng ≥ 0.5 sẽ làm chi phí tăng lại. Thực tế ở 0.5 số vật bị sót đúng là tăng gấp đôi (5 → 10, thêm 5.0 chi phí), nhưng phần xóa giảm nhiều hơn (9.6), nên tổng chi phí vẫn giảm tiếp: 24.3 (0.3) → 21.8 (0.4) → 21.3 (0.5). Tôi đã đánh giá thấp số box thừa có score trong khoảng 0.4–0.5.
  - **Sai về `min_points`:** đổi `min_points` từ 0 lên 5 hay 10 chỉ làm chi phí thay đổi ±0.4. Lý do có thể là box thừa nằm trên hàng cây, tường rào và lan can, nơi LiDAR trả về rất nhiều điểm, nên lọc theo số điểm không loại được chúng.
  - **Ảnh s02f22** cho thấy rõ sự đánh đổi: số box cần xóa giảm từ 20 xuống 8 (phần lớn box đỏ dọc hàng cây bên trái và vỉa hè bên phải biến mất), sửa giữ nguyên 3, nhưng thêm tăng từ 1 lên 2 vì chiếc xe đậu sát xe ego bị bỏ sót ở ngưỡng 0.5 (box xanh lá ở ảnh gốc thành xanh dương). Chi phí frame này giảm từ 8.5 xuống 5.9.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_154/frames_B.txt --config d14_154/best_config.json --gt d14_154/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 50 | 24 | 23 | 50.5 |

(12 frame: nhãn đã sửa 123 box, dự đoán 149 box, khớp 99.)

- Loại box tốn công sửa nhất ở tập B: **vật bị sót (thêm)**, chiếm 24.0/50.5 ≈ 48% chi phí dù chỉ có 24 box, vì mỗi box thêm tốn 1.0. Theo lớp: Pedestrian 8, Bus 6, Truck 5, Car 3, Cyclist 2. Như vậy 11/24 box sót là Bus/Truck: model KITTI không có hai lớp này, nên xe lớn hoặc không được phát hiện, hoặc bị tách thành box Car không khớp. Pedestrian bị sót nhiều do người là vật nhỏ, ít điểm LiDAR và có score thấp, nên bị ngưỡng `score_thr=0.5` cắt mất. Phần xóa (50 box, 15.0) chủ yếu là box Car (28) và Cyclist (20) thừa: Cyclist thừa thường là xe máy dựng không người hoặc cột/trụ trên vỉa hè. Phần sửa (23 box, 11.5) phần lớn là Car lệch vị trí/kích thước (18), cùng 3 box Car phải đổi sang Truck.

## 5. Giới hạn

- **Chỉ 3 frame để tune.** Leave-one-out đã cho thấy cấu hình tốt nhất đổi giữa `0.4` và `0.5` khi bỏ một frame, nên `best_config.json` có thể chưa tối ưu cho tập B. Lưới thử cũng chỉ lên tới `score_thr=0.5`.
- **Model học trên KITTI không có Truck/Bus**, nên luật đổi lớp theo kích thước chỉ cứu được một phần; 11/24 box sót ở tập B là Bus/Truck. Không tham số lọc nào sửa được lỗi này.
- **Ngưỡng chung cho mọi lớp.** `score_thr=0.5` áp cho cả Car lẫn Pedestrian/Cyclist; vật nhỏ có score thấp hơn nên bị cắt nhiều hơn (8 Pedestrian bị sót ở tập B). Thử ngưỡng riêng theo lớp (`thr_car`, `thr_ped`, `thr_cyc`) có thể tốt hơn.
- **Chi phí là công thức, chưa phải thời gian sửa thật.** Trọng số 0.3/1.0/0.5 là ước lượng; sửa một box Bus to hay một Pedestrian ở xa tốn thời gian khác nhau nhưng tính như nhau.
- **Nhãn tham chiếu do chính tôi sửa**, có thể còn sai (ví dụ một số box Bus/Truck rộng 2.9–3.15 m, lớn hơn bảng tham chiếu 2.6 m), nên số đo chi phí cũng mang sai số của người gán nhãn.


