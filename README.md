# MORI FOOD

MORI FOOD là website bán đồ ăn vặt sử dụng Next.js và PostgreSQL. Khách có thể tìm món bằng tiếng Việt có dấu hoặc không dấu, lọc theo danh mục, đặt hàng và thanh toán tiền mặt khi nhận hàng (COD). Quản trị viên quản lý thực đơn, theo dõi đơn và xem doanh thu từ các đơn đã hoàn thành.

## Nhóm và vai trò

- **Quy mô nhóm** — 3 thành viên
- **Vai trò** — Backend Developer

### Trách nhiệm

- **Thực đơn** — Quản lý món, combo, giá và tình trạng còn bán.
- **Đơn hàng** — Kiểm tra giỏ hàng, tính tổng tiền, lưu đơn và tránh tạo đơn trùng.
- **Tài khoản** — Xử lý đăng ký, đăng nhập, quản lý phiên và kiểm tra quyền quản trị.
- **Quản trị và dữ liệu** — Duy trì cấu trúc bảng và truy vấn PostgreSQL, cập nhật trạng thái đơn và thống kê doanh thu.

## Công nghệ

| Thành phần | Công nghệ |
| --- | --- |
| Giao diện | JavaScript, React, Next.js App Router |
| Máy chủ | Node.js, Next.js Route Handlers và Server Actions |
| Dữ liệu | PostgreSQL, `pg` (node-postgres) |

## Cài đặt và chạy

Cần **Node.js 24 trở lên**, npm và một cơ sở dữ liệu PostgreSQL. Chạy các lệnh trong thư mục chứa `package.json`.

1. Sao chép `.env.example` thành `.env.local`. Trên PowerShell, dùng `Copy-Item .env.example .env.local`.
2. Điền các biến môi trường trong bảng dưới đây.
3. Cài thư viện, chuẩn bị cơ sở dữ liệu và khởi động ứng dụng.

| Biến môi trường | Giá trị |
| --- | --- |
| `DATABASE_URL` | Chuỗi kết nối PostgreSQL. Với PostgreSQL từ xa, dùng cấu hình TLS của nhà cung cấp. |
| `ADMIN_USERNAME` | Tên đăng nhập quản trị, mặc định là `admin`. |
| `ADMIN_PASSWORD` | Mật khẩu quản trị dài từ 8 đến 256 ký tự. |

```sh
npm ci
npm run db:setup
npm run dev
```

Mở [cửa hàng tại localhost:3000](http://localhost:3000). Thêm món tại `/admin` hoặc chạy `npm run db:setup -- --seed` để nạp thực đơn mẫu.

Để chạy bản production, cấu hình các biến môi trường ở phía máy chủ và chạy các lệnh sau.

```sh
npm run build
npm start
```

## Sử dụng cửa hàng

| Đường dẫn | Chức năng |
| --- | --- |
| `/` | Xem thực đơn, tìm món, chỉnh giỏ hàng và đặt hàng. |
| `/dang-ky` | Đăng ký bằng họ tên, email và mật khẩu. |
| `/dang-nhap` | Đăng nhập bằng email khách hàng hoặc tên đăng nhập quản trị. |
| `/tai-khoan` | Xem thông tin tài khoản và đăng xuất. |
| `/admin` | Quản lý món và combo, cập nhật trạng thái đơn và xem doanh thu. |

Giỏ hàng được lưu trên trình duyệt. Khách cần đăng nhập để đặt hàng và nhận mã đơn. Phí giao hàng là **25.000 ₫**, miễn phí cho đơn từ **199.000 ₫**. Có thể thay đổi chính sách phí trong [lib/catalog.mjs](lib/catalog.mjs).

Quản trị viên có thể đặt trạng thái đơn thành **Nhận đơn**, **Đang chuẩn bị** hoặc **Hoàn thành**. Doanh thu trên trang quản trị được tính từ các đơn đã hoàn thành.

## API

| Phương thức và đường dẫn | Chức năng |
| --- | --- |
| `GET /api/products` | Trả về thực đơn, danh mục và phí giao hàng. |
| `GET /api/products/[id]/image` | Trả về ảnh đã tải lên cho món theo ID. |
| `POST /api/orders` | Tạo đơn cho khách đã đăng nhập và trả về mã đơn cùng tổng tiền. |

Khi tạo đơn, máy chủ kiểm tra thông tin giao hàng, số lượng và tình trạng món, rồi tính lại tổng tiền theo giá trong PostgreSQL. Nếu cùng tài khoản gửi lại cùng `requestId` và nội dung đơn, API trả về đơn đã lưu.

## Cấu trúc mã nguồn

| Thư mục | Nội dung |
| --- | --- |
| [app/](app/) | Trang cửa hàng, trang tài khoản, trang quản trị và API. |
| [components/](components/) | Giao diện thực đơn, giỏ hàng và biểu mẫu đặt hàng. |
| [lib/](lib/) | Logic thực đơn, đơn hàng, phiên đăng nhập và kết nối PostgreSQL. |
| [db/](db/) | Các tệp SQL tạo và cập nhật bảng. |
| [scripts/](scripts/) | Lệnh chuẩn bị cơ sở dữ liệu, tra cứu đơn và nhập dữ liệu từ SQLite. |

## Tra cứu và nhập đơn hàng

```sh
npm run orders
npm run orders -- MORI-MA-DON
```

Lệnh đầu liệt kê 50 đơn mới nhất. Thay `MORI-MA-DON` bằng mã đơn thực tế để xem chi tiết.

Nếu chuyển từ bản SQLite cũ, sao lưu tệp nguồn và chạy `npm run db:setup` trên PostgreSQL đích trước khi nhập đơn.

```sh
npm run db:import-sqlite -- "đường-dẫn-tới/orders.sqlite"
```
