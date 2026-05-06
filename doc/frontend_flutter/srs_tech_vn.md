5. Hệ thống Giao diện Đa Nền Tảng (Multi-Platform Interface - Flutter)
- Mục đích: Cung cấp giao diện cho quản lý và nhân viên.
    + App cho Nhân viên: Chuyên sâu vào các chức năng cần thiết cho Nhân viên (ví dụ: ghi chép dữ liệu, báo cáo công việc, nhận thông báo).
        Ghi nhận dữ liệu tại hiện trường (ví dụ: lượng thức ăn, số lượng hải sản).
        Báo cáo công việc hàng ngày/tuần.
        Nhận thông báo nhắc lịch bơm nước, cho ăn.
    + App cho Admin: Bao gồm các chức năng quản trị (ví dụ: phê duyệt yêu cầu, xem báo cáo, điều chỉnh quyền truy cập).
        Quản lý người dùng (thêm/xóa/sửa nhân viên vàAdmin).
        Phê duyệt các yêu cầu từ Nhân viên.
        Xem báo cáo doanh thu, chi phí, lợi nhuận.

Key Features:
Dùng Flutter Web cho Quản lý.
Dùng Flutter Mobile cho Nhân viên nhập liệu tại hiện trường.
Database Tables:
người_dùng: id, username, role_id (Admin, Quản lý, Nhân viên).
danh_sách_công_vệc: id, người_dài_id, nhiệm_vụ_id, trạng_thái.
nhật_ký: id, người_dùng_id, nội dung, ngày_ghi.
API Endpoints:
/api/giao diện – Quản lý và hiển thị dữ liệu.
/api/nhập_liệu – Nhận dữ liệu từ nhân viên.
/api/realtime_notifications – Xem thông báo real-time.
Giao tiếp với các service khác:
Nhận dữ liệu từ Management (Ruby) để hiển thị giao diện quản lý.
Gửi yêu cầu và nhật ký công việc sang Ops/Auth (Go).
Monitoring & Logging:
Log các tương tác người dùng và báo cáo lỗi.