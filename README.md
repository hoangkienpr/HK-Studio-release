# HK Studio — Releases

Bản cài đặt và file portable một lần chạy cho **HK Studio** (trình tạo video âm nhạc offscreen cho Windows, không cần quay màn hình).

Mã nguồn: https://github.com/hoangkienpr/HK-Studio (private)

## Tải về

| File | Cách dùng |
|---|---|
| `HKStudio-0.1.0-Setup.exe` | Cài đặt vào `%LOCALAPPDATA%\HK Studio`, có biểu tượng Start Menu |
| `HKStudio-0.1.0-Portable.exe` | **Không cần cài đặt**: chạy trực tiếp, tự giải nén ra thư mục tạm và dọn khi đóng |

Yêu cầu: Windows 10/11 x64, card đồ thị hỗ trợ OpenGL 3.3 core.

## Lưu ý
- Model lời bài hát (`ggml-small.bin`, ~465 MB) **không gộp trong file cài**, app sẽ tự tải ở tab Lời khi cần.
- Tạo shader bằng AI cần cài thêm [Ollama](https://ollama.com) và kéo model `qwen2.5-coder:7b` (xem tab Shader).
