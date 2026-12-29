# Use Case và phân quyền — dự thảo 1.0

Tác nhân mô hình hóa dựa trên phân công nghiệp vụ tại mục 2.7 và chương 5 báo cáo. Đây là ma trận đề xuất, chưa phải phân quyền cuối cùng.

| Tác nhân | Nhóm tác vụ đề xuất |
| --- | --- |
| Khách vãng lai | Xem/tìm sản phẩm; đăng ký, đăng nhập |
| Khách hàng | Giỏ, đặt đơn, theo dõi đơn của mình, yêu cầu hủy/đổi trả |
| Marketing – Bán hàng | Nội dung/tư vấn, tiếp nhận đơn và phản hồi |
| Nguồn hàng – Vận hành | Sản phẩm/lô/kho, xuất hàng, vận đơn, kiểm tra hàng hoàn |
| Tài chính – Kế toán | Xác minh thanh toán, đối soát COD, hoàn tiền theo thẩm quyền |
| Giám đốc/quản trị nghiệp vụ | Điều phối, xem báo cáo, phê duyệt theo chính sách (chờ chốt) |
| Website – Công nghệ | Quản lý cấu hình và quyền kỹ thuật theo thẩm quyền; không mặc định có quyền mọi nghiệp vụ |

Không mặc định các vai trò trên tương ứng một-một với tài khoản thực tế hoặc 8 người góp vốn.

## Use Case chính
| UC | Tác nhân | Điều kiện trước | Kết quả mong đợi |
| --- | --- | --- | --- |
| UC01 Tài khoản | Khách | Thông tin hợp lệ | Xác thực/phiên truy cập đúng |
| UC02 Xem/tìm sản phẩm | Khách | Có sản phẩm đang bán | Thông tin đúng, bao gồm combo |
| UC03 Quản lý giỏ | Khách hàng | SKU có thể mua | Giỏ cập nhật, không giữ tồn |
| UC04 Đặt hàng | Khách hàng | Có giỏ, địa chỉ, lựa chọn phương thức | Đơn lưu, tổng chi phí được xác nhận, tồn được giữ |
| UC05 Xác nhận VietQR | Tài chính | Đơn chờ xác minh | Căn cứ giao dịch kiểm chứng, dấu vết xác minh |
| UC06 Xử lý COD | Vận hành, tài chính | Đơn COD | Theo dõi giao, thu hộ, tiền về tách biệt |
| UC07 Nhập lô | Vận hành | Nguồn cung/lô hợp lệ | Ghi nhận chất lượng và tồn phù hợp |
| UC08 Xuất kho FEFO | Vận hành | Đủ điều kiện xử lý đơn | Trừ tồn/liên kết lô, giải phóng phần giữ |
| UC09 Vận đơn | Vận hành | Đã chuẩn bị hàng | Mã vận đơn và trạng thái đúng |
| UC10 Hủy/đổi trả | Khách, bán hàng, vận hành | Theo chính sách đã duyệt | Ghi yêu cầu/kiểm tra; không tăng tồn sai |
| UC11 Hoàn tiền | Tài chính | Yêu cầu hợp lệ | Số tiền và trạng thái lưu, chống hoàn trùng |
| UC12 Thu hồi lô | Vận hành/người có thẩm quyền | Có thông tin lô lỗi | Cách ly, rà soát đơn liên quan |
| UC13 Quản trị dữ liệu | Người có quyền | Đã xác thực | Dữ liệu được cập nhật đúng quyền |
| UC14 Báo cáo | Người có quyền | Có dữ liệu | Số liệu nhất quán theo định nghĩa chốt |

## UC04 — Đặt hàng (luồng cơ sở)
1. Khách xem lại giỏ, thông tin giao, phí và phương thức thanh toán.
2. Hệ thống xác minh dữ liệu, tính lại giá, tổng hợp SKU của hàng lẻ và combo.
3. Nếu đủ tồn khả dụng, tạo đơn và giữ tồn nhất quán; nếu thiếu, báo lỗi và không tạo/giữ một phần.
4. Ghi nhận phương thức COD/VietQR; với VietQR giữ trạng thái chờ xác minh.
5. Khách nhận xác nhận và xem được đơn của mình.
Ngoại lệ: dữ liệu không hợp lệ, giá thay đổi, thiếu tồn, gửi lặp, lỗi CSDL. Không tự chọn thời hạn giữ hoặc trạng thái cuối trước khi Q01/Q02/Q08 được duyệt.

## UC08 — Xuất kho FEFO (luồng cơ sở)
1. Kiểm tra quyền, đơn đủ điều kiện và phần tồn đã giữ.
2. Chọn lô đủ chất lượng và hạn theo FEFO, ghi số lượng xuất của từng lô.
3. Giảm tồn vật lý và phần giữ tương ứng trong giao dịch nhất quán; lưu lịch sử và liên kết với đơn.
4. Nếu không còn lô hợp lệ, chặn xuất, báo người phụ trách xử lý. Không tự quyết thay thế.
5. Chuyển sang bước giao nhận theo trạng thái đã duyệt.

Các UC còn lại cần đặc tả luồng thay thế/ngoại lệ sau khi duyệt quy tắc; không coi bảng này là toàn bộ Use Case chi tiết.
