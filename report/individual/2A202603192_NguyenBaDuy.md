# Báo cáo Day 14 — Nguyễn Bá Duy — 2A202603192

- Mã học viên dùng với `--student`: `192`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tăng `score_thr` từ mặc định `0.1` lên `0.3`, giữ các tham số khác ở mặc định để xem riêng tác động của ngưỡng điểm tin cậy. Đây là dự đoán trước sweep, chưa phải cấu hình đã được xác nhận tốt nhất.
- Vì sao: đối chiếu `pred_A.json` với `ref_A.json` trên ba frame A cho kết quả **xóa 46 / thêm 2 / sửa 9**, tương ứng chi phí `0.3 × 46 + 1.0 × 2 + 0.5 × 9 = 20.3`. Phần cần xóa đóng góp `13.8` vào tổng chi phí, lớn hơn phần thêm (`2.0`) và phần sửa (`4.5`), nên tôi ưu tiên thử giảm hộp thừa. Trong ảnh camera và BEV của `s01f17`, có nhiều hộp dự đoán dọc dải cây và vỉa hè; đây là các vùng cần xem kỹ khi đối chiếu hộp thừa. Tôi dự đoán tăng ngưỡng vừa phải sẽ loại được một phần dự đoán có điểm thấp và giảm tổng công sửa. Tôi chưa biết số hộp thừa nào thực sự có điểm thấp, nên cần sweep để kiểm chứng. Tôi không tăng ngưỡng quá cao ngay từ đầu vì có thể làm mất vật thật; theo công thức của lab, thêm một hộp bị sót tốn chi phí cao hơn xóa một hộp thừa.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
