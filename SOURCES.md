# SOURCES — nguồn của repo tổng hợp

Kiểm chứng ngày 02/12/2026 qua GitHub API. SHA là commit mới nhất lúc kiểm tra.

## 1. masonmosen/muse-video-prompt-skill — MIT, 440 sao, 74 fork

- URL: https://github.com/masonmosen/muse-video-prompt-skill
- HEAD chốt: `e184502501b0` (02/12/2026) — "docs: note extract_frames.py is local-only in verification step"
- Kích thước: ~35 KB, 16 file. Nội dung: `SKILL.md`, `references/` (prompt-template, consistency,
  stitch-workflow, model-notes, dialogue, integration, cases), `bin/extract_frames.py`.
- Vai trò: vòng kín cho Muse Video — viết prompt 6 phần → sinh → ghép nhiều đoạn → kiểm tra khung hình.
- Lấy: toàn bộ. Script duy nhất đã đọc qua README: chỉ gọi ffprobe/ffmpeg local, không mạng, không đọc credential.
- Lưu ý: README ghi tác giả bị chặn 403 theo vùng của họ — ở Úc không bị chặn (Muse ra mắt Úc 17/11/2026).

## 2. LuoJiangYong/muse-video-skill — MIT, 270 sao, 53 fork

- URL: https://github.com/LuoJiangYong/muse-video-skill
- HEAD chốt: `e01a6cf04dbc` (30/09/2026) — "docs: 版本收尾 v0.36.7"
- Kích thước: ~39 MB, 310 file. Nội dung: `SKILL.md`, `CONSTITUTION.md`, `assets/templates/`,
  `assets/examples/` (sci-fi-short, studio-ad-full), `assets/schemas/`, `docs/images/`.
- Vai trò: tiền kỳ — ý tưởng → kịch bản / storyboard / mỹ thuật → prompt cho model下游,
  38 case, ê-kíp 6 vai (đạo diễn / biên kịch / quay phim / mỹ thuật / hiệu ứng / âm thanh).
- Lấy: toàn bộ phần skill + templates; examples chỉ để tham khảo, nặng (39 MB) nên cân nhắc khi public.

## 3. svenkatreddy/universal-video-skills — MIT, 19 sao, 3 fork

- URL: https://github.com/svenkatreddy/universal-video-skills
- HEAD chốt: `0c384d395290` (19/10/2026) — merge PR #3 (script-validation-and-stitching-docs)
- Kích thước: ~136 KB, 86 file. 9 skill trong `skills/`:
  `assembly-and-delivery`, `character-consistency`, `cinematic-direction`, `dialogue-and-audio`,
  `model-adapters` (adapter Veo / Kling / Luma / Runway / Sora / Muse / Pika / Hailuo / Gemini),
  `muse-google-veo-web`, `story-and-shots`, `video-prompt-craft`, `video-qa`.
- Vai trò: bộ skill trung lập nhiều nền tảng; có file riêng `references/lighting-and-color.md`
  (đạo diễn hình ảnh) — tài liệu tham khảo về ánh sáng và màu sắc, dùng được khi viết khối ánh sáng đồng nhất.
- Lấy: toàn bộ.

## 4. nanbada/muse-creative-skills — MIT, 1 sao, 0 fork

- URL: https://github.com/nanbada/muse-creative-skills
- HEAD chốt: `5560927b1071` (27/11/2026) — "spot-the-difference-quiz v1.0.10"
- Kích thước: ~28 MB, 222 file. Chỉ lấy thư mục `video/` (9 skill):
  `ad-video-automation`, `fashion-motion-video`, `phone-shot-video`, `photoreal-selfie-look`,
  `place-video-prompter`, `plant-growing`, `spot-the-difference-quiz`, `veo-vertical-clip`,
  `youtube-shorts-growth`.
- KHÔNG lấy: `channels/` (Coupang reviewer, IG caption, JP SNS...), `image/` (chibi, comic...),
  vì không thuộc chủ đề video cho Muse.
- Vai trò: quay kiểu điện thoại / quảng cáo dọc / Veo vertical clip.

## 5. dichenxiang/muse-video-prompt — KHÔNG CÓ LICENSE, 34 sao, 7 fork

- URL: https://github.com/dichenxiang/muse-video-prompt
- HEAD chốt: `8f8116e5d71b` (11/11/2026) — "Analyse the last three frames, not just the final frame"
- Kích thước: ~173 KB, 29 file. Nội dung: `SKILL.md`, `references/` (cinematography-design,
  continuity-workflow, director-design, first-frame-bilingual, prompt-architecture,
  storyboard-workflow, visual-parameters...), `scripts/` (analyze_video.py, continuity_frames.py,
  muse4ai_client.py, validate_storyboard.py...).
- Vai trò: đạo diễn / quay phim / tính liên tục / storyboard.
- **CHỈ LINK, KHÔNG CHÉP:** repo không có license nên không có quyền mặc định để sao chép
  hay phân phối lại nội dung của nó. Muốn chép phải xin phép tác giả hoặc chờ họ gắn license.
  Các script trong `scripts/` cũng chưa rà — không chạy trước khi đọc.

## Đã loại khỏi bộ

- `Git-FED/MuseAi-Skill-video-editing` — 404 khi kiểm tra 02/12/2026.
- `nxrskyaa/muse-motion-skills` — 404 khi kiểm tra 02/12/2026.
- Các link `t.co` trong bài đăng gốc chỉ là link rút gọn, 4 cái đầu giải ra trùng đúng 4 repo đầu.
