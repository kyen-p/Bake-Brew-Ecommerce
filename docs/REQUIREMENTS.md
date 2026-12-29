# Đặc tả yêu cầu hệ thống — dự thảo 1.0

Phạm vi chung đã trao đổi với Yến trong README; các mã, tiêu chí nghiệm thu và chi tiết dưới đây là đề xuất để cả nhóm rà soát. Căn cứ: báo cáo Bake & Brew V2 chương 1–5 và 12 yêu cầu trong đề bài. Không coi bất kỳ chức năng nào là đã hoàn thành.

## 1. Yêu cầu chức năng

Mức P0: ưu tiên hoàn thành bản tích hợp; P1: hoàn thiện trong phiên bản đầu sau P0; P2: mở rộng nếu đủ điều kiện. P0/P1 là lộ trình đề xuất, không thay thế yêu cầu đề bài.

| Mã | Chức năng | Ưu tiên | Nghiệm thu tối thiểu |
|---|---|---|---|
| FR01 | Đăng ký, đăng nhập, đăng xuất | P0 | Xác thực hợp lệ; sai thông tin bị từ chối; mật khẩu không lưu thô |
| FR02 | Tài khoản và địa chỉ | P0 | Khách chỉ quản lý thông tin của mình |
| FR03 | Danh mục, tìm kiếm/lọc | P0 | Hiển thị sản phẩm được bán và tìm được theo điều kiện |
| FR04 | Sản phẩm, combo, hướng dẫn | P0 | Hiển thị giá, quy cách, thông tin cần thiết, thành phần combo |
| FR05 | Giỏ hàng | P0 | Thêm/sửa/xóa, tính tổng, không giữ tồn khi thêm giỏ |
| FR06 | Đặt hàng | P0 | Xác minh giá/tồn/địa chỉ/phí trên server; giữ tồn một lần; lưu đơn |
| FR07 | COD và VietQR | P0 | Ghi phương thức và trạng thái; VietQR không tự chuyển đã trả |
| FR08 | Lịch sử, theo dõi đơn | P0 | Chỉ truy cập đơn của chính khách, trạng thái nhất quán |
| FR09 | Hủy/đổi trả | P1 | Có yêu cầu, lý do và quyết định theo điều kiện đã duyệt |
| FR10 | Quản trị tài khoản/phân quyền | P0 | Cấm tác vụ trái quyền, kể cả truy cập URL trực tiếp |
| FR11 | Quản lý sản phẩm, danh mục, combo | P0 | Tạo/sửa/ngừng bán, không làm sai đơn cũ |
| FR12 | Quản lý nhà cung cấp | P1 | Có thông tin nguồn nhập và liên kết lô |
| FR13 | Nhập kho và lô hàng | P0 | Lưu số lô, ngày nhập, hạn dùng, chất lượng; không bán hàng không đạt |
| FR14 | FEFO, giữ và xuất tồn | P0 | Không bán vượt khả dụng; xuất lô phù hợp; hủy trước xuất không cộng tồn vật lý |
| FR15 | Tồn combo | P0 | Tính theo định mức SKU thành phần; không tạo tồn riêng |
| FR16 | Quản trị khách hàng | P1 | Chỉ người có quyền xem dữ liệu cần thiết |
| FR17 | Quản lý đơn và vận đơn | P0 | Trạng thái hợp lệ, mã vận đơn/phí, hỗ trợ giao thất bại |
| FR18 | Xác minh/đối soát thanh toán | P0 | Đối chiếu giao dịch hoặc COD thu hộ và thực nhận; lưu dấu vết |
| FR19 | Đổi trả và hoàn tiền | P1 | Kiểm tra hàng hoàn, lý do, số tiền, trạng thái; không nhập bán tự động |
| FR20 | Báo cáo cơ bản | P1 | Thống kê đơn, tồn, doanh thu theo định nghĩa được chốt |
| FR21 | Truy xuất và thu hồi lô | P1 | Xác định lô liên quan đơn hàng, cách ly và không bán |
| FR22 | Tự động VietQR/GHN | P2 | Chỉ triển khai khi có API, chi phí và môi trường thử nghiệm phù hợp |

## 2. Yêu cầu phi chức năng

| Mã | Yêu cầu | Cách chứng minh |
| --- | --- | --- |
| NFR01 | Bảo mật xác thực, phân quyền, dữ liệu cá nhân | Test truy cập trái quyền, băm mật khẩu, CSRF/XSS/SQLi cơ bản |
| NFR02 | Nhất quán dữ liệu | Test đồng thời giữ tồn, hủy, xuất, combo và đối soát |
| NFR03 | Khả dụng và giao diện responsive | Luồng mua hàng trên máy tính/điện thoại |
| NFR04 | Triển khai thực tế | URL demo chạy HTTPS, cấu hình public phù hợp, dữ liệu giả |
| NFR05 | Sao lưu/phục hồi | Lệnh hoặc quy trình + thực hiện phục hồi kiểm chứng |
| NFR06 | Giám sát | Theo dõi lỗi, HTTP, tài nguyên và nhật ký; không lộ dữ liệu |
| NFR07 | Hiệu năng/mở rộng | Kịch bản đo thời gian phản hồi, tỷ lệ lỗi; ngưỡng do nhóm duyệt |
| NFR08 | Khả năng bảo trì | README chạy được, cấu trúc chung, PR review, quy chuẩn |
| NFR09 | Công khai thông tin và quyền người tiêu dùng | Trang chính sách/điều kiện, rà soát đơn trước xác nhận; dữ liệu demo |

## 3. Điểm phải duyệt trước khi code liên quan

- Ma trận quyền: ai có quyền xác nhận thanh toán, xuất kho, hoàn tiền, thu hồi; cần tách nhiệm vụ đến mức nào.
- Định nghĩa từng trạng thái, mốc xác nhận đơn COD, thời hạn giữ hàng và thanh toán muộn.
- Lô được phép bán, ngưỡng cận hạn theo từng SKU, kiểm tra bảo quản Matcha Uji, chính sách hủy/đổi trả/hoàn tiền.
- Cách tính phí giao nhận, khuyến mãi, AOV và doanh thu; thiết lập phí mô phỏng, không tự nhận báo giá thật.
- Quy cách nhãn, giá tham chiếu, thông tin SKU cuối; không coi giá vốn mục tiêu là giá nhập thật.
- Phiên bản stack, môi trường hosting, sao lưu và ngưỡng hiệu năng.

## 4. Liên kết đề bài

| Yêu cầu thầy | Nơi đáp ứng dự kiến |
| --- | --- |
| 1. Nhu cầu/nghiệp vụ | Chương 1–5, BUSINESS_RULES |
| 2–4. Phân tích, thiết kế, CSDL, giao diện | USE_CASES, SYSTEM_DESIGN, DATABASE_DESIGN, UI_GUIDELINES, chương 6 |
| 5–7. Xây dựng chức năng, quản lý giao dịch, vận chuyển | FR01–FR22; code và demo |
| 8–12. Bảo mật, kiểm thử, triển khai, sao lưu/giám sát, hiệu năng/mở rộng/rủi ro | NFR; TEST_PLAN, chương 7–8 và minh chứng |

Đồ án chưa có kết quả thực tế tại thời điểm viết.
