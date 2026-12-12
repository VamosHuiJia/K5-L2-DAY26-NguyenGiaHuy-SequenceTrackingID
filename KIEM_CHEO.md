# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | Mai Quang Khải (2) → Nguyễn Quốc Khánh (3) | 9 | Pedestrian `(21.8, -9.3)` | Khối lệch khỏi cụm điểm LiDAR (chỉ 1 điểm trong khối) | Đã sửa |
| Phase 1 | Mai Quang Khải (2) → Nguyễn Quốc Khánh (3) | 9–15 | Các Pedestrian vùng `(14.3..15.1, -5.2..-8.3)` | Kích thước chiều dài quá lớn (~`1.04 m` so với chuẩn `0.6 × 0.6 × 1.75 m`), gây lệch >15% ở frame gối 9 và 15 | Đã sửa |
| Phase 1 | Mai Quang Khải (2) → Nguyễn Quốc Khánh (3) | 15 | Pedestrian `(24.6, 8.3)` | Chỉ người 3 gán tại frame gối 15 (chưa khớp với người 4) | Đã sửa |
| Phase 1 | Mai Quang Khải (2) → Nguyễn Quốc Khánh (3) | 15 | Car `(15.5, 5.9)` | Hướng khối lệch >15° so với người 4 tại frame gối 15 | Đã xác minh (hướng Khánh khớp Khải ~0°, đã báo Minh sửa) |
| Phase 1 | Đoàn Quang Minh (4) → Nguyễn Gia Huy (1) | 0–2 | Cyclist `(29.6 → 27.5, 4.2)` | Thiếu cuboid dù thấy rõ trong ảnh và đủ điểm LiDAR; khối chỉ bắt đầu từ frame 3 | Chờ sửa |
| Phase 1 | Đoàn Quang Minh (4) → Nguyễn Gia Huy (1) | 0–3 | Car `(32.4, 6.2)` | Thiếu cuboid (QUYET_DINH.md mục 2 đã chốt giữ xe này); frame 4 đã bổ sung | Chờ sửa |
| Phase 1 | Đoàn Quang Minh (4) → Nguyễn Gia Huy (1) | 0–4 | Car `(24.5, 6.2)` | Khối dài `5.26 m`, thừa khoảng `1 m` ở đầu xe; xe thật dài khoảng `4.2–4.4 m` | Chờ sửa |
| Phase 1 | Đoàn Quang Minh (4) → Nguyễn Gia Huy (1) | 4 | Pedestrian `(20.8, -9.1)` | Người bị nhóm 5 người che, trong khối chỉ còn 4 điểm LiDAR (dưới ngưỡng 10); đề nghị xóa khối ở frame này | Chờ sửa |
| Phase 1 | Đoàn Quang Minh (4) → Nguyễn Gia Huy (1) | 3 | Pedestrian `(34.9, -4.7)` | Khối lệch khoảng `0.25 m` về phía cảm biến và chỉ dài `0.35 m` nên chỉ ôm 8 điểm | Chờ sửa |
| Phase 1 | Đoàn Quang Minh (4) → Nguyễn Gia Huy (1) | 0–4 | Hai Pedestrian `(21–22, 8.0–8.7)` | Đáy khối lơ lửng và thay đổi giữa các frame; khối quá mỏng (`0.35 m`) và thấp (`1.51–1.55 m`) | Chờ sửa |
| Phase 1 | Đoàn Quang Minh (4) → Nguyễn Gia Huy (1) | 0–4 | Car `(15.7, 6.1)` | Đáy khối cao hơn mặt đường khoảng `0.1–0.15 m`; khối cao `1.30 m`, hơi thấp so với xe | Chờ sửa |
| Phase 1 | Đoàn Quang Minh (4) → Nguyễn Gia Huy (1) | 0–4 | Nhóm 5 Pedestrian `(11–13, -5 → -8)` | Kích thước cùng một người không ổn định giữa các frame, ví dụ người ở `y ≈ -7.5` dài `0.76 / 0.85 / 0.51 / 0.73 / 0.73 m` | Chờ sửa |
| Phase 1 | Nguyễn Quốc Khánh (3) → Đoàn Quang Minh (4) | 16–21 | Pedestrian | Thiếu cuboid cho Pedestrian ở các frame 16–21 | Đã sửa: bổ sung người thứ hai ở frame 15–20; frame 21 không có điểm LiDAR tại vị trí này. Chờ Khánh xác nhận |
| Phase 1 | Nguyễn Quốc Khánh (3) → Đoàn Quang Minh (4) | 19–24 | Car | Hướng mũi cuboid bị lệch từ frame 19 đến frame 24 (frame cuối của chuỗi) | Đã sửa: Car `(15.5, 6.3)` quay về ~0° ở cả frame 15–24. Chờ Khánh xác nhận |
| Phase 1 | Nguyễn Quốc Khánh (3) → Đoàn Quang Minh (4) | 15–24 | Nhóm 5 Pedestrian sát nhau | 5 Pedestrian đứng sát nhau bị dính/chồng khối ở các frame trước, đến frame 24 mới tách ra | Đã sửa: tách hai khối ở frame 24; frame 22 còn chạm nhẹ dưới `0.1 m` do đứng sát nhau. Chờ Khánh xác nhận |

## Danh sách đối chiếu tự động Phase 1 cần xác minh

Nguồn: `khac_biet_p1.csv` do `tools/ghep.py` tạo từ các bản cá nhân hiện tại. Lần ghép đầu có 32 dòng: frame 4 có 10, frame 9 có 10, frame 15 có 12. Nguyễn Gia Huy đã xác nhận dùng Car frame 4 theo bản của Khải (mục 1 bên dưới); đã áp dụng quyết định này và ghép lại. Còn 31 chênh lệch cần nhóm xác minh: frame 4 có 9, frame 9 có 10, frame 15 có 12. Các mục còn chờ chưa có kết luận bên nào đúng và chưa ghi nhận thành viên đã kiểm trực quan.

Các cặp bên dưới cần đối chiếu camera và point cloud, thống nhất cách xử lý, rồi chủ khúc tự sửa. Giữ nguyên các bản trong `nop_bai/p1/goc/`. Bản `nop_bai/p1/nhom.json` hiện tại là bản ghép cần rà soát; sau khi xử lý phải ghép và cập nhật lại.

| # | Frame | Cặp cần đối chiếu | Vật / tâm XY (m) | Chênh lệch từ công cụ | Trạng thái |
|---|---|---|---|---|---|
| 1 | 4 | Nguyễn Gia Huy (1) ↔ Mai Quang Khải (2) | Car `(32.4, 6.2)` | chỉ người 2 gán | Đã áp dụng theo quyết định của Nguyễn Gia Huy; xem QUYET_DINH.md mục 6 |
| 2 | 4 | Nguyễn Gia Huy (1) ↔ Mai Quang Khải (2) | Pedestrian `(13.1, -6.0)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 3 | 4 | Nguyễn Gia Huy (1) ↔ Mai Quang Khải (2) | Pedestrian `(34.6, -3.9)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 4 | 4 | Nguyễn Gia Huy (1) ↔ Mai Quang Khải (2) | Pedestrian `(21.9, 8.0)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 5 | 4 | Nguyễn Gia Huy (1) ↔ Mai Quang Khải (2) | Pedestrian `(21.9, 8.6)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 6 | 4 | Nguyễn Gia Huy (1) ↔ Mai Quang Khải (2) | Pedestrian `(12.6, -8.2)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 7 | 4 | Nguyễn Gia Huy (1) ↔ Mai Quang Khải (2) | Pedestrian `(20.8, -9.1)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 8 | 4 | Nguyễn Gia Huy (1) ↔ Mai Quang Khải (2) | Pedestrian `(34.8, -4.7)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 9 | 4 | Nguyễn Gia Huy (1) ↔ Mai Quang Khải (2) | Pedestrian `(34.7, -5.2)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 10 | 4 | Nguyễn Gia Huy (1) ↔ Mai Quang Khải (2) | Pedestrian `(13.2, -6.8)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 11 | 9 | Mai Quang Khải (2) ↔ Nguyễn Quốc Khánh (3) | Pedestrian `(14.7, -6.0)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 12 | 9 | Mai Quang Khải (2) ↔ Nguyễn Quốc Khánh (3) | Pedestrian `(14.8, -7.4)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 13 | 9 | Mai Quang Khải (2) ↔ Nguyễn Quốc Khánh (3) | Pedestrian `(33.1, -5.4)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 14 | 9 | Mai Quang Khải (2) ↔ Nguyễn Quốc Khánh (3) | Pedestrian `(23.2, 8.6)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 15 | 9 | Mai Quang Khải (2) ↔ Nguyễn Quốc Khánh (3) | Pedestrian `(33.0, -3.8)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 16 | 9 | Mai Quang Khải (2) ↔ Nguyễn Quốc Khánh (3) | Pedestrian `(15.1, -5.2)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 17 | 9 | Mai Quang Khải (2) ↔ Nguyễn Quốc Khánh (3) | Pedestrian `(14.3, -8.3)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 18 | 9 | Mai Quang Khải (2) ↔ Nguyễn Quốc Khánh (3) | Pedestrian `(14.8, -6.8)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 19 | 9 | Mai Quang Khải (2) ↔ Nguyễn Quốc Khánh (3) | Pedestrian `(23.1, 7.9)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 20 | 9 | Mai Quang Khải (2) ↔ Nguyễn Quốc Khánh (3) | Pedestrian `(22.0, -9.1)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 21 | 15 | Nguyễn Quốc Khánh (3) ↔ Đoàn Quang Minh (4) | Pedestrian `(24.6, 8.3)` | chỉ người 3 gán | Chờ xác minh trên CVAT |
| 22 | 15 | Nguyễn Quốc Khánh (3) ↔ Đoàn Quang Minh (4) | Pedestrian `(31.1, -4.9)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 23 | 15 | Nguyễn Quốc Khánh (3) ↔ Đoàn Quang Minh (4) | Pedestrian `(16.6, -7.1)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 24 | 15 | Nguyễn Quốc Khánh (3) ↔ Đoàn Quang Minh (4) | Pedestrian `(16.8, -4.9)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 25 | 15 | Nguyễn Quốc Khánh (3) ↔ Đoàn Quang Minh (4) | Pedestrian `(30.8, -3.5)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 26 | 15 | Nguyễn Quốc Khánh (3) ↔ Đoàn Quang Minh (4) | Pedestrian `(16.0, -8.1)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 27 | 15 | Nguyễn Quốc Khánh (3) ↔ Đoàn Quang Minh (4) | Pedestrian `(31.0, -4.3)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 28 | 15 | Nguyễn Quốc Khánh (3) ↔ Đoàn Quang Minh (4) | Pedestrian `(16.5, -6.4)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 29 | 15 | Nguyễn Quốc Khánh (3) ↔ Đoàn Quang Minh (4) | Pedestrian `(16.3, -5.7)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 30 | 15 | Nguyễn Quốc Khánh (3) ↔ Đoàn Quang Minh (4) | Pedestrian `(23.2, -8.8)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 31 | 15 | Nguyễn Quốc Khánh (3) ↔ Đoàn Quang Minh (4) | Pedestrian `(24.5, 8.9)` | kích thước lệch quá 15% | Chờ xác minh trên CVAT |
| 32 | 15 | Nguyễn Quốc Khánh (3) ↔ Đoàn Quang Minh (4) | Car `(15.5, 5.9)` | hướng lệch quá 15 độ | Chờ xác minh trên CVAT |
