# Quokka Giggles — Lighting Consistency Template

> Bản sao trong repo tổng hợp muse-video-skills. Bản chính nằm ở
> `workspace/goals/qokka-giggles-video-production/files/quokka-lighting-template.md`.
> Sửa thì sửa ở bản chính rồi đồng bộ sang đây.

Nguồn rút ra: `masonmosen/muse-video-prompt-skill` (440 sao, cập nhật 02/12/2026, MIT), đã tải về 02/12/2026 tại `workspace/skills-downloads/muse-video-prompt-skill/`.
Skill này viết cho Muse Video tích hợp sẵn, KHÔNG phải cho Google Flow — nên chỉ lấy kỷ luật viết prompt, không lấy cơ chế sinh của nó.

## 1. Điều skill này chứng minh (có case thật)

- **Mô tả nhân vật phải dán nguyên văn từng chữ qua mọi clip.** Viết lại là nguyên nhân số 1 gây biến mặt. Ánh sáng cũng vậy: viết lại là nguyên nhân gây giật sáng khi ghép.
- **Từ màu phải tuyệt đối, không tương đối.** Case Tokyo Metro: muốn sàn "xám đậm" nhưng chỉ viết "dark grey" thì model vẽ thành xanh-tím. Phải viết "dark grey, no blue tint".
- **Ràng buộc quan trọng phải viết thành đoạn riêng, mạnh.** Case rooftop POV: ràng buộc yếu ("chỉ cho tay vào khung") bị model bỏ qua, vai nam chính lọt vào khung 5s và 8s.
- **Snapshot không khóa mặt.** Case Mahjong 30s đã tự sửa: 3 đoạn nối bằng snapshot vẫn ra 3 người khác nhau. Snapshot chỉ giữ xác suất phong cách, không giữ danh tính. Với Flow cũng vậy: đừng trông chờ model tự giữ — khóa bằng Start Frame + mô tả nguyên văn.
- **Mỗi đoạn chỉ 2–3 nhịp, trục thời gian viết theo từng đoạn 10s**, không viết trục dài 15/30s (model sẽ nén).

## 2. Khối Ánh Sáng — dán NGUYÊN VĂN vào mọi clip và mọi Start Frame

Viết khối này MỘT lần cho cả video (theo cảnh đầu tiên), rồi copy-paste y hệt sang Clip 2, Clip 3 và prompt vẽ Start Frame. Không diễn đạt lại, không rút gọn, không đổi thứ tự.

```
LIGHTING (identical in every clip, do not change):
Light source: [vd: warm ceiling lamp directly above the table]
Direction: [vd: light comes from top-left, shadows fall to bottom-right]
Colour temperature: [vd: warm yellow 3000K, no blue tint, no cool daylight]
Intensity: [vd: bright and even, soft shadows only, no harsh contrast, no dark corners]
Time of day: [vd: daytime, soft daylight through the window on the left]
Wall and floor colours under this light: [vd: cream walls, light wooden floor, no colour shift]
```

### Hai khối mẫu dùng ngay

**Phòng khách ban ngày:**
```
LIGHTING (identical in every clip, do not change):
Light source: soft daylight through the large window on the left, plus a warm ceiling lamp.
Direction: light comes from the left, shadows fall gently to the right.
Colour temperature: warm neutral daylight, no blue tint, no orange cast.
Intensity: bright and even across the whole room, soft shadows only, no harsh contrast, no dark corners.
Time of day: daytime. Wall and floor colours under this light: cream walls, light wooden floor, no colour shift.
```

**Phòng ngủ / phòng khách ban đêm:**
```
LIGHTING (identical in every clip, do not change):
Light source: one warm bedside lamp on the left, no overhead light, no moonlight.
Direction: light comes from the left, shadows fall gently to the right.
Colour temperature: warm yellow 3000K, no blue tint, no cool daylight.
Intensity: dim and cosy, soft shadows only, faces clearly lit, background slightly darker but still visible.
Time of day: night. Wall and floor colours under this light: cream walls, light wooden floor, no colour shift.
```

## 3. Prompt Flow cho Quokka, theo mẫu 6 phần của skill

```
[Duration / aspect] [One-sentence scene]
Characters (copy verbatim in every clip): age / face / hair (locked) / clothes / position — A on the left, B on the right, wide full-body shot.
Scene: room, same furniture in the same places.
LIGHTING: [paste the Lighting block above verbatim]
Beats with timeline:
  0–2s: ...
  2–5s: ...
Camera: static wide shot, no pan, no zoom, no camera movement unless the beat says so.
Dialogue: "..." (who speaks, tone)
Style: colourful 2D webcomic, 9:16, normal human skin faces, proper arms and legs with hands and feet, not thin stick limbs. Logo "Quokka Giggles" placed naturally on [object].
Restrictions: do not change the lighting, light direction, shadow direction, colour temperature, wall colour, furniture positions, characters' faces, hairstyles or clothes. No lighting change between clips. No extra light source. No face drift.
```

## 4. Đầu mỗi Clip 2 trở đi — khai báo nối tiếp

Dán đoạn này lên đầu prompt Clip 2, Clip 3 (dịch ý, giữ nguyên nghĩa):

```
This is Clip N of [total], continuing the exact same room, characters, clothing,
hairstyles, lighting and 2D webcomic style as the previous clip.
Use the provided last-frame image as the Start Frame. Do not redraw the room.
```

Flow không có `resume_from_snapshot_id` như Muse Video. Cách nối của Quokka vẫn là rule cũ: **lấy frame cuối clip trước làm Start Frame cho clip sau** (Image-to-Video). Khối Ánh Sáng chỉ là lớp khóa thứ hai, không thay Start Frame.

## 5. Khi Flow từ chối vì filter

Chỉ làm mềm hành động / cảm xúc, GIỮ NGUYÊN bối cảnh — tức giữ nguyên cả khối Scene + Lighting từng chữ. (Đã là bài học 24/11 với #25 Clip 3: đổi "jail bars" thành "metal railing" thì Flow vẽ lại cả cảnh.)

## 6. QC ở mối nối — thêm vào checklist hiện có

Ngoài xem frame đầu / giữa / cuối mỗi clip và transcribe Whisper, kiểm tra riêng ở ±1s quanh mối nối:
- Hướng bóng có đổi bên không?
- Màu tường / sàn có đổi tông không (vd: đang ấm bỗng lạnh xanh)?
- Nguồn sáng có thêm / mất không (vd: Clip 1 đèn trần, Clip 2 bỗng có nắng cửa sổ)?
- Mặt nhân vật có tối / sáng đột ngột không?

Một lỗi ánh sáng ở mối nối = làm lại clip đó, không sửa bằng cách đổi khối Ánh Sáng của clip sau cho khớp lỗi — sửa clip lỗi, giữ khối chuẩn.

## 7. Cái KHÔNG lấy từ skill này

- `resume_from_snapshot_id`: chỉ có ở Muse Video, Flow không có.
- Đối thoại mặc định "tiếng Quan thoại giọng Đài Loan": Quokka thoại tiếng Anh.
- Giới hạn 10s cứng của Muse Video: Flow chia clip theo thoại 2/4/6/8/10s như quy trình Quokka hiện tại.
- Script `bin/extract_frames.py`: không chạy script của repo ngoài; QC Quokka vẫn xem frame trực tiếp + Whisper local như cũ.
- Lưu ý (đã sửa 02/12 theo xác nhận của Toản): README của skill ghi tác giả bị chặn theo vùng của họ (403 `video_not_available`, tới 01/12/2026) — nhưng **Muse Video ở Úc KHÔNG bị chặn**, Toản dùng bình thường. Nên vòng kín sinh → ghép → kiểm tra của skill dùng được đầy đủ với tài khoản của Toản; phần chưa kiểm chứng live chỉ là trên máy tác giả, không phải ở Úc.
