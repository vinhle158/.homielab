<div align="center">

<img src="main/manager-web/src/assets/homie/homie-pocket-ai-white-orange.jpg" alt="Homie Lab AI" width="320" style="border-radius: 16px;" />

# Homie Lab — AI Self-Host Server

*Công nghệ lùi lại, nhịp sống bình yên bước lên.*

Hệ thống máy chủ self-host và bảng điều khiển quản trị cho các thiết bị trợ lý AI phần cứng (tương thích firmware `78/xiaozhi-esp32`), được tùy biến giao diện **Homie Lab** tối giản, ấm áp và hỗ trợ chuyển đổi song ngữ **EN | VI**.

[Hướng dẫn cho AI Agent (`AGENTS.md`)](./AGENTS.md) · [Tài liệu Docker Compose](./main/xiaozhi-server/docker-compose_all.yml) · [Giao diện Quản trị](./main/manager-web)

</div>

---

## Tính năng chính

- **Giao diện quản trị Homie Lab (`manager-web`)**:
  - Thiết kế tối giản, ấm áp (`#FAF8F5`, `#FFFFFF`, `#1E242B`, `#FF6B1A`) cùng hệ thống font `Plus Jakarta Sans`, `Newsreader` và `Be Vietnam Pro`.
  - Hỗ trợ chuyển đổi nhanh **EN | VI** trực tiếp trên thanh điều hướng và màn hình đăng nhập.
  - Quản lý **Agent**, **Model** (`VAD`, `ASR`, `LLM`, `VLLM`, `TTS`, `RAG`, `Memory`), thiết bị ESP32, OTA, Knowledge Base và người dùng.
- **Pipeline giọng nói & AI đầy đủ (`xiaozhi-server`)**:
  - Giao tiếp thời gian thực qua **WebSocket** (`:8000`) và **HTTP Vision MCP** (`:8003`).
  - Tích hợp sẵn `SileroVAD` và `FunASR (SenseVoiceSmall)` chạy cục bộ.
  - Kết nối linh hoạt tới các nhà cung cấp LLM/TTS (OpenAI, DeepSeek, Gemini, ZhipuAI, Qwen, Ollama, v.v.).

---

## Triển khai nhanh (Docker Compose)

> Nếu bạn dùng AI Agent để triển khai tự động, hãy trỏ Agent đọc trực tiếp tệp [`AGENTS.md`](./AGENTS.md).

### 1. Build Frontend Homie Lab
```bash
cd main/manager-web
npm install
npm run build
```

### 2. Tải model nhận diện giọng nói `SenseVoiceSmall`
```bash
mkdir -p main/xiaozhi-server/models/SenseVoiceSmall
curl -L -o main/xiaozhi-server/models/SenseVoiceSmall/model.pt \
  "https://modelscope.cn/models/iic/SenseVoiceSmall/resolve/master/model.pt"
```

### 3. Cấu hình `main/xiaozhi-server/data/.config.yaml`
```yaml
server:
  ip: 0.0.0.0
  port: 8000
  http_port: 8003
  vision_explain: http://<HOST_IP>:8003/mcp/vision/explain
manager-api:
  url: http://xiaozhi-esp32-server-web:8002/xiaozhi
  secret: <SERVER_SECRET>
prompt_template: agent-base-prompt.txt
```

### 4. Khởi chạy hệ thống
```bash
cd main/xiaozhi-server
docker compose -f docker-compose_all.yml up -d
```

Sau khi `xiaozhi-esp32-server-web` khởi động xong:
1. Lấy `server.secret` từ MySQL (`sys_params`) hoặc từ giao diện quản trị (`http://127.0.0.1:8002/#/register` — tài khoản đầu tiên tự động là Super Admin).
2. Cập nhật `manager-api.secret` vào `data/.config.yaml` và chạy `docker restart xiaozhi-esp32-server`.

---

## Kết nối thiết bị ESP32 (`78/xiaozhi-esp32`)

- **Web Console**: `http://<HOST_IP>:8002`
- **OTA URL**: `http://<HOST_IP>:8002/xiaozhi/ota/`
- **WebSocket URL**: `ws://<HOST_IP>:8000/xiaozhi/v1/`

---

## Ghi nhận nguồn mở

Dự án phát triển dựa trên nền tảng mã nguồn mở [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server) và giao thức phần cứng [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) theo giấy phép [MIT](./LICENSE).
