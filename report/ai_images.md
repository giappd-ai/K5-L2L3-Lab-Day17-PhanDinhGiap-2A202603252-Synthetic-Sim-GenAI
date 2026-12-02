# Ảnh sinh bằng AI

- Model / công cụ: **Stable Diffusion 1.5** (`stable-diffusion-v1-5/stable-diffusion-v1-5`, fp16, giấy phép CreativeML OpenRAIL-M), chạy local bằng `diffusers` 0.43.0 + torch 2.6.0 trên GPU NVIDIA GeForce RTX 3050 6GB Laptop. Scheduler DPMSolverMultistep, 30 bước, guidance 7.5, ảnh 768×432 (tỉ lệ 16:9 như dashcam). Seed cố định cho từng ảnh, ghi trong [`ai_images/provenance.json`](../ai_images/provenance.json).
- Prompt (ghi các prompt đã dùng):

  Phần chung thêm vào mọi prompt: `realistic dashcam photo, view from car windshield, wide angle, 35mm photograph, detailed, natural proportions`.
  Negative prompt: `cartoon, illustration, painting, anime, 3d render, deformed, distorted, disfigured, extra limbs, bad anatomy, mutated hands, warped wheels, duplicate, blurry, lowres, text, watermark, logo`.

  | Nhóm | Lượt | Prompt riêng | Sinh | Giữ |
  |---|---|---|---:|---:|
  | G1 Trẻ em sau xe buýt | 1 | `Vietnamese residential street, a child stepping out from behind a parked yellow bus on the right side, daytime` (phần chung đặt trước) | 8 | 0 |
  | | 2 | `a small child running across the road from behind a parked white bus, Vietnamese residential street, daytime` (phần chung đặt sau) | 10 | 6 |
  | G2 Đêm mưa, người qua đường | 1 | `Hanoi street at night, heavy rain, a pedestrian with umbrella crossing the road in front of the car, wet road reflections, street lights` | 8 | 5 |
  | G3 Ngõ hẹp ban ngày | 1 | `narrow Vietnamese alley, parked cars along the side, people walking, daytime, houses on both sides` | 8 | 1 |
  | | 2 | `several people walking in a narrow Vietnamese alley, parked cars on one side, motorbikes, daytime` | 10 | 5 |
  | G4 Sương mù | 1 | `Vietnamese road in dense fog, a bus and cars ahead, a person standing on the roadside, morning` | 8 | 0 |
  | | 2 | `a white bus and cars driving ahead on a Vietnamese road in dense fog, a man standing on the roadside, early morning` | 10 | 6 |
  | G5 Giờ tan tầm | 1 | `crowded Vietnamese city street at rush hour, buses, cars, pedestrians on the sidewalk, evening` | 8 | 4 |

  Thay đổi ở lượt 2: đưa vật thể chính (trẻ em, xe buýt, người đi bộ) lên **đầu** prompt, đặt phần phong cách ở cuối. SD 1.5 ưu tiên các từ đầu câu nên lượt 1 hầu như bỏ qua vật thể chính.

- Số ảnh sinh ra: **70** (lượt 1: 40, lượt 2: 30). Số ảnh giữ lại: **27** (G1: 6, G2: 5, G3: 6, G4: 6, G5: 4). **Loại 43 ảnh**, theo nhóm:
  - **G1 loại 12**:
    - Cả 8 ảnh lượt 1: đường trống, hoặc có xe buýt hay xe lam nhưng không có trẻ em, hoặc có trẻ em nhưng không có xe buýt.
    - 4 ảnh lượt 2: xe buýt ở xa và không có trẻ, trẻ không có xe buýt, nhìn ngang hông với trẻ quá nhỏ, đường trống.
  - **G2 loại 3**: chỉ có vệt sáng phơi sáng dài hoặc bokeh, không phân biệt được xe hay người.
  - **G3 loại 12**:
    - Lượt 1 có 7 ảnh không có người: phố trống hoặc chỉ có xe đỗ, trong đó 1 ảnh đen trắng và 1 ảnh nhìn qua gương chiếu hậu.
    - Lượt 2 có 5 ảnh nhòe vì chuyển động hoặc trùng bố cục với ảnh đã giữ.
  - **G4 loại 12**:
    - Lượt 1 có 8 ảnh chỉ có đường và sương, không có xe buýt hay người.
    - Lượt 2 có 4 ảnh: đường trống, chỉ có vệt đèn, hoặc xe buýt nhìn ngang không giống góc dashcam.
  - **G5 loại 4**:
    - 3 ảnh chụp từ trên cao hoặc flycam, không phải góc dashcam.
    - 1 ảnh (`g5_cand02`) giữ lúc đầu nhưng bỏ khi gán nhãn: góc cao và quá nhiều xe chồng lên nhau, không gán box sát được.
- Gán nhãn: **148 box** (person 46, car 86, bus 16), 34 box `occluded`, 24 box chạm mép ảnh (`truncated`). Cách làm:
  - Dùng Faster R-CNN ResNet50-FPN v2 (COCO, torchvision) gán nháp với ngưỡng điểm 0.5, bỏ box nhỏ hơn 20×20 px.
  - Ánh xạ lớp COCO: `person` → person, `car`/`truck` → car, `bus` → bus. Không gán motorcycle, bicycle.
  - Rà từng ảnh bằng mắt:
    - Xoá box trùng giữa car và bus, và box sai do ánh đèn, vệt mưa hay biển hiệu (g2_04, g2_05).
    - Đổi xe van/xe cứu thương từ bus sang car (g1_04, g2_04).
    - Thêm box bị thiếu: người đi bộ ở xa trong g1_01, phần xe buýt bị cắt ở mép trái g1_01, người lái xe máy ở g3_01, người đứng mép trái g4_06, xe nhòe tiền cảnh g5_02.
    - Bật `occluded` khi box bị vật gần hơn che trên 15% diện tích.
    - Rà lần cuối trên `out/label_ai.html`: xoá box người bên đường bị bụi cây che gần hết ở g1_01 (quá nhỏ, khó nhận ra là người).
  - Người ngồi trên xe máy gán `person`, còn xe máy thì không gán.
  - File `ai_images/boxes.xml` (CVAT 1.1, task `Day17-ai-images`) mở lại được bằng `python scripts/label_ai.py --resume ai_images/boxes.xml`.
- Lỗi thường gặp ở ảnh AI:
  - **Bỏ qua vật thể chính trong prompt**: gặp nhiều nhất. Prompt có "child", "bus", "person on roadside" nhưng ảnh chỉ có đường trống. Prompt nhiều đối tượng thì model thường chỉ vẽ một.
  - **Quan hệ không gian sai**: không bao giờ ra đúng "trẻ em bước ra **từ sau** xe buýt". Trẻ thường chạy ở giữa đường, cách xe buýt vài mét (g1_01–g1_06). Tình huống che khuất nguy hiểm mà kịch bản cần vì vậy không có.
  - **Xe biến dạng, lai kiểu**: xe buýt trông như xe van cổ hoặc xe đồ chơi (g1_02, g1_06). Biển số và chữ trên xe là ký tự vô nghĩa (g4_01). Bánh xe méo. Xe "lơ lửng" trong ảnh có motion blur.
  - **Motion blur và phơi sáng dài** ở ảnh đêm (g2_02, g2_05, g5_02): đẹp nhưng xe bị kéo thành vệt, khó gán box sát.
  - **Thiếu chi tiết Việt Nam ở G4 và G5**: đường sương mù trông như rừng nhiệt đới chung chung, G5 có ít xe máy dù đường phố Việt Nam nhiều xe máy. Ngược lại, G3 lại có rất nhiều xe máy dù prompt chỉ nói "parked cars".
  - **Góc máy không ổn định**: một số ảnh nhìn từ trên cao hoặc sát mặt đường, không giống camera gắn kính lái ở độ cao ~1,5 m.
  - **Người nhỏ và ít chi tiết**, mặt và tay dễ méo khi ở gần.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn:**
    - Bối cảnh Việt Nam thật hơn nhiều: nhà ống, dây điện chằng chịt, xe máy, vỉa hè.
    - Ánh sáng và thời tiết rất thuyết phục: mưa có hạt rơi thấy được và phản chiếu đèn trên mặt đường ướt (g2_04), sương mù dày làm mờ xe ở xa (g4_03, g4_04). CARLA không làm được điều này, vì cả lô CARLA không thấy mưa rơi.
    - Người và xe rất đa dạng: trẻ em, phụ nữ, người đi xe máy, nhiều màu áo, so với CARLA dùng cùng một người áo kaki ở cả 30 frame.
    - Không có lỗi va chạm hình học như xe buýt xuyên tường.
  - **Kém:**
    - **Không có nhãn sẵn**: phải gán tay, tốn công và có sai số, không có mask, instance id hay visibility chính xác như CARLA.
    - **Không kiểm soát được kịch bản**: không đặt được khoảng cách 10–12 m, góc xe buýt hay mức che khuất. Ca "trẻ khuất sau xe buýt" là ca quan trọng nhất nhưng model không tạo được.
    - Ảnh không nhất quán về vật lý: tỉ lệ, phối cảnh, chữ.
    - Không có chuỗi frame liên tục, không có depth hay LiDAR.
    - Kết quả phụ thuộc may rủi của seed: chỉ 27/70 ảnh (39%) dùng được.
  - **Kết luận**: ảnh AI hợp để bổ sung độ đa dạng về bối cảnh, thời tiết và ngoại hình. CARLA hợp cho các ca cần kiểm soát hình học và nhãn chính xác. Nên kết hợp hai nguồn, ví dụ dùng ảnh CARLA làm khung bố cục rồi chạy img2img hoặc ControlNet để giữ đúng vị trí vật mà vẫn có bối cảnh Việt Nam.
