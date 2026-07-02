```markdown
# Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn (Lesson 01)

## Đáp án lựa chọn

- **Chọn phương án B**.

## Lý do lựa chọn

Phương án B là lựa chọn tối ưu vì đáp ứng đầy đủ **5 thành phần của một Prompt hiệu quả**, giúp AI tạo ra kết quả chính xác, đúng yêu cầu dự án và hạn chế sai lệch.

### 1. Vai trò (Role)

- Prompt chỉ định AI đóng vai **Senior Java Developer**.
- AI sẽ sử dụng tư duy và phong cách lập trình chuyên nghiệp, ưu tiên tính đúng đắn, dễ bảo trì và phù hợp với dự án thực tế.

### 2. Nhiệm vụ (Task)

- Yêu cầu rất rõ ràng:
  - Viết class `PaymentValidator`.
  - Kiểm tra tính hợp lệ của thẻ tín dụng.
  - Áp dụng thuật toán **Luhn**.
- AI không phải suy đoán mục tiêu nên giảm khả năng sinh mã sai.

### 3. Ngữ cảnh (Context)

- Nêu rõ đây là hệ thống **E-commerce**.
- Class được dùng để **kiểm tra dữ liệu trước khi gửi API thanh toán**.
- AI hiểu được mục đích của class nên tạo mã phù hợp với nghiệp vụ.

### 4. Ràng buộc (Constraints)

Prompt quy định rõ:

- Java 17.
- Phải triển khai thuật toán Luhn.
- Nếu chuỗi rỗng hoặc chứa ký tự chữ thì ném `IllegalArgumentException`.

Các ràng buộc giúp:

- Đảm bảo đúng chuẩn công nghệ của dự án.
- Giảm khả năng AI tự ý sử dụng thư viện hoặc cách xử lý khác.
- Đảm bảo kết quả có thể sử dụng ngay.

### 5. Định dạng đầu ra (Output Format)

- Chỉ trả về mã nguồn Java.
- Đặt trong **một code block**.
- Không giải thích.

Điều này giúp:

- Dễ sao chép vào IDE.
- Không lẫn mô tả hoặc giải thích ngoài yêu cầu.
- Phù hợp khi tích hợp AI vào quy trình phát triển phần mềm.

---

# Phân tích các phương án bị loại

## Phương án A

**Prompt:**

> "Viết cho tôi một class Java tên là PaymentValidator để kiểm tra số thẻ tín dụng bằng thuật toán Luhn. Code ngắn gọn thôi nhé."

### Hạn chế

- Không xác định vai trò của AI.
- Không có ngữ cảnh dự án.
- Không quy định phiên bản Java.
- Không yêu cầu xử lý ngoại lệ.
- Không quy định định dạng kết quả.
- Cụm từ **"Code ngắn gọn thôi nhé"** khiến AI có xu hướng:
  - Bỏ qua kiểm tra dữ liệu đầu vào.
  - Thiếu xử lý ngoại lệ.
  - Thiếu comment hoặc cấu trúc chuẩn.

### Rủi ro Hallucination

- AI có thể:
  - Tự chọn Java 8 hoặc Java 11.
  - Không dùng đúng thuật toán Luhn.
  - Chỉ kiểm tra độ dài của thẻ.
  - Trả thêm lời giải thích hoặc ví dụ ngoài yêu cầu.

=> Kết quả không ổn định và khó đáp ứng tiêu chuẩn của dự án.

---

## Phương án C

**Prompt:**

> "Tôi cần một đoạn code kiểm tra thẻ tín dụng. Hãy viết bằng Java và sinh thêm cả database SQL để lưu thông tin thẻ. Nhớ hướng dẫn tôi cách cài đặt database và kết nối JDBC luôn nhé."

### Hạn chế

Prompt mở rộng phạm vi quá nhiều so với yêu cầu ban đầu.

AI phải thực hiện đồng thời:

- Viết class Java.
- Thiết kế SQL.
- Hướng dẫn cài đặt database.
- Hướng dẫn JDBC.

Điều này khiến AI phân tán trọng tâm.

### Sai lệch ngữ cảnh

Yêu cầu ban đầu chỉ cần:

- Viết class `PaymentValidator`.

Trong khi đó prompt lại yêu cầu thêm:

- Database.
- JDBC.
- Cài đặt môi trường.

Các nội dung này không liên quan trực tiếp đến chức năng validate.

### Rủi ro Hallucination

- AI có thể:
  - Tự thiết kế bảng lưu số thẻ tín dụng không đúng chuẩn bảo mật.
  - Đề xuất lưu CVV hoặc thông tin nhạy cảm.
  - Sinh SQL không phù hợp.
  - Đưa ra hướng dẫn JDBC không cần thiết.

Ngoài ra còn làm tăng lượng nội dung, khó kiểm tra và khó sử dụng.

---

# Kết luận

- **Phương án B là lựa chọn tối ưu nhất** vì đáp ứng đầy đủ **5 thành phần của Prompt hiệu quả**:
  - Role (Vai trò)
  - Task (Nhiệm vụ)
  - Context (Ngữ cảnh)
  - Constraints (Ràng buộc)
  - Output Format (Định dạng đầu ra)

- **Phương án A** thiếu ngữ cảnh, ràng buộc và định dạng nên dễ sinh mã nguồn chưa đầy đủ hoặc sai yêu cầu.

- **Phương án C** mở rộng phạm vi không cần thiết, làm AI dễ sai lệch ngữ cảnh, tăng nguy cơ hallucination và tạo ra kết quả dài dòng, không đúng trọng tâm của bài toán.
```
