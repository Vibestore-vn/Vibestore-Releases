# Nội dung web PluginNap

Tài liệu này dùng để dựng trang giới thiệu và trang tải ở bất kỳ website nào. Có thể chép nguyên phần nội dung sản phẩm và dùng phần tích hợp để điền URL của website mới.

## Nội dung sản phẩm

**Tên** — PluginNap
**Tác giả** — [sang0023](http://discord.com/users/920508073423028274)
**Phiên bản đầu tiên** — 1.0.0

**Tiêu đề** — Nạp thẻ và chuyển khoản trong Minecraft

**Mô tả** — PluginNap tạo giao diện nạp trong game, đối soát giao dịch và cấp phần thưởng. Chủ máy chủ có thể đặt tỷ lệ riêng cho thẻ và chuyển khoản, xem lịch sử và xếp hạng theo kỳ.

| Mục | Nội dung |
| --- | --- |
| Thẻ cào | Chọn nhà mạng và mệnh giá trong game. Có chế độ thử của cổng thẻ. |
| Chuyển khoản | Tạo VietQR, dùng SePay, ThueAPIBank hoặc PayOS khi đã cấu hình dịch vụ tương ứng. |
| Giao diện | Menu rương trên Java cũ, Dialog trên Paper 1.21.7+ với Java client 1.21.6+, Form cho Bedrock qua Geyser/Floodgate. Chỉnh được bố cục hoặc dùng DeluxeMenus. |
| Phần thưởng | Tỷ lệ theo phương thức nạp, thưởng lần đầu, mốc tích lũy và khuyến mãi theo lịch. |
| Lịch sử và xếp hạng | `/lichsu`, `/topnap` theo ngày, tuần, tháng, năm. Quản trị có bộ lọc và xuất CSV. |
| Cơ sở dữ liệu | SQLite cho một máy chủ. MySQL/MariaDB để dùng chung lịch sử và bảng xếp hạng giữa các máy. |
| Discord | Webhook tùy chỉnh. Bot Discord riêng, liên kết tài khoản và đồng bộ quyền cần cấu hình dịch vụ quản trị. |
| Proxy | Bản riêng cho Velocity và BungeeCord. Gõ `/napthe` để chuyển tới máy nạp đã chọn. |

**Nút tải** — [PluginNap 1.0.0 Preview 2](https://github.com/Vibestore-vn/Vibestore-Releases/releases/tag/v1.0.0-preview.2) · [Tất cả bản phát hành](https://github.com/Vibestore-vn/Vibestore-Releases/releases)

**Nút hỗ trợ** — [Báo lỗi hoặc góp ý](https://github.com/Vibestore-vn/Vibestore-Releases/issues/new/choose)

## Dựng trang tải trên website mới

1. Đọc bản phát hành ổn định của kho `Vibestore-vn/Vibestore-Releases`. Bỏ qua draft và prerelease. Khi kho chưa có bản ổn định, hiện trạng thái chờ và liên kết riêng tới bản thử nghiệm công khai.
2. Dùng ba nút tải có nhãn nền tảng. Bukkit, Spigot, Paper và Folia dùng `PluginNap-<version>.jar`. Velocity dùng `PluginNap-<version>-velocity.jar`. BungeeCord dùng `PluginNap-<version>-bungeecord.jar`.
3. Đặt liên kết `.sha256`, `.integrity` và `.integrity.sig` cạnh đúng JAR. Dùng khóa công khai từ kho phát hành để kiểm chữ ký Ed25519, tên file, kích thước và SHA-256. Nếu website có ô kiểm tra JAR, trình duyệt chỉ cần gửi SHA-256.
   Manifest PluginNap bắt đầu bằng `VIBESTORE-RELEASE-V1`, sau đó là các dòng `artifact=`, `size=` và `sha256=`. Chữ ký áp dụng cho toàn bộ byte của manifest.
4. Lấy ảnh, biểu tượng và địa chỉ hỗ trợ từ bộ nội dung của website mới. Cập nhật liên kết trang riêng tư và điều khoản theo nơi triển khai.

## Chuyển dịch vụ quản trị

Địa chỉ mặc định của PluginNap 1.0.0 là https://vibestore.vn. Trang `/minecraft` quản lý ghép nối, heartbeat, cài đặt nạp và địa chỉ callback gạch thẻ. Khoá Shop API và Webhook Secret nằm trong `secrets.yml` trên máy chủ Minecraft. PayOS dùng tên miền đã xác minh và webhook của máy chủ. Gói Discord trả phí đang chờ mở bán.

Trang giới thiệu và trang tải chỉ cần dữ liệu phát hành công khai. Nếu triển khai cả việc ghép máy chủ, chỉnh cấu hình từ web, PayOS hoặc bot Discord, triển khai API tương thích với plugin và đặt địa chỉ HTTPS mới trong `config.yml` mục `ebot.api-url`. Máy chủ dùng bố cục tệp rời đặt `api-url` trong `ebot.yml`.

- Tiếp tục bảo toàn hợp đồng các endpoint ghép máy chủ, heartbeat có chữ ký, lấy cấu hình và PayOS dưới `/api/v1/minecraft/plugin`. Ghép lại bằng `/vb connect` nếu môi trường mới dùng kho thông tin ghép nối riêng.
- Với `GET /api/v1/minecraft/plugin/latest`, trả bản ổn định **PluginNap** dưới dạng `{"data":{"version":"X.Y.Z","url":"<trang-tag-GitHub>","publishedAt":"<ISO timestamp hoặc null>"}}`. Trả `{"data":null}` khi chưa có bản phát hành. URL phải thuộc kho phát hành đã nêu ở trên.
- Di chuyển thông tin ghép nối, cấu hình và webhook qua quy trình quản trị của backend. Giữ token, khóa ký và khóa cổng thanh toán trong kho bí mật của hệ thống triển khai. Xác nhận cả cài mới và máy chủ đã ghép trên môi trường thử trước khi chuyển DNS hoặc webhook.

## Lệnh bot Discord trong PluginNap 1.0.0

- `/server`, `/tps`, `/motd`, `/slots` xem tình trạng máy chủ. `/ping` và `/uptime` xem độ trễ Discord và thời gian phiên bot.
- `/players [page]` phân trang danh sách đang online. `/player` tìm một người chơi. Người chơi ẩn được loại khỏi danh sách.
- `/link`, `/linked`, `/cancel-link`, `/unlink` quản lý liên kết. `/sync` yêu cầu đồng bộ role của tài khoản đã liên kết, tối đa mỗi 30 giây.
- Quản trị viên dùng `/msg` để nhắn riêng hoặc `/announce` để thông báo trong game. Cần bật quản trị và chat từ Discord, dùng đúng kênh đã cấu hình. Hai lệnh dùng chung thời gian chờ 3 giây.
- `/help` liệt kê các lệnh đang bật theo quyền của bạn.
