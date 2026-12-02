# Rà soát giao diện với Unslop

Dùng khi giảm cảm giác template/AI ở giao diện Nhai/Belish đã có. Phương pháp tham khảo từ [unslop-anything](https://github.com/erkamyaman/unslop-anything), MIT, khảo sát 02/12/2026; hướng dẫn tích hợp này giữ mục đích và nhận diện đã chọn.

## Quyết định trước khi sửa

- Chọn 1–2 tác vụ chính và màn hình liên quan. Quan sát luồng chạy trước khi đọc detector để danh sách rule không thay thế đánh giá.
- Giao diện đã có bản sắc chỉ chỉnh nhẹ finding đã xác minh. Không đổi palette, typeface, route hay vị trí control quen thuộc để làm khác đi. Thiết kế lại diện rộng cần quyết định phạm vi riêng.
- Font viết tay, grid, tape vừa đủ, marker ngày và shadow cứng có thể là nhận diện được người dùng chọn. Không thay chúng bằng dashboard trắng/xám với một màu xanh.

## Chỉnh nhẹ tại nguồn

- Kiểm state trước: lỗi tải không thành danh sách rỗng; nhãn/số đúng dữ liệu; input/bản nháp giữ khi lỗi hoặc đổi panel.
- Xóa wrapper thừa trước khi thêm component/token. Hướng dẫn trong thẻ học dùng đoạn văn và spacing; giữ khung riêng cho vùng tương tác/media cần nhóm thật.
- Nhãn phụ sentence case, không mặc định uppercase + tracking. Không icon trong ô màu ở mọi dòng, không chấm màu cạnh trạng thái đã có chữ.
- Màu dành cho hành động, selected và trạng thái cần nhận biết. Viền panel trung tính, tránh cả khung đổi màu lặp lại badge trạng thái.
- Không scale card/thumbnail khi hover hoặc pulse nhãn để gây chú ý. Giữ spinner/progress khi xử lý, reduced-motion và focus.
- Empty state dùng nội dung cụ thể và hành động hữu ích, tránh khung lồng quanh icon. Không thêm lời cổ động/số liệu để lấp khoảng trống.

## Xác minh

So sánh cùng màn hình/dữ liệu/theme trước–sau. Kiểm desktop sáng/tối, sidebar mở/thu, nội dung dài và zoom 200% khi công cụ hỗ trợ. Build và test liên quan theo repo, không test tên class. Nếu có bản unslop-anything đi kèm, chạy `node <skill-dir>/scripts/detect.js <source> --json` trước/sau và kiểm từng hit trong scope; không cần thêm dependency web.

Custom listbox có keyboard/active option, backdrop modal có Escape, focus/reduced-motion từ CSS global có thể bị báo nhầm. Ghi lý do thay vì tắt cả rule hoặc sửa semantics đúng chỉ để đạt 0. Không tuyên bố performance tốt khi chưa profiling, hoặc accessibility toàn diện chỉ vì build/detector sạch. Ghi rõ trạng thái/kích thước chưa kiểm.
