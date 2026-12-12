# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: NguyenGiaHuy
- Số thành viên: 4
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Nhóm hiệu chỉnh trên frame 0 và 12 để thống nhất số vật, lớp, kích thước và hướng cuboid trước khi chia khúc. Hồ sơ hiện tại không có số đếm riêng cho các bất đồng ở bước hiệu chỉnh; các trường hợp và cách xử lý được ghi trong `QUYET_DINH.md`.

Mỗi thành viên phụ trách một khúc: Huy 0–4, Khải 4–9, Khánh 9–15 và Minh 15–24. Nhóm kiểm chéo theo vòng Huy → Khải → Khánh → Minh → Huy, giữ nguyên bản gốc trước kiểm chéo và chỉ cập nhật bản làm việc sau khi sửa.

Ở Phase 2, nhóm dùng `SO_ID.csv` để thống nhất `gid`, nối các Shape của cùng vật thành Track và bàn giao ID tại các frame gối 4, 9, 15. Bản ghép hiện có 17 Track, gồm 11 Pedestrian, 4 Car, 1 Van và 1 Cyclist; các `gid` và frame đầu/cuối khớp sổ ID.

## 3. Số liệu bất đồng trước và sau xử lý

Số liệu dưới đây tính theo số dòng cảnh báo của `tools/ghep.py`. Cột sau xử lý ghi kết quả kiểm tra hiện tại, chưa được xem là kết quả hết lỗi.

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 32 | 22 | Chênh lệch kích thước trên 15% |
| Phase 2 (`khac_biet_p2.csv`) | 11 | 11 | Chênh lệch kích thước Pedestrian trên 15% tại frame 15 |

Phase 1 còn 9 cảnh báo tại frame 4, 2 tại frame 9 và 11 tại frame 15. Các mục kiểm chéo trực quan đã được nhóm ghi nhận là đã sửa, nhưng đối chiếu bằng công cụ vẫn phát hiện các chênh lệch trên; báo cáo giữ nguyên số liệu thực tế.

Phase 2 không có cảnh báo tại frame 4 và 9, không có cảnh báo thiếu `gid`, khác `gid`, trùng `gid` trong một frame hoặc một `gid` có nhiều lớp. Còn 11 cảnh báo kích thước của các Pedestrian `gid=1–11` tại frame 15 giữa bản của Khánh và Minh. Nhóm cần đối chiếu và cập nhật bản làm việc trước khi kết luận hoàn tất kiểm chéo Phase 2.

## 4. Ba ca khó nhất

1. **Xe bus phía trước trong khúc của Khải:** Bản ban đầu gán xe là Truck; sau đối chiếu, nhóm thống nhất đây là bus và không thuộc bộ lớp áp dụng cho bài. Khải bỏ các cuboid Truck tương ứng để thống nhất cách gán trong nhóm.
2. **Car ở frame 4, `gid=14`:** Huy chưa gán xe này trong bản đầu, còn Khải có cuboid. Nhóm chốt dùng hộp của Khải cho frame gối. Trong khúc 0–4, vật chỉ có ở frame 4 nên được giữ dạng Shape và điền `gid=14`; khi ghép Phase 2, script nối phần này với Track của các khúc sau. Cách xử lý giúp giữ cùng một ID qua chỗ nối.
3. **Nhóm Pedestrian ở frame gối 15:** Các hộp trong bản của Khánh và Minh khác kích thước, nhất là với những người đứng sát nhau. Nhóm đã ghi nhận việc chỉnh hộp ở Phase 1. Khi ghép Phase 2 vẫn có 11 cảnh báo kích thước, dù `gid` đã khớp; phần này cần hai thành viên đối chiếu lại trên các hình chiếu và camera, chưa ghi nhận là đã xử lý xong.

## 5. Tổng hợp đóng góp

Huy quản lý repo, tổng hợp hồ sơ, ghép dữ liệu và gán khúc 0–4. Khải giữ guideline, ghi ca khó và gán khúc 4–9. Khánh quản lý sổ ID và gán khúc 9–15. Minh phụ trách QC, gán khúc 15–24 và bổ sung Car mới với `gid=17` từ frame 18. Mỗi người đồng thời kiểm khúc của thành viên tiếp theo theo phân công.

Chi tiết nằm trong [TEAM.md](../../TEAM.md) và báo cáo cá nhân của [Huy](2A202603215_NguyenGiaHuy.md), [Khải](2A202603204_MaiQuangKhai.md), [Khánh](2A202603238_NguyenQuocKhanh.md), [Minh](2A202603228_DoanQuangMinh.md).

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Nhóm nên thống nhất kích thước tham chiếu cho từng vật ngay khi hiệu chỉnh, đặc biệt với người đứng sát nhau, và so frame gối trước khi hoàn thiện cả khúc. Cần ghi lại số bất đồng ngay từ lần đối chiếu đầu để theo dõi kết quả sửa. Khi tracking, nên kiểm đồng thời `gid`, kích thước và thời điểm vật xuất hiện; khớp ID chưa đủ để bảo đảm cuboid liền mạch tại chỗ nối.
