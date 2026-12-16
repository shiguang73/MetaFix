<div align="center">

<img src="assets/github_social_preview.png" alt="MetaFix Banner" width="100%" />

<br/>

# MetaFix — Chỉnh sửa Metadata, GPS & RAW cho Ảnh · Video Android

**Công cụ xử lý EXIF, gắn GPS, đồng bộ ảnh chỉnh App, đổi tên chuẩn 4 hãng & chuyển đổi RAW/HEIC siêu tốc — 100% Offline, Miễn phí, Không nén ảnh.**

[![Phiên bản mới nhất](https://img.shields.io/github/v/release/shiguang73/metafix-releases?style=for-the-badge&color=d95712&label=Phi%C3%AAn%20b%E1%BA%A3n%20m%E1%BB%9Bi%20nh%E1%BA%A5t)](https://github.com/shiguang73/metafix-releases/releases/latest)
[![Lượt tải](https://img.shields.io/github/downloads/shiguang73/metafix-releases/total?style=for-the-badge&color=0e7a4b&label=L%C6%B0%E1%BB%A3t%20t%E1%BA%A3i)](https://github.com/shiguang73/metafix-releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-10%2B-3ddc84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/shiguang73/metafix-releases/releases/latest)
[![Offline](https://img.shields.io/badge/100%25_Offline-Kh%C3%B4ng_qu%E1%BA%A3ng_c%C3%A1o-191c23?style=for-the-badge)](#cam-kết-riêng-tư--bảo-mật)

<br/>

### 👉 [TẢI XUỐNG FILE APK MỚI NHẤT TẠI ĐÂY (Releases)](https://github.com/shiguang73/metafix-releases/releases/latest) 👈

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

### 1. Gắn tọa độ GPS chuẩn xác cho cả Ảnh & Video
- **4 chế độ linh hoạt**:
  - **Map**: Dán trực tiếp link `maps.app.goo.gl`, tọa độ thập phân (`Lat, Lon`) hoặc độ-phút-giây (DMS).
  - **File mẫu**: Trích xuất tọa độ GPS từ 1 ảnh/video có sẵn rồi gắn hàng loạt.
  - **Nhiều vị trí**: Tạo nhiều nhóm địa điểm theo từng điểm check-in, hỗ trợ chạm chọn dải `A → B`.
  - **Nội suy (±60 phút)**: Tự động tìm ảnh có GPS chụp gần thời điểm nhất trong khoảng ±60 phút để gắn thay cho ảnh máy ảnh/Zalo thiếu GPS.
- Hỗ trợ **gắn GPS cho Video `.mp4` / `.mov`** trực tiếp vào nguyên tử MP4 — **không re-encode, không giảm chất lượng**.
- Tùy chọn **Phân tán nhẹ tọa độ (±5m / ±15m / ±35m)** để tránh trùng kim trên bản đồ mà vẫn khớp cặp Live Photo / Motion Photo.

### 2. Đồng bộ Ảnh & Video sửa từ App (Meitu, Remini, Snow, CapCut...)
- Sửa triệt để tình trạng ảnh/video xuất từ app chỉnh sửa bị mất EXIF, mất GPS và trôi lên đầu bộ sưu tập.
- Tự chép **Ngày chụp gốc (+1s / +2s / +5s tùy chỉnh theo từng cặp)** để ảnh đã chỉnh luôn nằm ngay sát ảnh gốc.
- Chép trọn **tọa độ GPS gốc** cho cả ảnh & video.
- Tùy chọn **đổi tên gọn đẹp** với Tiền tố / Hậu tố (VD: `Meitu_20261214_091023.jpg`) hoặc theo chuẩn 4 hãng (**Samsung · OPPO · Xiaomi · vivo**).

### 3. Đổi tên hàng loạt chuẩn 4 hãng (Samsung · OPPO · Xiaomi · vivo)
- Quét và đọc ngày chụp gốc (EXIF / Video metadata), tự động lọc chỉ đổi những tệp đặt sai chuẩn:
  - **Samsung**: `yyyymmdd_hhmmss.ext`
  - **OPPO (ColorOS)**: `IMGyyyymmddhhmmss.ext` · `VIDyyyymmddhhmmss.ext`
  - **Xiaomi · Redmi · POCO (HyperOS)**: `IMG_yyyymmdd_hhmmss.ext` · `VID_...` *(giữ nguyên ảnh động `MVIMG_`)*
  - **vivo (Funtouch / OriginOS)**: `IMG_yyyymmdd_hhmmss.ext` · `VID_yyyymmdd_hhmmss.ext`
- Giữ nguyên phần mở rộng gốc, tự động tránh trùng tên.

### 4. Chuyển đổi Image & RAW siêu tốc ngay trên điện thoại
- **Image → JPG**: Đổi hàng loạt `HEIC`, `PNG`, `WebP` sang `JPG` độ nét cao, giữ nguyên toàn bộ EXIF & GPS.
- **RAW → JPG / HEIC**: Tích hợp nhân C++ **LibRaw + Exiv2** giải mã trực tiếp `DNG`, `ARW` (Sony), `CR2` (Canon), `NEF` (Nikon)... ngay trên máy, có tùy chọn **Giới hạn 12 MP** để tiết kiệm dung lượng.
- Lưu vào thư mục riêng `Download/MetaFix/` — **không bao giờ ghi đè tệp RAW gốc**.

### 5. Chia sẻ trực tiếp (Share Sheet), Sửa nhanh & Đồng bộ EXIF ↔ OS
- **Chia sẻ thẳng từ Bộ sưu tập / Meitu / Zalo** vào MetaFix để mở ngay màn hình *Xem & Sửa chi tiết*, *Đồng bộ chỉnh app*, *Gắn GPS*, *Chuyển đổi* hoặc *Đổi tên*.
- **Sửa nhanh 1 chạm**: Sửa ngày chụp chuẩn múi giờ Việt Nam (`+07:00`, tự gợi ý ngày hệ thống khi tệp trống EXIF), sửa tên, sửa GPS (có nút nhanh **TP.HCM**, **Hà Nội** và chọn **File mẫu**).
- **Đồng bộ EXIF ↔ OS**: Đồng bộ 2 chiều giữa ngày chụp trong EXIF và ngày hệ thống của tệp — khắc phục lỗi ảnh bị nhảy sai thứ tự khi copy sang máy mới.

---

## Hướng dẫn cài đặt & Cập nhật

### Cài đặt lần đầu
1. Vào trang [**Releases mới nhất**](https://github.com/shiguang73/metafix-releases/releases/latest) và tải file **`MetaFix_vX.X.X.apk`**.
2. Mở file `.apk` vừa tải → nếu Android hỏi, chọn **Cài đặt ứng dụng không xác định** (*Install unknown apps*) cho trình duyệt / trình quản lý tệp của bạn.
3. Mở MetaFix và cấp quyền truy cập bộ nhớ (*Quản lý tất cả tệp*) để app có thể đọc/ghi trực tiếp metadata trên ảnh & video gốc.

### Tự động cập nhật ngay trong ứng dụng
- Khi có phiên bản mới, chỉ cần chạm biểu tượng **`(i)`** ở góc phải màn hình chính → chọn **Kiểm tra cập nhật** → bấm **Cập nhật** để tải và cài đè tự động (không mất dữ liệu, không cần gỡ app cũ).

---

## Cam kết Riêng tư & Bảo mật

- **100% Xử lý Offline tại chỗ**: Toàn bộ ảnh, video, tọa độ GPS và dữ liệu EXIF chỉ được xử lý trực tiếp trên điện thoại của bạn — không tải bất kỳ tệp nào lên máy chủ.
- **Không quảng cáo · Không theo dõi · Không thu thập dữ liệu cá nhân**.
- Kết nối mạng chỉ được sử dụng trong 2 tình huống bạn chủ động bấm: *(1) Phân giải link rút gọn Google Maps `maps.app.goo.gl`* và *(2) Kiểm tra bản cập nhật mới từ kho GitHub này*.

---

## Báo lỗi & Đề xuất tính năng

Nếu gặp lỗi trên dòng máy cụ thể hoặc muốn đề xuất tính năng mới, bạn có thể tạo ticket tại mục [**Issues**](https://github.com/shiguang73/metafix-releases/issues/new/choose).

<div align="center">
  <sub>Phát triển bởi <strong>ShiGuang</strong> · Múi giờ chuẩn Việt Nam (+07:00)</sub>
</div>
