# Báo cáo Day 14 — Nguyễn Bá Duy — 2A202603192

- Mã học viên dùng với `--student`: `192`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tăng `score_thr` từ mặc định `0.1` lên `0.3`, giữ các tham số khác ở mặc định để xem riêng tác động của ngưỡng điểm tin cậy. Đây là dự đoán trước sweep, chưa phải cấu hình đã được xác nhận tốt nhất.
- Vì sao: đối chiếu `pred_A.json` với `ref_A.json` trên ba frame A cho kết quả **xóa 46 / thêm 2 / sửa 9**, tương ứng chi phí `0.3 × 46 + 1.0 × 2 + 0.5 × 9 = 20.3`. Phần cần xóa đóng góp `13.8` vào tổng chi phí, lớn hơn phần thêm (`2.0`) và phần sửa (`4.5`), nên tôi ưu tiên thử giảm hộp thừa. Trong ảnh camera và BEV của `s01f17`, có nhiều hộp dự đoán dọc dải cây và vỉa hè; đây là các vùng cần xem kỹ khi đối chiếu hộp thừa. Tôi dự đoán tăng ngưỡng vừa phải sẽ loại được một phần dự đoán có điểm thấp và giảm tổng công sửa. Tôi chưa biết số hộp thừa nào thực sự có điểm thấp, nên cần sweep để kiểm chứng. Tôi không tăng ngưỡng quá cao ngay từ đầu vì có thể làm mất vật thật; theo công thức của lab, thêm một hộp bị sót tốn chi phí cao hơn xóa một hộp thừa.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 46 | 2 | 9 | 20.3 |
| `best_config.json` | 12 | 4 | 7 | 11.1 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 → 0.5`; `min_points` giữ `0`, các tham số còn lại giữ mặc định.
- Kết quả leave-one-out dưới đây được đối chiếu lại từ `d14_192/sweep.csv` theo cách chọn cấu hình của `scripts/pp_sweep.py`: chọn trên hai frame, chấm trên frame còn lại.

```text
s01f17: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.5 (tốt nhất có thể 3.5)
s02f13: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 5.6 (tốt nhất có thể 5.6)
s04f55: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.0 (tốt nhất có thể 1.8)
```

- Cấu hình khá ổn định trong phạm vi ba frame A: cả ba lượt đều chọn `score_thr=0.5, min_points=0`. Chi phí trên frame giữ lại đạt mức thấp nhất trong grid ở `s01f17` và `s02f13`; riêng `s04f55` cao hơn mức tốt nhất riêng của frame đó `0.2`. Cấu hình này cũng giảm chi phí trên từng frame so với gốc: `8.0 → 3.5`, `7.2 → 5.6` và `5.1 → 2.0`, nên cải thiện không chỉ đến từ một frame.
- Tôi chọn cấu hình này vì có tổng chi phí thấp nhất trên A (`11.1`) và kết quả leave-one-out tương đối nhất quán. Tuy nhiên, tại `score_thr=0.5`, cả ba giá trị `min_points=0,5,10` đều cho tổng chi phí `11.1`; do đó chưa có bằng chứng `min_points=0` tốt hơn hai giá trị còn lại. Tôi giữ `0` theo file cấu hình script xuất, đồng thời không coi ba frame A là đủ để khẳng định cấu hình sẽ tốt trên mọi dữ liệu.

## 3. Trước/sau (bước 8)

Ảnh so sánh được tạo lại bằng `scripts/pp_compare.py`, dùng `d14_192/ref_A.json` làm tham chiếu cố định và `d14_192/best_config.json` làm cấu hình tuned. Log lần chạy nằm ở [compare_step8_log.txt](../../d14_192/compare_step8_log.txt).

**Frame `s04f55`: loại được hộp thừa, đồng thời mất một vật thật đã được dự đoán ở cấu hình gốc.** Bên trái là cấu hình gốc, bên phải là cấu hình tuned.

![Ảnh so sánh mới trên s04f55: chi phí gốc 5.1, tuned 2.0](../../d14_192/compare/s04f55.jpg)

Màu xanh lá biểu thị hộp giữ nguyên theo metric, vàng là hộp cần sửa, đỏ là hộp thừa cần xóa và xanh dương là vật bị sót cần thêm. Vòng đỏ thể hiện phạm vi tâm hộp 50 m.

| Frame | Gốc: xóa / thêm / sửa | Tuned: xóa / thêm / sửa | Chi phí gốc → tuned |
|---|---|---|---|
| `s01f17` | 20 / 1 / 2 | 5 / 1 / 2 | 8.0 → 3.5 |
| `s02f13` | 14 / 1 / 4 | 7 / 2 / 3 | 7.2 → 5.6 |
| `s04f55` | 12 / 0 / 3 | 0 / 1 / 2 | 5.1 → 2.0 |
| **Tổng** | **46 / 2 / 9** | **12 / 4 / 7** | **20.3 → 11.1** |

- Chi phí trên tập A giảm từ **20.3 xuống 11.1**, tương đương `(20.3 - 11.1) / 20.3 × 100 ≈ 45.32%`, làm tròn là **45% công sửa theo metric của lab**. Đây không phải tỷ lệ giảm thời gian thao tác thực tế.
- Dự đoán ở mục 1 **đúng về hướng điều chỉnh nhưng chưa đúng giá trị được chọn**. Tôi dự đoán tăng `score_thr` từ `0.1` lên `0.3` để giảm hộp thừa; sweep chọn mức cao hơn là `0.5`. Với `score_thr=0.3, min_points=0`, chi phí trong CSV là `14.9`, đã thấp hơn gốc nhưng vẫn cao hơn `11.1` của cấu hình được chọn.
- Sau tune, số hộp cần xóa giảm **46 → 12**, số hộp cần sửa giảm **9 → 7**, trong khi số hộp cần thêm tăng **2 → 4**. Phần giảm chi phí do xóa là `34 × 0.3 = 10.2` và do sửa là `2 × 0.5 = 1.0`; phần tăng do thêm là `2 × 1.0 = 2.0`. Tổng cộng tiết giảm `10.2 + 1.0 - 2.0 = 9.2` đơn vị, đúng bằng `20.3 - 11.1`. Điều này cho thấy lọc bớt hộp thừa mang lại lợi ích lớn hơn phần chi phí tăng vì bỏ sót trong ba frame đang xét.
- Ở ảnh mới `s04f55`, cấu hình tuned không còn hộp thừa theo metric (`12 → 0`) và số sửa giảm `3 → 2`, nhưng xuất hiện một hộp xanh dương cần thêm (`0 → 1`). Chi phí vẫn giảm `5.1 → 2.0`, song ảnh cho thấy tăng ngưỡng không chỉ loại hộp sai mà còn có thể làm mất dự đoán đúng. Vì vậy tôi chọn cấu hình theo tổng công sửa trên A, không dựa riêng vào việc ảnh có ít hộp đỏ hơn.

## 4. Tập B

Số đo trên đủ 12 frame B, dùng `d14_192/best_config.json` để tạo dự đoán và đối chiếu với `d14_192/ref_B.json`. Các số đếm được kiểm tra lại trực tiếp từ `pred_B.json` và `ref_B.json` bằng hàm `correction_cost` của lab:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 39 | 18 | 17 | 38.2 |

- Theo trọng số của lab, **thêm hộp cho vật bị sót** đóng góp chi phí cao nhất: `18 × 1.0 = 18.0`, so với xóa hộp thừa `39 × 0.3 = 11.7` và sửa hộp đã ghép `17 × 0.5 = 8.5`. Số hộp cần xóa vẫn nhiều nhất về số lượng, nhưng không phải nhóm có chi phí quy ước lớn nhất. Tổng chi phí là `11.7 + 18.0 + 8.5 = 38.2`.
- Frame `s04f01` có `23` hộp tham chiếu và `19` hộp dự đoán, trong đó ghép được `17` cặp; cần **xóa 2 / thêm 6 / sửa 7**, chi phí `10.1`, cao nhất trong 12 frame B. Đây là frame cần chú ý vì vừa có nhiều vật bị sót vừa có nhiều hộp ghép được nhưng còn sai lớp hoặc hình học theo tiêu chí metric. Các số đếm này chưa cho biết chính xác lỗi sửa nào là lệch tâm, kích thước, góc hay đổi lớp.
- Số liệu trên phản ánh công sửa theo công thức, không phải nhật ký thao tác hay thời gian thực tế. Bảng này đo chi phí của cấu hình đã chọn trên B, chưa phải phép so sánh mức giảm so với cấu hình gốc trên B.

## 5. Giới hạn

- **Tập tune nhỏ:** A chỉ có ba frame nên dễ chọn cấu hình phù hợp riêng với các cảnh đó. Leave-one-out tương đối nhất quán nhưng chưa đủ chứng minh khả năng tổng quát. `score_thr=0.5` còn là biên trên của grid đã thử, nên chỉ có thể gọi là tốt nhất trong grid này, không phải ngưỡng tối ưu trên mọi giá trị.
- **Khác biệt dữ liệu và lớp:** model học trên KITTI với ba lớp Car, Pedestrian, Cyclist; Truck và Bus trong lab được suy ra bằng luật kích thước, không phải hai lớp được model học trực tiếp. Các vật thưa điểm, bị che khuất, đặc biệt Pedestrian/Cyclist, vẫn cần được rà kỹ để tìm bỏ sót và sai lớp trên dữ liệu VF.
- **Chi phí chưa phải thời gian thật:** trọng số `0.3/1.0/0.5` chỉ là quy ước. Một hộp cần thêm hoặc sửa có thể mất thời gian rất khác tùy cảnh và mức che khuất; không thể quy đổi mức giảm 45% trên A thành số giờ tiết kiệm khi chưa có log thao tác.
- **Giới hạn metric và tham chiếu:** metric chỉ xét tâm hộp trong 50 m, dùng BEV IoU và một số ngưỡng sai lệch; không kiểm trực tiếp sai lệch tâm `z` và coi hai hướng cách nhau 180° là cùng phương trục dài. Vì vậy vẫn phải kiểm đáy hộp và đầu–đuôi trên CVAT. Kết quả cũng phụ thuộc độ chính xác của nhãn tham chiếu do tôi sửa thủ công.
