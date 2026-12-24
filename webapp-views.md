# Đối chiếu và thiết kế màn hình

[Google Sheets mẫu](https://docs.google.com/spreadsheets/d/1ykNYsPfk3Q_k8Lgu84C2xnCAwWpkOiszORKa1M0kMlo/edit) · [Bản xem thử](views.html)

Đối chiếu theo tên tab và tiêu đề các vùng đầu bảng. Chưa kiểm định công thức lương hoặc quỹ. Hai tab Bắt đầu ở đây và Hướng dẫn sử dụng có thể gộp vào trợ giúp.

| Tab mẫu | Khác biệt với workflow hiện có | Màn hình và dữ liệu đề xuất |
|---|---|---|
| Tổng quan, Báo cáo tháng | Mẫu nhấn mạnh ca dạy, tập thử và chi theo nhóm | Tổng quan có bộ lọc kỳ, loại gói. Báo cáo tháng mở từ cùng màn hình. Tách sức mua, tiền thực thu, hoàn và chi. Đếm khách duy nhất riêng với lượt |
| Lịch tuần, Lịch ca tập | Mẫu có lọc phòng và HLV, nhiều cột tên khách trong ca | Một lịch có chế độ tuần/ngày. Chọn ca mở danh sách khách, HLV dự kiến và thực dạy. Mỗi khách một booking, không giới hạn ba cột tên |
| Phòng, Danh mục lớp | Workflow thiếu phòng vật lý và tập thử | Cấu hình phòng theo cơ sở, sức chứa, trạng thái. Danh mục lớp có tập thử. Tách phòng, lớp và loại gói tùy chỉnh. Kiểm tra trùng phòng và giới hạn nhỏ hơn giữa sức chứa phòng và lớp |
| Điểm danh, Nhật ký điểm danh, Nhật ký trạng thái ca | Mẫu tách trạng thái ca và từng khách | Điểm danh trong chi tiết ca. Hủy cả ca khác một khách vắng. Tab lịch sử ghi người sửa, lý do, trước/sau và chênh lệch buổi. Không tính công HLV theo số khách |
| Khách hàng | Mẫu có HLV cố định, nguồn khách và thông tin gói trên cùng hàng | Hồ sơ khách có HLV phụ trách, nguồn, danh sách nhiều gói. Chọn gói để xem lịch sử buổi, bảo lưu, gia hạn, thu và hoàn |
| HLV | Có quyền dùng web app riêng với tình trạng làm việc | Nhân sự hiển thị email đăng nhập, vai trò, quyền truy cập và trạng thái làm việc độc lập |
| Sổ giao dịch | Mẫu gom thu chi, truy người bán và nguồn khách theo gói | Sổ chung lọc thu/hoàn/chi, hạng mục, phương thức, người bán, nguồn và quỹ. Bấm dòng mở chứng từ. Giữ đơn và thanh toán riêng |
| Cài đặt quỹ | Có tỷ lệ trích trên thu | MVP phân nhóm khoản chi theo quỹ. Tỷ lệ trích là đề xuất tùy chọn, chưa tự phân bổ. Phân biệt quỹ mục đích với tài khoản giữ tiền |
| Tính lương, Cài đặt lương | Mẫu dùng cấp bậc, hệ số, doanh số, khách tự mang về và ca thử | Công và lương hiển thị căn cứ theo HLV, nhập lương đã duyệt. Chưa dùng tỷ lệ mẫu để tính lương |
| Chưa thấy tab riêng trong mẫu | Code, bảo lưu, hoàn, đối soát và duyệt kỳ đã có trong workflow | Giữ thao tác tại đơn, gói, sổ giao dịch và Chốt kỳ. Kết thúc khi CEO duyệt |

## Bổ sung cho dev

- rooms(branch_id, name, capacity, active), class_types(name, is_trial, active). class_sessions tham chiếu room_id, class_type_id và planned_trainer_id. teaching_records lưu actual_trainer_id theo ca. Kiểm tra trùng phòng và HLV khi tạo hoặc đổi ca.
- customers có assigned_trainer_id và acquisition_source_id. orders lưu seller_id và nguồn tại thời điểm bán. Không cập nhật ngược đơn cũ khi hồ sơ đổi nguồn.
- expense_funds tách khỏi cash_accounts. expenses tham chiếu fund_id. Lọc báo cáo theo nguồn, người bán hoặc gói chỉ phân bổ khoản tiền có liên kết rõ ràng, tránh nhân đôi khoản thu nhiều gói.
- Tách quyền truy cập khỏi trạng thái nhân viên. Nhật ký ca và điểm danh dùng audit_logs theo loại đối tượng, ID, request_id, phiên bản và lý do. Chỉ ghi công một lần cho mỗi ca và HLV thực dạy.
- Cần chốt điều kiện tham gia tập thử, cách tính công ca thử và nguồn khách tự mang về. Giữ các quy tắc khóa kỳ, quyền và hoàn tiền trong workflow-dev.md.

Bản HTML minh họa cách xem số liệu và mở chi tiết bằng dữ liệu giả. Các nghiệp vụ ghi, phân quyền và kết nối dữ liệu nằm trong đặc tả.

