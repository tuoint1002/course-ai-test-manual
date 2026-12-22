# SRS – Module Đăng nhập (Login)

**Hệ thống:** Perfex CRM | Anh Tester Demo
**URL:** https://crm.anhtester.com/admin/authentication
**Phiên bản tài liệu:** 1.0
**Ngày lập:** 2026-12-09
**Phương pháp lập:** Khảo sát giao diện trang Login và Forgot Password; sau đó người dùng tự đăng nhập tài khoản `admin@example.com` trong trình duyệt, Claude chỉ đọc trang đích (chỉ đọc, không thao tác dữ liệu). Xem mục 9 về các điểm chưa kiểm chứng.

> **Quy ước nguồn thông tin:**
> - **[Quan sát]**: xác nhận trực tiếp trên giao diện/HTML của trang.
> - **[Xác nhận sau đăng nhập]**: xác nhận khi đăng nhập thành công bằng tài khoản test.
> - **[Suy luận]**: dựa trên hành vi chuẩn của Perfex CRM / thông lệ ứng dụng web, **cần kiểm chứng** khi test.

---

## 1. Giới thiệu

### 1.1 Mục đích
Tài liệu mô tả yêu cầu chức năng và phi chức năng của module Đăng nhập, làm cơ sở để thiết kế test case thủ công và tự động.

### 1.2 Phạm vi
- **Trong phạm vi:** màn hình Login (khu vực Admin/Staff), checkbox Remember me, liên kết Forgot Password, màn hình Forgot Password.
- **Ngoài phạm vi:** Đăng nhập khu vực Customer (client portal), đăng xuất, quản lý nhân viên/phân quyền, nội dung Dashboard sau đăng nhập.

### 1.3 Đối tượng sử dụng
| Vai trò | Mô tả |
|---|---|
| Staff / Admin | Nhân viên nội bộ truy cập khu vực `/admin` |

### 1.4 Thuật ngữ
| Thuật ngữ | Giải thích |
|---|---|
| CSRF | Cross-Site Request Forgery – token chống giả mạo request |
| SRS | Software Requirements Specification |

### 1.5 Dữ liệu test (do người dùng cung cấp)
| Trường | Giá trị |
|---|---|
| Email | `admin@example.com` |
| Mật khẩu | `123456` |

> Dùng cho môi trường demo. Không dùng cho môi trường production.

---

## 2. Mô tả tổng quan

### 2.1 Bối cảnh
Login là cổng vào khu vực quản trị. Người dùng chưa xác thực không được truy cập các trang `/admin/*`.

### 2.2 Giả định & ràng buộc
- Trình duyệt hỗ trợ JavaScript và cookie.
- Tài khoản do quản trị viên tạo sẵn; **không có chức năng tự đăng ký** trên trang Login [Quan sát: không có link Sign up].
- Giao diện ngôn ngữ tiếng Anh (`lang="en"`) [Quan sát].

---

## 3. Giao diện màn hình Login [Quan sát]

**URL:** `GET /admin/authentication`
**Tiêu đề trang:** `Perfex CRM | Anh Tester Demo - Login`

| # | Thành phần | Loại | HTML name/id | Ghi chú |
|---|---|---|---|---|
| 1 | Logo (link về `/`) | Link + ảnh | – | alt: "Perfex CRM \| Anh Tester Demo" |
| 2 | Tiêu đề "Login" | Heading | – | |
| 3 | Email Address | Input `type=email` | `email` / `email` | Không có `required` HTML, không placeholder, không maxlength |
| 4 | Password | Input `type=password` | `password` / `password` | Không có `required` HTML, không placeholder, không maxlength |
| 5 | Remember me | Checkbox | `remember` / `remember` | Mặc định bỏ chọn; value = `estimate` |
| 6 | Nút Login | Button `type=submit` | – | Gửi form |
| 7 | Forgot Password? | Link | – | → `/admin/authentication/forgot_password` |
| 8 | CSRF token | Input hidden | `csrf_token_name` | Gửi kèm form |

**Form:** `POST https://crm.anhtester.com/admin/authentication`

**Không có** trên màn hình: nút hiện/ẩn mật khẩu, CAPTCHA, đăng nhập mạng xã hội, link đăng ký, placeholder.

---

## 4. Yêu cầu chức năng

### FR-LOGIN-01: Hiển thị trang đăng nhập
| | |
|---|---|
| **Mô tả** | Khi truy cập `/admin/authentication` lúc chưa đăng nhập, hệ thống hiển thị form Login đầy đủ các thành phần ở mục 3. |
| **Tiền điều kiện** | Chưa có phiên đăng nhập hợp lệ |
| **Tiêu chí chấp nhận** | Hiển thị đủ logo, tiêu đề, 2 trường nhập, checkbox, nút Login, link Forgot Password; hai trường rỗng; checkbox bỏ chọn. |

### FR-LOGIN-02: Đăng nhập thành công
| | |
|---|---|
| **Mô tả** | Nhập email và mật khẩu đúng của tài khoản đang hoạt động, bấm Login → xác thực thành công và chuyển vào khu vực Admin. |
| **Tiền điều kiện** | Tài khoản tồn tại, đang active |
| **Luồng chính** | 1. Nhập email. 2. Nhập mật khẩu. 3. Bấm Login (hoặc Enter). 4. Hệ thống xác thực. 5. Tạo phiên, chuyển hướng tới Dashboard `https://crm.anhtester.com/admin/` [Xác nhận sau đăng nhập]. |
| **Hậu điều kiện** | Có phiên đăng nhập; truy cập được `/admin/*` |
| **Tiêu chí chấp nhận** | - Chuyển tới URL `/admin/`, tiêu đề tab `Dashboard` [Xác nhận]. <br>- Hiển thị menu trái: Dashboard, Customers, Projects, Tasks, Contracts, Sales, Subscriptions, Expenses, Support, Leads, Estimate Request, Knowledge Base, Utilities, Reports [Xác nhận]. <br>- Hiển thị widget thống kê (Invoices Awaiting Payment, Converted Leads, Projects In Progress, Tasks Not Finished) [Xác nhận]. <br>- Hoạt động gần đây ghi tên người dùng "Admin Example" [Xác nhận] → tài khoản `admin@example.com` có họ tên "Admin Example". <br>- Menu người dùng có My Profile (`/admin/profile`), Edit Profile (`/admin/staff/edit_profile`), Logout [Xác nhận]. |

### FR-LOGIN-03: Đăng nhập thất bại – thông tin sai
| | |
|---|---|
| **Mô tả** | Email không tồn tại hoặc mật khẩu sai → không đăng nhập, ở lại trang Login và hiển thị thông báo lỗi. |
| **Tiêu chí chấp nhận** | - Hiển thị thông báo lỗi dạng "Invalid email or password" [Suy luận – cần xác nhận text chính xác]. <br>- Thông báo **không** tiết lộ email có tồn tại hay không. <br>- Không tạo phiên. |

### FR-LOGIN-04: Kiểm tra dữ liệu đầu vào
| | |
|---|---|
| **Mô tả** | Kiểm tra dữ liệu trước/sau khi gửi form. |
| **Quy tắc** | - Email: bắt buộc, đúng định dạng email (trường `type=email` → trình duyệt kiểm tra định dạng). <br>- Password: bắt buộc. <br>- Hai trường **không** có thuộc tính `required` ở HTML [Quan sát] → việc bắt buộc nhập do server-side validate [Suy luận]; cần kiểm chứng thông báo khi để trống. |

### FR-LOGIN-05: Remember me
| | |
|---|---|
| **Mô tả** | Khi tick "Remember me" và đăng nhập thành công, hệ thống ghi nhớ phiên lâu hơn (cookie dài hạn); đóng/mở lại trình duyệt vẫn còn phiên. |
| **Tiêu chí chấp nhận** | - Không tick: phiên kết thúc khi đóng trình duyệt/hết hạn phiên [Suy luận]. <br>- Tick: cookie ghi nhớ được tạo, còn hiệu lực sau khi mở lại trình duyệt [Suy luận]. |

### FR-LOGIN-06: Quên mật khẩu
| | |
|---|---|
| **Mô tả** | Link "Forgot Password?" dẫn tới `/admin/authentication/forgot_password` [Quan sát]. |
| **Màn hình** | Tiêu đề "Forgot Password"; trường Email Address (`type=email`); nút "Confirm" [Quan sát]. |
| **Hành vi** | Nhập email hợp lệ → hệ thống gửi email chứa liên kết đặt lại mật khẩu [Suy luận]. Email không tồn tại → hiển thị thông báo lỗi [Suy luận]. |

### FR-LOGIN-07: Bảo vệ truy cập
| | |
|---|---|
| **Mô tả** | Truy cập trực tiếp trang `/admin/*` khi chưa đăng nhập → chuyển hướng về trang Login. |
| **Tiêu chí chấp nhận** | - Request không kèm cookie tới `/admin/` và `/admin/projects` đều bị chuyển hướng tới `https://crm.anhtester.com/admin/authentication` (HTTP 200 sau redirect) [Xác nhận bằng request không cookie]. <br>- Không xem được nội dung trang admin. <br>- Sau khi đăng nhập có thể quay lại trang đã yêu cầu [Suy luận – chưa kiểm chứng]. |

### FR-LOGIN-08: Người dùng đã đăng nhập truy cập trang Login
| | |
|---|---|
| **Mô tả** | Khi đã có phiên hợp lệ mà vào `/admin/authentication` → chuyển hướng thẳng vào Dashboard `https://crm.anhtester.com/admin/` [Xác nhận]. |

### FR-LOGIN-09: Tài khoản bị vô hiệu hóa
| | |
|---|---|
| **Mô tả** | Tài khoản bị đặt inactive nhập đúng thông tin vẫn không đăng nhập được và nhận thông báo phù hợp [Suy luận]. |

### FR-LOGIN-10: Hạn chế đăng nhập sai nhiều lần
| | |
|---|---|
| **Mô tả** | Perfex CRM có cơ chế chặn tạm thời khi sai mật khẩu liên tiếp nhiều lần (theo cấu hình hệ thống) [Suy luận]. |
| **Tiêu chí chấp nhận** | Sau N lần sai liên tiếp, hệ thống tạm khóa đăng nhập và hiển thị thông báo; N và thời gian khóa cần xác nhận. |

### FR-LOGIN-11: Xác thực hai bước (nếu bật)
| | |
|---|---|
| **Mô tả** | Nếu tài khoản bật 2FA, sau bước email/mật khẩu hệ thống yêu cầu mã xác thực. |
| **Căn cứ** | Trang Edit Profile (`/admin/staff/edit_profile`) có hai tùy chọn: **Enable Email Two Factor Authentication** và **Enable Google Authenticator** [Xác nhận]. Tài khoản test hiện đăng nhập chỉ bằng email + mật khẩu, nên chưa bật 2FA. |
| **Chưa kiểm chứng** | Màn hình/thông báo nhập mã 2FA và xử lý mã sai [Suy luận]. |

---

## 5. Yêu cầu phi chức năng

| Mã | Nhóm | Yêu cầu |
|---|---|---|
| NFR-SEC-01 | Bảo mật | Mật khẩu hiển thị dạng ẩn (`type=password`) [Quan sát]. |
| NFR-SEC-02 | Bảo mật | Form có CSRF token (`csrf_token_name`) [Quan sát]; request thiếu/sai token bị từ chối. |
| NFR-SEC-03 | Bảo mật | Toàn bộ trang chạy trên HTTPS [Quan sát: URL https]. |
| NFR-SEC-04 | Bảo mật | Chống SQL Injection, XSS trên 2 trường nhập. |
| NFR-SEC-05 | Bảo mật | Thông báo lỗi không lộ thông tin nội bộ hoặc sự tồn tại của tài khoản. |
| NFR-SEC-06 | Bảo mật | Cookie phiên nên có cờ `HttpOnly` và `Secure`. Sau đăng nhập, `document.cookie` không đọc được cookie nào → cookie phiên có vẻ là `HttpOnly` [Xác nhận một phần]; cờ `Secure`/`SameSite` cần kiểm tra bằng DevTools > Application. |
| NFR-PERF-01 | Hiệu năng | Trang Login tải và phản hồi xác thực trong thời gian chấp nhận được (đề xuất ≤ 3 giây trên mạng thường) [đề xuất]. |
| NFR-USA-01 | Khả dụng | Hỗ trợ Tab để chuyển trường và Enter để gửi form. |
| NFR-USA-02 | Khả dụng | Mỗi input có `label` gắn với trường [Quan sát: có label Email Address, Password, Remember me]. |
| NFR-COMP-01 | Tương thích | Hoạt động trên Chrome, Firefox, Edge, Safari phiên bản mới. |
| NFR-RESP-01 | Responsive | Hiển thị đúng trên desktop, tablet, mobile; form căn giữa [Quan sát trên desktop]. |

---

## 6. Thông báo hệ thống (cần xác nhận text thực tế khi test)

| Tình huống | Thông báo kỳ vọng |
|---|---|
| Sai email/mật khẩu | Invalid email or password [Suy luận] |
| Để trống trường | Thông báo "field is required" [Suy luận] hoặc tooltip trình duyệt |
| Email sai định dạng | Tooltip trình duyệt do `type=email` |
| Tài khoản inactive | Thông báo tài khoản không hoạt động [Suy luận] |
| Bị khóa do sai nhiều lần | Thông báo vượt quá số lần cho phép [Suy luận] |

---

## 7. Ma trận truy vết yêu cầu → ý tưởng test case

| Yêu cầu | Ý tưởng test case chính |
|---|---|
| FR-LOGIN-01 | Kiểm tra UI: đủ thành phần, giá trị mặc định, tiêu đề tab |
| FR-LOGIN-02 | Login đúng (`admin@example.com` / `123456`); Enter thay cho click; chuyển trang đúng |
| FR-LOGIN-03 | Sai mật khẩu; sai email; sai cả hai; email viết hoa/thường; khoảng trắng đầu/cuối |
| FR-LOGIN-04 | Trống cả hai; trống một trường; email thiếu `@`; chuỗi rất dài; ký tự đặc biệt; Unicode |
| FR-LOGIN-05 | Tick/không tick Remember me → đóng mở trình duyệt |
| FR-LOGIN-06 | Click link; gửi email hợp lệ/không tồn tại/trống/sai định dạng |
| FR-LOGIN-07/08 | Truy cập URL admin khi chưa/đã đăng nhập; nút Back sau khi login |
| FR-LOGIN-09/10/11 | Tài khoản inactive; sai liên tiếp N lần; 2FA |
| NFR-SEC | SQLi (`' OR 1=1 --`), XSS (`<script>`), bỏ/sửa CSRF token, kiểm tra cookie |
| NFR-USA/COMP/RESP | Tab order, đa trình duyệt, đa kích thước màn hình |

---

## 8. Rủi ro & lưu ý khi test
- Môi trường demo dùng chung: dữ liệu và mật khẩu có thể bị người khác thay đổi.
- Test sai mật khẩu liên tục có thể khóa tài khoản/IP tạm thời (FR-LOGIN-10); nên test mục này cuối cùng.
- Test Forgot Password có thể gửi email thật tới địa chỉ nhập vào; dùng email test của bạn.

## 9. Các điểm chưa kiểm chứng (Open Issues)
**Đã xác nhận:** đăng nhập thành công và trang đích (FR-LOGIN-02); chuyển hướng khi chưa đăng nhập (FR-LOGIN-07); chuyển hướng khi đã đăng nhập (FR-LOGIN-08); sự tồn tại của tùy chọn 2FA (FR-LOGIN-11); CSRF token có trên form khi truy cập không cookie.

**Chưa kiểm chứng.** Các mục dưới đây cần nhập sai mật khẩu, đăng xuất hoặc nhập email thật. Claude không tự nhập mật khẩu vào trang web, và không đăng xuất phiên của bạn, nên cần bạn tự chạy trong quá trình test:
1. Text chính xác của các thông báo lỗi (mục 6): sai mật khẩu, để trống, tài khoản inactive.
2. Ngưỡng và thời gian khóa khi sai nhiều lần (FR-LOGIN-10).
3. Thời hạn phiên và cookie khi bật Remember me; cờ `Secure`/`SameSite` của cookie.
4. Việc Forgot Password có gửi email thật hay không và thông báo hiển thị (FR-LOGIN-06).
5. Có quay lại đúng trang đã yêu cầu sau khi đăng nhập hay không (FR-LOGIN-07).
6. Màn hình nhập mã 2FA (FR-LOGIN-11) và xử lý tài khoản inactive (FR-LOGIN-09).
7. Ý nghĩa giá trị `estimate` của checkbox Remember me (có vẻ là giá trị mặc định của mã nguồn, không ảnh hưởng hành vi).
8. Chức năng Logout (ngoài phạm vi tài liệu này) dùng link `#` kèm JavaScript nên cần xem riêng.

> Cách bổ sung nhanh: bạn tự đăng xuất, thử sai mật khẩu / để trống / bấm Forgot Password trong khung Browser, rồi gửi lại thông báo hiển thị cho tôi (copy text hoặc ảnh chụp). Tôi sẽ cập nhật vào mục 6 và các FR liên quan.
