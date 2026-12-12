# Báo cáo cá nhân — Đoàn Quang Minh - 2A202603228

## 1. Thông tin thành viên

- Họ tên: Đoàn Quang Minh
- MSSV: 2A202603228
- Email: 26ai.minhdq6@vinuni.edu.vn
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): 15–24
- Vai trò trong nhóm: QC, quản lý `KIEM_CHEO.md`, kiêm tổng hợp báo cáo nhóm và kiểm hướng/kích thước

## 2. Phần việc phụ trách

- Gán cuboid (Phase 1) và tracking (Phase 2) cho frame 15–24; frame 15 là frame gối với Nguyễn Quốc Khánh.
- Kiểm chéo frame 0–4 của Nguyễn Gia Huy.
- Tổng hợp `report/team/group_report.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** gán 9 khối ở frame 0 và 13 khối ở frame 12. So với nhóm, tôi còn gán thiếu người đi trên vỉa hè.
- **Phase 1 (cuboid):** bản gốc có 148 khối, bản sau kiểm chéo có 153 khối ở frame 15–24. Tôi gán ô tô trước, sau đó đến người đi bộ và người đi xe đạp. Người đi bộ mất nhiều thời gian nhất vì có nhiều người và đứng gần sát nhau.
- **Kiểm chéo & sửa lỗi:**
  - Ghi 8 lỗi ở khúc 0–4 vào `KIEM_CHEO.md`, gồm thiếu Cyclist ở frame 0–2, thiếu Car `(32.4, 6.2)` ở frame 0–3 và Car `(24.5, 6.2)` dài 5,26 m.
  - Sửa lỗi của khúc mình: hướng Car `(15.5, 6.3)` từ 180° về khoảng 0° ở cả 10 frame; bổ sung người thứ hai ở khoảng `(24.5, 8.3)` tại frame 15–20; tách hai Pedestrian chồng nhau ở frame 24.
  - Car `(15.5, 6.3)` bị ngược là do tôi xác định nhầm hướng xe; lỗi được phát hiện khi đối chiếu và kiểm chéo với bản của Khánh.
- **Phase 2 (tracking & `gid`):** 17 Track, `gid` 1–17; cấp mới `gid` 17 (Car, frame 18–24). Tại frame 15, cả 16 `gid` khớp với bản của Khánh. Với nhóm 5 Pedestrian đứng sát nhau, tôi dựa vào vị trí của từng người để gộp đúng Track.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `KIEM_CHEO.md` (kiểm khúc 0–4, sửa khúc 15–24), `QUYET_DINH.md`, `SO_ID.csv` (`gid` 17)

## 5. Tự đánh giá và bài học rút ra

- **Phần làm ổn nhất:** chỉnh kích thước khối. Ở frame 15 có khối người dài tới 0,90 m, ôm thừa ra sau; tôi lấy kích thước ở frame thấy rõ nhất rồi giữ nguyên cho cả Track, khi dán chỉ dời vị trí. Với các xe đang đỗ ở frame 15, tôi so với frame 16 để đặt cho khớp. Ở frame 24, khi tách hai khối chồng nhau, tôi chỉ dời vừa đủ để không chồng sang người bên cạnh.
- **Phần chưa ổn:**
  - Ở frame 23, lúc đầu tôi chỉ nhìn lướt ảnh nên tưởng không thấy hai người bên trái; phóng to mới thấy họ đứng sau chiếc xe tối màu.
  - `gid` 6 hết khối ở frame 22, tôi đặt Outside mà chưa xem lại; khi kiểm tra mới thấy người này bị che chứ không ra khỏi vùng gán.
  - Với `gid` 8 và `gid` 12, lần đầu tôi chưa xem kỹ ảnh nên chưa quyết được `occlusion`, phải xem lại lần nữa.
  - Có lúc tab CVAT vẫn mở bản cũ chưa tải lại, suýt lưu đè lên bản đã sửa; tôi cũng tải nhầm file backup cũ và phải tải lại.
- **Nếu làm lại:** tôi sẽ tải lại trang và lưu trước khi sửa để không lẫn bản cũ. Khi định đặt Outside hay `occlusion`, tôi sẽ phóng to ảnh và đếm điểm trước rồi mới chọn, không đoán.
