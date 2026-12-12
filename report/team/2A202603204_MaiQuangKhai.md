# Báo cáo cá nhân — Mai Quang Khải (2A202603204)

## 1. Thông tin thành viên

- Họ tên: Mai Quang Khải
- MSSV: 2A202603204
- Email: 26ai.khaimq@vinuni.edu.vn
- STT trong nhóm (khớp `<số>.json`): 2 (`2.json`)
- Khúc phụ trách (frame): 4–9 (gối frame 4 với STT 1 Nguyễn Gia Huy; gối frame 9 với STT 3 Nguyễn Quốc Khánh)
- Vai trò trong nhóm: Giữ guideline (`QUYET_DINH.md`: ghi nhận ca khó, cách chốt và frame ví dụ)

## 2. Phần việc phụ trách

- Tham gia hiệu chỉnh chung frame 0 và frame 12 cùng cả nhóm, tổng hợp và ghi nhận toàn bộ quy ước/ca khó đã chốt vào `QUYET_DINH.md`.
- **Phase 1 (Cuboid):** Gán cuboid 3D (chế độ `Shape`) cho khúc frame 4–9; xuất bản gốc `nop_bai/p1/goc/2.json` và bản sau sửa `nop_bai/p1/2.json`.
- **Kiểm chéo:** Kiểm chéo khúc frame 9–15 của Nguyễn Quốc Khánh (STT 3) và ghi nhận lỗi vào `KIEM_CHEO.md`; tiếp nhận phản hồi từ Nguyễn Gia Huy (STT 1) cho khúc 4–9 và sửa trong `nop_bai/p1/2.json`, `nop_bai/p2/2.json`.
- **Phase 2 (Tracking & `gid`):** Gộp Track và gán `gid` cho khúc frame 4–9 (nhận `gid` tại frame 4 từ STT 1 Nguyễn Gia Huy, cấp/đăng ký `gid` mới vào `SO_ID.csv` và bàn giao tại frame 9 cho STT 3 Nguyễn Quốc Khánh); xuất `nop_bai/p2/goc/2.json` và `nop_bai/p2/2.json`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và 12 (ban đầu 20 khối/frame), đối chiếu với cả nhóm và tổng hợp các quyết định thống nhất vào `QUYET_DINH.md` (giữ `Van` ranh giới ~40 m, giữ `Car` bị che ở xa theo kích thước thật, bỏ `Pedestrian` quá xa/khó quan sát, bỏ xe bus từng gán `Truck`, thống nhất chuẩn 5 lớp và ngưỡng lệch ≤ 15% / ≤ 15° tại frame gối).
- **Phase 1 (cuboid):** Gán khúc frame 4–9 ở chế độ `Shape`:
  - Bản gốc `nop_bai/p1/goc/2.json` (frame 4–9): **118 khối** (`82 Pedestrian`, `18 Car`, `6 Van`, `6 Truck`, `6 Cyclist`).
  - Bản sau kiểm chéo `nop_bai/p1/2.json` (frame 4–9): **96 khối** (16 khối/frame: `66 Pedestrian`, `18 Car`, `6 Van`, `6 Cyclist`), đồng nhất 100% số lượng vật tại frame gối 4 và 9.
- **Kiểm chéo & sửa lỗi:**
  - Kiểm chéo khúc 9–15 của Nguyễn Quốc Khánh (STT 3), phát hiện và ghi 4 lỗi vào `KIEM_CHEO.md` (1 Pedestrian lệch cụm điểm chỉ còn 1 điểm LiDAR ở frame 9, nhóm Pedestrian dài ~1,04 m gây lệch >15% ở frame 9 và 15, 1 Pedestrian thiếu ở frame 15 và 1 Car lệch hướng >15° ở frame 15); cả 4 mục đã được sửa và xác nhận.
  - Tiếp nhận góp ý từ Nguyễn Gia Huy (STT 1) cho khúc 4–9: bỏ các khối `Truck` (xe bus không thuộc 5 lớp của bài) và bổ sung 2 `Pedestrian` bên trái gần xe đỗ (`gid=1, 2`).
- **Phase 2 (tracking & `gid`):** Gộp thành công **16 Track** (`96` cuboid trên frame 4–9, `0` Shape rời) tương ứng đầy đủ **`gid` `1–16`** trong `SO_ID.csv` (nhận `gid` tại frame 4 từ STT 1 và bàn giao tại frame 9 cho STT 3). Kiểm tra **Color by → Instance** và ghép `tools/ghep.py --track` đạt **0 cảnh báo** tại hai frame gối 4 và 9, **0** lỗi thiếu/trùng/lệch lớp `gid`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- **Tự đánh giá:** Hoàn thành đúng hạn cả Phase 1 và Phase 2 cho khúc 4–9, giữ nguyên vẹn hai bản gốc trong `goc/`, ghi chép đầy đủ sổ quyết định `QUYET_DINH.md` và biên bản kiểm chéo `KIEM_CHEO.md` cho khúc 9–15.
- **Bài học rút ra:** Cần đối chiếu kỹ danh sách lớp chuẩn (`Van` vs `Truck`/bus) và ngưỡng camera/40 m ngay từ bước hiệu chỉnh frame 0 và 12 để tránh phải xóa/sửa hàng loạt ở các frame sau; đồng thời kiểm tra kích thước `Pedestrian` đồng đều giữa các thành viên tại frame gối để giảm cảnh báo chênh lệch trên 15%.
