# Playbook Sản Xuất Video Shorts Roblox Bằng Blender 5.2

Tổng hợp toàn bộ chuẩn kỹ thuật, công thức toán học và lỗi cần tránh đã đúc kết từ quá trình dựng 2 bản demo **Thị Trấn Cà Kheo** (`roblox_shorts_demo` → `roblox_shorts_town_v2`). Mọi video tiếp theo chỉ cần bám đúng bộ quy tắc này ngay từ đầu.

---

## 1. Quy tắc Animation & Vật lý Di chuyển (Chống trượt chân / Foot Sliding)

> **Lỗi hay gặp nhất:** Cho chân vung đều (`animate_walk_cycle`) nhưng quãng đường tịnh tiến của `root` quá ngắn, hoặc để đường cong `BEZIER` mặc định làm đầu đoạn bị hãm tốc → nhân vật trông như đang đi trên máy chạy bộ tại chỗ.

### Chuẩn bắt buộc (đã đóng gói thành hàm `rr.animate_path_walk()` trong `roblox_rig.py`)
1. **Khớp sải chân đúng hình học theo tổng chiều dài chân `L`:**
   - Với nhân vật R6 thường: `L = 2 * STUD = 0.72m`.
   - Với nhân vật đi cà kheo: `L = stilt_height + 2 * STUD` (vd: `2.15 + 0.72 = 2.87m`).
   - Quãng đường mỗi bước: `step_dist = total_dist / (total_frames / step_frames)`.
   - Góc vung chân **không trượt**:
     `swing = asin(min(sin(max_swing), step_dist / (2 * L)))`
   - Nếu `total_dist == 0` → `swing = 0` (tuyệt đối không để nhân vật đánh chân tại chỗ).
2. **Đặt nội suy `LINEAR` cho `root.location` trong suốt đoạn bước đi:**
   - Trong Blender 5.2 (Slotted Actions), chỉnh F-curve qua `bpy_extras.anim_utils.action_get_channelbag_for_slot(action, action_slot)`.
   - Giữ `CONSTANT` tại frame cuối trước mỗi cú cắt máy / nhảy vị trí / đổi biểu cảm để không bị kéo hình (smear) qua cảnh khác.
3. **Nhún hông theo con lắc ngược (Inverted Pendulum):**
   - Lúc đặt chân xuống đất (đổi bước): hạ hông xuống `z = L * cos(swing)`.
   - Lúc giữa bước (đứng thẳng trên chân trụ): nâng hông lên `z = L`.
4. **Hướng xoay mặt theo vector di chuyển:**
   - Vì mặt trước rig hướng `-Y`, góc xoay trục Z để nhìn đúng hướng `(dx, dy)` là: `rot_z = math.atan2(dx, -dy)`.
5. **Dàn dựng hướng đi trong khung hình:**
   - Tránh để toàn bộ đám đông chỉ đi dọc theo trục ống kính (`±Y`) ở xa (phối cảnh làm khó nhận ra sự di chuyển). Luôn bố trí ít nhất 2–3 nhân vật đi **chéo hoặc cắt ngang** đại lộ để tạo cảm giác sống động.

---

## 2. Chuẩn Tạo hình Nhân vật Roblox R6 (Trong `roblox_rig.py`)

* **Tỷ lệ vàng theo đơn vị Stud (`STUD = 0.36m`):**
  * Thân (`Torso`): `2 × 1 × 2` studs (`0.72 × 0.36 × 0.72m`), bevel nhẹ `0.016m`.
  * Tay & Chân (`Arms`, `Legs`): vuông `1 × 1 × 2` studs (`0.36 × 0.36 × 0.72m`), đặt **khít sát thân** (khe hở ~5mm).
  * **Tuyệt đối không** gắn khối giày hộp nhô ra trước; chia băng màu quần / cổ tay / đế giày trắng ngay trên cùng 1 mesh liền khối (`create_z_banded_limb`).
* **Khớp vai chuẩn R6:** Đặt pivot vai tụt xuống `0.15m` tính từ đỉnh vai (`z = torso_h - 0.15`) để khi nhân vật giơ tay lên trời không bị hở nách.
* **Đầu Classic Head & Mặt uốn cong:**
  * Dựng đầu bằng mesh tiện tròn bo vòm 2 đầu (`create_roblox_head_mesh`) + chốt cổ tròn (`NeckStub`).
  * Ảnh khuôn mặt PNG bắt buộc **nền trong suốt (`RGBA` alpha=0)**, ánh xạ lên lưới cong ôm sát mặt trụ (`create_curved_face_mesh`), tắt đổ bóng (`visible_shadow = False`) và đặt `surface_render_method = 'BLENDED'` để **không bị viền vuông, không dính nhiễu alpha trên kính**.
* **Tóc & Phụ kiện kiểu Roblox UGC:**
  * Không dùng hình cầu tròn cho tóc (dễ giống chùm nho); dùng sợi tóc vuốt nhọn tiết diện kim cương uốn cong (`create_hair_strand_mesh`).
  * Mũ Fedora phải có vành uốn cong yên ngựa + chóp bóp; kính phải có càng ôm hai bên đầu.
* **Chất liệu *SmoothPlastic*:** `Roughness ≈ 0.28–0.35`, `Coat Weight ≈ 0.18–0.25`.

---

## 3. Đồ họa Bối cảnh, Ánh sáng & Màu sắc trong Blender 5.2 (EEVEE)

* **Chuyển đổi màu sRGB → Linear:** Mọi màu truyền vào `Principled BSDF` bằng Python đều phải qua hàm `lin_rgb()` — nếu truyền thẳng sRGB thì hình sẽ bị bạc màu và lệch tông với ảnh texture PNG.
* **Color Management:** `view_transform = 'AgX'`, `look = 'AgX - Punchy'`, `exposure ≈ -0.08`, nắng chính `SUN` ấm (`energy ≈ 4.5`) + đèn bầu trời ngược hướng nhẹ (`energy ≈ 0.45`).
* **Chiều sâu khối bằng Ambient Occlusion + Bump procedural:**
  * Nhân `ShaderNodeAmbientOcclusion` (`samples=8`, `distance=1.4–1.8m`, `factor=0.35–0.50`) vào `Base Color` của tường, gỗ, đá và cỏ → tạo bóng tiếp xúc cực rõ dưới mái hiên, khung cửa và chân cà kheo.
  * Cỏ nền dùng 2 tầng `ShaderNodeTexNoise` (1 tầng loang màu xanh lục–vàng nắng, 1 tầng `Bump` mịn) thay vì màu phẳng.
* **Quy mô Thị trấn không bị trống:**
  * Luôn có 2 lớp nhà (mặt tiền phố + dãy nhà đường chân trời phía sau `X = ±18m`) và công trình sau lưng điểm xuất phát để các góc máy quay ngược (reverse shot) không bao giờ dính nền trống.
  * Thêm điểm nhấn nhận diện: Tháp Đồng Hồ, mái hiên sọc cửa tiệm, bồn hoa cửa sổ, dây cờ tam giác, đèn đường cổ điển, và cư dân đứng trên ban công/cầu treo.

---

## 4. Kiểm tra Đường nhìn (Sightlines) & Quy trình Render An toàn

1. **Tính tia nhìn trước khi đặt vật thể trên cao:** Các cầu treo / dây cờ phải nằm thấp hơn đường nối từ camera tới điểm nhấn cao trào (ví dụ: mắt ngọn đồi khổng lồ), hoặc nằm lùi sâu về phía sau.
2. **Kiểm tra độ dày biển hiệu & cổng chào:** Biển chữ phải đặt nổi hẳn ra trước/trên thanh xà ngang; tránh đặt biển hiệu sát trước mặt nhân vật ở các cảnh cận.
3. **Bắt buộc chạy `--preview` trước khi render full:**
   * Kiểm tra từng góc máy ở độ phân giải nhỏ để sửa ngay mọi lỗi bố cục, vật cản, biểu cảm trước khi bấm render Full HD.
4. **Quy trình Audio-First (Khớp nhịp 100%):**
   * Bước 1: Tạo giọng đọc `edge-tts` (`en-US-AndrewMultilingualNeural` cho tiếng Anh, `+20%`) → đo chính xác thời lượng từng câu → xuất `timeline.json`.
   * Bước 2: Blender đọc trực tiếp số frame từ `timeline.json` để đặt mọi cú cắt máy, hiệu ứng và biểu cảm.
   * Bước 3: Ghép phụ đề (`Montserrat-Black`, viền đen dày + bóng đổ + tô vàng từ khóa + hiệu ứng pop-in) ở vùng an toàn **75% chiều cao** bằng Python/Pillow pipe thẳng vào FFmpeg H.264.

---

## 5. Chuẩn Nâng cấp Lên Chất lượng Blender Điện Ảnh (Đúc kết từ Tập 1)

Để video đạt độ mượt, sắc nét và cuốn ngang các kênh Roblox Blender lớn (như SoyGelo), các tập tiếp theo phải áp dụng 4 nâng cấp bắt buộc sau:

1. **Chuyển động nhanh & linh hoạt trên cơ thể Classic R6 nguyên khối (Snappy Acting + 30fps):**
   * **Giữ nguyên cơ thể Roblox R6 nguyên khối** (`Torso` liền 1 khối, tay/chân liền khối) — **không cắt khớp R15 vuông** vì rất dễ bị gãy eo, thô khuỷu tay/đầu gối và mất dáng Roblox kinh điển.
   * Để R6 vẫn cực kỳ linh hoạt và tốc độ: thêm một trục xoay `torso_piv` tại hông (nghiêng/xoay cả khối thân trên mà không cắt lưới) kết hợp **Squash & Stretch** trên `root`, độ nảy khi bước/chạy nhanh (`3.8–4.0 bước/giây`), và nén mọi động tác phản ứng (giật mình, quay đầu, cắn, giơ tay) gọn trong **3–6 frame (0,1–0,2s)** có **Anticipation + Overshoot** ở `30fps`.
2. **Đa dạng bối cảnh (Multi-Set — Tối thiểu 4–6 địa điểm/tập 2 phút):**
   * Không quay trọn tập chỉ trên 1 đại lộ; dựng sẵn nhiều set tách biệt (có nội thất + ngoại thất tương phản): *Bên trong Tiệm Bánh có lò nướng gạch rực lửa*, *Phòng ngủ/Bếp nhà Hero*, *Lớp học*, *Văn phòng Thị trưởng*, *Quảng trường Hoàng hôn*, *Bối cảnh cao trào*.
3. **Mật độ cắt cảnh dày (45–60 shot cho tập 2 phút):**
   * Trung bình **2,0–2,8 giây/shot** (tuyệt đối không để một góc máy kéo dài >4 giây); mỗi câu thoại luôn cắt tối thiểu 2–3 góc: *Establishing → Reaction Close-up → Over-The-Shoulder / Insert đạo cụ / Low-angle Tracking*.
4. **Ánh sáng & Đồ họa chuẩn Blender 5.2 sắc nét (Chống mờ đục / washed-out):**
   * Dùng **Sky Texture vật lý `MULTIPLE_SCATTERING`** (`sun_elevation = 9°–15°`, `bg Strength ≈ 0.42`, không dùng `'NISHITA'` vì Blender 5.2 đã thay thế) + `AgX - High Contrast` + `exposure ≈ -0.42` để tạo bóng đổ sâu và màu bão hòa sắc nét.
   * Bật **EEVEE Raytracing (`use_raytracing = True`)** + **Fast GI (`use_fast_gi = True`)** + `taa_render_samples = 24`, `shadow_ray_count = 3`.
   * Bật **Depth of Field (`use_dof = True`, `fstop = 2.0–3.2`)** khóa nét vào nhân vật bằng Empty `DoF_FocusTarget` để xóa phông mượt sau lưng.
   * Bật **Compositor (`scene.compositing_node_group` + `CompositorNodeGlare` Type=`'Bloom'`)** với **`Threshold = 3.2`, `Strength = 0.26`** để CHỈ lửa lò, đèn dây và điểm sáng mạnh phát hào quang (tuyệt đối không để threshold `1.0` gây mờ sữa toàn khung hình).
   * Với texture gạch (`ShaderNodeTexBrick`) trên tường đứng `XZ`, luôn xoay `Mapping Rotation X = 90°` để mạch gạch chạy ngang tự nhiên.
5. **Diễn xuất bằng Biểu cảm ở các cảnh nhân vật ít cử động (Facial Acting Rules):**
   * **Không bao giờ giữ 1 khuôn mặt đứng yên quá 1,5 giây** khi nhân vật đang đứng nói chuyện, lắng nghe hoặc chuẩn bị phản ứng.
   * **Chớp mắt tự nhiên (`blink`):** Chèn 1 cú nháy mắt gọn `3 frame` (`make_blink_events`) mỗi `1,8–2,5 giây` cho mọi nhân vật chính/phụ trong khung hình.
   * **Nhép miệng theo lời thoại (`make_lipsync_events`):** Đổi luân phiên khuôn miệng đóng/mở (`smile ↔ talk_happy`, `nervous_smile ↔ nervous_talk`, `shocked ↔ panic`) mỗi `4–5 frame` trong suốt đoạn nhân vật phát ngôn.
   * **Chuyển tối thiểu 2–3 nấc cảm xúc trong 1 cảnh phản ứng (Micro-Expression Arc):** Ví dụ trước khi nhăn mặt vì bánh mặn phải có nấc *háo hức mắt lấp lánh (`excited`)* → *cắn (`chomp`)* → *nhai nghi ngờ nhướng 1 bên mày + nghiêng đầu (`chew_curious`)* → *giật người nhăn mặt rung liên hồi (`grimace ↔ grimace_tight`)*; khi nói dối phải có *cười gượng đổ mồ hôi (`nervous_smile ↔ nervous_talk`)*; khi sắp bay lên phải có *liếc mắt nhìn xuống giày ngơ ngác (`confused_down`)* trước khi *há hốc hoảng loạn (`shocked ↔ panic`)*.
6. **Đa dạng Kiểu tóc & Phụ kiện (Chống nhân vật giống hệt nhau / No Clone Cast):**
   * Tuyệt đối không dùng chung 1 kiểu tóc mái chẻ hay 1 kiểu mũ lưỡi trai cho nhiều nhân vật trong cùng một cảnh.
   * Phối đa dạng từ bộ **8 kiểu tóc (`swept_anime`, `bob_ponytail`, `curly_afro`, `side_part`, `twin_buns`, `short_buzz`, `distinguished_slick`, `spiky_messy` — CẤM dùng kiểu `pompadour` cục tròn)** và **8 phụ kiện (`beret`, `backward_cap`, `beanie`, `headphones`, `bucket_hat`, `fedora`, `tophat`, `none`)** sao cho mỗi nhân vật có bóng dáng (silhouette) nhận diện riêng ngay lập tức.

---

## 6. 6 Quy Tắc Cứng Chống Lỗi Sản Xuất (Đúc kết từ Tập 2 — BẮT BUỘC 100%)

Mọi agent sản xuất video Roblox Shorts mới **PHẢI** vượt qua đủ 6 cổng kiểm duyệt dưới đây trước khi render Full HD:

1. **Cổng Quét Va Chạm 3D Tự Động (`audit_collisions.py` — Zero Clipping Gate):**
   * **Tuyệt đối không** chỉ nhìn vài ảnh preview tĩnh rồi bấm render Full HD.
   * Trước khi render mỗi phần (`.blend`), bắt buộc chạy công cụ kiểm tra hộp va chạm 3D toàn bộ timeline (`C:\Users\Admin\.gemini\antigravity\scratch\roblox-shorts-demo\audit_collisions.py`):
     ```powershell
     blender -b -P "C:\Users\Admin\.gemini\antigravity\scratch\roblox-shorts-demo\audit_collisions.py" -- part01.blend --step 5 --strict
     ```
   * Điều kiện đạt chuẩn:
     * `CAMERA INSIDE MESH == NONE` (chấm dứt hoàn toàn lỗi màn hình xanh/nâu/mờ do camera cắm vào đầu/vai nhân vật hoặc tường).
     * `CHAR <-> CHAR CLIP == NONE` (khoảng cách tối thiểu giữa 2 nhân vật `≥ 1.1m`; khi 1 nhân vật chạy vòng qua nhân vật khác phải đặt waypoint rẽ ngang, không vẽ đường thẳng đâm xuyên).
     * `CHAR <-> PROP CLIP == NONE` (mọi cửa ra vào nhân vật bước qua **BẮT BUỘC đục lỗ rỗng trên tường thật**, không dán cửa lên tường đặc; khi nhảy khỏi giường/qua bàn phải nâng quỹ đạo `Z` vượt hẳn đỉnh nệm/cột).
2. **Quy tắc Keyframe Frame 1 Bắt Buộc (Zero-Teleport Rule):**
   * Bất kỳ nhân vật, ghế, cửa hay đạo cụ nào sẽ đổi vị trí/góc quay ở Shot 2..8 **BẮT BUỘC phải có keyframe gốc (`kf_loc`, `kf_rot`) tại Frame 1**.
   * Nếu quên keyframe tại Frame 1, Blender sẽ kéo ngược tọa độ mới về từ đầu video, khiến nhân vật đứng đè lên nhau hoặc biến mất khỏi các shot đầu.
3. **Quy tắc Nội thất & Tư thế Đồng bộ (Posture–Prop Integrity):**
   * Hễ nhân vật có tư thế ngồi (`leg_L/R ≈ -80°`) → **BẮT BUỘC dựng đầy đủ ghế ngồi / băng ghế có mặt ghế + chân + tựa lưng** đúng độ cao đỡ đùi (`Z_seat_top = pelvis_z - 0.18`; với `Z_seat_top = 0.45m` thì đặt `pelvis_z = 0.63m`). Nếu nhân vật đứng bật dậy khỏi ghế, làm animation **trượt ghế lùi ra sau** để chân không xuyên ghế.
   * Hễ nhân vật đặt tay lên bàn/quầy → tính rõ tọa độ bề mặt bàn trước khi đặt góc khớp vai để cẳng tay đặt **trên** mặt bàn chứ không cắm xuyên xuống gỗ.
4. **Quy tắc Âm thanh Tách Lượt & Cảm xúc Tự nhiên (Single-Speaker Turn-Taking Audio):**
   * **TUYỆT ĐỐI KHÔNG trộn đè (overlay) giọng thoại nhân vật lên lúc giọng người kể vẫn đang nói.**
   * Chia timeline âm thanh thành các đoạn nối tiếp sạch sẽ, mỗi câu gắn duy nhất 1 nhãn `SPEAKER` (`narrator` / `hero` / `villain` / `teacher` / `citizen`):
     * Khi người kể dẫn (*"He laughed:"* / *"The teacher yelled:"*) → người kể **dừng im 100%** → nhân vật tự thoại bằng **giọng Neural khác biệt** (khác giới tính/vùng miền/độ trầm).
     * **Cảm xúc có hồn (bắt buộc có):** Bổ sung tiếng cười, tiếng hắt xì, tiếng hét/rên đau, tiếng thở dài, tiếng ú ớ nghẹt miệng (lọc `lowpass=f=480,highpass=f=110`), và foley hành động (bước chân, đập thước, mở cửa kẽo kẹt, vấp gỗ).
     * Đặt cảm xúc không lời vào **khoảng nghỉ giữa câu**; tiếng đám đông reo hò/cười nền chỉ trộn ở mức ambience (`-16 dB`) để không lấn thoại chính.
   * **Lưu ý kỹ thuật `edge-tts`:** Giọng `MultilingualNeural` bắt buộc `pitch="+0Hz"` (pitch khác 0 sẽ báo `NoAudioReceived`), tổng hợp tuần tự cách nhau `0.5–0.7s` kèm vòng lặp retry.
5. **Bảng Khớp Liên Kết Không Gian – Thời Gian (Space–Time Continuity Table):**
   * Trước khi dựng 3D, **bắt buộc** lập bảng khớp 6 phần trước khi code:
     `| Phần | Thời gian trong ngày (Độ cao mặt trời) | Địa điểm | Vị trí nhân vật cuối Phần N → Cách vào đầu Phần N+1 |`
   * **Cấm "dịch chuyển tức thời" & nhảy thời gian vô lý:**
     * Hai phần diễn ra nối tiếp ngay lập tức (vd: từ Hầm ngầm tối ra Quảng trường ngay sau đó) **PHẢI giữ cùng khung giờ ánh sáng** (tối/chạng vạng giữ nguyên chạng vạng + đèn đường/pháo hoa, không nhảy đột ngột sang ban ngày/nắng chiều).
     * Nhân vật kết thúc Phần `N` ở địa điểm `A` thì đầu Phần `N+1` ở địa điểm `B` **phải có cảnh bước/chạy từ cửa nối A→B đi ra** (hoặc có câu dẫn/thẻ nhảy thời gian rõ ràng nếu chủ đích cắt sang hôm sau).
6. **Quy tắc Chia 6 Phần Độc Lập & Duyệt Đủ 100% Shot (8/8 Preview Gate):**
   * Tập ~2 phút chia làm **6 phần độc lập** (`part01`..`part06`, mỗi phần ~20–25s / 8 shot / 1 địa điểm riêng), lưu 6 file `.blend` riêng để hỏng phần nào chỉ sửa và render lại đúng phần đó.
   * Khi chạy `--preview`, **luôn render đủ 8/8 shot** (tạo contact sheet `4×2` cho toàn bộ 8 shot) và kiểm tra trực quan từng ô trước khi bấm render Full HD.
   * Khi ghép 6 phần thành bản full (`merge_final.py`): copy nguyên luồng video H.264 (`-c:v copy`) nhưng ghép âm thanh từ 6 file **WAV gốc chưa nén** qua `concat` filter rồi encode 1 lần duy nhất ra `AAC 192k` để **không bao giờ bị lỗi `Non-monotonic DTS`** tại điểm nối.

---

## 7. Gợi Ý Chọn Giọng Kể Khác Nhau (Cùng Năng Lượng Cuốn Hút Nhưng Không Trùng Kênh)

Để mỗi kênh / mỗi agent có bản sắc giọng kể riêng nhưng vẫn đạt độ tự nhiên, giàu năng lượng, nhịp kể cuốn hút kiểu YouTube Shorts (tương đương chuẩn `en-US-AndrewMultilingualNeural` `+20%`), có thể chọn 1 trong các giọng kể dưới đây (tùy nền tảng TTS mà agent dùng):

| Nguồn TTS | Giọng kể đề xuất (khác `Andrew`, năng lượng tương đương) | Phong cách / Màu giọng | Cấu hình gợi ý |
| :--- | :--- | :--- | :--- |
| **Edge TTS (Miễn phí)** | `en-US-BrianMultilingualNeural` | Nam Mỹ trẻ, ấm, kể chuyện tự nhiên, cuốn | `rate="+18%"`, `pitch="+0Hz"` |
| **Edge TTS (Miễn phí)** | `en-US-EmmaMultilingualNeural` | Nữ Mỹ linh hoạt, truyền cảm, hợp truyện hài/học đường | `rate="+18%"`, `pitch="+0Hz"` |
| **Edge TTS (Miễn phí)** | `en-AU-WilliamMultilingualNeural` | Nam Úc sôi nổi, kể chuyện cực duyên & hài hước | `rate="+18%"`, `pitch="+0Hz"` |
| **Edge TTS (Miễn phí)** | `en-CA-LiamNeural` | Nam Canada trẻ trung, nhanh nhẹn, hợp POV hành động | `rate="+18%"`, `pitch="+0Hz"` |
| **Edge TTS (Miễn phí)** | `en-US-GuyNeural` / `en-US-SteffanNeural` | Nam Mỹ dứt khoát, hợp truyện bí ẩn/twist kịch tính | `rate="+16%"`, `pitch="+0Hz"` |
| **Kokoro-82M / ElevenLabs / OpenAI TTS** | Kokoro `am_michael` / `af_heart` · OpenAI `ash` / `coral` · ElevenLabs `Liam` / `Charlie` | Giọng kể chuyện tự nhiên, nhấn nhá giàu cảm xúc | Tốc độ `1.12x–1.18x`, giữ rõ nhịp nghỉ giữa các câu thoại |

> **Mẹo tạo "dàn diễn viên":** Luôn chọn **1 giọng Narrator cố định xuyên suốt tập**, và chọn **3–4 giọng khác hoàn toàn** (vd: `en-GB-RyanNeural` cho phản diện/ông chủ, `en-US-AvaMultilingualNeural` cho cô giáo/mẹ, `en-AU-NatashaNeural` hoặc `en-US-ChristopherNeural` cho bạn bè/dân làng) để thoại nhân vật tách bật khỏi giọng dẫn chuyện.


