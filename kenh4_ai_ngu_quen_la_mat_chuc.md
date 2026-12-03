# Kênh 4 — Ai Ngủ Quên Là Mất Chức

> Bản thiết kế tập phim cho **Kênh 4**. Dùng kèm file `ROBLOX_BLENDER_PLAYBOOK.md`: chuẩn kỹ thuật, 6 quy tắc cứng, cổng `audit_collisions.py` và contact sheet 8/8 shot đều áp dụng đầy đủ.
> Video 1080×1920, 30fps, 6 phần × 8 shot = 48 shot, mỗi shot 2,2–2,8s, mỗi phần ~20–25s.
> Không đổi luật thế giới, dàn nhân vật, nét vẽ mặt, bối cảnh hay giọng đọc sang của kênh khác, vì 5 kênh đã được thiết kế để không trùng nhau.

**Luật thế giới:** Trên trạm vũ trụ Lullaby-7, ai ngủ ít nhất trong 24 giờ qua sẽ làm Chỉ huy. Ai lỡ ngáy một tiếng, huy hiệu trên ngực lập tức bay mất và bị thay bằng một chức vụ nhục nhã. Luật có một điều khoản khẩn cấp ít ai đọc: nếu Chỉ huy ngủ gục khi có nguy hiểm, quyền chỉ huy chuyển cho người ĐƯỢC NGỦ NHIỀU NHẤT.

- **Hook (0–3s):** Sĩ quan trực ca gật gù, ngáy "KHÒOO". Huy hiệu COMMANDER bật khỏi ngực, huy hiệu TOILET OFFICER đập vào thay.
- **Leo thang:** Chỉ huy Vex đã thức 41 ngày liền, mắt đỏ giật giật, ra toàn lệnh điên rồ. Nova ngủ 14 tiếng mỗi ngày nên bị gọi là đồ lười, giữ chức Gấp Tất. Máy tính HUSH cảnh báo bão thiên thạch nhưng Vex không chịu nghe, còn phạt Nova ra ngoài vỏ trạm sửa ăng-ten. Từ ngoài đó, Nova tận mắt thấy đám thiên thạch đang lao tới.
- **Twist nhân quả:** Chính việc thức trắng 41 ngày khiến Vex gục ngủ ngay giữa lúc né thiên thạch. Điều khoản khẩn cấp do hắn tự ký trao quyền cho người ngủ nhiều nhất: Nova. Phản xạ tỉnh táo sau 14 tiếng ngủ giúp cô lái trạm thoát nạn. Vex tỉnh dậy với huy hiệu Gấp Tất.
- **CTA:** "Would you rather sleep 14 hours… or be the boss? Comment below!"

### Phong cách hình ảnh

- **Bảng màu:** tím than #2A1E5C, cyan #29E6FF, cam cảnh báo #FF7A1A, trắng sữa #F4F1EA, hồng đèn trồng cây #FF5FD2. Nội thất trạm trắng sữa với đèn viền cyan. Báo động chuyển cam đỏ. Ngoài vỏ trạm là nắng sao gắt trên nền đen và Trái Đất xanh.
- **Nét mặt: Pixel LED.** Mặt vẽ dạng pixel 24×24 phóng to sắc nét (lọc Closest), phát sáng nhẹ (emission 0.3) như màn hình. Ký hiệu Zzz, mồ hôi, mắt đỏ đều là khối pixel.
- **Bộ 18 texture mặt:** px\_neutral, px\_smile, px\_talk, px\_talk\_wide, px\_yawn, px\_sleepy\_half, px\_snore\_zzz, px\_blink, px\_shock, px\_panic, px\_determined, px\_smirk, px\_cry, px\_dizzy, px\_twitch\_eye (mắt giật), px\_redeye\_rage, px\_focus\_cool (lái tàu), px\_stretch\_happy (vươn vai). Riêng HUSH có 4 mặt: hush\_idle, hush\_talk, hush\_alert, hush\_wink.
- **Hiệu ứng:** huy hiệu bay theo cung 6 frame có overshoot rồi đập vào ngực. Bóng Zzz pixel nổi lên mỗi tiếng ngáy. Đèn trạm đổi màu theo chế độ: Ngày (trắng), Báo động (cam nhấp nháy 2 Hz).

### Dàn nhân vật

| Vai | Tên | Trang phục và màu | Tóc / Mũ | Silhouette nhận diện | Giọng |
| --- | --- | --- | --- | --- | --- |
| Chính (nữ, 12 tuổi) | Nova Reyes | Đồ phi hành gia lavender rộng thùng thình, gối chữ U luôn đeo quanh cổ, đế giày trắng | swept\_anime bạc tím · bịt mắt ngủ xanh trời đẩy lên trán (đồ tự thiết kế) | Gối cổ chữ U và bịt mắt trên trán | en-AU-NatashaNeural +12Hz |
| Phản diện | Chỉ huy Vex | Đồng phục navy cổ đứng, 3 huân chương, quầng mắt thâm, tay ôm tháp 4 cốc cà phê | spiky\_messy nâu dựng đứng · none | Tóc dựng vì thiếu ngủ, tháp cốc cà phê | en-US-ChristopherNeural |
| Bạn đồng hành (nam) | Kip Adeyemi | Áo liền quần kỹ sư cam, thắt lưng dụng cụ, găng xám | curly\_afro · headphones có mic | Afro và tai nghe mic, cờ lê bên hông | en-SG-WayneNeural +20Hz |
| AI trạm | HUSH | Quả cầu hologram cyan đường kính 0.5m, mặt pixel | (không có) | Cầu sáng lơ lửng ngang vai | en-GB-SoniaNeural |
| Phụ (bếp trưởng) | Bếp trưởng Oko | Tạp dề trắng, áo xanh mint, muôi to | twin\_buns đen · beret trắng | Hai búi và beret trắng | en-NG-EzinneNeural |
| Phụ (Hook) | Sĩ quan Dobbs | Đồng phục xanh nhạt | short\_buzz · backward\_cap navy | Mũ ngược, người to | Chỉ có SFX ngáy |

### Bảng khớp Không gian – Thời gian

Trạm dùng giờ trạm. "Độ cao mặt trời" là góc nắng sao chiếu qua ô cửa và lúc đi ra ngoài vỏ trạm.

| Phần | Giờ trạm (nguồn sáng) | Địa điểm | Cuối phần N → cách vào đầu phần N+1 |
| --- | --- | --- | --- |
| 1 | 06:00 chế độ Sáng (đèn trắng lạnh dần sáng lên, bình minh Trái Đất qua ô cửa) | Khoang ngủ tập thể (nội) | Vex lùa mọi người ra hành lang → P2 mở bằng cảnh bước qua cửa trượt vào căng tin |
| 2 | 06:20 chế độ Sáng (Trái Đất xanh rực sau ô kính lớn) | Căng tin cửa sổ Trái Đất (nội) | Nova và Kip đi vào khoang khóa khí, cửa đóng → P3 mở bằng cảnh cửa ngoài mở ra không gian, có thẻ "09:00" |
| 3 | 09:00 ngoài vỏ trạm (nắng sao gắt 30°, bóng đen sắc) | Đi bộ ngoài vỏ trạm, EVA (ngoại) | Chui qua cửa sập phía vườn → P4 mở bằng cảnh nắp sập mở từ bên trong vườn |
| 4 | 09:20 chế độ Sáng (đèn trồng cây hồng tím, ấm) | Vườn thủy canh (nội) | Cầm cốc sữa ấm, đi về phòng lò → P5 mở bằng cảnh cửa phòng lò trượt mở, có thẻ "11:40 / 20 MIN TO IMPACT" |
| 5 | 11:40 chế độ Báo động bắt đầu (lò đỏ, đèn cam nhấp nháy) | Phòng lò phản ứng (nội) | Cả ba chạy dọc hành lang báo động lên cầu chỉ huy → P6 nối liền, giữ đèn báo động |
| 6 | 11:45 Báo động, rồi hết báo động sau khi thoát (thiên thạch sáng nắng sao ngoài kính) | Cầu chỉ huy (nội) | Kết tập |

### Kịch bản 48 shot

| Shot | Góc máy | Hình ảnh và diễn xuất | Âm thanh (1 người nói mỗi lượt) |
| --- | --- | --- | --- |
| 1.1 | MS Dobbs | Ngồi trực trên ghế, gật gù, px\_snore\_zzz | SFX ngáy "KHÒOO" |
| 1.2 | CU ngực | Huy hiệu COMMANDER bật bay, TOILET OFFICER đập vào thay | SFX "bụp", còi buzzer |
| 1.3 | Establishing | Trạm Lullaby-7 xoay quanh Trái Đất, bình minh viền xanh | Narrator: "On Station Lullaby-7, if you fall asleep… you lose your job." |
| 1.4 | Wide nội thất | Khoang ngủ với hàng giường nhộng phát đèn cyan | Narrator: "Whoever sleeps the LEAST is in charge." |
| 1.5 | Low-angle | Chỉ huy Vex bước vào, ôm 4 cốc cà phê, px\_twitch\_eye | Narrator: "Commander Vex hasn't slept in forty-one days." |
| 1.6 | CU giường nhộng | Nova nằm ngủ ôm gối cổ, bóng Zzz, huy hiệu SOCK FOLDER | SFX ngáy nhỏ dễ thương |
| 1.7 | OTS từ Vex sang Nova | Vex gõ vào kính giường nhộng | Vex: "Reyes! FOURTEEN hours of sleep! Disgraceful!" |
| 1.8 | CU Nova | px\_yawn, vươn vai, px\_stretch\_happy | SFX ngáp dài; Nova: "Morning, Commander." |
| 2.1 | Wide | Mọi người bước qua cửa trượt vào căng tin, Trái Đất sau kính | SFX cửa trượt "xịt" |
| 2.2 | MS Bếp trưởng Oko | Chỉ có cà phê trên quầy, tấm biển "WARM MILK = ILLEGAL" | Oko: "Coffee, coffee, or… coffee." |
| 2.3 | Low-angle Vex | Đứng trên bục, mắt đỏ | Vex: "Today's mission: paint the Moon orange!" |
| 2.4 | Wide phi hành đoàn | Mọi người ngồi băng ghế (mặt ghế 0.45m), mặt px\_sleepy\_half | SFX xì xào mệt mỏi |
| 2.5 | CU HUSH | hush\_alert, nhấp nháy | HUSH: "Warning. Asteroid storm detected. Impact in six hours." |
| 2.6 | CU Nova | px\_shock rồi px\_determined, giơ tay | Nova: "Commander, we need to move the station!" |
| 2.7 | CU Vex | px\_smirk | Vex: "Sleepyheads don't give orders. You and Kip: fix the antenna. OUTSIDE." |
| 2.8 | MS Kip và Nova | Kip đội mũ bảo hộ, hai đứa đi vào khoang khóa khí | Kip: "Great. Space chores." |
| 3.1 | Wide ngoại cảnh, thẻ 09:00 | Cửa khóa khí mở, Trái Đất bên dưới, nắng sao gắt | SFX xả khí, rồi im lặng hoàn toàn |
| 3.2 | Tracking ngang | Hai đứa đi ủng từ dọc thân trạm, bước chậm chắc nịch | SFX bước "cộp" nam châm nghe đục qua mũ |
| 3.3 | Insert | Ăng-ten cong gập, Kip vặn cờ lê | Kip (lọc radio): "Hold it steady." |
| 3.4 | MS Nova | Ngước lên, px\_shock | SFX tiếng thở trong mũ |
| 3.5 | POV Nova | Phía xa có đám đá lấp lánh đang lớn dần | Nova (lọc radio): "Kip… those aren't stars." |
| 3.6 | CU Kip | px\_panic | Kip (lọc radio): "They're coming way faster than six hours!" |
| 3.7 | MS hai người | Nova kéo Kip về phía nắp sập vườn | Narrator: "And the only person who could steer was the most tired man in space." |
| 3.8 | Wide | Hai đứa chui qua nắp sập, ánh hồng tím hắt lên | SFX nắp sập đóng "keng" |
| 4.1 | Wide nội thất | Vườn thủy canh, kệ rau dưới đèn hồng tím, nắp sập mở từ trần | SFX quạt thông gió, nước nhỏ giọt |
| 4.2 | MS | Nova ngồi bệt sau kệ, HUSH bay tới | Nova: "HUSH, is there ANY rule that saves us?" |
| 4.3 | CU HUSH | hush\_talk, chiếu dòng chữ hologram | HUSH: "Emergency clause. If the Commander sleeps, command passes to the most rested crew member." |
| 4.4 | CU Kip | Từ ngơ ngác sang px\_smirk | Kip: "Most rested? Nova, that's YOU." |
| 4.5 | CU Nova | px\_determined, mắt sáng lên | Nova: "Then Vex needs a nap." |
| 4.6 | Insert | Nova hái hoa oải hương, Kip rót sữa ấm lén lút | SFX rót sữa, tiếng hái lá |
| 4.7 | MS | Hai đứa nhìn quanh như kẻ trộm, giấu cốc sau lưng | Narrator: "Warm milk. Lavender. Highly illegal." |
| 4.8 | Wide | Hai đứa rời vườn hướng về phòng lò | SFX bước chân vội |
| 5.1 | Wide, thẻ 11:40 / 20 MIN TO IMPACT | Cửa phòng lò trượt mở, lõi lò phản ứng đỏ rực | SFX lò ù trầm |
| 5.2 | MS Vex | Đi tới đi lui, cốc cà phê thứ năm, px\_twitch\_eye | Vex: "I don't need sleep. Sleep needs ME." |
| 5.3 | OTS từ Nova sang Vex | Nova đưa cốc sữa | Nova: "Fresh coffee, Commander." |
| 5.4 | CU Vex | Uống một hơi, mắt díp lại, px\_sleepy\_half | Vex: "Tastes… like… a… cloud…" |
| 5.5 | Insert | Kip bấm nút loa, nhạc ru phát lên | SFX nhạc ru music-box ở -16 dB |
| 5.6 | CU Vex | Đầu gật xuống, rồi đèn báo động cam bật, hắn giật mình tỉnh, px\_redeye\_rage | SFX còi báo động; Vex: "I'M AWAKE!" |
| 5.7 | CU HUSH | hush\_alert | HUSH: "Asteroids arriving early. Impact in three minutes." |
| 5.8 | Tracking | Vex lao ra hành lang báo động, Nova và Kip chạy theo (giữ khoảng cách ≥1.1m) | SFX bước chạy vang, còi báo động |
| 6.1 | Wide | Cầu chỉ huy, ngoài kính là mưa thiên thạch sáng nắng sao | SFX đá va lách cách vào vỏ |
| 6.2 | MS Vex ở ghế lái | Tay run, px\_dizzy | Vex: "Three asteroids… or thirty?" |
| 6.3 | CU Vex | Gục mặt xuống bảng điều khiển, px\_snore\_zzz | SFX ngáy "KHÒOO" vang khắp cầu |
| 6.4 | CU ngực Vex | Huy hiệu COMMANDER bay sang ngực Nova | SFX "bụp"; HUSH: "Command transferred. Most rested: Nova Reyes." |
| 6.5 | CU Nova | Bẻ khớp tay, px\_focus\_cool | Nova: "Fourteen hours of sleep. Let's do this." |
| 6.6 | MS qua vai Nova | Nova bẻ cần lái, trạm nghiêng né, đá sượt qua kính | SFX động cơ gầm, đá rít qua |
| 6.7 | Wide | Trạm thoát khỏi bão, đèn báo động tắt, cả đoàn reo hò | SFX reo hò ở -16 dB; Narrator: "The laziest girl in space just saved everyone." |
| 6.8 | CU Vex | Tỉnh dậy trong giường nhộng, huy hiệu SOCK FOLDER, px\_cry | Vex: "…Who folded my socks?"; Narrator (CTA): "Would you rather sleep 14 hours… or be the boss? Comment below!" |

### Giọng và âm thanh

| Vai | Nguồn | Giọng | Cấu hình |
| --- | --- | --- | --- |
| Narrator | Edge TTS (thay thế: ElevenLabs Charlie ở tốc độ 1.15x) | en-CA-LiamNeural | rate +18%, pitch +0Hz |
| Nova | Edge TTS | en-AU-NatashaNeural | pitch +12Hz, rate +8% |
| Chỉ huy Vex | Edge TTS | en-US-ChristopherNeural | rate +12% (nói gấp vì thiếu ngủ); rate -10% khi buồn ngủ |
| HUSH | Edge TTS | en-GB-SoniaNeural | rate -5%, thêm reverb nhẹ |
| Kip | Edge TTS | en-SG-WayneNeural | pitch +20Hz |
| Bếp trưởng Oko | Edge TTS | en-NG-EzinneNeural | rate +5% |

**Foley và cảm xúc:** ngáy (to, nhỏ, dễ thương), ngáp dài, huy hiệu "bụp", buzzer, cửa trượt "xịt", xả khí khóa khí, bước ủng nam châm (đục), thở trong mũ phi hành gia, lọc radio (bandpass 300–3000 Hz), rót sữa, nhạc ru music-box, còi báo động, động cơ gầm, đá va vỏ. Ngoài vỏ trạm chỉ dùng âm qua mũ, không có tiếng môi trường. Reo hò ở -16 dB.
