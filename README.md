# ijoysoft Video Maker — Remote data dump

Tải từ CDN của app mẫu `video.maker.photo.music.slideshow` (`com.ijoysoft.videoeditor`).
Ngày tải: 2026-12-29. Tổng: **7.276 file tài nguyên (~1.8 GB)** + 22 file config.

## Cấu trúc thư mục
```
config/          22 file *_data.json / *_version.json (manifest các loại tài nguyên)
resources/
  template/      1706  gói slideshow template .zip + preview   (host editlibres)
  theme/         1003  theme slideshow (preview + resource)     (host gslideshowres)
  theme_template/ 484  theme kiểu cũ (resource_3/...)            (host gslideshowres)
  sticker/       1142  ảnh sticker editor (data/sticker/...)     (host editlibres)
  sticker_pag/   1079  sticker PAG .zip + ảnh                    (gslideshowres + editlibres)
  background/     444  ảnh nền (data/background/...)             (host editlibres)
  frame/          387  khung + preview (data/frame/...)          (host editlibres)
  music/          501  nhạc .mp3 (/musicD/...)                   (host gslideshowres)
  particle/       189  hiệu ứng hạt .pag                         (host gslideshowres)
  decorate/       166  trang trí (data/decorate/...)             (host editlibres)
  transition/     175  file chuyển cảnh (.pag/shader)            (host gslideshowres)
```

## Host CDN
- `https://gslideshowres.ijoysoftconnect.com/` — tài nguyên slideshow (transition, music, particle, theme, sticker PAG...)
- `https://editlibres.ijoysoftconnect.com/`    — thư viện editor (template, sticker, frame, background, decorate...)

## Ghi chú
- **Không phân trang**: mỗi config là 1 file JSON liệt kê toàn bộ; resource tải lazy theo item.
- Vài field trong config là **chuỗi credit nhạc / tiêu đề đa ngôn ngữ** (pixabay/youtube/filmmusic.io, "Provided by...", tên bản dịch) — không phải file, đã bỏ qua, không tính là thiếu.
- `font / collage / freestyle / online_material / imageMaterial / local_sticker` **không có trên CDN** (chỉ đóng gói trong APK) nên không tải. (Font: theo yêu cầu đã bỏ qua.)
- `innerborder`: config chỉ có `prefix`, tài nguyên thật theo id — chưa dump (số lượng nhỏ).

File phụ: `_manifest.tsv`, `_download_list.tsv`, `_curl.cfg`, `_tally.md`.
