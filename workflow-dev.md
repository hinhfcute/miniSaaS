# Workflow triển khai — dành cho dev

## 1. Phạm vi và nguồn yêu cầu

Bản nghiệp vụ: [workflow-business.md](workflow-business.md). Nội dung gốc của người dùng giữ tại workflow.md; phân tích tại analytics.md.

MVP: một cơ sở, web app nhập liệu, nhiều lớp và loại gói tùy chỉnh, bán gói theo thời gian/buổi, thu/hoàn, bảo lưu, chi phí, công HLV, nhập lương đã duyệt, báo cáo và chốt kỳ. Chưa triển khai kế hoạch kỳ sau, ngưỡng cảnh báo, tồn kho, mua sắm đầy đủ, tính lương tự động, phân bổ doanh thu hay lợi nhuận tự động.

Backend chưa được chọn. Khuyến nghị Supabase; Google Sheets là lựa chọn thay thế cần xác nhận. Không triển khai hai nguồn dữ liệu chính đồng thời. Các trạng thái dưới đây là thiết kế đề xuất; chính sách còn mở ở mục 8 không được âm thầm hard-code.

## 2. Pipeline và trạng thái kỳ

`OPEN → COLLECTING → INPUT_REVIEW → CALCULATING → CEO_REVIEW → CLOSED`

- OPEN: ghi nghiệp vụ và cập nhật báo cáo tạm tính liên tục.
- COLLECTING: gom dữ liệu theo ngày nghiệp vụ và phạm vi cơ sở/kỳ; lập danh sách thiếu/trùng/lệch.
- INPUT_REVIEW: từng nhóm xác nhận đầu vào; đối soát tiền độc lập với xác nhận nghiệp vụ.
- CALCULATING: tính chỉ số từ đầu vào đã xác nhận, lưu phiên bản kết quả.
- CEO_REVIEW: CEO duyệt hoặc trả lại bước liên quan kèm lý do.
- CLOSED: khóa chỉnh sửa trực tiếp dữ liệu thuộc kỳ. Điều chỉnh qua chứng từ liên kết, quyền duyệt và phiên bản báo cáo mới.

Dữ liệu thay đổi trước chốt phải vô hiệu xác nhận/kết quả phụ thuộc và yêu cầu xác nhận lại. Chỉ cho chốt khi đủ xác nhận bắt buộc, không còn lỗi chặn và kết quả khớp phiên bản đầu vào. Đề xuất không mở khóa trực tiếp kỳ đã chốt; quy tắc hạch toán điều chỉnh kỳ cũ cần chủ nghiệp vụ duyệt.

## 3. Mô hình dữ liệu tối thiểu

| Nhóm | Thực thể chính |
|---|---|
| Tổ chức/quyền | branches, users, branch_memberships, permissions, employees |
| Khách/gói | customers, customer_branches, package_types, package_versions, entitlements |
| Bán hàng | orders, order_items, code_versions, code_redemptions, order_adjustments |
| Tiền | payments, refunds, cash_accounts, expense_payments, reconciliations |
| Vận hành | class_sessions, bookings, attendance, usage_events, freezes |
| Nhân sự | teaching_records, timesheet_confirmations, approved_payroll_entries |
| Chi phí | expenses, expense_acceptances, attachments |
| Chốt kỳ | reporting_periods, group_confirmations, report_versions, audit_logs |

Tiền dùng decimal hoặc số nguyên đơn vị tiền nhỏ nhất; không dùng float. Mỗi nghiệp vụ có ID, branch_id khi thuộc cơ sở, actor, thời điểm, ngày nghiệp vụ, trạng thái, version và liên kết nguồn. Tách ngày bán, ngày thu/chi và kỳ chi phí. Cấu hình múi giờ; API nhận mốc thời gian rõ ràng, lọc kỳ bằng khoảng đầu bao gồm/cuối không bao gồm.

Một branch mặc định; ẩn bộ chọn trên UI. Lưu cơ sở bán và phục vụ riêng; chưa cho dùng chéo cơ sở. Danh mục loại gói không chứa logic suy ra từ tên. Điều kiện giá/gói/code được snapshot khi bán. Loại gói đã dùng chỉ vô hiệu hóa, không xóa làm mất liên kết.

## 4. Hợp đồng thao tác nghiệp vụ

Các tên command dưới đây là hợp đồng logic, không bắt buộc cấu trúc URL. Mỗi command ghi dữ liệu nhận actor từ phiên đăng nhập, kiểm tra quyền/phạm vi phía server, version chống ghi đè, idempotency key và audit. Không tin giá cuối hoặc quyền do client gửi.

| Command | Kiểm tra và kết quả bắt buộc |
|---|---|
| ConfirmOrder | Khách/gói/code hợp lệ; server tính giá; lưu snapshot; ghi lượt dùng code và xác nhận đơn trong cùng transaction |
| ConfirmPayment | Khoản thu thuộc đơn, số tiền hợp lệ, quyền xác nhận; ghi một lần; cập nhật trạng thái thu riêng với trạng thái đơn |
| ActivateEntitlement | Kiểm tra điều kiện kích hoạt theo chính sách; lưu thời điểm/hạn/số buổi; không mặc định thu đủ nếu chưa chốt |
| BookClass | Kiểm tra gói tại thời gian lớp, bảo lưu, quyền lớp, chỗ, lịch HLV và số buổi khả dụng; giữ chỗ và quyền buổi nguyên tử |
| CompleteAttendance | Xác nhận người thực tế dạy, kết quả; chuyển quyền buổi đã giữ thành sử dụng một lần; tạo teaching_record liên kết |
| CancelOrNoShow | Áp dụng phiên bản chính sách; giải phóng hoặc tiêu thụ quyền buổi đúng một lần; ghi lý do |
| ApproveFreeze / Resume | Không chồng khoảng bảo lưu; xử lý lịch bị ảnh hưởng; cập nhật hạn theo chính sách; giữ lịch sử |
| ApproveRefund | Liên kết khoản thu gốc; giữ mức hoàn còn được phép; ghi quyết định xử lý quyền tập và điều chỉnh đơn riêng |
| ConfirmRefund / FailRefund | Xác nhận chi mới ảnh hưởng tiền; thất bại giải phóng phần giữ; không xóa khoản thu gốc |
| AcceptExpense / PayExpense | Xác nhận nhận hàng/hoàn tất việc khi áp dụng; duyệt và ghi từng thanh toán; phân biệt chi phí với tiền chi |
| ConfirmGroupInputs | Lưu nhóm, người xác nhận, kỳ và version đầu vào; thay đổi nguồn làm xác nhận hết hiệu lực |
| CalculatePeriod / ClosePeriod | Tính từ phiên bản nguồn xác định; kiểm tra đủ xác nhận; CEO duyệt đúng version; khóa kỳ nguyên tử |

Trạng thái tối thiểu: đơn draft/confirmed/cancelled; thu pending/confirmed/failed; hoàn requested/approved/confirmed/rejected/failed; đặt lớp booked/checked_in/completed/cancelled/no_show; bảo lưu requested/approved/rejected/ended/cancelled. Gói dùng các trạng thái pending/active/frozen/expired/exhausted/terminated; chuyển trạng thái dựa vào chính sách và ngày hiệu lực, không chỉ dựa tác vụ chạy đêm.

## 5. Toàn vẹn và phân quyền

- Unique trên mã code chuẩn hóa, idempotency key theo command/phạm vi, sự kiện sử dụng theo booking; một booking hợp lệ/khách/lớp.
- Chống đồng thời bằng transaction/khóa hoặc cập nhật có điều kiện cho chỗ cuối, buổi cuối, lượt code cuối và số tiền hoàn. Không dùng kiểm tra rồi ghi độc lập.
- Số hoàn đã xác nhận + đang giữ không vượt tiền còn được hoàn; hoàn không tự tạo lại công nợ. Điều chỉnh nghĩa vụ đơn là nghiệp vụ riêng.
- Quyền: manage_catalog, manage_codes, apply_codes, record_payment, confirm_payment, approve_refund, confirm_refund, approve_freeze, confirm_teaching, confirm_expense, reconcile, close_period. Admin gán quyền rõ ràng; không mặc định user được tạo code chỉ vì được áp dụng.
- CEO xem tổng hợp/duyệt chốt; HLV chỉ xem dữ liệu phục vụ lớp và xác nhận công; người phụ trách nhóm chỉ xác nhận phạm vi được giao.
- Nếu dùng Supabase: RLS theo membership và quyền; khóa đặc quyền chỉ phía server. Nếu Sheets: backend giữ credential và thực thi toàn bộ quyền, chống ghi đồng thời; không cấp quyền sheet nguồn cho người nhập.
- Giao dịch đã xác nhận dùng chứng từ đảo/điều chỉnh thay vì xóa. Sao lưu database và file, có kiểm tra khôi phục.

## 6. Dashboard và công thức

| Chỉ số | Nguồn/cách tính |
|---|---|
| Tổng thu | payments confirmed theo ngày thực thu |
| Tổng hoàn | refunds confirmed theo ngày chi hoàn |
| Thu ròng | Tổng thu − tổng hoàn |
| Dòng tiền vận hành | Thu ròng − expense_payments confirmed; loại hoàn khỏi expense_payments để không trừ hai lần |
| Sức mua | Tổng order_items sau giảm giá của đơn confirmed theo ngày xác nhận; điều chỉnh hiển thị riêng theo ngày hiệu lực |
| Phải thu | Nghĩa vụ thanh toán còn hiệu lực − khoản thu đã phân bổ còn hiệu lực; quy tắc điều chỉnh nghĩa vụ phải được duyệt |
| Phải trả | Chi phí/nghĩa vụ đã duyệt − thanh toán đã phân bổ, theo cùng phạm vi |
| Công HLV | teaching_records đã xác nhận, theo người thực tế dạy; không tính một booking thành nhiều công nếu không có quy tắc đồng giảng |
| Khách/lượt | COUNT DISTINCT khách check-in; lượt vào và buổi hoàn thành báo cáo riêng |

Dashboard live có updated_at và trạng thái đối soát; kỳ chốt dùng report_version. Bộ lọc khoảng ngày/loại gói/gói/lớp; kỳ đang chạy so cùng số ngày. Sau mutation xác nhận thành công phải làm mới dữ liệu liên quan; lỗi tải hiển thị lỗi/dữ liệu cũ, không thay bằng 0. Không có màu đánh giá dựa trên ngưỡng chưa cấu hình.

## 7. Nghiệm thu

1. Đơn 6 triệu tháng 1, thu 2 triệu tháng 1 và 4 triệu tháng 2: sức mua tháng 1 = 6 triệu; thu theo tháng = 2/4 triệu. Hoàn 1 triệu tháng 3 chỉ giảm tiền thu ròng tháng 3, liên kết điều chỉnh về đơn gốc.
2. Hai request đồng thời tranh chỗ/buổi/code cuối hoặc hoàn cùng khoản tiền không vượt giới hạn. Retry cùng key trả kết quả cũ, không nhân đôi.
3. Bảo lưu chặn đúng khoảng ngày và xử lý lịch đã đặt; kết thúc sớm không cộng hạn hai lần.
4. HLV xác nhận người thực tế dạy; sửa attendance làm xác nhận công/kết quả kỳ liên quan hết hiệu lực.
5. Chi phí phát sinh nhưng chưa trả xuất hiện ở phải trả, chưa vào tiền chi; thanh toán lương không cộng chi phí lương lần nữa.
6. CEO không chốt được khi thiếu xác nhận/version cũ; sau chốt không sửa trực tiếp; điều chỉnh giữ nguyên lịch sử.
7. Kiểm tra quyền qua API với tài khoản sai cơ sở/sai quyền; UI ẩn nút không được coi là kiểm tra đủ.
8. Tạo loại gói mới qua UI không cần sửa code; tổng dashboard khớp danh sách nguồn và đối soát quỹ.

## 8. Quyết định còn mở

- Chọn backend; phân công người nhập/xác nhận/đối soát theo nhóm.
- Code dùng cho giảm giá/hoa hồng/chính sách nào; user có quyền tạo hay áp dụng; cộng dồn và giới hạn ra sao.
- Kích hoạt gói khi nào; trừ buổi khi nào; chính sách hủy/no-show, bảo lưu, gia hạn và hoàn.
- Điều kiện đơn confirmed, nghĩa vụ sau hoàn và quy tắc ghi nhận điều chỉnh sau chốt.

Dev có thể dựng giao diện, schema và luồng draft trước; chưa bật giao dịch thật cho các nhánh thiếu chính sách. Tính lương, phân bổ doanh thu và lợi nhuận tự động là hạng mục sau khi có đặc tả công thức riêng.

## Màn hình web app

Xem [thiết kế màn hình và đối chiếu bảng mẫu](webapp-views.md) và [bản xem thử](views.html).

