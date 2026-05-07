# Service Boundary của nhóm

## 1. Thông tin nhóm

- Tên nhóm: Nhóm 16
- Lớp: CNTT 17-08
- Thành viên: Trần Anh Tú và Lê Hồng Phi
- Service nhóm phụ trách: Notification
- Sản phẩm tổng thể của lớp: Xây dựng dịch vụ gửi cảnh báo đa kênh (B7-Bệnh Viện)

## 2. Actor

Ai tương tác với hệ thống/service?
- Thiết bị IoT (Cảm biến): Các thiết bị đo nhịp tim, SpO2 gửi tín hiệu cảnh báo tự động khi chỉ số vượt ngưỡng.
- Nhân viên y tế (Bác sĩ/Điều dưỡng): Nhận thông báo qua ứng dụng Mobile (Flutter) hoặc Dashboard để xử lý ca bệnh.
- Hệ thống HIS (Hospital Information System): Gửi dữ liệu về danh sách ca trực để xác định ai sẽ nhận thông báo.

## 3. System Boundary

Nhóm em xây phần nào?

Phần nhóm kiểm soát:
- Core Logic: Tiếp nhận yêu cầu cảnh báo, phân loại mức độ ưu tiên (High/Medium/Low).
- Message Broker (RabbitMQ): Quản lý hàng đợi tin nhắn để đảm bảo không bị mất dữ liệu khi có hàng nghìn sensor gửi về cùng lúc.
- Template Engine: Chuyển đổi dữ liệu thô từ sensor thành nội dung thông báo dễ hiểu cho bác sĩ.
- Database (SQL Server/Postgres): Lưu trữ lịch sử thông báo và cấu hình người nhận.

Phần nhóm chỉ tích hợp:
- FCM (Firebase Cloud Messaging): Để đẩy thông báo Push tới Android/iOS.
- SMS Gateway: Tích hợp API bên thứ ba (như Twilio hoặc eSMS) để gửi tin nhắn khẩn cấp.

## 4. Service Boundary

Service của nhóm có trách nhiệm gì?
- Đảm bảo tin nhắn đến đúng người: Dựa vào ca trực để gửi thông báo đến đúng bác sĩ phụ trách bệnh nhân đó.
- Xử lý bất đồng bộ: Sử dụng hàng đợi để hệ thống luôn sẵn sàng nhận tin mới ngay cả khi đang xử lý tin cũ.
- Retry Mechanism: Tự động gửi lại nếu các dịch vụ bên thứ ba (SMS/Push) bị lỗi nhất thời.

Service KHÔNG làm gì?
- Không chẩn đoán bệnh.
- Không lưu trữ hồ sơ bệnh án chi tiết (chỉ lưu ID bệnh nhân để định danh).
- Không trực tiếp điều khiển các thiết bị y tế.

## 5. Input / Output

### Input

- JSON Data: Gồm PatientID, SensorType, Value, Priority, Timestamp.
- Trigger: Yêu cầu hỗ trợ thủ công từ nút bấm đầu giường của bệnh nhân.

### Output

- Push Notification: Hiển thị trên điện thoại bác sĩ qua ứng dụng Flutter.
- Real-time Dashboard: Cập nhật trạng thái cảnh báo trên màn hình theo dõi tại quầy trực (SignalR).
- SMS: Tin nhắn khẩn cấp nếu cảnh báo ở mức độ cực kỳ nguy hiểm.

## 6. API dự kiến

| Method | Endpoint | Mục đích |
| :--- | :--- | :--- |
| **GET** | `/health` | Kiểm tra trạng thái hoạt động của Service. |
| **POST** | `/api/v1/notifications/trigger` | Tiếp nhận tín hiệu từ Sensor hoặc App để tạo thông báo mới. |
| **GET** | `/api/v1/notifications` | Lấy danh sách toàn bộ thông báo (dùng cho trang quản trị). |
| **GET** | `/api/v1/notifications/user/{userId}` | Lấy danh sách thông báo riêng cho từng Bác sĩ/Điều dưỡng. |
| **PATCH** | `/api/v1/notifications/{id}/read` | Đánh dấu thông báo đã được đọc trên điện thoại. |
| **PATCH** | `/api/v1/notifications/{id}/confirm` | Bác sĩ xác nhận đã tiếp nhận xử lý ca cấp cứu. |
| **DELETE** | `/api/v1/notifications/{id}` | Hủy thông báo trong trường hợp báo động nhầm. |

## 7. Phụ thuộc service khác

Service này gọi đến service nào?
- Gọi RabbitMQ để đẩy tin nhắn vào hàng đợi.
- Gọi Firebase API để gửi Push.

Service nào gọi đến service này?
- Sensor Service: Gửi dữ liệu sinh tồn của bệnh nhân.
- HIS Service: Cung cấp danh sách phân công bác sĩ trực.

## 8. Sơ đồ minh họa

Có thể vẽ bằng Mermaid, draw.io, Ludichart hoặc ảnh chụp sơ đồ.

```mermaid
flowchart TB
    %% Định nghĩa phong cách (Style)
    classDef actor fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef core fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    classDef infra fill:#f3e5f5,stroke:#4a148c,stroke-width:2px;
    classDef external fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px;

    subgraph "NGUỒN DỮ LIỆU (ĐẦU VÀO)"
        A1[Cảm biến y tế: Nhịp tim, SpO2]:::actor
        A2[App Bệnh nhân: Nút cấp cứu SOS]:::actor
        A3[Hệ thống quản lý HIS: Dữ liệu ca trực]:::actor
    end

    subgraph "DỊCH VỤ THÔNG BÁO (DOCKER)"
        direction TB
        B1(Cổng kết nối: API Gateway):::core
        B2{Bộ máy cảnh báo: Xử lý Logic}:::core
        B3[Quản lý mẫu: Tạo nội dung tin]:::core
        B4[(Cơ sở dữ liệu: SQL Server)]:::core
    end

    subgraph "HẠ TẦNG KẾT NỐI (TRUNG GIAN)"
        C1{RabbitMQ: Điều phối tin nhắn}:::infra
        C2[Hàng đợi tin lỗi: Xử lý sự cố]:::infra
    end

    subgraph "DỊCH VỤ TÍCH HỢP BÊN NGOÀI"
        D1[Firebase Cloud Messaging: Gửi Push]:::external
        D2[Cổng SMS: Gửi tin nhắn khẩn]:::external
        D3[SignalR: Cập nhật Web tức thời]:::external
    end

    subgraph "NGƯỜI NHẬN THÔNG BÁO"
        E1[App Bác sĩ: Flutter]:::actor
        E2[Trạm trực: Bảng điều khiển Web]:::actor
    end

    %% Luồng dữ liệu chi tiết bằng tiếng Việt
    A1 -- "Dữ liệu JSON: Nhịp tim 120" --> B1
    A2 -- "Yêu cầu cấp cứu khẩn cấp" --> B1
    A3 -- "Thông tin bác sĩ trực ca" --> B2

    B1 --> B2
    B2 -->|1. Lưu nhật ký tin nhắn| B4
    B2 -->|2. Soạn nội dung cảnh báo| B3
    B3 -->|3. Đẩy tin vào hàng đợi| C1

    C1 -->|Gửi qua| D1
    C1 -->|Gửi qua| D2
    C1 -->|Gửi qua| D3
    
    C1 -.->|Thử lại nếu lỗi| C2

    D1 -- "Thông báo đẩy trên Mobile" --> E1
    D2 -- "Tin nhắn SMS khẩn cấp" --> E1
    D3 -- "Dữ liệu thời gian thực" --> E2

    %% Chú thích
    subgraph "Ghi chú màu sắc"
        direction LR
        Note1[Đối tượng tương tác]:::actor
        Note2[Phần Nhóm 16 xây dựng]:::core
        Note3[Hạ tầng kết nối]:::infra
    end