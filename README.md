# muse-video-skills — repo tổng hợp skill làm video cho Muse

Bộ sưu tập các skill làm video cho Muse (Muse Video), gom từ 5 repo công khai,
kèm chỉ đường dùng cái nào cho việc gì, và template ánh sáng của Quokka Giggles.

## Trạng thái hiện tại — 02/12/2026

**Đã chép file vào (vendored).** File của 4 skill MIT đã nằm trong `skills/` (đúng commit đã chốt
trong `SOURCES.md`, đã rà hết script trước khi chép — xem "An toàn" bên dưới). Trong repo này có:

- `README.md` — file này: tổng quan + cách cài
- `SOURCES.md` — bảng nguồn: từng repo, license, commit đã chốt (SHA), lấy phần nào, bỏ phần nào
- `docs/ROUTING.md` — làm việc gì thì dùng skill nào
- `skills/README.md` — bố cục thư mục `skills/` và lệnh cài từng skill
- `quokka/lighting-template.md` — template giữ ánh sáng đồng nhất cho Quokka Giggles (do Bột tự viết)
- `LICENSE` — MIT, chỉ áp cho các file do repo này tự viết (README, docs, template Quokka).
  Mỗi skill gốc giữ license riêng của nó khi được chép vào.

## Cài đặt — chạy các lệnh này để kéo skill gốc về `skills/`

```bash
git clone https://github.com/masonmosen/muse-video-prompt-skill.git skills/muse-video-prompt-skill
git clone https://github.com/LuoJiangYong/muse-video-skill.git skills/muse-video-skill
git clone https://github.com/svenkatreddy/universal-video-skills.git skills/universal-video-skills
git clone https://github.com/nanbada/muse-creative-skills.git skills/muse-creative-skills
# dichenxiang/muse-video-prompt: KHÔNG có license nên không chép, chỉ đọc tại link gốc — xem SOURCES.md
```

Sau khi clone, đọc `docs/ROUTING.md` trước khi dùng để khỏi lẫn nhau:
mỗi skill đều có file `SKILL.md` và `consistency.md` riêng, tên trùng nhau nhưng nội dung khác nhau.

## Các skill trong bộ — tóm tắt một dòng

| Skill | Vai trò |
|---|---|
| masonmosen/muse-video-prompt-skill (440 sao) | Vòng kín cho Muse Video: viết prompt 6 phần → sinh → ghép nhiều đoạn → kiểm tra từng khung hình |
| LuoJiangYong/muse-video-skill (270 sao) | Tiền kỳ: ý tưởng → kịch bản / storyboard / mỹ thuật → prompt cho model, 38 case, ê-kíp 6 vai |
| svenkatreddy/universal-video-skills (19 sao) | Bộ 9 skill trung lập nhiều nền tảng: viết prompt, đạo diễn, giữ nhân vật, thoại, ghép, adapter Veo / Kling / Runway / Sora / Muse |
| nanbada/muse-creative-skills (1 sao) | Quay kiểu điện thoại, quảng cáo dọc, Veo vertical clip — chỉ lấy thư mục `video/`, bỏ phần kênh/ảnh |
| dichenxiang/muse-video-prompt (34 sao) | Đạo diễn / quay phim / tính liên tục / storyboard — chỉ link, không chép (không có license) |

Hai repo trong list gốc đã chết 404 nên không có trong bộ này:
`Git-FED/MuseAi-Skill-video-editing`, `nxrskyaa/muse-motion-skills`.

## Điều quan trọng cần biết trước khi dùng

- **Muse Video ở Úc KHÔNG bị chặn.** Từng bị chặn 403 hồi tháng 10, nhưng Muse ra mắt ở Úc
  17/11/2026 thì mở lại rồi; Bột đã tạo thử clip 10s bằng Muse Video ngày 27/11.
  Cái chặn 403 trong README của masonmosen chỉ là vùng của tác giả.
- **Snapshot / nối đoạn không khóa được mặt.** Case Mahjong 30s của chính tác giả masonmosen:
  3 đoạn nối bằng snapshot vẫn ra 3 người khác nhau. Muốn giữ nhân vật thì mô tả phải dán
  nguyên văn từng chữ qua mọi đoạn + dùng Start Frame / ảnh tham chiếu, không trông chờ model tự giữ.
- **Mỗi đoạn tối đa 10s.** Muốn dài hơn thì chia theo nhịp thoại rồi ghép bằng ffmpeg (xem skill masonmosen).
- **Quokka Giggles làm bằng Google Flow, không phải Muse Video.** Phần dùng chung được là kỷ luật
  viết prompt (đặc biệt là khối ánh sáng trong `quokka/lighting-template.md`), không phải cơ chế sinh.

## An toàn — đã rà script 02/12/2026 (trước khi chép)

- 14 script đã rà: Luo 9 script Python, mason 1, sven 4 (3 Python + 1 shell test). Kết quả: đều an toàn
  để chép vào — không có script nào gọi mạng, đọc credential, xóa file hay tự cài đặt gì.
  Chi tiết: Luo chỉ dùng thư viện chuẩn (argparse/json/pathlib...) + đọc JSON/Markdown và ghi file output
  do người dùng chỉ định; 2 script cần pyyaml nếu muốn chạy (build_index, validate_state). mason chỉ gọi
  ffprobe/ffmpeg local. sven: concat + contact sheet chỉ gọi ffprobe/ffmpeg; identity_score.py tải weight
  CLIP ~350MB về máy ở lần chạy đầu (có ghi rõ trong script) và cần torch + open_clip_torch + Pillow.
- nanbada: thư mục video/ chép vào KHÔNG có script nào (toàn Markdown) — các script .py của repo đó
  nằm ngoài video/ nên không chép theo.
- Đã loại bỏ khi chép: thư mục .git của từng repo (kèm hook mẫu) và .github/workflows/quality-gate.yml
  của Luo (workflow này sẽ chạy trên GitHub Actions nếu đẩy lên mà bật Actions).
- Quy tắc vẫn giữ: đừng chạy script nào khi chưa đọc; identity_score.py chỉ chạy khi đã cài đủ
  torch/open_clip và chấp nhận tải weight 350MB.
