# Báo cáo Day 14 — Đặng Anh Tuyên — 2A202603039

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

- Tham số đã đổi trong `best_config.json`: `score_thr` từ `0.1` lên `0.5`; `min_points` giữ nguyên `0`. Đây là cấu hình có chi phí thấp nhất trong 15 cấu hình đã thử trên tập A; các mức `min_points=0,5,10` cùng đạt 17,2 khi `score_thr=0.5`.
- Kết quả leave-one-out:

```text
s01f59: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 8.2 (tốt nhất có thể 8.2)
s03f31: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.7 (tốt nhất có thể 3.7)
s05f48: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 5.3 (tốt nhất có thể 5.3)
```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_039/compare/s01f59.jpg)

- Chi phí trên tập A giảm từ 34,5 xuống 17,2, tương đương khoảng 50,1% theo công thức của bài (script làm tròn khi hiển thị phần trăm).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_039/frames_B.txt --config d14_039/best_config.json --gt d14_039/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
