# Đặc tả tính năng: Lọc danh sách lớp học phần (CourseHub - Buổi 7)

## 1. Bối cảnh và Mục tiêu nghiệp vụ
- **Bối cảnh:** Ở các buổi trước, chức năng *"Chỉ hiện lớp còn chỗ"* trên giao diện React hoạt động bằng cách tải toàn bộ danh sách lớp từ `GET /sections` về trình duyệt rồi mới lọc cục bộ trên state của client.
- **Mục tiêu:** Chuyển logic lọc danh sách lớp học phần sang phía Backend API thông qua các query parameter tùy chọn trên endpoint `GET /sections`, giúp chuẩn hóa hợp đồng API và giữ tương thích hoàn toàn với hệ thống hiện tại.

---

## 2. Hợp đồng API (API Contract)

- **Endpoint:** `GET /sections` (truy cập qua Nginx reverse proxy tại `GET /api/sections`)
- **Query Parameters (Tùy chọn):**
  - `available_only` (`boolean`, mặc định: `false`): Nếu `true`, chỉ trả về các lớp còn chỗ trống (`remaining > 0`).
  - `course_code` (`string | null`, mặc định: `null`): Lọc theo mã học phần; không phân biệt chữ hoa/thường và tự động loại bỏ khoảng trắng thừa ở hai đầu.

### Bảng kịch bản Request & Response mong đợi

| Request HTTP | Kỳ vọng Response & Status Code |
| :--- | :--- |
| `GET /sections` | **HTTP 200:** Trả về toàn bộ danh sách và giữ nguyên thứ tự như trước khi sửa. |
| `GET /sections?available_only=true` | **HTTP 200:** Chỉ trả về các dòng có `remaining > 0` (có thể trả về mảng rỗng `[]`). |
| `GET /sections?course_code=INT2204` | **HTTP 200:** Chỉ trả về các lớp thuộc học phần `INT2204`; chấp nhận chữ thường hoặc khoảng trắng (vd: `" int2204 "`). |
| `GET /sections?course_code=INT2204&available_only=true` | **HTTP 200:** Trả về các lớp thỏa mãn đồng thời cả hai điều kiện; giữ nguyên tên các trường JSON. |
| `GET /sections?course_code=INT9999` | **HTTP 200:** Không có lớp phù hợp $\rightarrow$ trả về mảng rỗng `[]`, **tuyệt đối không** đổi thành lỗi `404`. |

---

## 3. Tiêu chí nghiệm thu (Acceptance Criteria)

- **AC1 – Tương thích mặc định (Không tham số):** Khi gọi `GET /sections` không kèm tham số, dữ liệu trả về, tên trường JSON (`class_id`, `course_code`, `capacity`, `enrolled`, `remaining`) và thứ tự hiển thị phải giữ nguyên 100% so với Buổi 6.
- **AC2 – Lọc lớp còn chỗ (`available_only=true`):** Kết quả trả về không được chứa bất kỳ lớp nào có `remaining <= 0`.
- **AC3 – Lọc theo mã học phần (`course_code`):** So khớp chính xác mã học phần sau khi đã chuẩn hóa (cắt khoảng trắng đầu/cuối và không phân biệt hoa/thường).
- **AC4 – Xử lý tập kết quả rỗng:** Khi không có lớp học phần nào thỏa mãn điều kiện lọc, API phải trả về `[]` kèm mã trạng thái `HTTP 200`.
- **AC5 – Bất biến CSDL và Nghiệp vụ ghi:** Không thay đổi cấu trúc bảng, view (`v_section_summary`), dữ liệu mẫu hiện có; không làm ảnh hưởng đến các endpoint `POST /enrollments`, `DELETE /enrollments`, giao dịch (transaction), khóa dòng (`FOR UPDATE`) hay mã lỗi `HTTP 409 Conflict`.
- **AC6 – Kết nối Frontend React:** Khi người dùng bật/tắt checkbox *"Chỉ hiện lớp còn chỗ"*, trình duyệt phải gửi request HTTP mới có/không có query parameter `?available_only=true` lên server và hiển thị kết quả từ API, thay vì lọc mảng state tại client.

---

## 4. Ranh giới phạm vi (Scope Boundaries)

- **Không làm:**
  - Không đổi prefix route trong FastAPI thành `/api/sections` (việc định tuyến `/api/*` do Nginx đảm nhiệm).
  - Không thay đổi kiến trúc truy vấn SQL hiện tại trong bài cơ sở (lọc bằng hàm thuần Python trên tập kết quả đã đọc; ghi nhận đây là application-level filtering, chưa tối ưu cho bảng lớn như SQL `WHERE` + phân trang).
  - Không chạy lại script khởi tạo schema hoặc reset dữ liệu trong bảng `enrollments` và `enrollment_events`.

---

## 5. Bộ dữ liệu mẫu cho Unit Test (Input $\rightarrow$ Expected Output)

Dữ liệu đầu vào giả lập (`ROWS`) dùng để kiểm thử hàm `filter_sections` độc lập với PostgreSQL:

```json
[
  {"class_id": "WEB-01", "course_code": "INT2204", "remaining": 0},
  {"class_id": "WEB-02", "course_code": "INT2204", "remaining": 2},
  {"class_id": "DM-01",  "course_code": "INT2205", "remaining": 1}
]
```

### Các trường hợp kiểm thử (Test Cases)
1. **Mặc định (Không truyền tham số):**
   - *Input:* `filter_sections(ROWS)`
   - *Expected Output:* `["WEB-01", "WEB-02", "DM-01"]` (Giữ nguyên số lượng và thứ tự gốc).
2. **Chỉ lấy lớp còn chỗ:**
   - *Input:* `filter_sections(ROWS, available_only=True)`
   - *Expected Output:* `["WEB-02", "DM-01"]` (Loại bỏ `WEB-01` vì `remaining = 0`).
3. **Lọc theo mã học phần (chữ thường + khoảng trắng):**
   - *Input:* `filter_sections(ROWS, course_code=" int2204 ")`
   - *Expected Output:* `["WEB-01", "WEB-02"]`.
4. **Kết hợp cả hai bộ lọc:**
   - *Input:* `filter_sections(ROWS, course_code="INT2204", available_only=True)`
   - *Expected Output:* `["WEB-02"]`.
5. **Mã học phần không tồn tại (Kết quả rỗng):**
   - *Input:* `filter_sections(ROWS, course_code="INT9999")`
   - *Expected Output:* `[]`.
6. **Tính bất biến dữ liệu (Immutability):**
   - *Input:* Gọi `filter_sections(ROWS, available_only=True)`
   - *Expected Output:* Danh sách `ROWS` ban đầu không bị thay đổi cấu trúc hay giá trị các phần tử bên trong.