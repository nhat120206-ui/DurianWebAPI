# API Specification – Hệ thống Chẩn đoán Bệnh Sầu Riêng

> Tài liệu đặc tả các API của dự án **Hệ thống Chẩn đoán Bệnh Sầu Riêng**.  
> Phiên bản OpenAPI tham chiếu: **3.1.0** · Phiên bản API: **0.1.0**

## 1. Tổng quan

API cung cấp các chức năng phục vụ hệ thống chẩn đoán bệnh sầu riêng, bao gồm xác thực người dùng, quản lý hồ sơ, tải ảnh và nhận kết quả chẩn đoán, tra cứu lịch sử, tra cứu thông tin bệnh, quản trị người dùng, quản lý bệnh và phương pháp điều trị, quản lý mô hình AI và thống kê.

| Thuộc tính | Giá trị |
|---|---|
| Tên hệ thống | Hệ thống Chẩn đoán Bệnh Sầu Riêng |
| Phiên bản API | 0.1.0 |
| Chuẩn mô tả | OpenAPI 3.1.0 |
| Tổng số đường dẫn | 19 |
| Tổng số thao tác API | 21 |
| Cơ chế xác thực được khai báo | HTTP Basic Authentication |

### 1.1. Địa chỉ API

Khi chạy backend trên máy phát triển theo cấu hình mặc định:

```text
http://localhost:8000
```

Tài liệu Swagger UI:

```text
http://localhost:8000/docs
```

Trang OpenAPI JSON:

```text
http://localhost:8000/openapi.json
```

> Khi triển khai ở môi trường khác, thay `localhost:8000` bằng địa chỉ máy chủ và cổng tương ứng.

## 2. Quy ước chung

### 2.1. Các phương thức HTTP

| Phương thức | Mục đích |
|---|---|
| `GET` | Lấy thông tin hoặc danh sách dữ liệu |
| `POST` | Tạo dữ liệu hoặc thực hiện một thao tác |
| `PUT` | Cập nhật dữ liệu |
| `DELETE` | Xóa dữ liệu |

### 2.2. Xác thực

Các endpoint được đánh dấu **HTTP Basic** yêu cầu thông tin xác thực theo cơ chế HTTP Basic Authentication.

Trong Swagger UI, chọn **Authorize** và nhập thông tin đăng nhập theo cấu hình backend. Với các request tự xây dựng, gửi header `Authorization` theo chuẩn Basic Authentication.

Một số endpoint trong OpenAPI không khai báo yêu cầu xác thực. Điều này chỉ phản ánh đặc tả hiện tại; không nên suy luận rằng endpoint đó chắc chắn được bảo vệ hoặc không được bảo vệ bởi các lớp kiểm tra khác trong mã nguồn.

### 2.3. Định dạng dữ liệu

| Content-Type | Cách sử dụng |
|---|---|
| `application/json` | Dữ liệu JSON trả về hoặc gửi đi khi endpoint định nghĩa body JSON |
| `application/x-www-form-urlencoded` | Dữ liệu biểu mẫu dạng key-value |
| `multipart/form-data` | Gửi biểu mẫu có tệp tải lên |
| `text/html` | Nội dung HTML |

### 2.4. Mã trạng thái HTTP

| Mã | Ý nghĩa |
|---|---|
| `200` | Yêu cầu được xử lý thành công |
| `422` | Dữ liệu đầu vào không hợp lệ hoặc không đáp ứng kiểm tra validation |

Các mã trạng thái khác có thể được backend trả về tùy trường hợp xử lý, chẳng hạn lỗi xác thực, không tìm thấy tài nguyên hoặc lỗi máy chủ. Cần đối chiếu mã nguồn backend để mô tả đầy đủ các trường hợp này.

---

## 3. Danh sách API

### 3.1. Trang chủ và trạng thái mô hình AI

| Method | Endpoint | Xác thực | Chức năng |
|---|---|---|---|
| `GET` | `/` | Không khai báo | Trả về trang chủ của hệ thống |
| `GET` | `/api/model-status` | HTTP Basic | Kiểm tra hệ thống đã có mô hình AI hoạt động hay chưa |

#### `GET /`

- **Mục đích:** Truy cập trang chủ.
- **Thành công:** `200 OK`.
- **Kiểu dữ liệu trả về:** `text/html`.

#### `GET /api/model-status`

- **Mục đích:** Kiểm tra trạng thái sẵn sàng của mô hình AI.
- **Xác thực:** HTTP Basic.
- **Thành công:** `200 OK`.
- **Kiểu dữ liệu trả về:** `application/json`.

### 3.2. Xác thực và quản lý hồ sơ người dùng

| Method | Endpoint | Xác thực | Chức năng |
|---|---|---|---|
| `POST` | `/api/auth/login` | Không khai báo | Đăng nhập |
| `POST` | `/api/auth/register` | Không khai báo | Đăng ký tài khoản |
| `PUT` | `/api/profile/{user_id}` | HTTP Basic | Cập nhật hồ sơ người dùng |

#### `POST /api/auth/login`

- **Mục đích:** Gửi thông tin đăng nhập.
- **Content-Type:** `application/x-www-form-urlencoded`.
- **Tham số đầu vào:**

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---:|---|
| `email` | string | Có | Địa chỉ email |
| `password` | string | Có | Mật khẩu |

- **Phản hồi được khai báo:** `200 OK`; `422` nếu dữ liệu đầu vào không hợp lệ.

#### `POST /api/auth/register`

- **Mục đích:** Đăng ký tài khoản mới.
- **Content-Type:** `application/x-www-form-urlencoded`.
- **Tham số đầu vào:**

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---:|---|
| `full_name` | string | Có | Họ và tên |
| `email` | string | Có | Địa chỉ email |
| `password` | string | Có | Mật khẩu |
| `confirm_password` | string | Có | Xác nhận mật khẩu |

- **Phản hồi được khai báo:** `200 OK`; `422` nếu dữ liệu đầu vào không hợp lệ.

#### `PUT /api/profile/{user_id}`

- **Mục đích:** Cập nhật thông tin hồ sơ hoặc mật khẩu người dùng.
- **Xác thực:** HTTP Basic.
- **Tham số đường dẫn:**

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---:|---|
| `user_id` | integer | Có | ID người dùng cần cập nhật |

- **Content-Type:** `application/x-www-form-urlencoded`.
- **Tham số biểu mẫu:**

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---:|---|
| `full_name` | string / null | Không | Họ và tên mới |
| `current_password` | string / null | Không | Mật khẩu hiện tại |
| `new_password` | string / null | Không | Mật khẩu mới |

- **Phản hồi được khai báo:** `200 OK`; `422` nếu dữ liệu đầu vào không hợp lệ.

### 3.3. Chẩn đoán bệnh và lịch sử chẩn đoán

| Method | Endpoint | Xác thực | Chức năng |
|---|---|---|---|
| `POST` | `/api/diagnose` | HTTP Basic | Tải ảnh lên và thực hiện chẩn đoán |
| `GET` | `/api/history/{user_id}` | HTTP Basic | Xem lịch sử chẩn đoán của người dùng |
| `DELETE` | `/api/history/{diagnosis_id}` | HTTP Basic | Xóa một bản ghi lịch sử chẩn đoán |
| `POST` | `/api/diagnose/{diagnosis_id}/feedback` | HTTP Basic | Gửi phản hồi về kết quả chẩn đoán |

#### `POST /api/diagnose`

- **Mục đích:** Tiếp nhận ảnh và thực hiện dự đoán bệnh trên cây sầu riêng.
- **Xác thực:** HTTP Basic.
- **Content-Type:** `multipart/form-data`.
- **Tham số đầu vào:**

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---:|---|
| `user_id` | integer | Có | ID người dùng thực hiện chẩn đoán |
| `file` | file/binary | Có | Ảnh cần chẩn đoán |

- **Phản hồi được khai báo:** `200 OK`; `422` nếu dữ liệu đầu vào không hợp lệ.

#### `GET /api/history/{user_id}`

- **Mục đích:** Lấy danh sách lịch sử chẩn đoán theo người dùng.
- **Xác thực:** HTTP Basic.
- **Tham số đường dẫn:**

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---:|---|
| `user_id` | integer | Có | ID người dùng |

- **Phản hồi được khai báo:** `200 OK`; `422` nếu tham số không hợp lệ.

#### `DELETE /api/history/{diagnosis_id}`

- **Mục đích:** Xóa bản ghi chẩn đoán được chỉ định.
- **Xác thực:** HTTP Basic.
- **Tham số đường dẫn:**

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---:|---|
| `diagnosis_id` | integer | Có | ID bản ghi chẩn đoán |

- **Phản hồi được khai báo:** `200 OK`; `422` nếu tham số không hợp lệ.

#### `POST /api/diagnose/{diagnosis_id}/feedback`

- **Mục đích:** Gửi phản hồi về tính chính xác của kết quả chẩn đoán.
- **Xác thực:** HTTP Basic.
- **Tham số đường dẫn:**

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---:|---|
| `diagnosis_id` | integer | Có | ID bản ghi chẩn đoán |

- **Content-Type:** `application/x-www-form-urlencoded`.
- **Tham số biểu mẫu:**

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---:|---|
| `is_correct` | boolean | Có | Kết quả dự đoán có chính xác hay không |
| `actual_disease_id` | integer / null | Không | ID bệnh thực tế được xác nhận |

- **Phản hồi được khai báo:** `200 OK`; `422` nếu dữ liệu đầu vào không hợp lệ.

### 3.4. Tra cứu thông tin bệnh

| Method | Endpoint | Xác thực | Chức năng |
|---|---|---|---|
| `GET` | `/api/diseases` | Không khai báo | Lấy danh sách bệnh hoặc tìm kiếm theo từ khóa |

#### `GET /api/diseases`

- **Mục đích:** Tra cứu thông tin bệnh.
- **Tham số truy vấn:**

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---:|---|
| `keyword` | string / null | Không | Từ khóa tìm kiếm bệnh |

- **Phản hồi được khai báo:** `200 OK`; `422` nếu tham số không hợp lệ.

Ví dụ đường dẫn:

```http
GET /api/diseases?keyword=anthracnose
```

### 3.5. Quản lý người dùng dành cho quản trị viên

| Method | Endpoint | Xác thực | Chức năng |
|---|---|---|---|
| `GET` | `/api/admin/users` | HTTP Basic | Lấy danh sách người dùng |
| `POST` | `/api/admin/users` | HTTP Basic | Tạo tài khoản người dùng |
| `PUT` | `/api/admin/users/{user_id}` | HTTP Basic | Cập nhật tài khoản người dùng |
| `POST` | `/api/admin/users/{user_id}/toggle-lock` | HTTP Basic | Thay đổi trạng thái khóa tài khoản |

#### `GET /api/admin/users`

- **Mục đích:** Lấy danh sách tài khoản người dùng.
- **Xác thực:** HTTP Basic.
- **Phản hồi được khai báo:** `200 OK`.

#### `POST /api/admin/users`

- **Mục đích:** Tạo tài khoản người dùng từ chức năng quản trị.
- **Xác thực:** HTTP Basic.
- **Content-Type:** `application/x-www-form-urlencoded`.
- **Tham số đầu vào:**

| Tên | Kiểu dữ liệu | Bắt buộc | Giá trị mặc định / mô tả |
|---|---|---:|---|
| `full_name` | string | Có | Họ và tên |
| `email` | string | Có | Địa chỉ email |
| `password` | string | Có | Mật khẩu |
| `role` | string | Không | Mặc định: `User` |

- **Phản hồi được khai báo:** `200 OK`; `422` nếu dữ liệu đầu vào không hợp lệ.

#### `PUT /api/admin/users/{user_id}`

- **Mục đích:** Cập nhật thông tin tài khoản.
- **Xác thực:** HTTP Basic.
- **Tham số đường dẫn:**

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---:|---|
| `user_id` | integer | Có | ID người dùng cần cập nhật |

- **Content-Type:** `application/x-www-form-urlencoded`.
- **Tham số biểu mẫu:**

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---:|---|
| `full_name` | string | Có | Họ và tên |
| `email` | string | Có | Địa chỉ email |
| `role` | string | Có | Vai trò tài khoản |
| `password` | string / null | Không | Mật khẩu mới nếu cần thay đổi |

- **Phản hồi được khai báo:** `200 OK`; `422` nếu dữ liệu đầu vào không hợp lệ.

#### `POST /api/admin/users/{user_id}/toggle-lock`

- **Mục đích:** Thay đổi trạng thái khóa/mở khóa tài khoản.
- **Xác thực:** HTTP Basic.
- **Tham số đường dẫn:**

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---:|---|
| `user_id` | integer | Có | ID tài khoản cần thay đổi trạng thái |

- **Content-Type:** `application/x-www-form-urlencoded`.
- **Tham số biểu mẫu:**

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---:|---|
| `current_admin_id` | integer | Có | ID quản trị viên thực hiện thao tác |

- **Phản hồi được khai báo:** `200 OK`; `422` nếu dữ liệu đầu vào không hợp lệ.

### 3.6. Quản lý bệnh và phương pháp điều trị

| Method | Endpoint | Xác thực | Chức năng |
|---|---|---|---|
| `POST` | `/api/admin/diseases` | HTTP Basic | Thêm mới hoặc cập nhật thông tin bệnh |
| `POST` | `/api/admin/treatments` | HTTP Basic | Thêm phương pháp điều trị |
| `DELETE` | `/api/admin/treatments/{treatment_id}` | HTTP Basic | Xóa phương pháp điều trị |

#### `POST /api/admin/diseases`

- **Mục đích:** Thêm mới hoặc cập nhật thông tin bệnh.
- **Xác thực:** HTTP Basic.
- **Content-Type:** `application/x-www-form-urlencoded`.
- **Tham số biểu mẫu:**

| Tên | Kiểu dữ liệu | Bắt buộc | Giá trị mặc định / mô tả |
|---|---|---:|---|
| `disease_id` | integer / null | Không | ID bệnh; có thể để trống khi thêm mới |
| `disease_name` | string | Có | Tên bệnh |
| `symptoms` | string | Không | Mặc định chuỗi rỗng; triệu chứng |
| `description` | string | Không | Mặc định chuỗi rỗng; mô tả bệnh |

- **Phản hồi được khai báo:** `200 OK`; `422` nếu dữ liệu đầu vào không hợp lệ.

#### `POST /api/admin/treatments`

- **Mục đích:** Thêm phương pháp điều trị cho bệnh.
- **Xác thực:** HTTP Basic.
- **Content-Type:** `application/x-www-form-urlencoded`.
- **Tham số biểu mẫu:**

| Tên | Kiểu dữ liệu | Bắt buộc | Giá trị mặc định / mô tả |
|---|---|---:|---|
| `disease_id` | integer | Có | ID bệnh liên quan |
| `treatment_name` | string | Có | Tên phương pháp điều trị |
| `treatment_type` | string | Có | Loại phương pháp điều trị |
| `description` | string | Không | Mặc định chuỗi rỗng; mô tả |
| `prevention` | string | Không | Mặc định chuỗi rỗng; biện pháp phòng ngừa |

- **Phản hồi được khai báo:** `200 OK`; `422` nếu dữ liệu đầu vào không hợp lệ.

#### `DELETE /api/admin/treatments/{treatment_id}`

- **Mục đích:** Xóa phương pháp điều trị.
- **Xác thực:** HTTP Basic.
- **Tham số đường dẫn:**

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---:|---|
| `treatment_id` | integer | Có | ID phương pháp điều trị |

- **Phản hồi được khai báo:** `200 OK`; `422` nếu tham số không hợp lệ.

### 3.7. Quản lý mô hình AI và thống kê

| Method | Endpoint | Xác thực | Chức năng |
|---|---|---|---|
| `GET` | `/api/admin/models` | HTTP Basic | Lấy danh sách mô hình AI |
| `POST` | `/api/admin/models` | HTTP Basic | Tải lên thông tin và tệp mô hình AI |
| `POST` | `/api/admin/models/{model_id}/activate` | HTTP Basic | Kích hoạt mô hình AI |
| `GET` | `/api/admin/stats` | HTTP Basic | Lấy dữ liệu thống kê hệ thống |

#### `GET /api/admin/models`

- **Mục đích:** Lấy danh sách mô hình AI được quản lý trong hệ thống.
- **Xác thực:** HTTP Basic.
- **Phản hồi được khai báo:** `200 OK`.

#### `POST /api/admin/models`

- **Mục đích:** Tải lên tệp mô hình AI cùng thông tin liên quan.
- **Xác thực:** HTTP Basic.
- **Content-Type:** `multipart/form-data`.
- **Tham số đầu vào:**

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---:|---|
| `model_name` | string | Có | Tên mô hình |
| `version` | string | Có | Phiên bản mô hình |
| `accuracy` | number | Có | Độ chính xác |
| `f1_score` | number | Có | Chỉ số F1-score |
| `file` | file/binary | Có | Tệp mô hình AI |
| `file_format` | string | Có | Định dạng tệp |
| `file_size` | integer / null | Không | Kích thước tệp |
| `source` | string / null | Không | Nguồn mô hình |
| `description` | string / null | Không | Mô tả mô hình |

- **Ghi chú:** Mô tả endpoint trong OpenAPI đề cập việc tiếp nhận tệp mô hình PyTorch (`.pth`/`.pt`) cùng thông tin huấn luyện.
- **Phản hồi được khai báo:** `200 OK`; `422` nếu dữ liệu đầu vào không hợp lệ.

#### `POST /api/admin/models/{model_id}/activate`

- **Mục đích:** Kích hoạt mô hình AI được chọn.
- **Xác thực:** HTTP Basic.
- **Tham số đường dẫn:**

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---:|---|
| `model_id` | integer | Có | ID mô hình cần kích hoạt |

- **Phản hồi được khai báo:** `200 OK`; `422` nếu tham số không hợp lệ.

#### `GET /api/admin/stats`

- **Mục đích:** Lấy dữ liệu thống kê phục vụ trang quản trị.
- **Xác thực:** HTTP Basic.
- **Phản hồi được khai báo:** `200 OK`.

---

## 4. Tổng hợp API theo nhóm chức năng

| Nhóm chức năng | Số API | Endpoint |
|---|---:|---|
| Trang chủ và trạng thái mô hình | 2 | `/`, `/api/model-status` |
| Xác thực và hồ sơ người dùng | 3 | `/api/auth/*`, `/api/profile/{user_id}` |
| Chẩn đoán và lịch sử | 4 | `/api/diagnose*`, `/api/history/*` |
| Tra cứu bệnh | 1 | `/api/diseases` |
| Quản trị người dùng | 4 | `/api/admin/users*` |
| Quản lý bệnh và điều trị | 3 | `/api/admin/diseases`, `/api/admin/treatments*` |
| Quản lý mô hình và thống kê | 4 | `/api/admin/models*`, `/api/admin/stats` |
| **Tổng cộng** | **21** | **19 đường dẫn** |

## 5. Lưu ý về đặc tả phản hồi

Tệp OpenAPI hiện tại khai báo mã phản hồi thành công `200` và một số trường hợp validation `422`. Tuy nhiên, schema nội dung phản hồi của nhiều endpoint đang để trống (`{}`). Vì vậy, tài liệu này chỉ mô tả mã trạng thái và kiểu nội dung ở mức được đặc tả, không tự suy diễn cấu trúc JSON trả về.

Để tài liệu phản ánh đầy đủ dữ liệu thực tế, cần bổ sung `response_model` hoặc khai báo schema phản hồi tương ứng trong backend FastAPI, sau đó tạo/cập nhật lại OpenAPI. Các trường hợp lỗi nghiệp vụ như sai thông tin đăng nhập, không đủ quyền, không tìm thấy dữ liệu hoặc lỗi xử lý ảnh cũng nên được khai báo rõ nếu backend có hỗ trợ.

## 6. Cách kiểm tra API

1. Khởi động backend theo hướng dẫn trong `README.md`.
2. Mở Swagger UI tại `http://localhost:8000/docs`.
3. Chọn endpoint cần kiểm tra.
4. Nhấn **Try it out**.
5. Nhập các tham số hoặc tải tệp theo yêu cầu của endpoint.
6. Với endpoint yêu cầu HTTP Basic, nhấn **Authorize** và cung cấp thông tin xác thực.
7. Nhấn **Execute** để gửi request và xem response.

---

*Tài liệu được tổng hợp từ đặc tả OpenAPI 3.1.0 của dự án. Khi API thay đổi, cần cập nhật lại tài liệu để bảo đảm nội dung đồng nhất với mã nguồn backend.*
