# Báo cáo cá nhân — Nguyễn Gia Huy-2A202603215

## 1. Thông tin thành viên

- Họ tên: Nguyễn Gia Huy
- MSSV: 2A202603215
- Email: 26ai.huyng@vinuni.edu.vn
- STT trong nhóm (khớp tên tệp JSON): 1 (`1.json`)
- Khúc phụ trách (frame): 0–4, gồm frame gối 4 với Mai Quang Khải
- Vai trò trong nhóm: Trưởng nhóm

## 2. Phần việc phụ trách

Em phụ trách gán cuboid và tracking trong khúc 0–4, kiểm chéo khúc 4–9 của Mai Quang Khải. Với vai trò trưởng nhóm, em quản lý repo, cập nhật phân công, tổng hợp kết quả kiểm chéo và ghép các tệp Phase 1 bằng script của bài lab.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập hai frame, đối chiếu với các thành viên về số vật, lớp, kích thước và hướng. Tham gia thống nhất cách xử lý vật bị che khuất và các trường hợp khó, ghi nhận kết quả trong sổ quyết định của nhóm.
- **Phase 1 (cuboid):** Gán Shape cho từng frame 0–4, chỉnh hộp theo point cloud và ảnh camera, điền thuộc tính và để trống `gid`. Xuất bản cá nhân, giữ bản gốc trước kiểm chéo và ghép dữ liệu của bốn thành viên thành bản nhóm.
- **Kiểm chéo & sửa lỗi:** Kiểm phần của Khải, phát hiện hai người bị bỏ sót bên trái gần các xe đỗ; cùng nhóm thống nhất bỏ xe bus từng gán Truck. Khải đã cập nhật các mục này. Phần của em được Minh kiểm chéo; các lỗi bỏ sót vật, kích thước, vị trí và cao độ được ghi trong biên bản và xử lý theo kết quả nhóm đã xác nhận. Riêng Car ở frame 4, em thống nhất dùng cuboid trong bản của Khải.
- **Phase 2 (tracking & `gid`):** Merge các Shape của cùng vật trong khúc 0–4 thành 15 Track và điền `gid` theo sổ chung. Cyclist `gid=16` được nối ở frame 3–4; Car `gid=14` chỉ có ở frame 4 trong khúc cá nhân nên giữ Shape và điền `gid`. Đã lưu và xuất kết quả vào `nop_bai/p2/1.json`, đồng thời giữ một bản trong `goc/`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`.
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`.
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`; phân công trong `TEAM.md` và bản ghép Phase 1 tại `nop_bai/p1/nhom.json`.

## 5. Tự đánh giá và bài học rút ra

Em đã hoàn thành phần cuboid và tracking của khúc được giao, đồng thời thực hiện việc tổng hợp của trưởng nhóm. Bản gán ban đầu còn bỏ sót vật và có hộp chưa khít, cho thấy cần kiểm tra kỹ cả camera lẫn ba hình chiếu trước khi chuyển frame. Qua kiểm chéo, em hiểu rõ hơn cách phân biệt Shape với Track và vai trò của `gid` chung khi nối các khúc. Nếu làm lại, em sẽ kiểm tra từng vật theo một thứ tự cố định và đối chiếu frame gối sớm để giảm số lần xuất lại dữ liệu.
