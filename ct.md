# CẤU TRÚC MÃ NGUỒN DỰ ÁN MIKEY BUS

Dự án gồm 3 phân hệ độc lập: **backend API**, **frontend-admin** và **mobile-app**. Backend theo mô hình module; mỗi module thường có `routes → controller → service → repository → types/validator`. Frontend tách theo `features`, mỗi feature gồm `pages` và `hooks`.

## 1. Backend (`backend/`)

```text
backend/
├── database/
│   ├── migrations/              # 001_init → 006_password_reset_otp
│   ├── seeds/                   # Dữ liệu mẫu ban đầu
│   └── schema.sql               # DDL tham khảo
├── src/
│   ├── app.ts                   # Khởi tạo Express, CORS, cookie, helmet
│   ├── server.ts                # HTTP server, Socket.IO, scheduler, shutdown
│   ├── container.ts             # Khởi tạo service/repository (DI thủ công)
│   ├── common/                  # Hằng số, phân quyền chi nhánh, lỗi, response
│   ├── config/                  # env, MySQL pool, Redis, logger
│   ├── db/                      # Migration, transaction, seed
│   ├── middlewares/             # Auth, RBAC, validate, rate-limit, error
│   ├── realtime/                # Socket.IO server và event nội bộ
│   ├── jobs/                    # Quét ghế, hủy đơn chờ, hủy chuyến quá giờ
│   ├── routes/                  # Router gốc API và health check
│   ├── utils/                   # JWT, QR, VNPAY, tiền, thời gian, OTP
│   └── modules/
│       ├── auth/ users/ branches/                 # Tài khoản, phiên, chi nhánh
│       ├── vehicle-types/ vehicles/ routes/       # Loại xe, đội xe, tuyến
│       ├── trips/                                 # Chuyến, lịch, điều phối
│       ├── bookings/ payments/ tickets/           # Đặt vé, thanh toán, vé QR
│       ├── seat-locks/                            # Giữ ghế Redis + mirror DB
│       ├── payroll/ statistics/ reports/          # Lương, thống kê, Excel
│       └── notifications/                         # Gửi email OTP
└── tests/
    ├── unit/                    # Service, repository, job, util
    ├── integration/             # API bằng Supertest
    └── helpers/                 # Fake repository, auth, mail, token
```

**Chức năng chính:** xác thực JWT/refresh token, đặt vé và giữ ghế realtime, VNPAY/tiền mặt, hủy–hoàn tiền, QR soát vé, quản lý chuyến/xe/tuyến, ca làm–bảng lương, dashboard và báo cáo Excel.

## 2. Frontend Admin (`frontend-admin/`)

```text
frontend-admin/
├── src/
│   ├── main.tsx, App.tsx
│   ├── app/                     # Router, route metadata, providers
│   ├── api/
│   │   ├── endpoints/           # Gọi API theo module
│   │   ├── http.ts              # Axios, refresh token, chuẩn hóa lỗi
│   │   └── query-keys.ts        # React Query keys
│   ├── components/
│   │   ├── common/              # Bảng, toolbar, trạng thái, lỗi
│   │   ├── feedback/            # 403, 404, loading
│   │   ├── guards/              # AuthGuard, RoleGuard
│   │   └── layout/              # AdminLayout, sidebar, topbar
│   ├── features/
│   │   ├── auth/                # Đăng nhập, quên mật khẩu, hồ sơ
│   │   ├── landing/             # Landing Page công khai
│   │   ├── dashboard/           # Doanh thu, tài chính, biểu đồ
│   │   ├── branches/ users/     # Chi nhánh, tài khoản
│   │   ├── vehicle-types/       # Loại xe, thiết kế sơ đồ ghế
│   │   ├── vehicles/ routes/    # Đội xe, tuyến đường
│   │   ├── trips/               # Quản lý chuyến
│   │   ├── counter/             # Phòng vé, giữ ghế, bán vé
│   │   ├── orders/              # Đơn vé, hoàn tiền, VNPAY, QR
│   │   └── payroll/             # Ca làm, cấu hình lương, bảng lương
│   ├── lib/                     # Format, phân quyền, socket, in vé
│   ├── styles/                  # CSS toàn cục
│   └── types/                   # Kiểu dữ liệu API/domain
├── tests/                       # Test provider/helper
└── vercel.json                  # SPA rewrite
```

**Chức năng chính:** giao diện quản trị và phòng vé, phân quyền theo vai trò/chi nhánh, dashboard, quản lý danh mục, đặt vé tại quầy, xử lý đơn/hoàn tiền, ca làm và bảng lương.

## 3. Mobile App (`mobile-app/`)

```text
mobile-app/
├── App.tsx, index.ts
├── src/
│   ├── api/
│   │   ├── endpoints/           # Auth, booking, driver, payment, ticket
│   │   ├── client.ts            # Axios, refresh token, X-Client-Type
│   │   └── errors.ts            # Chuẩn hóa lỗi API
│   ├── components/              # Button, input, screen, picker, status
│   ├── config/                  # Biến môi trường Expo
│   ├── features/
│   │   ├── auth/                # Đăng nhập, đăng ký, OTP, splash
│   │   ├── search/              # Tìm chuyến
│   │   ├── trips/               # Chi tiết chuyến
│   │   ├── seats/               # Chọn/giữ ghế realtime
│   │   ├── bookings/            # Checkout, VNPAY WebView, chi tiết đơn
│   │   ├── tickets/             # Vé của tôi, QR, chi tiết vé
│   │   ├── driver/              # Chuyến tài xế, quét QR
│   │   └── profile/             # Hồ sơ, đổi mật khẩu
│   ├── hooks/                   # Polling trạng thái vé, app resume
│   ├── navigation/              # RootNavigator, stack/tab
│   ├── services/                # Socket, storage, lifecycle
│   ├── store/                   # Redux Toolkit (auth, trips)
│   ├── theme/                   # Màu sắc
│   ├── types/                   # Kiểu dữ liệu
│   └── utils/                   # Format, QR, ghế, giá vé, thời gian
├── __tests__/                   # Test API, screen, store, service, util
├── assets/                      # Icon, splash
└── app.json, eas.json           # Cấu hình Expo
```

**Chức năng chính:** hai luồng **Khách hàng** (tìm chuyến, đặt vé, thanh toán, vé QR) và **Tài xế** (chuyến được phân công, danh sách khách, soát QR).

## 4. Tóm tắt nhanh

| Thành phần | Công nghệ | Vai trò |
|---|---|---|
| Backend | Node.js, Express, TypeScript, MySQL, Redis, Socket.IO | REST API, realtime, job nền |
| Frontend Admin | React, Vite, Ant Design, React Query | Quản trị, phòng vé, báo cáo |
| Mobile App | Expo, React Native, Redux Toolkit | Đặt vé cho khách, soát vé cho tài xế |
| CSDL | 18 bảng vật lý | 17 bảng nghiệp vụ + `schema_migrations` |
