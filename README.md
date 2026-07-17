# Xì Dách Scorekeeper Pro (xi_dach)

Ứng dụng **ghi điểm Xì Dách** chạy hoàn toàn trên trình duyệt (1 file `index.html`). Hỗ trợ quản lý người chơi, chọn **Nhà Cái**, nhập kết quả theo từng ván và tự động cộng/trừ điểm lũy kế.

---

## Tính năng nổi bật
- **Quản lý người chơi**: thêm/xóa (xóa được, trừ Nhà Cái hiện tại), sửa nhanh điểm tích lũy.
- **Chọn Nhà Cái** + xoay Nhà Cái.
- **Nhập điểm ván này cho Nhà Con** bằng nút nhanh:
  - Thua x2 / Thua x1 / Hòa / Thắng x1 / **Xì Dách** / Thắng x2
- **Tự động cân bằng Nhà Cái** theo tổng biến động của Nhà Con (có thể bật/tắt).
- **Chốt ván**:
  - Cộng trừ vào điểm tích lũy
  - Hiển thị “biên nhận” chốt ván
  - Ghi **lịch sử theo ván**
- **Lưu trữ bằng localStorage** (mở lại vẫn giữ dữ liệu).
- Toast thông báo + hiệu ứng âm thanh nhẹ (Web Audio API).

---

## Cách chạy
Chỉ cần:
1. Mở file `index.html` bằng trình duyệt (Chrome/Edge/Firefox).
2. Không cần cài đặt thêm.

> Nếu trình duyệt chặn Web Audio do policy, bạn vẫn dùng bình thường (âm thanh chỉ có thể không chạy).

---

## Hướng dẫn sử dụng nhanh
### 1) Thiết lập người chơi
- Ở cột **“Quản Lý Người Chơi”**:
  - Nhập tên vào ô **Thêm Người Chơi Mới** → bấm **Thêm**.
  - Mỗi người có **điểm tích lũy** và **mức cược ván**.

### 2) Chọn Nhà Cái
- Ở danh sách người chơi, bấm **“Chọn Cái”** cho người muốn cầm Cái.
- Bấm **“Chuyển Cái Tiếp”** để xoay sang người khác.

### 3) Nhập kết quả ván
- Ở phần **“Điểm Thắng Thua Của Các Nhà Con”**:
  - Với từng Nhà Con:
    - Dùng nút nhanh (Thua/Thắng/Hòa/Xì Dách) **hoặc** nhập trực tiếp “Điểm ván này”.
    - Hoặc dùng +/- để cộng/giảm theo bước.

- Ở thẻ **Nhà Cái đang thu/trả tiền**:
  - Màn hình hiển thị “Dự kiến biến động ván này của Cái”.
  - Nếu bật **Tự động cân bằng điểm Cái** thì giá trị này tự cập nhật theo tổng Nhà Con.

### 4) Chốt ván & cộng điểm
- Bấm nút **“CHỐT VÁN & CỘNG ĐIỂM”**.
- Ứng dụng sẽ:
  - Cộng `Điểm tích lũy` của mỗi người theo biến động nhập cho ván đó
  - Ghi lịch sử ván (có chi tiết từng Nhà Con)
  - Chuẩn bị sang ván tiếp theo.

### 5) Xem lịch sử
- Bấm **“Lịch sử ván”** ở header để mở modal xem các ván đã chốt.

---

## Auto balance Nhà Cái hoạt động như thế nào?
- Ứng dụng tính:
  - `tổng biến động Nhà Con = (điểm ván này của từng Nhà Con)`
  - `biến động Nhà Cái dự kiến = - tổng biến động Nhà Con`

Nếu bạn **tắt** auto balance:
- Cái sẽ hiển thị trạng thái “Tự nhập tay” (không tự cân bằng theo Nhà Con).

---

## Reset & dữ liệu
- **Reset Điểm** (header):
  - Xóa lịch sử ván
  - Đặt tất cả điểm tích lũy của người chơi về **0**
- Dữ liệu được lưu tại **localStorage** với các khóa nội bộ.

---

## Ghi chú
- Project hiện là **single-page app** (không có build tool).
- UI sử dụng **Tailwind CSS CDN** và **FontAwesome CDN**.

---

## Tác giả
Thiết kế dành cho sòng bài gia đình ♥

