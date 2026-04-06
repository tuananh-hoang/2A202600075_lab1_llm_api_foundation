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
> Temperature 0.0 và 0.5 cho output gần như giống nhau về nội dung và cấu trúc câu, cùng đề cập hang Sơn Đoòng theo thứ tự gần như cố định. Temperature 1.0 bắt đầu thay đổi cách diễn đạt nhẹ, dùng từ ngữ phong phú hơn như "kỳ vĩ", "hùng vĩ". Temperature 1.5 sinh ra câu văn ngắn gọn hơn nhưng xuất hiện lỗi cắt câu giữa chừng ("và sa..."), cho thấy phân phối xác suất quá phẳng khiến mô hình chọn token kém ổn định hơn

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Đặt temperature 0.1 đến 0.3. Kết quả thực nghiệm cho thấy temperature thấp giữ nội dung nhất quán và có cấu trúc rõ ràng. Chatbot hỗ trợ khách hàng cần trả lời đúng, lặp lại được, tránh sinh ra thông tin sai hoặc câu bị cắt đứt như ở temperature 1.5.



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



--- Temperature 0.0 ---
Response: Một sự thật thú vị về Việt Nam là đất nước này có một hệ thống hang động lớn nhất thế giới, đó là hang Sơn Đoòng. Hang Sơn Đoòng nằm trong Vườn quốc gia Phong Nha-Kẻ Bàng, tỉnh Quảng Bình. Hang động này được phát hiện vào năm 1991 bởi một người dân địa phương tên là Hồ Khanh, nhưng mãi đến năm 2009, một đoàn thám hiểm người Anh mới chính thức công nhận và khảo sát. Hang Sơn Đoòng có kích thước khổng lồ với chiều dài hơn 5 km, cao 200 m và rộng 150 m, đủ lớn để chứa cả một tòa nhà chọc trời 40 tầng. Bên trong hang có hệ sinh thái riêng biệt, với rừng cây, sông ngầm và các loài động thực vật độc đáo.
Latency: 4.38s
--- Temperature 0.5 ---
Response: Một sự thật thú vị về Việt Nam là đất nước này có một hệ thống hang động rất phong phú và ấn tượng, trong đó có Hang Sơn Đoòng, được coi là hang động lớn nhất thế giới. Hang Sơn Đoòng nằm trong Vườn quốc gia Phong Nha-Kẻ Bàng ở tỉnh Quảng Bình. Hang động này được phát hiện vào năm 1991 bởi một người dân địa phương tên là Hồ Khanh, nhưng mãi đến năm 2009 mới được một nhóm thám hiểm người Anh công bố rộng rãi. Hang Sơn Đoòng có chiều dài hơn 5 km, cao 200 m và rộng 150 m, đủ lớn để chứa một tòa nhà chọc trời 40 tầng. Bên trong hang còn có cả một hệ sinh thái riêng với rừng cây và sông ngầm.
Latency: 3.71s
--- Temperature 1.0 ---
Response: Một sự thật thú vị về Việt Nam là đất nước này có hệ thống hang động rất phong phú và kỳ vĩ, trong đó nổi bật nhất là hang Sơn Đoòng. Hang Sơn Đoòng, nằm ở Vườn quốc gia Phong Nha-Kẻ Bàng, tỉnh Quảng Bình, được coi là hang động lớn nhất thế giới. Với chiều dài hơn 5 km, cao 200 m và rộng 150 m, hang động này đủ lớn để chứa một tòa nhà chọc trời 40 tầng. Sơn Đoòng còn có hệ sinh thái riêng biệt với rừng nguyên sinh và sông ngầm bên trong, tạo nên một cảnh quan thiên nhiên kỳ bí và hùng vĩ.
Latency: 3.99s
--- Temperature 1.5 ---
Response: Một sự thật thú vị về Việt Nam là nước này có hang động lớn nhất thế giới, Hang Sơn Đoòng. Hang Sơn Đoòng nằm trong Vườn Quốc gia Phong Nha-Kẻ Bàng, tỉnh Quảng Bình. Được phát hiện vào năm 1991 bởi một người dân địa phương tên Hồ Khanh, và sau đó được khám phá bởi các nhà thám hiểm người Anh vào năm 2009, Hang Sơn Đoòng có kích thước ấn tượng với chiều dài hơn 5 km, cao 200 mét, và rộng 150 mét. Hang động này thậm chí có thể chứa một tòa nhà chọc trời 40 tầng bên trong. Điều đặc biệt nữa là trong hang còn có hệ sinh thái riêng với rừng, sông ngầm, và các loại động thực vật độc đáo.
Latency: 3.06s
=== Comparing models ===
gpt4o_response: Temperature controls the randomness of the model's output, with higher values leading to more diverse responses, while top_p (nucleus sampling) limits the output to a subset of the most probable words, ensuring the cumulative probability reaches a specified threshold, thus allowing for more coherent and contextually appropriate responses.
mini_response: Temperature controls the randomness of the model's outputs by scaling the probabilities of the next token, while top_p (nucleus sampling) restricts the selection to the smallest set of tokens whose cumulative probability meets a specified threshold, promoting diversity while ensuring relevance.
gpt4o_latency: 1.5285897254943848
mini_latency: 2.744389295578003
gpt4o_cost_estimate: 0.00064
=== Starting chatbot (type 'quit' to exit) ===
You:
nhập cái gì