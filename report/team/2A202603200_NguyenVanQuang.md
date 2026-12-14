# Báo cáo cá nhân — NguyenVanQuang-2A202603200

## 1. Thông tin thành viên

- Họ tên: Nguyễn Văn Quang
- MSSV: `2A202603200`
- Email: `nguyenvanquang30112k4@gmail.com`
- Bí danh & vai trò trong nhóm: `P1` — Trưởng guideline + Trưởng QC (`thresholds.yaml`, `qc6.csv`, `decision.md`; phụ trách `seq01`, `seq04`).

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Đề xuất toàn bộ 6 ngưỡng trong `ket-qua/thresholds.yaml` dựa trên phân bố 41 track của `track_health_01..04.csv`, tiêu biểu là `size_cv: 0.05` (vì `38/41` track có `size_cv = 0.0`, `2` track là `0.021` và `1` track lệch là `0.111`), `no_support_frames: 3` (`40/41` track luôn `≥ 336` điểm LiDAR, `1` track `0` điểm suốt `8` frame) và giữ nguyên `calib_deg: 0.5`.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_01` / frame `10` (so với mốc frame `6`) / `track_id = 4` (xe đỗ) và `track_id = 7` (xe chạy) / `cam03` — cờ `calib_step` (`1.10 deg`) **Đúng**. Trong 3D cả hai cuboid vẫn ôm khít điểm LiDAR, nhưng khi chiếu lên ảnh `cam03` từ frame `8` trở đi thì xe đỗ lệch `19.8 px` và xe chạy lệch `20.5 px` cùng biên độ và hướng, khẳng định lỗi calibration (`SNS`).
- Một lần đổi ý khi thấy số liệu mới: Ban đầu dự định đặt `moving_px = 3.5 px` và `size_cv = 0.015` để bắt nhạy hơn, nhưng khi kiểm phân bố trên `sequence_02` sạch và 11/12 cặp camera×sequence sạch thấy chênh xe chạy–xe đỗ bình thường lên tới `4.5 px` và 2 track có `size_cv = 0.021`, nên đổi sang `moving_px: 5.0` và `size_cv: 0.05` để loại bỏ hoàn toàn báo giả.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So sánh đồng thời độ lệch hình chiếu của **xe đỗ** và **xe chạy** trên cùng camera: lỗi calibration làm cả xe đỗ và xe chạy lệch gần như bằng nhau theo một bước nhảy theo frame (`seq01 cam03` f10: `19.8 px` vs `20.5 px`), còn lỗi đồng bộ giữ xe đỗ khớp chuẩn (`~1.7–2.1 px`) và chỉ làm xe chạy lệch tăng theo tốc độ (`seq03 cam05`).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `ket-qua/thresholds.yaml`: đủ 6 ngưỡng kèm `# lý do:` định lượng và `calib_deg: 0.5`.
  - `ket-qua/audit_log.csv`: 7 lượt mở ảnh của `P1` (dòng 2–6 cho `sequence_01`, dòng 14–15 cho `sequence_04`).
  - `ket-qua/qc6.csv`: toàn bộ 15 dòng `sequence_01..05 × cam01/cam03/cam05` kèm `main_root_cause`, `verdict` và `condition`.
  - `ket-qua/decision.md`: bảng quyết định theo đơn vị nhỏ nhất (`cam03` f8–19, `track 3` f10–19, `track 5` f0–19, `track 90` f4–11, `sequence_05` Hold).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nằm ở **đồng bộ thời gian (time-synchronization)** giữa camera và LiDAR/nhãn 3D, vì xe đỗ đứng yên nên lệch thời gian `Δt` không làm thay đổi vị trí (`Δx = v·Δt = 0`), còn xe chạy di chuyển thêm quãng đường `v·Δt` khiến hình chiếu bị trượt theo hướng chạy. Mã nguyên nhân là **`SNS`** (cảm biến/đồng bộ phần cứng) hoặc **`PRC`** (quy trình gán nhãn thời gian/xử lý dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Vì `sequence_05` là tập kiểm tra độc lập (hold-out) dùng để đánh giá khả năng tổng quát hóa của bộ ngưỡng. Nếu chỉnh ngưỡng sau khi đã thấy kết quả `sequence_05`, bộ kiểm tra bị quá khớp (overfitting/data leakage) vào lỗi riêng của tập kiểm tra, làm mất tính khách quan của precision/recall khi nghiệm thu.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là: (a) **Hoán đổi ID (ID swap)** hoặc nối nhầm track qua hai xe khác nhau ở hai frame liên tiếp (`LBL`/`PRC`), và (b) **Lỗi dịch vị trí cuboid / box ma nhảy cóc** trong một frame (`LBL`/`MDL`). Một lượt mở ảnh/LiDAR tại đúng frame xảy ra bước nhảy (kèm quan sát hai track lân cận trong cùng frame) sẽ cho thấy ngay có hai xe đổi nhãn `track_id` cho nhau (như `track 4` và `track 6` ở `seq03` f11–12) hay chỉ một box bị kéo lệch khỏi cụm điểm LiDAR của chính xe đó.
