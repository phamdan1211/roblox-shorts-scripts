# Kênh 2 — Mỗi Bước Một Xu

> Bản thiết kế tập phim cho **Kênh 2**. Dùng kèm file `ROBLOX_BLENDER_PLAYBOOK.md`: chuẩn kỹ thuật, 6 quy tắc cứng, cổng `audit_collisions.py` và contact sheet 8/8 shot đều áp dụng đầy đủ.
> Video 1080×1920, 30fps, 6 phần × 8 shot = 48 shot, mỗi shot 2,2–2,8s, mỗi phần ~20–25s.
> Không đổi luật thế giới, dàn nhân vật, nét vẽ mặt, bối cảnh hay giọng đọc sang của kênh khác, vì 5 kênh đã được thiết kế để không trùng nhau.

**Luật thế giới:** Ở thành phố kính Tollmora, mỗi bước chân trừ 1 xu từ vòng tay của bạn. Hết xu thì đế giày bị hút nam châm dính chặt xuống đất. Người giàu không bao giờ đi bộ, họ ngồi ghế bành vàng có người khiêng.

- **Hook (0–3s):** Một cậu bé bước lên vạch qua đường, vòng tay kêu "BEEP – 0 COINS", CẠCH! Giày dính chặt giữa đường, xe buýt bấm còi inh ỏi.
- **Leo thang:** Dex là cậu bé giao hàng nhưng chỉ còn 12 xu. Lulu chế giày patin để "không phải bước". Nam tước Tolle liền ra luật mới: mỗi vòng bánh xe cũng tính là 1 bước. Dex lùi lại tránh con bồ câu và… được CỘNG 1 xu.
- **Twist nhân quả:** Điều 7 của Bộ Luật Bước Chân năm 1847 ghi rằng bước đi bị "rút lại" sẽ được hoàn xu. Dex dùng loa phát thanh toàn thành phố của chính ngân hàng để hô cả thành phố đi lùi. Kho xu cạn sạch, ghế bành vàng chạy bằng xu cũng tắt máy. Tolle phải tự bước bước đầu tiên trong đời và dính chặt luôn giữa đài phun nước.
- **CTA:** "If every step cost a coin… how would YOU get to school? Comment below!"

### Phong cách hình ảnh

- **Bảng màu:** teal kính #1FB5A8, magenta neon #FF3FA4, vàng xu #FFC531, xám bê tông #5E636E, kem sáng #FFF4DC. Ban ngày phản chiếu kính teal, chạng vạng là neon magenta.
- **Nét mặt: Truyện tranh viền đậm.** Viền đen dày, con ngươi là chấm đen nhỏ, lông mày khối góc cạnh, má có chấm halftone. Cảm xúc mạnh có thêm vạch cảm thán vẽ ngay trên texture.
- **Bộ 18 texture mặt:** neutral\_ink, grin\_ink, talk\_ink, talk\_wide, shout, shocked\_ink, panic\_sweat, counting\_squint (nheo mắt đếm bước), smug, scheme\_side, angry\_vein, cry\_ink, relief, blink\_ink, coin\_eyes (mắt hình xu), dizzy, villain\_gloat, villain\_horror.
- **Hiệu ứng xu:** mỗi bước có 1 đồng xu vàng bật khỏi vòng tay theo cung parabol 8 frame. Hoàn xu thì bay ngược lại. Giày dính đất có vòng sóng nam châm màu magenta.

### Dàn nhân vật

| Vai | Tên | Trang phục và màu | Tóc / Mũ | Silhouette nhận diện | Giọng |
| --- | --- | --- | --- | --- | --- |
| Chính (nam, 12 tuổi) | Dex Okafor | Áo khoác giao hàng cam neon có băng phản quang, túi hộp đeo chéo teal, quần cargo đen | spiky\_messy xanh đen · headphones xanh lá cỡ to | Headphones to và túi hộp vuông | en-US-EricNeural +20Hz |
| Bạn đồng hành (nữ) | Lulu Park | Yếm denim lấm dầu, áo phông vàng, găng hàn | side\_part tím · kính hàn khung đen đẩy lên trán | Kính hàn trên trán, cờ lê to cầm tay | en-GB-LibbyNeural |
| Phản diện | Nam tước Penwick Tolle | Áo đuôi tôm satin xanh rêu, bụng tròn, ghế bành vàng có 2 người hầu khiêng | short\_buzz bạc · vương miện ghép từ xu (đồ tự thiết kế) | Ngồi trên ghế bành cao, vương miện xu lấp lánh | en-GB-RyanNeural |
| Phụ (thanh tra) | Thanh tra Klunk | Đồng phục xám chì, máy quét bước chân phát đèn đỏ | curly\_afro · bucket\_hat xám | Mũ tròn, máy quét giơ cao | en-IN-PrabhatNeural |
| Phụ (bán hàng rong) | Bà Ng | Tạp dề kẻ ca-rô hồng, xe xúc xích | bob\_ponytail · beanie hồng | Xe đẩy có ô sọc | en-US-MichelleNeural |
| Phụ (Hook) | Mo | Áo hoodie xanh lơ | swept\_anime xanh lơ · none | Mái vuốt chéo | Chỉ có SFX la hét |
| Phụ (người hầu ×2) | Jeeves và Biggs | Áo gile đen, găng trắng | distinguished\_slick · none | Đứng thẳng như cột | Không thoại |

### Bảng khớp Không gian – Thời gian

| Phần | Giờ (độ cao mặt trời) | Địa điểm | Cuối phần N → cách vào đầu phần N+1 |
| --- | --- | --- | --- |
| 1 | 8:00 sáng (25°, phản chiếu kính teal) | Đại lộ Kính (ngoại) | Dex lách vào cửa hẻm bên cạnh → P2 mở bằng cảnh cậu bước qua cửa xưởng |
| 2 | 8:20 sáng (nắng xiên qua cửa cuốn hé mở) | Xưởng chế tạo của Lulu (nội) | Dex trượt patin ra cửa cuốn xuống dốc → P3 mở bằng cảnh cậu trượt lên dốc ga |
| 3 | 12:00 trưa (60°, bóng ngắn gắt) | Ga tàu trên cao (ngoại) | Hai đứa lên tàu, cửa đóng → P4 mở bằng cảnh bước xuống trạm Thư viện, có thẻ "3:00 PM" |
| 4 | 3:00 chiều (35°, nắng vàng qua cửa sổ vòm cao) | Thư viện Luật (nội) | Chạy qua đường sang ngân hàng đối diện → P5 mở bằng cảnh xoay qua cửa xoay |
| 5 | 5:45 chiều, hoàng hôn (8°, cam qua mái kính) | Sảnh Ngân Hàng Bước Chân (nội) | Dex đi lùi qua cửa xoay ra quảng trường → P6 nối liền, cùng ánh chạng vạng |
| 6 | 6:10 tối (chạng vạng, neon bật) | Quảng trường đài phun nước (ngoại) | Kết tập |

### Kịch bản 48 shot

| Shot | Góc máy | Hình ảnh và diễn xuất | Âm thanh (1 người nói mỗi lượt) |
| --- | --- | --- | --- |
| 1.1 | CU chân, góc thấp | Mo bước lên vạch qua đường, xu bật khỏi vòng tay, giày CẠCH dính chặt | SFX beep, "0 COINS", cạch nam châm, còi xe buýt |
| 1.2 | MS Mo | panic\_sweat, kéo chân mãi không lên | SFX Mo la "Nooo!" |
| 1.3 | Establishing, góc cao | Đại lộ Kính, người giàu ngồi ghế bành được khiêng đi chéo khung hình | Narrator: "In Tollmora, every single step costs a coin." |
| 1.4 | Insert | Vòng tay Dex hiển thị "12 COINS" | Narrator: "Dex is a delivery boy. With twelve coins." |
| 1.5 | MS Dex | Ôm hộp hàng, counting\_squint, nhón từng bước | SFX "ting" mỗi bước, xu rơi |
| 1.6 | OTS từ Klunk sang Dex | Klunk giơ máy quét đèn đỏ | Klunk: "Eleven coins left, courier. Walk wisely." |
| 1.7 | CU Dex | Liếc sang cửa hẻm, scheme\_side | Dex: "Then I won't walk at all." |
| 1.8 | Wide | Dex lách vào cửa hẻm có biển LULU'S WORKS | SFX cửa sắt kẽo kẹt |
| 2.1 | Wide nội thất | Xưởng ngổn ngang bánh răng, tia lửa hàn; Lulu đẩy kính hàn lên | SFX tiếng hàn xèo xèo |
| 2.2 | CU Lulu | grin\_ink | Lulu: "Steps cost coins. Wheels don't." |
| 2.3 | Insert | Đôi giày patin tự chế có đèn LED teal | SFX "cạch" khóa giày |
| 2.4 | MS Dex | Ngồi lên thùng gỗ (mặt thùng 0.45m) để xỏ giày | SFX dây kéo khóa |
| 2.5 | Tracking thấp | Dex đứng dậy, loạng choạng, trượt một vòng quanh bàn (waypoint né bàn) | Dex: "Whoa– whoa– WHOA!" |
| 2.6 | CU vòng tay | Vẫn "11 COINS" | Narrator: "Zero steps. Zero coins lost." |
| 2.7 | MS hai người | Đập tay ăn mừng | SFX đập tay, Lulu cười khúc khích |
| 2.8 | Wide | Dex trượt ra cửa cuốn, lao xuống dốc | Lulu: "Wait for me!" rồi SFX bánh xe lăn |
| 3.1 | Wide góc thấp | Dex trượt lên dốc ga, nắng trưa gắt | SFX bánh xe, tàu chạy ngang |
| 3.2 | Insert màn hình lớn | Mặt Tolle hiện trên màn hình ga, villain\_gloat | Tolle: "New law! Every wheel spin is a step!" |
| 3.3 | CU Dex | shocked\_ink | SFX mười tiếng "ting" dồn dập, xu bay khỏi vòng tay |
| 3.4 | CU vòng tay | "3 COINS" nhấp nháy đỏ | Narrator: "Three coins. Three steps left. Ever." |
| 3.5 | MS | Klunk tháo bánh xe khỏi giày Dex | Klunk: "Confiscated." |
| 3.6 | MS | Bồ câu lao tới, Dex giật mình lùi 1 bước, xu bay NGƯỢC vào vòng tay | SFX bồ câu vỗ cánh, "ting" phát ngược |
| 3.7 | CU Dex | Từ ngơ ngác sang coin\_eyes | Dex: "Did I just… EARN a coin?" |
| 3.8 | Wide | Lulu kéo Dex lên tàu, cửa đóng | Lulu: "Law library. Now!" |
| 4.1 | Wide, thẻ 3:00 PM | Hai đứa bước xuống trạm rồi đẩy cửa thư viện (lỗ cửa thật) | SFX cửa gỗ nặng, tiếng vang |
| 4.2 | Wide nội thất | Kệ sách cao 6m, nắng vàng xiên qua cửa sổ vòm | Narrator: "The oldest law in Tollmora was four hundred pages long." |
| 4.3 | Insert | Lulu lật sách, ngón tay dừng ở dòng chữ CLAUSE 7 | SFX lật giấy nhanh |
| 4.4 | CU Lulu | Đọc, mắt mở to | Lulu: "Any step undone… shall be refunded!" |
| 4.5 | Tracking ngang | Dex moonwalk giữa hai dãy kệ, xu bay vào liên tục | SFX chuỗi "ting" phát ngược |
| 4.6 | CU vòng tay | Số chạy 3, 4, 5… 9 | Dex: "Nine! TEN!" |
| 4.7 | MS hai người | Lulu chỉ qua cửa sổ sang ngân hàng đối diện có ăng-ten loa | Lulu: "Everyone needs to know. The bank has a city-wide speaker." |
| 4.8 | Wide | Hai đứa chạy ra cửa, băng qua đường | Narrator: "Straight into the Baron's own bank." |
| 5.1 | Wide nội thất | Qua cửa xoay vào sảnh đá cẩm thạch, hoàng hôn cam rót qua mái kính | SFX cửa xoay, tiếng bước vang |
| 5.2 | Insert | Sau vách kính là núi xu cao 3 tầng | SFX xu leng keng nhẹ |
| 5.3 | Góc thấp | Tolle trên ghế bành vàng được khiêng qua | Tolle: "Couriers? In MY bank? That's forty steps!" |
| 5.4 | CU Dex | determined, nhìn bục micro | SFX nuốt nước bọt |
| 5.5 | MS | Dex đi lùi lên bậc bục micro (xu bay vào mỗi bước), Lulu chặn người hầu | SFX "ting" ngược |
| 5.6 | CU Dex ở micro | shout | Dex: "Tollmora! WALK BACKWARDS!" |
| 5.7 | CU Tolle | villain\_horror | Tolle: "NO! Clause seven was a SECRET!" |
| 5.8 | Tracking | Dex moonwalk qua cửa xoay ra ngoài | SFX nhạc beat nhỏ bắt đầu (-16 dB) |
| 6.1 | Wide | Quảng trường neon, hàng trăm người cùng moonwalk | Narrator: "The whole city walked backwards." |
| 6.2 | Insert | Xu tuôn qua cửa sổ ngân hàng như thác vàng | SFX thác xu leng keng |
| 6.3 | MS Bà Ng | Đi lùi cùng xe xúc xích, coin\_eyes | Bà Ng: "I'm RICH! Free hot dogs!" |
| 6.4 | CU ghế bành | Đèn ghế nhấp nháy rồi tắt, ghế rơi xuống đất | SFX máy tắt "phụt" |
| 6.5 | MS | Hai người hầu đặt ghế xuống, tháo găng bỏ đi | Narrator: "Even his butlers had coins now." |
| 6.6 | CU chân Tolle | Bước bước đầu tiên trong đời, CẠCH dính chặt ngay mép đài phun nước | Tolle: "Insufficient… FUNDS?!" |
| 6.7 | Wide | Nước phun tạt vào Tolle, Dex và Lulu moonwalk qua phía trước | SFX nước bắn, đám đông cười ở -16 dB |
| 6.8 | CU Dex | grin\_ink, nháy mắt với camera | Narrator (CTA): "If every step cost a coin… how would YOU get to school? Comment below!" |

### Giọng và âm thanh

| Vai | Nguồn | Giọng | Cấu hình |
| --- | --- | --- | --- |
| Narrator | Edge TTS (thay thế: OpenAI ash ở tốc độ 1.15x) | en-AU-WilliamMultilingualNeural | rate +18%, pitch +0Hz |
| Dex | Edge TTS | en-US-EricNeural | pitch +20Hz, rate +12% |
| Lulu | Edge TTS | en-GB-LibbyNeural | rate +10% |
| Nam tước Tolle | Edge TTS | en-GB-RyanNeural | pitch -6Hz |
| Thanh tra Klunk | Edge TTS | en-IN-PrabhatNeural | rate -5% |
| Bà Ng | Edge TTS | en-US-MichelleNeural | rate +8% |

**Foley và cảm xúc:** "ting" xu (phát ngược khi hoàn xu), cạch nam châm, còi xe buýt, cửa sắt, tiếng hàn, bánh xe lăn, bồ câu vỗ cánh, lật sách, cửa xoay, thác xu, máy ghế tắt, nước bắn, Lulu cười khúc khích, Dex la ngã. Beat moonwalk và đám đông giữ ở -16 dB.
