# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: 2A202603200 (nhóm 3 người được coach xác nhận; giữ nguyên `labkit` và bỏ qua riêng cảnh báo "cần nhóm 4–5 người")
- Nhánh thực hiện: A
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- Bảng ngưỡng đã khóa tại tag `lock-d27` (commit `a8b6807`): xem `ket-qua/thresholds.yaml` (`calib_deg: 0.5`, `calib_min_frames: 3`, `moving_px: 5.0`, `moving_speed_ms: 1.0`, `size_cv: 0.05`, `yaw_jump_deg: 120`, `v_max_car_ms: 50`, `no_support_frames: 3`).
- Bảng đúng/sai bộ kiểm tra và tách calibration vs đồng bộ: xem `ket-qua/check_report.md` (**8/8 cờ đúng**, Precision = `8/8` trên `sequence_01..04`; riêng `sequence_02` sạch với `0` cờ).
  - Calibration (`sequence_01`, `cam03`, frame 8–19): cả xe đỗ (~`18.7 px`, tại f10 `track 4` `19.8 px`) lẫn xe chạy (~`20.3 px`, tại f10 `track 7` `20.5 px`) đều lệch tương đương (`1.10 deg`).
  - Đồng bộ thời gian (`sequence_03`, `cam05`, frame 0–9): xe đỗ khớp (`2.08 px`), xe chạy lệch mạnh (`9.59 px`, chênh `moving - static = 9.7 px`).
- Quỹ lượt mở ảnh đã dùng: `14 / 30` lượt (`seq01`: 5 lượt `P1`, `seq02`: 2 lượt `P2`, `seq03`: 5 lượt `P3`, `seq04`: 2 lượt `P1`; giữ `16` lượt cho `sequence_05` hold-out). Chi tiết ghi trong `ket-qua/audit_log.csv`.

## 3. Kết quả sequence kiểm tra (sequence 05)

Tóm tắt cờ phát hiện trong `ket-qua/flags_holdout.csv` sau tag `lock-d27`:

- Trạng thái hiện tại: P2 Long đã khóa tag `lock-d27` ở commit `a8b6807`; **chờ nhận gói `day27_holdout_seq05.zip` từ coach**. Nhóm cam kết chạy đúng **1 lần duy nhất** bằng `scripts/fusion_checks_l2.py` không sửa ngưỡng, dùng tối đa `16` lượt mở ảnh còn lại để xác nhận cờ và cập nhật kết quả `flags_holdout.csv` vào mục này.

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết trong `ket-qua/qc6.csv` và `ket-qua/decision.md`):

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện mở lại / bàn giao |
| --- | --- | --- | --- | --- |
| `sequence_01` | `cam03` (frame 8–19) | Rework (`SNS`) | `1.10 deg` (`~19–20 px` ở cả xe đỗ lẫn xe chạy; f00–07 chỉ `1.2–3.0 px`) | Hiệu chuẩn lại ngoại tham số `cam03` từ frame 8; chạy lại `calib_step < 0.5 deg` |
| `sequence_01` | `track_id=3` (frame 10–19) | Rework (`LBL`) | `size_cv = 0.1111`, chiều dài `l`: `4.35 → 5.44 m` (+25%) | Sửa lại kích thước cuboid `track_id=3` f10–19 khớp điểm LiDAR (`size_cv <= 0.05`) |
| `sequence_01` | `cam01`, `cam05` (các track còn lại) | Release | `0` cờ; xe đỗ `2.41–2.44 px`, xe chạy `2.01–2.15 px` | Đạt ngưỡng kiểm định lô |
| `sequence_02` | Toàn bộ (`cam01`, `cam03`, `cam05`) | Release | `0` cờ; xe đỗ `1.60–2.07 px`, xe chạy `2.31–3.06 px`, `pts >= 336` | Đạt ngưỡng kiểm định lô |
| `sequence_03` | `cam05` (frame 0–19, trọng tâm 0–9) | Rework (`SNS`/`PRC`) | Xe đỗ `2.08 px` vs xe chạy `9.59 px` (`moving-static 9.7 px` f00–09) | Đồng bộ lại timestamp `cam05` với LiDAR; `moving_only <= 5.0 px` |
| `sequence_03` | `track_id=2` (f06–09) và `track_id=4, 6` (f11–12) | Rework (`LBL`) | `t2` lật yaw `180°`; `t4 & t6` swap ID `84.4–84.5 m/s` (`x=23.0 ↔ 31.5 m`) | Sửa lại hướng yaw `t2` f06–09 và tách đúng ID `t4/t6` từ f12 |
| `sequence_04` | `track_id=5` (f00–19) và `track_id=90` (f04–11) | Rework (`LBL`/`MDL`) | `t5`: `l=9.50 m`, residual `8.5 px`; `t90`: `0 pts` LiDAR suốt 8 frame | Sửa kích thước `t5` về đúng xe thật (`l <= 6.0 m`) và xóa box ma `t90` |
| `sequence_05` | `cam01`, `cam03`, `cam05` | Hold (`chua_kiem`) | Chưa có dữ liệu `sequence_05` | Chạy holdout 1 lần sau `lock-d27`, xác nhận cờ bằng quỹ còn lại trước khi Release/Rework |

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong 3 tệp:
  - `report/team/2A202603200_NguyenVanQuang.md`
  - `report/team/2A202603043_LeVietLong.md`
  - `report/team/2A202603063_PhamTienPhat.md`
- Nhóm thực hiện **Nhánh A**; không nộp phần điểm cộng Xưởng tính năng CVAT.
