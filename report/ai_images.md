# Ảnh sinh bằng AI

- **Model / công cụ:** Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`) qua
  `diffusers`, chạy trên Google Colab T4 GPU, `float16`, 768×432, `num_inference_steps=40`,
  `guidance_scale=7.5`, có `negative_prompt` chống biến dạng. Script: `scripts/colab_gen.py`
  (prompt dùng chung: `scripts/gen_prompts.py`, notebook: `ai_images/ai_images_gen.ipynb`).
  Mỗi ảnh có seed cố định ghi trong `ai_images/_raw/manifest.json` nên chạy lại vẫn ra
  đúng ảnh cũ.

- **Prompt (ghi các prompt đã dùng):** gốc lấy nguyên văn từ `SCENARIO.md`, mỗi nhóm có 5
  biến thể mô tả rõ góc nhìn dashcam, thời tiết, bố cục và tư thế người để tránh 5 ảnh giống
  nhau. `negative_prompt` chung:
  `deformed, disfigured, extra limbs, extra legs, missing legs, fused legs, mutated hands,
  bad anatomy, distorted face, deformed face, extra heads, long neck, twisted limbs, blurry,
  out of focus, low resolution, jpeg artifacts, text, watermark, signature, logo, cartoon,
  anime, illustration, painting, cgi, 3d render, fisheye, distorted perspective, cropped head,
  cropped body`

  | Nhóm | Prompt gốc (SCENARIO.md) | Biến thể dùng để sinh |
  |---|---|---|
  | G1 | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` | 5 biến thể: xe buýt vàng/đen/trắng dừng mép đường, trẻ em mặc đỏ/vàng/xanh/trắng ló ra từ sau xe, chụp qua kính xe có dashboard ở dưới |
  | G2 | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` | 5 biến thể: người có dù, nón lá, áo trắng; thêm `raindrops on the windshield`, `standing water reflecting red and white lights` |
  | G3 | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` | 5 biến thể: ngõ hẹp xe đỗ hai bên, bà cụ đi, người đội nón lá, xe máy, dây điện trên cao |
  | G4 | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` | 5 biến thể: sương trắng dày, tầm nhìn 30 m, đèn đuôi đỏ mờ, người mặc áo mưa ven đường |
  | G5 | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` | 5 biến thể: giao lộ Hà Nội, hàng xe buýt vàng, xe máy chen chúc, đám đông chờ qua đường |

- **Số ảnh sinh ra:** 25 (5 nhóm × 5 ảnh) — **Số ảnh giữ lại:** 25.
  Không loại ảnh nào vì cả 25 ảnh đều đủ rõ vật thể để gán box: độ sáng trung bình 69–137/255,
  vùng tối chiếm tối đa 47% (`g2_02`, cảnh đêm mưa), không ảnh nào quá tối để không gán nổi.

- **Lỗi thường gặp ở ảnh AI:**
  - **Bóng người méo** — chân tay thừa hoặc dính liền nhau, đặc biệt ở người xa trong nhóm
    G2/G5. Đã giảm bằng `negative_prompt` và tăng `num_inference_steps` lên 40.
  - **Người bị cắt cụt ở mép khung** — xảy ra ở G2 (người băng ngang chạm biên) và G5 (đông
    người, nhiều người bị mép ảnh cắt). Khi gán box phải đánh dấu `truncated`, và bỏ qua vật
    quá nhỏ (< 20×20 px) theo `GUIDE.md`.
  - **Bề mặt đường không có phản chiếu như ảnh thật** — nhóm G2 sinh ra đèn đỏ/đèn trắng sáng
    rực rỡ (bão hoà cao, `sat` 0.48–0.67) nhưng vệt nước trên mặt đường lại méo, có khi là
    vệt sáng đứt quãng thay vì phản chiếu kéo dài.
  - **Sương mù ở G4 quá đục** — hai ảnh (`g4_00`, `g4_04`) gần như trắng xóa, vật thể ở xa
    biến mất hoàn toàn, không gán được box nào.
  - **Không có bảng hiệu tiếng Việt** — mọi chữ trong ảnh đều là ký tự vô nghĩa kiểu
    "AI artifact". Không dùng chữ trong ảnh để gán nhãn.
  - **Xe buýt ở G1 đôi khi thành xe đò** — màu sơn và kính xe không nhất quán giữa các ảnh cùng
    nhóm, nên không dùng được nhất quán làm "một chiếc xe buýt" như trong kịch bản.

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**

  | | Ảnh CARLA | Ảnh AI |
  |---|---|---|
  | Nhãn | Có sẵn bbox, mask, `visibility` chính xác từ mô phỏng | Phải gán tay, có sai số |
  | Độ đa dạng người | Kém — 30 ảnh dùng cùng một nhân vật (aspect 0.32, `width_cv` 0.19–0.24 trùng nhau) | Hơn — mỗi ảnh một người khác nhau, có cả trẻ em, người đội nón lá, nữ, người cầm dù |
  | Mưa và đường ướt | Có thật, nhưng dao động mạnh (14–960 cột đường phản chiếu) | Nhất quán hơn về "đêm mưa" nhưng vệt phản chiếu méo, không đo được bằng pixel |
  | Ánh sáng | Đúng tâm trạng chập tối −8° nhưng 9 ảnh lại có trời xanh | Đa dạng hơn nhưng không kiểm soát được, G1/G3/G5 sáng như ban ngày |
  | Xe buýt chắn tầm nhìn | Có thật nhưng xe quá gần (chiếm 51–76% khung) | Ổn hơn về tỉ lệ, nhưng xe buýt không "chắn ngang" như S-01 mô tả |
  | Tình huống người bị che | 0/30 ảnh — `visibility` người luôn bằng 1.000 | Có (G1 trẻ em ló ra sau xe), nhưng không có số đo để chứng minh |
  | Mật độ giao thông | Khai báo 40 xe/20 người nhưng 95% bị che hoàn toàn, không thấy | Thấy được nhiều người/xe hơn ở G5, nhưng số lượng không kiểm soát được |

  Kết luận: ảnh AI bù được đúng những chỗ lô CARLA thiếu (người đa dạng, ca người bị che sau
  xe buýt, góc nhìn đa dạng hơn), nhưng không thay thế được ảnh mô phỏng vì thiếu nhãn chuẩn
  và thiếu kiểm soát thông số. Nên dùng ảnh AI cho nhóm G1–G5 như một lớp bổ sung ca hiếm, còn
  dùng CARLA cho phần lõi có nhãn.

- **Lỗi kỹ thuật đã gặp:** `scripts/label_ai.py` ban đầu ghi đường dẫn ảnh dạng tuyệt đối
  `file:///...` nên trình duyệt không tải được ảnh khi trang được phục vụ qua `http://`
  (báo "File ảnh chưa có"). Đã đổi sang đường dẫn tương đối `../ai_images/<tên>`, chạy được
  cả khi mở trực tiếp `file://` lẫn qua máy chủ `http://`.

- **Ghi chú bản quyền:** ảnh do Stable Diffusion v1.5 sinh, tuân thủ CreativeML OpenRAIL-M.
  Ảnh CARLA ghi công CARLA Simulator (CC BY), xem `data/class_pack/ATTRIBUTION.csv`.
