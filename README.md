<div align="center">

<img src="assets/github_social_preview.png" alt="MetaFix Banner" width="100%" />

<br/>

# MetaFix — Chỉnh sửa Metadata, GPS & RAW cho Ảnh · Video Android

**Công cụ sửa EXIF, gắn GPS, đồng bộ ảnh chỉnh App, đổi tên chuẩn 4 hãng & chuyển đổi RAW/HEIC — 100% Offline, Miễn phí, Không nén ảnh.**

[![Phiên bản mới nhất](https://img.shields.io/github/v/release/shiguang73/MetaFix?style=for-the-badge&color=d95712&label=Phi%C3%AAn%20b%E1%BA%A3n%20m%E1%BB%9Bi%20nh%E1%BA%A5t)](https://github.com/shiguang73/MetaFix/releases/latest)
[![Lượt tải](https://img.shields.io/github/downloads/shiguang73/MetaFix/total?style=for-the-badge&color=0e7a4b&label=L%C6%B0%E1%BB%A3t%20t%E1%BA%A3i)](https://github.com/shiguang73/MetaFix/releases/latest)
[![Android](https://img.shields.io/badge/Android-10%2B-3ddc84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/shiguang73/MetaFix/releases/latest)
[![Offline](https://img.shields.io/badge/100%25_Offline-Kh%C3%B4ng_qu%E1%BA%A3ng_c%C3%A1o-191c23?style=for-the-badge)](#cam-kết-riêng-tư--bảo-mật)

<br/>

### 👉 [TẢI XUỐNG FILE APK MỚI NHẤT TẠI ĐÂY (Releases)](https://github.com/shiguang73/MetaFix/releases/latest) 👈

</div>

---

## Ảnh giao diện & Tính năng nổi bật

<div align="center">
  <table>
    <tr>
      <td align="center" width="33%"><img src="assets/01_gps_tagging.png" alt="Gắn GPS Ảnh & Video" width="100%" /></td>
      <td align="center" width="33%"><img src="assets/02_app_sync.png" alt="Đồng bộ Ảnh & Video sửa từ App" width="100%" /></td>
      <td align="center" width="33%"><img src="assets/03_brand_rename.png" alt="Đổi tên chuẩn 4 hãng" width="100%" /></td>
    </tr>
    <tr>
      <td align="center" colspan="3">
        <img src="assets/04_raw_converter.png" alt="Chuyển đổi Image & RAW" width="33%" />
        &nbsp;
        <img src="assets/05_quick_edit_share.png" alt="Sửa nhanh 1 chạm & EXIF ↔ OS" width="33%" />
      </td>
    </tr>
  </table>
</div>

### 1. Gắn tọa độ GPS cho Ảnh & Video
- **4 chế độ gắn nhanh**:
  - **Map**: Dán link `maps.app.goo.gl`, tọa độ thập phân (`Lat, Lon`) hoặc độ-phút-giây (DMS).
  - **File mẫu**: Lấy GPS từ 1 ảnh/video có sẵn rồi gắn hàng loạt.
  - **Nhiều vị trí**: Tạo nhiều nhóm địa điểm theo từng điểm check-in, hỗ trợ chọn dải `A → B`.
  - **Nội suy (±60 phút)**: Tự tìm ảnh có GPS chụp gần nhất để gắn cho các ảnh thiếu vị trí.
- **Hỗ trợ cả Ảnh & Video** (`.jpg`, `.heic`, `.png`, `.webp`, RAW, `.mp4`, `.mov`, `.3gp`, `.m4v`) — không nén lại, không giảm chất lượng, bảo toàn Motion Photo / Live Photo.
- **Phân tán nhẹ tọa độ** (`±5m` / `±15m` / `±35m`) để tránh trùng điểm trên bản đồ nhưng vẫn giữ khớp cặp Live Photo.

### 2. Đồng bộ Ảnh & Video chỉnh từ App (Meitu, Remini, Snow, CapCut...)
- Khắc phục ảnh/video xuất từ app bị mất ngày chụp, mất GPS và nhảy lên đầu thư viện.
- Chép **Ngày chụp gốc (+1s / +2s / +5s tùy chỉnh)** và **tọa độ GPS** (giữ đúng múi giờ gốc) để tệp đã chỉnh nằm ngay cạnh bản gốc.
- Tùy chọn **đổi tên tự động** theo Tiền tố / Hậu tố (`Meitu_20261214_091023.jpg`) hoặc theo chuẩn 4 hãng.

### 3. Đổi tên hàng loạt chuẩn 4 hãng
- Tự đọc ngày chụp gốc và chỉ đổi những tệp đặt sai chuẩn, giữ nguyên đuôi tệp và tự tránh trùng tên:
  - **Samsung**: `yyyymmdd_hhmmss.ext`
  - **OPPO**: `IMGyyyymmddhhmmss.ext` · `VIDyyyymmddhhmmss.ext`
  - **Xiaomi · Redmi · POCO**: `IMG_yyyymmdd_hhmmss.ext` · `VID_...` *(giữ nguyên `MVIMG_`)*
  - **vivo**: `IMG_yyyymmdd_hhmmss.ext` · `VID_yyyymmdd_hhmmss.ext`

### 4. Chuyển đổi Ảnh & RAW
- **Image → JPG**: Chuyển hàng loạt `HEIC`, `PNG`, `WebP` sang `JPG` độ nét cao, giữ nguyên EXIF, GPS và dải màu Display P3.
- **RAW → JPG / HEIC**: Chuyển đổi trực tiếp các file RAW như `DNG`, `ARW`, `CR2`, `NEF`... ngay trên máy, có tùy chọn **Giới hạn 12 MP** để tiết kiệm dung lượng.
- Xuất vào thư mục riêng `Download/MetaFix/`, không ghi đè tệp gốc.

### 5. Sửa nhanh (Share Sheet), Đồng bộ ngày & Hoàn tác
- **Chia sẻ thẳng vào MetaFix** từ Bộ sưu tập / Meitu / Zalo để *Xem & Sửa nhanh*, *Đồng bộ chỉnh app*, *Gắn GPS*, *Chuyển đổi* hoặc *Đổi tên*.
- **Xem & Sửa nhanh**: Sửa tên, sửa ngày chụp (hỗ trợ múi giờ quốc tế), sửa GPS (nút nhanh **TP.HCM**, **Hà Nội**, **File mẫu**), kèm nút **Xóa** riêng cho *Ngày chụp* và *Tọa độ GPS*.
- **Đồng bộ EXIF ↔ OS**: Đồng bộ 2 chiều giữa ngày chụp EXIF và ngày hệ thống của tệp — sửa lỗi sai thứ tự khi chuyển máy mới.
- **Lịch sử phiên & Hoàn tác**: Tự lưu 15 phiên gần nhất để hoàn tác 1 chạm nếu lỡ sửa nhầm (mở ngay sau khi chạy xong hoặc trong nút `(i)` → **Lịch sử phiên**).

---

## Hướng dẫn cài đặt & Cập nhật

### Cài đặt lần đầu
1. Vào trang [**Releases mới nhất**](https://github.com/shiguang73/MetaFix/releases/latest) và tải file **`MetaFix_vX.X.X.apk`**.
2. Mở file `.apk` vừa tải → bật **Cài đặt ứng dụng không xác định** (*Install unknown apps*) nếu Android yêu cầu.
3. Mở MetaFix và cấp quyền truy cập Ảnh & Video. *(Tùy chọn)* Vào nút **`(i)`** → **Quyền nâng cao** để bật *Quản lý phương tiện* (tắt popup hỏi lặp lại) và *Toàn quyền tệp* (ghi video nhanh hơn, cập nhật ngày tệp chính xác 100%).

### Cập nhật ngay trong ứng dụng
- Chạm biểu tượng **`(i)`** ở góc phải màn hình chính → **Kiểm tra cập nhật** → bấm **Cập nhật** để tải và cài đè tự động (không mất dữ liệu).

---

## Cam kết Riêng tư & Bảo mật

- **100% Xử lý Offline**: Toàn bộ ảnh, video, GPS và EXIF xử lý trực tiếp trên máy, không tải tệp lên máy chủ.
- **Không quảng cáo · Không theo dõi · Không thu thập dữ liệu cá nhân**.
- Kết nối mạng chỉ dùng khi bạn chủ động bấm: *(1) Mở link rút gọn Google Maps `maps.app.goo.gl` / tra tên địa điểm* và *(2) Kiểm tra bản cập nhật từ GitHub*.

---

## Báo lỗi & Đề xuất tính năng

Gặp lỗi trên dòng máy cụ thể hoặc muốn đề xuất tính năng mới? Tạo ticket tại mục [**Issues**](https://github.com/shiguang73/MetaFix/issues/new/choose).

<div align="center">
  <sub>Phát triển bởi <strong>ShiGuang</strong> · Hỗ trợ múi giờ quốc tế tự động</sub>
</div>
