# Workflow web app quản lý và báo cáo phòng tập

## 1. Phạm vi đã xác nhận

- Triển khai một cơ sở, thiết kế dữ liệu để mở rộng nhiều cơ sở.
- Kết hợp nhiều lớp. “Loại phòng tập” được hiểu là loại gói, do admin tự tạo, ví dụ nhóm/đơn/thảm; không hard-code danh sách.
- Admin và người được cấp quyền thao tác trên web app, không nhập trực tiếp database.
- Hỗ trợ gói theo thời gian, theo buổi, bảo lưu và hoàn tiền.
- CEO ưu tiên tiền thực thu và báo cáo theo kỳ để theo dõi sức mua cập nhật.
- Áp dụng cơ chế mã code do admin tạo; người dùng được cấp quyền có thể thêm. Phạm vi “thêm” cần làm rõ ở mục 8.
- Chưa triển khai ngưỡng cảnh báo, thông báo tự động hoặc giao việc tự động trong giai đoạn này.

## 2. Workflow tổng thể

Admin cấu hình loại gói, gói bán, lớp, nhân sự và mã code → nhập khách → bán gói → áp dụng code hợp lệ → ghi nhận thu tiền → xác nhận/đối soát → kích hoạt gói → đặt lớp/check-in → ghi nhận sử dụng → xử lý bảo lưu/hoàn tiền nếu có → cập nhật dashboard → đối soát và chốt kỳ.

CEO vào dashboard → chọn khoảng thời gian/loại gói → xem tiền thu, sức mua và hoạt động lớp → mở danh sách nguồn để kiểm tra → quyết định điều hành. MVP không phụ thuộc cấu hình ngưỡng cảnh báo.

## 3. Luồng chi tiết và phản biện

### 3.1. Cấu hình gói và lớp

Tách ba khái niệm: loại gói do admin đặt tên; gói bán quy định giá và quyền sử dụng; lớp/ca là lịch phục vụ cụ thể. Đổi tên “thảm” không được tự thay đổi cách tính buổi hay sức chứa.

Gói bán gồm loại gói, giá, phương thức tính (thời gian/buổi), ngày kích hoạt, thời hạn, số buổi nếu có, lớp được sử dụng và chính sách bảo lưu/hoàn. Gói theo buổi có thể có hạn sử dụng; phải chốt gói kết thúc khi hết buổi hoặc hết hạn. Gói kết hợp cả hai điều kiện được biểu diễn bằng trường dữ liệu, không suy đoán từ tên loại gói.

Mỗi lớp có lịch, HLV, sức chứa và gói được phép tham gia. Kiểm tra trùng HLV, vượt sức chứa và quyền sử dụng khi đặt lịch. Chính sách giá/gói tạo phiên bản; giao dịch giữ bản chụp điều kiện lúc bán.

### 3.2. Bán gói, mã code và thu tiền

Tìm khách/kiểm tra trùng → tạo đơn → chọn gói → nhập/chọn code → hệ thống kiểm tra điều kiện và quyền → lưu giá cuối cùng cùng phiên bản code → ghi từng khoản thu → đối soát → kích hoạt theo quy tắc đã duyệt.

Phản biện: mã code chỉ là cách chọn chính sách, chưa đủ định nghĩa giảm giá, hoa hồng hay quy tắc hủy. Đề xuất tách loại code: giảm giá, nguồn bán/hoa hồng và chính sách nghiệp vụ nếu thực sự cần. Không dùng một ô code tự do để diễn giải mọi nghiệp vụ.

Code có mã duy nhất, loại tác động, giá trị/cách tính, thời gian hiệu lực, phạm vi gói/cơ sở, điều kiện, giới hạn sử dụng và trạng thái. Quy định rõ có cộng dồn không, cách làm tròn và thứ tự tính; giá cuối không âm. Mặc định đề xuất chỉ một code giảm giá/đơn, chờ xác nhận.

Tách quyền tạo/sửa code, áp dụng code và duyệt ngoại lệ. Admin có toàn quyền; quyền của người được cấp chỉ có hiệu lực trong phạm vi đã giao. Code đã dùng được vô hiệu hóa hoặc tạo phiên bản mới, không sửa ngược lịch sử. Giới hạn lượt dùng phải được kiểm tra khi ghi giao dịch để tránh hai người dùng vượt hạn đồng thời.

Mỗi khoản thu có số tiền, ngày thực thu, phương thức, tài khoản/quỹ, tham chiếu và trạng thái. Một đơn nhiều khoản thu không tạo thêm đơn hay nhân đôi doanh số. Chưa xác nhận thì không cộng vào tiền thu đã xác nhận.

### 3.3. Đặt lớp và sử dụng gói

Đặt lịch → kiểm tra gói đang hoạt động, hạn và số buổi còn lại → giữ chỗ → check-in → xác nhận hoàn thành → ghi sự kiện sử dụng gói. Chọn một thời điểm trừ buổi duy nhất; đề xuất lúc hoàn thành, đồng thời giữ quyền sử dụng cho lượt đã đặt để tránh đặt vượt số buổi còn lại.

Hủy/no-show có trạng thái riêng, áp dụng chính sách phiên bản tương ứng. Check-in không đồng nghĩa hoàn thành buổi. Chỉnh lỗi phải tạo điều chỉnh có lý do, không xóa dấu vết. Báo cáo tách khách duy nhất, lượt vào và buổi hoàn thành.

### 3.4. Bảo lưu

Chọn gói → nhập ngày bắt đầu/kết thúc và lý do → kiểm tra điều kiện → duyệt theo quyền → ghi khoảng bảo lưu → chặn đặt/sử dụng trong thời gian bảo lưu → kích hoạt lại.

Phải chốt có gia hạn ngày hết hạn theo số ngày bảo lưu hay không, giới hạn số lần/ngày bảo lưu, cách xử lý lịch đã đặt. Không tự hoàn số buổi đã sử dụng. Khoảng bảo lưu không được chồng nhau; kết thúc sớm phải lưu điều chỉnh. Quy ước ngày bắt đầu/kết thúc phải thống nhất để tránh cộng lệch một ngày.

### 3.5. Hoàn tiền

Chọn đơn/gói và khoản thu gốc → nhập số tiền, lý do, cách xử lý quyền tập còn lại → tính số tiền đủ điều kiện → người có quyền duyệt → thực hiện chi hoàn → xác nhận → cập nhật tiền thu ròng và trạng thái gói.

Tổng hoàn đã xác nhận cộng khoản hoàn đang giữ chỗ không vượt số tiền đã thu còn có thể hoàn. Hoàn thất bại giải phóng khoản giữ chỗ. Hoàn tiền và chấm dứt gói là hai tác động cần xác nhận rõ; không mặc định mọi hoàn một phần đều hủy cả gói. Không xóa khoản thu gốc; điều chỉnh hoa hồng liên quan nếu có.

### 3.6. Chi phí, nhân sự và chốt kỳ

Chi phí: nhập chứng từ → phân loại → duyệt → thanh toán → đối soát. Tách ngày phát sinh, kỳ chi phí và ngày chi tiền. Thuê nhà/điện nước, marketing, vật tư, công cụ và thiết bị có nhóm riêng; tính cố định/biến đổi là chiều phân loại khác.

Nhân sự: hồ sơ, vai trò, lịch làm/HLV, chính sách lương có ngày hiệu lực. MVP cho nhập bảng lương tổng đã duyệt; tự động tính lương/hoa hồng sau khi chốt công thức và căn cứ tính. Không cộng trùng chi phí lương và thanh toán lương.

Cuối ngày đối soát thu/chi và buổi tập; cuối kỳ duyệt chốt. Dashboard phân biệt tạm tính và đã đối soát. Điều chỉnh sau chốt có người duyệt và nhật ký, không sửa âm thầm số kỳ cũ.

## 4. Dashboard CEO và cách hiểu “theo kỳ”

Phản biện quan trọng: sức mua theo kỳ khác doanh thu phân bổ theo thời gian phục vụ. MVP đưa cả tiền thu và sức mua theo ngày/tuần/tháng vào ngay; doanh thu phân bổ chỉ bổ sung khi chính sách đã chốt.

| Nhóm | Chỉ số và ý nghĩa |
|---|---|
| Tiền thực thu | Tổng khoản thu đã xác nhận theo ngày thực thu; hoàn đã xác nhận theo ngày hoàn; tiền thu ròng = thu − hoàn |
| Dòng tiền | Tiền thu ròng − tiền chi vận hành; khoản hoàn không bị trừ thêm lần nữa trong chi vận hành |
| Sức mua | Giá trị đơn bán được xác nhận sau giảm giá, số đơn, số khách mua duy nhất, số gói bán; theo ngày xác nhận đơn |
| Giá trị đơn bình quân | Giá trị đơn hợp lệ / số đơn hợp lệ trong cùng kỳ |
| Công nợ | Số còn phải thu theo đơn, sau điều chỉnh hợp lệ; không tự coi hoàn tiền là khách nợ lại |
| Khách/gói | Khách có gói hiệu lực, gói đang bảo lưu, gói hết hạn/hết buổi; ngày hết hạn và số buổi còn lại |
| Vận hành | Số lớp, số lượt đặt, khách check-in duy nhất, buổi hoàn thành, hủy/no-show, sử dụng sức chứa |

Ví dụ: đơn 6 triệu được xác nhận tháng 1, thu 2 triệu tháng 1 và 4 triệu tháng 2. Sức mua tháng 1 là 6 triệu; tiền thu là 2 triệu và 4 triệu theo hai tháng. Nếu hoàn 1 triệu tháng 3, tiền thu ròng tháng 3 giảm 1 triệu; báo cáo điều chỉnh bán hàng liên kết về đơn gốc và cho xem riêng, không âm thầm đổi số kỳ đã chốt.

Bộ lọc: khoảng ngày, loại gói, gói bán, lớp và người bán nếu có. Một cơ sở thì ẩn bộ chọn cơ sở; mở rộng mới hiện. So sánh kỳ trước tương đương; kỳ đang chạy so cùng số ngày và ghi rõ mốc dữ liệu. Chưa thiết lập mục tiêu/ngưỡng thì không hiển thị đánh giá đạt/kém hoặc màu cảnh báo theo ngưỡng ngầm.

Mọi KPI truy được về giao dịch nguồn, có thời điểm cập nhật cuối. “Thời gian thực” là cập nhật sau khi giao dịch được lưu/xác nhận, không có nghĩa tự nhận tiền ngân hàng nếu chưa tích hợp. Lỗi tải phải hiển thị trạng thái dữ liệu cũ, không hiển thị số 0 thay thế.

## 5. Lựa chọn nơi lưu dữ liệu

Tạm hiểu “gg” là Google Sheets; cần xác nhận nếu đang chỉ dịch vụ Google khác.

| Phương án | Đánh giá cho nhu cầu này |
|---|---|
| Google Sheets + backend API | Hợp thử nghiệm ít người dùng. Web app gửi yêu cầu đến backend; backend kiểm tra quyền và ghi Sheets, không chia sẻ sheet nguồn cho người nhập. Phải tự xử lý ghi đồng thời, liên kết dữ liệu, chống trùng và nhật ký; Sheets API có quota theo phút và yêu cầu xử lý retry |
| Supabase | Đề xuất làm nguồn dữ liệu chính: mô hình quan hệ phù hợp đơn–thu–hoàn–gói–buổi; dùng giao dịch database cho các thao tác cần đồng bộ, Auth và RLS cho quyền theo người dùng/cơ sở |
| PostgreSQL quản lý + backend riêng | Phương án thêm nếu muốn chủ động backend/nhà cung cấp; đổi lại cần tự tích hợp đăng nhập, quyền và vận hành nhiều hơn |

Khuyến nghị: Supabase làm nguồn chính, Google Sheets là nơi xuất báo cáo nếu cần. Không ghi song song hai nguồn chính trong MVP. Nếu ngân sách chỉ cho phép thử nghiệm Sheets, giữ cùng mã định danh và hợp đồng API để có thể chuyển dữ liệu sau; không xây hai backend đầy đủ ngay.

Admin luôn nhập qua web app. Các thao tác tiền, code, giữ/trừ buổi đi qua API hoặc hàm database có kiểm tra quyền và tính nguyên tử. Không đặt khóa đặc quyền Supabase hay thông tin truy cập Google ở trình duyệt. RLS bảo vệ dữ liệu theo quyền thực tế, không chỉ ẩn nút trên giao diện.

Nguồn kỹ thuật: [Supabase RLS](https://supabase.com/docs/guides/database/postgres/row-level-security), [Google Sheets API limits](https://developers.google.com/workspace/sheets/api/limits).

## 6. Dữ liệu và khả năng mở rộng

Bảng chính: cơ sở, người dùng/quyền theo cơ sở, nhân viên, khách, loại gói, gói bán/phiên bản, quyền sử dụng gói, lớp/ca, đơn/chi tiết, khoản thu, hoàn tiền, lịch đặt, sự kiện sử dụng, bảo lưu, code/phiên bản/lượt áp dụng, chi phí/thanh toán, bảng lương và nhật ký.

Tạo một cơ sở mặc định ngay từ đầu. Giao dịch, lớp và gói khách có branch_id; danh mục có phạm vi áp dụng rõ ràng. Khách có thể là hồ sơ chung, quyền truy cập dựa trên quan hệ với cơ sở. Lưu riêng cơ sở bán và cơ sở phục vụ để mở rộng sau. MVP chưa hỗ trợ dùng chéo cơ sở, chuyển gói hoặc phân bổ doanh thu liên cơ sở.

Mọi nghiệp vụ có mã duy nhất, người thao tác, thời điểm và liên kết nguồn. Tiền dùng số thập phân chính xác; ngày theo múi giờ thống nhất. Ghi lặp cùng yêu cầu không tạo thêm giao dịch. Sao lưu cả database và chứng từ đính kèm, kiểm tra khôi phục.

## 7. MVP và nghiệm thu

MVP gồm cấu hình loại gói/lớp/code và quyền, khách, bán gói, thu/hoàn, bảo lưu, lịch/check-in, chi phí, nhập lương tổng, dashboard tiền thực thu và sức mua theo kỳ, đối soát, chốt kỳ và nhật ký. Không gồm ngưỡng cảnh báo, tự động giao việc, tính lương phức tạp, tích hợp ngân hàng và vận hành nhiều cơ sở.

Kiểm thử nghiệm thu:

- Một đơn thu nhiều lần, hoàn một phần, khác kỳ vẫn khớp báo cáo; gửi lặp không nhân đôi.
- Hai người cùng áp dụng code còn một lượt, đặt chỗ cuối hoặc sử dụng buổi cuối chỉ có số giao dịch hợp lệ được chấp nhận.
- Code hết hạn/sai quyền/sai gói bị từ chối; sửa code không đổi giá đơn cũ.
- Bảo lưu chặn sử dụng đúng ngày, xử lý lịch đã đặt và gia hạn theo chính sách; không làm mất lịch sử.
- Tổng hoàn không vượt tiền đủ điều kiện; hoàn lỗi không làm sai số dư hay trạng thái gói.
- Tiền đầu kỳ + thu − hoàn − chi vận hành khớp tiền cuối kỳ theo quỹ/tài khoản.
- Bộ dữ liệu ví dụ ở mục 4 cho đúng sức mua và tiền thu; KPI truy được nguồn.
- Loại gói admin tự thêm hoạt động được mà không sửa mã ứng dụng.
- Quyền tạo code và áp dụng code được kiểm tra riêng; tài khoản sai quyền không truy được dữ liệu bằng API.
- CEO xem tổng hợp → lọc → mở chi tiết → kiểm tra đối soát được trên bản mẫu.

## 8. Điểm còn cần chốt trước khi code

1. “Người được cấp quyền có quyền add” là được tạo code mới, áp dụng code có sẵn, hay cả hai? Code áp dụng cho giảm giá, hoa hồng hay những chính sách nào?
2. Chọn Supabase hay Google Sheets; ai phụ trách xác nhận tiền và đối soát? Admin nhập dữ liệu đã rõ, quyền duyệt cần tách cụ thể.
3. Quy tắc bảo lưu: giới hạn, gia hạn và lịch đã đặt; quy tắc hoàn: mức hoàn, phí và quyền tập còn lại.
4. Thời điểm kích hoạt gói, thời điểm trừ buổi, quy tắc hủy/no-show và điều kiện xác nhận đơn bán.

Đề xuất mặc định để dựng prototype: Supabase; code giảm giá không cộng dồn; số liệu tiền cập nhật khi xác nhận khoản thu; một cơ sở mặc định. Đây là đề xuất, chưa phải quyết định đã duyệt. Mục “7.” trong phản hồi người dùng chưa có nội dung, không suy diễn thêm yêu cầu.

