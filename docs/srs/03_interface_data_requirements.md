# 03_interface_data_requirements.md

Interface & Data Requirements


1. Yêu cầu giao tiếp (Interface Requirements)

Định nghĩa chuẩn kết nối, định dạng trao đổi dữ liệu và quy tắc xử lý giữa các thành phần hệ thống.
• Giao thức & Định dạng: RESTful API over HTTPS (TLS 1.2+), dữ liệu trao đổi định dạng JSON (mã hóa UTF-8).
• Cơ chế xác thực: Sử dụng header Authorization: Bearer <token> cho mọi request yêu cầu quyền truy cập.
• Quy ước dữ liệu đầu vào / đầu ra:
	• Thời gian chuẩn hóa theo định dạng ISO 8601 UTC (YYYY-MM-DDTHH:mm:ssZ).
	• Cấu trúc phản hồi (Response) thống nhất:json
{
  "code": 200,
  "message": "Success",
  "data": {}
}
Hãy thận trọng khi sử dụng mã.
• Quy tắc xử lý lỗi (Error Handling): Trả về mã HTTP chuẩn kèm mô tả lỗi cụ thể (400 Sai định dạng/thiếu trường bắt buộc, 401 Lỗi xác thực, 404 Không tìm thấy dữ liệu, 409 Xung đột dữ liệu/version, 500 Lỗi hệ thống).

2. Mô tả thuộc tính & Kiểu dữ liệu (Data Models & Attributes)

Danh sách các thực thể (Model) cốt lõi, thuộc tính, kiểu dữ liệu và ràng buộc toàn vẹn.

Model A: [Tên_Model_1] (Ví dụ: Entity_Parent)


Tên thuộc tính	Kiểu dữ liệu	Bắt buộc	Ràng buộc / Mặc định	Mô tả
id	UUID (36 ký tự)	Có	Primary Key	Khóa chính định danh duy nhất
code	VARCHAR(50)	Có	Unique, NOT NULL	Mã định danh nghiệp vụ
status	VARCHAR(20)	Có	Mặc định 'ACTIVE'	Trạng thái hoạt động (ACTIVE, INACTIVE)
created_at	TIMESTAMP	Có	Mặc định CURRENT_TIMESTAMP	Thời điểm tạo bản ghi (UTC)
updated_at	TIMESTAMP	Có	Tự động cập nhật	Thời điểm chỉnh sửa cuối cùng (UTC)

Model A: [Tên_Model_1] (Ví dụ: Entity_Parent)Xuất sang Trang tính

Model B: [Tên_Model_2] (Ví dụ: Entity_Child)


Tên thuộc tính	Kiểu dữ liệu	Bắt buộc	Ràng buộc / Mặc định	Mô tả
id	UUID (36 ký tự)	Có	Primary Key	Khóa chính định danh duy nhất
parent_id	UUID (36 ký tự)	Có	Foreign Key -> [Tên_Model_1](id)	Tham chiếu đến khóa chính của Model 1
payload	JSONB / TEXT	Không	NULL	Dữ liệu chi tiết lưu trữ
version	INTEGER	Có	>= 1, Mặc định 1	Phiên bản dữ liệu để kiểm soát đồng bộ
created_at	TIMESTAMP	Có	Mặc định CURRENT_TIMESTAMP	Thời điểm tạo bản ghi (UTC)

Model B: [Tên_Model_2] (Ví dụ: Entity_Child)Xuất sang Trang tính
(Lưu ý: Nhân bản bảng này cho toàn bộ các Model có trong hệ thống của bạn).

3. Quan hệ giữa các Model (Model Relationships)

Xác định rõ ràng loại liên kết, bản số (Cardinality) và quy tắc toàn vẹn tham chiếu giữa các Model.
1. [Tên_Model_1] — [Tên_Model_2] (Quan hệ Một - Nhiều | 1 : N):
	• Mô tả liên kết: Một bản ghi [Tên_Model_1] có thể liên kết với 0 hoặc nhiều bản ghi [Tên_Model_2]. Ngược lại, mỗi bản ghi [Tên_Model_2] bắt buộc phải thuộc về duy nhất 1 bản ghi [Tên_Model_1].
	• Khóa liên kết: [Tên_Model_2].parent_id tham chiếu đến [Tên_Model_1].id.
	• Ràng buộc xóa (On Delete): RESTRICT (Chặn xóa [Tên_Model_1] nếu đang tồn tại dữ liệu con ở [Tên_Model_2]) hoặc CASCADE (Xóa tự động dữ liệu con đi kèm).
2. [Tên_Model_X] — [Tên_Model_Y] (Quan hệ Nhiều - Nhiều | N : N - Nếu có):
	• Mô tả liên kết: Phân tách qua bảng trung gian [Tên_Bảng_Trung_Gian] chứa cặp khóa ngoại (x_id, y_id) làm khóa chính phức hợp (Composite Primary Key).
