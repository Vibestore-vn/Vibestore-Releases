# Vibestore — bản phát hành

**Vibestore** nhận nạp thẻ cào và chuyển khoản ngay trong Minecraft, tự đối soát giao dịch, phát thưởng và lưu lịch sử.
Chủ máy chủ có thể kết nối [VibeStore Minecraft](https://vibestore.vn/minecraft) để theo dõi người chơi và quản lý cài đặt nạp.

Tác giả **SANG0023**. Dòng phát hành Vibestore bắt đầu từ **1.0.0**.

[Tải Vibestore 1.0.0 Preview 1](https://github.com/Vibestore-vn/Vibestore-Releases/releases/tag/v1.0.0-preview.1) ·
[Chọn JAR theo nền tảng](#chọn-jar-theo-nền-tảng) ·
[Thiết lập lần đầu](#thiết-lập-lần-đầu) ·
[Báo lỗi hoặc góp ý](#báo-lỗi-hoặc-góp-ý)

**Preview 1** cài thủ công và hỗ trợ ghép máy chủ trên vibestore.vn. Kênh tự cập nhật dành cho bản ổn định. PayOS Minecraft và gói bot Discord trả phí trên vibestore.vn đang chuẩn bị.

## Tính năng

| Nhóm | Dùng được gì |
| --- | --- |
| **Nạp thẻ cào** | `/napthe` mở màn hình nạp. Hỗ trợ Viettel, Vinaphone, Mobifone, Garena, Zing và Vcoin. Chủ máy chọn mệnh giá, nhà mạng và có thể dùng VibeStore Shop API với khóa CARD. Chế độ sandbox dành cho cổng thẻ hỗ trợ thử nghiệm. |
| **Nạp chuyển khoản** | `/napbank gui` hoặc `/napbank <số tiền>` tạo mã QR qua SePay, ThueAPIBank hoặc PayOS. `/napbank clear` huỷ đơn đang chờ. PayOS cần dịch vụ quản trị tương thích và chưa mở trên vibestore.vn. |
| **GUI cho Java và Bedrock** | Menu rương cho máy chủ cũ. Java Dialog trên Paper 1.21.7+ với client Java 1.21.6+, Bedrock Form qua Geyser/Floodgate. Chủ máy chỉnh chữ và bố cục, hoặc dùng menu DeluxeMenus. |
| **Phần thưởng và khuyến mãi** | Tỷ lệ nạp riêng theo thẻ và chuyển khoản, thưởng theo số tiền, nạp lần đầu, mốc tích luỹ, khuyến mãi theo ngày/giờ. |
| **Lịch sử, bảng top và điểm nạp** | `/lichsu` xem lịch sử cá nhân. `/topnap` xem ngày, tuần, tháng, năm hoặc toàn thời gian. Quản trị tra cứu bằng `/vb lichsu`, xuất CSV bằng `/vb xuat`, đặt điểm nạp hoặc bảng top trong thế giới. Có PlaceholderAPI cho scoreboard và hologram. |
| **Lưu dữ liệu** | SQLite mặc định cho một máy. MySQL/MariaDB để chia sẻ lịch sử, tổng nạp và bảng top giữa nhiều máy. Một giao dịch đã xử lý chỉ được phát thưởng một lần. |
| **Thông báo Discord** | Webhook gửi thông báo giao dịch, có thể chọn sự kiện và tùy chỉnh embed. Có tùy chọn [bot Discord riêng](#bot-discord-riêng). |
| **Cấu hình và cập nhật** | `/vb status` xem trạng thái, `/vb reload` đọc lại cấu hình, `/vb connect` ghép máy chủ với vibestore.vn để xem trạng thái và quản lý cài đặt. Plugin tự bổ sung trường cấu hình còn thiếu và kiểm chữ ký trước khi đặt sẵn bản cập nhật. |

## Bot Discord riêng

Bot nhúng cần gói Discord được dịch vụ quản trị cấp cho máy chủ. Khi gói hoạt động, chủ máy có thể cấu hình token, kênh và mẫu tin.

- `/server`, `/tps`, `/motd`, `/players`, `/player <name>` và `/help` để xem trạng thái và người chơi online.
- Bật từng chiều chat, chọn kênh, sửa mẫu hiện trong game, thông báo vào/ra/chết, bật/tắt máy chủ và nạp thành công. `/say <message>` chuyển tin vào game từ kênh chat cho thành viên đã liên kết.
- `/link`, `/linked` và `/unlink` để quản lý liên kết. Cấu hình đồng bộ LuckPerms/Vault và role trong file cục bộ.
- `/kick`, `/ban` và kênh console riêng tư cho role được cấp quyền.

Kiểm tra bot trong Minecraft bằng `/vb discord status`. Nếu chỉ cần thông báo giao dịch, dùng Discord Webhook.

## Chọn JAR theo nền tảng

Chọn một JAR trong [Vibestore 1.0.0 Preview 1](https://github.com/Vibestore-vn/Vibestore-Releases/releases/tag/v1.0.0-preview.1) theo nền tảng.

| Nền tảng | Tải JAR | Nơi cài | Kiểm thử |
| --- | --- | --- | --- |
| CraftBukkit / Spigot / Paper / Folia | [`Vibestore-1.0.0.jar`](https://github.com/Vibestore-vn/Vibestore-Releases/releases/download/v1.0.0-preview.1/Vibestore-1.0.0.jar) | `plugins/` của máy chủ Minecraft chạy Vibestore. | Smoke trên Paper 1.8.8–26.x và Folia. |
| Velocity | [`Vibestore-1.0.0-velocity.jar`](https://github.com/Vibestore-vn/Vibestore-Releases/releases/download/v1.0.0-preview.1/Vibestore-1.0.0-velocity.jar) | `plugins/` của proxy Velocity. Máy nạp cài JAR Bukkit. | Bản thử đạt trên Velocity 4.3.1 #45, Java 25. |
| BungeeCord | [`Vibestore-1.0.0-bungeecord.jar`](https://github.com/Vibestore-vn/Vibestore-Releases/releases/download/v1.0.0-preview.1/Vibestore-1.0.0-bungeecord.jar) | `plugins/` của proxy BungeeCord. Máy nạp cài JAR Bukkit. | Bản thử đạt trên BungeeCord #2117, Java 21. |

**Cả ba JAR phát hành cùng phiên bản và cùng tag.** Mỗi JAR đi kèm SHA-256 và chữ ký riêng trong phần **Assets**.

### Thiết lập lần đầu

1. Tải JAR cho máy chủ Minecraft, [xác minh file](#kiểm-tra-file-tải-về), rồi chép vào `plugins/`. Bật máy chủ để
   Vibestore tạo thư mục `plugins/Vibestore/`.
2. Chọn phương thức nạp. Gạch thẻ VibeStore dùng `card_provider: vibestore` và `sandbox: false` trong `config.yml`. Điền Partner ID và khóa CARD vào mục `vibestore_shop` trong `secrets.yml`. Với tích hợp thẻ cũ, dùng mục `card`.
   Với SePay hoặc ThueAPIBank, cài cổng ở mục `banking` và lưu khóa trong `secrets.yml`.
3. Đặt phần thưởng trong `rewards.yml`. Dùng `/vb thuong xem <số tiền>` để xem trước các lệnh thưởng, rồi gõ
   `/vb reload` sau khi lưu cấu hình.
4. Gõ `/vb status`. Thử `/napthe` và `/napbank gui` bằng tài khoản người chơi để xem giao diện đã mở đúng.
5. Dùng `/vb connect` để ghép máy chủ với [VibeStore Minecraft](https://vibestore.vn/minecraft). Mở **Gạch thẻ VibeStore** trong cài đặt từng máy chủ để sao chép mẫu YAML hoặc tạo URL callback HTTPS.

| File cấu hình | Dùng để làm gì |
| --- | --- |
| `config.yml` | Bật phương thức nạp, chọn nhà mạng, mệnh giá và cấu hình cổng chuyển khoản. |
| `gui.yml` và `messages.yml` | Chỉnh menu, chữ Dialog/Form và thông báo trong Minecraft. |
| `rewards.yml` | Đặt tỷ lệ, mốc, lệnh thưởng và khuyến mãi. |
| `secrets.yml` | Lưu khoá cổng thanh toán và token. Giữ riêng file này cùng các bản sao lưu. |
| `config.yml` mục `ebot` và `discord-bot` | Thiết lập kết nối web và bot Discord riêng. Các tài liệu cấu hình chi tiết do plugin tạo trong cùng thư mục. |

### Cập nhật và cài proxy

- **Cập nhật Bukkit.** Sao lưu thư mục `plugins/Vibestore/` và dữ liệu. Tắt máy chủ, thay JAR cũ bằng JAR mới rồi khởi động.
  Nếu đang thay JAR cùng phiên bản 1.0.0, cài thủ công để nhận domain mới. Chạy `/vb unpair` và `/vb connect` để ghép lại nếu đã liên kết với dịch vụ trước đây. Xem `/vb status`.
- **Cài proxy.** Cài JAR đúng nền tảng vào proxy. Chọn một máy nạp chạy Vibestore Bukkit, rồi đặt
  `payment-server=<tên máy nạp>` trong `plugins/vibestore/config.properties` trên Velocity hoặc
  `plugins/Vibestore/config.properties` trên BungeeCord. Khởi động lại proxy. Người chơi ở máy khác gõ `/napthe`,
  chuyển sang máy nạp rồi bấm **Mở nạp thẻ**. Cập nhật JAR proxy bằng tay.

## Yêu cầu

Minecraft 1.8.8 → 26.x trên CraftBukkit, Spigot, Paper, các fork tương thích và Folia. Các máy chủ này dùng cùng một JAR
Vibestore. Phiên bản Java phải đáp ứng yêu cầu của phần mềm máy chủ bạn cài. Các phiên bản Minecraft và loại client quyết
định giao diện nạp khả dụng như mô tả ở trên.

## Xử lý sự cố và hỗ trợ

| Hiện tượng | Kiểm tra trước |
| --- | --- |
| Plugin không lên sau khi thay JAR | Kiểm tên JAR và nền tảng, phiên bản Java, log khi khởi động và chữ ký của JAR. |
| Không thấy Dialog trên Java | Kiểm phiên bản client và Paper. Trên phiên bản cũ, mở menu rương bằng `/napthe gui`. |
| Bedrock hiện menu rương | Kiểm Geyser/Floodgate và `gui.screen`. Cài Floodgate ở máy nhận giao diện theo cách triển khai của máy chủ. |
| QR hoặc cổng nạp chưa hoạt động | Kiểm phương thức đang bật, nguồn cấu hình đang dùng trong `/vb status` và trạng thái ghép nối dịch vụ quản trị nếu dùng PayOS. |
| Bot Discord không chạy | Gõ `/vb discord status` để xem gói tính năng, kết nối và quyền kênh. |

### Báo lỗi hoặc góp ý

Quản trị viên dùng `/vb baocao` trong game để xem số lỗi cơ sở dữ liệu, I/O và lỗi nội bộ. Gửi báo cáo qua kết nối đã ghép chỉ chuyển số lượng và thời điểm. Website quản trị cần hỗ trợ nhận các số liệu này. Với lỗi cần chia sẻ công khai hoặc góp ý tính năng, dùng GitHub Issues.

Chọn mẫu phù hợp trong [GitHub Issues](https://github.com/Vibestore-vn/Vibestore-Releases/issues/new/choose). Báo lỗi nên ghi
phiên bản Vibestore, nền tảng, phiên bản Minecraft/Java, bước tái hiện và đoạn log liên quan đã ẩn dữ liệu nhạy cảm.
Issues là công khai. Giữ riêng mật khẩu, token, khoá đối tác, mã thẻ và tệp cấu hình chứa các giá trị đó.

## Nội dung trang web

[WEB_HANDOFF.md](WEB_HANDOFF.md) có nội dung sản phẩm và các bước dùng trên website mới.

## Kiểm tra file tải về

Mỗi JAR phát hành đi kèm các file sau.

| File | Là gì |
|---|---|
| `Vibestore-x.y.z.jar` | Plugin |
| `Vibestore-x.y.z.jar.sha256` | Mã SHA-256 của file JAR |
| `Vibestore-x.y.z.jar.integrity`, `Vibestore-x.y.z.jar.integrity.sig` | Chữ ký Ed25519 bằng khoá phát hành chính thức |
| `vibestore-release-public.pem` | Khoá công khai để kiểm chữ ký (cũng có trong repo này) |

Kiểm tra chữ ký (cần JDK 21): tải [`ReleaseIntegrity.java`](ReleaseIntegrity.java) trong repo này, đặt cùng
thư mục với file JAR, hai file `.integrity`, `.integrity.sig` và `vibestore-release-public.pem`, rồi chạy:

```
java ReleaseIntegrity.java verify Vibestore-x.y.z.jar vibestore-release-public.pem
```

Hiện `Vibestore release verified: Vibestore-x.y.z.jar` là đúng file chính thức. Báo lỗi thì đừng dùng file đó.

Dấu vân tay khoá công khai (SHA-256 của khoá dạng DER):
`f20f4453d187bbcaa0e4877ff07a2316976fa1775fe0bedbad8b05b93756bc46`
