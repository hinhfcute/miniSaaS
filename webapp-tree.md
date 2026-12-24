# Sơ đồ web app phòng tập

Hai phiên bản dùng chung dữ liệu. Bản hằng ngày có 5 tab chính. Các cấp dưới mô tả thành phần của màn hình, dữ liệu và thao tác.

~~~text
PHÒNG TẬP
├── DEV
│   ├── Danh mục và phân quyền
│   ├── Lương thưởng
│   ├── Ngân sách
│   └── Phiên bản chính sách
└── HẰNG NGÀY
    ├── Tổng quan → Doanh thu tổng, theo HLV và thu chi
    ├── Lịch tập → Lịch ngày / tuần / tháng
    ├── Điểm danh KH → Chọn ngày → chọn ca → tick tên khách
    ├── Khách hàng → Hồ sơ / gói / xếp lịch / lịch sử
    └── Tài chính → Giao dịch / quỹ / lương / chốt kỳ
~~~

## 1. DEV · Cấu hình theo quyền

~~~text
DEV
├── Danh mục và phân quyền
│   ├── Cơ sở → mã, tên, giờ hoạt động
│   │   └── Phòng → mã phòng, tên, sức chứa, trạng thái, ghi chú
│   ├── Lớp → mã, tên, thời lượng, sức chứa, trạng thái
│   │   └── Loại → 1-1, 1-2, 1-3, tập thử, loại tự thêm
│   ├── Loại gói → mã duy nhất do Admin đặt, tên, trạng thái (VD NH = Nhóm, TH = Thảm)
│   │   └── Mã đã dùng giữ nguyên, ngừng sử dụng vẫn giữ lịch sử
│   ├── Gói bán → mã gói, mã loại gói, giá, thời hạn, số buổi, lớp được tập
│   │   ├── Sử dụng → kích hoạt, trừ buổi, hủy, vắng, bảo lưu, gia hạn, hoàn
│   │   └── Mã ưu đãi → giá trị, phạm vi, thời hạn, số lượt, quyền tạo và áp dụng
│   ├── Nhân sự → mã, tên, email, vai trò, trạng thái làm việc
│   │   └── Truy cập → cơ sở, tab, quyền xem / nhập / sửa / xác nhận / duyệt
│   └── Mã định danh → tự sinh duy nhất, giữ nguyên khi sửa hồ sơ
│       ├── Mã KH → số nguyên tuần tự từ 1 đến 1000, không tiền tố, không đệm số 0
│       │   ├── Hiển thị → 1, 2, 3, …, 998, 999, 1000
│       │   └── Dùng chung mã cho hồ sơ, gói, ca và giao dịch của khách
│       └── Mã giao dịch → đúng 6 ký tự ngẫu nhiên, có cả chữ A–Z và số 0–9
│           ├── Hiển thị → A7K2Q9, 3BC9DX, 0R4T8Z
│           └── Hoàn tiền → mã mới, tham chiếu mã thu gốc
├── Lương thưởng
│   ├── HLV → cấp bậc, lương cứng, hệ số công, giá ca thử, % khách tự mang về
│   │   ├── Bậc doanh số → từ / dưới, % hoa hồng bán
│   │   ├── Mức dạy → số ca hoàn thành trong tháng, gồm mọi loại lớp
│   │   ├── % dạy → tra theo cấp bậc × bậc doanh số × mức dạy
│   │   └── Loại lớp → tính công theo ca hoặc từng khách
│   ├── Bán thời gian → giờ hành chính / ngoài giờ, đơn giá từng khung
│   └── Ngoại lệ → % bán, % dạy riêng, thưởng, phạt, phụ cấp, lý do
├── Ngân sách
│   ├── Quỹ → tên, mục đích, tỷ lệ trích trên thu ròng đủ điều kiện
│   │   └── Kiểm tra → tổng tỷ lệ, phần chưa phân bổ, chi vượt quỹ
│   └── Hạng mục → thu / chi, quỹ tương ứng, phương thức thanh toán
└── Phiên bản chính sách → ngày hiệu lực, người sửa, lịch sử thay đổi
~~~

## 2. Hằng ngày · CEO và nhân viên theo quyền

DEV/Config quản lý cấu trúc, quy tắc và danh mục dùng chung. Admin có quyền sửa cấu hình, lưu phiên bản theo ngày hiệu lực. Daily cho phép nhập và chỉnh nghiệp vụ theo quyền trong phạm vi cấu hình. Hai giao diện dùng chung một nguồn dữ liệu. Giao dịch đã xác nhận hoặc kỳ đã chốt được điều chỉnh có lưu lịch sử.

~~~text
01 · TỔNG QUAN
├── Lọc thời gian chung → ngày, tuần, tháng, khoảng ngày tùy chọn
├── Doanh thu tổng → thu bán gói đã xác nhận trừ hoàn trong kỳ
│   └── Thẻ tổng tiền và biểu đồ theo thời gian
├── Doanh thu theo HLV → biểu đồ thanh, mỗi HLV một dòng
│   └── Tên HLV, tiền thu, hoàn, thu ròng theo người bán
└── Thu chi tài chính
    ├── Tổng thu mọi nguồn, hoàn, chi vận hành, dòng tiền ròng
    └── Biểu đồ thu và chi theo hạng mục

02 · LỊCH TẬP · Calendar
├── Lọc → khung thời gian, loại lớp, HLV đứng lớp
├── Thẻ ca → giờ bắt đầu–kết thúc, tên HLV, loại lớp, tên khách
├── Xếp lịch trực tiếp → chọn ô trống hoặc bấm + Tạo ca
│   ├── Chọn ngày, giờ bắt đầu/kết thúc, loại lớp, HLV và phòng nếu cần
│   ├── Tìm KH theo mã / tên / điện thoại → chọn gói hợp lệ của từng khách
│   ├── Kiểm tra trùng lịch HLV, phòng, KH, sức chứa, hạn và buổi khả dụng
│   └── Lưu ca và danh sách đặt cùng lúc → giữ chỗ → tự điền tab Điểm danh
└── Chọn ca → đổi giờ / HLV, thêm hoặc bỏ khách, hủy ca
    └── Kiểm tra lại trước khi lưu, cập nhật danh sách, trả chỗ khi hủy, lưu lịch sử

03 · ĐIỂM DANH KH · Chỉ một ngày
├── Chọn ngày → mặc định ngày hiện tại → HLV chọn ca của mình
├── Danh sách tự điền từ lịch → mỗi khách một ô tick cạnh họ tên
│   └── Tên trùng → hiện thêm mã KH để phân biệt
└── Tick khách có mặt → Lưu → mở lại ca thấy kết quả đã lưu
    ├── Chưa tick là chưa xác nhận, chỉ kết luận vắng khi kết thúc ca
    └── Lưu lại không trừ buổi hai lần. Sửa kết quả ghi người sửa và lý do

04 · KHÁCH HÀNG
├── + Khách mới → kiểm tra trùng → nhập hồ sơ → lưu và cấp mã KH → Bán gói
├── Khách cũ → mở hồ sơ → Bán gói / Gia hạn
│   ├── Chọn loại gói và gói bán từ Config → giá, số buổi, hạn tự điền
│   ├── Nhập người bán, nguồn khách, mã ưu đãi → xác nhận đơn và giá cuối
│   └── Thu ngay / thu một phần / chưa thu
│       ├── Có thu → ngày, số tiền, phương thức → xác nhận → tự ghi Sổ giao dịch
│       └── Còn nợ → Hồ sơ → Gói → Thu thêm, liên kết đơn cũ
├── Tìm → mã KH, họ tên, điện thoại
├── Lọc → HLV cố định, nguồn khách, loại gói, trạng thái KH / gói, hạn gói
├── Sắp xếp → mã KH, tên, ngày hết hạn, số buổi còn lại, công nợ
└── Hồ sơ → mã KH, tên, điện thoại, ngày sinh, HLV, trạng thái, ghi chú
    ├── Gói → mã, loại, giá, giá/buổi, ngày đầu/cuối, tổng/đã đi/còn lại
    │   ├── Bán / gia hạn → người bán, nguồn, code, thu tiền, bảo lưu, hoàn/hủy
    │   └── Chi tiết gói → ngày mua, người bán, giá sau giảm, đã thu, đã hoàn, còn phải thu
    │       └── Lịch sử → ngày, mã giao dịch, hình thức, số tiền, trạng thái
    ├── Lịch tập của khách → ngày, giờ, loại lớp, HLV, trạng thái đặt
    │   ├── + Xếp lịch → tự điền mã KH và họ tên, chọn gói hợp lệ
    │   │   ├── Ghép ca có sẵn → chọn ngày và ca còn chỗ phù hợp với gói
    │   │   ├── Tạo ca mới → chọn ngày, giờ, loại lớp, HLV và phòng nếu cần
    │   │   └── Lưu → cập nhật Calendar và danh sách điểm danh đúng ngày
    │   ├── Xem trên lịch → mở tab 02 đúng ngày, chọn sẵn ca vừa đặt
    │   └── Đổi / hủy chỗ → chỉ thay đổi lượt đặt của khách đang xem
    ├── Lịch sử tập → ngày, ca, HLV, kết quả điểm danh
    └── Lịch sử thanh toán → mở tab 05 theo mã KH và mã gói

05 · TÀI CHÍNH
├── + Ghi chi → tiền thuê, điện nước, quảng cáo, vật tư, lương hoặc chi khác
│   ├── Ngày, hạng mục, quỹ tự gợi ý, bên nhận, số tiền, chứng từ, ghi chú
│   └── Chưa trả → phải trả. Đã trả → chọn phương thức, xác nhận → ghi sổ một lần
├── + Thu khác → thuê phòng, workshop, thu khác → ngày, số tiền, hình thức, xác nhận
├── Thu gói tự chuyển từ tab 04. Hoàn tiền từ khoản thu gốc, không nhập lại doanh số
├── Sổ giao dịch
│   ├── Tìm → mã giao dịch, mã KH, mã gói, tên khách
│   ├── Lọc → kỳ, thu/chi/hoàn, hạng mục, quỹ, hình thức, người bán, nguồn, trạng thái
│   ├── Sắp xếp → ngày, mã giao dịch, mã KH, số tiền
│   └── Chi tiết → mã giao dịch, ngày, số tiền, chứng từ, ghi chú, đối soát
│       ├── Thu gói → mã KH, mã gói, đơn, người bán, nguồn khách
│       ├── Hoàn → mã KH, mã thu gốc, số đã hoàn, lý do, người duyệt
│       └── Chi → hạng mục, quỹ, bên nhận, mã KH nếu có liên quan
├── Quỹ
│   ├── Lọc → kỳ, quỹ, hạng mục, chưa gán quỹ, trạng thái duyệt
│   ├── Sắp xếp → % trích, tiền trích, đã chi, còn lại
│   └── Chi tiết → giao dịch nguồn, chi vượt quỹ, CEO duyệt và lưu lý do
├── Lương tháng
│   ├── Lọc → tháng, nhân sự, cấp bậc, loại hợp đồng, trạng thái chi trả
│   ├── Sắp xếp → tên, số ca, doanh số, tổng lương, còn phải trả
│   ├── HLV → công, doanh số, khách tự mang về, giá trị buổi máy, số ca, ca thử
│   │   └── Chi tiết → bậc, mức, tỷ lệ áp dụng, từng khoản lương và điều chỉnh
│   ├── Bán thời gian → giờ thường, ngoài giờ, thưởng / phụ cấp
│   └── Tổng hợp → phải trả, đã ghi chi, còn phải ghi chi, mã giao dịch chi
└── Chốt kỳ
    ├── Lọc → kỳ, nhóm nghiệp vụ, người xác nhận, trạng thái
    ├── Sắp xếp → kỳ, ngày cập nhật, trạng thái
    ├── Chi tiết kỳ → nhóm, số chứng từ, số lệch, người xác nhận, thời điểm
    │   └── Dòng lệch → mã tham chiếu, số ghi nhận, số đối chiếu, chênh lệch, lý do
    └── Đối soát → xác nhận từng nhóm → tính lại → CEO duyệt → khóa kỳ
~~~

## DEV · Thuật toán cấp mã

Dùng chung một dải mã toàn hệ thống. Mã nguồn từ Google Sheets được giữ riêng để truy vết. Mã giao dịch lưu kiểu chuỗi để giữ số 0 ở đầu.

1. Mã KH dùng bộ đếm khởi tạo bằng 0. Khóa bản ghi bộ đếm, tăng 1 và lưu khách trong cùng giao dịch dữ liệu. Ràng buộc duy nhất và giới hạn 1–1000. Không cấp lại mã của khách ngừng hoạt động. Đề xuất khi hết 1000 mã thì dừng cấp mới và báo quản trị mở rộng dải, không quay về 1.
2. Mỗi yêu cầu thu, chi, hoàn có khóa yêu cầu duy nhất. Gửi lại cùng yêu cầu trả về giao dịch đã lưu. Tạo mã bằng cách lấy ngẫu nhiên 6 ký tự từ A–Z và 0–9. Sinh lại nếu thiếu chữ hoặc thiếu số.
3. Ghi mã vào một sổ chung có ràng buộc UNIQUE trên mã giao dịch. Nếu xung đột mã, sinh lại và thử ghi tối đa 10 lần. Nếu trùng khóa yêu cầu thì trả giao dịch cũ. Nếu hết lượt hoặc có lỗi khác, hủy thao tác và báo lỗi. Chỉ cập nhật tiền một lần khi ghi thành công. Giữ mã kể cả khi hủy.
4. Nếu dùng Google Sheets, mọi lần ghi phải qua một dịch vụ duy nhất có khóa chung bao trùm bước kiểm tra và ghi. Đọc lại sổ trong khóa, kiểm tra cả mã lẫn khóa yêu cầu. Không cho ghi ngoài dịch vụ này.

Kiểm tra bằng các tình huống hai người cùng tạo khách, hai giao dịch sinh cùng mã, gửi lại một khoản thu, mã bắt đầu bằng 0 và khách thứ 1001.

## DEV · Mã ca và dữ liệu liên kết

- Tab 04 và tab 02 dùng chung ca và lượt đặt. Cả hai gọi cùng thao tác kiểm tra quyền, lịch trùng, sức chứa và gói trước khi lưu. Ghép vào ca có sẵn chỉ thêm lượt đặt, mỗi khách tối đa một lượt đặt còn hiệu lực trong ca.
- Sau khi lưu từ một trong hai tab, làm mới lịch cá nhân, Calendar và danh sách điểm danh ở cả ngày cũ và ngày mới nếu đổi ngày. Đổi chỗ thực hiện trong một giao dịch dữ liệu. Nếu ca mới hết chỗ, giữ nguyên lượt đặt cũ. Hủy chỗ cá nhân không hủy ca nhóm.

- Lưu ID ca nội bộ cố định cho cả lớp. Mỗi lượt đặt trong ca lưu mã ca tra cứu theo khách dạng IDKH-MãGói-NgàyTập. Ví dụ khách 12 mua gói NH12 thuộc loại NH, tập ngày 08/06/2026 có mã 12-NH12-20260608. Mã loại, mã gói bán và ID gói đã mua là ba trường riêng.
- Ca nhóm có nhiều mã tra cứu cùng trỏ về một ID ca. Nếu cùng khách và gói tập thêm lần nữa trong ngày, thêm hậu tố -2, -3 theo thứ tự cấp. Kiểm tra duy nhất khi ghi đồng thời. Đổi ngày tạo mã tra cứu mới, giữ mã cũ để truy vết. Không hiển thị mã trên thẻ lịch.
- Điểm danh gắn với lượt đặt, dùng mã KH thay vì tên để lưu. Hủy hoặc đổi lịch phải đồng bộ danh sách ngày tương ứng. Một ca nhóm chỉ tính một ca thực dạy.

## Quy ước Tổng quan

Đề xuất doanh thu tổng là thu ròng bán gói theo ngày thực thu và ngày hoàn đã xác nhận. Phân bổ theo người bán gốc, gồm cả khoản hoàn. Tách phần ngoài HLV hoặc chưa gán để đối chiếu tổng. Giá trị buổi thực dạy chỉ dùng ở bảng công và lương. Dòng tiền ròng bằng tổng thu mọi nguồn trừ hoàn và chi thực trả, không trừ hoàn hai lần. Chi tiết gói nằm tại tab 04.

## Quy tắc đã duyệt

1. Hoa hồng bán tính trên tiền thực thu đã xác nhận. Giữ riêng giá trị đơn để xem sức mua.
2. Cấu hình cách tính công theo ca hoặc theo khách cho từng loại lớp. Một ca nhóm chỉ tính một lần khi đếm số ca dạy.
3. Tiền trích mỗi quỹ bằng thu ròng đủ điều kiện sau hoàn × tỷ lệ quỹ. Mẫu dùng tổng thu. Giữ cả tổng thu và tiền hoàn để đối chiếu. Trích quỹ chưa phát sinh chi.
4. Áp dụng chính sách theo ngày hiệu lực. Giữ phiên bản đã dùng cho từng kỳ.
5. Chi vượt quỹ cần CEO duyệt và lưu lý do.

## Dữ liệu giữ lại khi thu gọn màn hình

- [Google Sheets mẫu](https://docs.google.com/spreadsheets/d/1ykNYsPfk3Q_k8Lgu84C2xnCAwWpkOiszORKa1M0kMlo/edit) có 17 tab. Đưa Bắt đầu ở đây và Hướng dẫn sử dụng vào trợ giúp. Giữ các trường nguồn của 15 tab còn lại, kể cả trường ẩn và ghi chú.
- Giữ mã ca cũ, tháng/ngày cũ, mã phòng, mã khách và liên kết nhiều khách theo ca. Nhật ký giữ mã yêu cầu, khóa điểm danh, phiên bản, nguồn, người sửa, thời điểm, lý do, sự kiện, trạng thái và số buổi trước/sau.
- Giữ dữ liệu mẫu về lương cứng × hệ số công, hoa hồng bán, hoa hồng khách tự mang về, giá trị buổi máy × % dạy, ca thử × đơn giá, thưởng/phạt và tỷ lệ ghi đè. Lương bán thời gian tính riêng theo giờ từng khung và phụ cấp.
- Giữ bảy quỹ mẫu gồm Marketing, Chăm sóc khách, Thuê + Vận hành, Đào tạo, Lương, Nâng cấp và Lợi nhuận. Tỷ lệ và đơn giá trong mẫu có thể chỉnh. Chỉ số lãi/lỗ theo sổ phản ánh chênh lệch thu chi.




