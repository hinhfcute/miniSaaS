# Repo quản lý phòng tập

## Đọc từ đâu?

1. Đọc [webapp-tree.md](webapp-tree.md) trước. Đây là tài liệu chuẩn về cấu trúc màn hình, dữ liệu và luồng vận hành mong muốn của web app.
2. Xem [workflow.md](workflow.md) nếu cần biết yêu cầu ban đầu. File này là ghi chú gốc, không phải đặc tả triển khai hiện hành; khi có khác biệt, dùng `webapp-tree.md` làm mốc đối chiếu.
3. Đọc [gas/README.md](gas/README.md) để biết cách cài đặt và giới hạn của bản Google Apps Script hiện có. Mã nằm trong [gas/Code.gs](gas/Code.gs), [gas/Index.html](gas/Index.html) và [gas/appsscript.json](gas/appsscript.json).

## Trạng thái repo

`gas/` là bản triển khai **một phần** của `webapp-tree.md`, chưa phải ứng dụng hoàn chỉnh theo toàn bộ luồng trong tài liệu. Đặc biệt, các quy tắc lương, phân quyền chi tiết, hoàn tiền, đặt lịch từ hồ sơ khách và chốt kỳ vẫn cần được hoàn thiện. Xem mục “Giới hạn của bản mã hiện tại” trong `gas/README.md` trước khi dùng dữ liệu thực.

Khi sửa nghiệp vụ, cập nhật `webapp-tree.md` trước rồi đối chiếu mã GAS và hướng dẫn cài đặt. Không suy ra rằng một màn hình hoặc thao tác đã hoạt động chỉ vì nó được mô tả trong sơ đồ.
