# ESP32 Wi-Fi RGB LED Controller + MIT App Inventor

> **Nguồn gốc:** đây là dự án của **Lucca Rodrigues – kênh YouTube [Lucca's Lab](https://www.youtube.com/channel/UCjpQ2w6Di2f-tyCiK6mVGlA)**. Tác giả cảm ơn Rui Santos ([Random Nerd Tutorials](https://randomnerdtutorials.com/)) và Eduardo Quirino ([@qrno](https://github.com/qrno)).
> Mã nguồn ESP32 và file App Inventor được **giữ nguyên như bản gốc**, README gốc ở [`ORIGINAL_README.md`](ORIGINAL_README.md). Repo này lưu lại dự án mình đã **dùng để học, chạy thử và phân tích** về điều khiển thiết bị IoT qua Wi-Fi. Phần phân tích, đánh giá ưu nhược điểm và hướng cải tiến bên dưới do mình viết.

Ứng dụng Android làm bằng **MIT App Inventor** có 3 thanh trượt Red/Green/Blue (0–255). Khi bấm nút, app gửi yêu cầu HTTP tới web server trên **ESP32**, và ESP32 xuất **PWM** điều chỉnh độ sáng 3 kênh của LED RGB để trộn màu.

---

## 👥 Sinh viên thực hiện

| STT | Họ và tên | GitHub |
|:-:|---|---|
| 1 | Lại Đỗ Minh Quân | [@MinhQuan1411](https://github.com/MinhQuan1411) |
| 2 | Nguyễn Vũ Thanh | [@JustStarbon112](https://github.com/JustStarbon112) |
| 3 | Hồ Ấn Triệu | [@HoAnTrieu](https://github.com/HoAnTrieu) |
| 4 | Nguyễn Thị Thủy Tiên | [@ohgum998-max](https://github.com/ohgum998-max) |

## 1. Kiến trúc

```mermaid
flowchart LR
    subgraph APP["📱 Android – MIT App Inventor"]
        SL["🎚️ Slider R · G · B<br/>0–255"] --> PAD["Chèn 0 cho đủ 3 chữ số"] --> BTN["🔘 Button → Web1.Url<br/>http://IP-ESP32/led/RRRGGGBBB"]
    end
    subgraph ESP["🎛️ ESP32 · Wi-Fi STA · WiFiServer :80"]
        RQ["Đọc request<br/>tìm 'GET /led/'"] --> PARSE["R = ký tự 9–11<br/>G = 12–14 · B = 15–17"] --> PWM["ledcWrite kênh 0/1/2<br/>5 kHz · 8 bit"]
    end
    LED["🌈 LED RGB<br/>GPIO16 R · GPIO18 G · GPIO21 B"]
    BTN -->|"HTTP GET"| RQ
    PWM --> LED
    RQ -.->|"trang HTML"| BTN

    classDef input fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D47A1
    classDef ctrl fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
    classDef comm fill:#FFF8E1,stroke:#F9A825,stroke-width:2px,color:#E65100
    classDef proc fill:#EDE7F6,stroke:#5E35B1,stroke-width:2px,color:#311B92
    classDef store fill:#E0F7FA,stroke:#00ACC1,stroke-width:2px,color:#006064
    classDef out fill:#FFEBEE,stroke:#E53935,stroke-width:2px,color:#B71C1C
    class SL,PAD,BTN input
    class RQ comm
    class PARSE,PWM ctrl
    class LED out
    style APP fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
    style ESP fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
```

<sub>🟦 Đầu vào / cảm biến · 🟩 Vi điều khiển / bộ điều khiển · 🟨 Truyền thông · 🟪 Xử lý / AI · 🩵 Lưu trữ / Cloud · 🟥 Đầu ra / cơ cấu chấp hành</sub>

**Giao thức:** `GET /led/RRRGGGBBB`, mỗi kênh đúng 3 chữ số. Ví dụ `/led/255000128` cho màu hồng tím.
App tự chèn số 0 ở đầu: giá trị nhỏ hơn 10 thì thêm "00", nhỏ hơn 100 thì thêm "0".

## 2. Cách hoạt động chi tiết
- **Kết nối Wi-Fi:** ESP32 chạy chế độ *station*, kết nối bằng `ssid`/`password` khai báo trong code, rồi in IP ra Serial (115200 baud). IP này phải được nhập vào khối `Web1.Url` của app (mặc định `192.168.1.114`).
- **PWM:** dùng `ledcSetup` ở tần số 5 kHz, độ phân giải 8 bit (0–255), 3 kênh LEDC 0/1/2 gắn vào GPIO16/18/21. Tần số 5 kHz đủ cao để mắt không thấy nhấp nháy.
- **Web server:**
  - Đọc request từng ký tự, cộng dồn vào chuỗi `header`.
  - Khi gặp dòng trống (kết thúc phần header HTTP): trả `200 OK`, tách giá trị R/G/B theo vị trí ký tự cố định, gọi `ledcWrite`, rồi trả trang HTML hiển thị giá trị RGB hiện tại.
  - Đóng kết nối sau mỗi request (`Connection: close`).
- **App Inventor:**
  - Giao diện gồm 3 `Slider` (0–255), 3 `Label`, 1 `Button`, 1 thành phần `Web`.
  - Khối lệnh (blocks) ghép URL rồi gọi `Web1.Get`.

## 3. Cấu trúc thư mục

| Đường dẫn | Nội dung |
|---|---|
| `esp32_rgb/esp32_rgb.ino` | Firmware ESP32: web server + PWM |
| `app_inventor/ESP32_Wi_Fi_Test.aia` | Project MIT App Inventor; import tại [ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu) |
| `ORIGINAL_README.md` | README gốc của tác giả |

## 4. Cài đặt và chạy
1. **Phần cứng:** LED RGB **cathode chung** (chân chung nối GND). Mắc chân R → GPIO16, G → GPIO18, B → GPIO21, mỗi chân qua điện trở 220–330 Ω.
2. Arduino IDE + **ESP32 core 2.x**. Code dùng `ledcSetup`/`ledcAttachPin`, nên với core 3.x phải đổi sang `ledcAttach(pin, freq, res)`.
3. Sửa `ssid` và `password` trong `esp32_rgb.ino`, nạp code, mở Serial Monitor để lấy IP.
4. Import file `.aia` vào App Inventor, sửa IP trong khối `Web1.Url`, build APK hoặc chạy bằng app *MIT AI2 Companion*.
5. Điện thoại và ESP32 phải **cùng một mạng Wi-Fi**. Có thể thử nhanh bằng trình duyệt: `http://<IP>/led/255000000` cho màu đỏ.

## 5. Ưu điểm
- Đơn giản và dễ hiểu: chỉ cần ESP32, LED RGB và điện thoại, không cần server trung gian hay cloud.
- PWM phần cứng LEDC cho 16,7 triệu màu (256³), mượt và không nhấp nháy.
- App không cần viết code Java/Kotlin, kéo thả được. Giao thức URL dễ thử bằng trình duyệt.
- Dễ mở rộng sang các thiết bị khác chỉ cần điều khiển bằng PWM (quạt, đèn dimmer).

## 6. Nhược điểm / lỗi còn tồn tại
1. **Lỗi trong code gốc:** dòng `else currentLine == "";` dùng phép **so sánh `==`** thay vì phép gán `=`, nên `currentLine` không bao giờ được xoá sau mỗi dòng header. Điều kiện "gặp dòng trống" (`currentLine.length() == 0`) vì vậy không còn đúng sau dòng đầu tiên. Lần theo code: sau dòng `GET …` đầu tiên, `currentLine` luôn khác rỗng, nên khi gặp dòng trống kết thúc header thì nhánh trả lời **không bao giờ được thực thi**. Server không phản hồi, LED không đổi màu, kết nối chỉ kết thúc khi phía app tự ngắt (timeout). Cần sửa thành `currentLine = "";`.
2. **Phân tích request bằng vị trí ký tự cố định** (`substring(9,12)`…). Request sai định dạng (thiếu số 0 đệm, có query string) sẽ cho giá trị sai. Giá trị cũng **không được kiểm tra phạm vi** 0–255: `/led/999…` sẽ ghi 999 vào PWM 8 bit.
3. Chuỗi `header` cộng dồn toàn bộ request mà **không giới hạn độ dài**, và vòng `while (client.connected())` **không có timeout**. Một client treo hoặc gửi request dài có thể chặn server hoặc làm cạn RAM.
4. **SSID/mật khẩu Wi-Fi viết cứng** trong code; **IP ESP32 viết cứng** trong app. IP do DHCP cấp có thể thay đổi sau khi khởi động lại router.
5. Chỉ hỗ trợ **LED cathode chung**. LED anode chung sẽ bị đảo màu (255 thành tắt).
6. Không có xác thực hay HTTPS: ai cùng mạng LAN cũng điều khiển được. Không phản hồi trạng thái thật về app: app gửi mà không đọc kết quả.
7. Dùng API LEDC của **ESP32 core 2.x**, nên không biên dịch được trên core 3.x nếu không sửa.
8. Mỗi lần đổi màu phải bấm nút, không cập nhật liên tục khi kéo thanh trượt.

## 7. Hướng khắc phục & tối ưu
- Sửa `currentLine = "";`. Chuyển sang thư viện **`WebServer`** (ESP32 core) hoặc **ESPAsyncWebServer** với route `/led?r=..&g=..&b=..`, dùng `server.arg()` và `constrain(v, 0, 255)`.
- Dùng **mDNS** (`esp32rgb.local`) để app không phụ thuộc IP. Dùng **WiFiManager** để nhập Wi-Fi qua trang cấu hình thay vì ghi cứng trong code.
- Kéo thanh trượt là gửi ngay (sự kiện `PositionChanged` có giới hạn tần suất), hoặc dùng **WebSocket/MQTT** để cập nhật thời gian thực hai chiều.
- Hỗ trợ LED anode chung (đảo giá trị `255 - v`), hiệu chỉnh **gamma** cho màu tự nhiên hơn, thêm hiệu ứng (fade, rainbow), lưu màu cuối vào `Preferences`.
- Thêm xác thực (token), trả JSON trạng thái, và chuyển sang API `ledcAttach` của core 3.x.

## 🔐 Lỗ hổng còn tồn tại & hướng khắc phục (dành cho người tải về sử dụng)

> Đánh giá tĩnh mã nguồn ngày 13/12/2026. Dự án phục vụ **học tập**, chưa được kiểm thử bảo mật để dùng trong môi trường thật. Nếu tải về sử dụng, hãy đọc bảng dưới và khắc phục các mục 🔴 trước khi triển khai.

| # | Lỗ hổng | Vị trí | Mức | Rủi ro | Cách khắc phục |
|:-:|---|---|:-:|---|---|
| 1 | Web server điều khiển LED không xác thực | `esp32_rgb/esp32_rgb.ino` (`GET /led/RRRGGGBBB`) | 🟠 Trung bình | Ai cùng mạng Wi-Fi đều đổi được màu LED; App Inventor gửi lệnh qua HTTP thường | Thêm token trong query/header và kiểm tra trên ESP32; chỉ dùng trong mạng tin cậy |
| 2 | Không có timeout cho client, `header` tăng không giới hạn | `esp32_rgb.ino` (`while (client.connected())`, `header += c`) | 🟠 Trung bình | Một kết nối mở mà không gửi dòng trống sẽ giữ vòng `loop()` mãi; request dài làm cạn RAM → ESP32 treo/khởi động lại | Thêm timeout (ví dụ 2 s) cho mỗi client, giới hạn độ dài `header`, hoặc dùng `WebServer.h` |
| 3 | Giá trị màu cắt chuỗi theo vị trí cố định, không kiểm tra | `esp32_rgb.ino` (`substring(9,12)`…`toInt()`) | 🟡 Thấp | URL sai định dạng cho ra màu sai thay vì báo lỗi | Kiểm tra đủ 9 chữ số và `constrain(0, 255)` trước khi `ledcWrite` |
| 4 | SSID/mật khẩu Wi-Fi viết trực tiếp trong code | `esp32_rgb.ino` (`ssid`, `password`) | 🟡 Thấp | Dễ vô tình commit mật khẩu Wi-Fi thật lên GitHub | Giữ chỗ giữ chỗ trong repo, điền mật khẩu thật ở bản cục bộ; hoặc dùng WiFiManager |

### ✅ Checklist trước khi chạy

- [ ] Điền Wi-Fi thật ở bản cục bộ, không commit.
- [ ] Chỉ dùng trong mạng gia đình/phòng lab tin cậy.

---
*Dự án gốc: Lucca Rodrigues (Lucca's Lab). Thử nghiệm, phân tích và đánh giá: nhóm sinh viên (xem mục Sinh viên thực hiện).*
