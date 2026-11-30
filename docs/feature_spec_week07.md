# Đặc tả tính năng Buổi 7: Lọc danh sách lớp học phần (GET /sections)

## 1. Hợp đồng API (API Contract)

Bổ sung 2 query parameter tùy chọn cho `GET /sections`:

- `GET /sections`: Giữ nguyên danh sách và thứ tự cũ (HTTP 200).
- `GET /sections?available_only=true`: Chỉ trả về các lớp có `remaining > 0` (HTTP 200).
- `GET /sections?course_code=INT2204`: Chỉ trả về lớp thuộc học phần `INT2204`, không phân biệt hoa/thường, tự loại bỏ khoảng trắng thừa (HTTP 200).
- `GET /sections?course_code=INT2204&available_only=true`: Kết hợp cả 2 điều kiện lọc (HTTP 200).
- `GET /sections?course_code=INT9999`: Không có lớp phù hợp trả về mảng rỗng `[]` và HTTP 200 (không trả 404).

## 2. Acceptance Criteria (AC1 – AC6)

- **AC1:** Không truyền tham số $\rightarrow$ giữ nguyên kết quả và thứ tự cũ.
- **AC2:** `available_only=true` $\rightarrow$ loại bỏ toàn bộ lớp có `remaining <= 0`.
- **AC3:** `course_code` lọc chính xác, không phân biệt chữ hoa/thường và khoảng trắng đầu/cuối.
- **AC4:** Kết quả rỗng trả về `[]` với mã `200`, không báo lỗi `404`.
- **AC5:** Không thay đổi schema CSDL, dữ liệu hiện có, hay các route `POST/DELETE /enrollments` và mã `409`.
- **AC6:** Bấm checkbox "Chỉ hiện lớp còn chỗ" trên React gửi request kèm query param lên API thay vì chỉ lọc mảng tại client.

## 3. Ví dụ Input -> Expected Output (Unit Test Sample)

Input mẫu:

- `WEB-01` (`INT2204`, `remaining=0`)
- `WEB-02` (`INT2204`, `remaining=2`)
- `DM-01` (`INT2205`, `remaining=1`)

Expected Output:

- Mặc định: `["WEB-01", "WEB-02", "DM-01"]`
- `available_only=true`: `["WEB-02", "DM-01"]`
- `course_code=" int2204 "`: `["WEB-01", "WEB-02"]`
- Kết hợp cả hai: `["WEB-02"]`
- `course_code="INT9999"`: `[]`
