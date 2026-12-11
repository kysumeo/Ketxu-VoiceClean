# Ketxu's Tools - VoiceClean

Ứng dụng lọc nhiễu giọng nói thời gian thực (48 kHz) giao diện **Fluent Dark** viết bằng **C++17 (Win32 + GDI+ + DWM)**, chạy hoàn toàn offline dựa trên mô hình AI **HarmoChrono** (ONNX Runtime).

---

## Tác giả & Nguồn gốc mô hình AI (HarmoChrono)

**Ketxu's Tools - VoiceClean** là công cụ lọc nhiễu âm thanh/video trên Windows được phát triển dựa trên mô hình AI và bộ suy luận nhân quả (causal streaming) **HarmoChrono** của tác giả **Võ Văn Phúc**.

* **Tác giả mô hình gốc:** Võ Văn Phúc
* **GitHub Repository:** https://github.com/vovanphuc/HarmoChrono
* **Hugging Face:** https://huggingface.co/VoVanPhuc/HarmoChrono
* **Facebook:** https://www.facebook.com/VoVanPhucc/

_Các bạn có thể thử trên chính webGPU của tác giả https://huggingface.co/spaces/VoVanPhuc/HarmoChrono-WebGPU_

---

## Tính năng chính

* **Giao diện Fluent Dark hiện đại:** Cửa sổ không viền bo góc (Windows 11 DWM), hỗ trợ kéo thả tệp, cuộn chuột, thanh tiến trình từng tệp, thời gian chạy và ước tính thời gian còn lại (ETA).
* **Xử lý đơn tệp & hàng loạt (Batch):** Chọn hoặc kéo thả nhiều tệp cùng lúc; hỗ trợ tick chọn/bỏ tick từng tệp, sắp xếp danh sách theo cột (`Tệp tin`, `Dung lượng`, `Thời lượng`, `Tiến trình`) và dừng/tiếp tục linh hoạt.
* **Nghe thử & so sánh trực tiếp ngay trên từng dòng:** Nút phát **Đỏ** (bản gốc) và **Xanh** (bản đã lọc) kèm thanh tua mở rộng ngay dưới dòng đang phát.
* **Hỗ trợ đa định dạng âm thanh & tách âm thanh từ video:**
  * Giải mã trực tiếp `WAV`, `MP3`, `FLAC` qua `miniaudio`.
  * Hỗ trợ `M4A`, `AAC`, `OGG`, `OPUS`, `WMA` và tách/ghép âm thanh từ video `MP4`, `MKV`, `MOV`, `WEBM`, `AVI` thông qua `ffmpeg.exe` (nếu có).
* **Tự động phát hiện & tải thành phần còn thiếu:** Khi mở hoặc sử dụng mà thiếu `onnxruntime.dll`, `ffmpeg.exe` hoặc model `.onnx` trong thư mục `weights\`, ứng dụng tự mở trình quản lý tải trực tiếp hoặc mở link nguồn tương ứng.
* **Tích hợp Menu chuột phải Windows:** Thêm/gỡ nhanh tùy chọn *"Lọc nhiễu với Ketxu-VoiceClean"* (không yêu cầu quyền Administrator) để đẩy tệp vào hàng chờ.

---

## Hướng dẫn sử dụng bản Release

1. Tải file **`Ketxu-VoiceClean.exe`** từ mục **Releases** và đặt vào một thư mục riêng bất kỳ (ví dụ `Ketxu's Tools - VoiceClean\`).
2. Khi mở ứng dụng lần đầu, nếu thiếu `onnxruntime.dll` hoặc model AI, ứng dụng sẽ tự mở bảng **Quản lý & Tải thành phần** để bạn chọn tải trực tiếp.
3. Nếu cần xử lý video (`MP4`, `MKV`, `MOV`...) hoặc định dạng `M4A`/xuất `MP3`, hãy tải thêm `ffmpeg.exe` ngay trong bảng **Tải thành phần** (hoặc đặt `ffmpeg.exe` cạnh file `.exe`).

```text
Ketxu's Tools - VoiceClean/
├── Ketxu-VoiceClean.exe      # File thực thi chính từ bản Release
├── onnxruntime.dll           # Tự tải qua ứng dụng nếu chưa có
├── ffmpeg.exe                # Tùy chọn: tự tải qua ứng dụng nếu cần xử lý video/MP3
└── weights/                  # Chứa các model .onnx (tự quét theo file hiện có)
    ├── base_int8.onnx
    ├── pro_int8.onnx
    └── ...
