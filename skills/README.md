# skills/ — thư mục chứa các skill gốc (ĐÃ CHÉP VÀO 02/12/2026)

Đã chép file của 4 skill MIT vào đây (đúng commit đã chốt trong `SOURCES.md`, đã rà script trước khi chép).
dichenxiang KHÔNG có trong này — không license nên chỉ link, không chép.

```
skills/
├── muse-video-prompt-skill/   # masonmosen — 13 file, 60K
├── muse-video-skill/          # LuoJiangYong — 276 file, 39M (phần lớn là ảnh/video demo trong docs/)
├── universal-video-skills/    # svenkatreddy — 62 file, 260K
└── muse-creative-skills/      # nanbada — 32 file, 228K (LICENSE + README + thư mục video/ only)
```

Muốn cập nhật lên bản mới của skill gốc thì clone lại upstream rồi chép đè theo đúng quy tắc dưới đây,
hoặc chạy lại các lệnh clone ở `README.md` vào chỗ khác rồi so sánh. Không sửa nội dung skill gốc
trong thư mục này — mọi điều chỉnh của riêng mình viết vào `docs/` hoặc `quokka/` ở ngoài.

```bash
git clone https://github.com/masonmosen/muse-video-prompt-skill.git skills/muse-video-prompt-skill
git clone https://github.com/LuoJiangYong/muse-video-skill.git skills/muse-video-skill
git clone https://github.com/svenkatreddy/universal-video-skills.git skills/universal-video-skills
git clone https://github.com/nanbada/muse-creative-skills.git skills/muse-creative-skills
```

Bố cục sau khi cài:

```
skills/
├── muse-video-prompt-skill/   # masonmosen — vòng kín Muse Video (MIT)
├── muse-video-skill/          # LuoJiangYong — tiền kỳ, 38 case (MIT, ~39 MB)
├── universal-video-skills/    # svenkatreddy — 9 skill trung lập (MIT)
├── muse-creative-skills/      # nanbada — chỉ dùng thư mục video/ bên trong (MIT)
└── (không có dichenxiang)     # không license → chỉ link, không chép
```

Quy tắc khi chép file vào đây (khi Toản quyết chép thay vì chỉ clone):

- Giữ nguyên từng skill trong thư mục riêng, kèm file LICENSE gốc của nó. Đừng gộp các file
  cùng tên (`SKILL.md`, `consistency.md`) vào một chỗ.
- Đừng chạy script `.py` / `.sh` trong này trước khi đọc xem nó làm gì.
- Đừng sửa nội dung skill gốc trong thư mục này — mọi điều chỉnh của riêng mình viết vào
  `docs/` hoặc `quokka/` ở ngoài, để khi skill gốc cập nhật vẫn kéo về được.
