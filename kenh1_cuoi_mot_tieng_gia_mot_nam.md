# Kênh 1 — Cười Một Tiếng, Già Một Năm

> Bản thiết kế tập phim cho **Kênh 1**. Dùng kèm file `ROBLOX_BLENDER_PLAYBOOK.md`: chuẩn kỹ thuật, 6 quy tắc cứng, cổng `audit_collisions.py` và contact sheet 8/8 shot đều áp dụng đầy đủ.
> Video 1080×1920, 30fps, 6 phần × 8 shot = 48 shot, mỗi shot 2,2–2,8s, mỗi phần ~20–25s.
> Không đổi luật thế giới, dàn nhân vật, nét vẽ mặt, bối cảnh hay giọng đọc sang của kênh khác, vì 5 kênh đã được thiết kế để không trùng nhau.

**Luật thế giới:** Ở làng tuyết Hushwick, cứ cười thành tiếng là già thêm đúng 1 năm ngay tại chỗ. Râu mọc, lưng còng, giọng trầm xuống. Cả làng phải sống nghiêm túc, truyện cười bị cấm.

- **Hook (0–3s):** Một cậu bé khúc khích cười, PHỤT hơi tuyết, cậu thành ông cụ 80 tuổi râu dài tới gối.
- **Leo thang:** Pip mê kể chuyện cười nên lỡ làm bạn thân Bo già lên 30 tuổi. Trong lớp, cả dãy bàn phải gồng nhịn cười. Pip kể chuyện "knock-knock" làm hai lính gác già khụ để lẻn lên núi.
- **Twist nhân quả:** Mọi năm tuổi bị mất đều chảy vào Đồng Hồ Cát Băng nuôi Chưởng ấn Frost trẻ mãi suốt 312 năm. Pip khiến chính Frost bật cười, thế là 312 năm dội ngược về hắn. Mọi người lấy lại tuổi, và hóa ra Bà Oona thật ra mới 12 tuổi.
- **CTA:** "Would YOU trade one year of your life for one really good laugh? Comment your best joke!"

### Phong cách hình ảnh

- **Bảng màu:** xanh băng #BFE3F2, trắng tuyết #F7FBFF, cam lò sưởi #FF8A3D, vàng mù tạt #E9B530, tím đèn lồng #7A5CFF. Nội thất ấm cam, ngoại thất lạnh xanh.
- **Nét mặt: Anime long lanh.** Mắt to có 2 đốm sáng và mi trên dày. Miệng là nét mảnh, má có 3 vạch hồng chéo. Nhân vật già có thêm nếp nhăn khóe mắt và lông mày bạc.
- **Bộ 20 texture mặt (PNG nền trong suốt):** neutral\_sparkle, smile\_bright, talk\_open, talk\_small, giggle\_squint, laugh\_big, hold\_laugh\_puff (má phồng nhịn cười), shocked\_O, panic\_scream, worried\_brow, determined, sneaky\_grin, sad\_teary, blink, old\_neutral, old\_talk, stern\_frown, villain\_smirk, villain\_crack (môi giật), dizzy\_spiral.
- **Hiệu ứng già đi:** phụt hơi tuyết dạng particle trong 4 frame, root squash 0.85 rồi stretch 1.08, sau đó đổi mesh râu và torso\_piv cúi 12°.

### Dàn nhân vật

| Vai | Tên | Trang phục và màu | Tóc / Mũ | Silhouette nhận diện | Giọng |
| --- | --- | --- | --- | --- | --- |
| Chính (nữ, 11 tuổi) | Pip Marlow | Áo parka vàng mù tạt, khăn quàng sọc xanh mint, quần nâu hạt dẻ, đế giày trắng | twin\_buns màu cam cà rốt · bịt tai lông hồng (biến thể headphones) | 2 búi tóc và 2 bịt tai tròn | en-US-AnaNeural |
| Bạn thân (nam) | Bo Tanaka | Áo len xanh cobalt in tuần lộc, quần xám | curly\_afro đen · beanie đỏ rượu vang | Afro cao đội beanie; khi già có ria mép rậm | en-NZ-MitchellNeural, +30Hz lúc nhỏ, +0Hz lúc già |
| Phản diện | Chưởng ấn Grimsby Frost | Áo choàng dài trắng bạc cổ lông cao, găng tím, khăn lavender | distinguished\_slick bạc · none | Cổ áo choàng nhọn hình tam giác, rất cao gầy | en-GB-ThomasNeural |
| Phụ (bà) | Bà Oona | Cardigan hồng đào, váy len xám, gậy gỗ | bob\_ponytail trắng · bucket\_hat len kem | Lưng còng, mũ len tròn | en-IE-EmilyNeural, -10Hz lúc già, +25Hz lúc thành trẻ con |
| Phụ (cô giáo) | Cô Prim | Váy blazer xám than, cổ trắng, cầm thước gỗ | side\_part nâu · beret xám | Thước kẻ, beret nghiêng | en-ZA-LeahNeural |
| Phụ (Hook) | Tobin | Áo khoác phao xanh lá | short\_buzz · backward\_cap xanh lá | Mũ ngược, nhỏ con | Chỉ có tiếng cười khúc khích (SFX) |
| Phụ (lính gác ×2) | Lính Im Lặng | Giáp vai bằng băng, áo xanh navy, giáo gỗ | spiky\_messy xám · none | Giáp vai bè ngang | en-KE-ChilembaNeural |

### Bảng khớp Không gian – Thời gian

| Phần | Giờ (độ cao mặt trời) | Địa điểm | Cuối phần N → cách vào đầu phần N+1 |
| --- | --- | --- | --- |
| 1 | 9:00 sáng (20°, nắng nghiêng lạnh) | Chợ tuyết (ngoại) | Pip kéo Bo chạy ra khỏi khung hình về con hẻm nhà mình → P2 mở bằng cảnh hai đứa chạy vào cửa trước |
| 2 | 9:10 sáng (ánh xanh qua cửa sổ, lò sưởi cam) | Bếp nhà Pip (nội) | Hai đứa đeo cặp đi ra cửa sau, chuông trường vang xa → P3 mở bằng cảnh bước qua cửa lớp |
| 3 | 9:30 sáng (nắng sáng qua cửa sổ lớp) | Lớp học Nghiêm Túc (nội) | Bị phạt ở lại trường, người kể dẫn "After detention…" → thẻ thời gian 3:00 PM |
| 4 | 3:00 chiều (15°, vàng ấm) | Đường núi và cầu băng (ngoại) | Hai đứa chạy qua cầu tới cánh cửa Đài Thiên Văn → P5 mở bằng cảnh đẩy cửa bước vào |
| 5 | 5:30 chiều, hoàng hôn (5°, cam rót qua mái vòm cùng ánh xanh đồng hồ cát) | Đài Thiên Văn Đồng Hồ Cát Băng (nội) | Chạy ra cửa hông xuống bậc đá về phía đèn lễ hội, trời chuyển xanh lam → P6 nối liền, cùng giờ xanh |
| 6 | 6:15 tối (giờ xanh lam rồi tối, đèn lồng) | Hội đèn lồng trên hồ băng (ngoại) | Kết tập |

### Kịch bản 48 shot

| Shot | Góc máy | Hình ảnh và diễn xuất | Âm thanh (1 người nói mỗi lượt) |
| --- | --- | --- | --- |
| 1.1 | CU, ngang mắt | Tobin che miệng, giggle\_squint, PHỤT, thành ông cụ râu dài | SFX tiếng khúc khích, poof, tiếng ho ông già |
| 1.2 | Wide, góc cao | Chợ tuyết, mọi người đứng im quay lại nhìn | Narrator: "He laughed once. Now he's eighty." |
| 1.3 | Establishing, góc thấp | Sạp gỗ phủ tuyết, khói ấm, núi tuyết phía sau | Narrator: "Welcome to Hushwick, where every laugh costs you one year." |
| 1.4 | Insert | Biển gỗ đóng băng: NO JOKES. NO GIGGLES. | SFX gió rít (nghỉ) |
| 1.5 | MS | Pip nấp sau sạp cá, ôm sổ, neutral\_sparkle chuyển sneaky\_grin | Narrator: "And Pip? Pip had a notebook of four hundred jokes." |
| 1.6 | OTS từ Pip sang Bo | Bo cầm ly cacao, Pip nói thì thầm | Pip: "Bo! Why did the snowman call his dog Frost? Because Frost bites!" |
| 1.7 | CU Bo | hold\_laugh\_puff, rung người, rồi bật laugh\_big, PHỤT thành Bo 30 tuổi có ria, áo len bó chật | SFX tiếng khịt mũi nghẹn, rồi "HA!", poof, tiếng đường may rách |
| 1.8 | MS hai người | Pip panic\_scream, nắm tay Bo chạy ra khỏi khung | Bo (giọng trầm): "Pip… why is my voice so DEEP?" |
| 2.1 | Wide ngoại thất | Cửa gỗ nhà Pip (lỗ cửa thật trên tường), hai đứa lao vào | SFX bước chân trên tuyết, cửa kẽo kẹt |
| 2.2 | Wide nội thất | Bếp ấm, lò sưởi lửa, Bà Oona ngồi ghế bập bênh đan len | Narrator: "Granny Oona knew everything about the rule." |
| 2.3 | CU Bà Oona | Ngẩng lên chậm, nhướng một bên mày | Oona: "Oh dear. How many laughs?" |
| 2.4 | MS Bo | Ngồi xuống ghế đẩu (mặt ghế cao 0.45m), ghế kêu cót két | Bo (giọng trầm): "Just ONE!" |
| 2.5 | CU tay Oona | Bà chỉ ra cửa sổ | Oona: "Lost years never come back, sweetie. They go… up there." |
| 2.6 | Insert POV cửa sổ | Đỉnh núi xa có Đài Thiên Văn, Đồng Hồ Cát Băng phát sáng xanh | Narrator: "The Ice Hourglass. Nobody was allowed near it." |
| 2.7 | CU Pip | worried\_brow chuyển determined | Pip: "Then we're going up there." |
| 2.8 | MS ba người | Bà thở dài, chỉ đồng hồ trên tường; hai đứa xách cặp ra cửa sau | SFX thở dài; Oona: "Not before school, you're not!", rồi SFX chuông trường xa |
| 3.1 | Wide | Hai đứa bước qua cửa lớp; học sinh ngồi bàn ghế thẳng tắp, mặt nghiêm | Narrator: "School in Hushwick has one subject: being serious." |
| 3.2 | MS Cô Prim | Đập thước lên bảng ghi LESSON 1: FROWNING | SFX thước đập "bốp" |
| 3.3 | CU Cô Prim | stern\_frown, nheo mắt nhìn Bo | Prim: "Bo Tanaka… since when do you have a mustache?" |
| 3.4 | CU Bo | Mồ hôi, cười gượng | Bo (giọng trầm): "Puberty?" |
| 3.5 | Wide dãy bàn | Cả dãy má phồng nhịn cười; một bạn lỡ khịt mũi, PHỤT, mọc râu quai nón | SFX chuỗi khịt mũi nghẹn, poof |
| 3.6 | Insert | Trang báo kẹp trong sổ Pip: "Chancellor Frost: 300 years in office, never aged a day" | SFX lật giấy (nghỉ) |
| 3.7 | CU Pip | Mắt mở to rồi nheo nghi ngờ | Pip (thì thầm): "He never laughs… but he never gets old either." |
| 3.8 | MS Cô Prim | Chỉ thước vào hai đứa | Prim: "Detention! Both of you!"; sau đó Narrator: "After detention, they slipped out the back gate." |
| 4.1 | Wide, có thẻ 3:00 PM | Hai đứa ra cổng sau trường, đi chéo khung hình lên đường núi | SFX bước chân lạo xạo |
| 4.2 | Tracking góc thấp | Leo bậc thang khắc trong băng | Narrator: "The path was guarded by Frost's Silence Guards." |
| 4.3 | Wide | Hai lính gác đứng hai bên đầu cầu băng | SFX gió, giáo gõ xuống băng |
| 4.4 | OTS Pip | Pip quay sang Bo, sneaky\_grin | Pip: "Bo… they can't laugh either." |
| 4.5 | MS | Pip mở sổ bước tới | Pip: "Knock knock." rồi Lính gác: "…Who's there?" |
| 4.6 | CU Pip | talk\_open, nháy mắt | Pip: "Ice cream. ICE CREAM every time I see you!" |
| 4.7 | Wide | Hai lính gác bật cười, PHỤT ×2, thành hai ông cụ ngồi phịch xuống băng ghế đá | SFX cười, poof ×2, tiếng rên lưng |
| 4.8 | Tracking ngang | Pip và Bo chạy vòng qua lính gác (đặt waypoint né, cách ≥1.1m) tới cửa Đài Thiên Văn | Bo: "That was mean." rồi Pip: "That was SCIENCE." |
| 5.1 | Wide nội thất | Đẩy cửa lớn bước vào; Đồng Hồ Cát Băng cao 3 tầng, bánh răng băng xoay | SFX cửa nặng, tiếng bánh răng vang |
| 5.2 | Insert | Ống thủy tinh chở tinh thể năm tuổi phát sáng, nhãn "Tobin – 70 yrs", "Bo – 19 yrs" | Narrator: "Every laugh in Hushwick ended up here." |
| 5.3 | Góc thấp | Frost đứng trên ban công, uống từ ly nối ống của đồng hồ cát, mặt trẻ căng | Narrator: "Chancellor Frost. Three hundred and twelve years old." |
| 5.4 | CU Frost | villain\_smirk | Frost: "Every giggle in this village keeps ME young. Forever." |
| 5.5 | CU Pip | Từ tức giận chuyển sang suy nghĩ rồi lóe ý | Pip: "So if YOU laughed…" |
| 5.6 | Wide | Frost bước xuống cầu thang xoắn về phía hai đứa | Frost: "I have not laughed in three centuries, child." |
| 5.7 | MS | Bo kéo Pip chạy ra cửa hông | SFX bước chạy vang |
| 5.8 | Tracking qua khung cửa | Ngoài trời hoàng hôn chuyển xanh lam, đèn lễ hội dưới hồ | Frost: "Guards! To the festival!" |
| 6.1 | Wide | Hồ băng đầy đèn lồng, dân làng đứng im; Pip chạy lên sân khấu gỗ | Narrator: "One shot. One joke. In front of the whole village." |
| 6.2 | MS | Frost tới, đám đông dạt ra hai bên | Frost: "One more word and you're arrested." |
| 6.3 | CU Pip | Hít sâu, determined | SFX hít vào; Pip: "Chancellor… what do you call a man who stole three hundred years?" |
| 6.4 | CU Frost | stern\_frown | Frost: "…What?" |
| 6.5 | MS | Pip nói xong; sau lưng Bo trượt chân té ngửa trên băng | Pip: "An OLD-timer!" rồi SFX trượt chân, tiếng "bịch" |
| 6.6 | CU Frost | Môi giật (villain\_crack), khịt mũi, rồi laugh\_big | SFX tiếng cười phản diện bùng ra |
| 6.7 | Wide | Đồng hồ cát trên núi nứt; dòng sáng bay về từng người. Bo trẻ lại, Frost teo thành cụ già tí hon râu dài chấm đất, Bà Oona thành bé gái 12 tuổi | Narrator: "Every year flew home. Even Granny's. She'd been twelve all along." |
| 6.8 | CU Oona bé | smile\_bright, đội lệch mũ len | Oona (giọng trẻ): "Finally! Race you!"; Narrator (CTA): "Would YOU trade one year for one laugh? Comment your best joke!" |

### Giọng và âm thanh

| Vai | Nguồn | Giọng | Cấu hình |
| --- | --- | --- | --- |
| Narrator | Edge TTS (thay thế: ElevenLabs Liam ở tốc độ 1.15x) | en-US-BrianMultilingualNeural | rate +18%, pitch +0Hz |
| Pip | Edge TTS | en-US-AnaNeural | rate +10% |
| Bo | Edge TTS | en-NZ-MitchellNeural | +30Hz lúc nhỏ, +0Hz và rate -5% lúc già |
| Frost | Edge TTS | en-GB-ThomasNeural | rate -5%, pitch -8Hz |
| Bà Oona | Edge TTS | en-IE-EmilyNeural | -10Hz lúc già, +25Hz lúc trẻ |
| Cô Prim | Edge TTS | en-ZA-LeahNeural | rate +5% |
| Lính gác | Edge TTS | en-KE-ChilembaNeural | pitch -5Hz |

**Foley và cảm xúc:** khúc khích, khịt mũi nghẹn (lowpass 480 Hz, highpass 110 Hz), poof hơi tuyết, ho ông già, đường may rách, cửa kẽo kẹt, thước đập, bước chân lạo xạo tuyết, bánh răng băng, rên lưng, trượt ngã "bịch" và cười phản diện. Đám đông chỉ ở mức -16 dB trong 6.7–6.8.
