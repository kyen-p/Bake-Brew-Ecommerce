# Kế hoạch kiểm thử — dự thảo, chưa chạy

Tất cả ca dưới đây đang **Not run**. Dữ liệu giả, môi trường local/test hoặc demo được phép; không dùng tiền thật hoặc kiểm tra hệ thống bên ngoài không được phép. Sau khi chốt Q01–Q08 bổ sung dữ liệu chi tiết và trạng thái mong đợi.

| Mã | Liên kết | Tình huống | Kết quả mong đợi |
| --- | --- | --- | --- |
| TC01 | FR01 | Đăng ký/đăng nhập đúng và sai | Xác thực đúng; sai bị từ chối |
| TC02 | FR02/08/10 | Khách A truy cập đơn của B/URL admin | Server từ chối |
| TC03 | FR03/04/11 | Tìm SKU, combo, sản phẩm ngừng bán | Kết quả/chi tiết chính xác |
| TC04 | FR05 | Thêm/sửa/xóa giỏ | Tổng cập nhật, không giữ tồn |
| TC05 | FR06 | Checkout đúng | Tạo đơn, giữ tồn một lần |
| TC06 | FR06/14/15 | Hai checkout cùng mua SKU/combos khi tồn hạn chế | Không oversell; không giữ dở dang |
| TC07 | FR06 | Client sửa giá/tổng | Server tính lại hoặc báo thay đổi |
| TC08 | FR06 | Gửi lại yêu cầu tạo đơn | Không tạo/giữ trùng theo thiết kế đã chốt |
| TC09 | FR07/18 | VietQR chưa xác minh/chỉ ảnh chụp | Không đánh dấu đã trả |
| TC10 | FR18 | Xác minh đúng và lặp | Có audit; không xác nhận lặp |
| TC11 | FR07/18 | COD giao thành công nhưng chưa nhận tiền | Phân biệt giao, tiền thu hộ và tiền về |
| TC12 | FR13/14 | Lô hết hạn/hư hỏng và lô hợp lệ | Chỉ lô đạt điều kiện được bán |
| TC13 | FR14 | Xuất FEFO | Chọn lô hợp lệ gần hạn; cập nhật tồn và phần giữ |
| TC14 | FR15 | SKU dùng ở nhiều combo và bán lẻ | Tồn combo tính từ SKU; không trùng |
| TC15 | FR09/14 | Hủy trước xuất | Giải phóng giữ, tồn vật lý không tăng |
| TC16 | FR07/14 | Hết hạn giữ hàng VietQR | Xử lý theo Q01 đã duyệt, không giải phóng hai lần |
| TC17 | FR17/19 | Giao thất bại, hàng quay về | Có quy trình kiểm tra; không tự tăng khả dụng |
| TC18 | FR19 | Hoàn hàng và hoàn tiền | Lý do/số tiền/trạng thái đúng; chống hoàn trùng |
| TC19 | FR21 | Thu hồi một lô | Lô bị cách ly, tìm được đơn liên quan |
| TC20 | FR10/NFR01 | CSRF, XSS, SQLi cơ bản trong môi trường test | Từ chối/escape/dùng tham số |
| TC21 | NFR03 | Luồng mua hàng desktop/mobile | Không lỗi bố cục trọng yếu |
| TC22 | NFR04 | Mở URL demo HTTPS, thử đọc file nội bộ | Web hoạt động; không truy cập nội bộ |
| TC23 | NFR05 | Backup DB giả rồi phục hồi DB test | Khôi phục kiểm chứng được dữ liệu |
| TC24 | NFR06 | Tạo lỗi hợp lệ trong môi trường test | Có nhật ký phù hợp, không lộ bí mật |
| TC25 | NFR07 | Đo tải đọc/tạo đơn với mức đồng thời đã duyệt | Ghi p50/p95, tỷ lệ lỗi, tài nguyên; đánh giá so với ngưỡng đã chốt |

## Biên bản chạy test
Mỗi test ghi: phiên bản commit, môi trường, người chạy, ngày, dữ liệu test, thao tác, kết quả mong đợi, kết quả thực tế, Pass/Fail/Blocked/Not run, Issue và minh chứng. Không điền kết quả trước khi thực hiện.

## Điều kiện nghiệm thu
Luồng P0 và kiểm tra bảo mật cốt lõi đạt, lỗi trọng yếu được xử lý; P1 chưa đạt phải báo rõ. Chứng minh deploy, backup/restore và hiệu năng bằng minh chứng thật; đánh giá hạn chế/mở rộng trong chương 7–8.
