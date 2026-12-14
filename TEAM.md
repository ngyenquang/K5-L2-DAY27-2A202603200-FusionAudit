# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): 2A202603200
- Lớp / Level: L2
- Nhánh thực hiện: A
- Repo nhóm: https://github.com/ngyenquang/K5-L2-DAY27-2A202603200-FusionAudit
- Ghi chú quy mô nhóm: nhóm 3 người, coach đã xác nhận cho phép 3–5 người. `labkit` vẫn báo "cần nhóm 4–5 người" ở checkpoint `team`/`submit`; nhóm giữ nguyên labkit và bỏ qua riêng dòng này.

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Nguyễn Văn Quang | 2A202603200 | nguyenvanquang30112k4@gmail.com | P1 | Trưởng guideline + Trưởng QC (`thresholds.yaml`, `qc6.csv`, `decision.md`); CVAT seq01, seq04 |
|   2 | Lê Việt Long     | 2A202603043 | longtk292@gmail.com | P2 | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, `flags_*.csv`, `flags_holdout.csv`, tag `lock-d27`); CVAT seq02, seq05 |
|   3 | Phạm Tiến Phát   | 2A202603063 | s7phatnm@gmail.com | P3 | Trưởng nhật ký + Điều phối (`audit_log.csv`, quỹ 30 lượt, `check_report.md`, giữ giờ, `present.pdf`, `group_report.md`); CVAT seq03 |

*(Nếu nhóm 5 người, thêm dòng `5` với bí danh `P5`, vai trò `Điều phối (giữ giờ, 5 slide)`.)*

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Phân công theo chặng

Mọi lệnh chạy từ gốc repo, dữ liệu giải nén vào `data/`. Thay `<NHOM>` bằng mã nhóm, `<tai-khoan>` bằng tài khoản CVAT của mình. Mật khẩu CVAT nhập khi script hỏi, không ghi vào tệp.

### Trước buổi

| Người | Việc |
| --- | --- |
| P1 Quang | Kiểm repo để public, mời Long và Phát làm collaborator, gửi URL HTTPS: https://github.com/ngyenquang/K5-L2-DAY27-2A202603200-FusionAudit.git |
| Cả 3 | Clone fork; `python -m pip install -r requirements.txt`; `python check_setup.py`; CVAT local `http://localhost:8080` bản ≥ 2.84 (cũ hơn thì `bash scripts/upgrade_cvat.sh <thư-mục-cvat>`) |

### T1 · 0–15′ · Ba nhân chứng

| Người | Việc | Đầu ra |
| --- | --- | --- |
| P1 Quang | Build và push task seq01, seq04 (lệnh dưới). Mở job seq01, frame 0, bật ảnh camera; đọc cho Phát: track xe đỗ, track xe chạy, nhân chứng nào bất đồng | Task CVAT seq01, seq04 |
| P2 Long | Build và push task seq02 | Task CVAT seq02 |
| P3 Phát | Điền mục Thông tin nhóm và mục T1 trong `TEAM.md`. Build và push task seq03. Chạy `python -m labkit --checkpoint team` | `TEAM.md` |

```sh
python scripts/build_cvat_task.py --seq data/sequence_0N --out ../d27-cvat/seq0N.zip
python scripts/push_cvat_labels.py create --seq data/sequence_0N --zip ../d27-cvat/seq0N.zip --group <NHOM> --host http://localhost:8080 --user <tai-khoan>
```

Lượt mở ảnh ở T1 là lượt làm quen, không tính vào quỹ.

### T2 · 15–40′ · Sức khỏe track, chọn ngưỡng

| Người | Việc | Đầu ra |
| --- | --- | --- |
| P2 Long | Chạy `--health` cho 01..04 và copy template ngưỡng (lệnh dưới). Với mỗi cột `speed_ms, size_cv, max_yaw_jump_deg, median_residual_px`: báo cho Quang trung vị và 2–3 giá trị lớn nhất trên cả 4 sequence | `ket-qua/track_health_01..04.csv` |
| P1 Quang | Đặt 6 ngưỡng trong `ket-qua/thresholds.yaml`, mỗi ngưỡng một `# lý do:` có số, ví dụ `size_cv: 0.05  # lý do: 38/40 track < 0.02, hai track 0.09 và 0.11`. Giữ `calib_deg: 0.5` | `ket-qua/thresholds.yaml` |
| P3 Phát | Copy `templates/audit_log.csv`, `templates/check_report.md` vào `ket-qua/`. Lập bảng đếm quỹ: tổng 30, mỗi sequence ≤ 10, mỗi track ≤ 3. Chạy `python -m labkit --checkpoint thresholds` | Bảng đếm quỹ |

```powershell
foreach ($s in "01","02","03","04") { python -m labkit --health "sequence_$s" }
Copy-Item templates\thresholds.yaml ket-qua\thresholds.yaml
```

### T3 · 40–80′ · Chạy bộ kiểm tra, xác nhận cờ

| Người | Việc | Đầu ra |
| --- | --- | --- |
| P2 Long | Chạy `fusion_checks_l2.py` cho 01..04 (lệnh dưới). Với mỗi luật chọn ≥ 3 cờ (hoặc tất cả nếu ít hơn), gửi danh sách cờ cho máy giữ sequence đó. Xác nhận cờ seq02. Sau mỗi lượt xem, điền `checked=yes` và `correct=yes/no` vào dòng cờ | `ket-qua/flags_01..04.csv` |
| P1 Quang | Xác nhận cờ seq01, seq04. Cờ `calib_step`/`moving_only`: ghi số px lệch của xe đỗ và xe chạy, theo camera | Số px gửi Phát |
| P3 Phát | Xác nhận cờ seq03. Ghi mọi lượt mở ảnh của cả nhóm vào `audit_log.csv` (đủ `track_id`, `reason`, `finding`, `reviewer` = P1/P2/P3). Viết `check_report.md`: precision mỗi luật dạng đúng/đã xem (ví dụ `3/4`); bảng px trung vị xe đỗ / xe chạy theo camera; nhận xét sequence không có cờ | `ket-qua/audit_log.csv`, `ket-qua/check_report.md` |

```powershell
foreach ($s in "01","02","03","04") {
  python scripts/fusion_checks_l2.py --seq "data/sequence_$s" --thresholds ket-qua/thresholds.yaml --out "ket-qua/flags_$s.csv"
}
```

Phân biệt calibration và đồng bộ: calibration thì xe đỗ và xe chạy lệch như nhau, bước nhảy từ một frame rồi giữ; đồng bộ thì xe đỗ khớp, xe chạy lệch tăng theo tốc độ. 0,5° ≈ 9 px tại tâm ảnh.

**Phút 75 · P2 Long khóa ngưỡng** (Quang và Phát không push trong lúc này):

```sh
python -m labkit --checkpoint flags
git add TEAM.md ket-qua
git commit -m "khoa nguong day 27"
git tag lock-d27
git push origin HEAD
git push origin lock-d27
```

### T4 · 80–95′ · Sequence kiểm tra

| Người | Việc | Đầu ra |
| --- | --- | --- |
| P2 Long | Nhận `day27_holdout_seq05.zip`, giải nén vào `data/`. Chạy **một lần**, không sửa ngưỡng (lệnh dưới). Build và push task seq05, xác nhận cờ bằng phần quỹ còn lại | `ket-qua/flags_holdout.csv` |
| P3 Phát | Ghi các lượt mở seq05 vào `audit_log.csv`, báo số lượt còn lại | `ket-qua/audit_log.csv` |
| P1 Quang | Copy `templates/qc6.csv`, `templates/decision.md` vào `ket-qua/`. Nháp `qc6.csv` cho seq01–04 | Nháp `ket-qua/qc6.csv` |

```sh
python scripts/fusion_checks_l2.py --seq data/sequence_05 --thresholds ket-qua/thresholds.yaml --out ket-qua/flags_holdout.csv
python -m labkit --checkpoint holdout
```

### T5 · 95–135′ · Nguyên nhân gốc, QC 6, quyết định, báo cáo

| Người | Việc | Đầu ra |
| --- | --- | --- |
| P1 Quang | Hoàn thiện `qc6.csv` (mỗi dòng một camera × sequence, thêm seq05) và `decision.md` (quyết định ở đơn vị nhỏ nhất: camera từ frame F, một track, hay cả sequence; mọi Hold/Rework có `condition`). Mã gốc: calib → `SNS`; đồng bộ → `SNS`/`PRC`; box ma → `LBL`/`MDL`; size drift, yaw lật, ID swap → `LBL`. Sequence chưa kiểm: `sync_signature=chua_kiem`, `Hold`, có `condition` | `ket-qua/qc6.csv`, `ket-qua/decision.md` |
| P2 Long | Rà tên tệp và cột CSV; `git status --short` không có `data/`, `.zip`, ảnh, mật khẩu. Chạy `python -m labkit --checkpoint submit`, sửa mọi lỗi trừ dòng "cần nhóm 4–5 người" | Checkpoint `submit` sạch |
| P3 Phát | Làm 5 slide, xuất `ket-qua/present.pdf`: (1) ngưỡng và lý do, (2) một cờ đúng và một cờ sai kèm số, (3) calibration hay đồng bộ, (4) kết quả seq05, (5) quyết định và điều kiện. Không dán ảnh dữ liệu. Viết `report/team/group_report.md`, có ghi chú nhóm 3 người | `ket-qua/present.pdf`, `report/team/group_report.md` |
| Cả 3 | Chép `report/team/MSSV_HoTen.md` thành báo cáo cá nhân, điền đủ 3 câu Exit ticket: `2A202603200_NguyenVanQuang.md`, `2A202603043_LeVietLong.md`, `2A202603063_PhamTienPhat.md` | 3 báo cáo cá nhân |

Mỗi người chỉ commit tệp mình phụ trách; `git pull` trước khi push.

### T6 · 135–180′ · Trình bày, nộp LMS

| Người | Việc |
| --- | --- |
| P1 Quang | Trình bày slide 1, 5 |
| P2 Long | Trình bày slide 2, 4 |
| P3 Phát | Trình bày slide 3, dẫn phần chất vấn, giữ giờ (6′ trình bày + 3′ chất vấn) |
| Cả 3 | Mở URL fork ở cửa sổ ẩn danh kiểm tra; mỗi người tự nộp URL fork lên LMS trước hạn GMT+7 |

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: 4 (0,4 m/s; 372 điểm LiDAR trong box)
- Xe chạy track: 7 (13,1 m/s; 380 điểm LiDAR trong box)
- Nhân chứng đang bất đồng (nếu có): không thấy theo số đo; lệch giữa cuboid chiếu và detection 2D của 2 track là 0,8–3,0 px trên cả 3 camera (< 9 px)

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
