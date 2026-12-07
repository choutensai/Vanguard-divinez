# Vietsub Cardfight!! Vanguard Divinez

Kho phụ đề tiếng Việt cho extension **My Vietsub for YouTube**.

## Cấu trúc
```
index.json      ← danh sách tập: ID video YouTube → file phụ đề
subs/           ← các file .srt / .vtt / .ass
```

## Thêm một tập mới
1. Trong extension, mở video trên YouTube → tải file Vietsub lên → chỉnh "Lệch giờ" cho khớp.
2. Bấm **☁ Chuẩn bị đưa lên kho chung** → **Tải file phụ đề** và **Copy dòng**.
3. Bỏ file vào thư mục `subs/`, dán dòng vào trong `"videos": { ... }` của `index.json`
   (các dòng cách nhau bằng dấu phẩy):

```json
{
  "videos": {
    "ID_VIDEO_TAP_1": { "label": "Divinez – Tập 1", "file": "subs/Divinez_Tap_1.srt" },
    "ID_VIDEO_TAP_2": { "label": "Divinez – Tập 2", "file": "subs/Divinez_Tap_2.srt", "offset": 0.5 }
  }
}
```
4. Commit & push. Người dùng extension sẽ thấy bản mới trong khoảng 10 phút (hoặc bấm "↻ Tải lại").

`ID_VIDEO` là phần sau `watch?v=` trong link YouTube, ví dụ `https://www.youtube.com/watch?v=dQw4w9WgXcQ` → `dQw4w9WgXcQ`.

## Link kho cho extension
```
https://raw.githubusercontent.com/choutensai/Vanguard-divinez/main/index.json
```
Link này đã được cài sẵn trong `config.js` của extension, nên bạn bè chỉ cần cài extension là dùng được.
(Có thể đổi link trong mục **Kho Vietsub chung** ở popup.)
