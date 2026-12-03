# Kênh 5 — Hắt Xì Là Luật

> Bản thiết kế tập phim cho **Kênh 5**. Dùng kèm file `ROBLOX_BLENDER_PLAYBOOK.md`: chuẩn kỹ thuật, 6 quy tắc cứng, cổng `audit_collisions.py` và contact sheet 8/8 shot đều áp dụng đầy đủ.
> Video 1080×1920, 30fps, 6 phần × 8 shot = 48 shot, mỗi shot 2,2–2,8s, mỗi phần ~20–25s.
> Không đổi luật thế giới, dàn nhân vật, nét vẽ mặt, bối cảnh hay giọng đọc sang của kênh khác, vì 5 kênh đã được thiết kế để không trùng nhau.

**Luật thế giới:** Ở thị trấn miền Tây Sneezewater Gulch, người ta không đấu súng mà đấu hắt xì. Cú hắt xì có sức gió thật, thổi bay người, mũ và cửa. Ai hắt xì mạnh nhất làm Cảnh sát trưởng.

- **Hook (0–3s):** Hai cao bồi đối mặt giữa phố. Một người "AH-CHOO!", người kia bay ngược xuyên qua cửa lùa saloon.
- **Leo thang:** Phó cảnh sát Daisy bị dị ứng phấn hoa, toàn hắt xì sai lúc. Cô lỡ thổi bay mũ của Cảnh sát trưởng Cayenne nên bị tước huy hiệu. Trong saloon, một cú hắt xì của cô làm cây đàn piano trượt văng. Cô và Pebble bị nhốt vào nhà giam, rồi Daisy hắt xì thủng cả tường sau để trốn ra.
- **Twist nhân quả:** Cayenne chưa từng hắt xì thật. Trước mỗi trận, hắn hít tiêu "Dragon's Nostril" mà hắn độc quyền giữ trong kho ở hẻm núi. Lúc đấu hoàng hôn, Daisy không nhắm vào Cayenne mà hắt xì vào thùng tiêu do chính hắn tích trữ. Đám mây tiêu trùm lên hắn, hắn hắt xì liên hồi và tự phóng mình như tên lửa ra khỏi thị trấn, cắm vào bụi xương rồng.
- **CTA:** "Who has the LOUDEST sneeze in your family? Tag them in the comments!"

### Phong cách hình ảnh

- **Bảng màu:** đất nung #C8642E, vàng cát #E8C27A, xanh xương rồng #4F8A4B, hồng tím hoàng hôn #E07A9B và #6B4C9A, gỗ cũ #7A5233. Bụi cát lơ lửng qua tia nắng (volumetric nhẹ).
- **Nét mặt: Rubber-hose 1930s.** Mắt hình bánh (bầu dục đen khuyết một góc), miệng cười rộng có lưỡi, viền đen dày bo tròn, mũi đỏ khi sụt sịt. Mỗi cú hắt xì phải chạy đủ 3 nấc mặt: ah1, ah2, choo.
- **Bộ 18 texture mặt:** rh\_neutral, rh\_grin, rh\_talk, rh\_talk\_wide, rh\_ah1 (lỗ mũi phập phồng), rh\_ah2 (ngửa đầu nheo mắt), rh\_choo (nhắm tịt, miệng nổ), rh\_sniffle, rh\_shocked, rh\_panic, rh\_sad\_droop, rh\_determined, rh\_blink, rh\_villain\_grin, rh\_villain\_sniff, rh\_villain\_dizzy, rh\_dizzy\_stars, rh\_cheer.
- **Hiệu ứng hắt xì:** anticipation 6 frame (torso\_piv ngửa ra sau 18°), xả trong 2 frame (gập tới trước 25°), sóng gió hình nón có hạt bụi và lá. Người hoặc vật trúng gió bay theo quỹ đạo Z nâng vượt hẳn đồ vật trên đường.

### Dàn nhân vật

| Vai | Tên | Trang phục và màu | Tóc / Mũ | Silhouette nhận diện | Giọng |
| --- | --- | --- | --- | --- | --- |
| Chính (nữ, 14 tuổi) | Phó cảnh sát Daisy Fennel | Sơ mi ca-rô xanh lá mạ, gilê da bò nâu sáng, khăn bandana vàng, quần jean, mũi hồng đỏ | bob\_ponytail đỏ dâu · mũ cao bồi màu kem vành cuộn hai bên (đồ tự thiết kế) | Mũ cao bồi kèm đuôi ngựa vểnh, bandana | en-US-AvaMultilingualNeural |
| Phản diện | Cảnh sát trưởng Cornelius Cayenne | Áo khoác duster dài màu mù tạt, cà vạt bolo hình quả ớt, túi da đeo hông đựng tiêu | distinguished\_slick đen · mũ quả dưa đen (đồ tự thiết kế) | Ria mép ghi-đông rộng gấp đôi mặt, vạt áo duster bay | en-US-RogerNeural |
| Phụ (cố vấn) | Ông Hank, cảnh sát trưởng về hưu | Cardigan nâu, ngôi sao cảnh sát cũ gỉ, gậy gỗ | curly\_afro bạc · bucket\_hat rơm | Lưng hơi còng, mũ rơm tròn | en-NG-AbeoNeural |
| Phụ (chủ saloon) | Cô Rosa | Váy tím mận, tạp dề trắng, khăn lau trên vai | twin\_buns đen · cài hoa hướng dương | Hai búi và bông hoa vàng | en-PH-RosaNeural |
| Phụ (cậu bé) | Pebble | Quần yếm, áo phông trắng, cây chổi | short\_buzz · backward\_cap xanh lam | Nhỏ con, cây chổi cao hơn người | en-GB-MaisieNeural +10Hz |
| Phụ (Hook ×2) | Dusty và Slim | Áo sơ mi be và xám tro, bao da | Dusty: side\_part · bandana đỏ đất che mũi · Slim: swept\_anime · none | Một người dáng thấp, một người cao lêu nghêu | Chỉ có SFX hắt xì và la hét |

### Bảng khớp Không gian – Thời gian

| Phần | Giờ (độ cao mặt trời) | Địa điểm | Cuối phần N → cách vào đầu phần N+1 |
| --- | --- | --- | --- |
| 1 | 10:00 sáng (35°, nắng vàng bụi) | Phố chính miền Tây (ngoại) | Daisy mất huy hiệu, đi qua cửa lùa saloon → P2 mở bằng cảnh cửa lùa đung đưa nhìn từ bên trong |
| 2 | 10:15 sáng (tia nắng xuyên qua khe ván, bụi lơ lửng) | Bên trong saloon (nội) | Đi ra cửa sau, băng qua hẻm → P3 mở bằng cảnh đẩy cửa văn phòng cảnh sát, có thẻ "NOON" |
| 3 | 12:00 trưa (70°, nắng gắt chiếu qua rèm sáo) | Văn phòng cảnh sát và nhà giam (nội) | Trốn qua lỗ thủng thật trên tường sau ra sa mạc → P4 mở bằng cảnh chui ra lỗ tường nhìn từ phía sa mạc, có thẻ "3:00 PM" |
| 4 | 3:00 chiều (40°, nắng nghiêng nóng) | Đồi xương rồng và đường ray (ngoại) | Đi theo đường ray vào hẻm núi tới cửa kho → P5 mở bằng cảnh đẩy cửa kho |
| 5 | 5:15 chiều (10°, nắng đỏ vàng xuyên khe ván kho) | Kho tiêu trong hẻm núi (nội) | Đẩy xe goòng chở thùng tiêu ra khỏi hẻm, mặt trời sát chân trời → P6 mở bằng cảnh xe goòng lăn vào đầu phố |
| 6 | 6:00 tối, lúc mặt trời lặn (2°, trời hồng tím, bóng đổ rất dài) | Phố chính lúc mặt trời lặn (ngoại) | Kết tập |

### Kịch bản 48 shot

| Shot | Góc máy | Hình ảnh và diễn xuất | Âm thanh (1 người nói mỗi lượt) |
| --- | --- | --- | --- |
| 1.1 | Wide đối xứng | Dusty và Slim đối mặt giữa phố, cỏ lăn bay qua | SFX gió hú, tiếng chuông leng keng |
| 1.2 | CU Dusty | rh\_ah1, rh\_ah2, rh\_choo | SFX "ah… ah… AH-CHOO!" |
| 1.3 | Wide | Slim bay ngược xuyên cửa lùa saloon, cửa đung đưa | SFX vù gió, cửa đập, tiếng la "Waaah!" |
| 1.4 | Establishing góc thấp | Phố chính với saloon, văn phòng cảnh sát và tháp nước | Narrator: "In Sneezewater Gulch, the biggest sneeze makes the law." |
| 1.5 | Low-angle | Cayenne bước ra, vuốt ria, rh\_villain\_grin | Narrator: "And Sheriff Cayenne has never lost a sneeze-off." |
| 1.6 | MS Daisy | Đứng cạnh Cayenne, rh\_sniffle, mũi giật giật vì phấn hoa | Daisy: "Sheriff, I think I'm gonna…" |
| 1.7 | Wide | Daisy rh\_choo, mũ quả dưa của Cayenne bay vèo lên nóc nhà | SFX hắt xì tự nhiên lớn kèm vù gió |
| 1.8 | CU Cayenne | Giật huy hiệu khỏi ngực Daisy, chỉ về phía saloon | Cayenne: "You're FIRED, Fennel!" |
| 2.1 | MS nội thất | Cửa lùa đung đưa, Daisy bước vào cúi đầu | SFX cửa lùa kẽo kẹt, tiếng đàn piano honky-tonk ở -16 dB |
| 2.2 | Wide | Saloon, quầy bar gỗ, đàn piano, cô Rosa lau ly | Narrator: "No badge. No job. Just a runny nose." |
| 2.3 | MS Daisy | Ngồi lên ghế quầy bar (mặt ghế 0.75m, tay đặt trên mặt quầy), rh\_sad\_droop | SFX thở dài |
| 2.4 | CU Ông Hank | Ngồi ghế bên cạnh, ghé tai thì thầm | Hank: "Cayenne never sneezes for real, kid." |
| 2.5 | Insert | Hank chỉ tấm áp phích "DRAGON'S NOSTRIL — hottest pepper alive" | Hank: "He sniffs that stuff before every duel." |
| 2.6 | CU Daisy | Bụi trên quầy bay vào mũi, rh\_ah1 rồi rh\_ah2 | SFX "ah… ahh…" |
| 2.7 | Wide | rh\_choo, đàn piano trượt văng ra giữa sàn, Rosa thụp xuống | SFX hắt xì, piano trượt rít, phím đàn loạn |
| 2.8 | MS Rosa | Ló đầu lên, chỉ ra cửa sau | Rosa: "Proof's in his office, honey. Now SCOOT." |
| 3.1 | Wide, thẻ NOON | Daisy và Pebble đẩy cửa văn phòng, nắng trưa xuyên rèm sáo | SFX cửa gỗ, ruồi vo ve |
| 3.2 | Insert | Bản đồ trên bàn: "PEPPER WAREHOUSE — Rattlesnake Canyon" | Pebble: "Rattlesnake Canyon!" |
| 3.3 | CU Daisy | rh\_shocked chuyển rh\_determined | Narrator: "Every pepper in town… locked in one place." |
| 3.4 | Low-angle | Cayenne đứng chặn ở cửa | Cayenne: "Snooping, Fennel?" |
| 3.5 | Wide | Cayenne đẩy Daisy và Pebble vào xà lim, khóa cửa | SFX chìa khóa lạch cạch, cửa sắt đóng sầm |
| 3.6 | CU Cayenne | rh\_villain\_grin, đội lại mũ | Cayenne: "Duel at sundown. Anyone who wants my badge." |
| 3.7 | CU Daisy | Ngửi bông hoa dại trong ly trên bậu cửa sổ xà lim, rh\_ah2 | SFX "ah… ahhh…" |
| 3.8 | Wide | rh\_choo, tường sau thủng một lỗ lớn (lỗ thật trên mesh), hai đứa lao ra | SFX hắt xì, ván gỗ vỡ tung |
| 4.1 | Wide ngoại cảnh, thẻ 3:00 PM | Từ phía sa mạc nhìn lại lỗ tường, hai đứa chui ra rồi chạy chéo khung hình | SFX bước chạy trên cát |
| 4.2 | Tracking thấp | Đi dọc đường ray, xương rồng nở hoa hai bên | Narrator: "Rattlesnake Canyon. Five miles of cactus… and pollen." |
| 4.3 | CU Daisy | rh\_sniffle, bịt mũi, mắt rơm rớm | Daisy (nghẹt mũi): "Don't. Look. At. The flowers." |
| 4.4 | MS Pebble | Chỉ về phía chuyến tàu chở hàng chạy qua xa | Pebble: "That's the pepper train!" |
| 4.5 | Wide | Đoàn tàu chạy ngang khung hình, khói trắng | SFX còi tàu, bánh sắt |
| 4.6 | Low-angle | Cổng hẻm núi đá đỏ, đường ray rẽ vào | SFX gió rít khe đá |
| 4.7 | OTS từ Daisy sang Pebble | Hai đứa nhìn nhau gật đầu | Daisy: "Stay behind me. And bring tissues." |
| 4.8 | Wide | Đi vào hẻm núi tới cửa kho gỗ lớn | Narrator: "The biggest secret in the West." |
| 5.1 | Wide nội thất | Đẩy cửa kho, nắng đỏ vàng xuyên khe ván, núi bao tiêu | SFX cửa kho kẽo kẹt, tiếng vọng |
| 5.2 | Insert | Thùng gỗ đóng dấu DRAGON'S NOSTRIL, khói đỏ rỉ ra | SFX xèo nhẹ |
| 5.3 | CU Daisy | Lùi lại, rh\_panic | Daisy: "One sniff and I'd sneeze this canyon flat." |
| 5.4 | CU Pebble | Ngây thơ | Pebble: "So… what if HE sniffs it?" |
| 5.5 | CU Daisy | Từ rh\_shocked sang rh\_grin láu lỉnh | Daisy: "Pebble, you're a genius." |
| 5.6 | MS | Hai đứa đẩy thùng tiêu lên xe goòng trên đường ray | SFX gỗ kéo lê, hai đứa rên vì nặng |
| 5.7 | Tracking | Xe goòng lăn ra khỏi hẻm, hai đứa ngồi trên xe | SFX bánh sắt lăn nhanh |
| 5.8 | Wide | Mặt trời chạm đường chân trời, thị trấn hiện ra phía trước | Narrator: "Sundown. Duel time." |
| 6.1 | Wide | Xe goòng lăn vào đầu phố, dừng cách Cayenne 6m, dân thị trấn đứng hai bên | SFX phanh sắt rít |
| 6.2 | MS Cayenne | Lấy túi tiêu hít một hơi, rh\_villain\_sniff | Cayenne: "Ready to lose, little deputy?" |
| 6.3 | CU Daisy | rh\_determined, mở nắp thùng tiêu | Daisy: "Not aiming at you, Sheriff." |
| 6.4 | Wide | Daisy rh\_choo vào thùng, đám mây tiêu đỏ cuộn trùm lên Cayenne | SFX hắt xì, mây "phụt" |
| 6.5 | CU Cayenne | rh\_ah1, rh\_ah2, mắt trợn | SFX "ah… AHH… AAAHH…" |
| 6.6 | Wide tracking | Cayenne hắt xì liên hồi, mỗi cú lại phóng hắn lùi xa hơn khỏi phố, quỹ đạo Z vượt qua hàng rào | SFX chuỗi hắt xì, vù gió, tiếng la xa dần |
| 6.7 | Wide | Hắn cắm vào bụi xương rồng ngoài cổng, huy hiệu bay về rơi vào tay Daisy | SFX "phập", tiếng rên đau, "keng"; dân thị trấn reo ở -16 dB |
| 6.8 | CU Daisy | Gài huy hiệu, rh\_cheer, rồi mũi lại giật giật | Hank: "Biggest sneeze wins."; Narrator (CTA): "Who has the LOUDEST sneeze in your family? Tag them!" |

### Giọng và âm thanh

| Vai | Nguồn | Giọng | Cấu hình |
| --- | --- | --- | --- |
| Narrator | Edge TTS (thay thế: Kokoro am\_michael ở tốc độ 1.15x) | en-US-GuyNeural | rate +16%, pitch +0Hz |
| Daisy | Edge TTS | en-US-AvaMultilingualNeural | rate +10%, pitch +0Hz (bắt buộc vì là Multilingual); thoại nghẹt mũi lọc lowpass 2.5 kHz |
| Cayenne | Edge TTS | en-US-RogerNeural | pitch -10Hz, rate -5% |
| Ông Hank | Edge TTS | en-NG-AbeoNeural | pitch -6Hz, rate -8% |
| Cô Rosa | Edge TTS | en-PH-RosaNeural | rate +5% |
| Pebble | Edge TTS | en-GB-MaisieNeural | pitch +10Hz |

**Foley và cảm xúc:** dùng hắt xì người thật làm lớp gốc, chồng thêm lớp vù gió hoặc nổ trầm, và phải phân biệt được 3 nấc ah, ah, CHOO. Ngoài ra có sụt sịt, nghẹt mũi, thở dài, la khi bay, rên đau xương rồng, cửa lùa kẽo kẹt, piano trượt, chìa khóa và cửa sắt, ván gỗ vỡ, bước chạy trên cát, còi tàu, bánh xe goòng, cỏ lăn, chuông leng keng. Piano nền và đám đông ở -16 dB.
