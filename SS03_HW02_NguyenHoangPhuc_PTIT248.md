# Thiết Kế Prompt Sinh Tài Liệu Functional Requirements

## Prompt hoàn chỉnh

```text
[VAI TRÒ]

Bạn là một Senior Business Analyst kiêm System Analyst có kinh nghiệm xây dựng tài liệu Software Requirements Specification (SRS) cho các hệ thống thương mại điện tử có yêu cầu bảo mật cao.

[MỤC TIÊU]

Hãy xây dựng tài liệu Functional Requirements (FR) cho module Authentication của dự án Shop AI. Mục tiêu là mô tả đầy đủ các yêu cầu chức năng liên quan đến đăng nhập, xác thực người dùng bằng JWT và phân quyền theo mô hình RBAC (Role-Based Access Control).

[NGỮ CẢNH]

Shop AI là hệ thống thương mại điện tử cho phép người dùng đăng nhập để sử dụng các chức năng của hệ thống. Sau khi xác thực thành công, hệ thống cấp JWT Access Token để người dùng truy cập các tài nguyên được phép. Hệ thống sử dụng RBAC để kiểm soát quyền truy cập dựa trên vai trò như Customer, Staff và Admin.

[RÀNG BUỘC]

1. Viết theo góc nhìn tài liệu SRS chuyên nghiệp.
2. Mỗi Functional Requirement phải có:
   - Mã yêu cầu (FR-ID)
   - Tên chức năng
   - Mô tả
   - Input
   - Output
   - Luồng xử lý chính
   - Điều kiện thành công
   - Điều kiện thất bại
3. Bắt buộc đặc tả chi tiết cách hệ thống xử lý các trường hợp ngoại lệ sau:

   a. Người dùng nhập sai mật khẩu quá 5 lần liên tiếp.
      - Hệ thống phản ứng như thế nào?
      - Có khóa tài khoản tạm thời hay không?
      - Thông báo trả về là gì?

   b. JWT Token hết hạn trong lúc phiên làm việc đang diễn ra.
      - Hệ thống xử lý request như thế nào?
      - Mã lỗi trả về là gì?
      - Người dùng cần thực hiện hành động gì tiếp theo?

   c. Tài khoản đang ở trạng thái Inactive hoặc Locked nhưng vẫn cố gắng đăng nhập.
      - Hệ thống có cho phép đăng nhập hay không?
      - Thông báo lỗi trả về là gì?
      - Có sinh JWT Token hay không?

4. Không bỏ sót bất kỳ edge case hoặc exception nào liên quan đến xác thực và phân quyền.
5. Sử dụng thuật ngữ nghiệp vụ rõ ràng, phù hợp với tài liệu phân tích hệ thống.

[ĐỊNH DẠNG]

Xuất kết quả dưới dạng bảng Functional Requirements gồm các cột:

| FR-ID | Tên chức năng | Mô tả | Input | Output | Luồng xử lý chính | Điều kiện thành công | Điều kiện thất bại |

Sau phần bảng, tạo thêm mục:

### Authentication Exception Handling

Trong mục này, mô tả chi tiết toàn bộ luồng xử lý của 3 trường hợp ngoại lệ đã nêu ở trên theo dạng Use Case hoặc Business Rules.
```
