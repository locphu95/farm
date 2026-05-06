3. Hệ thống Vận hành & Chấm công (Operations & Attendance - Golang)
Mục đích: Quản lý chấm công, nhắc lịch, và ghi nhật ký công việc.
Key Features:
Chấm công bằng GPS/QR.
Đẩy thông báo nhắc lịch bơm nước, cho ăn real-time.
Ghi nhận nhật ký công việc hoàn thành.
Database Tables:
cham_cong: id, người_dùng_id, ngày_chấm, giờ_vào, giờ_ra.
nhiệm_vụ: id, tên_nhiệm_vụ, deadline, trạng_thái (đang chờ, hoàn thành).
thông_báo: id, nội dung, người nhận, thời_gian_gửi.
API Endpoints:
/api/cham_cong – Xem và chỉnh sửa ca làm việc.
/api/nhiệm_vụ – Quản lý và theo dõi công việc.
/api/thông_báo – Gửi và xem các thông báo.
Giao tiếp với các service khác:
Nhận dữ liệu từ Management (Ruby) để đẩy thông báo.
Gửi nhật ký công việc sang AI/Weather (Python).
Monitoring & Logging:
Log các lần chấm công và trạng thái nhiệm vụ.