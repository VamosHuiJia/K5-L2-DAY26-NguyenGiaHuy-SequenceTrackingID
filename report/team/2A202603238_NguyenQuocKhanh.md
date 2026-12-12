# Báo cáo cá nhân — Nguyễn Quốc Khánh (2A202603238)

## 1. Thông tin thành viên

- Họ tên: Nguyễn Quốc Khánh
- MSSV: 2A202603238
- Email: 26ai.khanhnq3@vinuni.edu.vn
- STT trong nhóm (khớp `<số>.json`): 3 (`3.json`)
- Khúc phụ trách (frame): 9–15 (gối frame 9 với STT 2 Mai Quang Khải; gối frame 15 với STT 4 Đoàn Quang Minh)
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`: quản lý, phối hợp cấp và đối chiếu `gid` toàn nhóm)

## 2. Phần việc phụ trách

- Tham gia hiệu chỉnh chung frame 0 và frame 12 cùng cả nhóm để thống nhất tiêu chuẩn lớp, kích thước, hướng mũi khối và phạm vi gán trước khi chia khúc.
- **Phase 1 (Cuboid):** Gán cuboid 3D (chế độ `Shape`) cho khúc frame 9–15; lưu nguyên bản vào `nop_bai/p1/goc/3.json` và bản cập nhật sau kiểm chéo vào `nop_bai/p1/3.json`.
- **Kiểm chéo:** Kiểm chéo khúc frame 15–24 của Đoàn Quang Minh (STT 4) và ghi nhận các lỗi vào `KIEM_CHEO.md`; tiếp nhận phản hồi từ Mai Quang Khải (STT 2) cho khúc 9–15 và chỉnh sửa lại trên CVAT.
- **Phase 2 (Tracking & `gid`):** Khởi tạo và quản lý `SO_ID.csv` cho toàn nhóm; gộp các khối thành `CUBOID TRACK` và điền `gid` thống nhất cho khúc frame 9–15 (khớp tại frame gối 9 với STT 2 và bàn giao tại frame gối 15 cho STT 4); xuất `nop_bai/p2/goc/3.json` và `nop_bai/p2/3.json`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và frame 12 trên CVAT 2.81.0, đối chiếu cùng nhóm để chốt tiêu chuẩn giữ/bỏ `Pedestrian` ở rìa xa (> 40 m hoặc < 10 điểm LiDAR), giữ kích thước thật cho xe bị che một phần (`occlusion = 1`) và chuẩn hóa hướng mũi cuboid.
- **Phase 1 (cuboid):**
  - Hoàn thành gán bản gốc `nop_bai/p1/goc/3.json` gồm 134 khối (frame 0 hiệu chỉnh và khúc 9–15 với 16 vật/frame: `Car`, `Van`, `Cyclist`, `Pedestrian`), giữ trống `gid`.
  - Sau khi kiểm chéo và đồng thuận ở hai đầu frame gối 9 và 15, cập nhật bản sửa `nop_bai/p1/3.json`, loại bỏ toàn bộ 8 lỗi lệch kích thước tại frame gối 9 với STT 2.
- **Kiểm chéo & sửa lỗi:**
  - Soi trực quan trên `nhom_p1.zip` khúc frame 15–24 của Đoàn Quang Minh (STT 4) và ghi nhận 3 vấn đề vào `KIEM_CHEO.md` (thiếu `Pedestrian` ở frame 16–21, `Car` lệch hướng từ frame 19–24, nhóm 5 `Pedestrian` sát nhau bị chồng khối trước frame 24).
  - Xử lý đầy đủ 4 mục kiểm chéo từ Mai Quang Khải (STT 2) cho khúc 9–15: chỉnh lại vị trí `Pedestrian (21.8, -9.3)` ở frame 9, thu gọn kích thước cụm `Pedestrian` vùng `(14.3..15.1, -5.2..-8.3)` về chuẩn `0.6 × 0.6 × 1.75 m`, đồng bộ `Pedestrian (24.6, 8.3)` và đối chiếu hướng `Car (15.5, 5.9)` tại frame 15 với STT 4.
- **Phase 2 (tracking & `gid`):**
  - Lập bảng `SO_ID.csv` cho 16 vật xuyên suốt chuỗi (`gid` `1–11`: `Pedestrian`, `12–14`: `Car`, `15`: `Van`, `16`: `Cyclist`), phối hợp đồng bộ khi STT 4 bổ sung `gid` `17` ở cuối chuỗi.
  - Gộp hoàn chỉnh `16` Track (`CUBOID TRACK`) liền mạch qua đủ 7 frame `9–15` (không sót shape rời), kiểm tra bằng **Color by → Instance** và đối chiếu khớp `16/16` Track tại frame gối 9 với STT 2 (`0` sai lệch).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv`, `KIEM_CHEO.md`, `QUYET_DINH.md`

## 5. Tự đánh giá và bài học rút ra

- **Tự đánh giá:** Hoàn thành đúng tiến độ cả 2 phase cho khúc 9–15, giữ nguyên bản gốc trong `goc/` trước khi chỉnh sửa, thực hiện nghiêm túc kiểm chéo hai chiều và duy trì `SO_ID.csv` nhất quán giữa các thành viên.
- **Bài học rút ra:** Cần thống nhất kích thước chuẩn cho nhóm `Pedestrian` đứng sát nhau ngay từ bước hiệu chỉnh để tránh chênh lệch > 15% tại frame gối; khi làm Phase 2, việc đặt `gid` theo một sổ ID chung và kiểm tra lại bằng chế độ màu `Instance` giúp phát hiện nhanh các ca đứt Track hoặc nhầm ID ở điểm giao giữa các khúc.
