1. Hệ thống Tài chính & Kho (Finance & Inventory - Java Spring Boot)

- Mục đích: Quản lý tài chính, kho bãi, và tính toán giá vốn.
- Key Features:
    + Ghi nhận nhập/xuất kho thức ăn, ngăn lạnh.
    + Tính toán giá vốn thực tế.
    + Xuất hóa đơn bán hải sản và báo cáo lãi lỗ.
- Database Tables:
    + kho: id, tên kho, vị trí.
    + thức_an: id, loại thức ăn, số lượng, giá nhập.
    + hóa_don: id, ngày bán, khách hàng, tổng hóa đơn.
    + báo_cáo_lãi_lỗ: id,期間, doanh thu, chi phí.
- API Endpoints:
    + /api/kho – CRUD cho kho bãi.
    + /api/thuc_an – Quản lý nguồn thức ăn.
    + /api/hóa_don – Xử lý và xuất hóa đơn.
    + /api/báo_cáo – Tra cứu báo cáo lãi lỗ.
- Giao tiếp với các service khác:
    + Nhận dữ liệu từ Inventory để tính toán giá vốn.
    + Gửi hóa đơn sang Management (Ruby) phê duyệt thanh toán.
- Monitoring & Logging:
    + Log các giao dịch và biến động trong kho.