# Phân công và kế hoạch 3 tuần — đề xuất

Nhóm 8 người có năng lực tương đương, dùng AI hỗ trợ, chưa có mã nguồn. Mốc tương đối từ sau buổi học 4 đến cuối tuần 7 và vài ngày dự phòng. Chưa có tên, hạn lịch chính xác hay xác nhận từng người; không dùng bảng này thay bảng tỷ lệ tham gia thực tế.

| Cặp | Thành viên quy ước | Phạm vi đề xuất | Kết quả nghiệm thu |
| --- | --- | --- | --- |
| 1 | TV1 | Auth, tài khoản, phiên; phối hợp khung giao diện và quyền với TV8 | FR01–02; truy cập đúng quyền |
| 1 | TV2 | Trang chủ, danh mục, tìm/lọc, chi tiết sản phẩm/combo | FR03–04; dữ liệu từ DB |
| 2 | TV3 | Giỏ hàng, checkout, tạo đơn | FR05–06; giữ tồn qua service chung |
| 2 | TV4 | COD/VietQR, xác minh, đối soát, hoàn tiền | FR07, FR18–19 (phần thanh toán) |
| 3 | TV5 | Nhập lô, FEFO, tồn khả dụng, tồn combo | FR12–15, FR21 phối hợp; không oversell |
| 3 | TV6 | Đơn, hủy/đổi trả, vận đơn, theo dõi, hàng hoàn | FR08–09, FR17, FR19 (phần vận hành) |
| 4 | TV7 | CRUD quản trị, nhà cung cấp/khách, thống kê | FR11–12, FR16, FR20 phối hợp TV5 |
| 4 | TV8 | Khung kỹ thuật, quyền kỹ thuật, tích hợp, triển khai, backup/monitoring | FR10, NFR; phối hợp TV1 và toàn nhóm |

Mỗi TV có code/test và minh chứng riêng; kiểm thử tích hợp/viết báo cáo là trách nhiệm chung. Cặp 4 có nhiều việc giai đoạn cuối: chia người hỗ trợ, không giao toàn bộ QA một người. Đây là gợi ý, không phải phân công chính thức.

## Tiến độ
| Thời điểm | Công việc | Mốc đạt |
| --- | --- | --- |
| Tuần 5 ngày 1–3 | Duyệt phạm vi, BR, quyền, trạng thái, ERD, giao diện, phiên bản môi trường, phân công | Chốt hợp đồng tích hợp, repository/Issues |
| Tuần 5 ngày 4–7 | Khung MVC, DB/seed, auth, layout, khởi động module | Mọi TV chạy chung một dự án, có demo nền |
| Tuần 6 | Lập trình song song, PR nhỏ, tích hợp liên tục | Một luồng hoàn chỉnh khách đặt → giữ kho → thanh toán → xuất/giao → đối soát |
| Tuần 7 | Hoàn thiện P1, kiểm thử, bảo mật, triển khai, backup/restore, đo tải, báo cáo | Website demo thật, bằng chứng kết quả, sửa lỗi trọng yếu |
| Sau tuần 7 | Buffer vài ngày, slide, demo, đóng gói | File ZIP source code + báo cáo Word + trình chiếu theo đề bài |

Ưu tiên luồng P0 trước khi mở rộng; P2 chỉ khi đủ điều kiện. Không đặt tính năng đã hứa thành Done nếu chưa kiểm chứng.

## Mẫu Issue
- Mã FR/UC:
- Mô tả:
- Thành viên / reviewer:
- Đầu vào & phụ thuộc:
- Phạm vi file được sửa:
- Tiêu chí nghiệm thu:
- Hạn:
- PR & test minh chứng:

## Phối hợp
Mỗi ngày cập nhật Projects, báo blocker; cuối tuần demo. Tất cả đọc tài liệu và tự kiểm tra code AI. Bảng tỷ lệ tham gia trong báo cáo ghi theo đóng góp thực tế, không dùng 12,5% vốn giả định.
