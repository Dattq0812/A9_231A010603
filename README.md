# Lab A9 – Adapter & ListView (Thực đơn quán ăn)

Ứng dụng Android **Thực đơn quán ăn** được xây dựng bằng **Java + XML** nhằm thực hành `ListView`, tự viết `BaseAdapter` áp dụng mẫu **ViewHolder**, xử lý thêm/xóa món, `setEmptyView`, cùng 2 bài nâng cao **NC1 (Tìm kiếm lọc theo tên)** và **NC2 (Đổi màu nền dòng có giá > 45.000 đ)**.

## Thông tin sinh viên
- **Họ và tên:** Trần Quốc Đạt
- **MSSV:** 231A010603
- **Học phần:** INT4211 – Lập trình trên các thiết bị di động (Trường Đại học Văn Hiến)
- **Package name:** `vn.edu.vhu.ltdd.a9listview`

## Tính năng chính
1. **Lớp dữ liệu `MonAn`:** Tách biệt dữ liệu khỏi giao diện, lưu giá bằng `int` (đơn vị đồng) và hỗ trợ hàm `dinhDangGia(int)` (ví dụ: `45000` → `"45.000 đ"`).
2. **`MonAnAdapter` kế thừa `BaseAdapter`:** Cài đặt đầy đủ 4 phương thức (`getCount`, `getItem`, `getItemId`, `getView`) và áp dụng mẫu **ViewHolder** (`setTag`/`getTag`) để tái sử dụng View khi cuộn.
3. **Thao tác trên `ListView`:**
   - Hiển thị 5 món ăn mẫu (ảnh, tên, mô tả, giá).
   - Chạm một dòng → hiện `Toast` tên món.
   - Giữ lâu một dòng → xóa đúng dòng đó và gọi `notifyDataSetChanged()`.
   - Thêm món mới có kiểm tra hợp lệ (không rỗng, giá phải là số nguyên dương).
   - Hiển thị `tvTrong` tự động qua `lvMonAn.setEmptyView(tvTrong)` khi xóa hết danh sách.

## Bài nâng cao đã thực hiện

### NC1: Ô tìm kiếm lọc danh sách theo tên khi đang gõ
- Thêm ô `EditText` (`edtTimKiem`) ở trên `ListView`.
- Sử dụng `danhSachGoc` (lưu toàn bộ món) và `danhSachHienThi` (dữ liệu đưa vào adapter).
- Gắn `TextWatcher` cho `edtTimKiem` để lọc không phân biệt chữ hoa/thường theo tên món ngay khi người dùng gõ, sau đó gọi `adapter.notifyDataSetChanged()`.

### NC2: Đổi màu nền nhạt cho dòng có giá trên 45.000 đ
- Trong `MonAnAdapter.getView()`, đặt màu nền sau khi gán dữ liệu:
  - Nếu `mon.getGia() > 45000`: đổi màu nền sang màu nhạt `#FFF3E0`.
  - Nhánh `else`: **bắt buộc** đặt lại `Color.TRANSPARENT` để tránh bị dính màu sang các dòng khác khi cuộn (tái sử dụng `convertView`).

## Cấu trúc thư mục chính
```text
app/src/main/
├── java/vn/edu/vhu/ltdd/a9listview/
│   ├── MainActivity.java
│   ├── MonAn.java
│   └── MonAnAdapter.java
└── res/
    ├── drawable/
    │   └── mon1.jpg ... mon5.jpg
    ├── layout/
    │   ├── activity_main.xml
    │   └── item_mon_an.xml
    └── values/
        └── strings.xml
```

## Cách chạy & kiểm thử
1. Chép 5 ảnh món ăn (`mon1.jpg` ... `mon5.jpg`, mỗi ảnh < 150 KB, tên chữ thường không dấu) vào `res/drawable/`.
2. Mở project bằng **Android Studio**, chờ Gradle sync hoàn tất và chạy trên máy ảo (API 24+).
3. Mở **Logcat**, lọc theo tag `A9_231A010603` rồi cuộn danh sách lên xuống để kiểm tra số lần inflate (~8–10 lần).
