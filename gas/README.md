# Web app quản lý phòng tập trên Google Apps Script

Nguồn dữ liệu: [Spreadsheet 17 tab](https://docs.google.com/spreadsheets/d/1ykNYsPfk3Q_k8Lgu84C2xnCAwWpkOiszORKa1M0kMlo/edit).

## Cài đặt

1. Tạo một dự án Apps Script bằng tài khoản có quyền chỉnh sửa Spreadsheet.
2. Sao chép `Code.gs`, `Index.html`, `appsscript.json` vào dự án. Trong trình biên tập GAS, bật hiển thị tệp manifest nếu cần.
3. Chạy `setupApp()` một lần và cấp quyền. Hàm tạo các tab `APP_*` dành cho ứng dụng, giữ nguyên 17 tab nguồn. Email người chạy được ghi vào `APP_Staff` với vai trò `admin`.
4. Chạy `seedDemo10()` một lần để tạo đúng 10 khách `[DEMO]`, 10 gói và 10 khoản thu liên quan. Hàm kiểm tra dấu `demo` trước khi tạo lại.
5. Vào **Deploy → New deployment → Web app**. Chọn *Execute as me* và giới hạn truy cập theo nhu cầu. Thêm email và vai trò `admin`, `staff`, `coach` trong `APP_Staff`. Không mở cho người ngoài khi chưa hoàn thiện phân quyền chi tiết.

## Cấu trúc

Ứng dụng lưu dữ liệu ở các tab `APP_Customers`, `APP_Products`, `APP_Packages`, `APP_Sessions`, `APP_Bookings`, `APP_Transactions`, `APP_Staff`, `APP_Config`, `APP_Audit`, `APP_Periods`. Mã khách nằm trong khoảng 1–1000; mã giao dịch là chuỗi 6 ký tự gồm chữ và số. Các hàm ghi dùng `LockService` và khóa yêu cầu giao dịch.

## Giới hạn của bản mã hiện tại

- Đây là bộ mã nguồn để đưa lên GAS; chưa có deployment URL và các hàm `setupApp`, `seedDemo10` chưa được chạy trên Spreadsheet. Tài khoản Anh Nguyen hiện nhận lỗi 403 khi ghi vào Spreadsheet, nên người chạy hai hàm cần có quyền Editor.
- 17 tab nguồn được giữ nguyên nhưng chưa có chức năng nhập chuyển toàn bộ dữ liệu cũ sang các tab `APP_*`.
- Lương hiện là ước tính đơn giản. Bậc doanh số, mức dạy, công theo loại lớp, ngoại lệ, lương bán thời gian và duyệt chi vượt quỹ chưa được đưa vào phép tính.
- Quyền hiện theo vai trò chung. Quyền chi tiết theo cơ sở, tab và thao tác chưa được cấu hình.
- Google Sheets không có giao dịch nhiều tab nguyên tử. Khóa chung ngăn hai yêu cầu GAS ghi đồng thời, nhưng một lỗi giữa nhiều lần ghi vẫn có thể để lại dữ liệu dở dang. Cần đối soát `APP_Audit` khi xử lý lỗi.

Không dùng bản này để chốt lương hoặc sổ thực tế trước khi hoàn thiện các quy tắc trên và kiểm thử trên bản sao dữ liệu.
