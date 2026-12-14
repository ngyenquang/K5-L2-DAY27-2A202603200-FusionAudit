# Bảng đúng/sai của bộ kiểm tra · Day 27

> Trạng thái: đã xác nhận **8/8 cờ đúng** trên CVAT (`14/30` lượt mở ảnh trong `ket-qua/audit_log.csv`: `seq01` 5 lượt `P1`, `seq02` 2 lượt `P2`, `seq03` 5 lượt `P3`, `seq04` 2 lượt `P1`; giữ `16` lượt cho `sequence_05`). Toàn bộ 8 dòng trong `ket-qua/flags_01..04.csv` đã điền `checked=yes`, `correct=yes`.

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | `cam03` f8–19 (`1.10 deg`): tại f10 xe đỗ `track 4` lệch `19.8 px`, xe chạy `track 7` lệch `20.5 px` (f6 chỉ `1.1 px`) |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | `cam05` f0–9 (`moving-static 9.7 px`): CVAT f00 `track 7` lệch `~18.4 px` (khớp `cam01/03`), `track 1` đỗ khớp `~3.9 px` |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | `track_id=5` f0–19 (`l=9.50 w=1.77 h=1.50`): cuboid dài gấp đôi cụm điểm LiDAR xe thật (`4.77 m`) |
| size_drift | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | `track_id=3` f10–19 (`25% vs first frames`): `l` phình từ `4.35 → 5.44 m`, thừa khỏi cụm LiDAR `4.35 m` trên `cam05` |
| yaw_flip (trong size_drift) | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | `track_id=2` f6–9: CVAT f06 `cam01` xác nhận `yaw` lật `180°` (`-180° → 0°`) rồi quay lại ở f10 |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | `track_id=4` và `6` f11–12 (`84 m/s`): CVAT f12 `cam01` xác nhận hoán đổi ID giữa `x≈23.0 m` và `x≈31.5 m` |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | `track_id=90` f4–11: `0` điểm LiDAR trong hộp suốt 8 frame, vùng chiếu trên `cam05` trống (box ma `LBL`/`MDL`) |
| **Tổng cộng** | **01–04** | **8** | **8** | **8** | **0** | **8/8** | Xác nhận 100% cờ báo; dùng `14/30` lượt mở ảnh (dành `16` lượt cho `sequence_05`) |

## Sequence sạch và điều chỉnh ngưỡng

- **Sequence sạch (`sequence_02`):** `0` cờ báo trên cả 3 camera (`cam01`, `cam03`, `cam05`) và toàn bộ 10 track (`size_cv = 0.0`, `max_yaw_jump_deg = 0.0`, `336–618` điểm LiDAR/box). P2 hậu kiểm 2 lượt trên `cam03` f5: xe đỗ `track 4` lệch `2.0 px`, xe chạy `track 7` lệch `4.8 px` — xác nhận sạch hoàn toàn.
- **Ngưỡng đã chỉnh theo phân bố 41 track & `sequence_02` (khớp `ket-qua/thresholds.yaml`):**
  - Chênh `moving - static` từng frame ở `11/12` cặp `camera × sequence` sạch lên tối đa `4.5 px`, trong khi `sequence_03 cam05` có trung vị `6.1 px` (tối đa `13.8 px`). Nhóm chốt **`moving_px: 5.0`** để không bắt nhầm nhiễu `≤ 4.5 px` trên `sequence_02` mà vẫn bắt trọn lỗi đồng bộ `sequence_03 cam05`.
  - Hai track swap (`sequence_03 track 4, 6`) có `size_cv = 0.021`; giữ **`size_cv: 0.05`** giúp loại dao động nhỏ `0.021` và tách rõ `sequence_01 track 3` (`0.1111`).

## Phân biệt đồng bộ và calibration

- **Lỗi calibration (`sequence_01`, `cam03`, frame 8–19):** Trước f8, tại f6 xe đỗ `track 4` lệch `1.1 px` và xe chạy `track 7` lệch `2.2 px`. Từ f8 trở đi, tại f10 xe đỗ `track 4` nhảy lên **`19.8 px`** và xe chạy `track 7` nhảy lên **`20.5 px`** — cả xe đỗ lẫn xe chạy lệch cùng chiều và biên độ (`1.10 deg`, trung vị f8–19 xe đỗ `18.7 px`, xe chạy `20.3 px`), khẳng định lỗi **`SNS`**.
- **Lỗi đồng bộ thời gian (`sequence_03`, `cam05`, frame 0–19):** Xe đỗ khớp ảnh (`2.08 px` toàn seq; tại f00 `track 1` `~3.9 px`), trong khi xe chạy lệch mạnh theo vận tốc và khoảng cách (`9.59 px` toàn seq; f00 `track 7` `~18.4 px`, `track 10` `~58.3 px`; f0–9 `moving-static = 9.7 px`), khẳng định lỗi **`SNS`/`PRC`**.

## Bảng độ lệch trung vị xe đỗ / xe chạy theo từng camera (px)

| Sequence | Camera | Đoạn frame | Xe đỗ (px trung vị) | Xe chạy (px trung vị) | Kết luận |
| --- | --- | --- | ---: | ---: | --- |
| sequence_01 | cam01 | f0–19 | 2.41 | 2.01 | Khớp chuẩn |
| sequence_01 | cam03 | f0–7 | 1.4 | 2.9 | Khớp chuẩn |
| sequence_01 | cam03 | f8–19 | **18.7** | **20.3** | **Lệch calibration từ f8 (`SNS`)** |
| sequence_01 | cam05 | f0–19 | 2.44 | 2.15 | Khớp chuẩn |
| sequence_02 | cam01 | f0–19 | 1.70 | 2.31 | Khớp chuẩn (sequence sạch) |
| sequence_02 | cam03 | f0–19 | 1.60 | 3.06 | Khớp chuẩn (sequence sạch) |
| sequence_02 | cam05 | f0–19 | 2.07 | 2.50 | Khớp chuẩn (sequence sạch) |
| sequence_03 | cam01 | f0–19 | 2.19 | 1.71 | Khớp chuẩn (nhưng có lỗi nhãn `track 2, 4, 6`) |
| sequence_03 | cam03 | f0–19 | 2.05 | 2.23 | Khớp chuẩn |
| sequence_03 | cam05 | f0–9 | 1.9 | **12.5** | **Lệch đồng bộ (`SNS`/`PRC`, `moving-static 9.7 px`)** |
| sequence_03 | cam05 | f10–19 | 2.1 | **5.0** *(track 8: 47.9–118.5)* | Lệch đồng bộ tiếp diễn f10–19 |
| sequence_04 | cam01 | f0–19 | 2.58 | 2.09 | Khớp chuẩn |
| sequence_04 | cam03 | f0–19 | 1.79 | 2.92 | Khớp chuẩn |
| sequence_04 | cam05 | f0–19 | 3.08 | 2.31 | Khớp chuẩn (nhưng có lỗi nhãn `track 5, 90`) |

Nhánh thực hiện: Nhánh A (kèm bảng phân rã độ lệch trung vị xe đỗ / xe chạy theo từng camera).
