Tổng quản hệ thống

Quản lý các hoạt động của một nông trại từ thông tin chuồng trại, kích thước chuồng trại theo từng khu vực, việc nhật suất kho thức ăn, việc cho ăn, các công việc cần thực hiện trong quy trình chăn nuôi/nuôi trồng, thông tin liên quan tới dự báo thời tiết, dự báo mực nước theo khu vực để giúp người nuôi dự đoán thời tiết và sắp xếp công việc phù hợp.

Cấu trúc project

├── /backend-ruby (Management)
├── /backend-java (Inventory)
├── /backend-go (Ops/Auth)
├── /backend-python (AI/Weather)
├── /backend-dotnet (update/report)
├── /frontend
├── /frontend-reactjs (giao diện người dùng)
├── /frontend-angular (giao diện quản lý)
├── /frontend-flutter (giao diện mobile cho người dùng/ quản lý)
└── docker-compose.yml

Chi tiết chức năng từng service
+ Ruby (Ruby on Rails): Quản lý Cấu trúc & Phê duyệt (The Orchestrator)
    Quản lý danh mục Trại, Hồ, Kích thước.
    Hệ thống Phân quyền (Admin, Quản lý, Nhân viên).
    Phê duyệt các yêu cầu mua thức ăn, sửa chữa từ nhân viên.
+ Java (Spring Boot): Quản lý Tài chính & Kho (The Accountant)
    Ghi nhận nhập/xuất kho thức ăn, ngăn lạnh.
    Tính toán giá vốn thực tế (Inventory Costing).
    Xuất hóa đơn bán hải sản và báo cáo lãi lỗ.
+ Go (Golang): Vận hành & Chấm công (The Executor)
    Chấm công (Check-in/out) bằng GPS/QR.
    Đẩy thông báo nhắc lịch bơm nước, cho ăn real-time.
    Ghi nhận nhật ký công việc hoàn thành.
+ Python (FastAPI): Dữ liệu Ngoại vi & Thông minh (The Analyst)
    Lấy dữ liệu thời tiết, con nước từ API.
    Tính toán định mức thức ăn tự động.
    Xử lý luồng Camera giám sát.
+ Flutter
    + Quản lý:
        Quản lý người dùng (thêm/xóa/sửa nhân viên vàAdmin).
        Phê duyệt các yêu cầu từ Nhân viên.
        Xem báo cáo doanh thu, chi phí, lợi nhuận.
    + nhân viên:
        Ghi nhận dữ liệu tại hiện trường (ví dụ: lượng thức ăn, số lượng hải sản).
        Báo cáo công việc hàng ngày/tuần.
        Nhận thông báo nhắc lịch bơm nước, cho ăn.
+ Angular
    Quản lý hệ thống người dùng và phân quyền.
    Xem và phê duyệt các yêu cầu từ Nhân viên.
    Tạo báo cáo tổng thể theo thời gian.
+ Reactjs
    Xem và cập nhật dữ liệu từ app移动端 (di động).
    Tạo báo cáo theo các tiêu chuẩn cố định.
    Tra cứu thông tin về trại, hồ nuôi thủy sản.
Giao tiếp giữa các service trong hệ thống

- Kết nối nội bộ bằng gRPC:
    + Ruby (Ruby on Rails):
        Thông tin danh mục Trại, Hồ, Kích thước: Có thể cung cấp thông qua một service gRPC cho Java để quản lý nhập/xuất kho.
        Phê duyệt yêu cầu mua thức ăn, sửa chữa: Có thể gửi thông báo về các yêu cầu này đến Python để lấy dữ liệu thời tiết và định mức thức ăn phù hợp.
    + Java (Spring Boot):
        Ghi nhận nhập/xuất kho: Có thể gửi thông tin về việc nhập/xuất kho đến Go để cập nhật chấm công cho nhân viên liên quan.
        Báo cáo lãi lỗ: Có thể yêu cầu dữ liệu từ Ruby về danh mục Trại, Hồ, Kích thước và Python về định mức thức ăn.
    + Go (Golang):
        Chấm công: Có thể gửi thông tin về việc chấm công đến Ruby để xử lý phân quyền.
        Thông báo nhắc lịch bơm nước, cho ăn: Có thể yêu cầu dữ liệu từ Python về tình trạng môi trường và thời tiết.
    + Python (FastAPI):
        Dữ liệu thời tiết: Có thể cung cấp thông tin này cho Ruby và Java để quyết định việc phân phối thức ăn.
        Tính toán định mức thức ăn tự động: Có thể gửi thông tin về định mức thức ăn đến Go để cập nhật chấm công.
- Kết nối từ frontend vào backend https

- Sử dụng database PostgreSQL