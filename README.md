# thanhmai — Mai Bot

Bot Telegram chạy trên GitHub Actions (long polling). AI gọi qua **NVIDIA NIM**
(`https://integrate.api.nvidia.com/v1`), có model dự phòng tự động.

## Model

| Vai trò | Model |
|---|---|
| Chính | `minimaxai/minimax-m3.1-flash` |
| Dự phòng | `z-ai/glm-5.3-flash` |

Model chính lỗi (HTTP lỗi, hết hạn mức, timeout, trả lời vô nghĩa) thì bot tự thử model kế tiếp.

### Đổi model — 3 cách

1. **Ngay trên Telegram** (có hiệu lực tức thì, được lưu cho các lượt chạy sau):
   - `/model` — xem chuỗi model đang dùng
   - `/model 2` hoặc `/model z-ai/glm-5.3-flash` — đặt làm model chính, các model còn lại thành dự phòng
   - `/model a/b c/d` — đặt thứ tự ưu tiên a, rồi c
   - `/model reset` — về mặc định
2. **Variable `LLM_MODELS`** (Settings → Secrets and variables → Actions → tab *Variables*):
   `minimaxai/minimax-m3.1-flash,z-ai/glm-5.3-flash` — áp dụng từ lượt chạy kế tiếp.
3. Sửa `DEFAULT_MODELS` trong `bot.py`.

Tên model lấy ở <https://build.nvidia.com/models>. Lựa chọn bằng `/model` được ưu tiên hơn `LLM_MODELS`.

### Tham số riêng cho từng model (tuỳ chọn)

Variable `LLM_EXTRA_BODY` là JSON, khoá là tên model, ví dụ:

```json
{"minimaxai/minimax-m3.1-flash": {"top_p": 0.9}, "z-ai/glm-5.3-flash": {"top_p": 0.9}}
```

Biến `LLM_MAX_TOKENS` (mặc định 2048) chỉnh số token tối đa mỗi câu trả lời.

## Secrets cần có

`TELEGRAM_BOT_TOKEN`, `CHAT_ID`, `NVIDIA_API_KEY` (dạng `nvapi-...`), `STATE_REPO`, `STATE_REPO_TOKEN`,
`SYSTEM_PROMPT`, `STYLE_REMINDER`, `PROACTIVE_INSTRUCTION`.

> Secret `DEEPSEEK_API_KEY` cũ không còn dùng nữa, có thể xóa.
