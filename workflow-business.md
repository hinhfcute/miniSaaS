# Workflow nghiệp vụ — dành cho CEO và người vận hành

## Phạm vi

Một cơ sở, có thể mở rộng nhiều cơ sở. Admin nhập qua web app; tự tạo loại gói như nhóm/đơn/thảm. Hỗ trợ nhiều lớp, gói theo thời gian hoặc buổi, bảo lưu và hoàn tiền. Chưa có ngưỡng cảnh báo và kế hoạch kỳ sau.

## Luồng chính

**Ghi nhận hằng ngày → tổng hợp cuối kỳ → xác nhận dữ liệu đầu vào → tính toán kết quả → CEO duyệt/chốt kỳ.**

Dashboard cập nhật trong ngày; không phải đợi chốt kỳ mới xem được. Số chưa đối soát được ghi rõ là tạm tính.

| Giai đoạn | Khách hàng và kinh doanh | Nhân sự và tổ chức tập | Cơ sở vật chất | Tài chính / chủ phòng |
|---|---|---|---|---|
| 1. Ghi nhận hằng ngày | Khách, gói bán, giá thực bán, code, gia hạn, bảo lưu, hoàn/hủy | Lịch lớp, điểm danh, người thực tế dạy, buổi hoàn thành và công phát sinh | Chi phí vật tư, mua sắm, sửa chữa và chứng từ | Khoản thu/chi thực tế, khoản chưa thanh toán |
| 2. Tổng hợp cuối kỳ | Danh sách đơn, gói và điều chỉnh | Tổng buổi dạy và công từng người | Tổng chi phí theo nhóm; danh sách cần xác nhận đã nhận hàng/hoàn tất sửa | Gom dữ liệu, phát hiện thiếu, trùng và lệch |
| 3. Xác nhận đầu vào | Người phụ trách xác nhận giá bán và điều chỉnh | HLV xác nhận buổi/công; quản lý xử lý chênh lệch | Người phụ trách xác nhận hàng đã nhận/việc đã hoàn thành khi có | Đối chiếu tiền với sao kê/chứng từ; xác nhận dữ liệu đủ tính toán |
| 4. Tính toán kết quả | Tổng giá trị gói bán và sức mua theo kỳ | Tổng công; nhập lương đã duyệt trong MVP | Tổng chi phí phát sinh và số đã chi | Tổng thu, hoàn, chi, dòng tiền và khoản còn phải thu/trả |
| 5. Duyệt và chốt kỳ | Kiểm tra điều chỉnh liên quan bán hàng | Xác nhận số cuối cùng liên quan công/lương | Xác nhận chi phí cuối cùng | CEO xem kết quả, yêu cầu sửa hoặc duyệt chốt; lưu lịch sử |

## Các luồng kết nối

- **Bán gói:** Chọn khách → chọn gói → áp dụng code đúng quyền → xác nhận đơn → thu/xác nhận tiền → kích hoạt gói theo chính sách.
- **Tập luyện:** Gói hợp lệ → đặt lớp → kiểm tra chỗ, HLV và quyền tập → check-in → hoàn thành → cập nhật buổi đã dùng và công HLV.
- **Bảo lưu:** Yêu cầu → duyệt → tạm dừng quyền tập → điều chỉnh hạn theo chính sách → kích hoạt lại.
- **Hoàn tiền:** Chọn khoản thu gốc → kiểm tra mức được hoàn → duyệt → chi hoàn → xác nhận → cập nhật tiền và quyền tập còn lại.
- **Chi phí:** Nhập chứng từ → xác nhận hàng/việc khi có → duyệt → thanh toán → đối soát. Khoản chưa trả vẫn nằm trong danh sách phải trả.
- **Sai lệch:** Trả về người phụ trách → bổ sung/sửa có lý do → xác nhận lại → tính lại. Sau chốt phải có điều chỉnh được duyệt, không xóa lịch sử.

## CEO xem gì?

Tiền thực thu, tiền hoàn, tiền chi và dòng tiền; sức mua theo ngày/tuần/tháng; khoản phải thu/trả; khách và trạng thái gói; lớp, lượt tập và công HLV. Mỗi số mở được danh sách chi tiết.

Ví dụ: bán gói 6 triệu tháng 1, thu 2 triệu tháng 1 và 4 triệu tháng 2. Sức mua tháng 1 là 6 triệu; tiền thực thu hai tháng lần lượt là 2 triệu và 4 triệu.

Doanh thu phân bổ, lợi nhuận và tính lương tự động chỉ triển khai sau khi chốt công thức. MVP chưa gồm quản lý tồn kho hay quy trình mua sắm đầy đủ; chỉ ghi chi phí và xác nhận nhận hàng/hoàn tất công việc.

## Cần thống nhất trước khi triển khai

Quyền tạo/áp dụng code; điều kiện kích hoạt gói; cách trừ buổi và xử lý hủy/no-show; quy tắc bảo lưu/hoàn tiền; người xác nhận mỗi nhóm; nơi lưu dữ liệu (Google Sheets hoặc Supabase).

Đặc tả triển khai: [workflow-dev.md](workflow-dev.md). Phân tích lựa chọn: [analytics.md](analytics.md).

## Màn hình web app

Xem [thiết kế màn hình và đối chiếu bảng mẫu](webapp-views.md) và [bản xem thử](views.html).

