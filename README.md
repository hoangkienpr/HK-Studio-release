# HK Studio — Releases

Bản phát hành Windows của **HK Studio** — trình tạo video âm nhạc offscreen (render FBO, không quay màn hình), hỗ trợ hiệu ứng shader/geometry, lời bài hát, chữ tùy chỉnh và ghi MP4 H.264 + AAC.

- Mã nguồn (private): https://github.com/hoangkienpr/HK-Studio
- Feed cập nhật: `version.json` (định dạng giống HK Super Tools)
- Trang tải: https://github.com/hoangkienpr/HK-Studio-release/releases/latest

## Tải về

Mỗi bản phát hành có 2 file đính kèm trong **Releases**:

| File | Cách dùng |
|---|---|
| `HKStudio-<version>-Setup.exe` | Cài đặt vào `%LOCALAPPDATA%\HK Studio`, có biểu tượng Start Menu |
| `HKStudio-<version>-Portable.exe` | **Không cần cài đặt**: tự giải nén ra thư mục tạm, chạy xong tự dọn |

Yêu cầu: Windows 10/11 x64, OpenGL 3.3 core.

## Lưu ý
- Model lời bài hát (`ggml-small.bin`, ~465 MB) **không gộp trong bản cài**, app tự tải ở tab Lời khi cần.
- Tạo shader bằng AI cần cài [Ollama](https://ollama.com) và kéo model `qwen2.5-coder:7b` (xem tab Shader).
