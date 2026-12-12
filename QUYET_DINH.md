# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 0, Van `(41.0, 3.3)` | Xe Van nằm sát ngưỡng 40 m (77 điểm LiDAR, thấy trong ảnh camera và tiến gần vào 30,5 m ở frame 12) có giữ cuboid không? | **Giữ cuboid** cho xe Van ở ranh giới xa khi thấy rõ trong ảnh camera và đủ ≥ 10 điểm LiDAR, giúp đồng nhất số vật và giữ liền mạch Track sang các frame sau. | Mai Quang Khải (2) |
| 2 | Frame 0 & 12, Car `(32.4, 6.2)` | Xe Car ở xa, bị che một phần (`occlusion = 1`, 18 điểm ở frame 0) có giữ cuboid và giữ nguyên kích thước thật không? | **Giữ cuboid** cho xe Car; vẽ theo kích thước thật tham chiếu từ frame thấy rõ nhất (~4,6 × 1,75 × 1,5 m), không co khối theo đám điểm và đánh dấu `occlusion = 1`. | Mai Quang Khải (2) |
| 3 | Frame 0 & 12, Pedestrian ở xa | Người đi bộ ở quá xa (vùng rìa xa / khó quan sát rõ trong ảnh camera, ít điểm LiDAR) có gán không? | **Bỏ (không gán)** các Pedestrian ở quá xa; chỉ gán người đi bộ quan sát rõ trong ảnh camera, nằm trong phạm vi 40 m và có đủ ≥ 10 điểm LiDAR. | Mai Quang Khải (2) |
| 4 | Frame 0 & 12, toàn bộ vật | Chuẩn hóa kích thước, hướng và phân lớp giữa 4 thành viên trước khi chia khúc Phase 1. | Dùng đúng 5 lớp trong `GUIDELINE.md` (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`), ôm sát thân vật, đáy chạm mặt đường; thống nhất sai lệch tại frame gối (4, 9, 15) không quá 15% kích thước và 15° hướng. | Mai Quang Khải (2) |
| 5 | Chuỗi frame, Truck | Khối Truck không nhận diện rõ lớp ("unrecognizable class") trong ảnh camera/point cloud có giữ cuboid không? | **Bỏ (xóa cuboid Truck)** do không nhận diện rõ lớp ("unrecognizable class") để tránh gán sai lớp và giữ thống nhất toàn nhóm. | Mai Quang Khải (2) |

