# 🎂 Thiệp Mời Sinh Nhật — Tiến Đạt 22 tuổi

Trang thiệp mời sinh nhật online của **Ngô Đức Phan Tiến Đạt** (27/12/2004 → tròn 22 tuổi ngày **27/12/2026**),
gửi tới hội bạn thân: Tố Nga, Thanh Phong, Việt Quang, Kim Chi, Ngọc Trâm và Minh Quân.

🌐 Xem thiệp: https://tiendat11.github.io/sinh-nhat-tien-dat-22/

Link cá nhân hoá từng khách (bì thư mang đúng tên người nhận):

- `?to=to-nga` · `?to=thanh-phong` · `?to=viet-quang`
- `?to=kim-chi` · `?to=ngoc-tram` · `?to=minh-quan`

## Tính năng

- 💌 Cổng bì thư 3D mang tên khách, chạm mở → pháo giấy + pháo hoa
- 🎆 Pháo hoa định kỳ, chạm vào trang là bắn pháo giấy, vệt sao theo con trỏ
- 🕯️ Thổi nến tương tác (nhấn giữ), điều ước + pháo hoa ăn mừng
- 🎵 Nhạc Happy Birthday phối khí AI (`assets/happy-birthday-ai.mp3`)
- 🎬 Video animation bánh kem AI, background + thumbnail tạo bằng AI
- 👥 Lưới avatar hội bạn thân + lời nhắn tình bạn riêng từng người
- ⏳ Đếm ngược, lịch tháng 12/2026 khoanh ngày 27, thêm vào lịch (.ics)
- 💬 RSVP một chạm qua Messenger, hiệu ứng GSAP + thẻ nghiêng 3D

## Cấu trúc

```
index.html                  # toàn bộ trang (HTML/CSS/JS một file)
assets/
  background-vertical.jpg   # ảnh nền dọc AI
  thumbnail-og.jpg          # ảnh bìa khi gửi link
  cake-hero.webp            # ảnh bánh kem AI
  birthday-animation.mp4    # video animation AI
  happy-birthday-ai.mp3     # nhạc phối khí AI
  avatars/<slug>.jpg        # avatar 6 khách mời
```

Chỉnh giờ/địa điểm tiệc: sửa khối `CONFIG` ở đầu `<script>` trong `index.html`.
Deploy: GitHub Pages, branch `main`, thư mục gốc.
