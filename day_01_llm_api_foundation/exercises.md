# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Temperature 0.0 và 0.5 cho output gần như giống nhau về nội dung và cấu trúc câu — cùng đề cập hang Sơn Đoòng theo thứ tự gần như cố định. Temperature 1.0 bắt đầu thay đổi cách diễn đạt nhẹ, dùng từ ngữ phong phú hơn như "kỳ vĩ", "hùng vĩ". Temperature 1.5 sinh ra câu văn ngắn gọn hơn nhưng xuất hiện lỗi cắt câu giữa chừng ("và sa..."), cho thấy phân phối xác suất quá phẳng khiến mô hình chọn token kém ổn định hơn

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Đặt temperature 0.1 đến 0.3 — kết quả thực nghiệm cho thấy temperature thấp giữ nội dung nhất quán và có cấu trúc rõ ràng. Chatbot hỗ trợ khách hàng cần trả lời đúng, lặp lại được, tránh sinh ra thông tin sai hoặc câu bị cắt đứt như ở temperature 1.5.



---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Tổng token mỗi ngày = 10.000 × 3 × 350 = 10.500.000 token. Chi phí GPT-4o = (10.500.000 / 1.000) × 0.010 = $105/ngày. Chi phí GPT-4o-mini = (10.500.000 / 1.000) × 0.0006 = $6.3/ngày. GPT-4o đắt hơn GPT-4o-mini khoảng 16.7 lần. Kết quả thực nghiệm cũng xác nhận: cùng một prompt, GPT-4o tốn $0.00064 trong khi GPT-4o-mini rẻ hơn đáng kể

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> GPT-4o xứng đáng khi xây dựng hệ thống phân tích tài liệu pháp lý hoặc y tế, nơi chất lượng suy luận ảnh hưởng trực tiếp đến rủi ro nghiệp vụ, đồng thời latency thấp hơn (1.53s so với 2.74s của mini trong thực nghiệm) là lợi thế. GPT-4o-mini phù hợp hơn cho phân loại ý định người dùng, tóm tắt nội dung FAQ, hoặc batch processing khối lượng lớn, nơi tiết kiệm 16.7 lần chi phí quan trọng hơn chất lượng tuyệt đối.



---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất trong các tình huống hội thoại tương tác trực tiếp như chatbot. Thực nghiệm cho thấy bot phản hồi ngay từng từ thay vì chờ 2-4 giây im lặng, cải thiện đáng kể trải nghiệm người dùng. Non-streaming phù hợp hơn khi kết quả cần được xử lý toàn bộ trước khi sử dụng. VD: pipeline trích xuất JSON có cấu trúc từ phản hồi mô hình, hoặc compare_models trong bài này nơi cần toàn bộ text để tính cost_estimate và lưu vào dict


## Danh Sách Kiểm Tra Nộp Bài
- [x] Tất cả tests pass: `pytest tests/ -v`
- [x] `call_openai` đã triển khai và kiểm thử
- [x] `call_openai_mini` đã triển khai và kiểm thử
- [x] `compare_models` đã triển khai và kiểm thử
- [x] `streaming_chatbot` đã triển khai và kiểm thử
- [x] `retry_with_backoff` đã triển khai và kiểm thử
- [x] `batch_compare` đã triển khai và kiểm thử
- [x] `format_comparison_table` đã triển khai và kiểm thử
- [x] `exercises.md` đã điền đầy đủ
- [x] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
