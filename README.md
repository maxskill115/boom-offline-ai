<div align="center">

# 💣 Boom Offline AI

### Phục dựng & Mở rộng Trải nghiệm Boom Online / Crazy Arcade BnB Đa Nền Tảng bằng AI

[![Release](https://img.shields.io/badge/Tải_Game-GitHub_Releases-ff9800?style=for-the-badge&logo=github)](https://github.com/maxskill115/boom-offline-ai/releases/latest)
[![Platforms](https://img.shields.io/badge/Nền_tảng-Android_C++_%7C_Windows_%7C_R36S_%7C_HTML5-1e88e5?style=for-the-badge)](#tải-game--cài-đặt-nhanh)
[![Maps](https://img.shields.io/badge/Bản_đồ_AI-992_Maps_15×13-43a047?style=for-the-badge)](#dự-án-dựng-bản-đồ--chế-độ-chơi-bằng-ai)
[![Non-Commercial](https://img.shields.io/badge/Mục_đích-Vì_Cộng_Đồng_·_Phi_Thương_Mại-8e24aa?style=for-the-badge)](#bản-quyền-tài-nguyên--mục-đích-phi-thương-mại)

**992 Bản đồ · 10 Chế độ chơi · 65 Màn Cốt truyện · 40 Màn Quái vật · 9 Boss 2 giai đoạn · AI Máy 5 phong cách · 99 Thú cưng · Chơi Mạng LAN Wi-Fi Xuyên Nền Tảng (60 FPS)**

<br>

![Màn hình chính Boom Offline AI](images/hero-main-menu.png)

</div>

---

> [!IMPORTANT]
> ### ⚖️ Bản quyền Tài nguyên & Mục đích Phi thương mại
> - **Nguồn gốc tài nguyên:** Toàn bộ tài nguyên hình ảnh (nhân vật, bản đồ, trang phục, thú cưng, hiệu ứng) và âm thanh / nhạc nền trong trò chơi thuộc bản quyền của tựa game gốc **Boom Online / Crazy Arcade BnB** (*Nexon / VNG*).
> - **Vì cộng đồng — Không kinh doanh:** Ứng dụng **`boom-offline-ai`** được xây dựng hoàn toàn **miễn phí vì cộng đồng**, phục vụ mục đích **lưu giữ kỷ niệm tuổi thơ, nghiên cứu kỹ thuật lập trình game đa nền tảng & ứng dụng AI**, **tuyệt đối KHÔNG sử dụng cho mục đích kinh doanh, thương mại, thu phí hay gắn quảng cáo dưới mọi hình thức**.

---

## 🤖 Dự án Dựng Bản Đồ & Chế Độ Chơi bằng AI

Điểm đặc biệt của **[boom-offline-ai](https://github.com/hoanghanhdevvn/boom-offline-ai)** là toàn bộ hệ thống **bản đồ, luật chơi, trí tuệ nhân tạo của Bot và kiến trúc Engine đa nền tảng** đều được thiết kế, tái tạo và kiểm thử tự động bằng **AI**:

1. **Tái tạo tự động 992 Bản đồ chuẩn `15×13` bằng AI:**
   - Dựng lại cấu trúc từng ô gạch từ kho ảnh bản đồ thu nhỏ (*minimap*) và trích xuất khung hình video tư liệu.
   - Thuật toán AI tự động nhận diện vật cản lớn nhiều ô (*cối xay gió, lều tuyết, hồ nước, cây cổ thụ, tháp cao đi xuyên tán lá*), tự suy luận lớp nền liền mạch bên dưới các thùng gỗ phá được và ghép khớp với **52 bộ gạch chủ đề (Tilesets)**.
   - Rà soát tự động **100% (992/992 map)** bằng thuật toán tìm đường BFS để đảm bảo không có bất kỳ điểm xuất phát nào bị kẹt góc (`self-trap = 0`) và ghép **9 Boss đúng môi trường sinh thái** trên các đấu trường rộng thoáng (*Hải mã Vương / Hải cẩu ở map băng tuyết & đại dương, Người Cây ở map rừng, Rô-bốt ở map nhà máy...*).
2. **Dựng trọn bộ 10 Chế độ chơi & Cơ chế Online bằng AI:**
   - Từ đấu **Thường**, **Siêu chiến binh**, **Mưa bom**, **Điểm sao (5★)** đến các chế độ đặc trưng thời kỳ Boom Online như **Phá căn cứ**, **Cướp cờ (2 đội hồi sinh)**, **Ma cà rồng (Lây nhiễm)**, **Đào kho báu**, **Sinh tồn Bo hẹp (Battle Royale)**, **Cốt truyện 2 phần (65 màn)** và **Quái vật (8 đợt · 40 màn)**.
   - Mô phỏng chuẩn xác các cơ chế bản đồ động: **Băng chuyền đẩy người & bom**, **Bụi cây tàng hình thật** (ẩn cả bóng/tên với phe địch + rung bụi), **Hố dịch chuyển (Portal)** và **Nền băng trơn**.
3. **AI Máy (Smart Bots) 5 Phong cách chiến đấu:**
   - Máy không đi ngẫu nhiên mà được phân thành 5 cá tính: *Hộ vệ* (ưu tiên số 1 chạy tới cứu đồng đội hoặc phóng phi tiêu cứu từ xa, tuyệt đối tránh đặt bom bóp team), *Chiến binh áp sát*, *Pháo thủ rải bom chuỗi*, *Chuyên gia gài bẫy bụi cây/mìn*, và *Thợ săn vật phẩm*.
4. **Engine C++17 SDL2 Native (`0 MB RAM mmap`) & HTML5 Đồng bộ Xuyên Nền Tảng:**
   - Gói toàn bộ `21.393` tệp tài nguyên vào 1 tệp `boom.pak` duy nhất ánh xạ trực tiếp từ bộ nhớ (`mmap`), chạy mượt **60 FPS** ngay cả trên máy cầm tay giá rẻ RAM 512MB–1GB (R36S), điện thoại Android, Windows PC lẫn Trình duyệt Web, đồng thời **chơi chung phòng mạng LAN Wi-Fi (`TCP 47777` / `UDP 47778`)** giữa mọi thiết bị mà không lệch trạng thái (`desync = false`).

---

## 🎮 Hình ảnh Thực chiến & Tính năng Nổi bật

<div align="center">

### Thực chiến 4 Người · Cướp Cờ · Thú Cưng · Thẻ Tên VIP Động & Phi Thuyền Tiếp Tế
![Thực chiến Boom Offline AI](images/hero-action-gameplay.png)

<br>

### Tổng hợp Hệ sinh thái Chế độ chơi (Boss 2 Giai Đoạn · Phòng LAN · Tủ Đồ VIP · Cửa Hàng Gacha)
![Tổng hợp 4 tính năng Boom Offline AI](images/showcase-4-in-1.png)

</div>

---

## 📦 Tải Game & Cài Đặt Nhanh

Tải trực tiếp các bản đóng gói sẵn đầy đủ tài nguyên tại mục **[GitHub Releases](https://github.com/maxskill115/boom-offline-ai/releases/latest)**:

| Nền tảng | Tệp tải xuống (trong Releases) | Hướng dẫn cài đặt & sử dụng |
| :--- | :--- | :--- |
| 🤖 **Android (C++17 SDL2 Thuần)** *(Khuyên dùng)* | [`BoomOffline-Android-Native-C++.apk`](https://github.com/maxskill115/boom-offline-ai/releases/latest) | Hỗ trợ Android 5.0+ (`arm64-v8a` & `armeabi-v7a`). Cài thẳng file `.apk`, không phụ thuộc WebView, siêu mượt, nhận trực tiếp tay cầm máy chơi game Android (*RG557, Retroid, Odin...*) & cảm ứng đa điểm bong bóng nước. |
| 📱 **Android (WebView)** | [`BoomOffline-Android-WebView.apk`](https://github.com/maxskill115/boom-offline-ai/releases/latest) | Hỗ trợ Android 7.0+. Bản chạy trên nhân WebView hệ thống (có thể cài song song cùng bản C++ thuần). |
| 💻 **Windows PC (64-bit)** | [`BoomOffline-Windows-PC-x64.zip`](https://github.com/maxskill115/boom-offline-ai/releases/latest) | Giải nén ra thư mục rồi chạy `boom_native.exe` là chơi ngay (đã kèm đủ `.dll` và `boom.pak`, không cần cài đặt). |
| 🕹️ **ArkOS & Máy cầm tay Linux ARM64** *(R36S / RG351 / RG353 / RG35XX / RGB30 / TrimUI)* | [`BoomOffline-ArkOS-R36S-PortMaster.zip`](https://github.com/maxskill115/boom-offline-ai/releases/latest) | Tương thích trực tiếp **ArkOS** (cả 1 thẻ & 2 thẻ TF2, **không bắt buộc cài PortMaster**), AmberELEC, Rocknix, MuOS, Knulli, CrossMix. Giải nén thẳng vào `EASYROMS/ports/` rồi mở mục **Ports → BoomOffline**. |
| 🌐 **Trình duyệt Web / HTML5** *(PC · Mac · iPhone · iPad)* | [`BoomOffline-HTML5-Web.zip`](https://github.com/maxskill115/boom-offline-ai/releases/latest) | Giải nén có ngay **2 cách chơi**: <br>1️⃣ Mở trực tiếp **`BoomOffline-HTML5.html`** (1 file duy nhất, nhấp đúp chạy ngay không cần mạng/Server). <br>2️⃣ Chạy **`BoomWebLAN.exe`** (Windows) hoặc `python3 server_web_lan.py` (Mac/Linux) để phát Web qua Wi-Fi cho **iPhone / iPad / Điện thoại** vào trình duyệt chơi ngay & kết nối **Mạng LAN xuyên thiết bị**! |

---

## ⌨️ Điều Khiển & Gán Phím Tự Do

Trò chơi tự động chuyển đổi giao diện điều khiển giữa **Cảm ứng đa điểm**, **Bàn phím** và **Tay cầm vật lý** (có mục **Gán lại từng phím & nút tay cầm** trong *Cài đặt → Gán phím / Nút tay cầm*, kèm sẵn 3 bộ phím mẫu *Mặc định WASD*, *Kiểu Boom VNG* và *2 Tay JKLI*):

| Chức năng | Bàn phím (Mặc định) | Tay cầm (Xbox / PS / Switch / R36S) | Cảm ứng (Điện thoại / Tablet) |
| :--- | :--- | :--- | :--- |
| **Di chuyển** | `W A S D` hoặc `↑ ↓ ← →` | `Cần Analog Trái` hoặc `D-Pad` | Phím 4 hướng hoặc Cần Analog nổi |
| **Đặt Bom / Chọn** | `Space` / `J` / `Enter` | Nút `A` | Nút bóng nước **A** |
| **Kim chích bóng · Khiên / Lùi** | `Left Shift` / `K` / `Esc` | Nút `B` | Nút bóng nước **B** |
| **Găng ném bom · Phi tiêu** | `C` / `L` | Nút `X` | Nút bóng nước **X** |
| **Nhảy lò xo · Đặt mìn đất** | `V` / `I` | Nút `Y` | Nút bóng nước **Y** |
| **Biểu cảm trong trận** | Phím `1` · `2` · `3` · `4` | Chạm thanh biểu cảm HUD | Chạm thanh biểu cảm HUD |
| **Tạm dừng / Menu** | `P` / `Esc` | `START` *(R36S: `SELECT + START` thoát nhanh)* | Nút **❚❚** góc trên phải |
| **Bảng hướng dẫn / Toàn màn** | `F1` / `F11` (`Alt + Enter`) | Chọn trong Menu Tạm dừng | Chọn trong Menu Tạm dừng |

---

## 🌐 Hướng dẫn Chơi Mạng LAN 2–4 Máy Xuyên Nền Tảng

- **Kết nối chung mạng nội bộ:** Các máy chỉ cần nối chung một mạng Wi-Fi / LAN (hoặc **1 điện thoại bật Điểm phát sóng di động / Hotspot** không cần bật 4G, các máy khác bắt Wi-Fi đó).
- **Tương thích chéo 100%:** Một phòng 4 người có thể gồm đồng thời **Điện thoại Android + Máy tính Windows + Máy cầm tay R36S + iPhone/iPad mở Trình duyệt Web** (qua `BoomWebLAN.exe`) cùng đấu Đội, Cướp cờ, Sinh tồn hoặc hợp sức săn Boss & Quái vật!
- **Tối ưu chống lag mạng LAN:** Giao thức lockstep gộp cặp nhịp `30Hz`, loại bỏ gói dội ngược (*Zero-Echo*), tự tắt sóng quảng bá UDP khi vào trận và bắc cầu trực tiếp trên luồng C++/Java `< 0.3ms`.

---

## ❤️ Lời Cảm Ơn & Miễn Trừ Trách Nhiệm

- Dự án được chia sẻ **phi lợi nhuận vì cộng đồng yêu thích dòng game đặt bom nước cổ điển**.
- Mọi quyền sở hữu trí tuệ đối với hình ảnh sprite, thiết kế nhân vật và âm nhạc gốc thuộc về **Nexon (Crazy Arcade BnB)** và nhà phát hành **VNG (Boom Online)**. Nếu có bất kỳ yêu cầu nào liên quan đến bản quyền từ chủ sở hữu hợp pháp, vui lòng liên hệ qua trang Issues của kho lưu trữ để đội ngũ phản hồi và gỡ bỏ kịp thời.
