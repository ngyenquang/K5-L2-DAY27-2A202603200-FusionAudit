# Báo cáo cá nhân — Phạm Tiến Phát (2A202603063)

## 1. Thông tin thành viên

- Họ tên: Phạm Tiến Phát
- MSSV: 2A202603063
- Email: s7phatnm@gmail.com
- Bí danh & vai trò trong nhóm: P3 — Trưởng nhật ký + Điều phối (`ket-qua/audit_log.csv`, giữ quỹ 30 lượt mở ảnh, `ket-qua/check_report.md`, `ket-qua/present.pdf`, `report/team/group_report.md`; phụ trách CVAT `sequence_03`).

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Đề xuất/đối soát ngưỡng trên phân bố 41 track của `sequence_01..04` và đồng bộ với `ket-qua/thresholds.yaml`: `size_cv: 0.05` (38/41 track = `0.0000`, 2 track swap = `0.021`, tách rõ ngoại lai `sequence_01` track `3` = `0.1111`), `v_max_car_ms: 50` (39/41 track tốc độ từng bước `<= 14.1 m/s`, 2 ca ID swap ở `sequence_03` track `4` & `6` vọt `84.4–84.5 m/s`), `yaw_jump_deg: 120` (40/41 track = `0.0°`, riêng `sequence_03` track `2` nhảy `180.0°`), và chốt `moving_px: 5.0` (11/12 cặp camera × sequence sạch có chênh lớn nhất `<= 4.5 px`, riêng `sequence_03` `cam05` trung vị `6.1 px`, tối đa `13.8 px`, f0–9 chênh `9.7 px`).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): Đã mở kiểm tra trên job `D27-2A202603200-seq03`: tại `sequence_03`, frame `12`, `track_id=4 & 6` trên `cam01` — cờ `implied_speed = 84.4–84.5 m/s` là **đúng** (`2/2`), hai xe đỗ cạnh nhau ở `x≈23.0 m` và `x≈31.5 m` thật sự bị tráo `track_id` cho nhau ở frame 12 (`LBL`). Ngoài ra đã xem xác nhận đúng `moving_only` ở frame `0` `cam05` (`track 7` xe chạy lệch ~18.4 px vs `track 1` xe đỗ khớp ~3.9 px) và `yaw_flip` ở frame `6` `cam01` (`track 2` lật 180°).
- Một lần đổi ý khi thấy số liệu mới: Ban đầu thấy `sequence_03` `track_id=4` và `6` có `size_cv = 0.0208` và `0.0210` (cao hơn các track `0.0000` khác) nên định nghi `size_drift`, nhưng khi kiểm tra chuỗi tọa độ và kích thước frame 11–12 mới thấy hai track giữ nguyên hình dạng xe thật (`l=4.42 m` và `4.48 m`) mà chỉ tráo đổi ID cho nhau ở frame 12 (`84.4–84.5 m/s`), không phải lỗi trôi kích thước.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So sánh độ lệch hình chiếu trung vị giữa **xe đỗ** và **xe chạy** trên cùng một camera: ở `sequence_01` `cam03` (frame 8–19), cả xe đỗ (~18.7 px) và xe chạy (~20.3 px) đều lệch tương đương → **calibration (`calib_step`)**; ngược lại ở `sequence_03` `cam05`, xe đỗ khớp (`2.08 px`) còn xe chạy lệch mạnh (`9.59 px`, chênh `9.7 px` ở frame 0–9) → **đồng bộ thời gian (`moving_only`)**.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/` (`thresholds.yaml`, `audit_log.csv`, `flags_0N.csv`, `qc6.csv`, `decision.md`, `present.pdf`): Đóng gói task CVAT `seq03.zip` (20 frames × 3 cameras); quản lý quỹ `14/30` lượt toàn nhóm trong `ket-qua/audit_log.csv` (trong đó `5` lượt của `P3` tại `sequence_03`, giữ `16/30` lượt cho `sequence_05`); hoàn thiện bảng precision **`8/8`** và bảng px xe đỗ / xe chạy đủ 4 sequence × 3 camera trong `ket-qua/check_report.md`; xuất `ket-qua/present.pdf` (5 slide) và cập nhật `report/team/group_report.md`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng ở **đồng bộ thời gian (time sync)** giữa camera và LiDAR/nhãn; mã nguyên nhân gốc là **`SNS`** (cảm biến/đồng bộ phần cứng) hoặc **`PRC`** (quy trình xử lý, ghép timestamp dữ liệu), vì xe đứng yên không đổi vị trí trong khoảng lệch thời gian `Δt` nên vẫn khớp ảnh, còn xe đang chạy bị dịch chuyển quãng đường `v · Δt` gây lệch hình chiếu theo vận tốc.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để tránh **rò rỉ dữ liệu / quá khớp (data leakage / overfitting)** ngưỡng vào tập kiểm tra (`sequence_05`). Nếu chỉnh ngưỡng sau khi đã xem kết quả trên `sequence_05`, độ chính xác đo được sẽ bị lạc quan giả tạo và không phản ánh đúng khả năng tổng quát hóa của bộ quy tắc kiểm định trên lô dữ liệu mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là: (1) **nhầm/đổi track ID (ID switch)** giữa hai xe khác nhau ở hai frame liên tiếp, hoặc (2) **lỗi gán nhãn vị trí cuboid nhảy vọt** (hoặc lỗi timestamp `Δt` quá nhỏ). Dùng 1 lượt mở ảnh CVAT tại cặp frame chuyển tiếp (kết hợp xem vị trí hộp trên ảnh của frame đó và frame trước): nếu cuboid mang `track_id` cũ đang nằm khớp lên một chiếc xe khác gần đó thì là **ID switch**; nếu cuboid nhảy ra vùng trống hoặc sang vật thể không phải xe đó mà chiếc xe ban đầu vẫn còn nguyên ở vị trí cũ thì là **lỗi vị trí/gán nhãn cuboid**.
