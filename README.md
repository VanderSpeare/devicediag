# DeviceDiag — Hardware Diagnostic Platform

Hệ thống chẩn đoán phần cứng thiết bị điện tử (điện thoại, laptop) không cần tháo máy.
Xây dựng bằng React.js · React Native · Node.js · MongoDB · Python scanner bridge.

---

## Kiến trúc

```
┌─────────────────────────────────────────────────────┐
│  Client Layer                                        │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────┐  │
│  │ Electron +   │  │  React.js    │  │  React    │  │
│  │ React        │  │  Web         │  │  Native   │  │
│  │ (Desktop)    │  │  Dashboard   │  │  (Mobile) │  │
│  └──────────────┘  └──────────────┘  └───────────┘  │
└───────────────────────────┬─────────────────────────┘
                            │ HTTPS / WSS
┌───────────────────────────▼─────────────────────────┐
│  API Gateway — Nginx + TLS 1.3 + WAF                 │
└───────────────────────────┬─────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────┐
│  Backend — Node.js + Express                         │
│  auth · diagnostic · oem · reports · users · ws      │
└──────┬────────────────────┬────────────────┬─────────┘
       │                    │                │
┌──────▼───────┐  ┌─────────▼──────┐  ┌────▼──────────┐
│  MongoDB     │  │  Redis         │  │  BullMQ        │
│  Atlas       │  │  Cache + WS    │  │  Workers       │
└──────────────┘  └────────────────┘  └───────────────┘
       │
┌──────▼─────────────────────────────────────────────┐
│  Python Scanner Bridge (Electron IPC)               │
│  ADB · libimobiledevice · WMI · IOKit · psutil      │
└────────────────────────────────────────────────────┘
```

---

## Cài đặt nhanh

### Yêu cầu
| Công cụ | Phiên bản |
|---|---|
| Node.js | >= 20 |
| Python  | >= 3.12 |
| Docker  | >= 24 |

```bash
# 1. Clone
git clone https://github.com/VanderSpeare/devicediag.git
cd devicediag

# 2. Setup tự động
chmod +x setup.sh && ./setup.sh

# 3. Điền API keys
nano .env   # ANTHROPIC_API_KEY=sk-ant-...

# 4. Chạy
make dev
```

---

## Lệnh phát triển

| Lệnh | Mô tả |
|---|---|
| `make dev` | Chạy tất cả song song |
| `make dev-backend` | Node.js API :4000 |
| `make dev-web` | React web :5173 |
| `make dev-desktop` | Electron app |
| `make dev-mobile` | Expo iOS/Android |
| `make docker-up` | Khởi động MongoDB + Redis |
| `make test` | Tất cả tests |
| `make build-web` | Build React static |
| `make build-desktop` | Build Electron installer |

---

## Cấu trúc thư mục

```
devicediag-js/
├── apps/
│   ├── backend/              Node.js + Express API
│   │   └── src/
│   │       ├── routes/       REST endpoints
│   │       ├── services/     Business logic
│   │       ├── db/           Mongoose models + Redis
│   │       ├── workers/      BullMQ async jobs
│   │       ├── websocket/    Realtime WS
│   │       └── tests/        Vitest test suite
│   │
│   ├── web/                  React.js dashboard
│   │   └── src/
│   │       ├── pages/        Route pages
│   │       ├── components/   UI components
│   │       ├── hooks/        React Query hooks
│   │       ├── store/        Zustand stores
│   │       └── api/          API client re-exports
│   │
│   ├── desktop/              Electron + React
│   │   └── src/
│   │       ├── main/         Electron main + preload
│   │       └── renderer/     React app (5-zone layout)
│   │
│   ├── mobile/               React Native + Expo
│   │   └── src/
│   │       ├── screens/      App screens
│   │       ├── store/        Zustand + SecureStore
│   │       ├── api/          Mobile-specific client
│   │       └── utils/        Formatters, helpers
│   │
│   └── scanner-bridge/       Python hardware scanner
│       ├── main.py           CLI entry
│       └── src/
│           ├── scanners/     Battery/Chip/Power/Camera/Display/Storage
│           └── platform/     Device detection
│
├── packages/
│   ├── shared-types/         TypeScript interfaces
│   ├── api-client/           Axios + WebSocket client
│   ├── crypto-utils/         IMEI hashing (cross-platform)
│   └── ui-components/        React components (web + desktop)
│
├── infra/
│   ├── mongo/init.js         DB initialization
│   ├── nginx/nginx.conf      Reverse proxy + TLS
│   └── ci/ci.yml             GitHub Actions
│
├── docker-compose.yml        Dev environment
├── docker-compose.prod.yml   Production environment
├── setup.sh                  One-time setup script
└── Makefile                  All dev commands
```

---

## Environment Variables

Xem `.env.example` để biết tất cả biến môi trường.

**Bắt buộc:**
```env
ANTHROPIC_API_KEY=sk-ant-...
JWT_SECRET=<min 32 chars>
APP_SECRET=<min 32 chars>
ENCRYPTION_KEY=<exactly 32 chars>
```

**Tuỳ chọn (tăng độ chính xác OEM data):**
```env
APPLE_GSX_API_KEY=     # Apple GSX (AASP account)
INTEL_ARK_API_KEY=     # Intel ARK API
S3_ACCESS_KEY=         # AWS S3 cho PDF storage
```

---

## Deploy production

```bash
# Build web static
cd apps/web && npm run build

# Build Docker images
docker build apps/backend --target production -t devicediag/backend:latest

# Deploy
docker compose -f docker-compose.prod.yml up -d

# Build Electron installers (Win/Mac/Linux)
cd apps/desktop && npm run build
```

---

## Tests

```bash
# Chạy tất cả
make test

# Backend với coverage
cd apps/backend && npx vitest run --coverage

# Watch mode
cd apps/backend && npx vitest --watch

# Specific test file
cd apps/backend && npx vitest src/tests/scanService.test.ts
```

Test coverage mục tiêu: >= 80% cho services và routes.

---

## Quét thiết bị Android

```bash
# Bật USB Debugging trên điện thoại
# Cắm USB, chạy:
adb devices

# Quét qua Desktop app hoặc:
cd apps/scanner-bridge
python main.py --device auto --modules battery,chip --output pretty
```

## Quét thiết bị iOS

```bash
# Yêu cầu: tin tưởng máy tính trên iPhone
# macOS:
brew install libimobiledevice
idevice_id -l    # Kiểm tra device connected

# Ubuntu:
sudo apt install libimobiledevice-utils
```

---

## Bảo mật

- IMEI được hash SHA-256 + salt ngay trên thiết bị kỹ thuật viên, **không bao giờ gửi lên server dạng plaintext**
- Salt lưu trong OS Keychain (desktop) hoặc SecureStore (mobile)
- JWT access token TTL 15 phút, refresh token 7 ngày (httpOnly cookie)
- AES-256-GCM cho field-level encryption
- TLS 1.3 + rate limiting + WAF qua Nginx
- Audit log append-only với TTL 2 năm
- MFA (TOTP) hỗ trợ cho tất cả tài khoản

---

## Contributing

1. Fork → feature branch → PR vào `develop`
2. Tất cả PR phải pass CI (test + lint + security scan)
3. Coverage không được giảm so với `main`
