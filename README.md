# Bake & Brew — E-Commerce System

Bài tập lớn môn Thương mại điện tử — Trường Đại học Giao thông Vận tải TP. Hồ Chí Minh (UTH).

> Phiên bản tài liệu khởi động 1.0 — 29/12/2026. Dự án đang ở giai đoạn chuẩn bị; chưa có website hoàn chỉnh, kết quả kiểm thử hoặc triển khai. Đây là các quyết định đã trao đổi với Yến, cần chia sẻ để cả nhóm xác nhận trước khi lập trình.

## 1. Giới thiệu dự án

Bake & Brew là dự án xây dựng hệ thống thương mại điện tử kinh doanh nguyên liệu làm bánh và pha chế theo mô hình B2C, được thực hiện trong khuôn khổ bài tập lớn môn Thương mại điện tử tại UTH.

Hệ thống hướng đến khách hàng cá nhân có nhu cầu làm bánh và pha chế tại nhà, tập trung vào sản phẩm nguyên liệu đóng gói sẵn và combo nguyên liệu theo công thức. Dự án do nhóm 8 sinh viên ngành Hệ thống thông tin quản lý thực hiện, nhằm ứng dụng kiến thức thương mại điện tử vào phân tích, thiết kế, phát triển, kiểm thử, triển khai và vận hành hệ thống.

Bake & Brew là mô hình kinh doanh mô phỏng phục vụ mục đích học tập, chưa phải doanh nghiệp đang hoạt động thương mại thực tế.

## 2. Mục tiêu và phạm vi hệ thống

- Website B2C phục vụ khách hàng cá nhân tại TP.HCM, thử nghiệm 12 SKU và 2 combo theo báo cáo chương 1–5 (danh mục còn cần kiểm tra giá, nguồn cung và bảo quản).
- Khách hàng: tài khoản, tìm kiếm/lọc, chi tiết sản phẩm và combo, giỏ hàng, đặt hàng, thanh toán, lịch sử đơn, theo dõi đơn, yêu cầu hủy/đổi trả theo điều kiện.
- Quản trị: tài khoản/phân quyền, danh mục/sản phẩm/combo, nhà cung cấp, khách hàng, tồn kho theo lô/hạn sử dụng, FEFO, đơn hàng, vận đơn, thanh toán/đối soát, đổi trả/hoàn tiền, thống kê cơ bản.
- Kỹ thuật: bảo mật, kiểm thử, triển khai trên môi trường thực tế, sao lưu/phục hồi, giám sát và đánh giá hiệu năng, rủi ro, mở rộng.
- COD và VietQR. Ưu tiên xác nhận VietQR thủ công dựa trên dữ liệu giao dịch kiểm chứng được; tự động hóa nếu đủ điều kiện.
- Ưu tiên quản lý vận đơn/trạng thái giao nhận thủ công; GHN là ứng viên dự kiến, tích hợp API nếu đủ điều kiện. Không mặc định có hợp đồng hay dịch vụ thật.
- Dữ liệu, đơn hàng và thanh toán phục vụ mô phỏng. Không yêu cầu tiền thật hoặc dữ liệu cá nhân thật. Nội dung công khai không gây hiểu nhầm rằng cửa hàng đã kinh doanh.
- Ngoài phạm vi phiên bản đầu: B2B, sàn nhiều người bán, ứng dụng di động riêng, tích điểm, chatbot AI, hóa đơn pháp lý, tích hợp nhiều hãng vận chuyển.
- Yêu cầu và các điểm chờ duyệt được quản lý trong [REQUIREMENTS](docs/REQUIREMENTS.md).

## 3. Công nghệ sử dụng

| Thành phần | Công nghệ |
| --- | --- |
| Giao diện | HTML5, CSS3, JavaScript, Bootstrap 5 |
| Máy chủ | PHP 8.x thuần, MVC tinh gọn (không Laravel) |
| CSDL | MariaDB, PDO và truy vấn tham số |
| Môi trường phát triển | XAMPP, VS Code |
| Quản lý mã nguồn | Git, GitHub; Issues và Projects dự kiến |

Kiến trúc đơn khối: một ứng dụng quản lý các nhóm chức năng liên quan, sử dụng một CSDL chung. Phiên bản PHP/MariaDB cụ thể, phiên bản Bootstrap, cấu hình máy chủ và URL triển khai cần thống nhất sau khi kiểm tra môi trường của nhóm.

## 4. Cấu trúc dự án dự kiến

```text
Bake-Brew-Ecommerce/
├── app/
│   ├── controllers/
│   ├── models/
│   ├── views/
│   ├── services/
│   └── core/
├── public/
│   ├── assets/
│   │   ├── css/
│   │   ├── js/
│   │   └── images/
│   └── index.php
├── config/
├── database/
│   ├── schema.sql
│   └── seed.sql
├── docs/
├── tests/
├── storage/
├── .env.example
├── .gitignore
└── README.md
```

Chỉ tạo các file code/SQL khi thiết kế được duyệt. Public là document root; app, config, database, storage và thông tin bí mật phải nằm ngoài vùng truy cập công khai. Controller điều phối, Model truy cập dữ liệu, Service xử lý nghiệp vụ nhiều bước, View hiển thị.

## 5. Quy trình làm việc nhóm

- `main`: bản ổn định dùng triển khai/nộp bài; `develop`: tích hợp; `feature/*`: chức năng; `fix/*`: sửa lỗi; `docs/*`: tài liệu.
- Không push trực tiếp vào main/develop sau khi khởi tạo. Từ develop mới nhất, tạo nhánh, làm việc đúng phạm vi, tự kiểm thử, commit/push, mở PR vào develop; ít nhất một thành viên khác review rồi mới merge. Release ổn định qua PR từ develop vào main.
- Ví dụ commit: `feat: add product search`, `fix: prevent overselling`, `docs: update requirements`, `test: add cancellation cases`.
- Issue ghi nhiệm vụ, người phụ trách, hạn, tiêu chí nghiệm thu và phụ thuộc; Projects gồm To do, In progress, In review, Done.
- Cập nhật tiến độ mỗi ngày; cuối tuần họp ngắn, demo và xử lý vướng mắc. Không mặc định thầy yêu cầu Jira hoặc báo cáo ngày/tuần riêng.
- Kiểm tra email Git đã xác minh trên tài khoản GitHub. Không sửa lịch sử chung để đổi tác giả commit.
- Quy trình nhánh là quy định nhóm; cấu hình bảo vệ nhánh và quyền truy cập cần được chủ repo kiểm tra.

## 6. Quy chuẩn phát triển mã nguồn

### Đặt tên và phối hợp
- Lớp PHP PascalCase; hàm/biến camelCase; tên bảng số nhiều và cột snake_case; thư mục chữ thường, CSS/JS kebab-case. Tên mã nguồn tiếng Anh, giao diện/tài liệu tiếng Việt.
- Dùng chung cấu trúc dữ liệu, giao diện, header/footer và thành phần dùng lại. Không tự ý thêm thư viện hoặc sửa file chung, schema, luồng nghiệp vụ khi chưa thống nhất.
- Dùng PDO prepared statements; khóa chính/ngoại và transaction phù hợp cho đặt hàng, giữ/xuất kho, hủy đơn và cập nhật thanh toán.
- Giao diện responsive, thông báo lỗi rõ ràng; theo tài liệu UI sau khi duyệt.

### Bảo mật
- Băm mật khẩu bằng password_hash, xác minh bằng password_verify; phân quyền và kiểm tra sở hữu dữ liệu phía server.
- Kiểm tra đầu vào, escape đầu ra, CSRF cho thao tác thay đổi dữ liệu, không tin giá/tổng tiền/quyền do client gửi.
- Không commit .env, thông tin kết nối, key, mật khẩu, log/backup chứa dữ liệu nhạy cảm. Không dùng dữ liệu cá nhân thật, giao dịch tiền thật để demo.

### Sử dụng AI hỗ trợ
Trước khi lập trình, đọc README, tài liệu nghiệp vụ, schema và các file liên quan. AI chỉ được sửa phạm vi nhiệm vụ; không tự quyết quy tắc chưa được chốt. Thành viên chịu trách nhiệm hiểu, kiểm tra, giải thích và bảo vệ code.

Mẫu yêu cầu:

> Bạn đang phát triển Bake & Brew. Đọc README.md, docs liên quan và CSDL hiện tại. Nhiệm vụ: [mô tả]. Phạm vi file: [danh sách]. Tuân thủ công nghệ, nghiệp vụ và quy chuẩn; không đổi schema/đụng phần khác khi chưa duyệt. Nếu thiếu thông tin, báo lại. Kiểm tra bảo mật, ngoại lệ, liệt kê file đã sửa, cách kiểm thử, hạn chế còn lại.

### Tiêu chí hoàn thành
- [ ] Đúng yêu cầu và dữ liệu chung.
- [ ] Giao diện theo thiết kế nếu có.
- [ ] Kiểm thử luồng chính, lỗi, phân quyền liên quan.
- [ ] Không làm hỏng chức năng khác.
- [ ] Có review và PR được merge vào develop.

## 7. Hướng dẫn cài đặt và chạy

**Chưa hoàn thiện.** Chưa có mã nguồn, schema hoặc môi trường chạy để xác nhận lệnh cài đặt. Khi xây dựng bộ khung, bổ sung phiên bản XAMPP/PHP/MariaDB, cấu hình public document root, cách nhập schema và dữ liệu mẫu, cấu hình môi trường, khởi chạy và kiểm thử. Không công bố mật khẩu hoặc API key thật.

## 8. Thành viên và phân công

Nhóm gồm 8 sinh viên. Chưa xác định danh sách tên, nhiệm vụ được cả nhóm duyệt và tỷ lệ tham gia thực tế. Xem [TASK_PLAN](docs/TASK_PLAN.md) để thảo luận phân công. Tỷ lệ tham gia làm đồ án không đồng nghĩa tỷ lệ vốn góp giả định.

## Tài liệu dự án

| Tài liệu | Trạng thái |
| --- | --- |
| [REQUIREMENTS](docs/REQUIREMENTS.md) | Dự thảo chi tiết; phạm vi tổng thể đã trao đổi |
| [BUSINESS_RULES](docs/BUSINESS_RULES.md) | Đối chiếu chương 1–5; chi tiết cần duyệt |
| [USE_CASES](docs/USE_CASES.md) | Dự thảo |
| [SYSTEM_DESIGN](docs/SYSTEM_DESIGN.md) | Khung đã trao đổi; thiết kế chi tiết dự thảo |
| [DATABASE_DESIGN](docs/DATABASE_DESIGN.md) | Mô hình logic dự thảo, chưa có SQL |
| [UI_GUIDELINES](docs/UI_GUIDELINES.md) | Dự thảo |
| [TASK_PLAN](docs/TASK_PLAN.md) | Đề xuất, chưa giao tên người |
| [TEST_PLAN](docs/TEST_PLAN.md) | Kế hoạch dự thảo; chưa chạy test |

Nguồn nghiệp vụ: báo cáo Bake & Brew V2 chương 1–5 và đề bài tập lớn TMĐT. Không chép toàn bộ báo cáo, danh sách sinh viên hay dữ liệu cá nhân vào repo công khai.
