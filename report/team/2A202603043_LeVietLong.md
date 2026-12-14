# Báo cáo cá nhân — LeVietLong-2A202603043

## 1. Thông tin thành viên

- Họ tên: Lê Việt Long
- MSSV: `2A202603043`
- Email: `longtk292@gmail.com`
- Bí danh & vai trò trong nhóm: `P2` — Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, `flags_*.csv`, `flags_holdout.csv`, tag `lock-d27`; phụ trách `seq02`, `seq05`).

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Đề xuất và kiểm tra `v_max_car_ms: 50` m/s (dựa trên `track_health_01..04.csv`: bước di chuyển bình thường tối đa `14.1 m/s`, còn 2 bước nhảy bất thường đạt `84 m/s`) và `moving_speed_ms: 1.0` m/s (xe đỗ nằm trong `0.36–0.75 m/s`, xe chạy `6.8–13.4 m/s`, khoảng trống giữa `0.75` và `6.7 m/s` tách biệt hoàn toàn).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): Phụ trách kiểm tra `sequence_02` (có `0` cờ báo) tại `cam03` frame `5` cho `track_id = 4` (xe đỗ, `2.0 px`) và `track_id = 7` (xe chạy, `4.8 px`) — xác nhận `sequence_02` sạch hoàn toàn, bộ kiểm tra không bỏ sót lỗi và ngưỡng `moving_px: 5.0` không bắt nhầm nhiễu `4.8 px`.
- Một lần đổi ý khi thấy số liệu mới: Ban đầu khi thấy `sequence_02` có `0` cờ ở lần chạy đầu, tôi nghi ngại ngưỡng `moving_px` có thể đang quá lỏng; nhưng sau khi đối chiếu trực tiếp trung vị và max chênh lệch xe chạy–xe đỗ trên từng frame (`≤ 4.5 px` ở 11/12 cặp sạch, so với `6.1–13.8 px` ở `seq03 cam05`) và hậu kiểm 2 lượt trên CVAT, tôi đồng ý giữ `moving_px: 5.0` thay vì hạ xuống.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: Nhìn độ lệch của nhóm **xe đỗ** (`speed_ms < 1.0`): nếu xe đỗ cũng lệch gần bằng xe chạy (như `seq01 cam03` f10: `19.8 px` vs `20.5 px`) thì chắc chắn là calibration; nếu xe đỗ vẫn khớp (`~1.6–2.1 px`) mà chỉ xe chạy lệch mạnh (`seq03 cam05`) thì là lỗi đồng bộ.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `ket-qua/track_health_01..04.csv`: chạy `--health` tổng hợp chỉ số 41 track trên 4 sequence.
  - `ket-qua/flags_01..04.csv`: chạy `fusion_checks_l2.py` sinh `8` cờ và cập nhật cột `checked=yes, correct=yes` sau đối chiếu.
  - `ket-qua/audit_log.csv`: 2 lượt hậu kiểm `sequence_02` của `P2` (dòng 7–8).
  - `ket-qua/flags_holdout.csv` và kiểm tra `python -m labkit --checkpoint` cho toàn bộ các mốc `team`, `thresholds`, `flags`, `holdout`, `submit`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi ở **đồng bộ thời gian** giữa camera và LiDAR/nhãn 3D vì chỉ đối tượng có vận tốc `v > 0` mới bị dịch chuyển thêm `v·Δt` trong khoảng trễ `Δt`, còn xe đỗ (`v ≈ 0`) vẫn khớp. Mã nguyên nhân: **`SNS`** hoặc **`PRC`**.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Khóa ngưỡng tại `lock-d27` giúp đảm bảo `sequence_05` là bài kiểm tra công bằng, không bị điều chỉnh ngưỡng ngược theo đáp án (data leakage), phản ánh đúng hiệu năng thực tế của bộ ngưỡng khi áp dụng lên dữ liệu mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là **hoán đổi ID (`ID swap`)** giữa hai xe chạy gần nhau hoặc **nhảy vị trí tâm cuboid sai / gộp nhầm box ma** giữa hai frame liên tiếp. Chỉ cần mở 1 lượt tại frame xảy ra bước nhảy (ví dụ `seq03` f12 `cam01` trên `track 4`) để xem vị trí hai xe trên ảnh và điểm LiDAR: nếu thấy hai xe đổi nhãn `track_id` cho nhau thì là ID swap (`LBL`), còn nếu một box nhảy sang chỗ không có xe hoặc lệch hẳn khỏi cụm LiDAR thì là lỗi dịch box (`LBL`/`MDL`).
