# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | Nguyễn Gia Huy (1) → Mai Quang Khải (2) | 4–9; hiệu chỉnh 0 và 12 | Hai Pedestrian bên trái, gần các xe đang đỗ | Bỏ sót cuboid của hai người trong bản ban đầu. | Đã sửa và xác nhận: Khải bổ sung hai cuboid Pedestrian ở mỗi frame 0, 4–9 và 12. |
| Phase 1 | Nguyễn Gia Huy (1) → Mai Quang Khải (2) | 4–9; hiệu chỉnh 0 và 12 | Xe bus phía trước, ban đầu gán Truck | Nhóm xác định xe là bus, không thuộc bộ lớp áp dụng cho bài; thống nhất không gán. | Đã sửa và xác nhận: Khải bỏ các cuboid từng gán Truck; bản sửa không còn cuboid lớp Truck. |
| Phase 1 | Mai Quang Khải (2) → Nguyễn Quốc Khánh (3) | 9 | Pedestrian `(21.8, -9.3)` | Cuboid lệch khỏi cụm điểm LiDAR; trong khối chỉ có 1 điểm. | Đã sửa và xác nhận. |
| Phase 1 | Mai Quang Khải (2) → Nguyễn Quốc Khánh (3) | 9–15 | Các Pedestrian vùng `(14.3–15.1, -5.2 đến -8.3)` | Chiều dài cuboid khoảng `1.04 m`, quá lớn so với kích thước tham khảo `0.6 × 0.6 × 1.75 m`; lệch trên 15% tại frame gối 9 và 15. | Đã sửa và xác nhận. |
| Phase 1 | Mai Quang Khải (2) → Nguyễn Quốc Khánh (3) | 15 | Pedestrian `(24.6, 8.3)` | Chỉ bản của Khánh có cuboid tại frame gối 15; chưa khớp với bản của Minh. | Đã sửa và xác nhận. |
| Phase 1 | Mai Quang Khải (2) → Nguyễn Quốc Khánh (3) | 15 | Car `(15.5, 5.9)` | Hướng cuboid lệch trên 15° giữa bản của Khánh và Minh tại frame gối 15. | Đã xác minh và sửa: hướng bản của Khánh khớp bản của Khải, khoảng 0°; Minh đã chỉnh hướng và kết quả đã được xác nhận. |
| Phase 1 | Nguyễn Quốc Khánh (3) → Đoàn Quang Minh (4) | 16–21 | Pedestrian | Thiếu cuboid Pedestrian trong các frame 16–21. | Đã sửa và xác nhận: Minh bổ sung người thứ hai ở frame 15–20; tại frame 21 không có điểm LiDAR ở vị trí này. |
| Phase 1 | Nguyễn Quốc Khánh (3) → Đoàn Quang Minh (4) | 19–24 | Car `(15.5, 6.3)` | Hướng mũi cuboid lệch trong các frame 19–24. | Đã sửa và xác nhận: Minh chỉnh hướng Car về khoảng 0° trên toàn khúc 15–24. |
| Phase 1 | Nguyễn Quốc Khánh (3) → Đoàn Quang Minh (4) | 15–24 | Nhóm 5 Pedestrian đứng sát nhau | Các cuboid bị dính hoặc chồng nhau ở những frame trước; đến frame 24 mới tách ra. | Đã sửa và xác nhận: Minh tách hai khối ở frame 24; frame 22 còn chạm nhẹ dưới `0.1 m` do hai người đứng sát nhau. |
| Phase 1 | Đoàn Quang Minh (4) → Nguyễn Gia Huy (1) | 0–2 | Cyclist `(29.6 đến 27.5, 4.2)` | Thiếu cuboid dù thấy rõ trong ảnh camera và đủ điểm LiDAR; cuboid chỉ bắt đầu từ frame 3. | Đã sửa và xác nhận. |
| Phase 1 | Đoàn Quang Minh (4) → Nguyễn Gia Huy (1) | 0–3 | Car `(32.4, 6.2)` | Thiếu cuboid dù quyết định số 2 trong QUYET_DINH.md đã chốt giữ xe này; frame 4 đã được bổ sung. | Đã sửa và xác nhận: bổ sung cuboid tại frame 0–3; frame 4 đã bổ sung trước đó. |
| Phase 1 | Đoàn Quang Minh (4) → Nguyễn Gia Huy (1) | 0–4 | Car `(24.5, 6.2)` | Cuboid dài `5.26 m`, thừa khoảng `1 m` ở đầu xe; chiều dài xe được người kiểm ước lượng khoảng `4.2–4.4 m`. | Đã sửa và xác nhận. |
| Phase 1 | Đoàn Quang Minh (4) → Nguyễn Gia Huy (1) | 4 | Pedestrian `(20.8, -9.1)` | Người bị nhóm 5 người che khuất; trong cuboid chỉ còn 4 điểm LiDAR, dưới ngưỡng 10 điểm; người kiểm đề nghị xóa cuboid tại frame này. | Đã sửa và xác nhận. |
| Phase 1 | Đoàn Quang Minh (4) → Nguyễn Gia Huy (1) | 3 | Pedestrian `(34.9, -4.7)` | Cuboid lệch khoảng `0.25 m` về phía cảm biến và chỉ dài `0.35 m`, bao được 8 điểm LiDAR. | Đã sửa và xác nhận. |
| Phase 1 | Đoàn Quang Minh (4) → Nguyễn Gia Huy (1) | 0–4 | Hai Pedestrian vùng `(21–22, 8.0–8.7)` | Đáy cuboid lơ lửng và thay đổi giữa các frame; khối quá mỏng (`0.35 m`) và thấp (`1.51–1.55 m`). | Đã sửa và xác nhận. |
| Phase 1 | Đoàn Quang Minh (4) → Nguyễn Gia Huy (1) | 0–4 | Car `(15.7, 6.1)` | Đáy cuboid cao hơn mặt đường khoảng `0.1–0.15 m`; chiều cao `1.30 m` hơi thấp so với xe. | Đã sửa và xác nhận. |
| Phase 1 | Đoàn Quang Minh (4) → Nguyễn Gia Huy (1) | 0–4 | Nhóm 5 Pedestrian vùng `(11–13, -5 đến -8)` | Kích thước cùng một người không ổn định giữa các frame; ví dụ người ở `y ≈ -7.5` có chiều dài lần lượt `0.76 / 0.85 / 0.51 / 0.73 / 0.73 m`. | Đã sửa và xác nhận. |
