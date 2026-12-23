# AGENTS.md — Hướng dẫn triển khai Homie Lab AI Self-Host Server

Tài liệu này dành cho AI Agent (và kỹ sư) để triển khai nhanh, chính xác toàn bộ hệ thống **Homie Lab AI Self-Host Server** (dựa trên `xinnan-tech/xiaozhi-esp32-server`, tùy biến giao diện **Homie Lab** song ngữ **EN | VI**, tương thích firmware `78/xiaozhi-esp32`).

---

## 1. Kiến trúc hệ thống

Khi chạy bằng `main/xiaozhi-server/docker-compose_all.yml`, hệ thống gồm 4 container:

| Service | Container | Cổng | Vai trò |
| :--- | :--- | :--- | :--- |
| `xiaozhi-esp32-server` | `xiaozhi-esp32-server` | `8000` (WS), `8003` (HTTP) | Python WebSocket Server, VAD (`SileroVAD`), ASR (`FunASR/SenseVoiceSmall`), Vision MCP |
| `xiaozhi-esp32-server-web` | `xiaozhi-esp32-server-web` | `8002` | Spring Boot `manager-api` (`/xiaozhi/*`) + Nginx phục vụ frontend Homie Lab (`../manager-web/dist`) |
| `xiaozhi-esp32-server-db` | `xiaozhi-esp32-server-db` | `3306` (internal) | MySQL lưu cấu hình, người dùng, thiết bị, model |
| `xiaozhi-esp32-server-redis` | `xiaozhi-esp32-server-redis` | `6379` (internal) | Redis cache & phiên làm việc |

---

## 2. Yêu cầu môi trường trước khi triển khai

- **Docker & Docker Compose** (Docker Desktop đang chạy nếu trên Windows).
- **Node.js (>= 18) & npm** (để build frontend `main/manager-web/dist`).
- **Git & curl**.

---

## 3. Quy trình triển khai từng bước (cho Agent)

### Bước 1: Build Frontend Homie Lab (`main/manager-web/dist`)
`docker-compose_all.yml` mount trực tiếp `../manager-web/dist` vào `/usr/share/nginx/html` của container `xiaozhi-esp32-server-web`. Nếu chưa có thư mục `dist/`, Nginx sẽ không có giao diện để phục vụ.

```bash
cd main/manager-web
npm install
npm run build
```

### Bước 2: Tải model nhận diện giọng nói `SenseVoiceSmall/model.pt`
File model (~892 MB) không nằm trong Git. **Bắt buộc** tải file này trước khi chạy `docker compose up`, nếu không Docker sẽ tự tạo một thư mục rỗng tên `model.pt` và làm container `xiaozhi-esp32-server` lỗi.

```bash
# Đặt tại: main/xiaozhi-server/models/SenseVoiceSmall/model.pt
curl -L --fail --retry 3 -o main/xiaozhi-server/models/SenseVoiceSmall/model.pt \
  "https://modelscope.cn/models/iic/SenseVoiceSmall/resolve/master/model.pt"

# Dự phòng nếu ModelScope chậm:
# "https://huggingface.co/FunAudioLLM/SenseVoiceSmall/resolve/main/model.pt"
```

### Bước 3: Tạo file cấu hình `main/xiaozhi-server/data/.config.yaml`
Tạo thư mục `main/xiaozhi-server/data` và tạo file `.config.yaml` với nội dung mẫu (thay `<HOST_IP>` bằng IP LAN hoặc IP/Domain public của máy chủ):

```yaml
server:
  ip: 0.0.0.0
  port: 8000
  http_port: 8003
  vision_explain: http://<HOST_IP>:8003/mcp/vision/explain
manager-api:
  url: http://xiaozhi-esp32-server-web:8002/xiaozhi
  secret: your_server_secret_here
prompt_template: agent-base-prompt.txt
```

### Bước 4: Khởi chạy Docker Compose
```bash
cd main/xiaozhi-server
docker compose -f docker-compose_all.yml up -d
```

Chờ `xiaozhi-esp32-server-web` khởi tạo hoàn tất (~15–20 giây), kiểm tra bằng HTTP `200`:
```bash
curl -I http://127.0.0.1:8002/xiaozhi/user/pub-config
```

### Bước 5: Lấy và đồng bộ `server.secret`
`xiaozhi-esp32-server-web` tự động sinh `server.secret` trong MySQL ở lần khởi động đầu tiên. Agent có thể truy vấn trực tiếp từ container DB:

```bash
docker exec xiaozhi-esp32-server-db mysql -uroot -p123456 -N -B \
  -e "SELECT param_value FROM xiaozhi_esp32_server.sys_params WHERE param_code='server.secret';"
```

Cập nhật giá trị trả về vào `manager-api.secret` trong `main/xiaozhi-server/data/.config.yaml`, sau đó khởi động lại Python WebSocket server:

```bash
docker restart xiaozhi-esp32-server
docker logs --tail 30 xiaozhi-esp32-server
```

Dấu hiệu thành công trong log:
- `初始化组件: vad成功 VAD_SileroVAD`
- `初始化组件: asr成功 ASR_FunASR`
- `Websocket地址是 ws://...:8000/xiaozhi/v1/`

---

## 4. Tạo tài khoản quản trị & Kết nối thiết bị ESP32

1. **Đăng ký Super Admin đầu tiên**:
   - Mở `http://127.0.0.1:8002/#/register` (tài khoản đầu tiên đăng ký tự động là Super Admin).
   - **Lưu ý quy tắc mật khẩu** (`SysUserServiceImpl.isStrongPassword`): bắt buộc chứa đồng thời **chữ hoa (`A-Z`), chữ thường (`a-z`) và chữ số (`0-9`)**.
2. **Cấu hình Model**:
   - Vào mục **Model** -> **LLM** trong giao diện quản trị, nhập API Key của nhà cung cấp (OpenAI, DeepSeek, Gemini, ZhipuAI, Qwen, hoặc Ollama nội bộ).
3. **Cấu hình Firmware `78/xiaozhi-esp32`**:
   - Trong `idf.py menuconfig` (`Xiaozhi Assistant`), trỏ:
     - **OTA URL**: `http://<HOST_IP>:8002/xiaozhi/ota/`
     - **WebSocket URL**: `ws://<HOST_IP>:8000/xiaozhi/v1/`
   - Mở tường lửa cho các cổng TCP `8000`, `8002`, `8003` trong mạng LAN.

---

## 5. Ghi chú tùy biến giao diện Homie Lab

- **Design Tokens**: `main/manager-web/src/styles/homie-theme.scss` (`#FAF8F5`, `#FFFFFF`, `#E6E1D8`, `#1E242B`, `#5C6470`, `#FF6B1A`).
- **Typography**: `Plus Jakarta Sans`, `Newsreader`, `Be Vietnam Pro` được nạp tại `main/manager-web/public/index.html`.
- **Đa ngôn ngữ (EN | VI)**:
  - Nút chuyển đổi `EN | VI` tại `HeaderBar.vue` và `login.vue`.
  - Từ điển tiếng Việt tại `main/manager-web/src/i18n/vi.js` (giữ nguyên thuật ngữ kỹ thuật như `RAG`, `VAD`, `ASR`, `LLM`, `VLLM`, `TTS`, tên provider và model).
- **Cập nhật UI nhanh**: Sửa file trong `main/manager-web/src/`, chạy `npm run build` — container `xiaozhi-esp32-server-web` tự động phục vụ bản build mới mà không cần rebuild Java backend.
