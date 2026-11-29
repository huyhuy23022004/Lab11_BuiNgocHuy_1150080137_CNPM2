# ĐẶC TẢ KỸ THUẬT HỆ THỐNG MIKEY BUS

**Mục đích:** tài liệu kiểm toán kỹ thuật phục vụ viết Báo cáo Đồ án Tốt nghiệp, Chương 2 và Chương 3.  
**Phạm vi:** `backend/`, `frontend-admin/`, `mobile-app/` và toàn bộ migration/schema SQL.  
**Thời điểm đối chiếu:** 28/11/2026.  
**Nguyên tắc thực hiện:** chỉ đọc mã nguồn; không sửa mã nguồn, cấu hình, test hoặc dữ liệu DB. Tài liệu chỉ sử dụng tên biến môi trường từ các file `.env.example`; không ghi lại giá trị bí mật.  
**Nguồn chuẩn của CSDL:** `backend/database/migrations/001_init.sql` → `006_password_reset_otp.sql`. File `backend/database/schema.sql` là snapshot DDL không phản ánh đầy đủ các thay đổi của migration 002–005, nên không dùng làm nguồn chuẩn duy nhất cho Chương 2.

---

## 1. THÔNG TIN CÔNG NGHỆ, PHIÊN BẢN VÀ CẤU TRÚC THƯ MỤC

### 1.1. Phiên bản thư viện/framework theo `package.json`

#### Backend (`backend/package.json`)

| Thành phần | Phiên bản khai báo | Vai trò |
|---|---:|---|
| Node.js | `>=20.0.0` | Runtime |
| TypeScript | `~5.9.3` | Ngôn ngữ, build sang CommonJS trong `dist/` |
| Express | `^5.3.0` | HTTP framework |
| `mysql2` | `^3.24.6` | MySQL driver/pool |
| `ioredis` | `^5.11.1` | Redis client |
| `socket.io` | `^4.8.4` | Realtime server |
| `@socket.io/redis-adapter` | `^8.3.0` | Redis adapter đa instance cho Socket.IO |
| `jsonwebtoken` | `^9.0.3` | JWT access/refresh token |
| `bcrypt` | `^6.0.0` | Hash mật khẩu |
| `express-validator` | `^7.3.2` | Validation request |
| `cookie-parser` | `^1.4.7` | Đọc refresh cookie |
| `cors` | `^2.8.6` | CORS có credentials |
| `helmet` | `^8.3.0` | Security headers |
| `express-rate-limit` | `^8.7.1` | Rate limiting |
| `pino`, `pino-http` | `^10.4.0`, `^10.5.0` | Structured logging |
| `decimal.js` | `^10.6.0` | Tính tiền chính xác |
| `exceljs` | `^4.4.0` | Xuất Excel |
| `nodemailer` | `^10.6.1` | Gửi OTP email |
| `qrcode` | `^1.5.4` | Sinh QR PNG/data URL |
| `dotenv` | `^18.0.8` | Nạp biến môi trường |
| Vitest | `^4.1.12` | Test runner |
| Supertest | `^7.3.1` | HTTP integration test |
| ESLint / Prettier | `^9.39.5` / `^3.9.10` | Lint/format |
| `tsx` | `^4.23.15` | Chạy TypeScript trực tiếp khi dev/seed |

#### Frontend Admin (`frontend-admin/package.json`)

| Thành phần | Phiên bản khai báo | Vai trò |
|---|---:|---|
| Node.js | `>=20.19.0` | Runtime/build |
| React / React DOM | `^18.3.1` | UI |
| TypeScript | `~5.9.3` | Type checking |
| Vite | `^7.1.0` | Build/dev server |
| `react-router-dom` | `^6.30.6` | Routing SPA |
| Ant Design | `^5.29.3` | Component library |
| `@ant-design/icons` | `^6.3.4` | Icon |
| `@tanstack/react-query` | `^5.104.5` | Server-state, cache, polling |
| Axios | `^1.20.0` | HTTP client |
| Zustand | `^5.0.15` | Client auth state |
| Day.js | `^1.11.23` | Ngày giờ |
| Recharts | `^3.10.1` | Biểu đồ dashboard |
| `socket.io-client` | `^4.8.4` | Realtime phòng vé |
| Vitest | `^4.1.12` | Test runner |
| Testing Library | `^16.3.3` | Component test |
| MSW | `^3.0.3` | Mock HTTP |
| jsdom | `^30.1.3` | DOM test environment |

#### Mobile App (`mobile-app/package.json`)

| Thành phần | Phiên bản khai báo | Vai trò |
|---|---:|---|
| Expo | `~58.0.19` | Managed React Native runtime |
| React | `19.3.0` | UI |
| React Native | `0.88.0` | Native runtime |
| TypeScript | `~6.0.3` | Type checking |
| `@react-navigation/native` | `^7.5.1` | Navigation container |
| `@react-navigation/native-stack` | `^7.21.0` | Stack navigation |
| `@react-navigation/bottom-tabs` | `^7.21.0` | Tab navigation |
| Redux Toolkit | `^2.13.0` | State management |
| React Redux | `^9.3.0` | React bindings |
| Axios | `^1.20.0` | HTTP client |
| AsyncStorage | `2.2.0` | Cache dữ liệu không nhạy cảm |
| Expo SecureStore | `~58.0.2` | Lưu token nhạy cảm |
| Expo Camera | `~58.0.12` | Quét QR |
| React Native WebView | `14.0.1` | Thanh toán VNPAY |
| `socket.io-client` | `^4.8.4` | Realtime giữ ghế |
| Jest / jest-expo | `^30.5.2` / `~58.0.12` | Test runner |
| Testing Library React Native | `^14.1.0` | Screen test |

### 1.2. Cấu trúc thư mục thực tế

#### Backend

```text
backend/
├── database/
│   ├── migrations/              # 001 → 006, nguồn chuẩn thay đổi schema
│   ├── seeds/001_base_data.sql  # Dữ liệu mẫu SQL
│   └── schema.sql               # Snapshot DDL tham khảo, không đầy đủ migration sau
├── src/
│   ├── common/                  # Hằng số, branch scope, lỗi, response, HTTP status
│   ├── config/                  # env, MySQL pool, Redis client, logger
│   ├── db/                      # Migrator, seed, transaction
│   ├── jobs/                    # Order expiry, seat-lock sweeper, trip expiry, job lock
│   ├── middlewares/             # Auth, RBAC, validate, rate-limit, error, request-id
│   ├── modules/
│   │   ├── auth/                # Đăng ký, đăng nhập, JWT, refresh, OTP reset
│   │   ├── bookings/            # Đặt vé, tra cứu, hủy, hoàn tiền, idempotency
│   │   ├── branches/            # Chi nhánh
│   │   ├── notifications/       # Gửi mail OTP
│   │   ├── payments/            # VNPAY, tiền mặt, return/IPN
│   │   ├── payroll/             # Ca làm, cấu hình lương, bảng lương, Excel
│   │   ├── reports/             # Export báo cáo Excel
│   │   ├── routes/              # Tuyến đường và điểm dừng
│   │   ├── seat-locks/          # Giữ ghế Redis + mirror DB
│   │   ├── statistics/          # Doanh thu, tài chính, lãi-lỗ
│   │   ├── tickets/             # Vé, QR, soát vé, hành khách
│   │   ├── trips/               # Chuyến xe, lịch trình, trạng thái
│   │   ├── users/               # Tài khoản nhân sự
│   │   ├── vehicles/            # Đội xe
│   │   └── vehicle-types/       # Loại xe và sơ đồ ghế
│   ├── realtime/                # Socket.IO server và event bus nội bộ
│   ├── routes/                  # Health check và router gốc API
│   ├── types/                   # Khai báo mở rộng Express Request
│   ├── utils/                   # QR, VNPAY, tiền, thời gian, OTP, pagination...
│   ├── app.ts                   # Khởi tạo Express middleware
│   ├── container.ts             # Composition root/Dependency Injection thủ công
│   └── server.ts                # HTTP server, Socket.IO, scheduler, shutdown
└── tests/
    ├── integration/             # API test bằng Supertest, dependency giả
    ├── unit/                    # Service/repository/job/util test
    └── helpers/                 # Fake repository, auth, mail, token store
```

#### Frontend Admin

```text
frontend-admin/
├── src/
│   ├── api/
│   │   ├── endpoints/           # auth, bookings, branches, counter, payments, payroll,
│   │   │                        # routes, statistics, tickets, trips, users, vehicles, vehicle-types
│   │   ├── http.ts              # Axios, refresh token single-flight, lỗi chuẩn hóa
│   │   ├── query-keys.ts        # React Query keys
│   │   └── token.ts             # Access token trong bộ nhớ
│   ├── app/                     # Router, route metadata, providers, query client
│   ├── components/
│   │   ├── common/              # PageHeader, StatusTag, TableToolbar, QueryErrorAlert
│   │   ├── feedback/            # Forbidden, NotFound, loading, placeholder
│   │   ├── guards/              # AuthGuard, RoleGuard
│   │   └── layout/              # AdminLayout, sidebar, topbar
│   ├── features/
│   │   ├── auth/pages/          # Login, ForgotPassword, Profile
│   │   ├── landing/pages/       # LandingPage công khai
│   │   ├── dashboard/pages/     # Dashboard doanh thu/tài chính
│   │   ├── branches/pages/      # Quản lý chi nhánh
│   │   ├── users/pages/         # Quản lý tài khoản
│   │   ├── vehicle-types/pages/ # Loại xe, thiết kế sơ đồ ghế
│   │   ├── vehicles/pages/      # Đội xe
│   │   ├── routes/pages/        # Tuyến đường
│   │   ├── trips/pages/         # Chuyến xe
│   │   ├── counter/pages/       # Phòng vé, giữ ghế, bán vé
│   │   ├── orders/pages/        # Đơn vé, hoàn tiền, VNPAY
│   │   └── payroll/pages/       # Ca làm, cấu hình lương, bảng lương
│   ├── lib/                     # format, roles, socket, print ticket, polling
│   ├── styles/                  # CSS toàn cục
│   ├── types/                   # Kiểu dữ liệu API/domain
│   ├── App.tsx
│   └── main.tsx
├── tests/                       # Setup/test providers
├── vercel.json                  # SPA rewrite
└── vite.config.ts, vitest.config.ts, eslint.config.mjs
```

#### Mobile App

```text
mobile-app/
├── __tests__/
│   ├── api/                     # Contract API cookie/booking/ticket
│   ├── features/                # Screen test
│   ├── hooks/                   # Polling test
│   ├── services/                # Lifecycle, socket tracker, ticket events
│   ├── store/                   # Auth/trips slice test
│   └── utils/                   # Format, owner-ref, ghế, giá, vé
├── assets/                      # Icon, splash
├── src/
│   ├── api/
│   │   ├── endpoints/           # auth, bookings, driver, payments, routes, tickets, trips
│   │   ├── client.ts            # Axios + refresh token + X-Client-Type
│   │   └── errors.ts            # Chuẩn hóa lỗi API
│   ├── components/              # Button, TextField, Screen, ProvincePicker, StatusView...
│   ├── config/env.ts            # EXPO_PUBLIC_* runtime config
│   ├── features/
│   │   ├── auth/                # Login, Register, ForgotPassword, BootSplash, UnsupportedRole
│   │   ├── search/              # Tìm chuyến, trang chủ khách
│   │   ├── trips/               # Chi tiết chuyến
│   │   ├── seats/               # Chọn/giữ ghế realtime
│   │   ├── bookings/            # Checkout, chi tiết đơn, WebView VNPAY
│   │   ├── tickets/             # Vé của tôi, chi tiết vé/QR
│   │   ├── driver/              # Chuyến tài xế, chi tiết, quét QR
│   │   └── profile/             # Hồ sơ, đổi mật khẩu
│   ├── hooks/                   # App resume, polling trạng thái vé
│   ├── navigation/              # RootNavigator, param types
│   ├── services/                # Socket, storage, lifecycle, ticket events
│   ├── store/                   # Redux store, authSlice, tripsSlice
│   ├── theme/                   # Màu sắc
│   ├── types/                   # API/domain types
│   └── utils/                   # Thời gian, format, seat layout, ticket pricing...
├── App.tsx, index.ts
├── app.json, eas.json
└── jest.config.js, jest.setup.ts, eslint.config.mjs
```

### 1.3. Nhóm biến môi trường (chỉ tên biến và mục đích)

#### Backend (`backend/.env.example`)

| Nhóm | Biến | Mục đích |
|---|---|---|
| Runtime | `NODE_ENV` | Chọn development/test/production |
| Runtime | `PORT` | Cổng HTTP server |
| Runtime | `API_PREFIX` | Tiền tố API, mặc định `/api/v1` |
| Runtime | `APP_NAME`, `APP_TIMEZONE` | Tên ứng dụng, múi giờ |
| Runtime | `TRUST_PROXY` | Cấu hình Express tin reverse proxy |
| Runtime | `CORS_ORIGIN` | Danh sách origin CORS, phân tách bằng dấu phẩy |
| Runtime | `BODY_LIMIT` | Giới hạn body request |
| Runtime | `LOG_LEVEL`, `LOG_PRETTY` | Mức log và định dạng log |
| MySQL | `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | Kết nối MySQL |
| MySQL | `DB_CONNECTION_LIMIT`, `DB_QUEUE_LIMIT` | Giới hạn pool/hàng đợi |
| MySQL | `DB_TIMEZONE` | Timezone phiên MySQL |
| MySQL | `DB_SSL` | Bật SSL khi kết nối MySQL cloud |
| Redis | `REDIS_URL` | URL `redis://` hoặc `rediss://`; nếu có thì ưu tiên |
| Redis | `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `REDIS_DB` | Kết nối Redis kiểu host/port |
| Redis | `REDIS_KEY_PREFIX` | Tiền tố key |
| Redis | `REDIS_TLS`, `REDIS_MAX_RETRIES` | TLS và giới hạn retry |
| JWT/Auth | `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET` | Khóa ký JWT |
| JWT/Auth | `JWT_ACCESS_EXPIRES_IN`, `JWT_REFRESH_EXPIRES_IN` | TTL token |
| JWT/Auth | `JWT_ISSUER`, `JWT_AUDIENCE` | Claim issuer/audience |
| Cookie | `REFRESH_COOKIE_NAME` | Tên cookie refresh |
| Cookie | `COOKIE_SECURE`, `COOKIE_SAME_SITE`, `COOKIE_DOMAIN`, `COOKIE_PATH` | Thuộc tính cookie |
| Auth | `BCRYPT_SALT_ROUNDS` | Số vòng hash mật khẩu |
| Auth | `LOGIN_MAX_FAILED_ATTEMPTS`, `LOGIN_LOCK_MINUTES` | Chống brute-force |
| OTP | `PASSWORD_RESET_OTP_SECRET` | Khóa HMAC cho OTP |
| OTP | `PASSWORD_RESET_OTP_TTL_MINUTES` | Hạn OTP |
| OTP | `PASSWORD_RESET_OTP_MAX_ATTEMPTS` | Số lần nhập OTP tối đa |
| OTP | `PASSWORD_RESET_OTP_RESEND_SECONDS` | Cooldown gửi lại OTP |
| SMTP | `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE` | Kết nối SMTP |
| SMTP | `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`, `SMTP_FROM_NAME` | Tài khoản/người gửi mail |
| Seat/Booking | `SEAT_LOCK_TTL_SECONDS` | TTL giữ ghế |
| Seat/Booking | `SEAT_LOCK_MIRROR_ENABLED` | Bật mirror DB |
| Seat/Booking | `SEAT_LOCK_SWEEP_INTERVAL_SECONDS` | Chu kỳ quét ghế hết hạn |
| Seat/Booking | `PAYMENT_TIMEOUT_MINUTES` | Hạn thanh toán đơn |
| Seat/Booking | `BOOKING_IDEMPOTENCY_TTL_SECONDS` | TTL idempotency |
| Seat/Booking | `BOOKING_EXPIRY_INTERVAL_SECONDS` | Chu kỳ quét đơn hết hạn |
| Seat/Booking | `MAX_SEATS_PER_ORDER` | Số ghế tối đa/lần |
| Seat/Booking | `TRIP_BOOKING_CLOSE_MINUTES` | Chặn đặt vé sát giờ chạy |
| Socket | `SOCKET_PATH` | Đường dẫn Socket.IO |
| Socket | `SOCKET_CORS_ORIGINS` | Origin cho Socket.IO |
| Socket | `SOCKET_PING_INTERVAL_MS`, `SOCKET_PING_TIMEOUT_MS` | Heartbeat |
| VNPAY | `VNP_TMN_CODE`, `VNP_HASH_SECRET` | Thông tin merchant sandbox |
| VNPAY | `VNP_URL`, `VNP_API_URL` | Endpoint thanh toán/API |
| VNPAY | `VNP_RETURN_URL`, `VNP_IPN_URL` | Return/IPN |
| VNPAY | `VNP_VERSION`, `VNP_COMMAND`, `VNP_CURR_CODE`, `VNP_LOCALE`, `VNP_ORDER_TYPE` | Tham số giao dịch |
| VNPAY | `VNP_PAYMENT_EXPIRE_MINUTES` | Hạn link thanh toán |
| VNPAY | `PAYMENT_RESULT_REDIRECT_URL`, `MOBILE_DEEPLINK_SCHEME` | Điều hướng kết quả/WebView |
| QR | `QR_SECRET`, `QR_ISSUER` | Khóa HMAC và issuer của QR vé |
| QR | `QR_CHECKIN_OPEN_MINUTES_BEFORE` | Mở soát vé trước giờ chạy |
| Rate limit | `RATE_LIMIT_WINDOW_MS`, `RATE_LIMIT_MAX` | Giới hạn chung |
| Rate limit | `AUTH_RATE_LIMIT_MAX`, `HOLD_RATE_LIMIT_MAX`, `IPN_RATE_LIMIT_MAX` | Giới hạn auth/giữ ghế/IPN |
| Bootstrap | `ADMIN_PHONE`, `ADMIN_PASSWORD`, `ADMIN_EMAIL` | Seed tài khoản quản trị |
| Bootstrap | `SEED_DEMO_DATA` | Bật/tắt seed demo khi bootstrap |

#### Frontend Admin (`frontend-admin/.env.example`)

| Biến | Mục đích |
|---|---|
| `VITE_API_BASE_URL` | Base URL API |
| `VITE_SOCKET_URL` | URL Socket.IO |
| `VITE_SOCKET_PATH` | Path Socket.IO |
| `VITE_APP_NAME` | Tên hiển thị |
| `VITE_ANDROID_APK_URL` | Link APK trên Landing Page |

#### Mobile App (`mobile-app/.env.example`)

| Biến | Mục đích |
|---|---|
| `EXPO_PUBLIC_API_BASE_URL` | Base URL API cho thiết bị/emulator |
| `EXPO_PUBLIC_SOCKET_URL` | URL Socket.IO |
| `EXPO_PUBLIC_SOCKET_PATH` | Path Socket.IO |
| `EXPO_PUBLIC_APP_NAME` | Tên ứng dụng |
| `EXPO_PUBLIC_VNPAY_RETURN_PATH` | Path nhận diện Return VNPAY trong WebView |

---

## 2. ĐẶC TẢ CƠ SỞ DỮ LIỆU

### 2.1. Tổng quan migration và số bảng

Hệ thống có **18 bảng**: 17 bảng nghiệp vụ + `schema_migrations`.

| Migration | Nội dung chính |
|---|---|
| `001_init.sql` | Tạo 13 bảng gốc: `vai_tro`, `chi_nhanh`, `nguoi_dung`, `loai_xe`, `xe`, `so_do_ghe`, `tuyen_duong`, `diem_dung`, `chuyen_xe`, `don_dat_ve`, `chi_tiet_ve`, `thanh_toan`, `giu_cho_tam_thoi`; tạo 5 index ban đầu |
| `002_optional_constraints.sql` | Thêm `chi_tiet_ve.trang_thai_ve`, cột generated `ma_ghe_hieu_luc`; thay unique ghế theo vé hiệu lực; unique giao dịch VNPAY; index tra cứu |
| `003_refunds_workforce_payroll.sql` | Thêm thông tin hoàn tiền vào `don_dat_ve`; tạo `ca_lam_viec`, `bang_luong` |
| `004_trip_cancellation_reason.sql` | Thêm `chuyen_xe.ly_do_huy`, `chuyen_xe.thoi_gian_huy`, index trạng thái/giờ xuất bến |
| `005_payroll_config.sql` | Tạo `cau_hinh_luong`; bổ sung 10 cột cấu hình/snapshot/điều chỉnh vào `bang_luong` |
| `006_password_reset_otp.sql` | Tạo `yeu_cau_dat_lai_mat_khau` |
| Runtime migrator | Tự tạo `schema_migrations` để lưu file đã chạy |

**Lưu ý thiết kế:** các trạng thái nghiệp vụ dùng `VARCHAR` + hằng số TypeScript/validator, **không dùng kiểu `ENUM` của MySQL**. Vì vậy ràng buộc giá trị trạng thái nằm ở tầng ứng dụng, không phải CHECK constraint của DB.

### 2.2. Đặc tả 18 bảng

#### 2.2.1. Bảng `vai_tro`

Mục đích: danh mục vai trò người dùng.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `ma_vai_tro` | `INT` | PK, AUTO_INCREMENT, NOT NULL | Khóa chính vai trò |
| 2 | `ten_vai_tro` | `VARCHAR(50)` | NOT NULL, UNIQUE | Mã vai trò: `QUAN_TRI_VIEN`, `QUAN_LY_CHI_NHANH`, `NHAN_VIEN_PHONG_VE`, `DIEU_HANH`, `TAI_XE`, `KHACH_HANG` |
| 3 | `mo_ta` | `VARCHAR(255)` | NULL | Mô tả vai trò |

#### 2.2.2. Bảng `chi_nhanh`

Mục đích: chi nhánh/phòng vé theo tỉnh.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `ma_chi_nhanh` | `INT` | PK, AUTO_INCREMENT, NOT NULL | Khóa chính chi nhánh |
| 2 | `ma_dinh_danh` | `VARCHAR(20)` | NOT NULL, UNIQUE | Mã định danh chi nhánh |
| 3 | `ten_chi_nhanh` | `VARCHAR(150)` | NOT NULL | Tên chi nhánh |
| 4 | `so_dien_thoai` | `VARCHAR(15)` | NOT NULL | Điện thoại liên hệ |
| 5 | `dia_chi` | `VARCHAR(255)` | NOT NULL | Địa chỉ |
| 6 | `tinh_thanh` | `VARCHAR(100)` | NOT NULL | Tỉnh/thành phố, dùng cho branch scope |
| 7 | `trang_thai_hoat_dong` | `BOOLEAN` | NULL, DEFAULT `TRUE` | Chi nhánh đang hoạt động hay không |

#### 2.2.3. Bảng `nguoi_dung`

Mục đích: tài khoản toàn hệ thống.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `ma_nguoi_dung` | `BIGINT` | PK, AUTO_INCREMENT, NOT NULL | Khóa chính người dùng |
| 2 | `ma_vai_tro` | `INT` | NOT NULL, FK → `vai_tro.ma_vai_tro` | Vai trò |
| 3 | `ma_chi_nhanh` | `INT` | NULL, FK → `chi_nhanh.ma_chi_nhanh`, ON DELETE SET NULL | Chi nhánh trực thuộc; NULL với admin/khách |
| 4 | `ho_va_ten` | `VARCHAR(100)` | NOT NULL | Họ tên |
| 5 | `so_dien_thoai` | `VARCHAR(15)` | NOT NULL, UNIQUE | Số điện thoại đăng nhập |
| 6 | `email` | `VARCHAR(100)` | NULL, UNIQUE | Email nhận OTP |
| 7 | `mat_khau_ma_hoa` | `VARCHAR(255)` | NOT NULL | Hash BCrypt |
| 8 | `trang_thai_tai_khoan` | `VARCHAR(20)` | NULL, DEFAULT `HOAT_DONG` | `HOAT_DONG`, `KHOA` |
| 9 | `thoi_gian_tao` | `TIMESTAMP` | NULL, DEFAULT `CURRENT_TIMESTAMP` | Thời điểm tạo |

#### 2.2.4. Bảng `loai_xe`

Mục đích: danh mục cấu hình loại xe.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `ma_loai_xe` | `INT` | PK, AUTO_INCREMENT, NOT NULL | Khóa chính loại xe |
| 2 | `ten_loai_xe` | `VARCHAR(100)` | NOT NULL | Tên loại xe; unique được kiểm tra ở service, **không có unique DB** |
| 3 | `so_tang` | `INT` | NULL, DEFAULT `2` | Số tầng |
| 4 | `tong_so_ghe` | `INT` | NOT NULL | Tổng số ghế của loại xe |

#### 2.2.5. Bảng `xe`

Mục đích: phương tiện cụ thể.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `ma_xe` | `INT` | PK, AUTO_INCREMENT, NOT NULL | Khóa chính xe |
| 2 | `ma_loai_xe` | `INT` | NOT NULL, FK → `loai_xe.ma_loai_xe` | Loại xe |
| 3 | `bien_so_xe` | `VARCHAR(20)` | NOT NULL, UNIQUE | Biển số |
| 4 | `hang_san_xuat` | `VARCHAR(50)` | NULL | Hãng sản xuất |
| 5 | `trang_thai` | `VARCHAR(30)` | NULL, DEFAULT `HOAT_DONG` | Trạng thái kỹ thuật lưu DB: `HOAT_DONG`, `BAO_DUONG`; API suy diễn thêm `DANG_CHAY` |

#### 2.2.6. Bảng `so_do_ghe`

Mục đích: tọa độ ghế theo loại xe.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `ma_ghe` | `INT` | PK, AUTO_INCREMENT, NOT NULL | Khóa chính ghế mẫu |
| 2 | `ma_loai_xe` | `INT` | NOT NULL, FK → `loai_xe.ma_loai_xe`, ON DELETE CASCADE | Loại xe |
| 3 | `ky_hieu_ghe` | `VARCHAR(10)` | NOT NULL, UNIQUE cùng `ma_loai_xe` (`uk_loai_xe_ky_hieu`) | Ký hiệu ghế như `A01`, `B17` |
| 4 | `tang` | `INT` | NOT NULL, DEFAULT `1` | Tầng |
| 5 | `hang` | `INT` | NOT NULL | Hàng |
| 6 | `cot` | `INT` | NOT NULL | Cột |
| 7 | `loai_cho` | `VARCHAR(20)` | NULL, DEFAULT `THUONG` | `THUONG`, `VIP` |

#### 2.2.7. Bảng `tuyen_duong`

Mục đích: tuyến đường.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `ma_tuyen` | `INT` | PK, AUTO_INCREMENT, NOT NULL | Khóa chính tuyến |
| 2 | `ten_tuyen` | `VARCHAR(150)` | NOT NULL | Tên tuyến |
| 3 | `tinh_di` | `VARCHAR(100)` | NOT NULL | Tỉnh/thành xuất phát |
| 4 | `tinh_den` | `VARCHAR(100)` | NOT NULL | Tỉnh/thành đích |
| 5 | `khoang_cach_km` | `DECIMAL(6,2)` | NOT NULL | Khoảng cách |
| 6 | `thoi_gian_chay_du_kien` | `INT` | NOT NULL | Thời gian chạy dự kiến, phút |
| 7 | `trang_thai` | `BOOLEAN` | NULL, DEFAULT `TRUE` | Tuyến còn khai thác hay không |

#### 2.2.8. Bảng `diem_dung`

Mục đích: điểm đón/trả/trung chuyển của tuyến.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `ma_diem_dung` | `INT` | PK, AUTO_INCREMENT, NOT NULL | Khóa chính điểm dừng |
| 2 | `ma_tuyen` | `INT` | NOT NULL, FK → `tuyen_duong.ma_tuyen`, ON DELETE CASCADE | Tuyến |
| 3 | `ten_diem_dung` | `VARCHAR(150)` | NOT NULL | Tên điểm |
| 4 | `dia_chi` | `VARCHAR(255)` | NULL | Địa chỉ |
| 5 | `loai_diem` | `VARCHAR(20)` | NOT NULL | `DON`, `TRA`, `TRUNG_CHUYEN` |
| 6 | `thu_tu_dung` | `INT` | NOT NULL | Thứ tự trên hành trình |

#### 2.2.9. Bảng `chuyen_xe`

Mục đích: lịch chạy cụ thể.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `ma_chuyen` | `BIGINT` | PK, AUTO_INCREMENT, NOT NULL | Khóa chính chuyến |
| 2 | `ma_tuyen` | `INT` | NOT NULL, FK → `tuyen_duong.ma_tuyen` | Tuyến |
| 3 | `ma_xe` | `INT` | NOT NULL, FK → `xe.ma_xe` | Xe |
| 4 | `ma_tai_xe` | `BIGINT` | NOT NULL, FK → `nguoi_dung.ma_nguoi_dung` | Tài xế |
| 5 | `thoi_gian_xuat_ben` | `DATETIME` | NOT NULL | Giờ xuất bến |
| 6 | `thoi_gian_den_du_kien` | `DATETIME` | NOT NULL | Giờ đến dự kiến |
| 7 | `gia_ve_co_ban` | `DECIMAL(12,2)` | NOT NULL | Giá cơ bản |
| 8 | `trang_thai` | `VARCHAR(30)` | NULL, DEFAULT `SAP_CHAY` | `SAP_CHAY`, `DANG_CHAY`, `HOAN_THANH`, `HUY` |
| 9 | `ly_do_huy` | `VARCHAR(255)` | NULL | Lý do hủy, thêm bởi migration 004 |
| 10 | `thoi_gian_huy` | `DATETIME` | NULL | Thời điểm hủy |

#### 2.2.10. Bảng `don_dat_ve`

Mục đích: đơn đặt vé tổng thể. Lưu ý: bảng **không có cột `ma_chuyen`**; chuyến được suy ra từ `chi_tiet_ve`.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `ma_don_ve` | `BIGINT` | PK, AUTO_INCREMENT, NOT NULL | Khóa chính đơn |
| 2 | `ma_dinh_danh_don` | `VARCHAR(30)` | NOT NULL, UNIQUE | Mã đơn hiển thị, ví dụ `MIKEY...` |
| 3 | `ma_khach_hang` | `BIGINT` | NULL, FK → `nguoi_dung.ma_nguoi_dung`, ON DELETE SET NULL | Khách có tài khoản; NULL với khách tại quầy |
| 4 | `ho_ten_khach` | `VARCHAR(100)` | NOT NULL | Tên khách |
| 5 | `so_dien_thoai_khach` | `VARCHAR(15)` | NOT NULL | SĐT khách |
| 6 | `email_khach` | `VARCHAR(100)` | NULL | Email khách |
| 7 | `ma_nhan_vien_ban` | `BIGINT` | NULL, FK → `nguoi_dung.ma_nguoi_dung`, ON DELETE SET NULL | Nhân viên bán; NULL nếu khách tự đặt |
| 8 | `ma_chi_nhanh_ban` | `INT` | NULL, FK → `chi_nhanh.ma_chi_nhanh`, ON DELETE SET NULL | Chi nhánh bán; NULL với đơn online |
| 9 | `ma_diem_don` | `INT` | NOT NULL, FK → `diem_dung.ma_diem_dung` | Điểm đón |
| 10 | `ma_diem_tra` | `INT` | NOT NULL, FK → `diem_dung.ma_diem_dung` | Điểm trả |
| 11 | `tong_tien` | `DECIMAL(12,2)` | NOT NULL | Tổng tiền vé |
| 12 | `so_tien_hoan` | `DECIMAL(12,2)` | NOT NULL, DEFAULT `0` | Tổng đã hoàn, cộng dồn |
| 13 | `ly_do_hoan` | `VARCHAR(500)` | NULL | Lý do hoàn gần nhất |
| 14 | `thoi_gian_hoan` | `DATETIME` | NULL | Thời điểm hoàn gần nhất |
| 15 | `nguoi_hoan` | `BIGINT` | NULL, FK → `nguoi_dung.ma_nguoi_dung`, ON DELETE SET NULL | Người thực hiện hoàn |
| 16 | `trang_thai_don` | `VARCHAR(30)` | NULL, DEFAULT `CHO_THANH_TOAN` | `CHO_THANH_TOAN`, `DA_THANH_TOAN`, `DA_HUY` |
| 17 | `thoi_gian_tao` | `TIMESTAMP` | NULL, DEFAULT `CURRENT_TIMESTAMP` | Thời điểm tạo |

#### 2.2.11. Bảng `chi_tiet_ve`

Mục đích: vé theo từng ghế và dữ liệu QR soát vé.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `ma_ve` | `BIGINT` | PK, AUTO_INCREMENT, NOT NULL | Khóa chính vé |
| 2 | `ma_don_ve` | `BIGINT` | NOT NULL, FK → `don_dat_ve.ma_don_ve`, ON DELETE CASCADE | Đơn |
| 3 | `ma_chuyen` | `BIGINT` | NOT NULL, FK → `chuyen_xe.ma_chuyen` | Chuyến |
| 4 | `ma_ghe` | `INT` | NOT NULL, FK → `so_do_ghe.ma_ghe` | Ghế mẫu |
| 5 | `ky_hieu_ghe` | `VARCHAR(10)` | NOT NULL | Ký hiệu ghế tại thời điểm bán |
| 6 | `gia_ve` | `DECIMAL(12,2)` | NOT NULL | Giá vé thực tế |
| 7 | `ma_qr_kiem_tra` | `VARCHAR(255)` | NOT NULL, UNIQUE | Chuỗi QR token đã ký |
| 8 | `trang_thai_soat_ve` | `VARCHAR(30)` | NULL, DEFAULT `CHUA_LEN_XE` | `CHUA_LEN_XE`, `DA_LEN_XE` |
| 9 | `trang_thai_ve` | `VARCHAR(20)` | NOT NULL, DEFAULT `HIEU_LUC` | `HIEU_LUC`, `DA_HUY`; SQL hủy chuyến còn ghi `DA_HOAN_TIEN` |
| 10 | `ma_ghe_hieu_luc` | `INT` | GENERATED ALWAYS AS `CASE WHEN trang_thai_ve='HIEU_LUC' THEN ma_ghe ELSE NULL END` STORED, NULL | Cột generated giải phóng unique ghế khi vé hủy |
| 11 | `thoi_gian_soat_ve` | `DATETIME` | NULL | Thời điểm soát |
| 12 | `tai_xe_soat_ve` | `BIGINT` | NULL, FK → `nguoi_dung.ma_nguoi_dung`, ON DELETE SET NULL | Tài xế soát |

Ràng buộc quan trọng: `UNIQUE (ma_chuyen, ma_ghe_hieu_luc)` (`uk_chuyen_ghe_hieu_luc`) thay cho unique cũ `(ma_chuyen, ma_ghe)`; unique này chỉ chặn trùng khi vé còn `HIEU_LUC`, cho phép bán lại ghế sau khi vé cũ bị hủy.

#### 2.2.12. Bảng `thanh_toan`

Mục đích: nhật ký giao dịch thanh toán. Một đơn có thể có nhiều bản ghi thanh toán theo schema.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `ma_thanh_toan` | `BIGINT` | PK, AUTO_INCREMENT, NOT NULL | Khóa chính giao dịch |
| 2 | `ma_don_ve` | `BIGINT` | NOT NULL, FK → `don_dat_ve.ma_don_ve` | Đơn |
| 3 | `phuong_thuc` | `VARCHAR(30)` | NOT NULL | `TIEN_MAT`, `VNPAY` |
| 4 | `ma_giao_dich_vnpay` | `VARCHAR(100)` | NULL, UNIQUE | Mã giao dịch VNPAY; UNIQUE cho phép nhiều NULL |
| 5 | `so_tien` | `DECIMAL(12,2)` | NOT NULL | Số tiền |
| 6 | `trang_thai` | `VARCHAR(30)` | NOT NULL | `CHO_XU_LY`, `THANH_CONG`, `THAT_BAI` |
| 7 | `thong_tin_phan_hoi` | `TEXT` | NULL | Payload phản hồi VNPAY |
| 8 | `thoi_gian_thanh_toan` | `TIMESTAMP` | NULL, DEFAULT `CURRENT_TIMESTAMP` | Thời điểm thanh toán |

#### 2.2.13. Bảng `giu_cho_tam_thoi`

Mục đích: mirror DB của giữ ghế Redis. Bảng **không có FK** tới chuyến/ghế; khóa ghế là `(ma_chuyen, ky_hieu_ghe)`.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `ma_chuyen` | `BIGINT` | PK (composite), NOT NULL | Chuyến |
| 2 | `ky_hieu_ghe` | `VARCHAR(10)` | PK (composite), NOT NULL | Ghế |
| 3 | `ma_nguoi_dung` | `VARCHAR(50)` | NOT NULL | Thực chất là `owner_ref`/socket owner, không phải FK người dùng |
| 4 | `thoi_gian_het_han` | `DATETIME` | NOT NULL | Hạn giữ |
| 5 | `thoi_gian_tao` | `TIMESTAMP` | NULL, DEFAULT `CURRENT_TIMESTAMP` | Thời điểm tạo |

#### 2.2.14. Bảng `yeu_cau_dat_lai_mat_khau`

Mục đích: yêu cầu OTP đặt lại mật khẩu.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `ma_yeu_cau` | `BIGINT` | PK, AUTO_INCREMENT, NOT NULL | Khóa chính |
| 2 | `ma_nguoi_dung` | `BIGINT` | NOT NULL, FK → `nguoi_dung.ma_nguoi_dung`, ON DELETE CASCADE | Người dùng |
| 3 | `email` | `VARCHAR(100)` | NOT NULL | Email nhận OTP |
| 4 | `otp_hash` | `CHAR(64)` | NOT NULL | Hash HMAC-SHA256 của OTP |
| 5 | `so_lan_nhap_sai` | `TINYINT UNSIGNED` | NOT NULL, DEFAULT `0` | Số lần nhập sai |
| 6 | `het_han_luc` | `DATETIME` | NOT NULL | Hạn OTP |
| 7 | `da_su_dung_luc` | `DATETIME` | NULL | Thời điểm dùng/khóa |
| 8 | `ip_yeu_cau` | `VARCHAR(45)` | NULL | IP yêu cầu |
| 9 | `tao_luc` | `TIMESTAMP` | NULL, DEFAULT `CURRENT_TIMESTAMP` | Thời điểm tạo |

#### 2.2.15. Bảng `ca_lam_viec`

Mục đích: phân ca/chấm công.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `ma_ca` | `BIGINT` | PK, AUTO_INCREMENT, NOT NULL | Khóa chính ca |
| 2 | `ma_nguoi_dung` | `BIGINT` | NOT NULL, FK → `nguoi_dung.ma_nguoi_dung`, ON DELETE CASCADE | Nhân sự |
| 3 | `ngay_lam` | `DATE` | NOT NULL | Ngày làm |
| 4 | `loai_ca` | `VARCHAR(10)` | NOT NULL | `SANG`, `CHIEU`, `TOI` |
| 5 | `so_gio` | `DECIMAL(5,2)` | NOT NULL, DEFAULT `8.00` | Số giờ |
| 6 | `trang_thai` | `VARCHAR(20)` | NOT NULL, DEFAULT `DA_CHAM_CONG` | `DA_CHAM_CONG`, `VANG` |
| 7 | `ghi_chu` | `VARCHAR(255)` | NULL | Ghi chú |
| 8 | `thoi_gian_tao` | `TIMESTAMP` | NULL, DEFAULT `CURRENT_TIMESTAMP` | Thời điểm tạo |

Ràng buộc: `UNIQUE (ma_nguoi_dung, ngay_lam, loai_ca)`.

#### 2.2.16. Bảng `bang_luong`

Mục đích: snapshot bảng lương tháng.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `ma_luong` | `BIGINT` | PK, AUTO_INCREMENT, NOT NULL | Khóa chính |
| 2 | `ma_nguoi_dung` | `BIGINT` | NOT NULL, FK → `nguoi_dung.ma_nguoi_dung`, ON DELETE CASCADE | Nhân sự |
| 3 | `thang` | `TINYINT` | NOT NULL | Tháng |
| 4 | `nam` | `SMALLINT` | NOT NULL | Năm |
| 5 | `ma_cau_hinh` | `BIGINT` | NULL, FK → `cau_hinh_luong.ma_cau_hinh`, ON DELETE SET NULL | Cấu hình đã áp dụng |
| 6 | `luong_co_ban` | `DECIMAL(12,2)` | NOT NULL, DEFAULT `0` | Lương cơ bản snapshot |
| 7 | `so_ca_lam` | `INT` | NOT NULL, DEFAULT `0` | Số ca chấm công |
| 8 | `tien_luong_ca` | `DECIMAL(12,2)` | NOT NULL, DEFAULT `0` | Tiền giờ công |
| 9 | `don_gia_gio` | `DECIMAL(12,2)` | NOT NULL, DEFAULT `0` | Đơn giá giờ snapshot |
| 10 | `so_chuyen_hoan_thanh` | `INT` | NOT NULL, DEFAULT `0` | Số chuyến hoàn thành của tài xế |
| 11 | `phu_cap_chuyen` | `DECIMAL(12,2)` | NOT NULL, DEFAULT `0` | Tiền phụ cấp chuyến |
| 12 | `muc_phu_cap_chuyen` | `DECIMAL(12,2)` | NOT NULL, DEFAULT `0` | Đơn giá phụ cấp/chuyến |
| 13 | `thuong_doanh_so` | `DECIMAL(12,2)` | NOT NULL, DEFAULT `0` | Hoa hồng doanh số |
| 14 | `ty_le_hoa_hong` | `DECIMAL(5,4)` | NOT NULL, DEFAULT `0` | Tỷ lệ hoa hồng snapshot |
| 15 | `tong_thu_nhap` | `DECIMAL(12,2)` | NOT NULL, DEFAULT `0` | Gross |
| 16 | `giam_tru_tncn` | `DECIMAL(12,2)` | NOT NULL, DEFAULT `0` | Giảm trừ gia cảnh |
| 17 | `thue_tncn` | `DECIMAL(12,2)` | NOT NULL, DEFAULT `0` | Thuế TNCN |
| 18 | `phu_cap_them` | `DECIMAL(12,2)` | NOT NULL, DEFAULT `0` | Phụ cấp điều chỉnh thêm |
| 19 | `khau_tru` | `DECIMAL(12,2)` | NOT NULL, DEFAULT `0` | Khấu trừ điều chỉnh |
| 20 | `ghi_chu_dieu_chinh` | `VARCHAR(255)` | NULL | Ghi chú điều chỉnh |
| 21 | `nguoi_dieu_chinh` | `BIGINT` | NULL, FK → `nguoi_dung.ma_nguoi_dung`, ON DELETE SET NULL | Người điều chỉnh |
| 22 | `thoi_gian_dieu_chinh` | `DATETIME` | NULL | Thời điểm điều chỉnh |
| 23 | `thuc_linh` | `DECIMAL(12,2)` | NOT NULL, DEFAULT `0` | Net |
| 24 | `trang_thai_chi_tra` | `VARCHAR(30)` | NOT NULL, DEFAULT `CHUA_CHI` | `CHUA_CHI`, `DA_CHI` |
| 25 | `thoi_gian_tao` | `TIMESTAMP` | NULL, DEFAULT `CURRENT_TIMESTAMP` | Thời điểm tạo |
| 26 | `thoi_gian_cap_nhat` | `TIMESTAMP` | NULL, DEFAULT `CURRENT_TIMESTAMP`, ON UPDATE `CURRENT_TIMESTAMP` | Thời điểm cập nhật |

Ràng buộc: `UNIQUE (ma_nguoi_dung, thang, nam)` (`uk_bangluong_nguoi_ky`).

#### 2.2.17. Bảng `cau_hinh_luong`

Mục đích: cấu hình lương theo vai trò hoặc nhân sự, có ngày hiệu lực.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `ma_cau_hinh` | `BIGINT` | PK, AUTO_INCREMENT, NOT NULL | Khóa chính |
| 2 | `ma_vai_tro` | `INT` | NULL, FK → `vai_tro.ma_vai_tro`, ON DELETE CASCADE | Cấu hình theo vai trò |
| 3 | `ma_nguoi_dung` | `BIGINT` | NULL, FK → `nguoi_dung.ma_nguoi_dung`, ON DELETE CASCADE | Cấu hình theo nhân sự |
| 4 | `luong_co_ban` | `DECIMAL(12,2)` | NOT NULL, DEFAULT `0` | Lương cơ bản |
| 5 | `tien_luong_gio` | `DECIMAL(12,2)` | NOT NULL, DEFAULT `0` | Tiền/giờ |
| 6 | `phu_cap_chuyen` | `DECIMAL(12,2)` | NOT NULL, DEFAULT `0` | Phụ cấp/chuyến |
| 7 | `ty_le_hoa_hong` | `DECIMAL(5,4)` | NOT NULL, DEFAULT `0` | Tỷ lệ hoa hồng 0..1 |
| 8 | `giam_tru_tncn` | `DECIMAL(12,2)` | NOT NULL, DEFAULT `0` | Giảm trừ TNCN |
| 9 | `ngay_hieu_luc` | `DATE` | NOT NULL | Ngày bắt đầu hiệu lực |
| 10 | `ghi_chu` | `VARCHAR(255)` | NULL | Ghi chú |
| 11 | `nguoi_tao` | `BIGINT` | NULL, FK → `nguoi_dung.ma_nguoi_dung`, ON DELETE SET NULL | Người tạo |
| 12 | `thoi_gian_tao` | `TIMESTAMP` | NULL, DEFAULT `CURRENT_TIMESTAMP` | Thời điểm tạo |

Ràng buộc nghiệp vụ: service bắt buộc **XOR** `ma_vai_tro`/`ma_nguoi_dung` (đúng một giá trị khác NULL); DB không có CHECK cho quy tắc này.

#### 2.2.18. Bảng `schema_migrations`

Mục đích: lịch sử migration do `backend/src/db/migrator.ts` tạo.

| STT | Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|---:|---|---|---|---|
| 1 | `id` | `INT` | PK, AUTO_INCREMENT, NOT NULL | Khóa chính |
| 2 | `ten_file` | `VARCHAR(255)` | NOT NULL, UNIQUE | Tên file migration đã chạy |
| 3 | `thoi_gian_chay` | `TIMESTAMP` | NULL, DEFAULT `CURRENT_TIMESTAMP` | Thời điểm chạy |

### 2.3. Danh sách khóa ngoại

Ký hiệu: `N:1` là phía bảng con nhiều, bảng cha một; cột nullable thể hiện phía con `0..1`. `ON UPDATE` không khai báo ở mọi FK, tức dùng mặc định InnoDB `RESTRICT`/`NO ACTION`.

| STT | Bảng con (cột) → Bảng cha (cột) | Loại | ON DELETE | ON UPDATE |
|---:|---|---|---|---|
| 1 | `nguoi_dung.ma_vai_tro` → `vai_tro.ma_vai_tro` | N:1 (cha 1-N) | RESTRICT | RESTRICT mặc định |
| 2 | `nguoi_dung.ma_chi_nhanh` → `chi_nhanh.ma_chi_nhanh` | N:1, nullable (0..1 phía con) | SET NULL | RESTRICT mặc định |
| 3 | `xe.ma_loai_xe` → `loai_xe.ma_loai_xe` | N:1 | RESTRICT | RESTRICT mặc định |
| 4 | `so_do_ghe.ma_loai_xe` → `loai_xe.ma_loai_xe` | N:1 | CASCADE | RESTRICT mặc định |
| 5 | `diem_dung.ma_tuyen` → `tuyen_duong.ma_tuyen` | N:1 | CASCADE | RESTRICT mặc định |
| 6 | `chuyen_xe.ma_tuyen` → `tuyen_duong.ma_tuyen` | N:1 | RESTRICT | RESTRICT mặc định |
| 7 | `chuyen_xe.ma_xe` → `xe.ma_xe` | N:1 | RESTRICT | RESTRICT mặc định |
| 8 | `chuyen_xe.ma_tai_xe` → `nguoi_dung.ma_nguoi_dung` | N:1 | RESTRICT | RESTRICT mặc định |
| 9 | `don_dat_ve.ma_khach_hang` → `nguoi_dung.ma_nguoi_dung` | N:1, nullable | SET NULL | RESTRICT mặc định |
| 10 | `don_dat_ve.ma_nhan_vien_ban` → `nguoi_dung.ma_nguoi_dung` | N:1, nullable | SET NULL | RESTRICT mặc định |
| 11 | `don_dat_ve.ma_chi_nhanh_ban` → `chi_nhanh.ma_chi_nhanh` | N:1, nullable | SET NULL | RESTRICT mặc định |
| 12 | `don_dat_ve.ma_diem_don` → `diem_dung.ma_diem_dung` | N:1 | RESTRICT | RESTRICT mặc định |
| 13 | `don_dat_ve.ma_diem_tra` → `diem_dung.ma_diem_dung` | N:1 | RESTRICT | RESTRICT mặc định |
| 14 | `don_dat_ve.nguoi_hoan` → `nguoi_dung.ma_nguoi_dung` | N:1, nullable | SET NULL | RESTRICT mặc định |
| 15 | `chi_tiet_ve.ma_don_ve` → `don_dat_ve.ma_don_ve` | N:1 | CASCADE | RESTRICT mặc định |
| 16 | `chi_tiet_ve.ma_chuyen` → `chuyen_xe.ma_chuyen` | N:1 | RESTRICT | RESTRICT mặc định |
| 17 | `chi_tiet_ve.ma_ghe` → `so_do_ghe.ma_ghe` | N:1 | RESTRICT | RESTRICT mặc định |
| 18 | `chi_tiet_ve.tai_xe_soat_ve` → `nguoi_dung.ma_nguoi_dung` | N:1, nullable | SET NULL | RESTRICT mặc định |
| 19 | `thanh_toan.ma_don_ve` → `don_dat_ve.ma_don_ve` | N:1 | RESTRICT | RESTRICT mặc định |
| 20 | `yeu_cau_dat_lai_mat_khau.ma_nguoi_dung` → `nguoi_dung.ma_nguoi_dung` | N:1 | CASCADE | RESTRICT mặc định |
| 21 | `ca_lam_viec.ma_nguoi_dung` → `nguoi_dung.ma_nguoi_dung` | N:1 | CASCADE | RESTRICT mặc định |
| 22 | `bang_luong.ma_nguoi_dung` → `nguoi_dung.ma_nguoi_dung` | N:1 | CASCADE | RESTRICT mặc định |
| 23 | `bang_luong.ma_cau_hinh` → `cau_hinh_luong.ma_cau_hinh` | N:1, nullable | SET NULL | RESTRICT mặc định |
| 24 | `bang_luong.nguoi_dieu_chinh` → `nguoi_dung.ma_nguoi_dung` | N:1, nullable | SET NULL | RESTRICT mặc định |
| 25 | `cau_hinh_luong.ma_vai_tro` → `vai_tro.ma_vai_tro` | N:1, nullable | CASCADE | RESTRICT mặc định |
| 26 | `cau_hinh_luong.ma_nguoi_dung` → `nguoi_dung.ma_nguoi_dung` | N:1, nullable | CASCADE | RESTRICT mặc định |
| 27 | `cau_hinh_luong.nguoi_tao` → `nguoi_dung.ma_nguoi_dung` | N:1, nullable | SET NULL | RESTRICT mặc định |

Không có FK vật lý cho `giu_cho_tam_thoi` (chủ ý để giảm khóa nóng/cho phép Redis TTL quyết định) và không có FK từ `thanh_toan`/`chi_tiet_ve` tới bảng log khác.

### 2.4. Ràng buộc UNIQUE và INDEX quan trọng

#### UNIQUE

| STT | Tên ràng buộc | Bảng | Cột | Ý nghĩa |
|---:|---|---|---|---|
| 1 | `ten_vai_tro` (unique inline) | `vai_tro` | `ten_vai_tro` | Không trùng tên vai trò |
| 2 | `ma_dinh_danh` (unique inline) | `chi_nhanh` | `ma_dinh_danh` | Không trùng mã chi nhánh |
| 3 | `so_dien_thoai` (unique inline) | `nguoi_dung` | `so_dien_thoai` | Không trùng số đăng nhập |
| 4 | `email` (unique inline) | `nguoi_dung` | `email` | Email duy nhất nếu có |
| 5 | `bien_so_xe` (unique inline) | `xe` | `bien_so_xe` | Không trùng biển số |
| 6 | `uk_loai_xe_ky_hieu` | `so_do_ghe` | `ma_loai_xe`, `ky_hieu_ghe` | Không trùng ký hiệu ghế trong loại xe |
| 7 | `ma_dinh_danh_don` (unique inline) | `don_dat_ve` | `ma_dinh_danh_don` | Không trùng mã đơn |
| 8 | `ma_qr_kiem_tra` (unique inline) | `chi_tiet_ve` | `ma_qr_kiem_tra` | Không trùng QR token |
| 9 | `uk_chuyen_ghe_hieu_luc` | `chi_tiet_ve` | `ma_chuyen`, `ma_ghe_hieu_luc` | Chống bán trùng ghế khi vé còn hiệu lực |
| 10 | `uk_thanhtoan_vnpay` | `thanh_toan` | `ma_giao_dich_vnpay` | Chống trùng giao dịch VNPAY |
| 11 | `uk_calamviec_nguoi_ngay_ca` | `ca_lam_viec` | `ma_nguoi_dung`, `ngay_lam`, `loai_ca` | Không trùng ca |
| 12 | `uk_bangluong_nguoi_ky` | `bang_luong` | `ma_nguoi_dung`, `thang`, `nam` | Mỗi người một bảng lương/tháng |
| 13 | `ten_file` (unique inline) | `schema_migrations` | `ten_file` | Mỗi migration chạy một lần |

Ràng buộc unique cấp ứng dụng (không phải DB): `loai_xe.ten_loai_xe` do `VehicleTypeRepository.nameExists` kiểm tra; `cau_hinh_luong` XOR vai trò/nhân sự do service kiểm tra.

#### INDEX

| STT | Tên index | Bảng | Cột | Mục đích |
|---:|---|---|---|---|
| 1 | `idx_nguoidung_sdt` | `nguoi_dung` | `so_dien_thoai` | Tra cứu đăng nhập/tìm user |
| 2 | `idx_chuyenxe_thoigian` | `chuyen_xe` | `thoi_gian_xuat_ben`, `trang_thai` | Lọc chuyến theo thời gian/trạng thái |
| 3 | `idx_chitietve_chuyen` | `chi_tiet_ve` | `ma_chuyen` | Lấy vé theo chuyến |
| 4 | `idx_dondatve_madinhdanh` | `don_dat_ve` | `ma_dinh_danh_don` | Tra cứu mã đơn |
| 5 | `idx_giuchotamthoi_hethan` | `giu_cho_tam_thoi` | `thoi_gian_het_han` | Job quét ghế hết hạn |
| 6 | `idx_chitietve_ghe` | `chi_tiet_ve` | `ma_ghe` | Tra cứu vé theo ghế |
| 7 | `idx_thanhtoan_don_trangthai` | `thanh_toan` | `ma_don_ve`, `trang_thai` | Tìm giao dịch của đơn |
| 8 | `idx_dondatve_trangthai_thoigian` | `don_dat_ve` | `trang_thai_don`, `thoi_gian_tao` | Quét đơn hết hạn |
| 9 | `idx_chuyenxe_tuyen_thoigian` | `chuyen_xe` | `ma_tuyen`, `thoi_gian_xuat_ben` | Tra cứu lịch tuyến |
| 10 | `idx_chuyenxe_trangthai_xuatben` | `chuyen_xe` | `trang_thai`, `thoi_gian_xuat_ben` | Tìm chuyến SAP_CHAY quá giờ |
| 11 | `idx_calamviec_ngay` | `ca_lam_viec` | `ngay_lam` | Lọc ca theo ngày |
| 12 | `idx_calamviec_trangthai` | `ca_lam_viec` | `trang_thai` | Lọc chấm công/vắng |
| 13 | `idx_bangluong_ky` | `bang_luong` | `nam`, `thang` | Lọc bảng lương theo kỳ |
| 14 | `idx_cauhinhluong_vaitro_hieuLuc` | `cau_hinh_luong` | `ma_vai_tro`, `ngay_hieu_luc` | Tìm cấu hình vai trò |
| 15 | `idx_cauhinhluong_nguoidung_hieuLuc` | `cau_hinh_luong` | `ma_nguoi_dung`, `ngay_hieu_luc` | Tìm cấu hình nhân sự |
| 16 | `idx_yeucaudatlai_nguoidung` | `yeu_cau_dat_lai_mat_khau` | `ma_nguoi_dung`, `da_su_dung_luc`, `het_han_luc` | Lấy OTP còn hiệu lực |
| 17 | `idx_yeucaudatlai_email_tao` | `yeu_cau_dat_lai_mat_khau` | `email`, `tao_luc` | Rate limit/cooldown OTP |

### 2.5. Ghi chú kiểm toán CSDL

- `don_dat_ve` không lưu trực tiếp `ma_chuyen`; mọi truy vấn chuyến của đơn đi qua `chi_tiet_ve`.
- `giu_cho_tam_thoi.ma_nguoi_dung` là `owner_ref`/`socket_id`, không phải FK; đây là điểm dễ gây hiểu nhầm khi đọc ERD.
- `chi_tiet_ve.trang_thai_ve` trên thực tế có thể nhận `DA_HOAN_TIEN` do SQL hủy chuyến, dù hằng số `CHI_TIET_VE_STATUS` chỉ khai báo `HIEU_LUC` và `DA_HUY`.
- `chi_tiet_ve.ma_ghe_hieu_luc` là generated column; unique `(ma_chuyen, ma_ghe_hieu_luc)` là cơ chế DB chống race condition bán trùng ghế.
- `thanh_toan` không có unique theo `ma_don_ve`; một đơn có thể có nhiều giao dịch, nhất là khi VNPAY thất bại rồi thanh toán lại.
- `cau_hinh_luong` không có unique theo vai trò/người dùng/ngày hiệu lực; service chọn bản ghi mới nhất theo `ngay_hieu_luc DESC, ma_cau_hinh DESC`.
- Không có trigger DB cho trạng thái; toàn bộ chuyển trạng thái nằm trong service/repository.

---

## 3. ENUM VÀ VÒNG ĐỜI TRẠNG THÁI

### 3.1. Nguyên tắc biểu diễn

Các “enum” là hằng số TypeScript và cột `VARCHAR`, không phải kiểu `ENUM` MySQL. Vì vậy:

- DB không tự chặn giá trị lạ; service/validator phải kiểm tra.
- Các giá trị dưới đây là giá trị thực tế đang được code ghi/đọc.
- `DA_HOAN_TIEN` của vé là giá trị đặc biệt chỉ xuất hiện trong SQL hủy chuyến, không có trong object hằng số `CHI_TIET_VE_STATUS`.

### 3.2. Bảng giá trị trạng thái

| Thực thể | Cột | Giá trị thực tế | Nguồn |
|---|---|---|---|
| Vai trò | `vai_tro.ten_vai_tro` | `QUAN_TRI_VIEN`, `QUAN_LY_CHI_NHANH`, `NHAN_VIEN_PHONG_VE`, `DIEU_HANH`, `TAI_XE`, `KHACH_HANG` | `common/constants.ts` |
| Tài khoản | `nguoi_dung.trang_thai_tai_khoan` | `HOAT_DONG`, `KHOA` | `ACCOUNT_STATUS` |
| Đơn đặt vé | `don_dat_ve.trang_thai_don` | `CHO_THANH_TOAN`, `DA_THANH_TOAN`, `DA_HUY` | `DON_DAT_VE_STATUS` |
| Đơn — bộ lọc hiển thị | Query `trang_thai_don` | Thêm pseudo-status `DA_HOAN_TIEN` (full refund), `HOAN_MOT_PHAN` (partial) | `BookingService.resolveListFilters` |
| Vé — hiệu lực | `chi_tiet_ve.trang_thai_ve` | `HIEU_LUC`, `DA_HUY`, và `DA_HOAN_TIEN` do SQL hủy chuyến | `CHI_TIET_VE_STATUS`, `trips.repository.cancelTrip` |
| Vé — soát | `chi_tiet_ve.trang_thai_soat_ve` | `CHUA_LEN_XE`, `DA_LEN_XE` | `TRANG_THAI_SOAT_VE` |
| Chuyến | `chuyen_xe.trang_thai` | `SAP_CHAY`, `DANG_CHAY`, `HOAN_THANH`, `HUY` | `CHUYEN_XE_STATUS` / `TRIP_STATUS` |
| Xe — lưu DB | `xe.trang_thai` | `HOAT_DONG`, `BAO_DUONG` | `VEHICLE_TECHNICAL_STATUS` |
| Xe — hiển thị API | `trang_thai_hien_thi` | `HOAT_DONG`, `BAO_DUONG`, hoặc `DANG_CHAY` suy diễn từ chuyến | `VEHICLE_STATUS`, `vehicles.repository` |
| Thanh toán — phương thức | `thanh_toan.phuong_thuc` | `TIEN_MAT`, `VNPAY` | `PHUONG_THUC_THANH_TOAN` |
| Thanh toán — trạng thái | `thanh_toan.trang_thai` | `CHO_XU_LY`, `THANH_CONG`, `THAT_BAI` | `TRANG_THAI_THANH_TOAN` |
| Điểm dừng | `diem_dung.loai_diem` | `DON`, `TRA`, `TRUNG_CHUYEN` | SQL/schema |
| Ghế | `so_do_ghe.loai_cho` | `THUONG`, `VIP` | Schema/service |
| Ca làm | `ca_lam_viec.loai_ca` | `SANG`, `CHIEU`, `TOI` | `payroll.types.ts` |
| Ca làm | `ca_lam_viec.trang_thai` | `DA_CHAM_CONG`, `VANG` | `payroll.types.ts` |
| Bảng lương | `bang_luong.trang_thai_chi_tra` | `CHUA_CHI`, `DA_CHI` | `payroll.types.ts` |
| Giữ ghế | Không có cột trạng thái | Đang giữ khi Redis TTL > 0 / mirror `thoi_gian_het_han > now`; còn lại là hết hạn | Redis + `giu_cho_tam_thoi` |

### 3.3. Vòng đời Đơn đặt vé (`don_dat_ve`)

| Từ | Sang | Điều kiện/kích hoạt | Actor/nguồn |
|---|---|---|---|
| ∅ | `CHO_THANH_TOAN` | Tạo đơn VNPAY hoặc đơn khách/nhân viên chưa thu tiền ngay | `BookingService.create` |
| ∅ | `DA_THANH_TOAN` | Nhân viên bán vai trò bán vé chọn `TIEN_MAT`; thanh toán được ghi nhận thành công ngay | `BookingService.create` |
| `CHO_THANH_TOAN` | `DA_THANH_TOAN` | Xác nhận tiền mặt tại quầy | `BookingService.confirmCash` |
| `CHO_THANH_TOAN` | `DA_THANH_TOAN` | VNPAY IPN/Return thành công, đúng chữ ký, đúng số tiền | `PaymentService.processVnpayCallback` |
| `CHO_THANH_TOAN` | `DA_HUY` | Người dùng/nhân viên hủy khi đơn còn chờ thanh toán | `BookingService.cancel` |
| `CHO_THANH_TOAN` | `DA_HUY` | Quá `PAYMENT_TIMEOUT_MINUTES` (mặc định 15 phút), job quét 50 đơn/lần | `OrderExpiryJob` / `BookingService.expirePendingOrders` |
| `DA_THANH_TOAN` | `DA_THANH_TOAN` | Hoàn tiền một phần; đơn giữ trạng thái đã thanh toán, `so_tien_hoan` tăng | `BookingService.refund` |
| `DA_THANH_TOAN` | `DA_HUY` | Hoàn tiền toàn bộ các vé còn hiệu lực; `huy_don = true` | `BookingService.refund` |
| `DA_THANH_TOAN` | `DA_HUY` | Hủy chuyến; toàn bộ đơn của chuyến bị hủy, hoàn 100% `tong_tien` | `TripRepository.cancelTrip` |
| `DA_HUY` | — | Trạng thái cuối; VNPAY đến muộn không mở lại đơn | `PaymentService` |

### 3.4. Vòng đời Chi tiết vé (`chi_tiet_ve`)

| Từ | Sang | Điều kiện/kích hoạt |
|---|---|---|
| ∅ | `HIEU_LUC` / `CHUA_LEN_XE` | Tạo vé khi đặt đơn |
| `HIEU_LUC` | `DA_HUY` | Hủy đơn chờ thanh toán, đơn hết hạn, hoàn tiền các vé được chọn, hủy chuyến với vé chưa thanh toán |
| `HIEU_LUC` | `DA_HOAN_TIEN` | Hủy chuyến với vé thuộc đơn `DA_THANH_TOAN` (kể cả vé đã soát) |
| `CHUA_LEN_XE` | `DA_LEN_XE` | Tài xế soát QR/mã vé thành công trong cửa sổ cho phép |
| `DA_LEN_XE` | — | Không có API đảo trạng thái; vé đã lên xe bị chặn hoàn tiền qua `BookingService.refund` |
| `DA_HUY` / `DA_HOAN_TIEN` | — | Trạng thái cuối; QR check-in từ chối |

### 3.5. Vòng đời Chuyến xe (`chuyen_xe`)

Bảng chuyển trạng thái trong service:

| Từ | Sang | Điều kiện |
|---|---|---|
| ∅ | `SAP_CHAY` | Tạo chuyến; service bắt buộc trạng thái khởi tạo là `SAP_CHAY` |
| `SAP_CHAY` | `DANG_CHAY` | Đổi trạng thái; xe không được `BAO_DUONG` |
| `SAP_CHAY` | `HUY` | Hủy qua endpoint chuyên dụng: cho phép kể cả đã có vé, hoàn tiền/giải phóng ghế; hoặc đổi trạng thái `HUY` chỉ khi chưa có vé |
| `DANG_CHAY` | `HOAN_THANH` | Đổi trạng thái khi đang chạy |
| `HOAN_THANH` | — | Trạng thái cuối |
| `HUY` | — | Trạng thái cuối |
| `SAP_CHAY` | `HUY` | Tự động sau khi giờ xuất bến đã qua hơn 30 phút (`EXPIRY_GRACE_MINUTES = 30`) mà chuyến vẫn `SAP_CHAY`; lý do tự động theo có/không có tài xế |

`changeStatus` còn chặn:
- Hủy trạng thái nếu `countTickets(id) > 0` (khác với endpoint `cancel` chuyên dụng có refund).
- Bắt đầu chạy nếu xe đang `BAO_DUONG`.
- Cập nhật thông tin chuyến chỉ khi `SAP_CHAY`; nếu đã có vé/ghế giữ, chỉ được đổi xe cùng `ma_loai_xe`, không được đổi tuyến/tài xế/giờ.
- Xóa chỉ khi không phải `DANG_CHAY`/`HOAN_THANH` và không có vé.

### 3.6. Vòng đời Phương tiện / Đội xe (`xe`)

| Trạng thái lưu DB | Trạng thái hiển thị | Điều kiện |
|---|---|---|
| `HOAT_DONG` | `HOAT_DONG` | Không có chuyến `DANG_CHAY` |
| `HOAT_DONG` | `DANG_CHAY` | Có ít nhất một chuyến `DANG_CHAY`; API suy diễn, không ghi DB |
| `BAO_DUONG` | `BAO_DUONG` | Không được có chuyến `DANG_CHAY` hoặc `SAP_CHAY` khi chuyển sang bảo dưỡng |
| Bất kỳ | — | Không cho bắt đầu chuyến nếu xe `BAO_DUONG` |
| Bất kỳ | — | Không cho xóa xe nếu đã có chuyến |

API chỉ nhận trạng thái kỹ thuật `HOAT_DONG`/`BAO_DUONG`; `DANG_CHAY` là trạng thái dẫn xuất. `so_chuyen_sap_chay` là số chuyến `SAP_CHAY` của xe.

### 3.7. Vòng đời Thanh toán (`thanh_toan`)

| Từ | Sang | Điều kiện |
|---|---|---|
| ∅ | `CHO_XU_LY` | Tạo giao dịch chờ thanh toán (VNPAY hoặc đơn chờ thu) |
| ∅ | `THANH_CONG` | Nhân viên bán vé thu tiền mặt ngay khi tạo đơn |
| `CHO_XU_LY` | `THANH_CONG` | Xác nhận tiền mặt hoặc VNPAY thành công |
| `CHO_XU_LY` | `THAT_BAI` | VNPAY trả mã lỗi hoặc đơn bị hủy/hết hạn |
| `THANH_CONG` | — | Không có luồng đảo trạng thái |
| `THAT_BAI` | — | Không tự chuyển lại; muốn thanh toán lại phải tạo giao dịch mới theo luồng nghiệp vụ |

### 3.8. Vòng đời Giữ chỗ tạm thời (`giu_cho_tam_thoi` + Redis)

Không có cột trạng thái. Vòng đời là:

1. **Chưa giữ** → **Đang giữ**: Redis Lua `SET PX` thành công cho toàn bộ ghế; ghi mirror DB bằng `INSERT ... ON DUPLICATE KEY UPDATE`.
2. **Đang giữ** → **Gia hạn**: tối đa 1 lần; TTL mới = TTL còn lại + `SEAT_LOCK_TTL_SECONDS`.
3. **Đang giữ** → **Đã đặt**: booking xác thực quyền giữ, tạo vé trong transaction, sau commit giải phóng Redis + mirror.
4. **Đang giữ** → **Đã nhả**: client gọi `seat:release` hoặc service release; xóa Redis + mirror.
5. **Đang giữ** → **Hết hạn**: Redis TTL về 0; job sweeper xóa mirror quá hạn, giải phóng lock và phát `seat:released` lý do `EXPIRED`.
6. **Đang giữ** → **Hết hạn do đơn quá hạn**: job order expiry hủy đơn, vé `DA_HUY`, nhả ghế, phát `BOOKING_EXPIRED`.

### 3.9. Ca làm việc và bảng lương

**Ca làm việc**

- Trạng thái: `DA_CHAM_CONG` ↔ `VANG` qua API `PATCH /payroll/shifts/:id/attendance`.
- Chỉ ca `DA_CHAM_CONG` được cộng `so_ca` và `so_gio` khi tính lương; ca `VANG` bị loại.
- `loai_ca` cố định `SANG`, `CHIEU`, `TOI`; unique theo người/ngày/ca.

**Bảng lương**

| Từ | Sang | Điều kiện |
|---|---|---|
| ∅ / `CHUA_CHI` | `CHUA_CHI` | Sinh/cập nhật bảng lương tháng nếu chưa chi |
| `CHUA_CHI` | `DA_CHI` | `PATCH /payroll/salaries/:id/pay` |
| `DA_CHI` | — | Không thể điều chỉnh; generator bỏ qua (`skipped_locked`) |
| `DA_CHI` | `DA_CHI` | Gọi mark-paid lần nữa trả nguyên bản ghi, không đổi |

### 3.10. Tài khoản người dùng và vai trò

| Từ | Sang | Điều kiện |
|---|---|---|
| ∅ | `HOAT_DONG` | Tạo tài khoản, mặc định |
| `HOAT_DONG` | `KHOA` | Admin/quản lý đổi trạng thái; không được tự khóa chính mình |
| `KHOA` | `HOAT_DONG` | Mở khóa |
| `HOAT_DONG`/`KHOA` | — | Xóa chỉ khi không có tham chiếu chuyến/đơn/vé |

Vai trò là danh mục cố định 6 giá trị; không có API chuyển đổi vai trò động ngoài cập nhật tài khoản. Khi tài khoản bị khóa, login và refresh đều bị từ chối; refresh token bị thu hồi khi phát hiện tài khoản không hoạt động.

---

## 4. REST API, SOCKET.IO, REDIS VÀ BACKGROUND JOBS

### 4.1. Quy ước chung

- Base URL mặc định: `/api/v1` (`API_PREFIX`).
- Health check nằm ngoài prefix: `/livez`, `/healthz`.
- Response thành công dạng `{ success: true, data: ..., meta?: ... }`; lỗi có `success: false`, `code`, `message`, `details?`, `trace_id`.
- Các role viết tắt trong mục 4:
  - `ADM` = `QUAN_TRI_VIEN`
  - `QL` = `QUAN_LY_CHI_NHANH`
  - `NV` = `NHAN_VIEN_PHONG_VE`
  - `DH` = `DIEU_HANH`
  - `TX` = `TAI_XE`
  - `KH` = `KHACH_HANG`
- “Auth” nghĩa là có Bearer access token hợp lệ, không phân biệt vai trò ở route; service kiểm tra tiếp.
- “Public” nghĩa là không cần Bearer token; vẫn chịu global rate limit và validation.

### 4.2. Nhóm Auth

| Method | Path | RBAC | Phạm vi chi nhánh | Mô tả |
|---|---|---|---|---|
| POST | `/auth/register` | Public | Không | Đăng ký khách hàng; tự gán role `KHACH_HANG` |
| POST | `/auth/login` | Public | Không | Đăng nhập bằng SĐT/mật khẩu; trả access token, refresh cookie/body tùy client |
| POST | `/auth/forgot-password` | Public | Không | Gửi OTP qua email; không tiết lộ email có tồn tại hay không |
| POST | `/auth/reset-password` | Public | Không | Đặt lại mật khẩu bằng email + OTP |
| POST | `/auth/refresh` | Public | Không | Xoay refresh token, cấp access token mới |
| POST | `/auth/logout` | Public (refresh token tùy chọn) | Không | Thu hồi refresh token hiện tại |
| GET | `/auth/me` | Auth | Không | Hồ sơ người dùng hiện tại |
| PATCH | `/auth/me` | Auth | Không | Cập nhật họ tên/SĐT/email |
| POST | `/auth/change-password` | Auth | Không | Đổi mật khẩu; thu hồi toàn bộ refresh token |
| POST | `/auth/logout-all` | Auth | Không | Thu hồi toàn bộ refresh token của người dùng |

### 4.3. Nhóm danh mục: loại xe, xe, tuyến, chi nhánh

| Method | Path | RBAC | Phạm vi chi nhánh | Mô tả |
|---|---|---|---|---|
| GET | `/vehicle-types` | Public | Không | Danh sách loại xe + sơ đồ ghế |
| GET | `/vehicle-types/:id` | Public | Không | Chi tiết loại xe |
| POST | `/vehicle-types` | ADM, DH | Không | Tạo loại xe và sơ đồ ghế |
| PUT | `/vehicle-types/:id` | ADM, DH | Không | Cập nhật loại xe; thay sơ đồ ghế nếu gửi `so_do_ghe` |
| DELETE | `/vehicle-types/:id` | ADM, DH | Không | Xóa loại xe nếu chưa có xe/vé |
| GET | `/vehicles` | ADM, DH, QL | Không | Danh sách đội xe, trạng thái hiển thị và chuyến đang chạy |
| GET | `/vehicles/:id` | ADM, DH, QL | Không | Chi tiết xe |
| POST | `/vehicles` | ADM, DH | Không | Tạo xe |
| PUT | `/vehicles/:id` | ADM, DH | Không | Cập nhật xe; chặn bảo dưỡng nếu còn chuyến |
| DELETE | `/vehicles/:id` | ADM, DH | Không | Xóa xe nếu chưa có chuyến |
| GET | `/routes` | Public | Không | Danh sách tuyến/điểm dừng |
| GET | `/routes/provinces` | Public | Không | Danh sách tỉnh hỗ trợ |
| GET | `/routes/:id` | Public | Không | Chi tiết tuyến |
| POST | `/routes` | ADM, DH | Không | Tạo tuyến |
| PUT | `/routes/:id` | ADM, DH | Không | Cập nhật tuyến và điểm dừng |
| DELETE | `/routes/:id` | ADM, DH | Không | Xóa tuyến nếu không bị ràng buộc |
| GET | `/branches` | Public | Không | Danh sách chi nhánh |
| GET | `/branches/:id` | Public | Không | Chi tiết chi nhánh |
| POST | `/branches` | ADM | Không | Tạo chi nhánh |
| PUT | `/branches/:id` | ADM | Không | Cập nhật chi nhánh |
| DELETE | `/branches/:id` | ADM | Không | Xóa chi nhánh nếu không bị ràng buộc |

### 4.4. Nhóm Chuyến xe

| Method | Path | RBAC | Phạm vi chi nhánh | Mô tả |
|---|---|---|---|---|
| GET | `/trips` | Public | Không | Tìm chuyến công khai, mặc định 30 ngày tới, chỉ chuyến `SAP_CHAY` |
| GET | `/trips/export-excel` | ADM, DH, QL | QL bị giới hạn theo chi nhánh tài xế | Xuất Excel danh sách chuyến |
| POST | `/trips/:id/cancel` | ADM, DH, QL | QL bị giới hạn theo chi nhánh tài xế | Hủy chuyến, hoàn tiền/giải phóng ghế |
| GET | `/trips/:id/seat-map` | Public | Không | Sơ đồ ghế công khai; chuyến `HUY` trả 404 |
| GET | `/trips/:id` | Public | Không | Chi tiết chuyến công khai; chuyến `HUY` trả 404 |
| GET | `/driver/trips` | TX | Chỉ chuyến của chính tài xế | Danh sách chuyến được phân công, ưu tiên đang chạy/sắp chạy |
| GET | `/admin/trips/for-sale` | ADM, QL, NV | QL/NV chỉ tỉnh xuất phát của chi nhánh | Danh sách chuyến bán vé tại quầy |
| GET | `/admin/trips/for-sale/:id` | ADM, QL, NV | QL/NV chỉ tỉnh xuất phát | Chi tiết chuyến bán vé |
| GET | `/admin/trips/for-sale/:id/seat-map` | ADM, QL, NV | QL/NV chỉ tỉnh xuất phát | Sơ đồ ghế bán vé |
| GET | `/admin/trips` | ADM, DH, QL | QL theo chi nhánh tài xế | Danh sách quản trị |
| GET | `/admin/trips/:id` | ADM, DH, QL | QL theo chi nhánh tài xế | Chi tiết quản trị |
| POST | `/admin/trips` | ADM, DH, QL | QL theo chi nhánh tài xế | Tạo chuyến `SAP_CHAY` |
| PUT | `/admin/trips/:id` | ADM, DH, QL | QL theo chi nhánh tài xế | Cập nhật chuyến `SAP_CHAY` |
| PATCH | `/admin/trips/:id/status` | ADM, DH, QL | QL theo chi nhánh tài xế | Chuyển trạng thái chuyến theo state machine |
| DELETE | `/admin/trips/:id` | ADM, DH, QL | QL theo chi nhánh tài xế | Xóa chuyến nếu chưa chạy/hoàn thành và chưa có vé |

### 4.5. Nhóm Đặt vé, thanh toán, vé

| Method | Path | RBAC | Phạm vi chi nhánh | Mô tả |
|---|---|---|---|---|
| POST | `/bookings/quote` | Public | Không | Báo giá ghế, trạng thái `TRONG`/`DANG_GIU`/`DA_DAT` |
| POST | `/bookings` | Auth; khách hoặc role bán vé | Staff QL/NV bị giới hạn tỉnh xuất phát; DH bị service chặn bán | Tạo đơn, vé, payment; trả payment URL nếu VNPAY |
| GET | `/bookings` | ADM, DH, QL, NV | QL/NV bị ép chi nhánh + tỉnh xuất phát | Danh sách/tra cứu đơn |
| GET | `/bookings/by-code/:code` | ADM, DH, QL, NV | Như trên | Tra cứu theo mã đơn |
| GET | `/bookings/:id` | Auth | KH chỉ đơn mình; staff theo tỉnh/chi nhánh | Chi tiết đơn |
| POST | `/bookings/:id/cancel` | Auth | KH chỉ đơn mình; staff theo tỉnh/chi nhánh | Hủy đơn `CHO_THANH_TOAN`, nhả ghế |
| POST | `/bookings/:id/refund` | Auth | KH chỉ đơn mình; staff theo tỉnh/chi nhánh | Hoàn tiền toàn bộ/một phần |
| POST | `/bookings/:id/confirm-cash` | Auth; role bán vé | Staff theo tỉnh/chi nhánh | Xác nhận thanh toán tiền mặt |
| GET | `/payments/vnpay/return` | Public | Không | Xử lý Return; trả HTML hoặc JSON tùy `Accept` |
| GET | `/payments/vnpay/ipn` | Public + IPN rate limit | Không | Xử lý IPN; luôn HTTP 200 với `RspCode` |
| POST | `/payments/vnpay/create-url` | Auth | KH đơn mình; staff theo tỉnh/chi nhánh | Tạo URL thanh toán VNPAY |
| GET | `/tickets/my` | Auth | Chỉ vé của chính người dùng | Danh sách vé của khách hiện tại |
| GET | `/tickets/trips/:tripId/passengers` | ADM, DH, QL, TX | TX chỉ chuyến mình; QL kiểm tra chi nhánh tài xế nếu tài xế có chi nhánh | Danh sách hành khách và số đã lên xe |
| POST | `/tickets/check-in` | TX | TX chỉ chuyến mình phụ trách | Soát QR (`ma_qr`) hoặc mã vé (`ma_ve`) |
| GET | `/tickets/:id/qr` | Auth | Theo quyền xem vé | QR data URL; `?format=png` trả file PNG |
| GET | `/tickets/:id` | Auth | KH vé mình; TX chuyến mình; QL/NV đúng chi nhánh bán | Chi tiết vé |

### 4.6. Nhóm Người dùng

| Method | Path | RBAC | Phạm vi chi nhánh | Mô tả |
|---|---|---|---|---|
| GET | `/users/roles` | ADM, DH, QL | Không lọc chi nhánh | Danh mục vai trò |
| GET | `/users` | ADM, DH, QL | QL chỉ chi nhánh mình | Danh sách tài khoản |
| GET | `/users/:id` | ADM, DH, QL | QL chỉ chi nhánh mình | Chi tiết tài khoản |
| POST | `/users` | ADM, QL | QL chỉ tạo trong chi nhánh mình, không tạo ADM/QL | Tạo tài khoản |
| PUT | `/users/:id` | ADM, QL | QL chỉ chi nhánh mình, không gán ADM/QL | Cập nhật tài khoản |
| PATCH | `/users/:id/status` | ADM, QL | QL chỉ chi nhánh mình | Khóa/mở khóa; chặn tự khóa mình |
| POST | `/users/:id/reset-password` | ADM, QL | QL chỉ chi nhánh mình | Đặt lại mật khẩu |
| DELETE | `/users/:id` | ADM | Toàn hệ thống | Xóa nếu chưa phát sinh dữ liệu |

### 4.7. Nhóm Thống kê, báo cáo, lương

| Method | Path | RBAC | Phạm vi chi nhánh | Mô tả |
|---|---|---|---|---|
| GET | `/statistics/revenue` | ADM, DH, QL, NV | QL/NV bị ép chi nhánh | Doanh thu theo thời gian |
| GET | `/statistics/revenue/by-route` | ADM, DH, QL, NV | QL/NV bị ép chi nhánh | Doanh thu theo tuyến |
| GET | `/statistics/revenue/by-branch` | ADM, DH, QL, NV | QL/NV bị ép chi nhánh | Doanh thu theo chi nhánh bán |
| GET | `/statistics/finance` | ADM, DH, QL, NV | QL/NV bị ép chi nhánh | Doanh thu, quỹ lương, chi phí, thuế, lãi-lỗ |
| GET | `/reports/export-excel` | ADM, DH, QL, NV | QL/NV bị ép chi nhánh | Xuất Excel báo cáo doanh thu/tài chính |
| GET | `/payroll/shifts` | ADM, QL, DH | QL bị ép chi nhánh | Danh sách ca làm |
| POST | `/payroll/shifts` | ADM, QL, DH | QL chỉ nhân sự chi nhánh mình | Tạo ca |
| PATCH | `/payroll/shifts/:id/attendance` | ADM, QL, DH | QL chỉ nhân sự chi nhánh mình | Chấm công/vắng |
| GET | `/payroll/configs` | ADM, QL, DH | QL bị ép chi nhánh | Danh sách cấu hình lương |
| POST | `/payroll/configs` | ADM, QL, DH | QL chỉ cấu hình nhân sự cụ thể trong chi nhánh | Tạo cấu hình lương |
| GET | `/payroll/salaries` | ADM, QL, DH | QL bị ép chi nhánh | Danh sách bảng lương |
| PATCH | `/payroll/salaries/:id/adjustment` | ADM, QL, DH | QL chỉ chi nhánh mình | Điều chỉnh phụ cấp/khấu trừ khi chưa chi |
| PATCH | `/payroll/salaries/:id/pay` | ADM, QL, DH | QL chỉ chi nhánh mình | Đánh dấu đã chi |
| GET | `/payroll/export-excel` | ADM, QL, DH | QL bị ép chi nhánh | Xuất Excel bảng lương |
| POST | `/payroll/salaries/generate` | ADM, QL, DH | QL bị ép chi nhánh | Sinh/cập nhật bảng lương tháng |

### 4.8. Endpoint gốc và health

| Method | Path | RBAC | Mô tả |
|---|---|---|---|
| GET | `/api/v1` | Public | Thông tin API `{name, version, status}` |
| GET | `/livez` | Public | Liveness, không kiểm tra dependency |
| GET | `/healthz` | Public | Readiness, ping MySQL + Redis, trả 503 nếu một dependency down |

### 4.9. Socket.IO

Server dùng path `/socket.io`, CORS theo `SOCKET_CORS_ORIGINS`, Redis adapter khi không phải test. Client có thể gửi access token qua `handshake.auth.token` hoặc header `Authorization: Bearer ...`; không có token vẫn được kết nối với tư cách khách.

#### Phòng (room)

- Tên phòng: `trip:<ma_chuyen>`.
- `trip:join` kiểm tra quyền xem sơ đồ ghế bán vé theo scope của user, sau đó `socket.join`.
- Event phát cho cả phòng, không phát riêng socket.

#### Client → Server

| Event | Payload | Ack | Mô tả |
|---|---|---|---|
| `trip:join` | `{ ma_chuyen }` | `{ success, data: { so_do_ghe } }` | Join phòng, trả sơ đồ ghế hiện tại |
| `trip:leave` | `{ ma_chuyen }` | `{ success }` | Rời phòng |
| `seat:hold` | `{ ma_chuyen, danh_sach_ghe, owner_ref }` | `{ success, data: HeldSeatResult }` | Giữ ghế; giới hạn rate limit theo socket, tối đa 5 ghế |
| `seat:extend` | `{ ma_chuyen, owner_ref }` | `{ success, data: HeldSeatResult }` | Gia hạn một lần |
| `seat:release` | `{ ma_chuyen, owner_ref, danh_sach_ghe? }` | `{ success, data: { danh_sach_ghe } }` | Nhả ghế |

Ack lỗi có dạng `{ success:false, code, message, details? }`; client đặt timeout 8 giây.

#### Server → Client

| Event | Payload chính | Khi phát |
|---|---|---|
| `seat:held` | `ma_chuyen`, `danh_sach_ghe`, `expires_at`, `ttl_seconds`, `extend_count`, `extensions_remaining`, `can_extend` | Sau hold/extend thành công |
| `seat:released` | `ma_chuyen`, `danh_sach_ghe`, `reason` (`RELEASED`, `EXPIRED`, `BOOKING_EXPIRED`, `CANCELLED`, `REFUND`), có thể có `owner_ref` | Release, sweep, hủy đơn, hủy chuyến, hoàn tiền |
| `seat:booked` | `ma_chuyen`, `danh_sach_ghe`, `ma_don_ve`, `trang_thai_don` | Tạo đơn/thanh toán thành công/xác nhận tiền mặt |

**Lưu ý kiểm toán:** mobile khai báo lắng nghe `trip:update` trong type, nhưng backend hiện **không phát** event này. Không có event Socket.IO cho cập nhật trạng thái chuyến.

### 4.10. Khóa Redis, định dạng và TTL

Tiền tố mặc định: `mikey:` (`REDIS_KEY_PREFIX`).

| Khóa | Định dạng | Giá trị | TTL/ghi chú |
|---|---|---|---|
| Seat lock | `mikey:seatlock:<ma_chuyen>:<ky_hieu_ghe>` | `owner_ref` | TTL `SEAT_LOCK_TTL_SECONDS` (mặc định 300s); gia hạn thêm TTL; verify booking gia hạn ngắn 30s |
| Hold session | `mikey:hold:session:<owner_ref>` | Set các member `<ma_chuyen>:<ky_hieu_ghe>` | TTL 300s hoặc TTL sau gia hạn |
| Hold metadata | `mikey:hold:meta:<owner_ref>` | JSON owner/user/socket/trip/seats/expires | TTL 300s; ghi khi hold, không thấy đọc lại trong service |
| Extension counter | `mikey:hold:extend:<owner_ref>:<ma_chuyen>` | Số lần gia hạn | TTL 600s khi tăng; tối đa 1 |
| Order sequence | `mikey:order:seq:<YYMMDD>` | Số thứ tự | TTL 2 ngày (`172800s`) |
| Booking idempotency | `mikey:idem:booking:<owner_ref>:<key>` | `ma_don_ve` | TTL `BOOKING_IDEMPOTENCY_TTL_SECONDS` (mặc định 86400s) |
| Refresh session | `mikey:auth:rt:<userId>:<jti>` | Hash refresh token | TTL refresh token (mặc định 7 ngày) |
| User refresh set | `mikey:auth:rt:user:<userId>` | Set jti | TTL refresh token |
| Login failures | `mikey:auth:fail:<phone>` | Số lần sai | TTL `LOGIN_LOCK_MINUTES` (mặc định 15 phút) |
| Job lock | `mikey:job:lock:<jobName>` | `"1"` | `SET NX PX`; order 2×interval, seat 2×interval, trip 2×60s |
| Seat layout cache | `mikey:cache:seatlayout:<ma_loai_xe>` | — | Key helper có khai báo nhưng hiện không thấy service sử dụng |

Ghi chú: `REDIS_URL` (`rediss://`) được ưu tiên; nếu không có mới dùng `REDIS_HOST/PORT/PASSWORD/DB`. TLS dùng `rejectUnauthorized: false`; retry bị chặn bởi `REDIS_MAX_RETRIES`.

### 4.11. Background jobs và chống chạy trùng

| Job | Chu kỳ danh nghĩa | Việc làm | Job lock |
|---|---:|---|---|
| `OrderExpiryJob` | `BOOKING_EXPIRY_INTERVAL_SECONDS` = 30s | Quét tối đa 50 đơn `CHO_THANH_TOAN` quá `PAYMENT_TIMEOUT_MINUTES` (15 phút); hủy đơn, vé `DA_HUY`, payment chờ `THAT_BAI`, nhả ghế | `booking-expiry`, TTL 60s; release sau khi chạy |
| `SeatLockSweeperJob` | `SEAT_LOCK_SWEEP_INTERVAL_SECONDS` = 10s | Tìm mirror hết hạn, release Redis theo owner, xóa mirror, phát `seat:released` lý do `EXPIRED` | `seat-lock-sweep`, TTL 20s; không release thủ công, chờ TTL |
| `TripExpiryJob` | 60s | Tự hủy chuyến `SAP_CHAY` đã qua giờ xuất bến hơn 30 phút, tối đa 50 chuyến | `trip-expiry`, TTL 120s; không release thủ công, chờ TTL |

Cơ chế chống trùng:
- Trong một process: cờ `running` chặn lần chạy chồng.
- Giữa nhiều instance: Redis `SET key 1 PX ttl NX`.
- Nếu Redis lỗi, `tryAcquire` log cảnh báo và **trả `true`** để job vẫn chạy degraded; khi đó không đảm bảo chống trùng giữa các instance.
- Do seat/trip job không release lock, nhịp chạy thực tế có thể bị giới hạn bởi TTL (seat khoảng 20s/lần, trip khoảng 120s/lần) dù interval danh nghĩa nhỏ hơn.

---

## 5. QUY TẮC NGHIỆP VỤ CỐT LÕI VÀ LUỒNG XỬ LÝ

### 5.1. Xác thực, phiên đăng nhập và phân quyền

#### Cơ chế xác thực

- Đăng nhập bằng số điện thoại + mật khẩu BCrypt (salt rounds mặc định 10).
- Access token JWT HS256, TTL mặc định 15 phút; payload có `sub`, `ten_vai_tro`, `ma_chi_nhanh`, `tinh_thanh_chi_nhanh`, `ho_va_ten`.
- Refresh token JWT HS256, TTL mặc định 7 ngày; lưu **hash** tại Redis theo `userId/jti`, xoay mỗi lần refresh.
- Refresh token được trả qua cookie `HttpOnly` (path mặc định `/api/v1/auth`) cho web; mobile có thể nhận trong body khi gửi header `X-Client-Type: mobile`.
- Tái sử dụng refresh token cũ (`REUSED`) sẽ thu hồi toàn bộ phiên của user.
- Khóa đăng nhập: sai quá `LOGIN_MAX_FAILED_ATTEMPTS` (mặc định 5) trong `LOGIN_LOCK_MINUTES` (mặc định 15 phút).
- OTP reset mật khẩu: 6 chữ số, hash HMAC-SHA256, TTL 15 phút, tối đa 5 lần nhập, cooldown gửi lại 60 giây; đổi mật khẩu/reset thành công thu hồi toàn bộ refresh token.
- Khi tài khoản `KHOA`, login/refresh/profile đều bị chặn; không cho tự khóa hoặc tự xóa tài khoản đang đăng nhập.

#### Ma trận RBAC theo module

Ký hiệu: `✓` được phép; `S` được phép nhưng bị giới hạn chi nhánh; `—` không được phép; `*` route chỉ yêu cầu đăng nhập, service kiểm tra tiếp.

| Module/chức năng | Guest | KH | TX | NV | QL | DH | ADM |
|---|---:|---:|---:|---:|---:|---:|---:|
| Tìm chuyến, báo giá, xem tuyến/loại xe/chi nhánh | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Đăng ký/đăng nhập/quên mật khẩu | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Hồ sơ cá nhân/đổi mật khẩu | — | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Tạo đơn đặt vé | — | ✓ | * | ✓ | ✓ | — | ✓ |
| Xem/hủy/hoàn đơn của mình | — | ✓ | — | — | — | — | — |
| Tra cứu/duyệt đơn toàn hệ thống | — | — | — | S | S | ✓ | ✓ |
| Bán vé quầy, xác nhận tiền mặt | — | — | — | ✓ | ✓ | — | ✓ |
| Hoàn tiền đơn | — | ✓ (đơn mình) | — | S | S | ✓ | ✓ |
| Quản lý chuyến | — | — | — | — | S | ✓ | ✓ |
| Danh sách chuyến tài xế | — | — | ✓ | — | — | — | — |
| Soát vé QR | — | — | ✓ | — | — | — | — |
| Xem hành khách chuyến | — | — | ✓ (chuyến mình) | — | S | ✓ | ✓ |
| Đội xe/loại xe/tuyến đường — đọc | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Đội xe/loại xe/tuyến đường — ghi | — | — | — | — | — | ✓ | ✓ |
| Chi nhánh — ghi | — | — | — | — | — | — | ✓ |
| Tài khoản — đọc | — | — | — | — | S | ✓ | ✓ |
| Tài khoản — ghi/xóa | — | — | — | — | S (không ADM/QL, không xóa) | — | ✓ |
| Ca làm/bảng lương | — | — | — | — | S | ✓ | ✓ |
| Thống kê/báo cáo | — | — | — | S | S | ✓ | ✓ |
| Dashboard frontend | — | — | — | — | ✓ | ✓ | ✓ |

Ghi chú quan trọng:
- Frontend cho `QL` mở trang Loại xe/Đội xe/Tuyến đường/Chuyến xe, nhưng backend chỉ cho `ADM`/`DH` ghi loại xe, xe, tuyến; `QL` chỉ đọc và quản lý chuyến theo chi nhánh tài xế.
- `DH` không bán vé quầy: service `BookingService.create` chặn staff không thuộc nhóm bán vé; `confirmCash` cũng chặn.
- `POST /bookings` chỉ yêu cầu Auth; service xử lý mọi role không phải staff như khách hàng. Trên thực tế UI chỉ dùng cho KH và nhân viên bán vé.
- `POST /bookings/:id/refund` không có RoleGuard; quyền thực tế do `ensureOrderAccess` + state/route/ticket checks quyết định.

### 5.2. Phạm vi chi nhánh (branch scope)

- **Toàn hệ thống:** `QUAN_TRI_VIEN`, `DIEU_HANH`.
- **Theo chi nhánh:** `QUAN_LY_CHI_NHANH`, `NHAN_VIEN_PHONG_VE`.
- `KHACH_HANG`, `TAI_XE` không dùng branch scope quản trị; dữ liệu bị giới hạn theo sở hữu/chuyến.

Quy tắc cụ thể:

1. **Đơn đặt vé**
   - QL/NV bị ép `ma_chi_nhanh = chi nhánh của mình`.
   - Phải cùng tỉnh xuất phát `tuyen_duong.tinh_di` với `chi_nhanh.tinh_thanh`.
   - Nếu đơn có `ma_chi_nhanh_ban` thì phải đúng chi nhánh; nếu NULL (đơn online) được xem nếu cùng tỉnh.
   - Danh sách QL/NV được phép thấy thêm đơn chưa gán chi nhánh (`include_unassigned_branch = true`).
2. **Thanh toán/VNPAY**
   - Cùng logic quyền với đơn: khách sở hữu, hoặc staff cùng tỉnh/chi nhánh.
3. **Chuyến quản trị**
   - QL bị giới hạn theo `nguoi_dung.ma_chi_nhanh` của tài xế được phân công (`chuyen_xe.ma_tai_xe`), không theo tỉnh tuyến.
4. **Chuyến bán vé tại quầy**
   - QL/NV bị ép `tinh_di = tinh_thanh` của chi nhánh; không được xem/bán chuyến xuất phát tỉnh khác.
5. **Vé**
   - QL/NV xem vé nếu `chi_tiet_ve` thuộc đơn có `ma_chi_nhanh_ban` đúng chi nhánh; vé online `ma_chi_nhanh_ban = NULL` bị từ chối ở `getById`.
   - Danh sách hành khách: TX chỉ chuyến mình; QL kiểm tra chi nhánh tài xế nếu tài xế có chi nhánh.
6. **Người dùng**
   - QL chỉ xem/tạo/sửa user trong chi nhánh mình; không được gán vai trò `QUAN_TRI_VIEN` hoặc `QUAN_LY_CHI_NHANH`.
7. **Thống kê/báo cáo/lương**
   - QL/NV bị ép `ma_chi_nhanh`; nếu truyền chi nhánh khác trả 403.

JWT chứa sẵn `ma_chi_nhanh` và `tinh_thanh_chi_nhanh`, nên scope được thiết lập ngay từ token; middleware `attachBranchScope` chuyển thành `req.scope`.

### 5.3. Giữ ghế thời gian thực 2 lớp và xử lý race condition

#### Cấu hình mặc định

| Tham số | Giá trị mặc định |
|---|---:|
| TTL giữ ghế | 300 giây |
| Số lần gia hạn | 1 |
| Thời gian gia hạn | TTL còn lại + 300 giây |
| Số ghế tối đa/lần | 5 |
| Chặn đặt vé sát giờ | 30 phút trước xuất bến |
| Verify trước khi tạo booking | 30 giây |
| Chu kỳ quét mirror | 10 giây |
| Hạn thanh toán đơn | 15 phút |

#### Lớp 1 — Redis (authoritative, atomic)

- Mỗi ghế là một key `mikey:seatlock:<trip>:<seat>`.
- Lua script `ACQUIRE_SCRIPT` kiểm tra **toàn bộ** key trước; nếu có key thuộc owner khác thì trả conflict; nếu tất cả trống/cùng owner thì `SET PX` toàn bộ. Đây là thao tác all-or-nothing, tránh giữ nửa chừng.
- Lua script release/extend/verify cũng kiểm tra owner trước khi `DEL`/`PEXPIRE`.
- Gia hạn dùng Lua `TRY_INCREMENT_EXTENSION_SCRIPT` để tăng counter nguyên tử và chặn quá 1 lần.
- Nếu Redis lỗi khi hold: trả `503 SEAT_LOCK_UNAVAILABLE`, không tự tạo lock DB thay thế.

#### Lớp 2 — DB mirror + transaction

- `giu_cho_tam_thoi` là mirror bền vững để khôi phục Redis sau restart và để sơ đồ ghế vẫn thấy trạng thái đang giữ.
- Khi booking:
  1. `verifyForBooking` kiểm tra owner và gia hạn lock 30 giây.
  2. `withTransaction` mở transaction.
  3. `findTripForBooking(..., lock = true)` dùng `SELECT ... FOR UPDATE` trên chuyến.
  4. Đọc lại ghế đã bán trong transaction.
  5. Chèn `don_dat_ve`, nhiều `chi_tiet_ve`, `thanh_toan`.
  6. Unique `uk_chuyen_ghe_hieu_luc` là chốt chặn cuối; lỗi `ER_DUP_ENTRY` được map thành `409 BOOKING_SEAT_CONFLICT`.
  7. Sau commit mới release Redis + mirror.
- Các thao tác hủy/hoàn/IPN dùng `SELECT ... FOR UPDATE` trên đơn (`lockOrder`/`lockOrderByIdentifier`) để tuần tự hóa cập nhật trạng thái.

#### Tự động nhả ghế

- `SeatLockSweeperJob` mỗi 10 giây tìm `giu_cho_tam_thoi` hết hạn, release Redis theo owner, xóa mirror, phát `seat:released` với `reason: EXPIRED`.
- `OrderExpiryJob` mỗi 30 giây hủy đơn chờ quá 15 phút: vé `DA_HUY`, payment `CHO_XU_LY` → `THAT_BAI`, đơn `DA_HUY`, phát `seat:released` với `reason: BOOKING_EXPIRED`.
- Khi hủy đơn thủ công: `reason: CANCELLED`.
- Khi hoàn tiền: `reason: REFUND`.

#### Kết quả trả về khi giữ ghế

`HeldSeatResult` gồm `ma_chuyen`, `danh_sach_ghe`, `owner_ref`, `expires_at`, `ttl_seconds`, `extend_count`, `extensions_remaining`, `can_extend`.

### 5.4. Luồng đặt vé, thanh toán VNPAY và tiền mặt

#### Tạo booking

1. Chuẩn hóa `owner_ref` (8–50 ký tự), ghế (uppercase, unique, tối đa 5), `ma_chuyen`.
2. Kiểm tra chuyến `SAP_CHAY` và còn ít nhất 30 phút trước giờ chạy.
3. Nếu có `Idempotency-Key`, tra Redis; nếu đã có đơn thì trả lại đơn cũ nếu cùng chuyến + cùng tập ghế; khác thì 409.
4. Xác thực quyền giữ ghế trong Redis.
5. Mở transaction, khóa chuyến, kiểm tra lại ghế đã bán.
6. Tính giá từng ghế: VIP = giá cơ bản × 1.2, làm tròn nghìn; ghế thường = giá cơ bản.
7. Sinh mã đơn `MIKEY<YYMMDD><sequence 6 số>` từ Redis.
8. Tạo order + tickets + payment.
   - Staff bán vé chọn `TIEN_MAT`: order `DA_THANH_TOAN`, payment `THANH_CONG` ngay.
   - Còn lại: order `CHO_THANH_TOAN`, payment `CHO_XU_LY`.
9. Release lock ghế, ghi idempotency, phát `seat:booked` nếu đã thanh toán.

#### VNPAY Sandbox

- Chỉ tạo URL cho đơn `CHO_THANH_TOAN`, payment `VNPAY` chưa thành công.
- Hạn link = `min(thời điểm tạo đơn + 15 phút, hiện tại + 12 phút)`.
- Tham số: `vnp_Version`, `vnp_Command=pay`, `vnp_TmnCode`, `vnp_Locale`, `vnp_CurrCode`, `vnp_TxnRef = ma_dinh_danh_don`, `vnp_OrderInfo`, `vnp_Amount = tong_tien × 100`, `vnp_ReturnUrl`, `vnp_IpAddr`, `vnp_CreateDate`, `vnp_ExpireDate`.
- Chữ ký: HMAC-SHA512 trên chuỗi tham số đã sắp xếp alphabet, bỏ `vnp_SecureHash`/`vnp_SecureHashType`, encode giá trị.
- Xác thực: kiểm tra định dạng 128 hex, tính lại HMAC và so sánh bằng `timingSafeEqual`.
- Return: trả HTML nếu `Accept` ưu tiên HTML, ngược lại JSON.
- IPN: luôn HTTP 200, body `{ RspCode, Message }`.
- Mã xử lý: `00` thành công/đã ghi nhận; `01` không tìm thấy đơn; `02` đã xác nhận; `04` sai số tiền; `97` sai chữ ký; `99` lỗi hệ thống.
- Nếu đơn đã `DA_HUY` mà VNPAY vẫn báo trả tiền: ghi log `vnpay_paid_after_cancel`, trả `00` nhưng **không mở lại đơn**.
- Unique `ma_giao_dich_vnpay` chống ghi trùng giao dịch.

#### Tiền mặt tại quầy

- Nhân viên thuộc nhóm bán vé gọi `confirm-cash`.
- Chỉ chấp nhận đơn `CHO_THANH_TOAN` và có payment `TIEN_MAT` đang `CHO_XU_LY`.
- Cập nhật payment `THANH_CONG`, order `DA_THANH_TOAN`; phát `seat:booked`.

### 5.5. Hủy vé, hoàn tiền toàn bộ/một phần và đồng bộ trạng thái

#### Hủy đơn chưa thanh toán

- Chỉ đơn `CHO_THANH_TOAN`.
- Trong transaction khóa đơn, kiểm tra quyền.
- Vé chuyển `DA_HUY`; payment chờ chuyển `THAT_BAI`; đơn `DA_HUY`.
- Phát `seat:released` lý do `CANCELLED`.

#### Hoàn tiền qua API

- Chỉ đơn `DA_THANH_TOAN`.
- Chỉ xét các vé `trang_thai_ve = HIEU_LUC`; nếu chọn `danh_sach_ma_ve` thì tất cả phải thuộc đơn và còn hiệu lực.
- Không cho hoàn vé đã `DA_LEN_XE`.
- Khách tự hoàn chỉ khi chuyến còn `SAP_CHAY` và giờ xuất bến > hiện tại; staff không bị điều kiện này.
- Số tiền:
  - Nếu không truyền `so_tien_hoan`: bằng tổng giá các vé được chọn.
  - Nếu truyền: phải > 0 và ≤ tổng giá vé được chọn.
- Repository:
  - Vé chuyển `DA_HUY`.
  - `don_dat_ve.so_tien_hoan += so_tien_hoan`.
  - Ghi lý do/thời gian/người hoàn.
  - Nếu tất cả vé còn hiệu lực đều bị chọn (`huy_don = true`) → đơn `DA_HUY`.
  - Nếu chỉ một phần → đơn giữ `DA_THANH_TOAN`.
- Phát `seat:released` lý do `REFUND`.
- Trạng thái hiển thị:
  - `so_tien_hoan = 0` → trạng thái đơn bình thường.
  - `so_tien_hoan >= tong_tien` hoặc không còn vé hiệu lực → `Đã hoàn tiền`.
  - `0 < so_tien_hoan < tong_tien` và còn vé hiệu lực → `Đã thanh toán` + `Hoàn một phần`.

#### Hủy chuyến

`TripRepository.cancelTrip` xử lý trong transaction:

- Vé chưa hủy của chuyến:
  - Đơn `DA_THANH_TOAN` → vé `DA_HOAN_TIEN`.
  - Đơn `CHO_THANH_TOAN` → vé `DA_HUY`.
- Đơn `DA_THANH_TOAN` của chuyến → `DA_HUY`, `so_tien_hoan = tong_tien`, lý do/thời gian/người hoàn.
- Đơn `CHO_THANH_TOAN` → `DA_HUY`, không hoàn tiền.
- Chuyến → `HUY`, lưu `ly_do_huy`, `thoi_gian_huy`.
- Trả danh sách ghế để service phát `seat:released` lý do `CANCELLED`.

### 5.6. Phát hành và quét QR soát vé

#### Cấu trúc token QR

Token lưu trong `chi_tiet_ve.ma_qr_kiem_tra`:

```text
MIKEY1.<base64url(payload)>.<base64url(HMAC-SHA256(payload, QR_SECRET))>
```

Payload:

```json
{
  "iss": "<QR_ISSUER>",
  "ma_chuyen": 123,
  "ky_hieu_ghe": "A01",
  "nonce": "<UUID>"
}
```

- `nonce` ngẫu nhiên đảm bảo mỗi vé có token khác nhau.
- Verify kiểm tra prefix, đủ 3 phần, chữ ký timing-safe, issuer, kiểu dữ liệu `ma_chuyen`/`ky_hieu_ghe`/`nonce`.
- Ảnh QR được render PNG 320px, error correction M.
- API QR trả `ma_qr_kiem_tra` + `qr_data_url`; mẫu in vé chỉ hiển thị QR/copy, không in chuỗi token thô.

#### Quét vé

- Chỉ `TAI_XE`.
- Đầu vào `ma_qr` hoặc `ma_ve`; có thể dùng `token` như alias của `ma_qr`.
- Transaction khóa dòng vé.
- Nếu có payload QR, phải khớp `ma_chuyen` và `ky_hieu_ghe` với vé tìm được.
- Vé phải:
  - Thuộc tài xế đang đăng nhập.
  - Không bị hủy: order không `DA_HUY`, `trang_thai_ve = HIEU_LUC`, chuyến không `HUY`.
  - Chuyến `SAP_CHAY` hoặc `DANG_CHAY`.
  - Order `DA_THANH_TOAN`.
- Nếu đã `DA_LEN_XE`: trả `already_checked_in = true`, không update lần hai.
- Cửa sổ soát: từ 120 phút trước giờ xuất bến đến khi chuyến còn `SAP_CHAY`/`DANG_CHAY`.
- Update có điều kiện `WHERE trang_thai_soat_ve = 'CHUA_LEN_XE' AND trang_thai_ve = 'HIEU_LUC'`; nếu affected rows = 0 trả `already_checked_in = true`.
- Lưu `thoi_gian_soat_ve`, `tai_xe_soat_ve`.

### 5.7. Đồng bộ Đội xe — Chuyến xe

- API xe trả thêm `trang_thai_hien_thi`, `dang_chay`, `ma_chuyen_dang_chay`, `so_chuyen_sap_chay`.
- `trang_thai_hien_thi = DANG_CHAY` nếu tồn tại chuyến `chuyen_xe.trang_thai = DANG_CHAY`; ngược lại lấy `xe.trang_thai`.
- Lọc danh sách:
  - `DANG_CHAY`: có chuyến đang chạy.
  - `HOAT_DONG`: DB hoạt động và không có chuyến đang chạy.
  - `BAO_DUONG`: DB bảo dưỡng.
- Không cho chuyển xe sang `BAO_DUONG` nếu có chuyến `DANG_CHAY` hoặc bất kỳ chuyến `SAP_CHAY`.
- Không cho bắt đầu chuyến (`DANG_CHAY`) nếu xe `BAO_DUONG`.
- Không cho xóa xe đã có chuyến.
- Khi tạo/sửa chuyến:
  - Tuyến phải tồn tại và đang hoạt động.
  - Xe phải `HOAT_DONG` hoặc `DANG_CHAY`.
  - Tài xế phải role `TAI_XE`, tài khoản `HOAT_DONG`; QL chỉ được gán tài xế chi nhánh mình.
  - Thời lượng chuyến > 0 và ≤ 72 giờ.
  - Chống trùng lịch xe/tài xế với thời gian quay đầu:
    - Cùng điểm đến/điểm đi: nghỉ 60 phút.
    - Chuyến trước kết thúc ngoài HCM, chuyến mới xuất phát HCM: thời lượng chuyến trước + 60 phút.
    - Chuyến trước kết thúc HCM, chuyến mới xuất phát ngoài HCM: thời lượng chuyến mới + 60 phút.
    - Điểm đến/điểm đi khác nhau: thời lượng chuyến trước + thời lượng chuyến mới + 60 phút.
    - Trường hợp còn lại: thời lượng chuyến trước + 60 phút.
  - Nếu chuyến đã có vé hoặc ghế đang giữ: không đổi tuyến/tài xế/giờ; chỉ được đổi xe nếu cùng `ma_loai_xe`.
- Hủy chuyến: chỉ `SAP_CHAY`; hoàn tiền toàn bộ đơn đã thanh toán, hủy vé/đơn chưa thanh toán, nhả ghế.

### 5.8. Ca làm việc, cấu hình lương và tính bảng lương

#### Cấu hình mặc định khi không có `cau_hinh_luong`

| Vai trò | Lương cơ bản | Đơn giá giờ | Phụ cấp/chuyến | Hoa hồng |
|---|---:|---:|---:|---:|
| QUAN_TRI_VIEN | 12.000.000 | 35.000 | 150.000 | 2% |
| QUAN_LY_CHI_NHANH | 9.000.000 | 35.000 | 150.000 | 2% |
| NHAN_VIEN_PHONG_VE | 5.000.000 | 35.000 | 150.000 | 2% |
| DIEU_HANH | 7.000.000 | 35.000 | 150.000 | 2% |
| TAI_XE | 6.000.000 | 35.000 | 150.000 | 2% |

Giảm trừ TNCN mặc định 11.000.000.

#### Chọn cấu hình

- Chỉ lấy cấu hình có `ngay_hieu_luc <= ngày cuối tháng` đang tính.
- Ưu tiên cấu hình theo `ma_nguoi_dung`; nếu không có mới dùng cấu hình theo `ma_vai_tro`.
- Trong danh sách cùng loại, repository sắp xếp `ngay_hieu_luc DESC, ma_cau_hinh DESC`; service lấy bản ghi đầu tiên.
- Cấu hình theo nhân sự thắng cấu hình theo vai trò.
- Không prorate theo ngày hiệu lực: cấu hình có ngày hiệu lực trong tháng vẫn áp dụng cho toàn bộ tháng khi sinh lương.

#### Công thức lương

Với mỗi nhân sự:

```text
shiftPay      = tổng giờ các ca DA_CHAM_CONG × đơn giá giờ
tripAllowance = số chuyến HOAN_THANH × phụ cấp/chuyến   (chỉ TAI_XE)
commission    = doanh thu quầy × tỷ lệ hoa hồng         (chỉ QL/NV/DH)
gross         = lương cơ bản + shiftPay + tripAllowance + commission
taxable       = max(gross - giảm trừ, 0)
tax           = thuế TNCN lũy tiến từng phần
net           = gross - tax
```

Thuế TNCN lũy tiến:

| Phần thu nhập chịu thuế | Thuế suất |
|---|---:|
| 0 – 5 triệu | 5% |
| 5 – 10 triệu | 10% |
| 10 – 18 triệu | 15% |
| 18 – 32 triệu | 20% |
| 32 – 52 triệu | 25% |
| 52 – 80 triệu | 30% |
| Trên 80 triệu | 35% |

- Khi sinh lương: bỏ qua bảng lương đã `DA_CHI`; ghi đè bảng `CHUA_CHI` bằng `ON DUPLICATE KEY UPDATE`; reset các cột điều chỉnh (`phu_cap_them`, `khau_tru`, ghi chú/người/thời gian điều chỉnh).
- Điều chỉnh lương:
  - Chỉ khi `CHUA_CHI`.
  - `gross mới = lương cơ bản + tiền giờ + phụ cấp chuyến + hoa hồng + phụ cấp thêm`.
  - Tính lại thuế trên gross mới.
  - `net = gross - thuế - khấu trừ`; không được âm.
- `markSalaryPaid` idempotent: đã `DA_CHI` thì trả nguyên bản ghi.
- Chỉ nhân sự `HOAT_DONG` thuộc 5 role lương mới được tính; `KHACH_HANG` bị loại.
- QL chỉ thao tác nhân sự/chi nhánh mình; không được tạo cấu hình theo vai trò, chỉ cấu hình nhân sự cụ thể.

### 5.9. Doanh thu, tài chính và lãi-lỗ trên Dashboard

#### Nguồn doanh thu

Query doanh thu lấy các đơn:

```text
trang_thai_don = 'DA_THANH_TOAN'
HOẶC (trang_thai_don = 'DA_HUY' AND so_tien_hoan > 0)
```

Trong khoảng `thoi_gian_tao` và lọc `ma_chi_nhanh_ban` nếu có.

Các chỉ số:

```text
doanh_thu_gop  = SUM(tong_tien)
tien_hoan      = SUM(so_tien_hoan)
doanh_thu_thuan= SUM(tong_tien - so_tien_hoan)
so_don         = COUNT(DISTINCT ma_don_ve)
so_ve          = số vé HIEU_LUC
so_ve_da_soat  = số vé HIEU_LUC có trang_thai_soat_ve = DA_LEN_XE
```

- Mặc định khoảng báo cáo: 30 ngày gần nhất (hôm nay và 29 ngày trước), group by `day`.
- `group_by`: `day`, `month`, `year`; doanh thu theo thời gian dùng `DATE_ADD(thoi_gian_tao, INTERVAL 7 HOUR)` để nhóm theo giờ Việt Nam.
- Báo cáo theo tuyến lấy tuyến nhỏ nhất của các vé trong đơn; theo chi nhánh lấy `ma_chi_nhanh_ban`, NULL hiển thị “Kênh trực tuyến”.

#### Công thức tài chính

```text
operatingCost      = max(doanh_thu_thuan, 0) × 10%
profitBeforeTax    = doanh_thu_thuan - quy_luong - operatingCost
corporateTax       = max(profitBeforeTax, 0) × 20%
profitAfterTax     = profitBeforeTax - corporateTax
```

Trong đó `quy_luong = SUM(bang_luong.tong_thu_nhap)` của các tháng giao với khoảng báo cáo, lọc chi nhánh nếu có.

- Khi group by `month`/`year`: dùng quỹ lương của tháng/năm tương ứng.
- Khi group by `day`: phân bổ quỹ lương tháng cho từng ngày bằng cách chia cho số ngày của tháng; thu nhập chịu thuế và thuế TNCN cũng chia tương ứng.
- Dashboard hiển thị đồng thời doanh thu gộp, tiền hoàn, doanh thu thuần, quỹ lương, chi phí vận hành, lợi nhuận trước/sau thuế, thu nhập chịu thuế và thuế TNCN.

### 5.10. Ghi chú đồng bộ hiển thị trạng thái đơn/vé

- Frontend Admin và Mobile ưu tiên trạng thái hoàn tiền trước trạng thái đơn:
  - Full refund → `Đã hoàn tiền`.
  - Partial refund → `Đã thanh toán` + `Hoàn một phần`.
- Mobile coi vé đã hủy nếu đơn `DA_HUY`, vé `DA_HUY`/`DA_HOAN_TIEN`, hoặc chuyến `HUY`.
- Vé đã soát `DA_LEN_XE` nhưng chuyến bị hủy vẫn hiển thị hủy/hoàn tiền theo dữ liệu đơn.

---

## 6. MÀN HÌNH VÀ LUỒNG ĐIỀU HƯỚNG THỰC TẾ

### 6.1. Tuyến route của Frontend Admin

`frontend-admin/src/app/router.tsx` định nghĩa:

| Path | Component | Quyền truy cập | Ghi chú |
|---|---|---|---|
| `/` | `LandingPage` | Public | Không auto-redirect khi đã đăng nhập; CTA đổi thành “Vào trang quản trị” |
| `/login` | `LoginPage` | Public | Đã đăng nhập thì redirect theo role/`state.from` |
| `/forgot-password` | `ForgotPasswordPage` | Public | Luồng gửi OTP + đặt lại mật khẩu |
| `/dashboard` | `DashboardPage` | ADM, QL, DH | Doanh thu/tài chính |
| `/branches` | `BranchesPage` | ADM | Quản lý chi nhánh |
| `/users` | `UsersPage` | ADM, QL, DH | Quản lý tài khoản |
| `/vehicle-types` | `VehicleTypesPage` | ADM, QL, DH | Loại xe, sơ đồ ghế; backend chỉ cho ADM/DH ghi |
| `/vehicles` | `VehiclesPage` | ADM, QL, DH | Đội xe; backend chỉ cho ADM/DH ghi |
| `/routes` | `RoutesPage` | ADM, QL, DH | Tuyến đường; backend chỉ cho ADM/DH ghi |
| `/trips` | `TripsPage` | ADM, QL, DH | Quản lý chuyến |
| `/counter` | `CounterPage` | ADM, QL, NV | Phòng vé, giữ ghế, bán vé |
| `/orders` | `OrdersPage` | ADM, QL, NV, DH | Đơn vé, hoàn tiền, VNPAY |
| `/payroll` | `PayrollPage` | ADM, QL, DH | Ca làm, cấu hình lương, bảng lương |
| `/profile` | `ProfilePage` | ADM, QL, NV, DH | Hồ sơ/đổi mật khẩu |
| `/403` | `ForbiddenPage` | Auth bất kỳ | Nằm trong AuthGuard/AdminLayout |
| `*` | `NotFoundPage` | Auth bất kỳ | URL lạ chưa đăng nhập sẽ bị đưa về `/login` |

Không có route `/payment/result` trong frontend-admin. Thanh toán VNPAY được mở bằng URL ngoài (`window.open`/`window.location.assign`).

### 6.2. Menu AdminLayout theo vai trò

Menu phẳng, lấy từ `APP_ROUTES` và lọc `getVisibleRoutes(role)`.

| Thứ tự | Path | Label |
|---:|---|---|
| 1 | `/dashboard` | Dashboard |
| 2 | `/branches` | Chi nhánh |
| 3 | `/users` | Tài khoản |
| 4 | `/vehicle-types` | Loại xe |
| 5 | `/vehicles` | Đội xe |
| 6 | `/routes` | Tuyến đường |
| 7 | `/trips` | Chuyến xe |
| 8 | `/counter` | Phòng vé |
| 9 | `/payroll` | Ca làm việc & Lương |
| 10 | `/orders` | Đơn vé |

| Vai trò | Menu nhìn thấy |
|---|---|
| `QUAN_TRI_VIEN` | Cả 10 mục |
| `QUAN_LY_CHI_NHANH` | Dashboard, Tài khoản, Loại xe, Đội xe, Tuyến đường, Chuyến xe, Phòng vé, Ca làm việc & Lương, Đơn vé |
| `NHAN_VIEN_PHONG_VE` | Phòng vé, Đơn vé |
| `DIEU_HANH` | Dashboard, Tài khoản, Loại xe, Đội xe, Tuyến đường, Chuyến xe, Ca làm việc & Lương, Đơn vé |

User dropdown: `Hồ sơ cá nhân` (`/profile`), `Đăng xuất`, `Đăng xuất tất cả thiết bị`.

`getLandingPath`: `NHAN_VIEN_PHONG_VE` → `/counter`; các role quản trị còn lại → `/dashboard`.

### 6.3. Điều hướng Mobile App

Mobile dùng React Navigation v7 (native stack + bottom tabs), không dùng Expo Router. Root điều hướng theo `auth.status` và `user.ten_vai_tro`.

```text
BootSplashScreen (đang bootstrap)
│
├── GuestNavigator (chưa đăng nhập)
│   ├── Search
│   ├── TripDetail
│   ├── Login
│   ├── Register
│   └── ForgotPassword
│
├── PassengerNavigator (KHACH_HANG)
│   ├── PassengerTabs
│   │   ├── Search        (Đặt vé)
│   │   ├── MyTickets     (Vé của tôi)
│   │   └── Profile       (Tài khoản)
│   ├── TripDetail
│   ├── SeatSelection
│   ├── BookingCheckout
│   ├── PaymentWebView
│   ├── BookingDetail
│   ├── TicketDetail
│   ├── EditProfile
│   └── ChangePassword
│
├── DriverNavigator (TAI_XE)
│   ├── DriverTabs
│   │   ├── DriverHome    (Chuyến xe)
│   │   └── DriverProfile (Tài khoản, dùng chung ProfileScreen)
│   ├── DriverTripDetail
│   ├── DriverScan
│   ├── EditProfile
│   └── ChangePassword
│
└── UnsupportedRoleScreen (role khác KHACH_HANG/TAI_XE)
```

Tham số chính:

- `TripDetail: { tripId }`
- `SeatSelection: { tripId }`
- `BookingCheckout: { tripId, seatCodes, ownerRef }`
- `PaymentWebView: { bookingId, paymentUrl }`
- `BookingDetail: { bookingId }`
- `TicketDetail: { ticketId }`
- `DriverTripDetail: { tripId }`
- `DriverScan: { tripId? } | undefined`

Mobile gating:
- `RootNavigator`: bootstrapping → splash; chưa auth → guest; `KHACH_HANG` → passenger; `TAI_XE` → driver; còn lại → unsupported.
- `TripDetail`: chỉ passenger đã đăng nhập mới vào chọn ghế; guest được đưa tới Login.
- `ProfileScreen`: shortcut “Vé của tôi” chỉ hiện với `KHACH_HANG`.
- Driver chỉ thấy chuyến được phân công; quét QR bị tắt quá sớm (>120 phút trước giờ chạy) và khi chuyến không còn soát được.
- App có scheme `mikeybus` trong `app.json`, nhưng **không cấu hình `linking`** trong NavigationContainer; deep link chưa được map vào route.
- `PaymentWebView` nhận diện Return qua `EXPO_PUBLIC_VNPAY_RETURN_PATH`, poll booking tối đa 8 lần × 1,5 giây; có nút mở trình duyệt ngoài.

### 6.4. Danh sách màn hình Mobile

| Nhóm | Màn hình | Mục đích |
|---|---|---|
| Auth | `BootSplashScreen` | Khôi phục phiên |
| Auth | `LoginScreen` | Đăng nhập |
| Auth | `RegisterScreen` | Đăng ký khách |
| Auth | `ForgotPasswordScreen` | OTP + đặt lại mật khẩu |
| Auth | `UnsupportedRoleScreen` | Thông báo role không hỗ trợ + logout |
| Khách | `SearchScreen` | Tìm chuyến, tuyến phổ biến, kết quả |
| Khách | `TripDetailScreen` | Chi tiết chuyến, điểm dừng, chọn ghế |
| Khách | `SeatSelectionScreen` | Sơ đồ ghế, giữ/gia hạn/nhả ghế realtime |
| Khách | `BookingCheckoutScreen` | Điểm đón/trả, thông tin khách, tạo đơn/VNPAY |
| Khách | `BookingDetailScreen` | Trạng thái đơn, thanh toán/hủy, link vé |
| Khách | `PaymentWebViewScreen` | WebView VNPAY, polling kết quả |
| Khách | `MyTicketsScreen` | Vé theo đơn, lọc/trạng thái, thanh toán/hủy |
| Khách | `TicketDetailScreen` | QR vé, polling soát, hoàn tiền |
| Khách | `ProfileScreen` | Tài khoản, shortcut, logout |
| Khách | `EditProfileScreen` | Sửa họ tên/SĐT/email |
| Khách | `ChangePasswordScreen` | Đổi mật khẩu, logout sau khi đổi |
| Tài xế | `DriverHomeScreen` | Chuyến được phân công, lọc trạng thái, quét QR |
| Tài xế | `DriverTripDetailScreen` | Chi tiết chuyến, danh sách khách, soát thủ công |
| Tài xế | `ScanTicketScreen` | Camera QR + nhập mã thủ công |

---

## 7. HỒ SƠ KIỂM THỬ TỰ ĐỘNG VÀ MÃ NGUỒN HÀM LÕI

### 7.1. Thống kê test hiện có

| Phân hệ | Số file test | Số test case | Cách xác định |
|---|---:|---:|---|
| `backend/` | 37 | 255 | 11 file integration (65 case) + 26 file unit (190 case); có 6 bảng `it.each` cộng 12 case |
| `frontend-admin/` | 24 | 67 | 9 file unit helper (34) + 3 file hook (8) + 12 file component/page/router (25) |
| `mobile-app/` | 21 | 81 | 13 file unit/contract/service/store/utils (63) + 7 file screen (13) + 1 file hook (5) |
| **Tổng** | **82** | **403** | Không có E2E/Cypress/Playwright |

Không có test nào bị `skip`/`only`/`todo` tại thời điểm kiểm toán.

### 7.2. Nhóm kịch bản test chính

#### Backend

| Nhóm | File tiêu biểu | Nội dung |
|---|---|---|
| Auth/JWT | `auth.api.test.ts`, `token.service.test.ts` | Đăng ký, đăng nhập, khóa sai mật khẩu, refresh rotation/reuse, logout, đổi mật khẩu, trace ID |
| OTP | `password-reset.service.test.ts`, `auth.password-reset.api.test.ts` | OTP 6 số, cooldown, hết hạn, sai quá số lần, mail lỗi, thu hồi token |
| Booking | `bookings.service.test.ts`, `bookings.lookup.service.test.ts` | Giá VIP, idempotency, sold seat, pending deadline, concurrent duplicate, lookup scope |
| Race condition | `bookings.service.test.ts` | `Promise.allSettled` hai đơn cùng ghế, đúng một đơn thắng |
| Seat lock | `seat-locks.service.test.ts`, `realtime.socket.test.ts` | Hold, conflict, extend 1 lần, expired, mirror, broadcast, ack lỗi |
| Payment/VNPAY | `payments.service.test.ts`, `vnpay.util.test.ts`, `payments.api.test.ts` | Ký URL, HMAC, amount mismatch, IPN idempotent, paid-after-cancel, return HTML |
| Refund/cancel | `bookings.service.test.ts`, `trips.cancel.repository.test.ts` | Hủy đơn, hoàn tiền full, release ghế, hủy chuyến hoàn vé |
| QR/check-in | `tickets.service.test.ts`, `tickets.api.test.ts` | QR PNG, quyền xem, check-in đúng tài xế, quét lặp, forged token, cửa sổ 2 giờ |
| RBAC/branch | `rbac.test.ts`, `bookings.lookup.service.test.ts`, `users.service.test.ts`, `statistics.service.test.ts` | Chặn sai role, ép chi nhánh, chặn xem/sửa chi nhánh khác |
| Trip/vehicle | `trips.service.test.ts`, `vehicles.service.test.ts` | Xung đột lịch, quay đầu, bảo dưỡng, đổi xe, trạng thái chuyến |
| Payroll | `payroll.calculator.test.ts`, `payroll.service.test.ts`, `payroll.api.test.ts` | PIT lũy tiến, lương tài xế, hoa hồng, chốt lương, adjustment, Excel |
| Statistics | `statistics.service.test.ts`, `statistics.api.test.ts` | Doanh thu theo thời gian/tuyến/chi nhánh, finance, mặc định 30 ngày, group_by |
| Reports | `reports.api.test.ts` | Excel 2 sheet, year shorthand, lỗi tham số |

#### Frontend Admin

| Nhóm | File tiêu biểu | Nội dung |
|---|---|---|
| Auth/layout | `router.test.tsx`, `AdminLayout.test.tsx`, `roles.test.ts` | Public landing, role menu, branch name |
| Counter | `CounterPage.test.tsx`, `counter/hooks.test.tsx` | Danh sách chuyến, giữ ghế, release event, refresh theo `expiresAt` |
| Orders/refund | `OrdersPage.test.tsx`, `OrdersPage.refund.test.tsx`, `TicketQrList.test.tsx` | Bảng đơn, VNPAY, full/partial refund label, QR list |
| Landing | `LandingPage.test.tsx` | Tìm chuyến công khai, CTA theo auth |
| Vehicles/types | `VehiclesPage.test.tsx`, `SeatDesigner.test.tsx`, `seat-layout.test.ts` | Trạng thái đang chạy, bảo dưỡng, sơ đồ ghế |
| Utilities | `http.test.ts`, `format.test.ts`, `print-ticket.test.ts`, `ticket-pricing.test.ts` | Refresh 401, format tiền/ngày, in vé, giá VIP |

#### Mobile App

| Nhóm | File tiêu biểu | Nội dung |
|---|---|---|
| Auth/store | `authSlice.test.ts`, `LoginScreen.test.tsx`, `RegisterScreen.test.tsx`, `ForgotPasswordScreen.test.tsx` | Bootstrap, login/register, OTP, lỗi validation |
| Booking/ticket | `booking-ticket-contracts.test.ts`, `MyTicketsScreen.test.tsx`, `TicketDetailScreen.test.tsx` | Contract API, idempotency, refund label, polling soát vé |
| Seat selection | `SeatSelectionScreen.test.tsx`, `seat-layout.test.ts`, `owner-ref.test.ts` | Chọn ghế, giữ 5 phút, gia hạn 1 lần, release khi hết hạn |
| Driver | `DriverTripDetailScreen.test.tsx` | Danh sách khách, soát thủ công, khóa quét ngoài cửa sổ |
| Services | `socket-tracker.test.ts`, `ticket-events.test.ts`, `app-lifecycle.test.ts` | Reconnect, event nội bộ, resume app |
| Utilities | `format.test.ts`, `ticket-pricing.test.ts`, `tickets.test.ts` | Tiền/giờ, giá VIP, nhóm vé/hủy/hoàn |

### 7.3. Điểm mạnh/yếu của hồ sơ test

**Mạnh:**
- Phủ tốt auth/OTP, VNPay idempotency, branch scope, QR check-in window, trạng thái bảo dưỡng, lịch chuyến.
- Có test đồng thời hai booking cùng ghế; có test job lock.
- Có test full refund và release ghế; test UI full/partial refund; test contract mobile partial refund.

**Yếu/giới hạn:**
- Chỉ có **một** test race condition trực tiếp; chưa có test multi-process/real Redis hoặc DB thật.
- Backend chưa có test tính/ghi nhận **partial refund** ở service; test backend refund chủ yếu là full refund.
- Chưa có test branch scope/role guard trên mobile.
- Test giữ ghế hết hạn chủ yếu mock service, không kiểm tra timing thật của Redis/DB.

### 7.4. Hàm lõi 1 — `SeatLockService.hold`

- File: `backend/src/modules/seat-locks/seat-locks.service.ts`
- Dòng hiện tại: 63–118
- Vai trò: kiểm tra đầu vào, chuyến có thể đặt, ghế tồn tại/chưa bán, hydrate mirror, acquire Redis atomically, ghi mirror/session, khởi tạo bộ đếm gia hạn và trả TTL.

```ts
  public async hold(request: HoldSeatRequest): Promise<HeldSeatResult> {
    const ownerRef = this.normalizeOwnerRef(request.owner_ref);
    const seats = this.normalizeSeats(request.danh_sach_ghe);
    const trip = await this.requireBookableTrip(request.ma_chuyen);
    await this.validateSeats(trip, seats);

    await this.safeHydrateTrip(trip.ma_chuyen);

    const existingMembers = await this.safeSessionMembers(ownerRef);
    const hasExistingTripHold = existingMembers.some((member) =>
      member.startsWith(`${trip.ma_chuyen}:`),
    );
    const keys = seats.map((seat) => seatLockKey(trip.ma_chuyen, seat));
    let conflictSeats: string[] = [];

    try {
      const result = await this.dependencies.store.acquire(
        keys,
        ownerRef,
        this.dependencies.ttlSeconds * 1_000,
      );

      if (!result.ok) {
        const conflictSeat = seats[keys.indexOf(result.conflictKey)] ?? seats[0];
        conflictSeats = conflictSeat ? [conflictSeat] : [];
        throw seatConflictError(conflictSeats);
      }
    } catch (error) {
      if (error instanceof AppError) {
        throw error;
      }

      throw lockUnavailableError(error);
    }

    const expiresAt = new Date(this.now().getTime() + this.dependencies.ttlSeconds * 1_000);

    await this.persistHold(ownerRef, trip.ma_chuyen, seats, expiresAt, request);

    if (!hasExistingTripHold) {
      await this.safeResetExtension(ownerRef, trip.ma_chuyen, this.dependencies.ttlSeconds);
    }

    const extendCount = await this.safeExtensionCount(ownerRef, trip.ma_chuyen);

    return {
      ma_chuyen: trip.ma_chuyen,
      danh_sach_ghe: seats,
      owner_ref: ownerRef,
      expires_at: expiresAt.toISOString(),
      ttl_seconds: this.dependencies.ttlSeconds,
      extend_count: extendCount,
      extensions_remaining: Math.max(0, MAX_EXTENSIONS_PER_HOLD - extendCount),
      can_extend: extendCount < MAX_EXTENSIONS_PER_HOLD,
    };
  }
```

**Gợi ý CFG/độ phủ:**
- Nhánh 1: `!result.ok` → conflict; ngược lại thành công.
- Nhánh 2: `error instanceof AppError` trong catch → rethrow; ngược lại map 503.
- Nhánh 3: `!hasExistingTripHold` → reset extension; ngược lại giữ counter.
- Đường đi lỗi cần phủ: owner không hợp lệ; ghế rỗng/quá 5; chuyến không tồn tại; chuyến không `SAP_CHAY`; sát giờ; ghế không tồn tại; ghế đã bán; Redis conflict; Redis unavailable.

### 7.5. Hàm lõi 2 — `TicketService.checkIn`

- File: `backend/src/modules/tickets/tickets.service.ts`
- Dòng hiện tại: 172–272
- Vai trò: soát vé QR/mã vé, kiểm tra role tài xế, chữ ký QR, quyền sở hữu chuyến, trạng thái đơn/vé/chuyến, cửa sổ thời gian, chống quét lại và cập nhật atomic.

```ts
  public async checkIn(
    input: { ma_qr?: unknown; ma_ve?: unknown },
    actor: TicketActor,
  ): Promise<CheckinResult> {
    if (actor.ten_vai_tro !== ROLES.TAI_XE) {
      throw forbiddenError('Chỉ tài xế được phép soát vé');
    }

    const token = typeof input.ma_qr === 'string' ? input.ma_qr.trim() : '';
    const ticketId =
      typeof input.ma_ve === 'string' || typeof input.ma_ve === 'number'
        ? String(input.ma_ve).trim()
        : '';

    if ((!token && !ticketId) || token.length > 1_000) {
      throw invalidQrError();
    }

    const payload = token ? verifyTicketQrToken(token) : null;
    if (token && !payload) {
      throw invalidQrError();
    }

    return withTransaction(async (connection) => {
      const ticket = token
        ? await this.repository.findByToken(token, connection, true)
        : await this.repository.findById(ticketId, connection, true);
      if (!ticket) {
        throw notFoundError();
      }

      if (
        payload &&
        (ticket.ma_chuyen !== payload.ma_chuyen || ticket.ky_hieu_ghe !== payload.ky_hieu_ghe)
      ) {
        throw invalidQrError();
      }

      if (ticket.ma_tai_xe !== actor.ma_nguoi_dung) {
        throw new AppError(
          HTTP_STATUS.CONFLICT,
          ERROR_CODES.TICKET_WRONG_TRIP,
          'Vé không thuộc chuyến xe mà bạn đang phụ trách',
        );
      }

      if (
        ticket.trang_thai_don === DON_DAT_VE_STATUS.DA_HUY ||
        ticket.trang_thai_ve !== CHI_TIET_VE_STATUS.HIEU_LUC ||
        ticket.trang_thai_chuyen === CHUYEN_XE_STATUS.HUY
      ) {
        throw new AppError(
          HTTP_STATUS.CONFLICT,
          ERROR_CODES.TICKET_CANCELLED,
          'Vé hoặc chuyến xe đã bị hủy',
        );
      }

      if (!CHECKIN_ACTIVE_TRIP_STATUSES.includes(ticket.trang_thai_chuyen)) {
        throw new AppError(
          HTTP_STATUS.CONFLICT,
          ERROR_CODES.TICKET_TRIP_NOT_ACTIVE,
          'Chuyến xe đã hoàn thành hoặc không còn hoạt động, không thể soát vé',
        );
      }

      if (ticket.trang_thai_don !== DON_DAT_VE_STATUS.DA_THANH_TOAN) {
        throw new AppError(
          HTTP_STATUS.CONFLICT,
          ERROR_CODES.TICKET_NOT_PAID,
          'Đơn đặt vé chưa được thanh toán',
        );
      }

      if (ticket.trang_thai_soat_ve === TRANG_THAI_SOAT_VE.DA_LEN_XE) {
        return { already_checked_in: true, ve: ticket };
      }

      this.ensureCheckinWindow(ticket);

      const updated = await this.repository.updateCheckin(
        ticket.ma_ve,
        actor.ma_nguoi_dung,
        connection,
      );

      if (!updated) {
        return { already_checked_in: true, ve: ticket };
      }

      return {
        already_checked_in: false,
        ve: {
          ...ticket,
          trang_thai_soat_ve: TRANG_THAI_SOAT_VE.DA_LEN_XE,
          thoi_gian_soat_ve: this.now().toISOString(),
          tai_xe_soat_ve: actor.ma_nguoi_dung,
        },
      };
    });
  }
```

**Gợi ý CFG/độ phủ:**
- Nhánh role: không phải `TAI_XE` → 403.
- Nhánh input: thiếu cả QR/mã vé hoặc token > 1000 → 422.
- Nhánh token: có token nhưng verify fail → 422.
- Nhánh ticket: không tìm thấy → 404.
- Nhánh payload mismatch `ma_chuyen`/`ky_hieu_ghe` → 422.
- Nhánh sai tài xế → 409.
- Nhánh hủy đơn/vé/chuyến → 409.
- Nhánh chuyến không hoạt động → 409.
- Nhánh chưa thanh toán → 409.
- Nhánh đã soát → trả `already_checked_in=true`.
- Nhánh cửa sổ thời gian: trước 120 phút → 400.
- Nhánh update affected rows = 0 (race quét đồng thời) → trả `already_checked_in=true`.
- Nhánh thành công → cập nhật `DA_LEN_XE`.

---

## PHỤ LỤC: CÁC FILE NGUỒN ĐÃ ĐỐI CHIẾU

### Backend
- `backend/package.json`, `.env.example`, `database/schema.sql`, `database/migrations/001→006.sql`, `database/seeds/001_base_data.sql`
- `backend/src/common/constants.ts`, `branch-scope.ts`, `middlewares/rbac.middleware.ts`, `middlewares/auth.middleware.ts`
- `backend/src/modules/*/*.routes.ts`, `*.controller.ts`, `*.service.ts`, `*.repository.ts`, `*.types.ts`
- `backend/src/realtime/socket.ts`, `realtime/events.ts`, `jobs/*.ts`, `utils/redis-keys.ts`, `utils/qr-token.ts`, `utils/vnpay.ts`, `utils/ticket-pricing.ts`
- `backend/tests/**/*.test.ts`

### Frontend Admin
- `frontend-admin/package.json`, `.env.example`, `vercel.json`
- `frontend-admin/src/app/router.tsx`, `route-meta.tsx`
- `frontend-admin/src/components/layout/AdminLayout.tsx`
- `frontend-admin/src/components/guards/*`, `src/lib/roles.ts`, `src/lib/socket.ts`
- `frontend-admin/src/features/**/*.tsx`, `src/api/**/*.ts`

### Mobile App
- `mobile-app/package.json`, `.env.example`, `app.json`
- `mobile-app/App.tsx`, `src/navigation/RootNavigator.tsx`, `src/navigation/types.ts`
- `mobile-app/src/features/**/*.tsx`, `src/services/*.ts`, `src/store/*.ts`, `src/api/**/*.ts`
- `mobile-app/__tests__/**/*.test.ts(x)`

---

**Kết luận kiểm toán:** mã nguồn hiện tại đã bao phủ đầy đủ 18 bảng, 6 migration, 6 vai trò, các luồng đặt vé/giữ ghế/thanh toán/hoàn tiền/QR/chuyến xe/lương/thống kê. Các điểm cần lưu ý khi viết báo cáo là: trạng thái `DA_HOAN_TIEN` của vé không có trong hằng số TypeScript; `don_dat_ve` không lưu trực tiếp `ma_chuyen`; `giu_cho_tam_thoi` không có FK; `trip:update` chỉ được client khai báo nhưng backend không phát; và backend chưa có test partial-refund ở tầng service.
