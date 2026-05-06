1. Cấu trúc một Prompt Hiệu Quả (Công thức)Một prompt chất lượng nên bao gồm các yếu tố sau:Vai trò (Role): Đặt AI vào một vai trò cụ thể (Ví dụ: "Bạn là một chuyên gia nội dung...", "Hãy đóng vai một lập trình viên cấp cao...").Nhiệm vụ (Task): Hành động cụ thể cần AI làm (Ví dụ: Viết, Tóm tắt, Dịch, Phân tích, Lập bảng).Bối cảnh (Context): Cung cấp thông tin nền, mục tiêu, hoặc đối tượng hướng tới.Định dạng (Format): Yêu cầu kết quả đầu ra (Ví dụ: Dạng bảng, liệt kê bullet points, viết blog, code Python).

---
Mô tả lại yêu cầu, đặt mình là một BA để phân tích các yêu cầu của một website phục vụ cho việc quản lý, viết chi tiết các màn hình mô tả, kèm các api backen tương ứng với các yêu cầu.



├── /frontend-angular (giao diện quản lý)
    /src/admin/
    ├── dashboard/              // Trang tổng quan
    │   └──overview.jsx       // Biểu đồ doanh thu, lợi nhuận
    ├── user-management/       // Quản lý người dùng
    │   ├──users.jsx          // Danh sách người dùng
    │   └──add-user.jsx      // Thêm người dùng mới
    ├── approval/             // Phê duyệt yêu cầu
    │   ├──requests.jsx       // Danh sách yêu cầu chờ phê duyệt
    │   └──approve-request.jsx// Phê duyệt yêu cầu
    └──reports/               // Báo cáo
        └──generate-report.jsx  // Tạo báo cáo theo thời gian

