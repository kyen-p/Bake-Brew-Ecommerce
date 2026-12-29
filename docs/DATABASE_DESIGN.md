# Thiết kế CSDL — mô hình logic dự thảo

Chưa có schema.sql. Bảng dưới đây là phương án để cả nhóm duyệt; không coi tên bảng/cột hay kiểu dữ liệu là hợp đồng chính thức trước khi chốt ERD, quyền và trạng thái.

| Nhóm | Thực thể dự kiến | Vai trò |
| --- | --- | --- |
| Tài khoản | users, roles, user_roles, addresses | Tài khoản, quyền, địa chỉ |
| Catalog | categories, products, combos, combo_items | SKU, combo và định mức thành phần |
| Nguồn cung | suppliers | Thông tin nhà cung cấp |
| Kho | inventory_batches, stock_reservations, stock_movements | Lô, giữ hàng và xuất/nhập/điều chỉnh |
| Giỏ | carts, cart_items | Hàng lẻ hoặc combo trong giỏ |
| Đơn | orders, order_items, order_item_components, order_item_batches | Lưu giá/định mức lịch sử và liên kết lô thực xuất |
| Thanh toán | payments, payment_events, cod_reconciliations | Phương thức, xác minh, đối soát |
| Giao nhận | shipments, shipment_events | Vận đơn, lịch sử giao |
| Đổi trả | return_requests, return_items, refunds | Yêu cầu, kết quả kiểm tra và hoàn tiền |
| Nhật ký | audit_logs | Dấu vết thao tác quan trọng |

## Sơ đồ quan hệ mức khái niệm

```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    USERS ||--o{ ADDRESSES : has
    CATEGORIES ||--o{ PRODUCTS : contains
    PRODUCTS ||--o{ COMBO_ITEMS : component
    COMBOS ||--o{ COMBO_ITEMS : contains
    SUPPLIERS ||--o{ INVENTORY_BATCHES : supplies
    PRODUCTS ||--o{ INVENTORY_BATCHES : stocked_as
    ORDERS ||--|{ ORDER_ITEMS : includes
    ORDER_ITEMS ||--o{ ORDER_ITEM_COMPONENTS : expands
    PRODUCTS ||--o{ ORDER_ITEM_COMPONENTS : sku
    ORDER_ITEM_COMPONENTS ||--o{ ORDER_ITEM_BATCHES : allocated
    INVENTORY_BATCHES ||--o{ ORDER_ITEM_BATCHES : actual_lot
    ORDERS ||--o{ STOCK_RESERVATIONS : reserves
    PRODUCTS ||--o{ STOCK_RESERVATIONS : sku
    INVENTORY_BATCHES ||--o{ STOCK_MOVEMENTS : movements
    ORDERS ||--o{ PAYMENTS : has
    ORDERS ||--o{ SHIPMENTS : has
    ORDERS ||--o{ RETURN_REQUESTS : requests
    RETURN_REQUESTS ||--o{ REFUNDS : may_refund
```

Đây là sơ đồ khái niệm trọng tâm, chưa biểu diễn mọi bảng/khóa/ràng buộc. Chi tiết giỏ, lịch sử trạng thái, role link và phân lô giữ tồn phải được hoàn thiện trước schema.

## Ràng buộc cần thiết kế
- Mã SKU và mã đơn định danh duy nhất; khóa ngoại nhất quán; mật khẩu hash, không lưu plaintext.
- Tiền sử dụng kiểu số chính xác, không float; số lượng không âm; định mức combo dương; đơn lưu giá/định mức tại thời điểm đặt.
- Không xóa cứng dữ liệu liên quan lịch sử đơn khi ngừng bán; áp dụng chính sách lưu trữ dữ liệu theo yêu cầu thực tế.
- Chọn cách giữ tồn theo SKU/lô sau Q03; kiểm tra/cập nhật transaction, không oversell; xuất lô theo FEFO và giữ liên kết thực xuất.
- Model trạng thái phải phân biệt đơn, giao, thanh toán, COD đối soát và đổi trả; không đặt enum chính thức trước Q08.
- Dấu vết thời điểm, actor, thay đổi quan trọng; không ghi mật khẩu/key/dữ liệu nhạy cảm vào log.

Sau khi duyệt: chốt ERD đầy đủ, data dictionary, index, constraints, transaction, tạo schema.sql và seed.sql gồm dữ liệu giả và danh mục SKU đã xác nhận. Không dùng dữ liệu nguồn chưa xác minh làm giao dịch thật.
