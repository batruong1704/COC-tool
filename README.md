# Clash of Critters — Auto Tool

**Let the game play itself.** Auto Tool claims MVP gifts, fishes, joins rallies, runs Artifact Adventure and suggests where to dig in Treasure Hunt for you on LDPlayer, while your PC stays free for everything else.

**Để game tự chạy.** Auto Tool tự nhận quà MVP, câu cá, tham gia rally, chơi Artifact Adventure và gợi ý ô đào trong Treasure Hunt trên LDPlayer, trong khi máy tính của bạn vẫn rảnh tay cho việc khác.

[English](#english) · [Tiếng Việt](#tiếng-việt)

> [!IMPORTANT]
> **English game only.** Auto Tool supports Clash of Critters on LDPlayer when the **in-game language is set to English**. Other game languages are not supported. The 11 languages listed below apply to the tool's own interface, not to the game.
>
> **Chỉ hỗ trợ game tiếng Anh.** Auto Tool chỉ hỗ trợ Clash of Critters trên LDPlayer khi **ngôn ngữ trong game là tiếng Anh**. Các ngôn ngữ khác của game không được hỗ trợ. 11 ngôn ngữ nêu bên dưới là của giao diện tool, không phải của game.

## See it in action

| Claim MVP gifts | Auto fishing |
|:---:|:---:|
| [<img src="media/demo-mvp-gifts.gif" width="260" alt="Claim MVP gifts demo">](media/demo-mvp-gifts.mp4) | [<img src="media/demo-fishing.gif" width="260" alt="Auto fishing demo">](media/demo-fishing.mp4) |
| [Watch the full video (45 s)](media/demo-mvp-gifts.mp4) | [Watch the full video (52 s)](media/demo-fishing.mp4) |

Recorded on real runs, sped up for viewing. **Fishing:** 10 casts, 10 catches, 0 misses. **Rally:** 38 rallies joined, 2,710 points and 250 cans in one session.

![Rally session result](media/rally-result.png)

---

## English

### Features

| Feature | Set it up | Result |
|---|---|---|
| **Claim gifts** | Paste a UID list or choose an ID range | Every MVP Giftbox on the list is claimed. UIDs without a gift are skipped. |
| **Auto fishing** | Choose the number of casts and a multiplier | Casts are fished through to the end, golden fish included, with catches and Gold tallied live. |
| **Join rallies** | Press Start | Open rallies are joined continuously until you stop. Points and cans are totalled per day. |
| **Artifact Adventure** | Set a Torch budget and your rules | Stages, rewards and Zobo encounters are handled within your limits. |
| **Treasure Hunt** | Open the dig board and press Start | Each tile shows its treasure chance and ★ marks the best one. Click to dig or press **Dig suggested tile**; the tool can dig the rest once every treasure is found. |

- Runs entirely inside the emulator, so your mouse and keyboard stay free
- Two windows, two emulators, side by side
- Interface available in 11 languages

### What's new

**4.1.0**: Treasure Hunt gets a **Dig suggested tile** button that digs the ★ tile for you, smoother dig effects, and safer taps: a click made while the game is busy is no longer lost, and a tap the game missed is sent again.

**4.0.0**: New **Treasure Hunt** helper. The tool reads the dig board and the scanner, shows the chance of treasure on every tile and marks the best one to dig. Click a tile to dig it, pick the item when you hit one, and press **Dig the rest** once every treasure is known. If the tool misreads the stage or an item, correct it by hand.

**3.6.1**: Fishing can now claim better fishing rods for you. Turn on the new switch and, whenever the fishing screen says a better rod is ready, the tool collects the Rewards milestones, opens the reward balls and cards, and goes straight back to fishing.

**3.6.0**: Long fishing runs no longer stop on their own after an hour or two, and LDPlayer no longer keeps growing its RAM while you fish. Fishing remembers an unfinished session: stop, close the tool or restart the PC, then press Start again to continue up to your number of casts, with results, Gold and time kept (**New session** starts over). With the new **Auto recovery** switches in Settings, shared by Fishing and Rally, the tool reopens the game if it closes or restarts LDPlayer if it freezes, closes the ads and reward screens that follow, and goes back to fishing. Reopening the game now also works on LDPlayer 14.

**3.5.0**: A new interface: features on a left rail, sub-pages as tabs along the top, and a slimmer settings column that leaves more room for the log, also on small screens. The fishing Multiplier gets − / + buttons, and tap calibration now tunes the next fishing run. Rally adds a new **Statistics** page with a points-per-day chart, optional switches to reopen the game if it closes and to restart a frozen LDPlayer, and steadier Join taps. Rally diagnostic images take far less disk space and are kept for 7 days. BlueStacks support and the dark theme were removed; the tool now runs on LDPlayer 9 only.

**3.4.0**: Insert a UID next in the gift queue, after the current UID. Gift collection now saves the latest session so you can resume it, and more reliably handles the gift selection step. Added BlueStacks support. Rally now handles unexpected screens and tracks runs more clearly.

**3.3.0**: The tool now shows a notice when a new version is available, without interrupting your run. Activation is simpler. Send the 8-character **Machine ID**, then click **Check again** once your computer is activated. Renewals apply automatically. Keys you already bought work until they expire, and valid ones move to the new system automatically. The tool now needs internet access to check keys. Rally scans chat more carefully, closes more popups and avoids counting the same reward twice. You can pause Rally to switch tools, then resume the same session during the UTC day, even after End, or start a new one. New Rally logs and daily stats use UTC+0. **Note:** Rally stats from 3.2.2 and earlier do not appear in this version. Rally session history, stats and logs older than 30 days are removed automatically, except for data from unfinished sessions. Fishing results are saved after each cast.

**3.2.2**: The calculator scans fish records faster and updates remaining gold during the scan. You can view it while auto fishing. Only the latest scan log is saved.

**3.2.0**: Fishing adds a **species gold table**. Leave the game on the idle fishing screen or open the fish collection, then press **Scan again** to see each species' weight, current gold, maximum and what is still left. The catch log now records the yellow bonus that slides away, not the silver number beside the fish icon. Rally adds a **Stats** page for one day or every day: joins, entries, cancels, points and cans.

**3.1.0**: Gift claiming picks up where you left off. Stop and press Start again, and your results, gifts and pinball carry on instead of starting over. A new **Add UID** button slots extra UIDs in while it runs; they are handled right after the current one.

**3.0.4**: Sharper fishing. Golden zones, even the narrowest, are hit reliably (100 of 100 casts landed in testing). Any portrait 9:16 LDPlayer resolution is now supported, including 1080×1920 and 900×1600.

**3.0.3**: Redesigned interface with a compact sidebar, clearer summary tiles and a daily Rally summary.

### Requirements

- 64-bit Windows
- Internet access to activate and check your key
- LDPlayer 9 with Clash of Critters installed
- **In-game language set to English.** Switch it before you start the tool, whichever language you choose for the tool itself

**One-click setup:** on first launch, press **Configure LDPlayer** and the tool sets the emulator's resolution and ADB for you. No manual LDPlayer settings needed.

### Installation

1. Go to the **Releases** page of this repository.
2. Download `ClashOfCritters-Du-Setup.exe` from the latest release.
3. Run the installer. No administrator rights are required. Launch **Clash of Critters** from your desktop when it finishes.

Updates are delivered through the app. It connects to GitHub shortly after startup and every 6 hours to check for a new version. Nothing is installed until you click **Update**. This repository distributes the installer only; source code is not included.

### Activation

On first launch, the **Activation** window shows an 8-character **Machine ID**. Each key covers one computer.

1. Click **Copy ID**.
2. Email the Machine ID to either address below, together with the plan you want and your preferred payment method:
   - truong.truongbacat@gmail.com
   - trinhtienquang2002@gmail.com
3. When the seller confirms that your computer is activated, click **Check again**. If you receive a key such as `COC-XXXX-XXXX-XXXX` instead, paste it into **Key** and click **Continue**.

The tool remembers your activation. Renewals apply automatically. Reinstalling Windows or replacing drive `C:` can change the Machine ID; contact the seller to move your key.

- **Offline use:** `COC-…` keys work for up to 24 hours after the last successful check. Older keys that start with `v2.` work offline until they expire, unless the seller has locked them.
- **Can't connect?** Click **Can't connect? Copy offline code** and send both lines to the seller.
- **Data sent:** key checks send your Machine ID data, computer name and tool version, plus any key you enter, to the license server. Your IP address may be stored to limit repeated requests. When an older key moves to the new system, the tool also sends that key, the Windows MachineGuid and the drive `C:` serial number for verification. The server does not store that older key or those two values. It stores a hash to prevent the key from being imported again.

### Pricing

All prices are in USD. One key activates one computer.

| Plan | Price | Per month | |
|---|---|---|---|
| Trial, 3 days | $1 | | Try before you buy |
| 1 month | $10 | $10 | |
| 2 months | $15 | $7.50 | Save 25% |
| **3 months** | **$18** | **$6** | ⭐ **Best value, save 40%** |
| Lifetime | $50 | | One-time payment, no expiry |

Need it on another computer? Each additional computer requires its own key.

### Fair-use notice

Auto Tool only interacts with the game inside the emulator. Automated play may be detected by the game and can lead to account restrictions. We recommend starting on a secondary account with a small UID list.

---

## Tiếng Việt

### Tính năng

| Chức năng | Bạn chỉ cần | Kết quả |
|---|---|---|
| **Nhận quà** | Dán danh sách UID hoặc chọn dải ID | Nhận toàn bộ hộp quà MVP trong danh sách, UID không có quà tự động bỏ qua. |
| **Tự câu cá** | Chọn số lượt và hệ số | Câu trọn từng lượt, kể cả cá vàng, thống kê số cá và Gold theo thời gian thực. |
| **Tham gia rally** | Bấm Bắt đầu | Liên tục vào các rally đang mở cho đến khi bạn dừng, điểm và lon được cộng theo ngày. |
| **Artifact Adventure** | Đặt số Torch và luật chơi | Tự qua stage, nhận thưởng và xử lý Zobo trong giới hạn bạn đặt. |
| **Treasure Hunt** | Mở bàn đào rồi bấm Bắt đầu | Hiện % có kho báu trên từng ô, ★ là ô nên đào. Bấm ô hoặc nút **Đào ô gợi ý** để đào, tool tự đào nốt khi đã biết hết chỗ. |

- Chạy hoàn toàn trong giả lập, chuột và bàn phím vẫn rảnh
- Hai cửa sổ chạy song song trên hai giả lập
- Giao diện 11 ngôn ngữ

### Có gì mới

**4.1.0**: Treasure Hunt có nút **Đào ô gợi ý** để đào ngay ô ★, hiệu ứng đào mượt hơn, và bấm chắc hơn: lần bấm lúc game đang bận không còn bị bỏ qua, game không nhận thì tool tự bấm lại.

**4.0.0**: Thêm trợ thủ **Treasure Hunt**. Tool đọc bàn đào và máy quét, hiện % có kho báu trên từng ô và đánh dấu ô nên đào. Bấm ô để đào, chọn item khi trúng, bấm **Tự đào nốt** khi đã biết hết chỗ. Tool đọc sai stage hay item thì sửa tay được.

**3.6.1**: Câu cá có thể tự nhận cần câu tốt hơn. Bật công tắc mới, mỗi khi màn câu báo có cần tốt hơn, tool nhận các mốc Rewards, mở bóng thưởng và thẻ, rồi quay lại câu ngay.

**3.6.0**: Câu cá lâu không còn tự dừng sau một, hai giờ, và LDPlayer không còn phình RAM khi câu. Câu cá nhớ phiên đang dở: dừng, tắt tool hay khởi động lại máy rồi bấm chạy lại là câu tiếp cho đủ số lượt, giữ nguyên kết quả, Gold và thời gian (**Phiên mới** để câu lại từ đầu). Với các công tắc **Tự xử lý sự cố** mới trong Cấu hình, dùng chung cho Câu cá và Rally, tool tự mở lại game khi bị đóng hoặc khởi động lại LDPlayer khi bị đơ, đóng quảng cáo và màn quà hiện ra sau đó, rồi câu tiếp. Tự mở lại game nay chạy cả trên LDPlayer 14.

**3.5.0**: Giao diện mới: chức năng ở cột bên trái, các trang con thành tab trên cùng, cột cài đặt gọn hơn để phần log rộng hơn, dùng tốt cả trên màn hình nhỏ. Ô Hệ số câu cá có nút − / +, và kết quả hiệu chuẩn nút bấm được dùng để canh cú bấm cho lần câu sau. Rally có trang **Thống kê** mới với biểu đồ điểm theo ngày, công tắc tự mở lại game khi bị đóng và tự khởi động lại LDPlayer khi bị đơ, và bấm Join chắc tay hơn. Ảnh chẩn đoán Rally tốn ít dung lượng hơn nhiều và chỉ giữ 7 ngày. Bỏ hỗ trợ BlueStacks và giao diện tối; tool chỉ chạy với LDPlayer 9.

**3.4.0**: Chèn UID vào lượt kế tiếp sau UID đang xử lý trong hàng chờ nhận quà. Nhận quà lưu phiên gần nhất để tiếp tục và xử lý bước chọn quà ổn định hơn. Bổ sung hỗ trợ BlueStacks. Rally xử lý màn hình bất thường và theo dõi lượt chạy rõ hơn.

**3.3.0**: Tool hiện thông báo khi có phiên bản mới và không làm dừng việc đang chạy. Kích hoạt dễ hơn. Gửi **Machine ID** gồm 8 ký tự, khi được cấp key thì bấm **Check again** là dùng được. Gia hạn xong, tool tự nhận hạn mới. Key đã mua vẫn dùng được đến hết hạn, key còn hạn tự chuyển sang hệ thống mới. Tool cần Internet để kiểm tra key. Rally quét chat kỹ hơn, đóng được thêm nhiều màn lạ và tránh cộng trùng phần thưởng. Bạn có thể tạm dừng Rally để chuyển chức năng rồi tiếp tục phiên cũ trong cùng ngày UTC, kể cả sau khi bấm Kết thúc, hoặc bắt đầu phiên mới. Nhật ký Rally mới và thống kê theo ngày dùng UTC+0. **Lưu ý:** thống kê Rally từ 3.2.2 trở về trước không hiện trong bản này. Lịch sử phiên, thống kê và nhật ký Rally quá 30 ngày được tự động xoá, trừ dữ liệu của phiên chưa kết thúc. Kết quả câu cá được lưu sau mỗi lượt.

**3.2.2** giới thiệu **Công cụ tính** với quét danh sách cá nhanh hơn và cập nhật điểm còn lại ngay trong lúc quét. Có thể mở xem khi đang tự câu. Công cụ chỉ giữ log của lần quét gần nhất.

**3.2.0**: Câu cá có **Bảng điểm vàng cá**. Để game ở màn câu đang rảnh hoặc mở sẵn kho cá, rồi bấm **Quét lại** để xem cân nặng, điểm vàng hiện tại, điểm tối đa và phần còn thu được của từng loài. Cột điểm vàng ghi chữ vàng cộng điểm vừa trượt đi, không còn lấy số bạc cạnh icon cá. Rally có mục **Thống kê** theo một ngày hoặc tất cả ngày: số lần xin, vào được, hủy, điểm và lon.

**3.1.0**: Nhận quà chạy tiếp đúng chỗ đã dừng. Bấm Dừng rồi Bắt đầu lại, kết quả, số quà và pinball vẫn giữ nguyên thay vì chạy lại từ đầu. Nút **Thêm UID** mới cho chen thêm UID khi đang chạy, UID mới được xử lý ngay sau lượt hiện tại.

**3.0.4**: Câu cá chuẩn hơn. Bấm trúng vùng vàng kể cả khi rất hẹp (thử nghiệm 100/100 lượt câu được cá). Hỗ trợ mọi độ phân giải LDPlayer dọc 9:16, gồm cả 1080×1920 và 900×1600.

**3.0.3**: Giao diện mới với thanh bên thu gọn, ô thống kê rõ ràng hơn và tổng hợp Rally theo ngày.

### Yêu cầu

- Windows 64-bit
- Internet để kích hoạt và kiểm tra key
- LDPlayer 9 đã cài Clash of Critters
- **Ngôn ngữ trong game là tiếng Anh.** Hãy chuyển game sang tiếng Anh trước khi chạy tool, dù giao diện tool đang dùng ngôn ngữ nào

**Thiết lập một chạm:** lần đầu mở tool, bấm **Configure LDPlayer**, tool tự đặt độ phân giải và bật ADB cho giả lập. Không cần tự chỉnh gì trong LDPlayer.

### Cài đặt

1. Vào mục **Releases** của repo này.
2. Tải `ClashOfCritters-Du-Setup.exe` ở bản mới nhất.
3. Chạy bộ cài, không cần quyền quản trị. Cài xong, mở **Clash of Critters** từ màn hình Desktop.

Các bản cập nhật được nhận ngay trong ứng dụng. Tool kết nối GitHub để kiểm tra bản mới sau khi mở và mỗi 6 giờ. Tool chỉ cài khi bạn bấm **Cập nhật**. Repo này chỉ phát hành bộ cài, không chứa mã nguồn.

### Kích hoạt

Lần đầu mở tool, hộp **Activation** hiện **Machine ID** gồm 8 ký tự. Mỗi key dùng cho một máy.

1. Bấm **Copy ID**.
2. Gửi Machine ID qua email tới một trong hai địa chỉ dưới đây, kèm gói muốn mua và hình thức thanh toán:
   - truong.truongbacat@gmail.com
   - trinhtienquang2002@gmail.com
3. Khi người bán báo đã kích hoạt, bấm **Check again**. Nếu nhận được key dạng `COC-XXXX-XXXX-XXXX`, dán key vào ô **Key** rồi bấm **Continue**.

Tool sẽ nhớ kích hoạt trên máy này. Gia hạn xong, tool tự nhận hạn mới. Cài lại Windows hoặc thay ổ `C:` có thể làm Machine ID thay đổi; hãy liên hệ người bán để chuyển key.

- **Khi mất mạng:** key `COC-…` dùng được tối đa 24 giờ kể từ lần kiểm tra thành công gần nhất. Key cũ bắt đầu bằng `v2.` dùng được đến hết hạn, trừ khi người bán đã khoá key.
- **Không kết nối được?** Bấm **Can't connect? Copy offline code** rồi gửi cả hai dòng cho người bán.
- **Dữ liệu gửi đi:** khi kiểm tra key, tool gửi dữ liệu Machine ID, tên máy, phiên bản tool và key bạn nhập (nếu có) đến máy chủ key. Máy chủ có thể lưu địa chỉ IP để giới hạn số lần gửi yêu cầu. Khi chuyển key cũ sang hệ thống mới, tool gửi thêm key cũ, MachineGuid của Windows và serial ổ `C:` để kiểm tra. Máy chủ không lưu key cũ và hai giá trị này, chỉ lưu một mã băm để key không bị chuyển hai lần.

### Bảng giá

Giá tính bằng USD. Mỗi key kích hoạt một máy tính.

| Gói | Giá | Mỗi tháng | |
|---|---|---|---|
| Dùng thử 3 ngày | $1 | | Trải nghiệm trước khi mua |
| 1 tháng | $10 | $10 | |
| 2 tháng | $15 | $7,5 | Tiết kiệm 25% |
| **3 tháng** | **$18** | **$6** | ⭐ **Lợi nhất, tiết kiệm 40%** |
| Vĩnh viễn | $50 | | Trả một lần, không hết hạn |

Dùng thêm máy khác thì mỗi máy cần một key riêng.

### Lưu ý khi sử dụng

Auto Tool chỉ thao tác với game bên trong giả lập. Game có thể phát hiện thao tác tự động và hạn chế tài khoản. Nên bắt đầu bằng tài khoản phụ với danh sách UID nhỏ.
