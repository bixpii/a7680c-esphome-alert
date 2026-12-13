# A7680C Alert — Trạm Gọi Điện & Cảnh Báo Khẩn Cấp (ESPHome + Home Assistant + MQTT)

Giải pháp biến kit **TDMAKER V2.0 (`TDM2402` — ESP32-WROOM-32E + SIMCom A7680C 4G LTE)** thành **trạm gọi điện & cảnh báo trung tâm** hoạt động 24/7, hỗ trợ cả **Home Assistant Native API** lẫn **MQTT over TLS (cổng 8883)**.

---

## 1. Tính năng nổi bật

- **Gọi cảnh báo kèm giọng nói (`Gọi đến số 1` / `cmd/call`)**:
  - Quay số VoLTE qua SIM 4G trên mạch.
  - Ngay khi đầu bên kia bắt máy (`VOICE CALL: BEGIN`), tự động phát file giọng nói tiếng Việt lưu sẵn trong bộ nhớ trong `C:/alert.wav` của A7680C (`AT+CCMXPLAY="C:/alert.wav",1,1`) và **tự động cúp máy (`ATH`)** sau khi đọc xong để tiết kiệm cước.
- **Chế độ `Gọi khẩn cấp` (`cmd/emergency`) — 0đ nháy máy thông minh**:
  - Cho phép nhập sẵn tối đa **3 số điện thoại** (`Số khẩn cấp 1`, `Số khẩn cấp 2`, `Số khẩn cấp 3`) ngay trên giao diện Home Assistant.
  - Tự động gọi lần lượt từng số (mỗi số đổ chuông tối đa 18 giây, tối đa 3 vòng; nếu máy bận `BUSY` / từ chối sẽ chuyển ngay sang số kế tiếp).
  - Ngay khoảnh khắc **có người bấm nghe máy**, mạch lập tức **cúp máy ngay (`ATH`)** để tránh phát sinh cước và **hủy toàn bộ các cuộc gọi còn lại**.
- **Nhắn tin SMS & Tự đọc tin nhắn đến**:
  - Hỗ trợ gửi SMS qua Home Assistant / MQTT.
  - Tự động bật `+CMT` khi khởi động để đẩy ngay mọi tin nhắn gửi tới SIM (ví dụ tin nhắn hết tiền/OTP của nhà mạng) lên sensor **`Last SMS`**.
- **Giám sát Sóng & SIM tự động mỗi 30 giây**:
  - **`Sóng`**: hiển thị trực quan dạng vạch điện thoại (`▁`, `▁▂`, `▁▂▄`, `▁▂▄▆`, `▁▂▄▆█`, hoặc `✕` khi mất sóng).
  - **`SIM Status`**: `Sẵn sàng`, `Không có SIM`, `Cần mã PIN`, `Lỗi SIM`.
  - **`Trạng thái`**: `Chờ`, `Đang gọi`, `Đang đổ chuông`, `Đang kết nối`, `Đang phát cảnh báo`, `Đang cúp máy`, `Đã nghe (đã cúp)`, `Khẩn cấp: <số>`.
- **An toàn nguồn 24/7**:
  - Tự động giữ bật nguồn DC-DC cho A7680C (`GPIO15` active-LOW) và giữ thức (`GPIO4` DTR LOW) ở chế độ `internal: true` (ẩn khỏi giao diện HA để tránh bấm nhầm).
  - Có timeout an toàn `45s` cho cuộc gọi voice và hàng đợi gọi (`queued`) chống gọi đè.

---

## 2. Sơ đồ chân phần cứng (`TDMAKER TDM2402 V2.0`)

| Chân ESP32 | Chức năng trên mạch | Ghi chú |
| :--- | :--- | :--- |
| `GPIO17` | UART2 TX → A7680C RX | Baudrate `115200` |
| `GPIO16` | UART2 RX ← A7680C TX | Baudrate `115200` |
| `GPIO15` | `SIM Enable` (nguồn DC-DC cho A7680C) | **Active-LOW** (`inverted: true`, `ALWAYS_ON`) |
| `GPIO4` | `DTR` của A7680C | Kéo LOW (`ALWAYS_OFF`) để modem không ngủ |

> **Lưu ý:** Cấp nguồn USB-C **5V ≥ 1.5–2A**, lắp đủ anten 4G và khóa chặt khay SIM (`<- LOCK`).

---

## 3. Hướng dẫn cài đặt

### Bước 1: Chuẩn bị `secrets.yaml` trong ESPHome
Mở **ESPHome Device Builder** trên Home Assistant → vào mục **Secrets** và điền thông tin từ file [`secrets.yaml.example`](./secrets.yaml.example):
- `wifi_ssid`, `wifi_password` (Wi-Fi 2.4GHz)
- `mqtt_broker`, `mqtt_user`, `mqtt_pass`, `mqtt_ca` (chứng chỉ Root CA PEM nếu dùng TLS cổng `8883`)

### Bước 2: Nạp firmware
1. Tạo thiết bị mới trong ESPHome tên `a7680c-alert` (chip **ESP32**) và dán nội dung file [`a7680c-alert.yaml`](./a7680c-alert.yaml).
2. Nạp lần đầu qua cáp USB (`/dev/ttyUSB0`), các lần sau cập nhật không dây (**OTA**).

### Bước 3: Chuẩn bị & nạp file giọng nói `C:/alert.wav` (tùy chọn nếu dùng Voice)
A7680C yêu cầu file `.wav` chuẩn **RIFF WAVE, 8000 Hz, 16-bit PCM, Mono**. Trên macOS/Linux có thể tạo nhanh:
```bash
# macOS (giọng tiếng Việt Linh)
say -v Linh -o alert.aiff "Cảnh báo! Hệ thống Home Assistant phát hiện sự cố, vui lòng kiểm tra ngay."
afconvert -f WAVE -d LEI16@8000 -c 1 alert.aiff alert.wav
```
Hoặc dùng `ffmpeg` với bất kỳ file âm thanh nào:
```bash
ffmpeg -i input.mp3 -ar 8000 -ac 1 -acodec pcm_s16le alert.wav
```
Sau đó nạp file vào bộ nhớ trong `C:/alert.wav` của A7680C bằng lệnh AT `AT+CFTRANRX="C:/alert.wav",<số_byte>` (chỉ cần nạp 1 lần duy nhất, lưu vĩnh viễn trong flash của A7680C).

---

## 4. Điều khiển qua MQTT & Home Assistant Automation

### Bảng MQTT Topics (`topic_prefix: a7680c-alert`)

| Chức năng | Topic | Payload mẫu |
| :--- | :--- | :--- |
| **Gọi & phát `C:/alert.wav`** | `a7680c-alert/cmd/call` | `0393656939` |
| **Gọi khẩn cấp (lần lượt 3 số)** | `a7680c-alert/cmd/emergency` | `""` *(dùng 3 số trên UI)* hoặc `"0393656939,0921779688"` |
| **Gửi tin nhắn SMS** | `a7680c-alert/cmd/sms` | `{"phone":"0393656939","message":"Canh bao mat dien"}` |
| **Cúp máy ngay** | `a7680c-alert/cmd/hangup` | `1` |

### Ví dụ Automation trong Home Assistant
```yaml
alias: "Báo động khẩn cấp khi mất điện / mở cửa"
trigger:
  - platform: state
    entity_id: binary_sensor.cua_chinh
    to: "on"
action:
  - action: esphome.a7680c_alert_emergency_call
    data:
      phones: "" # Dùng 3 số đã nhập trên giao diện thiết bị
```
