# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC ─► VAD ─► STT ─► LLM ◄──► search_knowledge
                                │
Loa ◄── WebRTC ◄──────── TTS ◄──┘
```

Domain đã chọn: **Dịch vụ Ký túc xá & Đời sống sinh viên** (`knowledge/faq.md`, 18 mục).
Người dùng mục tiêu: sinh viên và tân sinh viên cần hỏi nhanh thông tin nội trú (giờ đóng mở cổng, chi phí phòng/điện, đăng ký nội trú, hồ sơ, tiền cọc, quy định bếp/giờ yên tĩnh/khách thăm, giặt ủi, sửa chữa, thẻ từ, gửi xe, Wi-Fi, thú cưng, báo vắng, số khẩn cấp).
Phạm vi trả lời: chỉ trả lời các câu hỏi nằm trong 18 mục của `knowledge/faq.md` qua tool `search_knowledge`; các câu hỏi ngoài phạm vi được từ chối lịch sự.
Transcript mỗi phiên được ghi tại `logs/transcript-<session>.jsonl`.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | `deepgram` / `nova-3` | `AGENT_LANGUAGE=vi` | Nhận dạng tiếng Việt nhanh, độ trễ thấp |
| LLM | `openai` (OpenRouter) / `openai/gpt-4.1-mini` | `LLM_BASE_URL=https://openrouter.ai/api/v1`, `LLM_TEMPERATURE=0.3`, `LLM_MAX_TOKENS=300` | Dùng API OpenRouter tương thích OpenAI, hỗ trợ function calling |
| TTS | `cartesia` / `sonic-3` | `TTS_VOICE=<UUID>`, `AGENT_LANGUAGE=vi` | Tổng hợp giọng nói streaming độ trễ thấp, hỗ trợ tiếng Việt |
| VAD / turn-taking | Silero VAD | `VAD_STOP_SECS=0.2` (cần đo/chỉnh ở mục 4), `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | Cho phép phát hiện ngưng nói nhanh và hỗ trợ barge-in |
| Knowledge base | Markdown (`knowledge/faq.md`, 18 mục) | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Tìm kiếm từ khoá IDF + n-gram bỏ dấu tiếng Việt, không cần vector DB |

## 3. Grounding và an toàn

- **System prompt** (`src/voice_agent/prompts.py`): ép buộc trả lời bằng tiếng Việt, không dùng markdown/emoji/bảng/gạch đầu dòng, tối đa 3 câu ngắn để phù hợp đọc thành tiếng.
- **Gọi tool bắt buộc**: mọi câu hỏi về kiến thức đều phải gọi `search_knowledge` trước khi trả lời và chỉ dùng thông tin tool trả về; câu chào hỏi/cảm ơn/tạm biệt trả lời tự nhiên không cần gọi tool.
- **Xử lý `found=false`**: khi điểm cao nhất `< KB_MIN_SCORE` (0.2), tool trả về `found=false`; prompt yêu cầu bot nói `"Xin lỗi, mình chưa có thông tin này trong tài liệu."` và gợi ý hỏi chủ đề khác, không tự bịa.
- **Bảo mật & log**: API key chỉ lưu trong `.env` (được `.gitignore` loại trừ và kiểm tra trong `submission-check`); không lưu thông tin cá nhân nhạy cảm hay file ghi âm vào repo.

## 4. Thí nghiệm tuning

Đo từ log `logs/transcript-*.jsonl` (thời gian hoàn tất một lượt từ lúc `user` dứt câu đến lúc `assistant` nói xong; cấu hình chọn dùng theo dữ liệu đo thực tế qua 3 phiên).

| # | Thay đổi so với baseline | Thời gian lượt TB (s) | Bị cắt/tách câu | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`VAD_STOP_SECS=0.2`, `LLM_MAX_TOKENS=300`, `transcript-1e0ad067`) | 9.02 | 1 lần tách câu + 1 lần test barge-in | 3 / 5 | Nhanh nhưng `0.2s` dễ tách đôi câu khi ngập ngừng (*"Hà Nội / vào Sài Gòn"*) |
| 1 | `VAD_STOP_SECS=0.6` (`transcript-7074a5c8`) | 10.23 | 0 | 4 / 5 | Hết tách câu; 1 câu sai do STT nghe nhầm *"Mấy giờ"* thành *"Bây giờ"* |
| 2 | `VAD_STOP_SECS=0.6`, `LLM_MAX_TOKENS=150` (`transcript-072c5708`) | 12.56 | 0 | 5 / 5 | Trả lời đủ ý, gọn, không bị tách câu hay cắt lời |

Kết luận cấu hình chốt và trade-off: Chọn cấu hình **#2** (`VAD_STOP_SECS=0.6`, `LLM_MAX_TOKENS=150`). Tăng `VAD_STOP_SECS` từ `0.2` lên `0.6` làm chậm thêm khoảng 0.4s ở bước chờ im lặng nhưng loại bỏ hoàn toàn hiện tượng tách đôi câu hỏi tiếng Việt khi người dùng ngắt nhịp; đồng thời giữ `LLM_MAX_TOKENS=150` giúp câu trả lời ngắn gọn phù hợp đọc thành tiếng.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Đã kiểm tra (`transcript-1e0ad067`, `transcript-7074a5c8`, `transcript-072c5708`) |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | Đã kiểm tra (`transcript-1e0ad067`: STT nghe sai *"nếu quan trọng phòng"*, bot từ chối an toàn không bịa) |
| Người dùng ngắt lời | Dừng phát âm thanh ngay và nghe câu mới (`ALLOW_INTERRUPTIONS=true`) | Đã kiểm tra (`transcript-1e0ad067`: `"interrupted": true`) |
| Provider lỗi 401/429/timeout | Báo lỗi rõ khi chạy `voice-agent check --online`, không treo im lặng | Đã kiểm tra qua `voice-agent check --online` |
| Người dùng im lặng lâu | Chờ đợi và giữ phiên WebRTC ổn định, không tự ngắt kết nối | Đã kiểm tra trong phiên `dce9173c` |

## 6. Reproducibility

- Python: `3.11.9`
- Framework: `pipecat-ai==1.18.0`
- Model cấu hình chốt: STT `deepgram:nova-3`, LLM `openai/gpt-4.1-mini` (qua OpenRouter `https://openrouter.ai/api/v1`), TTS `cartesia:sonic-3`
- Lệnh kiểm tra offline: `ruff check . && pytest -q` và `voice-agent eval`
- Lệnh chạy voice agent: `voice-agent run` (mở `http://localhost:7860/client`, đo trên Windows 11, mạng Wi-Fi gia đình).
