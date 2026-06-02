1. Session-based Authentication
   Cơ chế hoạt động

Sau khi đăng nhập:

server tạo session
lưu session trên server
client chỉ giữ session id trong cookie

Mỗi request:

server phải truy vấn session store để xác thực.
Ưu điểm
1. Dễ triển khai

Session-based là mô hình truyền thống:

được hỗ trợ sẵn trong Spring Security
dễ quản lý đăng nhập/đăng xuất
phù hợp ứng dụng nhỏ hoặc monolithic.
2. Thu hồi phiên dễ dàng

Server chỉ cần:

xóa session khỏi memory/database

=> user bị logout ngay lập tức.

Điều này tốt cho:

bảo mật nội bộ
quản lý phiên người dùng.
Nhược điểm
1. Khả năng mở rộng kém

Với hàng triệu user:

server phải lưu session cho từng user
gây tốn RAM/database
cần session replication giữa nhiều server.

Trong hệ thống distributed:

đồng bộ session rất phức tạp.
2. Không phù hợp microservices và mobile

Mobile app hoặc microservices:

không hoạt động tốt với cookie/session
khó chia sẻ session giữa các service.

Điều này gây hạn chế lớn cho Blockchain Explorer đa nền tảng.

2. JWT Authentication
   Cơ chế hoạt động

Sau khi đăng nhập:

server tạo JWT chứa thông tin user
client lưu token
mỗi request gửi:
Authorization: Bearer <token>

Server:

chỉ verify chữ ký JWT
không cần lưu session.
Ưu điểm
1. Scalability rất cao

JWT là stateless:

server không lưu session
giảm tải memory/database
dễ scale horizontally.

Điều này cực kỳ phù hợp với:

hệ thống hàng triệu user
cloud architecture
load balancing.
2. Phù hợp API và microservices

JWT hoạt động tốt trên:

web
mobile
microservices
REST API

Mỗi service:

chỉ cần verify token
không phụ thuộc session trung tâm.

Đây là lợi thế lớn cho Blockchain Explorer hiện đại.

Nhược điểm
1. Khó thu hồi token

JWT thường có expiry cố định.

Nếu token bị lộ:

khó revoke ngay lập tức
cần blacklist hoặc refresh token mechanism.
2. Triển khai phức tạp hơn

Cần xử lý:

signing key
expiration
refresh token
filter
security config
token validation

Đòi hỏi kiến thức bảo mật tốt hơn Session-based.

Đề xuất giải pháp

Trong bối cảnh Blockchain Explorer, JWT là lựa chọn phù hợp hơn.

Lý do chính:

1. Đáp ứng scalability

JWT không lưu trạng thái trên server:

dễ scale
phù hợp lượng truy cập cực lớn.
2. Tốt cho hệ thống phân tán

Blockchain Explorer thường dùng:

API Gateway
microservices
mobile clients

JWT tương thích tự nhiên với kiến trúc này.

3. Hiệu suất tốt hơn

Server:

không truy vấn session liên tục
giảm bottleneck database/memory.
4. Hỗ trợ đa nền tảng

JWT hoạt động thống nhất cho:

web
Android
iOS
external APIs.
Kết luận

Session-based phù hợp:

ứng dụng nhỏ
hệ thống monolithic
internal systems đơn giản.

JWT phù hợp:

hệ thống cloud-native
microservices
API-first architecture
ứng dụng quy mô lớn như Blockchain Explorer.

Do đó, với yêu cầu scalability cao và distributed architecture, JWT là giải pháp nên được ưu tiên.