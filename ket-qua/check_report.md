# Bảng đúng/sai của bộ kiểm tra · Day 27

> Trạng thái: `sequence_03` đã xác nhận trực quan 4/4 cờ trên CVAT (`5/30` lượt mở ảnh đã ghi vào `ket-qua/audit_log.csv`). Các cờ của `sequence_01` và `sequence_04` đang `[chờ P1 CVAT]` từ P1 Quang (sau khi P1 chốt `ket-qua/thresholds.yaml` và P2 xuất `flags_01..04.csv`).

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | [chờ P1 CVAT] | [chờ P1 CVAT] | [chờ P1 CVAT] | [chờ P1 CVAT] | `cam03`, frame 8–19, `1.10 deg` (xe đỗ ~18.7 px, xe chạy ~20.3 px) |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | `cam05`, frame 0–9, `moving-static 9.7 px` (CVAT f00: `track 7` lệch ~18.4 px, `track 1` đỗ khớp ~3.9 px) |
| size_plausible | sequence_04 | 1 | [chờ P1 CVAT] | [chờ P1 CVAT] | [chờ P1 CVAT] | [chờ P1 CVAT] | `track_id=5`, frame 0–19, `l=9.50 w=1.77 h=1.50` |
| size_drift | sequence_01 | 1 | [chờ P1 CVAT] | [chờ P1 CVAT] | [chờ P1 CVAT] | [chờ P1 CVAT] | `track_id=3`, frame 10–19, `25% vs first frames` (`l`: 4.35 → 5.44 m, `size_cv=0.1111`) |
| yaw_flip | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | `track_id=2`, frame 6–9, `yaw` lật 180° (CVAT f06 `cam01` xác nhận `-3.142 → 0.000 rad`) |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | `track_id=4` và `6`, frame 11–12, `84 m/s` (CVAT f12 `cam01` xác nhận ID swap `x≈23.0 m ↔ 31.5 m`) |
| no_support | sequence_04 | 1 | [chờ P1 CVAT] | [chờ P1 CVAT] | [chờ P1 CVAT] | [chờ P1 CVAT] | `track_id=90`, frame 4–11, `0 pts` trong hộp (`< 10 pts`) |

Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó:
- `sequence_02` có **0 cờ** trên cả 6 luật (`size_cv = 0.0` toàn bộ 10 track, `max_yaw_jump_deg = 0.0`, `max_step_ms <= 13.6 m/s`, số điểm LiDAR trong hộp `336..618 pts`, độ lệch trung vị theo camera chỉ `1.60–2.07 px` ở xe đỗ và `2.31–3.06 px` ở xe chạy). Không cần hạ ngưỡng để ép ra cờ giả trên `sequence_02`; giữ biên an toàn giữa giá trị sạch (`size_cv <= 0.021`, `pts >= 336`, `step_speed <= 14.1 m/s`) và các ca lỗi rõ (`size_cv = 0.1111`, `pts = 0`, `step_speed = 84.5 m/s`).

Phân biệt đồng bộ và calibration:
- **Calibration (`sequence_01`, `cam03`, frame 8–19)**: xe đỗ (`track_id=4,5,6`) lệch trung vị **18.7 px** ở đoạn frame 8–19 (tổng toàn seq `15.84 px`), xe chạy (`track_id=7,8,9,10`) lệch trung vị **20.3 px** ở frame 8–19 (tổng toàn seq `13.28 px`) — cả hai nhóm lệch gần như nhau theo bước nhảy từ frame 8 (`0.17° → 1.16°`), trong khi frame 0–7 chỉ `1.2–3.0 px`.
- **Đồng bộ thời gian (`sequence_03`, `cam05`, frame 0–9)**: xe đỗ (`track_id=1..6`) khớp ảnh với trung vị **2.08 px**, trong khi xe chạy (`track_id=7..10`) lệch trung vị **9.59 px** (riêng frame 0–9 chênh `moving - static = 9.7 px`, ví dụ tại frame 0 xe chạy `track_id=7` lệch `18.4 px`, `track_id=10` lệch `58.3 px` còn xe đỗ chỉ `1.6 px`).

### Bảng độ lệch hình chiếu trung vị (px) xe đỗ / xe chạy theo camera

| Sequence | Camera | Xe đỗ (px trung vị) | Xe chạy (px trung vị) | Nhận xét |
| --- | --- | ---: | ---: | --- |
| sequence_01 | cam01 | 2.41 | 2.01 | Khớp (cả hai nhóm < 3 px) |
| sequence_01 | cam03 | 15.84 | 13.28 | **Lệch calibration từ frame 8–19** (f00–07: 1.2–3.0 px; f08–19: xe đỗ ~18.7 px, xe chạy ~20.3 px) |
| sequence_01 | cam05 | 2.44 | 2.15 | Khớp |
| sequence_02 | cam01 | 1.70 | 2.31 | Khớp (sequence sạch) |
| sequence_02 | cam03 | 1.60 | 3.06 | Khớp (sequence sạch) |
| sequence_02 | cam05 | 2.07 | 2.50 | Khớp (sequence sạch) |
| sequence_03 | cam01 | 2.19 | 1.71 | Khớp |
| sequence_03 | cam03 | 2.05 | 2.23 | Khớp |
| sequence_03 | cam05 | 2.08 | 9.59 | **Lệch đồng bộ** (xe đỗ khớp ~2.1 px, xe chạy lệch cao; f00–09 `moving-static = 9.7 px`) |
| sequence_04 | cam01 | 2.58 | 2.09 | Khớp (lưu ý `track_id=5` đứng yên dài 9.50 m làm kéo đuôi nhẹ ở một số frame) |
| sequence_04 | cam03 | 1.79 | 2.92 | Khớp |
| sequence_04 | cam05 | 3.08 | 2.31 | Khớp |
