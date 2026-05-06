1. Hệ thống Quản lý & Phê duyệt (Management - Ruby on Rails)
- Mục đích: Quản lý cấu trúc, phê duyệt yêu cầu, phân quyền.
- Key Features:
    + Quản lý danh mục Trại, Hồ, Kích thước.
    + Hệ thống phân quyền (Admin, Quản lý, Nhân viên).
    + Phê duyệt các yêu cầu mua thức ăn, sửa chữa từ nhân viên.
- Database Tables:
    + trại: id, tên trại, vị trí, diện tích.
    + hồ: id, tên hồ, dung tích, nguồn nước.
    + quyền_phân_cấp: id, tên vai trò (Admin, Quản lý, Nhân viên).
    + người_dùng: id, username, role_id (phân quyền), trại_id (nếu có).
- API Endpoints:
    + /api/trại – CRUD cho danh mục trại.
    + /api/hồ – CRUD cho danh mục hồ.
    + /api/permissions – Quản lý vai trò và phân quyền.
    + /api/phê_duyệt – Xử lý yêu cầu phê duyệt.
- Giao tiếp với các service khác:
    Nhận yêu cầu từ Inventory (Java) để phê duyệt mua hàng.
    Gửi thông báo phê duyệt/ từ chối đến Ops/Auth (Go).
- Monitoring & Logging:
    Log các hoạt động phê duyệt và phân quyền.