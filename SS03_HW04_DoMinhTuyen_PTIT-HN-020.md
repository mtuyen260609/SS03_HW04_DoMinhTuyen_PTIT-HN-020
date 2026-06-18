# Xây Dựng Yêu Cầu Phi Chức Năng (NFR)

## Prompt dành cho Antigravity

```text
# Vai trò (Role)

Bạn là Senior Solution Architect và System Analyst có hơn 10 năm kinh nghiệm trong thiết kế kiến trúc hệ thống Java Spring Boot, MySQL và bảo mật JWT. Bạn chịu trách nhiệm xây dựng tài liệu Software Requirements Specification (SRS) theo chuẩn IEEE 830.

# Mục tiêu (Objective)

Hãy xây dựng phần **Non-Functional Requirements (NFR)** cho hệ thống **Guai-api** của dự án Shop AI. Tài liệu phải đưa ra các yêu cầu kỹ thuật rõ ràng, có chỉ tiêu đo lường được và phù hợp với hệ thống thương mại điện tử có lượng truy cập lớn.

# Ngữ cảnh (Context)

Guai-api là hệ thống Backend RESTful API phát triển bằng Java Spring Boot.

Đặc điểm hệ thống:

- Database: MySQL
- Authentication: JWT
- Authorization: RBAC
- REST API
- Triển khai trên môi trường Cloud
- Hệ thống cần phục vụ các chiến dịch khuyến mãi và Flash Sale với lượng người dùng truy cập đồng thời rất lớn.

Giả định Antigravity đã index toàn bộ repository của Guai-api để có thể phân tích kiến trúc và luồng xử lý hiện tại.

# Yêu cầu phân tích (Constraints)

Bắt buộc xây dựng NFR cho ba nhóm sau:

## 1. Response Time

Phân tích và đề xuất chỉ tiêu kỹ thuật cho các endpoint tra cứu sản phẩm như:

- GET /products
- GET /products/{id}
- GET /categories

Yêu cầu:

- Response Time trung bình.
- Response Time tối đa.
- Response Time ở điều kiện tải cao.
- Mục tiêu SLA.
- Đề xuất cơ chế Cache nếu cần.

---

## 2. Database Performance (MySQL)

Phân tích hiệu suất cơ sở dữ liệu.

Đề xuất:

- Các cột cần tạo Index.
- Composite Index nếu phù hợp.
- Chiến lược tối ưu JOIN.
- Tối ưu truy vấn phân trang.
- Hạn chế Full Table Scan.
- Khuyến nghị EXPLAIN để kiểm tra kế hoạch thực thi.
- Đề xuất Connection Pool phù hợp.

Giải thích rõ lý do của từng chiến lược.

---

## 3. JWT Security & Performance

Đặc tả các yêu cầu phi chức năng cho JWT Authentication.

Bao gồm:

- Thời gian cấp phát JWT tối đa.
- Độ trễ xác thực JWT cho mỗi request.
- Refresh Token Strategy.
- Thời gian sống của Access Token.
- Chính sách thu hồi Token.
- Không lưu Secret Key trong source code.
- Sử dụng Environment Variables.
- Bảo vệ trước Replay Attack.
- Đề xuất Rate Limiting cho API đăng nhập.
- Ghi log các sự kiện bảo mật quan trọng.

---

# Ràng buộc chung

- Chỉ viết tài liệu NFR.
- Không sinh mã nguồn Java.
- Các chỉ tiêu phải đo lường được.
- Nếu đưa ra giá trị đề xuất thì giải thích cơ sở lựa chọn.
- Nội dung phải phù hợp với hệ thống Spring Boot + MySQL + JWT.
- Sử dụng thuật ngữ chuẩn Software Architecture.

# Định dạng đầu ra (Output Format)

Xuất kết quả bằng Markdown theo cấu trúc:

1. NFR Overview

2. Performance Requirements

- Response Time
- Throughput
- Concurrent Users

3. Database Performance Requirements

- Indexing Strategy
- Query Optimization
- Connection Pool
- Scalability

4. Security Requirements

- JWT Authentication
- JWT Validation
- Token Expiration
- Refresh Token
- Secret Management
- Rate Limiting
- Audit Logging

5. Availability Requirements

6. Scalability Requirements

7. Monitoring & Logging Requirements

8. Summary

Mỗi yêu cầu cần có:

- Requirement ID
- Description
- Target Value
- Rationale
- Verification Method
```

## Giải thích

Prompt trên được thiết kế theo đầy đủ các thành phần của một prompt chất lượng:

* **Vai trò (Role):** Xác định AI là Senior Solution Architect và System Analyst.
* **Mục tiêu (Objective):** Sinh tài liệu Đặc tả Yêu cầu Phi chức năng (NFR) cho Guai-api.
* **Ngữ cảnh (Context):** Mô tả công nghệ sử dụng (Spring Boot, MySQL, JWT, RBAC) và bối cảnh hệ thống có lưu lượng truy cập lớn.
* **Ràng buộc (Constraints):** Bắt buộc AI phân tích ba khía cạnh chính:

  1. Thời gian phản hồi (Response Time) cho các API tra cứu sản phẩm.
  2. Hiệu suất MySQL và chiến lược Indexing.
  3. Độ trễ và an toàn của cơ chế cấp phát/xác thực JWT.
* **Định dạng đầu ra (Output Format):** Quy định cấu trúc tài liệu NFR theo chuẩn SRS, đồng thời yêu cầu mỗi mục phải có Requirement ID, mô tả, chỉ tiêu kỹ thuật, lý do và cách kiểm chứng.

Prompt này giúp AI tạo ra tài liệu NFR có cấu trúc rõ ràng, đáp ứng yêu cầu kỹ thuật của hệ thống thực tế và phù hợp với các tiêu chuẩn phân tích phần mềm chuyên nghiệp.
