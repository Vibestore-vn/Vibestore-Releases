# PluginNap — bản phát hành

**PluginNap** nhận nạp thẻ cào và chuyển khoản ngay trong Minecraft, tự đối soát giao dịch, phát thưởng và lưu lịch sử.
Chủ máy chủ có thể kết nối [VibeStore Minecraft](https://vibestore.vn/minecraft) để theo dõi người chơi và quản lý cài đặt nạp.

Tác giả **[sang0023](http://discord.com/users/920508073423028274)**. Dòng phát hành PluginNap bắt đầu từ **1.0.0**.

[Tải PluginNap 1.5.1](https://github.com/Vibestore-vn/Vibestore-Releases/releases/tag/v1.5.1) ·
[Chọn JAR theo nền tảng](#chọn-jar-theo-nền-tảng) ·
[Thiết lập lần đầu](#thiết-lập-lần-đầu) ·
[Báo lỗi hoặc góp ý](#báo-lỗi-hoặc-góp-ý)

**PluginNap 1.5.1** là bản phát hành chính thức. Dùng `/vb connect` để ghép máy chủ với [VibeStore](https://vibestore.vn/minecraft). Thiết lập PayOS trong mục Chuyển khoản của từng máy chủ: chỉ cần khóa kênh PayOS. Các gói Premium: [vibestore.vn/minecraft/premium](https://vibestore.vn/minecraft/premium).

## Tính năng

| Nhóm | Dùng được gì |
| --- | --- |
| **Nạp thẻ cào** | `/napthe` mở màn hình nạp. Hỗ trợ Viettel, Vinaphone, Mobifone, Garena, Zing và Vcoin. Chủ máy chọn mệnh giá, nhà mạng và có thể dùng VibeStore Shop API với khóa CARD. Từ 1.4.0: kết quả thẻ nhanh hơn mà không cần tên miền, thẻ đang chờ giữ qua khởi động lại, thẻ sai mệnh giá bị trừ phí phạt, người nhập sai thẻ nhiều lần bị tạm khoá nạp thẻ (`/vb mokhoa <tên>` mở sớm; máy cài mới từ 1.4.1: sai 3 thẻ trong 30 phút thì khoá 24 giờ), người chơi thấy lý do ngắn gọn khi thẻ lỗi. |
| **Nạp chuyển khoản** | `/napbank gui` hoặc `/napbank <số tiền>` tạo mã QR qua SePay, ThueAPIBank hoặc PayOS. `/napbank clear` huỷ đơn đang chờ. PayOS chỉ cần khóa kênh; tên miền và webhook không bắt buộc, chỉ giúp báo tiền ngay. Từ 1.4.0, mã QR SePay và ThueAPIBank do plugin tự vẽ, nhận mọi ngân hàng và ví trong danh sách NAPAS. Từ 1.5.0, mã QR tự hiện to giữa màn hình ngay khi tạo đơn, `/napbank qr` hiện lại mã của đơn đang chờ ([Màn hình mã QR](#màn-hình-mã-qr)). |
| **Màn hình Nạp tiền và gói nạp** (từ 1.1.0) | `/nap` mở một màn hình chung: khuyến mãi đang chạy, nút Thẻ cào, Ngân hàng (thành **Lệnh đang chờ** khi có đơn chưa trả), Gói nạp và Top nạp. **Gói nạp**: người chơi mua gói giá cố định bằng chuyển khoản hoặc thẻ cào, trả đúng giá thì nhận ngay phần thưởng. Có thể để thẻ cào hoặc chuyển khoản chỉ dùng để mua gói. Trả thiếu, thừa hoặc sai mệnh giá thì đơn chờ quản trị viên duyệt bằng `/vb duyet`, hoặc từ 1.2.0 duyệt ngay trên web. |
| **GUI cho Java và Bedrock** | Menu rương cho máy chủ cũ. Java Dialog trên Paper 1.21.7+ với client Java 1.21.6+, Bedrock Form qua Geyser/Floodgate. Chủ máy chỉnh chữ và bố cục, hoặc dùng menu DeluxeMenus. |
| **Phần thưởng và khuyến mãi** | Tỷ lệ nạp riêng theo thẻ và chuyển khoản, thưởng theo số tiền, nạp lần đầu, mốc tích luỹ, khuyến mãi theo ngày/giờ. Nhiều khuyến mãi cùng chạy thì cộng dồn; từ 1.3.0, `/nap` hiện tổng ưu đãi của từng cách nạp. Từ 1.1.0: mốc nạp theo ngày, tuần, tháng, năm hoặc một dịp; thanh trên đầu màn hình báo khuyến mãi đang chạy và đơn chuyển khoản đang chờ (Minecraft 1.9 trở lên); plugin báo lệnh thưởng mà máy chủ không có ở console, `/vb status` và trên web. |
| **Thoát game giữa lúc nạp** (từ 1.1.0) | Thẻ đã gửi vẫn được kiểm tra. Kết quả có trong lúc người chơi vắng mặt (thẻ, chuyển khoản, đơn hết hạn hay đã huỷ) hiện lại khi họ vào game. Đơn chuyển khoản chưa trả được nhắc lại kèm bản đồ QR mới và nút huỷ; bản đồ QR của đơn đã xong bị thu lại. |
| **Nạp tiền và PvP** (từ 1.5.0) | Đang đánh nhau hoặc đứng trong khu PvP thì chưa nạp được, đơn đang chờ vẫn còn. Ngoài khu PvP, người đang mở màn hình mã QR được bảo vệ một lúc. Xem [Nạp tiền và PvP](#nạp-tiền-và-pvp). |
| **Lịch sử, bảng top và điểm nạp** | `/lichsu` xem lịch sử cá nhân. Từ 1.2.0, chủ máy xem toàn bộ lịch sử nạp (thẻ, chuyển khoản, gói nạp) trên web. `/topnap` xem ngày, tuần, tháng, năm hoặc toàn thời gian. Quản trị tra cứu bằng `/vb lichsu`, xuất CSV bằng `/vb xuat`, đặt điểm nạp hoặc bảng top trong thế giới. Có PlaceholderAPI cho scoreboard và hologram. |
| **Lưu dữ liệu** | SQLite mặc định cho một máy. MySQL/MariaDB để chia sẻ lịch sử, tổng nạp và bảng top giữa nhiều máy. Một giao dịch đã xử lý chỉ được phát thưởng một lần. |
| **Thông báo Discord** | Webhook gửi thông báo giao dịch, có thể chọn sự kiện và tùy chỉnh embed. Có tùy chọn [bot Discord riêng](#bot-discord-riêng). |
| **Cấu hình và cập nhật** | `/vb status` xem trạng thái, `/vb reload` đọc lại cấu hình, `/vb connect` ghép máy chủ với vibestore.vn để xem trạng thái và quản lý cài đặt. Từ 1.4.0, `/vb kiemtra` hỏi thử khoá cổng thanh toán đang dùng (không gửi thẻ, không chuyển tiền). Từ 1.5.0, `/vb tatnap` và `/vb batnap` tắt, mở lại nạp ngay trong game ([Tắt nạp tạm thời](#tắt-nạp-tạm-thời)). Plugin tự bổ sung trường cấu hình còn thiếu và kiểm chữ ký trước khi đặt sẵn bản cập nhật. |

## Quản lý Minecraft trên web

- Chủ máy gõ `/vb connect` một lần (từ 1.4.1 chỉ op hoặc console gõ được), đặt tên máy chủ rồi xác nhận ở [trang Minecraft](https://vibestore.vn/minecraft). Không cần có Discord: muốn cài bot Discord trên web thì chọn máy chủ Discord lúc ghép hoặc sau đó ở mục Discord. Web và game báo khi kết nối. Trạng thái thay đổi khi plugin gửi báo cáo mới. Từ 1.4.0, khi bạn đang mở trang máy chủ, số người chơi, TPS, RAM và CPU cập nhật vài giây một lần; tắt bằng `live-status: false` trong mục `vibestore` của `config.yml`. Mỗi máy có một liên kết riêng.
- Ở **Thẻ cào** và **Chuyển khoản**, chọn cổng (Card2K hoặc VibeStore; SePay, ThueAPIBank hoặc PayOS), nhà mạng, mệnh giá, chiết khấu thẻ và giới hạn số tiền. Từ 1.0.2 có thể nhập khóa và tài khoản nhận tiền tại đây. Trình duyệt mã hóa trước khi gửi, plugin lưu vào `payment-web.yml`. Không muốn nhận khóa từ web thì đặt `topup: false` ở mục `web-settings` trong `config.yml` rồi gõ `/vb reload`. Trang tự báo mục còn thiếu. Không cổng nào cần tên miền: PayOS chỉ cần khóa kênh, VibeStore tự hỏi PayOS khi người chơi đang chờ trả tiền; tên miền đã xác minh và webhook là tuỳ chọn để báo tiền ngay.
- Ở **Cơ sở dữ liệu**, gửi cấu hình SQL đến plugin qua gói mã hóa. Sao lưu trước, chờ plugin xác nhận rồi khởi động lại. Giữ riêng `storage-web.yml` như `secrets.yml`. Cấu hình web ưu tiên hơn cấu hình thủ công. Máy đang dùng SQL cần giữ nguyên mã máy chủ và không đổi về SQLite trên web.
- **Sửa cài đặt không cần đăng nhập** (từ 1.0.5). Quản trị viên có quyền `vibestore.ebot.admin` gõ `/vb web` trong game, hoặc `vb web` ở console, rồi mở liên kết trong 2 phút. Liên kết chỉ dùng được một lần và mở phiên 15 phút để sửa cài đặt của đúng máy đó. Phiên này không xem được khóa thanh toán, token bot, gói, cơ sở dữ liệu và không gỡ kết nối được. Trang ghi tên nhân vật tạo liên kết, hoặc `Console`. Máy chưa `/vb connect` cũng dùng được; khi chủ máy ghép sau đó, cài đặt được giữ. Console không in liên kết vào log: liên kết hiện trên cửa sổ console, hoặc nằm trong một tệp tạm tự xoá mà console chỉ đường dẫn tới.
- Từ 1.1.0, mục **Phần thưởng** có **Gói nạp** (tên, mô tả, giá chuyển khoản, giá thẻ, phần thưởng nhận được) và **Mốc nạp** theo ngày, tuần, tháng, năm hoặc trong một khoảng thời gian; đầu mục báo các lệnh thưởng máy chủ không có. Mục **Giao diện nạp** bật hoặc tắt thanh khuyến mãi và thanh đơn chuyển khoản trên đầu màn hình. Máy dùng bản cũ hơn chỉ thấy lời nhắc cập nhật.
- Từ 1.2.0, mục **Lịch sử nạp** hiện mọi lần nạp (thẻ cào, SePay, ThueAPIBank, PayOS, gói nạp) kèm lọc theo người chơi, ngày, cách nạp, trạng thái và tổng tiền. Lần đầu chạy 1.2.0, plugin gửi thêm lịch sử 30 ngày gần nhất. Plugin không bao giờ gửi serial hay mã thẻ. Đơn gói chờ duyệt hiện ở mục **Phần thưởng**, có nút **Giao gói** và **Huỷ** như `/vb duyet`.
- Khi VibeStore tạm ngừng nhận nạp của một máy chủ (ví dụ đang kiểm tra gian lận), người chơi thấy câu "Máy chủ tạm ngừng nhận nạp."; đơn đang dở vẫn được xử lý. Lý do hiện trong `/vb status` và trên trang Minecraft của chủ máy.
- Người chơi xem trạng thái máy chủ tại [trang thành viên](https://vibestore.vn/minecraft/member), không cần tài khoản VibeStore. Người chơi gõ `/vbweb` rồi xác nhận trong 5 phút. Dùng `/vbweb unlink` để gỡ. Khi thoát game hoặc mất quyền, báo cáo kế tiếp thu hồi quyền xem. Gõ `/vbweb check` để xem quyền và trạng thái chia sẻ. Từ 1.0.5, quyền `vibestore.web.view` được cấp sẵn cho mọi người chơi và không cần AuthMe, Vault hay plugin quyền. `online-mode` bật hay tắt đều như nhau, kể cả máy con sau proxy. Muốn tắt thì đặt quyền này về `false` bằng plugin quyền.

## Gói Premium

Nạp thẻ, nạp chuyển khoản và trả thưởng không phụ thuộc gói: không có gói hay hết gói thì người chơi vẫn nạp và nhận thưởng bình thường.

- Có ba mức: Cơ bản, Nâng cao, Cao cấp. Mức cao mở luôn các mức thấp hơn. Xem giá và bảng so sánh tại [vibestore.vn/minecraft/premium](https://vibestore.vn/minecraft/premium).
- **Mua cho máy chủ đã ghép**: vào mục **Gói Premium** của máy chủ trên web. Gói có hiệu lực ngay, không cần khởi động lại.
- **Mua dạng key** (từ 1.3.0), cho máy không muốn ghép với web: dán key vào `license.key` trong `secrets.yml` rồi gõ `/vb reload`, hoặc gõ `vb key <key>` ở console. Ngày dùng tính từ lần kích hoạt đầu tiên. Mỗi key dùng cho một máy chủ và chuyển máy được tối đa 3 lần trong 30 ngày. Giữ kín key như `secrets.yml`.
- Phần cấu hình chưa có gói thì plugin bỏ qua và dùng mặc định. Tệp của bạn không bị sửa hay xoá, có gói là dùng lại ngay. `/vb status` ghi phần nào đang bị bỏ qua và cần gói nào.
- Hiện các tính năng trên web và trong game mở cho mọi máy chủ; bot Discord cần gói.

## Bot Discord riêng

Bot nhúng cần [gói Premium](#gói-premium). Từ 1.3.0, từng lệnh, thông báo, chat hai chiều, liên kết và role có mức riêng: lệnh chưa có gói không hiện trên Discord. Khi gói hoạt động, chủ máy cấu hình token, kênh và mẫu tin.

- `/server`, `/tps`, `/motd`, `/slots` xem tình trạng máy chủ. `/ping` và `/uptime` xem độ trễ Discord và thời gian phiên bot.
- `/players [page]` phân trang danh sách đang online. `/player` tìm một người chơi. Người chơi ẩn được loại khỏi danh sách.
- `/link`, `/linked`, `/cancel-link`, `/unlink` quản lý liên kết. `/sync` yêu cầu đồng bộ role của tài khoản đã liên kết, tối đa mỗi 30 giây.
- Liên kết theo hai chiều: lấy mã bằng `/link` trên Discord rồi nhập `/discord link <mã>` trong game, hoặc gõ `/discord code` trong game rồi nhập mã vào `/link` trên Discord. `/discord cancel` huỷ mã đang chờ.
- Từ 1.0.6, chỉnh trong mục Discord trên web (hoặc `config.yml`): bật hoặc tắt riêng từng cách liên kết (luôn giữ ít nhất một), số phút mã còn hạn (1–30, mặc định 5) và câu người chơi thấy sau `/discord code` (phải có `{code}`, có thể dùng `{minutes}` và mã màu `&`).
- **Bắt buộc liên kết** (từ 1.0.5, mặc định tắt): bật trong mục Discord trên web, hoặc thêm `require-link: true` dưới `discord-bot.features` trong `config.yml`. Người chưa liên kết đứng yên tại chỗ, bị ẩn với người khác, không chat, không tương tác cho tới khi liên kết xong; vẫn dùng được lệnh liên kết, `/login` và `/register`. Người có quyền `vibestore.discord.bypass` (mặc định OP) được miễn.
- Quản trị viên dùng `/msg` để nhắn riêng hoặc `/announce` để thông báo trong game. Cần bật quản trị và chat từ Discord, dùng đúng kênh đã cấu hình. Hai lệnh dùng chung thời gian chờ 3 giây.
- `/help` liệt kê các lệnh đang bật theo quyền của bạn và gói của máy chủ.
- Bật từng chiều chat, chọn kênh, sửa mẫu hiện trong game, thông báo vào/ra/chết, bật/tắt máy chủ và nạp thành công. `/say <message>` chuyển tin vào game từ kênh chat cho thành viên đã liên kết.
- Cấu hình đồng bộ LuckPerms/Vault và role trong file cục bộ.
- `/kick`, `/ban` và kênh console riêng tư cho role được cấp quyền.

Kiểm tra bot trong Minecraft bằng `/vb discord status`. Nếu chỉ cần thông báo giao dịch, dùng Discord Webhook.

## Chọn JAR theo nền tảng

**Nâng cấp từ PluginNap 1.0.0 hoặc 1.0.1** — Sao lưu, gõ `/vb capnhat`, đợi plugin báo đã tải sẵn rồi khởi động lại. Có thể tắt máy và thay JAR bằng tay. JAR Velocity và BungeeCord luôn thay bằng tay. Plugin giữ nguyên cấu hình và dữ liệu, gồm cả tệp `data/card2k.db` của máy cũ. Không cần ghép lại nếu đã kết nối với VibeStore.

**Nâng cấp từ Vibestore 1.0.0** — Sao lưu dữ liệu, tắt máy chủ và gỡ JAR cũ. Giữ thư mục `plugins/Vibestore/` để PluginNap chuyển dữ liệu khi khởi động. Thay JAR thủ công khi đổi tên plugin. Trên mạng proxy, thay cả JAR ở máy nhận nạp và JAR tương ứng ở proxy.

Chọn một JAR trong [PluginNap 1.5.1](https://github.com/Vibestore-vn/Vibestore-Releases/releases/tag/v1.5.1) theo nền tảng.

| Nền tảng | Tải JAR | Nơi cài | Kiểm thử |
| --- | --- | --- | --- |
| CraftBukkit / Spigot / Paper / Folia | [`PluginNap-1.5.1.jar`](https://github.com/Vibestore-vn/Vibestore-Releases/releases/download/v1.5.1/PluginNap-1.5.1.jar) | `plugins/` của máy chủ Minecraft chạy PluginNap. | Bản 1.5.0 thử trên 17 máy chủ thật từ 1.8.8 tới 26.3 (CraftBukkit, Spigot, Paper, Purpur, Folia, Gale, Pufferfish, Leaf, Leaves). Bản 1.4.0 đã thử từng bản Paper 1.8.8–26.4.1 và Folia. |
| Velocity | [`PluginNap-1.5.1-velocity.jar`](https://github.com/Vibestore-vn/Vibestore-Releases/releases/download/v1.5.1/PluginNap-1.5.1-velocity.jar) | `plugins/` của proxy Velocity. Máy nạp cài JAR Bukkit. | Bản thử đạt trên Velocity 4.3.1 #45, Java 25. |
| BungeeCord | [`PluginNap-1.5.1-bungeecord.jar`](https://github.com/Vibestore-vn/Vibestore-Releases/releases/download/v1.5.1/PluginNap-1.5.1-bungeecord.jar) | `plugins/` của proxy BungeeCord. Máy nạp cài JAR Bukkit. | Bản thử đạt trên BungeeCord #2117, Java 21. |

**Cả ba JAR phát hành cùng phiên bản và cùng tag.** Mỗi JAR đi kèm SHA-256 và chữ ký riêng trong phần **Assets**.

### Thiết lập lần đầu

1. Tải JAR cho máy chủ Minecraft, [xác minh file](#kiểm-tra-file-tải-về), rồi chép vào `plugins/`. Bật máy chủ để
   PluginNap tạo thư mục `plugins/PluginNap/`.
2. Chọn phương thức nạp. Gạch thẻ VibeStore dùng `card_provider: vibestore` và `sandbox: false` trong `config.yml`. Điền Partner ID và khóa CARD vào mục `vibestore_shop` trong `secrets.yml`. Với tích hợp thẻ cũ, dùng mục `card`.
   Với SePay hoặc ThueAPIBank, cài cổng ở mục `banking` và lưu khóa trong `secrets.yml`.
3. Đặt phần thưởng trong `rewards.yml`. Dùng `/vb thuong xem <số tiền>` để xem trước các lệnh thưởng, rồi gõ
   `/vb reload` sau khi lưu cấu hình.
4. Gõ `/vb status`. Thử `/napthe` và `/napbank gui` bằng tài khoản người chơi để xem giao diện đã mở đúng.
5. Dùng `/vb connect` để ghép máy chủ với [VibeStore Minecraft](https://vibestore.vn/minecraft). Mở **Gạch thẻ VibeStore** trong cài đặt từng máy chủ để sao chép mẫu YAML hoặc tạo URL callback HTTPS.

| File cấu hình | Dùng để làm gì |
| --- | --- |
| `config.yml` | Bật phương thức nạp, chọn nhà mạng, mệnh giá và cấu hình cổng chuyển khoản. Từ 1.4.0, mục `card_protection` đặt phí phạt thẻ sai mệnh giá và giới hạn nhập sai thẻ; máy cũ không có mục này thì dùng mặc định. Từ 1.5.0 có thêm mục `pvp` và các dòng `qr_code` về [màn hình mã QR](#màn-hình-mã-qr). |
| `gui.yml` và `messages.yml` | Chỉnh menu, chữ Dialog/Form và thông báo trong Minecraft. |
| `rewards.yml` | Đặt tỷ lệ, mốc, lệnh thưởng và khuyến mãi. |
| `secrets.yml` | Lưu khoá cổng thanh toán, token và key Premium. Giữ riêng file này cùng các bản sao lưu. |
| `payment-web.yml` | Khóa nạp gửi từ web, chỉ có khi bạn dùng tính năng này. Được dùng trước `secrets.yml`. Giữ riêng như `secrets.yml`. Xóa tệp rồi gõ `/vb reload` để dùng lại khóa trên máy chủ. |
| `config.yml` mục `vibestore` và `discord-bot` | Thiết lập kết nối web và bot Discord riêng. Máy cài từ 1.0.1 trở về trước có mục tên `ebot`, vẫn dùng bình thường. Các tài liệu cấu hình chi tiết do plugin tạo trong cùng thư mục. |

### Màn hình mã QR

Từ 1.5.0, tạo đơn chuyển khoản xong là mã QR hiện ngay, không cần resource pack.

- Máy chủ 1.14 trở lên và người chơi Java 1.14 trở lên: mã to giữa màn hình, tự đóng khi tiền về, khi huỷ hoặc hết hạn.
- Bản cũ hơn và Bedrock: bản đồ QR nhảy vào tay, nhìn xuống đất để quét.
- `/napbank qr` hiện lại mã của đơn đang chờ. Có màn hình mã QR thì cầm bản đồ QR bấm chuột phải cũng được.
- Bản đồ QR chỉ nằm trong túi đồ của người tạo đơn: không cất, bán hay đưa cho người khác được. Chết thì mất, gõ `/napbank qr` để lấy lại.

Chỉnh trong `config.yml`, ngay dưới dòng `qr_code:` của mục `banking`. Máy cài từ 1.4.1 trở về trước chưa có các dòng này: cần dòng nào thì thêm dòng đó, thụt vào bằng dòng `description_length`, rồi gõ `/vb reload`.

| Dòng | Tác dụng |
| --- | --- |
| `screen: item` | Như trước 1.5.0: chỉ bỏ bản đồ QR vào túi đồ. Mặc định là `auto`. |
| `frame: "khung.png"` | Khung quanh mã: ảnh vuông PNG hoặc JPG trong `plugins/PluginNap/qr/`, chừa một ô vuông trắng hoặc trong suốt rộng từ 85% cạnh ảnh. |
| `logo: "heart"` | Hình nhỏ giữa mã: trái tim có sẵn, hoặc tên tệp ảnh trong `plugins/PluginNap/qr/`. |
| `color: "1B3A8A"` | Màu của mã, chỉ nhận màu đậm để điện thoại quét được. |

**Resource pack (tuỳ chọn, mặc định tắt).** Mã to gấp đôi, có số tiền và nội dung chuyển khoản, không hiện túi đồ. Dùng được trên máy chủ 1.14.2 trở lên với người chơi Java 1.14 trở lên (CraftBukkit từ 1.14.2 thì chưa), và trên máy chủ 1.9 đến 1.13.2 với người chơi Java cùng đời.

1. Thêm dòng `style: hien-dai` (hoặc `de-thuong`, `kho-bau`) dưới `qr_code:` rồi gõ `/vb reload`. Plugin tạo sẵn tệp `plugins/PluginNap/qr/PluginNap-QR.zip` đúng với máy chủ của bạn.
2. Tải tệp đó lên nơi cho tải thẳng, thêm dòng `resource_pack: "https://.../PluginNap-QR.zip"` với link của bạn rồi gõ `/vb reload`.
3. Máy chủ dưới 1.20.3 đã có resource pack riêng thì gộp tệp đó vào gói đang dùng và ghi `resource_pack: "server"`.

Lần đầu game hỏi người chơi một lần, ai từ chối vẫn thấy mã như trên. Người đã có gói không nhận bản đồ QR nữa, xem lại mã bằng `/napbank qr`. Đổi giao diện, khung, logo hoặc màu thì tải tệp mới lên lại. Trên Spigot dưới 1.20.2, chỉ ghi link trong `config.yml`: ghi thêm vào `server.properties` thì người chơi có thể phải tải gói hai lần.

### Nạp tiền và PvP

Từ 1.5.0, để không ai mất đồ vì nạp tiền giữa lúc đánh nhau:

- Trong 15 giây sau khi đánh hoặc bị người chơi khác đánh, và khi đứng trong khu PvP, người chơi chưa nạp được bằng thẻ lẫn chuyển khoản. Mã QR đang mở thì đóng lại, đơn đang chờ vẫn còn. Khu PvP là vùng WorldGuard có cờ `pvp: allow`; cờ đặt cho cả thế giới (`__global__`) không tính.
- Ngoài khu PvP, người đang mở màn hình mã QR không bị sát thương, tổng cộng tối đa 60 giây trong 10 phút. Đánh người khác, di chuyển hoặc đóng mã là hết. Vừa đánh nhau, vừa bị thương, đang cháy, đang rơi, đang cưỡi, hoặc xem mã bằng bản đồ trên tay thì không được bảo vệ.

Máy cài từ 1.4.1 trở về trước chưa có mục `pvp` và chạy theo đúng các mức dưới đây. Muốn đổi thì chép vào cuối `config.yml`, sửa rồi gõ `/vb reload`:

```yaml
pvp:
  # false: cho nạp cả khi đang đánh nhau hoặc đứng trong khu PvP
  block_topup: true
  # Số giây sau cú đánh cuối vẫn tính là đang đánh nhau
  combat_seconds: 15
  # Thế giới PvP của bạn, ví dụ ["arena"]
  worlds: []
  # false: tắt bảo vệ khi quét mã
  protect_while_scanning: true
```

### Tắt nạp tạm thời

Từ 1.5.0, khi cổng nạp lỗi hoặc máy chủ đang bảo trì, tắt nạp ngay trong game hoặc ở console:

| Lệnh | Tác dụng |
| --- | --- |
| `/vb tatnap the`, `/vb tatnap bank`, `/vb tatnap tatca` | Tắt nạp thẻ, nạp ngân hàng hoặc cả hai. Ghi thêm lý do phía sau thì người chơi thấy lý do đó. |
| `/vb batnap the`, `/vb batnap bank`, `/vb batnap tatca` | Mở lại. |
| `/vb tatnap` | Xem đang tắt gì. |

Có hiệu lực ngay, giữ qua khởi động lại, không sửa `config.yml` và thắng cả cài đặt trên web. Thẻ đã gửi và đơn đã tạo vẫn được cộng. Mặc định chỉ op và console dùng được (quyền `vibestore.admin.tatnap`). Mạng Velocity hoặc BungeeCord thì gõ ở từng máy chủ.

### Cập nhật và cài proxy

- **Cập nhật Bukkit.** Sao lưu thư mục `plugins/PluginNap/` và dữ liệu. Gõ `/vb capnhat`, đợi plugin báo đã tải sẵn rồi khởi động lại máy chủ. Máy dùng SQLite và chưa tắt tự cập nhật sẽ tự tải sẵn bản mới. Nhiều máy dùng chung MySQL hoặc MariaDB thì gõ lệnh trên từng máy rồi khởi động lại tất cả cùng lúc.
  Cách khác là tắt máy, thay JAR cũ bằng JAR mới rồi khởi động. Xem phiên bản bằng `/vb status`. Từ 1.0.3, khi tắt máy chủ, tệp JAR mang tên phiên bản cũ (ví dụ `PluginNap-1.0.0 (1).jar`) tự đổi thành `PluginNap-<phiên bản>.jar`. Từ 1.0.4, đặt `auto-restart: true` trong mục `vibestore` của `config.yml` để plugin tự khởi động lại máy chủ lúc vắng người khi đã tải sẵn bản mới. Chỉ bật khi máy chủ tự bật lại sau khi tắt.
  Lên 1.1.0, plugin đổi cấu trúc `pluginnap.db` cho mốc nạp theo kỳ: muốn quay về 1.0.6 thì phải dùng bản sao lưu dữ liệu từ trước khi cập nhật.
  Từ 1.5.1 về 1.5.0, từ 1.5.0 về 1.4.1, hay từ 1.4.1 về 1.4.0, chỉ cần thay JAR; xoá JAR PluginNap trong `plugins/update/` (nếu có) trước khi thay và nên làm khi không còn thẻ, đơn đang chờ. Bản 1.4.1 không có `/vb tatnap`, nên phần nạp đang tắt bằng lệnh này sẽ mở lại.
  Từ 1.4.0 về 1.3.1 chỉ cần thay JAR; bản 1.3.1 không khoá người nhập sai thẻ, tính đủ mệnh giá thật cho thẻ sai mệnh giá và không hỏi tiếp thẻ card2k còn chờ lúc đổi bản.
  Từ 1.3.1 về 1.3.0, hay từ 1.3.0 về 1.2.0, chỉ cần thay JAR.
  Từ 1.2.0 về 1.1.0 thì chỉ cần thay JAR, không cần bản sao lưu. Bản 1.1.0 có lỗi `/nap` mở menu rương thay cho màn hình Nạp tiền; 1.2.0 đã sửa.
- **Cài proxy.** Cài JAR đúng nền tảng vào proxy. Chọn một máy nạp chạy PluginNap Bukkit, rồi đặt
  `payment-server=<tên máy nạp>` trong `plugins/vibestore/config.properties` trên Velocity hoặc
  `plugins/PluginNap/config.properties` trên BungeeCord. Từ 1.4.1, proxy chạy offline mode nên ghi thêm `login-servers=<các máy hỏi mật khẩu>`, hoặc `login-servers=khong` nếu chính proxy hay máy nạp hỏi mật khẩu. Khởi động lại proxy. Người chơi ở máy khác gõ `/napthe`,
  chuyển sang máy nạp rồi bấm **Mở nạp thẻ**. Cập nhật JAR proxy bằng tay.

## Yêu cầu

Minecraft 1.8.8 → 26.x trên CraftBukkit, Spigot, Paper, các fork tương thích và Folia. Các máy chủ này dùng cùng một JAR
PluginNap. Phiên bản Java phải đáp ứng yêu cầu của phần mềm máy chủ bạn cài. Các phiên bản Minecraft và loại client quyết
định giao diện nạp khả dụng như mô tả ở trên.

## Xử lý sự cố và hỗ trợ

| Hiện tượng | Kiểm tra trước |
| --- | --- |
| Plugin không lên sau khi thay JAR | Kiểm tên JAR và nền tảng, phiên bản Java, log khi khởi động và chữ ký của JAR. |
| Không thấy Dialog trên Java | Kiểm phiên bản client và Paper. Trên phiên bản cũ, mở menu rương bằng `/napthe gui`. |
| Bedrock hiện menu rương | Kiểm Geyser/Floodgate và `gui.screen`. Cài Floodgate ở máy nhận giao diện theo cách triển khai của máy chủ. |
| QR hoặc cổng nạp chưa hoạt động | Gõ `/vb kiemtra` để hỏi thử khoá cổng. Kiểm phương thức đang bật, nguồn cấu hình đang dùng trong `/vb status` và trạng thái ghép nối dịch vụ quản trị nếu dùng PayOS. |
| Người chơi báo chưa nạp được | Xem dòng nhắc người chơi nhận được: đang [PvP](#nạp-tiền-và-pvp), hoặc nạp đang bị tắt bằng `/vb tatnap` (`/vb status` cho biết đang tắt gì). |
| Bot Discord không chạy | Gõ `/vb discord status` để xem gói tính năng, kết nối và quyền kênh. |

### Báo lỗi hoặc góp ý

Quản trị viên dùng `/vb baocao` trong game để xem số lỗi cơ sở dữ liệu, I/O và lỗi nội bộ. Gửi báo cáo qua kết nối đã ghép chỉ chuyển số lượng và thời điểm. Website quản trị cần hỗ trợ nhận các số liệu này. Với lỗi cần chia sẻ công khai hoặc góp ý tính năng, dùng GitHub Issues.

Chọn mẫu phù hợp trong [GitHub Issues](https://github.com/Vibestore-vn/Vibestore-Releases/issues/new/choose). Báo lỗi nên ghi
phiên bản PluginNap, nền tảng, phiên bản Minecraft/Java, bước tái hiện và đoạn log liên quan đã ẩn dữ liệu nhạy cảm.
Issues là công khai. Giữ riêng mật khẩu, token, khoá đối tác, mã thẻ và tệp cấu hình chứa các giá trị đó.

## Nội dung trang web

[WEB_HANDOFF.md](WEB_HANDOFF.md) có nội dung sản phẩm và các bước dùng trên website mới.

## Kiểm tra file tải về

Mỗi JAR phát hành đi kèm các file sau.

| File | Là gì |
|---|---|
| `PluginNap-x.y.z.jar` | Plugin |
| `PluginNap-x.y.z.jar.sha256` | Mã SHA-256 của file JAR |
| `PluginNap-x.y.z.jar.integrity`, `PluginNap-x.y.z.jar.integrity.sig` | Chữ ký Ed25519 bằng khoá phát hành chính thức |
| `vibestore-release-public.pem` | Khoá công khai để kiểm chữ ký (cũng có trong repo này) |

Kiểm tra chữ ký (cần JDK 21): tải [`ReleaseIntegrity.java`](ReleaseIntegrity.java) trong repo này, đặt cùng
thư mục với file JAR, hai file `.integrity`, `.integrity.sig` và `vibestore-release-public.pem`, rồi chạy:

```
java ReleaseIntegrity.java verify PluginNap-x.y.z.jar vibestore-release-public.pem
```

Hiện `Vibestore release verified: PluginNap-x.y.z.jar` là đúng file chính thức. Báo lỗi thì đừng dùng file đó.

Dấu vân tay khoá công khai (SHA-256 của khoá dạng DER):
`f20f4453d187bbcaa0e4877ff07a2316976fa1775fe0bedbad8b05b93756bc46`
