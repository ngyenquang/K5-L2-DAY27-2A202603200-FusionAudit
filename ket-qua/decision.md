# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_01 | `cam01` (f0–19), `cam05` (f0–19), `cam03` (f0–7) | **Release** | `cam01` 2.0–2.4 px; `cam05` 2.2–2.4 px; `cam03` f0–7: xe đỗ 1.4 px, xe chạy 2.9 px | Chỉ xuất xưởng sau khi sửa xong cuboid `track 3` (f10–19) |
| sequence_01 | `cam03` từ **frame 8–19** | **Rework** (`SNS`) | `calib_step` 1.10°; tại f10 xe đỗ `track 4` lệch `19.8 px`, xe chạy `track 7` lệch `20.5 px` | Hiệu chuẩn lại ngoại tham số `cam03` từ f8–19 sao cho độ lệch trung vị `< 0.5°` (`< 9 px`) rồi chạy lại `calib_step` |
| sequence_01 | **`track 3`** từ **frame 10–19** | **Rework** (`LBL`) | Chiều dài cuboid phình từ `4.35 m` lên `5.44 m` (`+25%`, `size_cv=0.111`), cụm LiDAR thực dài `4.35 m` | Khóa lại kích thước `track 3` về `(4.35, 1.92, 1.54) m` cho f10–19 và chạy lại `size_drift` |
| sequence_02 | Toàn bộ `cam01, cam03, cam05` (f0–19) | **Release** | `0` cờ báo; độ lệch trung vị xe đỗ `1.6–2.1 px`, xe chạy `2.3–3.1 px`; hậu kiểm `cam03` f5: `2.0 px` & `4.8 px` | Đủ điều kiện bàn giao ngay |
| sequence_03 | `cam01` (f0–19), `cam03` (f0–19) | **Release** | `cam01` 1.7–2.2 px; `cam03` 2.1–2.2 px (sensor sạch) | Chỉ bàn giao sau khi sửa xong nhãn `track 2, 4, 6` |
| sequence_03 | `cam05` toàn chuỗi **frame 0–19** | **Rework** (`SNS`/`PRC`) | Xe đỗ `1.9–2.1 px` (`track 4` f3: `1.7 px`); xe chạy f0–9 lệch trung vị `12.5 px` (`moving-static 9.7 px`); `track 8` f10–15 lệch `47.9–118.5 px` | Bù trễ đồng bộ timestamp cho `cam05` f0–19 để `moving-static < 5.0 px` trên toàn chuỗi |
| sequence_03 | **`track 2`** từ **frame 6–9** | **Rework** (`LBL`) | `yaw` lật `180°` từ `-180°` sang `0°` trong f6–9 rồi quay lại `-180°` ở f10 | Cộng/trừ `180°` cho `track 2` ở f6–9 và kiểm lại `size_drift` (`yaw_flip = 0`) |
| sequence_03 | **`track 4` & `track 6`** từ **frame 12–19** | **Rework** (`LBL`) | Vận tốc suy diễn `84 m/s` tại f11–12: `track 4` nhảy `x=23.03→31.48 m`, `track 6` nhảy ngược `31.54→23.09 m` | Đổi lại đúng `track_id` của `4` và `6` từ f12–19, chạy lại `implied_speed` |
| sequence_04 | `cam01, cam03, cam05` (f0–19, sensor) | **Release** | `cam01` 2.1–2.6 px; `cam03` 1.8–2.9 px; `cam05` 2.3–3.1 px (`0` lỗi sensor) | Bàn giao sau khi xử lý xong nhãn `track 5` và `track 90` |
| sequence_04 | **`track 5`** (**frame 0–19**) | **Rework** (`LBL`) | Cuboid dài `9.50 m` (`size_plausible`), cụm LiDAR thực (~375 điểm) dài `4.77 m` | Co chiều dài cuboid `track 5` về `4.77 m` khớp cụm LiDAR toàn chuỗi f0–19 |
| sequence_04 | **`track 90`** (**frame 4–11**) | **Rework** (`LBL`/`MDL`) | `0` điểm LiDAR trong box suốt 8 frame (`no_support`), vùng chiếu giữa `cam05` không có xe (cách det gần nhất `148.1 px`) | Xóa bỏ box ma `track 90` ở f4–11 (và rà lại ngưỡng lọc pre-label model) |
| sequence_05 | Toàn bộ `cam01, cam03, cam05` (f0–19) | **Hold** (`chua_kiem`) | Chưa nhận gói hold-out `day27_holdout_seq05.zip` | Giải nén `sequence_05` sau khi khóa tag `lock-d27`, chạy `fusion_checks_l2.py` **đúng 1 lần** và dùng `16` lượt mở ảnh còn lại để xác nhận cờ trước khi quyết định |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: ghi rõ cần kiểm gì thêm.
