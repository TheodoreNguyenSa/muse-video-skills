# skills/ — thư mục chứa các skill gốc

Thư mục này đang TRỐNG trong bản skeleton. Nó được lấp đầy bằng bước cài đặt ở `README.md`:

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
