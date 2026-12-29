# Quy tắc nghiệp vụ — dự thảo 1.0

Căn cứ báo cáo V2 chương 1–5. Các quy tắc nền dưới đây phản ánh báo cáo; tham số và chi tiết chuyển trạng thái chưa chốt không được tự ý triển khai thành chính sách.

| Mã | Quy tắc nền |
| --- | --- |
| BR01 | B2C tại TP.HCM; thực phẩm nguyên bao bì, không sang chiết, không hàng cần lạnh. |
| BR02 | Combo là tập SKU nguyên bao bì theo định mức; không có tồn kho vật lý riêng. |
| BR03 | Chỉ hàng đạt chất lượng và điều kiện hạn sử dụng mới khả dụng. Cách ly hàng nghi ngờ/hết hạn/hư hỏng. |
| BR04 | Giỏ không giữ tồn. Khi tạo đơn thành công, giữ số lượng để tránh bán vượt tồn. |
| BR05 | Tồn khả dụng = tồn vật lý đủ điều kiện bán − số lượng đã giữ. |
| BR06 | FEFO: chọn lô có hạn sử dụng gần nhất nhưng vẫn đủ điều kiện. Khi xuất thực tế, giảm tồn vật lý và phần giữ tương ứng. |
| BR07 | Hủy trước xuất chỉ giải phóng phần giữ. Hàng đã xuất chỉ nhập lại sau khi nhận và kiểm tra; hàng hoàn không tự trở lại khả dụng. |
| BR08 | Phân biệt trạng thái đơn, giao nhận, thanh toán và đối soát COD; giao thành công không tự chứng minh tiền COD đã về. |
| BR09 | VietQR chỉ hỗ trợ chuyển khoản; người có quyền xác minh số tiền, nội dung/mã tham chiếu và giao dịch thực nhận. Không chỉ dựa ảnh chụp. |
| BR10 | Đơn VietQR chưa trả có thời hạn giữ hàng; khi hết hạn/hủy hợp lệ giải phóng tồn và xử lý giao dịch muộn riêng. Chưa chốt thời hạn. |
| BR11 | Công khai sản phẩm, giá, phí và điều kiện trước khi khách xác nhận. Giá đơn được lưu lại để thay đổi giá sản phẩm không làm sai lịch sử. |
| BR12 | Giao thất bại và đổi trả sau nhận là hai nghiệp vụ khác nhau. Hoàn tiền một phần/toàn phần theo trường hợp hợp lệ, có dấu vết. |
| BR13 | Lưu nguồn cung, số lô, hạn dùng; khi thu hồi phải ngừng bán/cách ly, xác định các đơn liên quan. |
| BR14 | Không thu tiền thật hoặc dùng dữ liệu cá nhân thật trong demo. Đăng ký, thông báo, hóa đơn pháp lý là nghĩa vụ trước kinh doanh thật. |
| BR15 | Quyền thành viên góp vốn không đồng nghĩa quyền thao tác hệ thống; xác định quyền theo nhiệm vụ nghiệp vụ. |
| BR16 | Ghi nhật ký thay đổi quan trọng: tồn, đơn, thanh toán, hoàn tiền và phân quyền. |
| BR17 | Không mặc định nhà cung cấp, GHN hoặc ngân hàng đã ký hợp đồng; xác minh thủ công ưu tiên. |

## Đề xuất kỹ thuật để duyệt
- Khi đặt đơn có SKU lẻ đồng thời với cùng SKU trong combo, tổng hợp nhu cầu trước khi kiểm tra và giữ tồn; dùng transaction/khóa phù hợp để không vượt tồn. Combo khả dụng = min theo floor(tồn khả dụng thành phần / định mức).
- Giữ theo lô đủ điều kiện hoặc giữ theo SKU rồi phân lô lúc xuất là lựa chọn thiết kế còn phải thống nhất; phải chống bán vượt tồn và giữ dấu vết xuất theo lô.
- Chống thực hiện lặp đối với tạo đơn, xuất kho, hủy, xác nhận thanh toán, hoàn tiền. Không tự động chuyển trạng thái chỉ từ client.

## Chờ nhóm quyết định
| ID | Câu hỏi | Ảnh hưởng |
| --- | --- | --- |
| Q01 | Thời hạn giữ đơn VietQR? Xử lý trả tiền muộn/thừa/thiếu/trùng? | FR06–FR07, FR18 |
| Q02 | Đơn COD xác nhận ngay hay cần duyệt? Khi nào được hủy? | FR06, FR09, FR17 |
| Q03 | Cận hạn theo SKU, xuất lô, thay thế lô khi hết hạn? | FR13–FR15 |
| Q04 | Phí giao, khuyến mại và trường hợp miễn/đổi trả? | FR06, FR19, FR20 |
| Q05 | Ai được xác nhận/duyệt hoàn tiền, điều chỉnh kho, thu hồi? | FR10, FR14, FR19, FR21 |
| Q06 | Thống nhất AOV trước/sau ưu đãi, doanh thu, COD thực nhận? | FR20 |
| Q07 | SKU matcha và các sản phẩm có yêu cầu bảo quản chưa xác nhận? | FR03–FR04, FR13 |
| Q08 | Trạng thái cho đơn, thanh toán, giao nhận, đối soát và đổi trả? | FR06–FR19 |

Không đưa giá trị hoặc câu trả lời giả định của Q01–Q08 vào code/schema như quy tắc chính thức trước khi nhóm chốt.
