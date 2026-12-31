# YouTubeTV

YouTubeTV là ứng dụng YouTube cho Android TV và Google TV. Mọi thao tác chỉ cần remote, và giao diện là tiếng Việt.

- **Hình đẹp nhất TV cho phép.** Chất lượng lên tới 4K, có HDR khi màn hình hỗ trợ.
- **Học tiếng nhẹ nhàng.** Hai phụ đề hiện cùng lúc, có tiếng Việt dịch tự động.
- **Xem ngay cả khi chưa đăng nhập.** Chế độ Khách vẫn có đề xuất, Đăng ký và Lịch sử riêng trên TV. Muốn dùng tài khoản Google thì đăng nhập, tối đa 5 tài khoản trên một TV.
- **Truyền từ điện thoại.** Liên kết điện thoại một lần bằng mã trên TV, rồi chọn video trong ứng dụng YouTube và nhấn Truyền.
- **Lướt mượt.** Giữ focus trên một video là xem trước ngay trong thẻ. Nhấn OK, video phóng to ra toàn màn hình.
- **Luôn mới.** Ứng dụng tự cập nhật mà không mất dữ liệu.

Ứng dụng chạy trên Android TV và Google TV từ Android 10. Đây là ứng dụng cá nhân, không phải của YouTube hay Google.

Repo này chỉ chứa bản mới nhất, và ứng dụng trên TV tự tìm bản mới ở đây.

## Cài lần đầu

Bạn cần một máy tính có [adb](https://developer.android.com/tools/releases/platform-tools), cùng mạng với TV.

1. Trên TV, bật Tùy chọn nhà phát triển rồi bật gỡ lỗi ADB.
2. Tải [app.apk](https://raw.githubusercontent.com/nguyenpqp/youtube-tv-releases/main/app.apk) và file `.dm` hợp với TV, để chung một thư mục:
   - Android 12 trở lên: [app-31.dm](https://raw.githubusercontent.com/nguyenpqp/youtube-tv-releases/main/app-31.dm)
   - Android 10 và 11: [app-28.dm](https://raw.githubusercontent.com/nguyenpqp/youtube-tv-releases/main/app-28.dm)
3. Đổi tên file `.dm` đó thành `app.dm`. Tên phải trùng với `app.apk` thì Android mới nhận.
4. Mở cửa sổ lệnh trong thư mục đó và chạy:

   ```bash
   adb connect <địa chỉ IP của TV>
   adb install-multiple -r app.apk app.dm
   ```

File `.dm` giúp Android biên dịch ứng dụng ngay khi cài. Chỉ cài `app.apk` thì ứng dụng vẫn chạy, nhưng chậm hơn trong thời gian đầu.

## Cập nhật

Ứng dụng tự tải bản mới, rồi cài ở lần mở kế tiếp hoặc sau khi bạn tắt và bật lại màn hình TV. Lần đầu, TV có thể hỏi quyền cài ứng dụng, bạn hãy cho phép. Tài khoản và dữ liệu được giữ nguyên.

Số phiên bản đang dùng nằm trong mục Tài khoản của ứng dụng.

Đừng gỡ ứng dụng để cập nhật. Gỡ là mất các tài khoản đã đăng nhập và dữ liệu của Khách, và không có bản sao lưu.

## Các file

| File | Nội dung |
| --- | --- |
| `app.apk` | Ứng dụng |
| `app-28.dm`, `app-31.dm` | Dữ liệu biên dịch cho từng phiên bản Android |
| `latest.json` | Số phiên bản, kích thước và SHA-256 của các file trên |

Mỗi lần phát hành ghi đè toàn bộ repo, nên đừng sửa file trực tiếp ở đây.
