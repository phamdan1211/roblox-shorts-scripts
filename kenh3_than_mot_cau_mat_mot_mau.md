# Kênh 3 — Than Một Câu, Mất Một Màu

> Bản thiết kế tập phim cho **Kênh 3**. Dùng kèm file `ROBLOX_BLENDER_PLAYBOOK.md`: chuẩn kỹ thuật, 6 quy tắc cứng, cổng `audit_collisions.py` và contact sheet 8/8 shot đều áp dụng đầy đủ.
> Video 1080×1920, 30fps, 6 phần × 8 shot = 48 shot, mỗi shot 2,2–2,8s, mỗi phần ~20–25s.
> Không đổi luật thế giới, dàn nhân vật, nét vẽ mặt, bối cảnh hay giọng đọc sang của kênh khác, vì 5 kênh đã được thiết kế để không trùng nhau.

**Luật thế giới:** Ở thị trấn biển Brightcove, mỗi lời than phiền rút mất 1 màu trên người bạn: mũ, áo, giày, rồi đến tóc. Mất màu cuối cùng là bạn hóa tượng đá xám đứng im.

- **Hook (0–3s):** Một cô bé than "Ugh, it's SO hot!", màu trên mũ cô bị hút sạch thành xám. Cô kêu "My hat!", tới lượt áo cũng xám.
- **Leo thang:** Gus là đứa cáu kỉnh nhất thị trấn, cả người đã xám chỉ còn đôi giày cam. Về nhà, cậu thấy mẹ đã thành tượng xám. Ở xưởng tranh, Madame Vermilia bán lại màu với giá 100 xu một sắc. Gus lỡ càu nhàu nên mất nốt màu giày và bắt đầu cứng đơ người. Marisol hoảng quá khen cậu, thế là màu bay ngược về.
- **Twist nhân quả:** Chính Vermilia đặt ra lời nguyền, và ngọn hải đăng lăng kính của bà ta hút mọi màu bị mất vào lọ. Gus phát động cả lễ hội khen nhau. Vermilia tức quá hét "This is UNFAIR!". Lời than đó rút sạch mọi màu trên người bà ta (toàn là màu ăn cắp), bà hóa tượng xám, còn các lọ màu nổ tung thành pháo hoa.
- **CTA:** "Which color would YOU lose first? Comment the thing you complain about most!"

### Phong cách hình ảnh

- **Bảng màu:** san hô #FF7A6B, ngọc lam #2EC4B6, vàng chanh #FFE45C, tím hoa cà #B39CFF, xám đá #9A9A9A để tương phản. Ban ngày bão hòa cao như kẹo. Nhân vật mất màu chuyển sang vật liệu xám đá nhám (roughness 0.8).
- **Nét mặt: Chibi màu nước.** Mắt bầu dục đen có 1 chấm sáng, miệng nhỏ kiểu "w" hoặc ":3", má là vết loang màu nước, viền nét cọ hơi run. Mỗi mặt có thêm bản xám (\_gray) dùng khi nhân vật mất màu.
- **Bộ 18 texture mặt (×2 bản màu và xám):** chibi\_neutral, chibi\_smile, chibi\_talk, chibi\_talk\_big, grumpy\_pout, grumble\_talk, shocked\_dot, panic\_wobble, teary\_wobble, sparkle\_happy, blush\_flattered, determined\_chibi, sneaky\_cat, blink\_line, statue\_blank, villain\_smug, villain\_rage, dizzy\_swirl.
- **Hiệu ứng màu:** than phiền thì một dải màu bị hút khỏi vật thể bay về phía hải đăng (curve particle 10 frame). Khen thì dải màu bay ngược về, kèm pop scale 1.12 rồi 1.0.

### Dàn nhân vật

| Vai | Tên | Trang phục và màu | Tóc / Mũ | Silhouette nhận diện | Giọng |
| --- | --- | --- | --- | --- | --- |
| Chính (nam, 10 tuổi) | Gus Pell | Áo thủy thủ sọc ngang navy–trắng, quần short vàng chanh, sneaker cam (màu cuối cùng còn lại) | short\_buzz · bucket\_hat ngọc lam | Mũ tai bèo trùm, hai tay khoanh, mặt bĩu | en-PH-JamesNeural +25Hz |
| Bạn thân (nữ) | Marisol Vega | Váy yếm san hô, áo trắng, túi vỏ sò | bob\_ponytail hồng san hô · kẹp tóc sao biển (đồ tự thiết kế) | Đuôi ngựa cong, kẹp sao biển to | en-NZ-MollyNeural +15Hz |
| Phản diện | Madame Vermilia | Áo choàng họa sĩ loang 7 màu, găng đen ngón dài, cây cọ cao 1.5m | curly\_afro khổng lồ màu cầu vồng · beret đen | Afro cầu vồng to gấp đôi đầu, cây cọ dựng đứng | en-IN-NeerjaExpressiveNeural |
| Phụ (ngư dân) | Ông Barnaby | Áo mưa vàng, ủng cao su, râu trắng | side\_part trắng · beanie navy | Áo mưa phồng, cần câu | en-IE-ConnorNeural -8Hz |
| Phụ (mẹ) | Cô Coral | Tạp dề kẻ ca-rô xanh lam, váy vàng | twin\_buns nâu · none | Hai búi, tay chống hông (khi thành tượng) | en-US-AriaNeural |
| Phụ (Hook) | Tilly | Áo phông chanh, kính bơi trên trán | spiky\_messy vàng · backward\_cap tím | Mũ ngược, tóc tua tủa | en-US-JennyNeural +30Hz |

### Bảng khớp Không gian – Thời gian

| Phần | Giờ (độ cao mặt trời) | Địa điểm | Cuối phần N → cách vào đầu phần N+1 |
| --- | --- | --- | --- |
| 1 | 8:30 sáng (22°, nắng biển trong) | Bến cảng (ngoại) | Gus và Marisol đi xuống cầu ván về phía nhà thuyền → P2 mở bằng cảnh bước qua cửa cabin |
| 2 | 8:45 sáng (nắng phản chiếu mặt nước lên trần) | Nhà thuyền của Gus (nội) | Cầm tờ rơi, đi ra cầu tàu lên con dốc phố đồi → P3 mở bằng cảnh đẩy cửa xưởng, có thẻ "11:00 AM" |
| 3 | 11:00 trưa (50°, ánh sáng giếng trời) | Xưởng tranh của Vermilia (nội) | Chạy thoát qua cửa sau xuống bậc đá ra bãi biển → P4 mở bằng cảnh nhảy xuống bãi đá, có thẻ "3:00 PM" |
| 4 | 3:00 chiều (35°, nắng vàng) | Bãi đá và cầu tàu (ngoại) | Đi dọc đê chắn sóng tới cửa hải đăng → P5 mở bằng cảnh đẩy cửa vào chân cầu thang xoắn |
| 5 | 5:45 chiều, hoàng hôn (6°, cam qua ô kính lăng kính) | Bên trong hải đăng lăng kính (nội) | Chạy xuống cầu thang, ra cửa khi pháo hoa bắt đầu nổ → P6 nối liền ở cầu tàu lễ hội |
| 6 | 6:20 tối (chạng vạng sang tối, đèn lồng giấy và pháo hoa) | Lễ hội pháo hoa cầu tàu (ngoại) | Kết tập |

### Kịch bản 48 shot

| Shot | Góc máy | Hình ảnh và diễn xuất | Âm thanh (1 người nói mỗi lượt) |
| --- | --- | --- | --- |
| 1.1 | MS Tilly | grumpy\_pout, quạt tay | Tilly: "Ugh, it's SO hot!" |
| 1.2 | CU Tilly | Màu mũ bị hút thành xám, cô hét, rồi áo cũng xám nốt | SFX hút "xììt" ×2; Tilly: "My HAT!" |
| 1.3 | Establishing, góc cao | Bến cảng nhà sơn nhiều màu, thuyền buồm, hải đăng xa | Narrator: "In Brightcove, every complaint steals one of your colors." |
| 1.4 | Tracking ngang | Gus đi khoanh tay, toàn thân xám, chỉ còn đôi giày cam | Narrator: "And Gus? Gus had exactly one color left." |
| 1.5 | OTS từ Marisol sang Gus | Marisol đưa bánh mì cá | Marisol: "Breakfast?" |
| 1.6 | CU Gus | grumble\_talk, miệng sắp càu nhàu | Gus: "Ugh, fish AGAIN? This is the wor–" |
| 1.7 | MS | Marisol bịt miệng Gus, giày cam chớp xám rồi giữ lại được | SFX ú ớ nghẹt (lowpass 480 Hz, highpass 110 Hz) |
| 1.8 | Wide | Hai đứa đi xuống cầu ván về nhà thuyền | Marisol: "Not one more complaint, Gus." |
| 2.1 | Wide nội thất | Cabin nhà thuyền, ánh nước phản chiếu lên trần, đồ đạc bừa bộn | SFX cửa cabin, sóng vỗ |
| 2.2 | MS | Cô Coral là bức tượng xám, tay chống hông, mắt nhìn đống đồ bừa | Narrator: "Gus's mom complained about his messy room… one time too many." |
| 2.3 | CU Gus | shocked\_dot rồi teary\_wobble | SFX tiếng nấc nghẹn |
| 2.4 | CU Marisol | Chỉ tay cảnh báo | Marisol: "Don't. Say. Anything." |
| 2.5 | MS Gus | Ngồi phịch xuống ghế dài gắn tường (mặt ghế 0.45m), cắn môi | SFX thở dài thật dài |
| 2.6 | Insert | Tờ rơi dán tường: "MADAME VERMILIA — COLORS RESTORED! 100 coins per shade" | SFX giấy sột soạt |
| 2.7 | CU Gus | determined\_chibi | Gus: "I'll buy Mom back. Every color." |
| 2.8 | Wide | Hai đứa đi ra cầu tàu, hướng lên phố dốc | Narrator: "So they climbed to the painter's studio." |
| 3.1 | Wide, thẻ 11:00 AM | Đẩy cửa xưởng (lỗ cửa thật), giếng trời rọi sáng, hàng ngàn lọ màu phát sáng | SFX chuông cửa leng keng |
| 3.2 | Insert | Nhãn lọ "Coral's Blue", "Barnaby's Yellow" | Narrator: "Every jar had a name on it." |
| 3.3 | Góc thấp | Vermilia quay lại, cây cọ khổng lồ, villain\_smug | Vermilia: "Ah, the gray boy. One hundred coins a shade, darling." |
| 3.4 | CU Gus | Lộn túi chỉ có 3 xu, grumble\_talk | Gus: "That's a total rip-off!" |
| 3.5 | CU giày Gus | Màu cam bị hút, người Gus cứng dần, statue\_blank lan nửa mặt | SFX hút, tiếng đá kêu răng rắc |
| 3.6 | CU Marisol | panic\_wobble | Marisol: "Gus! You're the bravest kid I know!" |
| 3.7 | MS | Một dải đỏ bay ngược về khăn quàng Gus, cậu cử động lại được | SFX "bloop" ngân lên; Gus: "…Wait. Say that again?" |
| 3.8 | Tracking | Hai đứa lao qua cửa sau xuống bậc đá | Vermilia: "Come back here, you little rainbows!" |
| 4.1 | Wide, thẻ 3:00 PM | Nhảy xuống bãi đá, sóng vỗ | SFX sóng, hải âu |
| 4.2 | MS | Ông Barnaby xám xịt ngồi câu trên thùng gỗ | Narrator: "Time to test the theory." |
| 4.3 | CU Gus | Ngượng nghịu, blush\_flattered | Gus: "Mister Barnaby… your boat is, um, legendary." |
| 4.4 | CU Barnaby | Màu vàng áo mưa bay về, sparkle\_happy | Barnaby: "Well, I'll be! Nobody's said that in forty years!" |
| 4.5 | Wide | Gus đi dọc cầu tàu khen từng người, từng người sáng màu lại | SFX chuỗi "bloop" |
| 4.6 | Low-angle | Các dải màu bị than mất từ khắp nơi bay về phía hải đăng | SFX gió vù |
| 4.7 | MS Barnaby | Chỉ hải đăng | Barnaby: "Her lighthouse catches every color in town." |
| 4.8 | Tracking | Gus và Marisol chạy dọc đê chắn sóng tới cửa hải đăng | Narrator: "Gus finally had a plan. A nice one." |
| 5.1 | Wide nội thất | Cầu thang xoắn, ánh hoàng hôn cam qua ô kính | SFX bước chân trên sắt vang |
| 5.2 | Insert | Lăng kính khổng lồ hút tia màu vào các lọ | SFX ù ù năng lượng |
| 5.3 | Góc thấp | Vermilia đứng cạnh lăng kính, villain\_smug | Vermilia: "I invented the curse. Every grumble fills my jars." |
| 5.4 | CU Marisol | Tức giận | Marisol: "You stole a whole town's colors!" |
| 5.5 | CU Vermilia | Cười khẩy | Vermilia: "And nobody here says nice things. Ever." |
| 5.6 | CU Gus | Từ grumpy\_pout sang mỉm cười nghĩ ra kế, sneaky\_cat | Gus: "Not yet." |
| 5.7 | MS | Hai đứa lao xuống cầu thang, Vermilia đuổi theo (giữ khoảng cách ≥1.1m) | SFX bước dồn dập |
| 5.8 | Wide qua khung cửa | Pháo hoa đầu tiên nổ trên cầu tàu lễ hội | SFX pháo hoa "bùm" |
| 6.1 | Wide | Lễ hội cầu tàu, dân phố mặt xám buồn | Narrator: "The Brightcove festival. The grayest party on Earth." |
| 6.2 | MS | Gus nhảy lên sân khấu, cầm micro | Gus: "Everybody! Compliment the person next to you!" |
| 6.3 | Wide | Mọi người ngập ngừng khen nhau, màu bay ngược về từng người | SFX chuỗi "bloop", đám đông xôn xao ở -16 dB |
| 6.4 | MS | Cô Coral sống lại, ôm Gus | Coral: "You cleaned your room?" rồi Gus: "…Kinda." |
| 6.5 | Góc thấp | Vermilia giậm chân, villain\_rage | Vermilia: "This is UNFAIR! Worst festival EVER!" |
| 6.6 | CU Vermilia | Mọi màu trên người bị hút sạch, hóa tượng xám giữa câu | SFX hút dài, đá nứt răng rắc |
| 6.7 | Wide | Hải đăng sáng rực, các lọ màu nổ thành pháo hoa cầu vồng | SFX pháo hoa dồn dập, đám đông reo ở -16 dB |
| 6.8 | CU Gus | sparkle\_happy, đủ màu trở lại | Gus: "Nice fireworks."; Narrator (CTA): "Which color would YOU lose first? Comment what you complain about most!" |

### Giọng và âm thanh

| Vai | Nguồn | Giọng | Cấu hình |
| --- | --- | --- | --- |
| Narrator | Edge TTS (thay thế: Kokoro af\_heart ở tốc độ 1.15x) | en-US-EmmaMultilingualNeural | rate +18%, pitch +0Hz |
| Gus | Edge TTS | en-PH-JamesNeural | pitch +25Hz, rate +8% |
| Marisol | Edge TTS | en-NZ-MollyNeural | pitch +15Hz, rate +10% |
| Madame Vermilia | Edge TTS | en-IN-NeerjaExpressiveNeural | rate +0%, giọng kịch tính |
| Ông Barnaby | Edge TTS | en-IE-ConnorNeural | pitch -8Hz, rate -5% |
| Cô Coral | Edge TTS | en-US-AriaNeural | rate +5% |
| Tilly | Edge TTS | en-US-JennyNeural | pitch +30Hz |

**Foley và cảm xúc:** hút màu "xììt", trả màu "bloop", ú ớ nghẹt miệng (lowpass 480 Hz, highpass 110 Hz), nấc nghẹn, thở dài, đá nứt răng rắc, chuông cửa, sóng vỗ, hải âu, bước chân trên cầu thang sắt, pháo hoa. Đám đông ở -16 dB.
