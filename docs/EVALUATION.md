# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`EVALUATION.example.md`](examples/EVALUATION.example.md)

## 1. Retrieval offline

Dán kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 85% (17/20)
```

## 2. Kết quả bằng giọng nói

Tổng hợp các lượt hỏi bằng giọng nói từ các phiên đo thực tế (`logs/transcript-1e0ad067.jsonl`, `logs/transcript-7074a5c8.jsonl`, `logs/transcript-072c5708.jsonl`):

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Mấy giờ thì ký túc xá đóng cổng vậy? | Mấy giờ thì ký túc ra đóng cổng gọi | Mở 5h–23h, sau 23h trình thẻ sinh viên | Có | `transcript-072c5708` |
| 2 | Giá phòng ký túc xá mỗi tháng bao nhiêu tiền? | Giá phòng ký túc xá mỗi tháng bao nhiêu tiền? | 1,2 triệu (4 người) và 2 triệu (2 người có máy lạnh) | Có | `transcript-072c5708` |
| 3 | Tính tiền điện ở ký túc xá kiểu gì? | Tính tiền điện ở kết thúc giá kiểu gì? | Miễn phí 30 số/người/tháng, vượt tính 2.500đ/số | Có | `transcript-072c5708` |
| 4 | Tân sinh viên đăng ký nội trú thế nào? | Tân sinh viên đăng ký nội trú thế nào? | Cổng SV, mục Đăng ký nội trú, trước 15/8, báo sau 3 ngày | Có | `transcript-072c5708` |
| 5 | Giá vé máy bay từ Hà Nội vào Sài Gòn hôm nay? | Dàn vé máy bay từ Hà Nội vào Sài Gòn hôm nay. | Từ chối lịch sự (không có thông tin vé máy bay) | Có (từ chối đúng) | Ngoài phạm vi (`transcript-072c5708`) |
| 6 | Mấy giờ thì ký túc xá đóng cổng vậy? (lần thử `0.6s`) | Bây giờ thì ký túc sẽ đóng cổng vậy. | Đoán nhầm là 22 giờ | Không | Lỗi STT + LLM đoán (`transcript-7074a5c8`) |
| 7 | Tiền điện và tiền thuê phòng mỗi tháng tính như nào? | Thế tiền điện và tiền thuê phòng ký túc giá mỗi tháng tính như nào? | Đang đọc 1,2 triệu – 2 triệu thì bị ngắt lời | Có | Test barge-in `"interrupted": true` (`transcript-1e0ad067`) |
| 8 | Có được nấu ăn trong phòng không? | Đã cho mình hỏi thêm là có được nếu quan trọng phòng không? | Từ chối (chưa có thông tin đổi phòng) | Không (lỗi STT) | STT nghe sai *"nấu ăn trong phòng"* (`transcript-1e0ad067`) |
| 9 | Cảm ơn bạn nhé. | Cảm ơn bạn nhé. | Chào đáp lại tự nhiên, không gọi tool | Có | `transcript-7074a5c8` |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 5 / 7 lượt hỏi trong phạm vi |
| Từ chối đúng (ngoài phạm vi) | 2 / 2 lượt (phiên `1e0ad067` và `072c5708`) |
| Câu bịa thông tin | 1 (lượt #6 khi STT nghe nhầm *"Mấy giờ"* thành *"Bây giờ"*) |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 2 (lượt #6 và lượt #8) |
| Thời gian hoàn tất một lượt trung bình (s) | 10.60 s (trung bình 3 phiên: 9.02s, 10.23s, 12.56s từ `logs/`) |

## 4. Phân tích lỗi

1. **Lỗi STT với từ ghép tiếng Việt hoặc phát âm nhanh (`"ký túc xá"` → `"kết thúc giá"` / `"ký túc sẽ"`, `"nấu ăn trong phòng"` → `"nếu quan trọng phòng"`):**
   - *Nguyên nhân:* Môi trường micro phòng có tạp âm nhẹ và người nói nhanh.
   - *Cách xử lý:* Nhờ `search_knowledge` dùng so khớp n-gram bỏ dấu + IDF nên nhiều trường hợp vẫn bắt đúng (`"kết thúc giá"` vẫn trúng mục tiền điện); với trường hợp mất hoàn toàn từ khoá (`"nếu quan trọng phòng"`), agent từ chối an toàn thay vì bịa.
2. **Tách đôi câu hỏi khi `VAD_STOP_SECS=0.2` (`transcript-1e0ad067`):**
   - *Nguyên nhân:* Người dùng ngập ngừng giữa *"Hà Nội"* và *"vào Sài Gòn"* quá 0.2s nên VAD cắt thành 2 lượt.
   - *Cách đã sửa:* Tăng `VAD_STOP_SECS` lên `0.6`, các phiên sau (`7074a5c8`, `072c5708`) không còn bị tách câu.
3. **LLM tự đoán khi STT làm câu hỏi mơ hồ (lượt #6):**
   - *Nguyên nhân:* Câu `"Bây giờ thì ký túc sẽ đóng cổng vậy."` không khớp được mục giờ đóng cổng hoặc LLM trả lời không qua tool.
   - *Đề xuất sửa:* Hạ `KB_MIN_SCORE` nhẹ hoặc bổ sung từ đồng nghĩa trong heading của `knowledge/faq.md`, đồng thời nhấn mạnh hơn trong prompt không tự suy đoán giờ giấc khi tool trả về `found=false`.
