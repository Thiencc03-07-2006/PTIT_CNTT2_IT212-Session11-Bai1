**Đáp án chọn: Phương án B**

### Lý do chọn phương án B

Phương án B là phương án tối ưu nhất vì tuân thủ đầy đủ cấu trúc **Prompt 5 thành phần**, giúp AI hiểu chính xác yêu cầu và giảm khả năng sinh ra kết quả sai lệch.

* **1. Vai trò (Role)**

  * Prompt quy định rõ: **"Đóng vai Senior Java Developer"**.
  * AI sẽ ưu tiên sinh mã theo tư duy của lập trình viên nhiều kinh nghiệm:

    * Code rõ ràng.
    * Tuân thủ Best Practices.
    * Quan tâm xử lý ngoại lệ và tính bảo trì.

* **2. Nhiệm vụ (Task)**

  * Xác định chính xác công việc cần thực hiện:

    * Viết class `PaymentValidator`.
    * Kiểm tra tính hợp lệ của số thẻ tín dụng.
    * Áp dụng thuật toán **Luhn**.
  * Không có yêu cầu thừa hoặc mơ hồ.

* **3. Ngữ cảnh (Context)**

  * Cung cấp bối cảnh:

    * Hệ thống **E-commerce**.
    * Validate trước khi gọi API thanh toán.
  * Giúp AI hiểu mục đích của đoạn mã và lựa chọn cách triển khai phù hợp với môi trường thực tế.

* **4. Ràng buộc (Constraints)**

  * Đưa ra các yêu cầu kỹ thuật cụ thể:

    * Java 17.
    * Thuật toán Luhn.
    * Ném `IllegalArgumentException` nếu:

      * Thẻ rỗng.
      * Chứa ký tự chữ.
  * Những ràng buộc này giúp giảm đáng kể khả năng AI tự suy diễn hoặc bỏ sót yêu cầu.

* **5. Định dạng đầu ra (Output Format)**

  * Quy định:

    * Chỉ trả về mã nguồn Java.
    * Một code block.
    * Không giải thích.
  * Thuận tiện để sao chép trực tiếp vào dự án, không cần chỉnh sửa.

### Vì sao phương án B hiệu quả

* Prompt đầy đủ thông tin, giảm tính mơ hồ.
* AI ít phải tự suy đoán yêu cầu.
* Đảm bảo đúng chuẩn công nghệ của dự án (Java 17).
* Kiểm soát được hành vi của AI thông qua các ràng buộc.
* Kết quả có tính nhất quán và dễ tích hợp vào hệ thống.

---

## Phân tích phương án A (Loại)

**Prompt:**

> "Viết cho tôi một class Java tên là PaymentValidator để kiểm tra số thẻ tín dụng bằng thuật toán Luhn. Code ngắn gọn thôi nhé."

### Điểm yếu

* **Thiếu Role**

  * Không yêu cầu AI đóng vai chuyên gia Java.
  * Chất lượng code phụ thuộc vào mặc định của mô hình.

* **Thiếu Context**

  * Không nói đây là module thanh toán.
  * AI không biết code dùng trong production hay chỉ minh họa.

* **Thiếu Constraints**

  * Không yêu cầu Java 17.
  * Không quy định xử lý ngoại lệ.
  * Không yêu cầu validate dữ liệu đầu vào.

* **Output không rõ**

  * Có thể AI:

    * thêm giải thích dài,
    * thêm ví dụ,
    * sinh nhiều class ngoài yêu cầu.

### Rủi ro Hallucination

* AI có thể:

  * bỏ qua kiểm tra chuỗi rỗng,
  * không xử lý ký tự chữ,
  * dùng cách cài đặt Luhn khác mong muốn,
  * sinh code quá đơn giản vì có cụm từ **"Code ngắn gọn thôi nhé"**.

=> Khả năng không đáp ứng tiêu chuẩn dự án khá cao.

---

## Phân tích phương án C (Loại)

**Prompt:**

> "Tôi cần một đoạn code kiểm tra thẻ tín dụng. Hãy viết bằng Java và sinh thêm cả database SQL để lưu thông tin thẻ. Nhớ hướng dẫn tôi cách cài đặt database và kết nối JDBC luôn nhé."

### Điểm yếu

* **Sai lệch phạm vi nhiệm vụ**

  * Yêu cầu ban đầu chỉ cần:

    * class `PaymentValidator`.
  * Prompt lại mở rộng sang:

    * SQL,
    * Database,
    * JDBC,
    * Hướng dẫn cài đặt.

* **Nhiều nhiệm vụ trong một Prompt**

  * Sinh Java.
  * Thiết kế SQL.
  * Hướng dẫn cài DB.
  * Hướng dẫn JDBC.

  Điều này khiến AI phải chia tài nguyên suy luận cho nhiều chủ đề không cần thiết.

* **Thiếu Context**

  * Không nói rõ hệ thống thương mại điện tử.
  * Không nói validate trước API.

* **Thiếu Constraints**

  * Không yêu cầu Java 17.
  * Không quy định thuật toán Luhn phải triển khai đầy đủ.
  * Không yêu cầu xử lý ngoại lệ.

### Rủi ro Hallucination

* AI có thể:

  * tự thiết kế cấu trúc database không đúng yêu cầu.
  * sinh SQL không phù hợp.
  * hướng dẫn JDBC không liên quan.
  * dành quá nhiều nội dung cho database, làm phần `PaymentValidator` bị sơ sài.

Ngoài ra, việc gợi ý lưu trữ trực tiếp số thẻ tín dụng còn có thể dẫn đến thiết kế không phù hợp với các yêu cầu bảo mật trong thực tế nếu không có thêm ràng buộc.

---

# Kết luận

* **Đáp án tối ưu:** **Phương án B**.
* **Lý do:** Prompt đáp ứng đầy đủ mô hình **5 thành phần (Role – Task – Context – Constraints – Output Format)**, giúp AI sinh mã nguồn chính xác, đúng phạm vi, đúng chuẩn kỹ thuật và giảm thiểu nguy cơ hallucination.
* **Phương án A:** Quá ngắn gọn, thiếu ngữ cảnh và ràng buộc nên dễ bỏ sót yêu cầu hoặc sinh mã chưa đạt chuẩn.
* **Phương án C:** Mở rộng phạm vi ngoài yêu cầu bài toán, làm tăng nguy cơ sai lệch ngữ cảnh, phân tán trọng tâm và phát sinh nội dung không cần thiết.
