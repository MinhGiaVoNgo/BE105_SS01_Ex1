# [Bài tập 1] Tầm quan trọng của Kiến trúc phần mềm & Thuộc tính chất lượng

## 1. Bối cảnh & Vai trò tư vấn
Một Startup công nghệ thường đứng trước bài toán nan giải:
- **Hướng 1 (Speed-first):** Làm thật nhanh (*MVP - Minimum Viable Product*) để kịp ra mắt thị trường, gọi vốn và kiểm chứng ý tưởng.
- **Hướng 2 (Scale-first):** Xây dựng một hệ thống chuẩn chỉnh, đồ sộ ngay từ ngày đầu để sẵn sàng cho hàng triệu người dùng trong tương lai.

Với vai trò là **Tư vấn viên Kiến trúc phần mềm (Software Architect Consultant)**, câu trả lời không nằm ở việc chọn cực đoan bên nào, mà là hiểu rõ **kiến trúc phần mềm quyết định trực tiếp đến khả năng sống sót và tăng trưởng dài hạn của dự án**.

---

## 2. Tại sao chọn kiến trúc lại là bước sống còn trước khi bắt đầu dự án?

Kiến trúc phần mềm giống như **bản thiết kế móng và khung chịu lực của một tòa nhà**. Bạn có thể dễ dàng sơn lại tường hoặc thay đổi nội thất (thay đổi giao diện, sửa một hàm logic nhỏ), nhưng cực kỳ tốn kém nếu muốn thay đổi phần móng khi tòa nhà đã xây lên 20 tầng.

Dưới đây là 5 lý do khiến việc chọn kiến trúc trở thành bước sống còn:

1. **Quyết định tốc độ phát triển (Time-to-Market vs. Velocity dài hạn):**
   - Chọn kiến trúc quá phức tạp (như Microservices) cho một team nhỏ 3–5 người sẽ khiến startup kiệt sức vì hạ tầng, DevOps và cấu hình thay vì tập trung làm tính năng kinh doanh.
   - Ngược lại, viết code chắp vá không kiến trúc (*Spaghetti Code*) giúp chạy nhanh trong 2 tháng đầu, nhưng đến tháng thứ 6 mọi tính năng mới đều làm vỡ tính năng cũ, tốc độ phát triển rơi về 0.
2. **Kiểm soát chi phí và rủi ro kỹ thuật (Cost & Risk Management):**
   - Sai lầm về kiến trúc là loại sai lầm đắt giá nhất. Việc "đập đi xây lại" (*Rewrite*) ở giai đoạn giữa dự án có thể tiêu tốn hàng tỷ đồng, làm lỡ nhịp thị trường và khiến startup cạn vốn.
3. **Định hình cấu trúc đội ngũ (Conway's Law):**
   - Kiến trúc phần mềm phản ánh cách tổ chức giao tiếp của đội ngũ lập trình viên. Kiến trúc phân tách ranh giới module rõ ràng cho phép nhiều nhóm làm việc song song mà không giẫm chân lên nhau.
4. **Đáp ứng các yêu cầu phi chức năng (Non-Functional Requirements):**
   - Các yếu tố như chịu tải cao, bảo mật, độ sẵn sàng cao không thể "vá thêm" vào cuối dự án mà phải được thiết kế ngay trong kiến trúc nền tảng.
5. **Khả năng tiến hóa cùng mô hình kinh doanh (Evolvability):**
   - Startup thường phải xoay trục (*Pivot*) sản phẩm liên tục. Một kiến trúc tốt cho phép thay thế, nâng cấp từng phần nghiệp vụ mà không làm sập toàn bộ hệ thống.

---

## 3. Các loại kiến trúc phần mềm phổ biến hiện nay

Dưới đây là 5 mô hình kiến trúc phần mềm phổ biến nhất:

| STT | Loại kiến trúc | Mô tả cốt lõi | Khi nào nên dùng? |
|:---:|:---|:---|:---|
| **1** | **Monolithic Architecture (Kiến trúc Nguyên khối)** | Toàn bộ giao diện, xử lý nghiệp vụ và truy cập dữ liệu được đóng gói và triển khai trong một ứng dụng duy nhất, dùng chung một Database. | Dự án nhỏ, Startup giai đoạn MVP, team ít người (< 10 người), cần ra mắt thị trường cực nhanh. |
| **2** | **Layered / N-Tier Architecture (Kiến trúc Phân lớp)** | Chia mã nguồn theo các tầng kỹ thuật ngang: *Presentation (UI/Controller) $\rightarrow$ Business Logic (Service) $\rightarrow$ Data Access (Repository) $\rightarrow$ Database*. | Các ứng dụng doanh nghiệp truyền thống, CRUD vừa và nhỏ, dễ học và dễ tổ chức theo chuyên môn dev. |
| **3** | **Modular Monolith (Nguyên khối dạng Module)** | Vẫn triển khai trên một tiến trình/ứng dụng duy nhất như Monolith, nhưng bên trong được chia tách chặt chẽ thành các Module độc lập theo nghiệp vụ (Domain), giao tiếp qua interface rõ ràng. | **Lựa chọn tối ưu cho Startup:** Vừa ra mắt nhanh, chi phí vận hành thấp, vừa sạch sẽ để tách thành Microservices sau này khi cần. |
| **4** | **Microservices Architecture (Kiến trúc Vi dịch vụ)** | Chia hệ thống thành nhiều dịch vụ nhỏ, độc lập hoàn toàn về mã nguồn, database và quy trình triển khai; giao tiếp qua mạng (HTTP/REST, gRPC, Message Broker). | Hệ thống quy mô lớn, nhiều team phát triển song song, có những phần cần mở rộng tải riêng biệt (như Shopee, Grab, Netflix). |
| **5** | **Event-Driven Architecture (Kiến trúc Hướng sự kiện)** | Các thành phần giao tiếp bất đồng bộ thông qua việc phát (Publish) và lắng nghe (Subscribe) các sự kiện (Event) qua Message Queue/Broker (Kafka, RabbitMQ). | Hệ thống xử lý dữ liệu thời gian thực, luồng nghiệp vụ phức tạp cần giảm sự phụ thuộc trực tiếp (Loose Coupling) và chịu tải đột biến. |

---

## 4. Các Thuộc tính chất lượng (Quality Attributes) của phần mềm

Thuộc tính chất lượng (hay còn gọi là *Non-Functional Requirements - NFRs* hoặc *"-ilities"*) là thước đo đánh giá mức độ "tốt" của một kiến trúc phần mềm:

1. **Scalability (Khả năng mở rộng):**
   - Khả năng hệ thống xử lý lượng tải tăng thêm (nhiều người dùng hơn, nhiều dữ liệu hơn) bằng cách nâng cấp phần cứng (*Scale-up / Vertical Scaling*) hoặc thêm nhiều máy chủ chạy song song (*Scale-out / Horizontal Scaling*) mà không làm giảm hiệu năng.
2. **Availability (Tính sẵn sàng):**
   - Tỷ lệ thời gian hệ thống hoạt động bình thường và phục vụ được yêu cầu của người dùng (thường đo bằng phần trăm như `99.9%` hoặc `99.99%` - *"Four Nines"*). Liên quan chặt chẽ đến khả năng chịu lỗi (*Fault Tolerance*) và dự phòng (*Redundancy*).
3. **Maintainability (Tính dễ bảo trì):**
   - Mức độ dễ dàng khi lập trình viên cần sửa lỗi (*Bug fixing*), tối ưu code hoặc thêm tính năng mới. Kiến trúc có tính *Loose Coupling* (liên kết lỏng) và *High Cohesion* (gắn kết cao) sẽ có Maintainability rất tốt.
4. **Performance (Hiệu năng):**
   - Đánh giá tốc độ phản hồi của hệ thống (*Latency / Response Time*) và lưu lượng yêu cầu xử lý được trong một đơn vị thời gian (*Throughput / RPS*).
5. **Security (Tính bảo mật):**
   - Khả năng bảo vệ dữ liệu và hệ thống trước các cuộc tấn công, truy cập trái phép (Xác thực - Authentication, Phân quyền - Authorization, Mã hóa - Encryption, Audit Logging).
6. **Reliability (Độ tin cậy):**
   - Khả năng hệ thống thực hiện đúng chức năng và đảm bảo tính toàn vẹn dữ liệu trong suốt thời gian vận hành (không làm mất đơn hàng, không trừ tiền sai).
7. **Testability & Deployability (Khả năng kiểm thử & Triển khai):**
   - Mức độ dễ dàng khi viết Unit Test/Integration Test tự động và triển khai bản cập nhật mới lên môi trường Production một cách an toàn (*CI/CD*).

---

## 5. Kết luận: Mối quan hệ giữa "Kiến trúc tốt" và "Sự thành công của dự án"

- **Kiến trúc tốt không phải là kiến trúc đắt tiền hay hợp thời nhất**, mà là **kiến trúc phù hợp nhất** với bối cảnh kinh doanh, quy mô đội ngũ và ngân sách ở thời điểm hiện tại, đồng thời vẫn mở đường cho sự tiến hóa trong tương lai.
- **Lời khuyên cho Startup:** Hãy bắt đầu bằng **Modular Monolith**. Nó giúp bạn đạt được tốc độ ra mắt thị trường nhanh chóng của Monolith (tránh sa lầy vào hạ tầng phân tán phức tạp của Microservices khi chưa có người dùng), nhưng vẫn giữ ranh giới nghiệp vụ sạch sẽ để đảm bảo *Maintainability* và sẵn sàng *Scalability* khi sản phẩm cất cánh.

```
[Kiến trúc phù hợp] ---> [Code sạch & Ranh giới rõ] ---> [Tốc độ ra mắt nhanh + Dễ bảo trì] ---> [Dự án thành công bền vững]
```
