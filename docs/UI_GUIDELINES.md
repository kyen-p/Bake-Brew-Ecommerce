# Quy chuẩn giao diện — dự thảo

Phạm vi responsive desktop/mobile, tiếng Việt, Bootstrap 5 + CSS riêng. Chưa duyệt logo, màu, font, layout chính thức; chưa có ảnh giao diện triển khai.

| Khu vực | Định hướng đề xuất |
| --- | --- |
| Khách hàng | Ấm áp, rõ thông tin nguyên liệu, trực quan, ưu tiên thao tác mua hàng |
| Quản trị | Gọn, bảng dễ đọc, phân nhóm chức năng, trạng thái dễ nhận biết |
| Điều hướng | Header/footer dùng chung, danh mục, tìm kiếm, giỏ hàng, tài khoản |
| Sản phẩm | Hình hợp lệ, tên, quy cách, giá, khả dụng, thông tin bảo quản và nguồn gốc |
| Combo | Thành phần từng SKU, quy cách, giá, hướng dẫn và nguyên liệu cần bổ sung |
| Checkout | Địa chỉ, phí, giảm giá, tổng, COD/VietQR, rà soát trước xác nhận |
| Quản trị kho | Lọc SKU/lô, HSD, tồn vật lý/giữ/khả dụng, cảnh báo và lịch sử |
| Quản trị đơn | Trạng thái đơn, giao nhận, thanh toán, COD đối soát tách biệt |
| Trạng thái | Loading, rỗng, lỗi, thành công; không chỉ dựa vào màu |

## Trang cần thiết kế
Khách: trang chủ, danh mục/tìm kiếm, chi tiết sản phẩm/combo, tài khoản, giỏ, checkout, xác nhận đơn, lịch sử/chi tiết đơn, yêu cầu đổi trả, chính sách và liên hệ.
Quản trị: dashboard, sản phẩm/danh mục/combo, nhà cung cấp, lô/kho, khách hàng, đơn/vận đơn, thanh toán/đối soát, đổi trả và báo cáo.

## Quy tắc phối hợp
- Dùng layout, CSS variables, component chung. Chốt palette/font/nút/bảng/form với nhóm trước khi viết CSS độc lập.
- Hiển thị đơn vị VNĐ và thông báo rõ; form có label và chỉ dẫn lỗi; hỗ trợ bàn phím, tương phản, ảnh có alt.
- Không sao chép giao diện hoặc hình ảnh của đối thủ. Nhóm dùng ảnh tự tạo hoặc có quyền sử dụng.
- Mọi trang thống nhất responsive và thông báo mô phỏng; không gắn dấu xác nhận pháp lý giả.
