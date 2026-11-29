# CourseHub Week 07 - Release Candidate (`v0.7.0-rc1`)

## 1. Spec / Implementation

* **Branch / PR / Reviewer / Commit:**
  * Nhánh phát triển: `week07-release-candidate` (tạo từ nhánh Buổi 6)
  * Pull Request & Reviewer: PR tới nhánh tích hợp chính (Reviewer: **Thắng**)
  * Commit hash: `342c163`
  * Tag phát hành: `v0.7.0-rc1` (sau khi merge vào `main`)
  * Tệp đặc tả: `docs/feature_spec_week07.md`
* **Feature & Acceptance Criteria (`AC1`..`AC6`):**
  * **AC1 (Không tham số):** `PASS` — `GET /sections` giữ nguyên thứ tự và cấu trúc JSON gốc.
  * **AC2 (`available_only=true`):** `PASS` — Loại bỏ hoàn toàn các lớp có `remaining <= 0`.
  * **AC3 (`course_code`):** `PASS` — Lọc chính xác mã học phần, hỗ trợ trim khoảng trắng và không phân biệt hoa/thường.
  * **AC4 (Kết quả rỗng):** `PASS` — Trả về mảng rỗng `[]` kèm `HTTP 200` khi không có lớp phù hợp.
  * **AC5 (Bất biến CSDL & Nghiệp vụ):** `PASS` — Giữ nguyên schema, view `v_section_summary`, transaction và cơ chế row-lock `FOR UPDATE`.
  * **AC6 (Kết nối Frontend React):** `PASS` — Bật/tắt checkbox *"Chỉ hiện lớp còn chỗ"* gửi request mới kèm `?available_only=true` lên server (đã xác minh qua DevTools Network).
* **Diff quan trọng & Cách tự kiểm chứng:**
  * `backend/app/section_filters.py`: Tách hàm lọc thuần Python `filter_sections`, không mở kết nối DB và không làm biến đổi dữ liệu đầu vào.
  * `backend/app/main.py`: Chỉ bổ sung 2 query parameter tùy chọn (`course_code`, `available_only`) vào `@app.get("/sections")` và bọc kết quả trả về qua `filter_sections`. Không chỉnh sửa các route `POST`/`DELETE`.
  * `frontend/src/App.jsx`: Xây dựng URL động bằng `URLSearchParams` trong `loadData()`, thêm `onlyAvailable` vào dependency array của `useEffect` và xóa bỏ bộ lọc state cục bộ ở mảng `rows`.

---

## 2. Testing & Verification Evidence

* **Backend Unit & Contract Tests (`python -m pytest backend/tests -q`):**
  * **Kết quả:** `PASS` (Toàn bộ 6 unit test mới trong `test_section_filters.py` + các OpenAPI contract test từ Buổi 6 đều xanh).
  * **Phạm vi chứng minh:** Logic lọc thuần Python hoạt động đúng với mọi tổ hợp tham số, không làm thay đổi danh sách gốc và giữ nguyên hợp đồng OpenAPI cũ.
* **Frontend Test & Build (`npm test` & `npm run build`):**
  * **Kết quả:** `PASS` — Các unit test cho `api.js` đạt 100%, Vite đóng gói bundle production thành công không lỗi.
* **Docker Compose & Smoke Test (`python scripts/smoke_release.py`):**
  * **Kết quả:** `PASS`
    * `PASS GET /api/health (HTTP 200 + JSON object)`
    * `PASS GET /api/sections?available_only=true` (Toàn bộ các lớp trả về qua Nginx cổng `8080` đều thỏa mãn `remaining > 0`).
* **Regression Testing (`HTTP 201 / 204 / 404 / 409`) & SQL Evidence:**

| Kịch bản kiểm thử | Endpoint & Method | HTTP Status | Kết quả & Bằng chứng SQL / Log |
| :--- | :--- | :---: | :--- |
| Lấy danh sách mặc định | `GET /api/sections` | `200 OK` | Trả về đầy đủ danh sách lớp theo đúng thứ tự của `v_section_summary`. |
| Lọc lớp còn chỗ | `GET /api/sections?available_only=true` | `200 OK` | Chỉ trả về các lớp `remaining > 0`; khớp với response trên DevTools Network. |
| Đăng ký lớp hợp lệ | `POST /api/enrollments` | `201 Created` | Bản ghi mới xuất hiện trong bảng `enrollments`; `enrollment_events` ghi nhận sự kiện `CREATED`; `remaining` giảm 1. |
| Hủy đăng ký lớp | `DELETE /api/enrollments/{student}/{section}` | `204 No Content` | Trạng thái đăng ký được gỡ; `enrollment_events` ghi nhận sự kiện `CANCELLED`; `remaining` tăng lại 1. |
| Mã sinh viên không tồn tại | `POST /api/enrollments` | `404 Not Found` | Trả về thông báo lỗi rõ ràng, không làm thay đổi dữ liệu trong DB. |
| Đăng ký lớp đã hết chỗ | `POST /api/enrollments` | `409 Conflict` | Bị chặn khi `remaining = 0` nhờ row-lock `SELECT ... FOR UPDATE`; không xảy ra tình trạng over-enroll. |

---

## 3. AI-Assisted Engineering & Security Review

* **Đề xuất AI đã sử dụng và cách xác minh:**
  * *Sử dụng:* Nhờ AI sinh khung hàm `filter_sections` thuần Python và bộ 6 kịch bản unit test bao phủ các trường hợp biên (mặc định, `available_only`, không phân biệt hoa/thường, kết hợp, rỗng, bất biến dữ liệu).
  * *Xác minh:* Tự đọc lại từng nhánh điều kiện (`(course_code or "").strip().upper()`, `int(row["remaining"]) > 0`), chạy `pytest` độc lập và cố tình sửa thử `> 0` thành `>= 0` để chắc chắn test bắt được lỗi.
* **Đề xuất AI đã từ chối và lý do:**
  * *Từ chối:* AI gợi ý đổi đường dẫn route trong `backend/app/main.py` từ `@app.get("/sections")` thành `@app.get("/api/sections")` để khớp với URL gọi từ React.
  * *Lý do:* Sai kiến trúc reverse proxy của hệ thống. Trong Docker Compose, Nginx ở cổng `8080` đã cấu hình `proxy_pass` tự động cắt tiền tố `/api/` trước khi chuyển tiếp vào FastAPI ở cổng `8000`. Nếu đổi route trong Backend sẽ gây lỗi `404 Not Found` toàn bộ hệ thống.
* **Đánh giá bảo mật (Security Gate):**
  * **Authentication / Authorization:** Hệ thống hiện tại **chưa có** cơ chế đăng nhập và phân quyền thực sự (ô nhập mã sinh viên chỉ dùng để chọn dữ liệu thực hành).
  * **Kiểm soát rủi ro:** Không đưa hệ thống nguyên trạng với dữ liệu thật lên Internet. Nếu triển khai public demo, bắt buộc dùng dữ liệu giả lập riêng biệt và bật biến môi trường `DEMO_READ_ONLY=1` (thông qua `demo_read_only_guard`) để chặn mọi thao tác ghi (`POST`/`DELETE`) từ phía Backend với mã lỗi `HTTP 403`.
  * **Kiểm tra Secret:** Đã chạy `git check-ignore -v` xác nhận các tệp `.env`, `.env.docker`, `.env.local` không bị đưa vào lịch sử commit.

---

## 4. Release / Demo & Hướng dẫn dựng lại

* **URL Local (Docker Compose):** `http://127.0.0.1:8080` (API docs nội bộ: `http://127.0.0.1:8000/docs`)
* **Bản phát hành ứng viên:** Commit `342c163` · Tag `v0.7.0-rc1` (Reviewer: Thắng)
* **Known Issues / Giới hạn kỹ thuật:**
  * Cơ chế lọc hiện tại thực hiện ở tầng ứng dụng (Python) sau khi tải toàn bộ danh sách lớp từ PostgreSQL. Với dữ liệu lớn trong môi trường production, cần đẩy điều kiện `WHERE` (dùng parameterized query) và phân trang (`LIMIT`/`OFFSET`) xuống câu lệnh SQL.
  * PostgreSQL phục vụ thực hành vẫn đang chạy trực tiếp trên máy host.
* **Lệnh dựng lại và kiểm chứng nhanh từ repository:**
  ```bash
  # 1. Chạy kiểm thử tự động Backend & Frontend
  python -m pytest backend/tests -q
  cd frontend && npm test && npm run build && cd ..

  # 2. Khởi chạy toàn bộ dịch vụ qua Docker Compose
  docker compose up --build -d

  # 3. Chạy smoke test kiểm tra luồng đọc qua Nginx
  python scripts/smoke_release.py
  ```