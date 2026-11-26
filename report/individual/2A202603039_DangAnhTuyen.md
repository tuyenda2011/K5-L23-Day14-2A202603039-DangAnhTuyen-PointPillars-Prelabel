# Báo cáo Day 14 — Đặng Anh Tuyền — 2A202603039

- Mã học viên dùng với `--student`: `039` (3 số cuối MHV)
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.


- Tham số dự đoán: tăng `score_thr` từ `0.1` lên `0.3`, giữ nguyên `min_points=0`.
- Lý do: kết quả đo trên tập A cho thấy có 85 box cần xóa, 5 box cần thêm và 8 box cần sửa. Số box thừa khá nhiều nên tăng ngưỡng có thể giúp bớt thời gian xóa box. Tuy nhiên, lọc mạnh quá cũng có thể làm mất box của xe hoặc người thật, khiến phải vẽ thêm. Vì vậy, cần chạy thử các cấu hình để xem mức `0.3` có giảm tổng công sửa hay không.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 85 | 5 | 8 | 34.5 |
| `best_config.json` | 14 | 10 | 6 | 17.2 |

Sau khi thử 15 cấu hình, mức `score_thr=0.5` cho chi phí thấp nhất là 17,2. Vì vậy, mình dùng mức này trong `best_config.json` và giữ `min_points=0`. Ở ngưỡng `0.5`, đổi `min_points` sang 5 hoặc 10 cũng cho cùng kết quả.

Kết quả leave-one-out, tức là chọn cấu hình trên hai frame rồi kiểm tra ở frame còn lại:

```text
s01f59: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 8.2 (tốt nhất có thể 8.2)
s03f31: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.7 (tốt nhất có thể 3.7)
s05f48: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 5.3 (tốt nhất có thể 5.3)
```

Cả ba frame đều có chi phí thấp hơn ban đầu: từ 13,0 xuống 8,2; từ 9,6 xuống 3,7; và từ 11,9 xuống 5,3. Cả ba lượt leave-one-out cũng chọn cùng cấu hình trên và đạt chi phí thấp nhất ở frame được giữ lại để kiểm tra. Kết quả này khá ổn định trong phạm vi tập A nên mình chọn cấu hình đó để chạy tập B. Dù vậy, chỉ có ba frame để thử nên vẫn phải kiểm tra lại từng frame B.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_039/compare/s01f59.jpg)

Sau khi đổi cấu hình, chi phí tập A giảm từ 34,5 xuống 17,2, khoảng 50,1%. Script hiển thị mức giảm đã làm tròn là 50%.

Ban đầu mình đoán tăng `score_thr` lên `0.3` sẽ giúp bớt box thừa. Kết quả đúng theo hướng đó: số box cần xóa giảm từ 85 xuống 50, còn số box cần thêm và sửa vẫn là 5 và 8. Chi phí giảm xuống 24,0.

Tuy nhiên, mức `0.5` còn cho kết quả tốt hơn: chỉ còn 14 box cần xóa và 6 box cần sửa, nhưng số box cần thêm tăng lên 10. Điều này cũng cho thấy mặt trái của việc tăng ngưỡng: bớt box thừa nhưng có thể lọc mất cả box đúng. Với tập A, phần công xóa giảm nhiều hơn phần công thêm tăng, nên tổng chi phí vẫn giảm còn 17,2.

## 4. Tập B

Tập B được chạy bằng `best_config.json`. Sau khi sửa đủ 12 frame và bấm Save trên CVAT, mình xuất nhãn về `ref_B.json` rồi đo lại bằng lệnh:

```text
python scripts/pp_prelabel.py --data "<đường dẫn Data-VF>" --frames d14_039/frames_B.txt --config d14_039/best_config.json --gt d14_039/ref_B.json
```

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 27 | 30 | 24 | 50.1 |

File xuất có 142 cuboid dạng Shape. Trong đó, 141 nhãn nằm trong bán kính 50 m và được dùng để tính chi phí; một nhãn ở ngoài phạm vi này.

Theo số đo, Car là nhóm tốn công sửa nhất, với 14 box cần xóa, 6 box cần thêm và 23 box cần chỉnh, tương đương 21,7 điểm. Khi thống kê theo lớp, box xóa được tính theo nhãn model dự đoán, còn box thêm và chỉnh được tính theo nhãn đã sửa trên CVAT.

## 5. Giới hạn

- Tập A chỉ có ba frame. Cấu hình chạy tốt trên những frame này chưa chắc đã tốt ở các cảnh khác.
- Model học từ KITTI và không có lớp Truck, Bus riêng. Lab đổi lớp dựa vào kích thước box nên vẫn có thể nhầm, cần đối chiếu thêm với ảnh camera.
- Mức giảm chi phí được tính theo công thức `0,3 × xóa + 1,0 × thêm + 0,5 × sửa`. Giảm khoảng 50% chi phí trên A không có nghĩa là thời gian làm bài giảm một nửa.
- Nhãn sửa tay được dùng làm mốc so sánh. Nếu còn box thừa, thiếu hoặc chỉnh chưa sát thì kết quả đo cũng bị ảnh hưởng.
