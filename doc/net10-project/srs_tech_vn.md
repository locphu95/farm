Tên: /backend-dotnet (Dịch Vụ Upload).
Chức Năng:
Xử lý các loại upload khác nhau, bao gồm:
Dữ liệu thời tiết từ service Python.
Chụp lại chấm công từ service Go.
Kiểm tra số lượng thức ăn và tồn kho từ service Java.
Công Nghệ:
Sử dụng .NET 10 vì đây là điểm mạnh của team bạn.

Giao tiếp với các service nội bộ


Chụp Lại Chấm Công (Check-in/Checkout)

Service Go gửi yêu cầu.upload qua gRPC đến service .NET 10.
Service .NET 10 xử lý và lưu dữ liệu vào database PostgreSQL.
Kiểm Tra Số Lượng Thức Ăn:

Service Java gọi API đến service .NET 10 để upload số lượng thức ăn.
Dữ liệu được cập nhật vào database.
Dữ Liệu Thời Tiết:

Service Python gửi dữ liệu thời tiết đến service .NET 10.
Dữ liệu được xử lý và lưu trữ.
