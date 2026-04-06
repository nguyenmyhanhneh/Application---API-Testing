# 🚀 API Testing Mini Project - Candidate Management

Dự án thực hành kiểm thử tự động hệ thống RESTful API giả lập (sử dụng [DummyJSON](https://dummyjson.com/)), mô phỏng module quản lý ứng viên trong hệ thống tuyển dụng. 

Mục tiêu của dự án là thiết kế kịch bản kiểm thử bao phủ toàn bộ vòng đời dữ liệu (CRUD), áp dụng cả kiểm thử Happy Path và Negative Testing.

## 🛠️ Công nghệ & Công cụ
- **Công cụ kiểm thử:** `Postman`
- **Kiến trúc API:** `RESTful API`
- **Định dạng dữ liệu:** `JSON`
- **Scripting:** `JavaScript` (sử dụng thư viện Chai.js trong Postman)

---

## 📂 Kịch bản kiểm thử (Test Scenarios)

Bộ Collection `API_TESTING` bao gồm các API sau:

| HTTP Method | Endpoint Name | Mục đích kiểm thử | Kỳ vọng (Expected) |
| :--- | :--- | :--- | :--- |
| `GET` | **Candidate List** | Lấy danh sách toàn bộ ứng viên | Status 200 OK |
| `POST` | **Candidate New** | Tạo mới một hồ sơ ứng viên | Status 201 Created |
| `GET` | **Candidate ID** | Truy xuất ứng viên cụ thể theo ID | Status 200, ID khớp với tham số |
| `PATCH` | **Candidate Update** | Cập nhật thông tin (vd: trạng thái) | Status 200 OK |
| `POST` | **Test lỗi** | Negative Testing: Gửi sai dữ liệu | Lỗi 4xx (Bad Request) |
| `DELETE` | **Delete candidate** | Xóa ứng viên khỏi hệ thống | Status 200 OK |

### 🔍 Các kỹ thuật kiểm tra (Assertions) đã áp dụng:
- Kiểm tra mã trạng thái trả về (Status Code Validation).
- Kiểm tra thời gian phản hồi (Response Time < 500ms).
- Kiểm tra tính chính xác của dữ liệu trả về (Data Value Validation).

---

## 🚀 Hướng dẫn cài đặt và chạy thử (How to Run)

### 1. Cài đặt môi trường
1. Tải và cài đặt [Postman](https://www.postman.com/downloads/).
2. Tải file `API_TESTING.postman_collection.json` từ Repository này về máy.
3. Mở Postman $\rightarrow$ Chọn **Import** $\rightarrow$ Kéo thả file JSON vào.

### 2. Thực thi tự động (Collection Runner)
⚠️ **Lưu ý quan trọng:** Hệ thống DummyJSON có cơ chế giới hạn yêu cầu (Rate Limit). Nếu gửi request quá nhanh sẽ gặp lỗi `429 Too Many Requests`.

**Cách chạy an toàn:**
1. Click vào dấu `...` cạnh tên Collection `API_TESTING` $\rightarrow$ Chọn **Run collection**.
2. Ở mục **Delay**, nhập `1000` ms (để hệ thống nghỉ 1 giây giữa các lần gọi API).
3. Bấm **Run API_TESTING**.
4. Kiểm tra báo cáo kết quả: Đảm bảo tất cả các Test Cases đều hiển thị màu xanh (PASS).

---
*Dự án được thực hiện bởi Nguyễn Mỹ Hạnh - QA/QC Intern.*
