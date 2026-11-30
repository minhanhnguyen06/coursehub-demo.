# CourseHub Week 07 - Release Candidate

## Spec / Implementation

- Branch / PR / reviewer / commit: week07-release-candidate (PR -> main)
- Feature, AC1..AC6 (PASS/FAIL): PASS toàn bộ AC1–AC6
- Diff quan trọng và cách tự kiểm chứng:
  - Thêm `backend/app/section_filters.py` lọc thuần Python (`course_code`, `available_only`).
  - Cập nhật route `GET /sections` trong `backend/app/main.py`, giữ nguyên `POST/DELETE` và row lock.
  - Cập nhật `frontend/src/App.jsx` nối checkbox `onlyAvailable` với query param `?available_only=true`.

## Testing

- pytest backend/tests -q: 8 passed (6 unit test bộ lọc mới + 2 OpenAPI contract test)
- npm test / npm run build: 8 passed / build thành công (`dist/`)
- Compose / smoke script: `python scripts/smoke_release.py` PASS qua `http://127.0.0.1:8080`
- Regression 201/204/404/409 và SQL: PASS (đã kiểm tra đăng ký 201, hủy 204, SV không tồn tại 404, tranh chấp suất cuối 409)

## AI / Security

- 1 đề xuất AI đã sử dụng và test xác minh: Sinh hàm `filter_sections` và 6 unit test độc lập DB; đã đọc diff và chạy `pytest` 8/8 xanh.
- 1 đề xuất AI đã từ chối và vì sao: Không đổi route Backend thành `/api/sections` (vì Nginx đã proxy `/api/*`) và không lọc local ở React.
- Demo có auth? read-only? dữ liệu có phải giả không?: Chưa có auth; có middleware `demo_read_only_guard` chặn ghi khi `DEMO_READ_ONLY=1`; chỉ dùng dữ liệu giả lập.

## Release / Demo

- URL local: http://127.0.0.1:8080
- Public URL (nếu có): Không (chạy Docker Compose local)
- Known issues / giới hạn / lệnh dựng lại:
  - Lọc ở tầng Python nên vẫn tải toàn bộ rows từ PostgreSQL (cần chuyển xuống SQL `WHERE` + phân trang nếu dữ liệu lớn).
  - Lệnh dựng lại: `cp backend/.env.docker.example backend/.env.docker` và `docker compose up -d --build`.
