# Thiết kế hệ thống — khung đã trao đổi, chi tiết dự thảo

## Kiến trúc
Một ứng dụng đơn khối PHP 8.x thuần theo MVC tinh gọn, MariaDB và PDO; HTML/CSS/JS/Bootstrap 5. XAMPP dành cho phát triển local.

```mermaid
flowchart TD
    U[Khách hàng hoặc nhân viên] --> H[HTTP/HTTPS]
    H --> P[public/index.php]
    P --> C[Controllers]
    C --> S[Services]
    S --> M[Models / PDO]
    C --> M
    M <--> D[(MariaDB)]
    C --> V[Views]
    V --> U
    S --> L[Nhật ký nội bộ]
```

Không truy cập trực tiếp app/config/database/storage từ trình duyệt. Cấu hình kết nối qua môi trường; public là document root. Tổ chức folder theo README.

## Ranh giới nhóm chức năng
| Module | Trách nhiệm | Phụ thuộc |
| --- | --- | --- |
| Auth/account | Phiên, xác thực, quyền, địa chỉ | CSDL chung |
| Catalog | Danh mục, sản phẩm, combo | Kho, quản trị |
| Cart/checkout | Giỏ, tính tổng server, tạo đơn | Catalog, kho, thanh toán |
| Inventory | Lô, FEFO, giữ/xuất/giải phóng | Catalog, order |
| Order/shipping | Đơn, trạng thái, vận đơn | Kho, thanh toán |
| Payment/refund | COD, VietQR, đối soát, hoàn | Order/returns |
| Admin/report | Quản trị dữ liệu, số liệu | Quyền và các module |
| Shared infrastructure | Router/config/session, DB, log | Toàn nhóm |

## Hợp đồng tích hợp phải duyệt trước khi lập trình
- Tên bảng/cột, phiên bản migration/schema, định nghĩa trạng thái.
- Chữ ký hàm/service và dữ liệu vào/ra; lỗi nghiệp vụ, quyền, transaction và chống trùng.
- Quy tắc checkout giá cập nhật, tồn lẻ/combo, giữ/xuất/hủy. Chỉ một module sở hữu logic tồn và thanh toán tương ứng.
- Chuẩn form/route, CSRF, xác thực/quyền, thông báo lỗi; không cho client tự xác nhận thanh toán.

## Hạ tầng triển khai (dự kiến, chưa thực hiện)
Web server hỗ trợ PHP, MariaDB, HTTPS; chọn nhà cung cấp và cấu hình sau khi kiểm tra ngân sách, điều kiện triển khai. Demo sử dụng dữ liệu giả; tắt chế độ debug công khai, hạn chế truy cập dữ liệu nội bộ, cấu hình sao lưu và giám sát. Ghi lại bằng chứng URL, cấu hình (không bí mật), kết quả test, thử phục hồi và đo tải.

Không đưa dịch vụ thật hoặc khả năng mở rộng đã được chứng minh vào báo cáo khi chưa thực hiện.
