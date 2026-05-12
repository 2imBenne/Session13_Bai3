# Phân tích Logic Đơn thuốc & Cascade

## 1. Giải thích lỗi `TransientObjectException`
Lỗi `TransientObjectException: object references an unsaved transient instance` xảy ra do cơ chế quản lý trạng thái của Hibernate:

*   **Nguyên nhân:** Khi ta gọi lệnh lưu một đối tượng `Prescription` (Đơn thuốc), đối tượng này chứa một danh sách các `PrescriptionDetail` (Chi tiết đơn thuốc). Nếu các đối tượng chi tiết này chưa được lưu vào cơ sở dữ liệu (đang ở trạng thái *Transient*), Hibernate sẽ không biết phải xử lý chúng như thế nào nếu không có cấu hình rõ ràng.
*   **Tại sao thiếu `CascadeType.ALL` gây lỗi:** Mặc định, các thay đổi trên thực thể cha không tự động lan truyền xuống thực thể con. Khi thiếu `CascadeType.ALL`, Hibernate yêu cầu bạn phải lưu từng `PrescriptionDetail` một cách thủ công trước khi lưu `Prescription`. Nếu không, nó sẽ chặn lại và báo lỗi để tránh tình trạng dữ liệu không nhất quán.
*   **Giải pháp:** Thêm `CascadeType.ALL` giúp Hibernate hiểu rằng: "Khi tôi lưu/cập nhật/xóa Đơn thuốc, hãy thực hiện hành động tương tự lên tất cả các Chi tiết đơn thuốc đi kèm".

## 2. Tại sao nên dùng `FetchType.LAZY` cho danh sách chi tiết thuốc?
Trong mối quan hệ `@OneToMany`, `FetchType.LAZY` là lựa chọn tối ưu vì:

*   **Tối ưu hiệu năng:** Một đơn thuốc có thể có rất nhiều dòng chi tiết. Nếu dùng `EAGER`, bất cứ khi nào bạn truy vấn thông tin đơn thuốc (ví dụ: chỉ để lấy ngày lập), Hibernate sẽ tự động thực hiện thêm các lệnh JOIN hoặc SELECT để lấy toàn bộ danh sách thuốc, gây lãng phí tài nguyên.
*   **Tiết kiệm bộ nhớ:** Dữ liệu chi tiết chỉ được tải lên bộ nhớ (RAM) khi bạn thực sự gọi đến phương thức `getDetails()`.
*   **Tránh vấn đề N+1 Select:** Giúp lập trình viên kiểm soát tốt hơn các truy vấn, tránh việc tải dữ liệu hàng loạt không cần thiết.

## 3. Sơ đồ luồng dữ liệu khi thực hiện `session.save(prescription)`

```mermaid
sequenceDiagram
    participant App as Application
    participant Session as Hibernate Session
    participant DB as Database

    App->>Session: session.save(prescription)
    Note over Session: Kiểm tra thực thể Prescription
    Session->>Session: Phân tích Cascade (CascadeType.ALL)
    
    Note over Session: Bước 1: Lưu thực thể cha
    Session->>DB: INSERT INTO prescriptions (...)
    DB-->>Session: Return Generated ID
    
    Note over Session: Bước 2: Lan truyền (Cascade) tới các thực thể con
    loop Mỗi PrescriptionDetail trong details
        Session->>Session: Gán Prescription_ID cho Detail
        Session->>DB: INSERT INTO prescription_details (prescription_id, ...)
    end
    
    Session-->>App: Thành công (Persistent State)
```
