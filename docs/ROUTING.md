# ROUTING — làm việc gì thì dùng skill nào

## Chọn nhanh

| Việc cần làm | Dùng skill nào | Ghi chú |
|---|---|---|
| Phim ngắn / video review bằng Muse Video, từ prompt tới thành phẩm | masonmosen + svenkatreddy `video-prompt-craft` + `video-qa` | Vòng kín: viết prompt 6 phần → sinh từng đoạn ≤10s → ghép ffmpeg → kiểm tra khung hình |
| Lên ý tưởng, kịch bản, storyboard, mỹ thuật trước khi sinh | LuoJiangYong | Tiền kỳ; 38 case để học theo; đừng lấy phần sinh của nó làm chuẩn duy nhất |
| Làm video cho nhiều model (Veo, Kling, Runway, Sora, Muse) | svenkatreddy `model-adapters` | Mỗi model một adapter riêng, đừng dùng prompt Muse áp nguyên cho Veo |
| Giữ nhân vật / ánh sáng đồng nhất qua nhiều đoạn | masonmosen `consistency.md` + `prompt-template.md`, svenkatreddy `character-consistency` + `cinematic-direction/references/lighting-and-color.md`, xem thêm `quokka/lighting-template.md` | Mô tả dán nguyên văn từng chữ; từ màu tuyệt đối ("no blue tint"); ràng buộc mạnh thành đoạn riêng |
| Đạo diễn, quay phim, tính liên tục, storyboard chi tiết | dichenxiang (link gốc, không chép) | Đọc tại repo gốc; không copy nội dung vì chưa có license |
| Quay kiểu điện thoại, quảng cáo dọc, Veo vertical clip | nanbada `video/phone-shot-video`, `video/ad-video-automation`, `video/veo-vertical-clip` | Chỉ lấy thư mục `video/` |
| Quokka Giggles (Google Flow, không phải Muse Video) | `quokka/lighting-template.md` | Chỉ lấy kỷ luật prompt + khối ánh sáng; cơ chế nối clip của Quokka vẫn là frame cuối làm Start Frame |

## Xung đột đã biết — đừng để các skill cãi nhau

1. **Snapshot / nối đoạn không khóa mặt.** masonmosen tự sửa trong case Mahjong 30s: 3 đoạn nối
   bằng snapshot vẫn ra 3 người khác nhau. Các skill khác có thể viết như thể nối đoạn là đủ —
   không đủ. Khóa bằng mô tả nguyên văn + Start Frame / ảnh tham chiếu.
2. **Tên file trùng nhau.** Skill nào cũng có `SKILL.md`, `consistency.md`, `references/`.
   Khi chép vào, giữ nguyên cấu trúc thư mục riêng từng skill, đừng gộp file cùng tên vào một chỗ.
3. **Giới hạn 10s/đoạn là của Muse Video.** Flow chia clip theo thoại 2/4/6/8/10s (quy trình Quokka),
   Veo/Kling có giới hạn riêng — xem adapter tương ứng trong svenkatreddy, đừng áp 10s cho mọi model.
4. **Đối thoại mặc định khác nhau.** masonmosen mặc định thoại tiếng Quan thoại giọng Đài Loan.
   Quokka thoại tiếng Anh; video review của Toản thì theo ngôn ngữ video đó dùng.

## Thứ tự làm một video dài bằng Muse Video (theo masonmosen + svenkatreddy)

1. (Tùy) Lên kịch bản/storyboard bằng LuoJiangYong.
2. Viết prompt theo mẫu 6 phần của masonmosen; viết khối ánh sáng MỘT lần rồi dán nguyên văn
   qua mọi đoạn (xem `quokka/lighting-template.md` để lấy mẫu khối).
3. Chia theo nhịp thoại, mỗi đoạn ≤10s, mỗi đoạn 2–3 nhịp; đầu đoạn 2 trở đi ghi rõ
   "đoạn N của X, tiếp nối cùng nhân vật / cảnh / ánh sáng".
4. Sinh từng đoạn, giữ lại file từng đoạn; ghép bằng ffmpeg concat.
5. Kiểm tra: xem khung đầu / giữa / cuối mỗi đoạn, và ±1s quanh mỗi mối nối
   (hướng bóng, màu tường/sàn, nguồn sáng có thêm/mất không, mặt có tối/sáng đột ngột không).
6. Âm thanh, khẩu hình, giọng: Muse Video không cho nghe trước bằng tool — Toản nghe và quyết cuối.
