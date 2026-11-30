# Chi tiêu

Ứng dụng quản lý chi tiêu cá nhân cho Android, giao diện tiếng Việt. Dữ liệu lưu ngay trên điện thoại, có đồng bộ tùy chọn qua Google Drive của chính bạn.

## Tải về

Vào mục [**Releases**](../../releases/latest), tải tệp `ChiTieu-x.y.z.apk` mới nhất rồi cài lên điện thoại (Android 8.0 trở lên). Lần đầu Android sẽ hỏi quyền cài ứng dụng từ nguồn này, hãy cho phép.

Từ lần cài thứ hai trở đi không cần quay lại đây: vào **Cài đặt, Cập nhật ứng dụng, Kiểm tra cập nhật, Tải và cập nhật**. Ứng dụng tự tải bản mới, cài đè (giữ nguyên dữ liệu) và dọn tệp tạm.

## Tính năng

- **Giao dịch:** danh sách theo tháng, nhóm theo ngày; thêm, sửa, xóa bằng tay (số tiền, danh mục, danh mục con, ghi chú, ngày).
- **Danh mục linh hoạt:** thêm hoặc xóa danh mục lớn và danh mục con (ví dụ Ăn uống gồm Ăn sáng, Ăn trưa, Ăn tối).
- **Số dư nguồn tiền:** đặt tay hoặc nạp thêm; mỗi giao dịch chi tự trừ vào số dư, sửa hoặc xóa giao dịch tự điều chỉnh lại.
- **Báo cáo:** theo ngày, theo tháng, và tab **Biểu đồ** (vòng tròn theo danh mục, cột theo ngày hoặc tháng, so sánh với kỳ trước).
- **Giao dịch định kỳ:** tự tạo theo tuần hoặc tháng (tiền nhà, điện nước, học phí...).
- **Tự nhận giao dịch từ ngân hàng:** đọc thông báo của app ngân hàng bạn chọn (mặc định Vietcombank), chỉ lấy tiền chuyển đi, đưa vào hàng **Chờ xác nhận** để bạn phân loại. Không đọc SMS.
- **Nhập, xuất:** sao lưu JSON (có cả số dư), xuất CSV mở bằng Excel hoặc Google Sheets.
- **Đồng bộ Google Drive:** gộp hai chiều, ghi đè hoặc thay thế; lưu trong thư mục ẩn của ứng dụng trên Drive của bạn.
- **Giao diện:** Cổ điển (sáng, hoặc tối AMOLED đen thuần) và **Kính lỏng** (Liquid Glass) lấy cảm hứng từ iOS 26: thanh tab nổi, viên kính trượt, mặt kính có viền sáng.

## Quyền riêng tư

- Dữ liệu chi tiêu nằm trong bộ nhớ riêng của ứng dụng trên máy bạn. Ứng dụng không có máy chủ riêng và không gửi dữ liệu cho ai.
- Đọc thông báo ngân hàng diễn ra hoàn toàn trên máy, chỉ với các app bạn thêm vào danh sách, chỉ giữ giao dịch chi và nội dung cần thiết.
- Google Drive chỉ dùng khi bạn bấm đồng bộ hoặc bật tự đồng bộ, và chỉ truy cập thư mục dữ liệu ẩn của chính ứng dụng.
- Mạng chỉ dùng cho hai việc: đồng bộ Drive (nếu bật) và kiểm tra, tải bản cập nhật từ trang Releases này.

## Cài đặt tính năng tùy chọn

- **Đọc thông báo ngân hàng:** Cài đặt, Tự nhận giao dịch từ ngân hàng, cấp quyền truy cập thông báo, rồi bấm **Thêm ngân hàng** để chọn app. Với app cài từ tệp APK, Android 13 trở lên có thể yêu cầu bật thêm "Cho phép cài đặt bị hạn chế" trong thông tin ứng dụng.
- **Đồng bộ Google Drive:** cần cấu hình OAuth riêng trên Google Cloud, xem tệp `SETUP_GOOGLE_DRIVE.md` trong thư mục dự án.

## Dành cho người phát triển

Kotlin 2.0, Jetpack Compose (Material 3), Room, Haze (làm mờ kính), Gradle 8.9, JDK 17, minSdk 26.

```
app/src/main/java/com/example/chitieu/
  MainActivity.kt        điều hướng, thanh tab, chuyển màn hình
  MainViewModel.kt       trạng thái và thao tác chính
  BankNotificationService.kt   đọc thông báo ngân hàng
  data/   Db (Room), Backup, Drive, Recurring, Bank, Updater
  ui/     các màn hình, Theme (giao diện Cổ điển và Kính lỏng), GlassTabBar, ChartsPanel
```

Build bản thử: `.\gradlew.bat assembleDebug`. Build và phát hành bản chính thức dùng `release.ps1` (cần khóa ký riêng `keystore.properties` và biến môi trường `GITHUB_TOKEN`, hai thứ này không có trong kho). Mô tả đầy đủ kiến trúc nằm trong `PROJECT.md`.

Quy ước số phiên bản: cập nhật nhỏ thêm số thứ ba (2.1 thành 2.1.1), cập nhật lớn đổi số thứ hai (2.1 thành 2.2).
