# Ảnh sinh bằng AI

- Model / công cụ:
  - **Stable Diffusion v1.5** (`stable-diffusion-v1-5/stable-diffusion-v1-5`, fp16, `num_inference_steps=30`, `guidance_scale=7.5`, kích thước `768×432`, tuân thủ giấy phép CreativeML OpenRAIL-M) chạy trên Google Colab T4 GPU: sinh **24 ảnh**.
  - **Gemini Image Generation (Imagen)** (kích thước `1376×768`): sinh **6 ảnh** mẫu chất lượng cao (`g1_01.png`, `g2_01.png`, `g2_02.png`, `g3_01.png`, `g4_01.png`, `g5_01.png`) trước khi chạm hạn mức quota.

- Prompt (ghi các prompt đã dùng):
  - **Negative prompt dùng chung cho Stable Diffusion v1.5:**
    `cartoon, anime, illustration, painting, cgi, 3d render, distorted limbs, extra limbs, warped wheels, watermark, text overlay, blurry`
  - **G1 — Trẻ em xuất hiện từ sau xe buýt đang đỗ (`g1_01`–`g1_04`):**
    - SD 1.5: `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus, daylight, realistic photography`
    - Imagen (`g1_01`): `Realistic wide-angle car dashcam photograph taken straight ahead through a clean windshield on a Vietnamese urban residential street in natural daylight. On the right curb, a large blue-and-white Vietnamese city bus is parked at the roadside. Stepping out from behind the rear corner of the parked bus onto the gray asphalt road is a young Vietnamese schoolchild wearing a white shirt, dark shorts, and a backpack, caught mid-step entering the lane...`
  - **G2 — Đêm mưa, người băng qua đường (`g2_01`–`g2_05`):**
    - SD 1.5: `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections, car headlights, realistic photography`
    - Imagen (`g2_01`, `g2_02`): `Realistic wide-angle car dashcam photograph taken from inside a vehicle at night during heavy rain on a Hanoi street / Vietnamese city avenue... pedestrian wearing a dark raincoat / holding a clear transparent umbrella crossing the street in front of headlights, cars and city bus with glowing taillights, wet road reflections, rain streaks...`
  - **G3 — Ngõ hẹp ban ngày, nhiều người và xe đỗ (`g3_01`–`g3_05`):**
    - SD 1.5: `dashcam photo, narrow Vietnamese alley, parked cars on roadside, people walking, motorbike, daytime, realistic photography`
    - Imagen (`g3_01`): `Realistic wide-angle car dashcam photograph taken from inside a vehicle windshield during overcast daytime, looking straight down a narrow Vietnamese urban alley... silver and white sedans parked tightly along the left curb, Vietnamese pedestrians walking along the lane, motorbike rider passing ahead...`
  - **G4 — Sương mù hoặc ngược sáng (`g4_01`–`g4_04`):**
    - SD 1.5: `dashcam photo, Vietnamese road in dense fog, bus and cars ahead with headlights, person on roadside, realistic photography`
    - Imagen (`g4_01`): `Photorealistic wide-angle car dashcam photograph taken from inside a vehicle looking through the windshield on a Vietnamese provincial highway in dense morning fog... hazy silhouettes of a Vietnamese passenger bus and two cars ahead with faint headlights and taillights, pedestrian walking along the right shoulder...`
  - **G5 — Giờ tan tầm đông đúc (`g5_01`–`g5_05`):**
    - SD 1.5: `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, motorbike riders, pedestrians, realistic photography`
    - Imagen (`g5_01`): `Wide-angle 16:9 realistic car dashcam photograph taken from behind a car windshield on a crowded Hanoi street during late afternoon evening rush hour... green and yellow Hanoi city bus in the right lane, multiple cars and dense motorbike riders, pedestrians crossing at a white zebra crossing...`

- Số ảnh sinh ra: **30** | Số ảnh giữ lại: **23** (loại **7** ảnh hỏng/không đạt yêu cầu; phân bố giữ lại: G1: 4 ảnh, G2: 5 ảnh, G3: 5 ảnh, G4: 4 ảnh, G5: 5 ảnh).
  - Các ảnh đã loại:
    - 2 ảnh nhóm G1: 1 ảnh thiếu hẳn cả xe buýt và trẻ em; 1 ảnh trẻ em bị biến dạng vùng đầu (dính khối tròn lạ) và xe buýt sinh thiếu tự nhiên.
    - 1 ảnh nhóm G2: ô tô bên phải bị chảy nhòe/biến dạng nặng thành khối đỏ mờ, không rõ biên dạng xe.
    - 1 ảnh nhóm G3: người lái xe máy bên phải bị lỗi biến dạng mũ/đầu và có vật thể cột đỏ bất thường.
    - 2 ảnh nhóm G4: đường hoàn toàn trống trải (không có bất kỳ người hay xe nào) và sai góc nhìn dashcam (góc lệch lề đường/từ trên cao).
    - 1 ảnh nhóm G5: góc máy cao như camera giao thông trên cầu vượt thay vì dashcam ô tô và các ô tô tiền cảnh bị biến dạng méo mó.

- Lỗi thường gặp ở ảnh AI:
  - **Biến dạng chi tiết nhỏ và giải phẫu:** Khuôn mặt, tay chân người đi bộ ở xa hoặc người đi xe máy thường bị mờ/méo (đặc biệt trên SD 1.5); bánh xe, biển số và chữ trên biển hiệu tiếng Việt thường bị sai chính tả hoặc méo nét.
  - **Bỏ sót đối tượng trong prompt (prompt adherence kém):** Khi prompt có nhiều thành phần (ví dụ vừa có xe buýt, xe đỗ, vừa có người đi bộ băng ngang trong sương mù hoặc ngõ hẹp), SD 1.5 hay bỏ qua một hoặc vài đối tượng (sinh đường sương mù trống không hoặc ngõ hẹp chỉ có xe máy mà thiếu ô tô đỗ).
  - **Sai góc nhìn hoặc tỷ lệ phương tiện:** Một số ảnh bị chuyển sang góc chụp từ trên cao/lề đường thay vì góc nhìn dashcam từ trong xe; một số ô tô/xe buýt có kiểu dáng lai tạp hoặc thiếu đối xứng.
  - **Dính cụm đối tượng khi cảnh đông:** Ở cảnh giờ tan tầm (G5), nhiều người đi xe máy ở trung cảnh và hậu cảnh bị dính liền thành mảng khó tách từng cá thể khi gán bounding box.

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Ảnh AI hơn ảnh CARLA:**
    - **Đa dạng bối cảnh và sát thực tế Việt Nam hơn nhiều:** Dễ dàng tái hiện nhà ống, dây điện chằng chịt, biển hiệu quán ăn, ngõ hẹp, xe máy nón lá, giờ tan tầm đông đúc, sương mù dày đặc và hiệu ứng mưa rơi/phản chiếu đèn trên mặt đường nhựa thực tế (không bị lỗi lưới ô vuông shader hay bối cảnh lặp lại như Town03).
    - **Đa dạng tác nhân & tình huống hiếm:** Tạo nhanh được nhiều kiểu dáng người (trẻ em, người mặc áo mưa, cầm ô, người lái xe máy) và xe buýt đỗ gọn ven đường thay vì chỉ 1 model người đi bộ cố định và xe buýt chắn ngang 90° như lô CARLA.
  - **Ảnh AI kém ảnh CARLA:**
    - **Không có ground truth tự động:** Phải tốn công kiểm duyệt lọc ảnh hỏng và gán nhãn bounding box thủ công toàn bộ; không có sẵn instance/semantic mask, depth, LiDAR hay chỉ số `visibility` chính xác từng pixel như CARLA.
    - **Khó kiểm soát chính xác hình học & tham số vật lý:** Không thể cố định chính xác khoảng cách 10–12 m, FOV 90°, chiều cao camera 1,6 m, góc mặt trời hay sinh chuỗi frame liên tiếp nhất quán theo thời gian; tỷ lệ ảnh lỗi phải loại cao hơn (7/30 ảnh ≈ 23%).
