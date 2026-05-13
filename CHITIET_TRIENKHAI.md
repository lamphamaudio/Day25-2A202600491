# Chi tiết Triển khai và Kết quả - Lab 10

Tài liệu này tổng hợp chi tiết tất cả những thay đổi mã nguồn đã thực hiện, vị trí các file kết quả và giải thích ý nghĩa của các kết quả đạt được trong dự án.

## 1. Chi tiết các phần code đã viết và vị trí

### 1.1. Circuit Breaker (Bộ ngắt mạch)
*   **Vị trí file:** `src/reliability_lab/circuit_breaker.py`
*   **Những gì đã làm:**
    *   **Cập nhật hàm `record_success()`:** Khi mạch đang ở trạng thái `HALF_OPEN` (mở một nửa để thử nghiệm), nếu yêu cầu thăm dò thành công và đạt đủ số lần (`success_threshold`), mạch sẽ tự động chuyển về `CLOSED` (đóng - hoạt động bình thường), khôi phục lại luồng traffic cho nhà cung cấp LLM.
    *   **Cập nhật hàm `record_failure()`:** 
        *   Nếu đang ở `HALF_OPEN` mà có lỗi, mạch lập tức chuyển lại về `OPEN` (mở - ngắt kết nối).
        *   Nếu đang ở `CLOSED` mà số lỗi chạm mức `failure_threshold` (ngưỡng chịu lỗi, cấu hình là 3), mạch chuyển sang `OPEN` và ghi lại thời gian (`opened_at`) để bắt đầu tính thời gian hồi phục (`reset_timeout`).

### 1.2. Gateway (Định tuyến và Tính toán độ trễ)
*   **Vị trí file:** `src/reliability_lab/gateway.py`
*   **Những gì đã làm:**
    *   **Cải thiện `route_reasons`:** Thay vì chỉ trả về "primary" hay "fallback" chung chung, hệ thống giờ đây trả về chi tiết như `"primary"` (cho LLM chính) hoặc `"fallback:backup"` (cho LLM phụ) hoặc `"cache_hit:0.95"` (nếu lấy từ cache với độ chính xác 0.95). Điều này giúp việc debug và xuất báo cáo rõ ràng hơn.
    *   **Thêm tính toán Latency (Độ trễ):** Thêm `time.monotonic()` ở đầu và cuối quy trình `complete()` để đo lường chính xác tổng thời gian một yêu cầu đi qua gateway (bao gồm cả thời gian check cache, gọi LLM, xử lý lỗi).

### 1.3. Caching (Bộ nhớ đệm In-memory và Redis)
*   **Vị trí file:** `src/reliability_lab/cache.py`
*   **Những gì đã làm:**
    *   **Cải thiện thuật toán `similarity()`:** Đã đổi từ so sánh từ vựng cơ bản (token overlap) sang **character 3-grams**. Cách này chia chuỗi thành các cụm 3 ký tự (ví dụ: "2024" -> "202", "024") để so sánh. Điều này giúp hệ thống phân biệt cực kỳ nhạy bén các câu hỏi chỉ khác nhau ở con số như "chính sách năm 2024" và "chính sách năm 2026", tránh việc trả về sai kết quả (false-hit).
    *   **Thêm Guardrails (Chốt chặn an toàn):** Tích hợp hàm `_is_uncacheable()` (không cache các truy vấn chứa thông tin nhạy cảm như "password", "balance") và `_looks_like_false_hit()` vào quy trình lấy và lưu cache.
    *   **Hoàn thiện `SharedRedisCache`:** 
        *   `set()`: Lưu dữ liệu vào Redis dưới dạng Hashmap kèm theo tính năng tự động xóa (TTL - Time To Live).
        *   `get()`: Cấu hình hai bước: Ưu tiên tìm kiếm chính xác trước (`hgetall`). Nếu không có, quét (scan) các keys trong Redis và dùng hàm `similarity` để tìm câu trả lời có độ tương đồng cao nhất vượt qua ngưỡng cấu hình.

### 1.4. Chaos Simulation (Mô phỏng hỗn loạn)
*   **Vị trí file:** `src/reliability_lab/chaos.py` và `configs/default.yaml`
*   **Những gì đã làm:**
    *   Thêm kịch bản `baseline_no_cache` để tự động chạy một lần không dùng cache, lấy số liệu so sánh.
    *   Định nghĩa các tiêu chí đánh giá (Pass/Fail) logic cho từng kịch bản (ví dụ: `primary_timeout_100` sẽ pass nếu tỷ lệ phục vụ thành công thông qua fallback hoặc cache > 90%).
    *   Chỉnh sửa config `all_healthy` trong file `.yaml` về mức lỗi `0.0` để có một kịch bản làm mốc đo lường hoàn hảo.

---

## 2. Vị trí các kết quả và Cách kiểm tra

### 2.1. File Báo cáo Tự động (Metrics)
*   **Vị trí:** `reports/metrics.json`
*   **Nội dung:** Chứa toàn bộ các con số thống kê sau khi chạy giả lập 400 yêu cầu (requests) dưới nhiều tình huống hỏng hóc khác nhau.

### 2.2. File Báo cáo Phân tích Cuối cùng (File nộp bài)
*   **Vị trí:** `reports/final_report.md`
*   **Nội dung:** Đây là file báo cáo tổng kết chuẩn bị sẵn để bạn nộp. Nó chứa sơ đồ kiến trúc (Architecture), bảng phân tích thông số (Configuration), kết quả test (Metrics) và lý giải chi tiết điểm yếu hệ thống (Failure analysis).

### 2.3. Cách tự kiểm tra (Test)
Bạn có thể mở terminal và chạy lại các lệnh sau để tự xác minh kết quả:
```bash
# 1. Kiểm tra bộ code có vượt qua tất cả các test case của giáo viên không
pytest -v

# 2. Sinh lại kết quả mô phỏng chạy bằng lệnh Python
python scripts/run_chaos.py --config configs/default.yaml --out reports/metrics.json
```

---

## 3. Giải thích ý nghĩa của các kết quả đạt được

Dưới đây là phần giải thích dựa trên số liệu thực tế đang có trong file `reports/metrics.json`:

1.  **Tổng quan Hệ thống (Availability & Error Rate):**
    *   **Độ sẵn sàng (Availability) đạt 98.25%**: Đây là một kết quả tuyệt vời trong môi trường hỗn loạn (chaos) - nơi mà có kịch bản LLM chính sập 100% hoặc chập chờn 50%. Nhờ có lớp bảo vệ Circuit Breaker và Fallback định tuyến sang LLM dự phòng, hệ thống vẫn phục vụ được 98.25% yêu cầu thay vì sụp đổ hoàn toàn.
    *   **Tỷ lệ lỗi (Error Rate) chỉ 1.75%**: Khoảng lỗi nhỏ này xảy ra do trong mô phỏng, đôi khi LLM dự phòng (backup) cũng bị lỗi xác suất (5%) ngay trong lúc LLM chính đang sập, dẫn đến hệ thống rơi vào trạng thái `static_fallback` (buộc phải trả về tin nhắn lỗi tĩnh).

2.  **Hiệu suất (Latency):**
    *   **Độ trễ trung bình P50: 234ms**
    *   **Độ trễ P95: 516ms**
    *   **Giải thích:** Nhờ có bộ nhớ đệm (Cache), hơn một nửa các câu hỏi được trả lời ngay lập tức (0ms), kéo thời gian phản hồi trung bình (P50) xuống rất thấp. Các yêu cầu thuộc nhóm P95 (5% yêu cầu chậm nhất) mất khoảng 516ms vì phải đi qua LLM thực tế hoặc phải chịu thời gian rớt xuống LLM fallback.

3.  **Tiết kiệm chi phí & Tối ưu hóa nhờ Cache:**
    *   **Tỷ lệ trúng Cache (Cache Hit Rate): 61.0%**
    *   **Chi phí đã tiết kiệm (Estimated Cost Saved): $0.244**
    *   **Giải thích:** Redis Cache đã làm việc cực kỳ hiệu quả. 61% số lượng câu hỏi đã được trả lời thẳng từ Cache mà không cần gọi API tốn tiền của LLM. Việc dùng `SharedRedisCache` đảm bảo rằng dù kiến trúc có scale ra chạy nhiều máy chủ, chúng đều dùng chung một bộ nhớ đệm này, tối đa hóa tỷ lệ "hit".

4.  **Sự phục hồi của Circuit Breaker:**
    *   **Số lần ngắt mạch (Circuit Open Count): 7 lần**
    *   **Thời gian phục hồi (Recovery Time): ~2255 ms**
    *   **Giải thích:** Khi LLM chính sụp đổ (ví dụ kịch bản fail 100%), ngắt mạch sẽ "Mở" (OPEN) để chặn các cuộc gọi vô ích, không để hệ thống mất thời gian chờ timeout vô nghĩa (tránh retry storm). Thời gian ~2255ms chính là khoảng thời gian từ lúc ngắt mạch cho đến khi mạch tự động "Đóng" (CLOSED) trở lại sau khi thăm dò (probe) thành công. Con số này hoàn toàn khớp và chứng minh cấu hình `reset_timeout_seconds: 2` hoạt động chính xác.

5.  **Giải quyết vấn đề Ngữ nghĩa (Sematics) của Sinh viên:**
    *   Ban đầu, hệ thống dễ nhầm lẫn câu hỏi "chính sách năm 2024" và "chính sách năm 2026" vì chúng giống nhau tới hơn 80% từ vựng. Thuật toán `character 3-grams` kết hợp với guardrail `_looks_like_false_hit` đã giải quyết triệt để lỗi này. 
    *   **Bằng chứng:** Bài test `tests/test_todo_requirements.py::test_semantic_cache_should_not_false_hit_different_intent` của giáo viên đã chuyển từ trạng thái `XFAIL` (chấp nhận thất bại do chưa làm xong) sang `XPASS` (đã pass thành công ngoài mong đợi).
