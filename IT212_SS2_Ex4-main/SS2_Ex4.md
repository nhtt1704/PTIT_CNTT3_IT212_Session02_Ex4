# BÀI 4: Phân tích & Lựa chọn (Liêm chính học thuật và Kiểm chứng đầu ra)

**Đáp án lựa chọn:** Phương án B

---

### Phân tích chi tiết lý do chọn Phương án B

Phương án B thể hiện trọn vẹn tinh thần "Liêm chính học thuật" và tư duy làm chủ công nghệ của một lập trình viên thực thụ (Human-in-the-loop). Cụ thể:

1. **Trách nhiệm của người học (Kiểm duyệt viên):** Việc nhận ra rủi ro và không tin tưởng mù quáng vào kết quả của AI giúp người học tránh được "Thiên kiến tự động hóa" (Automation Bias). Hành động tự tra cứu tài liệu chính thức cho thấy sự chủ động học hỏi, biến AI thành một "trợ lý" thay vì "người làm thay".
2. **Tiêu chuẩn kỹ thuật thực tế:** Theo chuẩn IEEE 754, các kiểu dữ liệu dấu phẩy động (`double`/`float`) biểu diễn số thập phân dưới dạng nhị phân, dẫn đến sai số tất yếu. Trong các hệ thống tài chính/ngân hàng, sai số dù nhỏ nhất cũng sẽ khuếch đại sau nhiều chu kỳ và gây hậu quả nghiêm trọng. Lớp `BigDecimal` là tiêu chuẩn công nghiệp (Industry Standard) bắt buộc trong Java để xử lý tiền tệ, kết hợp với `RoundingMode` để quy định rõ chính sách làm tròn. Việc lập trình viên tự viết các bộ kiểm thử với giá trị biên (edge cases) là bước kiểm chứng cuối cùng không thể thiếu để đảm bảo mã nguồn an toàn khi đưa vào thực tế.

---

### Phân tích nhược điểm và hành vi vi phạm ở các phương án còn lại

**1. Phương án A (Sao chép nguyên văn vì pass test đơn giản):**
* **Vi phạm trách nhiệm người học:** Thể hiện sự lười biếng và tư duy phó mặc hoàn toàn cho AI (Copy-paste coding).
* **Rủi ro tiềm ẩn (Hidden Bugs):** Việc hệ thống tự động (chỉ test số nguyên cơ bản) chấm đúng không có nghĩa là đoạn code đó hoàn hảo. Nếu sinh viên giữ thói quen lập trình này khi đi làm thực tế, nó có thể gây ra những lỗ hổng thất thoát tài chính cực kỳ nghiêm trọng cho doanh nghiệp.

**2. Phương án C (Chuyển sang dùng `float` để tiết kiệm bộ nhớ):**
* **Thiếu hiểu biết kỹ thuật nghiêm trọng:** Việc chuyển từ `double` (64-bit) sang `float` (32-bit) không những không giải quyết được bài toán sai số nhị phân mà còn **làm cho tình trạng sai số trở nên tồi tệ hơn** vì độ chính xác (precision) của `float` thấp hơn nhiều so với `double`.
* **Thái độ học tập hời hợt:** Việc biện minh "chỉ là bài tập trên lớp, không cần tra cứu cho mất thời gian" đi ngược lại hoàn toàn với nguyên tắc liêm chính học thuật. Lập trình viên thiết kế hệ thống dựa trên sự lười biếng thay vì sự chính xác sẽ không bao giờ phát triển được năng lực kỹ sư cốt lõi.