4. Hệ thống Dữ liệu Ngoại vi & Thông minh (External Data & AI - FastAPI)
Mục đích: Lấy dữ liệu từ bên ngoài và xử lý bằng AI.
Key Features:
Lấy dữ liệu thời tiết, mực nước từ API.
Tính toán định mức thức ăn tự động.
Xử lý luồng camera giám sát.
Database Tables:
dữ_liệu_thời_tết: id, ngày, nhiệt độ, humidity.
mức_nước: id, trại_id, giá_triệt, mực_duong.
camera_logs: id, timestamp, video_frame (base64).
API Endpoints:
/api/thời_tết – Lấy dữ liệu thời tiết.
/api/mức_nước – Xem và phân tích mức nước.
/api/camera – Xử lý và lưu log camera.
Giao tiếp với các service khác:
Gửi dữ liệu thời tiết sang Management (Ruby) để điều chỉnh kế hoạch cho ăn.
Nhận nhật ký công việc từ Ops/Auth (Go) để phân tích xu hướng.
Monitoring & Logging:
Log các luồng camera và kết quả xử lý AI.
