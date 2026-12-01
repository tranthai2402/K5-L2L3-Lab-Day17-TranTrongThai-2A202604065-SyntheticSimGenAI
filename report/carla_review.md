# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

> Các con số trong báo cáo đo trực tiếp từ `data/class_pack/road/qc/rgb/` và `labels_carla/`: độ sáng trung bình 0–255, `B-R` là lệch màu bầu trời (âm = trời nóng, dương = trời xanh), số cột đường có phản chiếu đèn (`wet`), số vệt mưa dọc, kích thước box `w×h` tính bằng px, `fill` = tỉ lệ mask lấp đầy box của xe buýt.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)
    10|
- Hiện trạng: Đèn đường vừa lên, sáng trung bình 93/255, bầu trời trên cùng trung tính (B-R = −2.7, không hồng chập tối) nhưng có 98 385 vệt mưa dọc và 885/960 cột đường lấp loáng phản chiếu → mưa thấy rõ, đường ướt. Xe buýt Fuso Rosa ở ngang đường, chiếm 579×242 px = 60% bề ngang khung, mặt đường ~8.8 m, visibility 0.986. Người đi bộ 42×128 px đứng ngay trước xe buýt, visibility 1.000 — không bị che gì. Đúng tinh thần S-01 (người trước xe buýt) nhưng sai chi tiết: xe buýt quá gần và quá bề ngang, mặt trời −8° thì không nên có bầu trời xanh trung tính.
- Nhận xét nhãn: Box xe buýt sát mask (lệch 0 px), nhưng `fill` chỉ 0.78 — 22% box rỗng do thân xe chạy xiên nên đuôi/đầu xe không lấp hết chữ nhật, đây là hộp bao theo silhouette nên vẫn hợp lệ. Người đi bộ 42×128, aspect 0.33, `width_cv` 0.21, mask có khe giữa chân ở 126/128 hàng → dáng đi bộ đúng, nhưng `visibility` 1.000 không mô tả được ca "người bị xe buýt che" mà S-01 cần. Trong ảnh có cụm đèn đuôi đỏ tại (906,237) 54×54 px kèm khối tối ~3 994 px nằm ngoài mọi instance → nhiều khả năng là một xe con chưa được gán nhãn. 11 xe + 3 người bị che hoàn toàn (bbox null) không thẻ hiện ra ảnh.
- Cần cải thiện kịch bản: Đẩy xe buýt ra 16–20 m (để bề ngang rơi về ~300 px thay vì 579 px) và đặt người ở 12–14 m để tạo chênh lệch độ sâu; khoá preset trời `sun_altitude=-8`, `cloudiness=75` để bầu trời có tông hồng đều thay vì trung tính; thêm bước kiểm tra nhãn bằng rule "mọi cụm đèn đuôi đỏ nằm ngoài instance phải được gán car".

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)
    20|
- Hiện trạng: Xe buýt sát ống kính nhất trong lô (659×271 px = 69% khung, ~8.0 m, visibility 0.938), người 48×145 px ở 6.1 m ngay trước thân xe, hoàn toàn không che. Trời hơi ấm (B-R = −11.2) nhưng sáng trung bình chỉ 85 và 715 cột đường vẫn phản chiếu. Trong ảnh có 41 vật thể trong scene graph nhưng 39 vật bị che hoàn toàn → hiệu quả chỉ còn 3 vật thấy được. Trái với S-01 vốn đòi mật độ tối đa 40 xe/20 người.
- Nhận xét nhãn: Box xe buýt chính xác, nhưng `fill` 0.76 và cột đuôi phải trống 0.54 → silhouette thân xe nghiêng, box hợp lý. Người đi bộ aspect 0.33, `width_cv` 0.23, khe chân 144/145 hàng → vẫn là *cùng một* dáng đi bộ như 0043cbf5, không có đa dạng. Phía trái khung có hai khối tối lớn (blob 8 422 px tại (0,220) và 11 702 px tại (35,220)) kèm đèn đuôi đỏ → hai xe con đứng bên trái đều **không có nhãn**, đây là thiếu nhãn rõ ràng chứ không phải xe bị che.
- Cần cải thiện kịch bản: Giảm mật độ khai báo từ 40 xe/20 người xuống 10–15 xe/5–8 người trong bán kính 60 m quanh xe, rồi đặt camera vào *giữa* làn xe để thấy được vài chiếc xe chứ không phải đứng sau một xe buýt che gần hết; thêm 2–3 xe đứng chéo ở góc trái/phải để lấp khoảng trống "trống trơn" và tạo tiền đề cho nhãn `car`.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)
    30|
- Hiện trạng: Ảnh sáng nhất phần đầu lô (95.6) nhưng bầu trời lại *xanh* (B-R = +3.0) trong khi kịch bản là chập tối −8° — đây là mây trời xanh lúc hoàng hôn, không khớp S-01. Mưa rõ (98 964 vệt, 852 cột đường phản chiếu, 5 cụm đèn). Xe buýt 569×240 px (~8.8 m, visibility 0.987), người 40×120 px ở 7.4 m, visibility 1.000. Cảnh gần như trống: chỉ 7 vật thể trong scene, 5 xe bị che hoàn toàn.
- Nhận xét nhãn: Box xe buýt sát mask, `fill` 0.78. Người 40×120 px nhỏ nhất kiểu chuẩn và lại trùng aspect 0.33 / `width_cv` 0.24 — xác nhận lô chỉ dùng *một* người đi bộ duy nhất. Không có lỗi hộp–mask, không có vật thấy mà thiếu nhãn, nhưng cũng không có nhãn nào đủ nhỏ để lọc → ảnh này không dạy được gì về ngưỡng lọc và không có ca che khuất nào.
- Cần cải thiện kịch bản: Chỉnh lại preset thời tiết cho toàn bộ lô để bầu trời luôn hồng ở −8° (giảm `cloudiness` xuống ~40 để thấy mặt trời lặn, tăng `sun_azimuth` ổn định); thêm biến thể góc chiếu cho xe buýt (xoay 20–40° so với vuông góc) để không phải ảnh nào cũng có xe buýt nằm ngang đúng khung; yêu cầu mỗi ảnh có ít nhất 1 vật thể ở ngưỡng lọc để luyện được nhánh "quá nhỏ thì bỏ".

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)
    40|
- Hiện trạng: Tối hơn (69.5), trời nóng (B-R = −10.2), 60 784 vệt mưa, 569 cột đường phản chiếu → vẫn là đêm mưa. Xe buýt 533×230 px ở 8.7 m nhưng visibility chỉ 0.926 (thấp nhất trong nhóm sáng) và người 44×123 px ở 8.0 m, visibility 1.000. Có thêm một xe con 129×39 px ở 18.3 m bên phải, visibility 1.000 — hiếm vì đây là một trong ba ảnh có xe con thật sự nhìn thấy được.
- Nhận xét nhãn: Ba hộp đều sát mask, class-map khớp instance-map, không có id nào trong PNG mà thiếu ở `objects.json`. Nhưng xe con bên phải là 129×39 px, tức chỉ ~39 px cao và nằm ngay sát đường chân trời — đây là một xe ở xa, và độ chặt của hộp thì tốt nhưng kích thước quá nhỏ để dạy detector. Ngược lại, khối tối 8 549 px kèm đèn đỏ tại (11,218) ở bên trái lại **không được gán** → thiếu nhãn rõ ràng.
- Cần cải thiện kịch bản: Hạ FOV ngang từ 90° xuống 70–75° để ảnh bớt méo ở rìa và vật ở 18 m không bị ép xuống còn 39 px cao; kéo xe con "xe khác phía trước" vào 12–14 m để cao hơn ~70–90 px; bổ sung 1 xe đang đậu ở góc trái khung để phần bị bỏ nhãn kia có nhãn đi kèm.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)
    50|
- Hiện trạng: Xe buýt gần nhất và to nhất lô (713×316 px = 74% khung, ~6.7 m, visibility 0.987) — chiếm gần hết khung nhìn. Người 46×156 px ở 5.7 m, cao nhất nhóm gần, visibility 1.000, đứng trước xe buýt. Bầu trời sáng 73.1 ở 60 hàng trên cùng (B-R = −1.1) và **không có bóng đèn đường nào** (0 cụm), đường 896 cột vẫn phản chiếu nên mưa mạnh. S-01 yêu cầu đêm, ảnh này sáng như chiều.
- Nhận xét nhãn: Xe con id4 có hộp 77×5 px, visibility 0.012, chỉ 55 px nhìn thấy — đây là một sợi dải 5 px cao lấp ló sau bánh xe buýt. Về mặt kỹ thuật nhãn đúng (hộp bám phần nhìn thấy, visibility thấp báo đúng mức che), nhưng là nhiợu: nên lọc theo `min_area_px²` và `min_visible` chứ không nên đưa vào tập train. Người đi bộ aspect 0.29, `width_cv` 0.20 — vẫn trùng dáng. Cụm đèn đỏ 487 px tại (698,215) nằm ngoài instance → nghi vấn thiếu nhãn `car` bên phải.
- Cần cải thiện kịch bản: Kéo xe buýt lùi (mục tiêu ≤ 45% bề ngang khung) vì ở 74% người đi bộ và xe đều bị ép sát mép khung, không còn ngữ cảnh đường; bật `street_lights` bật (hiện tại không có đèn đường ở ảnh này) để "đêm mưa" có nguồn sáng nhân tạo; đặt ngưỡng lọc `min_area_px2` ~ 400 px² để loại đúng dải 5 px như xe id4.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)
    60|
- Hiện trạng: Tối (71.5), trời xanh nhạt (B-R = +2.7) — không phải chập tối. Mưa vẫn dày (88 042 vệt) nhưng đường gần như **không phản chiếu**: chỉ 106/960 cột sáng, 0 cụm đèn, vùng đường dưới cùng trung bình 76.2 và hàng 480–539 chỉ 80–83. Trông như mưa trong bóng tối chứ không phải mưa đêm đèn đường. Xe buýt 628×255 px (~7.9 m), người 44×138 px ở 6.4 m, visibility 1.000.
- Nhận xét nhãn: Box sát mask, không lỗi kỹ thuật, nhưng lượng vật thể thấy được chỉ 2 và 10 vật bị che hoàn toàn. Điểm đáng chú ý: người đi bộ 44×138 px vẫn hoàn toàn không che, đúng kiểu lặp lại của cả lô — không có ca nào để học cách gán người bị che. Cũng không có vật thấy mà thiếu nhãn.
- Cần cải thiện kịch bản: Bật `wetness`/`puddle` và `street_lights` (mục tiêu ≥ 600 cột phản chiếu như 0043cbf5) để cảnh mưa đọc được; thêm một người đứng phía *sau* xe buýt để sinh ca `visibility` 0.2–0.6; giảm mật độ ẩn (10 xe bị che hoàn toàn) bằng cách đặt xe chạy trong 20–40 m thay vì đứng sát camera.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)
    70|
- Hiện trạng: Ảnh nhiều vật thể nhất đầu lô: 4 vật được gán. Xe buýt 554×228 px (~8.7 m, visibility 0.986), người 38×119 px ở 7.4 m trước xe buýt, một xe con 207×71 px bám sát mép trái (~9.6 m, visibility 0.935) và một xe con 82×18 px lấp ló sau xe buýt (visibility 0.183). Trời tối nhất phần trên (48.8) với 6 cụm đèn, đường 866 cột phản chiếu — mưa đêm khá đúng S-01.
- Nhận xét nhãn: Hộp 4 vật đều khớp mask. Xe con 82×18 px (visibility 0.183, 885 px) là ca "vật bị che nhiều" đúng ý nghĩa S-01 nhưng 18 px cao thì quá nhỏ để học — nên **giữ làm ca che khuất mẫu** chứ không nên đưa vào tập train. Người 38×119 px là nhỏ nhất nên vẫn giữ được (≈2 244 px). Xe con bám mép trái bị cắt cụt bởi khung (x=0) — hộp chạm mép ảnh, cần đánh dấu `iscrowd`/truncated. Bên phải khung có khối xe tối 13 922 px kèm đèn đỏ tại (880,165) nhưng **không có nhãn**.
- Cần cải thiện kịch bản: Giữ nguyên cấu hình xe buýt để có ca che khuất thật sự, nhưng hạ người đi bộ xuống 9–10 m để 38 px không biến thành 30 px; chỉnh lại vị trí camera lệch sang phải ~1 m để xe con bị cắt ở mép trái được thấy trọn vẹn; thêm xe đang chạy ở làn bên phải để vùng (775–960) có nhãn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)
    80|
- Hiện trạng: Bầu trời sáng nhất lô ở 60 hàng trên (104.3) với tông cam mạnh (B-R = −20.8) và **22 cụm đèn** — trông như hoàng hôn sớm chứ không phải −8°. Độ sáng chung 98.2, cao thứ ba. Xe buýt 606×260 px (~7.6 m, visibility 0.986), người 49×138 px ở 6.4 m, visibility 1.000. Bên trái khung có một cụm đèn đuôi đỏ lớn 59×73 px tại (122,205) đi kèm khối tối 21 347 px.
- Nhận xét nhãn: Khối tối 21 347 px kèm đèn đỏ ở mép trái là **một chiếc xe hoàn chỉnh không được gán nhãn** — lỗi thiếu nhãn lớn nhất lô, không phải vật thể bị che. Ngược lại xe con id2 có hộp 38×9 px, visibility 0.031, 185 px nhìn thấy: một sợi 9 px cao lấp ló sau xe buýt, đúng mô tả "bị che gần hết" nhưng nhỏ đến mức không dùng được. Người 49×138 px aspect 0.36 — hơi to hơn chuẩn nhưng vẫn là cùng dáng.
- Cần cải thiện kịch bản: Giảm số đèn đèn đường về 4–6 và dùng đèn ấm để cảm giác chập tối thật sự; dời xe buýt sang 15–18 m vì ở 7.6 m nó chiếm 63% khung và đè mất khối xe bên trái; thêm bước tự động trong pipeline: phát hiện cụm đèn đỏ > 150 px không nằm trong instance nào → báo thiếu nhãn.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)
    90|
- Hiện trạng: Ảnh sáng và khô nhất: 100.3, B-R = −2.4 (bầu trời xám trung tính), 101 877 vệt mưa nhưng 953 cột đường phản chiếu và 5 cụm đèn. Xe buýt 614×275 px (~7.7 m, visibility 0.988), người 43×133 px ở 6.6 m, visibility 1.000. Nền trời không có hồng → không đọc được "chập tối", đọc như sương mù ban ngày hơn là đêm mưa.
- Nhận xét nhãn: Hộp xe buýt và người đều sát mask, `fill` 0.75 — cột đuôi phải trống 0.57 do thân xe chạy xiên, vẫn hợp lệ. Bên phải khung có khối tối 4 819 px kèm vệt đèn đỏ dài 31×98 px tại (929,186) → một phương tiện dọc mép phải **không có nhãn**. Vật thể thấy được chỉ 2, còn 2 xe + 4 người bị che hoàn toàn. Người đi bộ aspect 0.32, `width_cv` 0.20 — trùng hoàn toàn dáng chuẩn.
- Cần cải thiện kịch bản: Đặt `fog_density` ~ 25–35 để cảnh có chiều sâu hơn thay vì phẳng, và giảm `cloudiness` xuống 50 để lộ dải hồng ở đường chân trời cho đúng chập tối; thêm xe đứng ở góc phải trong khoảng 20–30 m để vùng (900–960) không trống; dời camera sang phải 0.5–1 m để bớt cắt vật ở mép.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)
   100|
- Hiện trạng: Tối (68.0) nhưng bầu trời lại xanh (B-R = +3.8) và chỉ 1 cụm đèn, đường 429 cột phản chiếu — trông như đêm nhiều sương chứ không phải đêm mưa. Xe buýt 604×255 px (~8.1 m, visibility 0.980), người 45×129 px ở 6.8 m, visibility 1.000. Cảnh gần như trống: 5 vật thể, 3 bị che hoàn toàn.
- Nhận xét nhãn: Hộp sát mask hoàn toàn, không thiếu nhãn, không có vật quá nhỏ. Nhưng đây là ví dụ rõ nhất cho thấy lô chỉ có **một** mẫu người đi bộ: 45×129 px, aspect 0.35, `width_cv` 0.21 — giống 0043cbf5 (42×128) và 097fbf54 (48×145) chỉ khác khoảng cách. Cả 30 ảnh đều không có ca "người bị xe buýt che nửa người" như S-01 mô tả.
- Cần cải thiện kịch bản: Thay một preset thời tiết cố định cho toàn lô thay vì random theo frame (đây là nguyên nhân B-R dao động −48 → +4.7); bắt buộc có tối thiểu 8–10 ảnh trong lô có người đi bộ **sau** xe buýt với visibility 0.3–0.7 để đủ dữ liệu cho lớp `person` bị che; thêm biến thể người đứng yên và người mang vật.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)
   110|
- Hiện trạng: Trung bình (85.3), bầu trời trung tính (B-R = −0.5), 72 959 vệt mưa, 861 cột đường phản chiếu, 3 cụm đèn. Xe buýt 544×239 px (~8.6 m, visibility 0.989), người 38×115 px ở 7.7 m — người nhỏ nhất trong nhóm có xe buýt rõ, visibility 1.000. Chỉ 3 vật thể trong scene graph (1 xe bị che hoàn toàn).
- Nhận xét nhãn: Về nhãn gần như không có gì để sửa: hộp sát mask, `fill` 0.77, class-map khớp instance-map, không thiếu id. Nhưng chính vì quá sạch nên ảnh không đóng góp cho bài toán lọc: không có vật nào quá nhỏ, không có vật nào bị che một phần, không có vật thấy mà thiếu nhãn. Người 38×115 px (2 112 px) là ứng viên giữ; 1 xe ẩn có thể bỏ qua.
- Cần cải thiện kịch bản: Kéo xe buýt ra 14–18 m để giữ được cả người (≥ 50 px cao) lẫn xe buýt trong một khung; thêm một xe con chạy cùng chiều ở 25–30 m để có nhãn `car` thật sự thay vì toàn xe bị che; bật lại đèn đường và giữ `rain=42` cố định để ảnh này không lệch sang nhóm "trời xanh".

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)
   120|
- Hiện trạng: Ảnh "đầy" nhất về bề ngang: xe buýt 680×302 px = 71% khung (~7.2 m, visibility 0.978), người 52×146 px ở 6.2 m, visibility 1.000. Mưa mạnh nhất lô: 108 310 vệt, 893 cột phản chiếu. Bầu trời ấm (B-R = −9.7), sáng 100.1. Scene graph có 36 vật thể nhưng 34 bị che hoàn toàn — mật độ khai báo cao, mật độ nhìn thấy bằng 0.
- Nhận xét nhãn: Người 52×146 px là người rộng nhất lô (aspect 0.36) nhưng vẫn `width_cv` 0.21 — cùng dáng, chỉ gần hơn. Xe buýt `fill` 0.74 (thấp nhất nhóm sáng) và cột đuôi phải trống 0.57, hộp 680 px rộng nhưng chỉ 629 px là "thân" — box hơi dư về phía đuôi xe. Không có vật thấy mà thiếu nhãn, không có vật quá nhỏ.
- Cần cải thiện kịch bản: Dùng FOV ngang 75° thay cho 90° để ở 7.2 m xe buýt không chiếm 71% khung; đưa xe buýt về 14–16 m; giảm `max_vehicles` xuống 12 và `max_walkers` xuống 6 rồi tập trung chúng quanh xe để tạo "xe buýt chắn ngang tầm nhìn" thật sự thay vì 34 vật ẩn không đóng góp.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)
   130|
- Hiện trạng: Tối vừa (72.4), trời ấm (B-R = −9.7), 63 792 vệt mưa, 472 cột đường phản chiếu, 4 cụm đèn. Xe buýt 533×216 px (~9.3 m, visibility 0.989) — xa nhất theo góc chân và nhỏ nhất theo chiều cao. Người 36×113 px ở 7.2 m, visibility 1.000. Có hai xe con lấp ló sau xe buýt (80×6 px vis 0.028 và 23×29 px vis 0.265) — đây là ảnh hiếm có nhiều tầng che khuất, đúng tinh thần S-01.
- Nhận xét nhãn: Hai xe con sau xe buýt là ca che khuất thật nhưng cả hai đều quá nhỏ để train (6 px và 29 px). Người 36×113 px (2 009 px) là nhỏ nhất lô nhưng vẫn giữ được ở ngưỡng 400 px². Vấn đề nhãn đáng chú ý: `visibility` của các xe này (0.028, 0.265) là giá trị *đã bị che*, trong khi khi đo lại trên mask thì toàn bộ pixel mask đều là pixel nhìn thấy — cần ghi rõ trong README rằng `visibility` = pixel nhìn thấy / pixel toàn bộ vật thể, nếu không sẽ tưởng là sai. Không có vật thấy mà thiếu nhãn.
- Cần cải thiện kịch bản: Giữ cấu hình "xe buýt đè lên xe khác" vì đây là ca đáng giữ; nhưng chuyển các xe bị che từ 6 m/8 m ra 11–13 m để phần lấp ló cao hơn 25–40 px; thêm 1 người đi bộ thứ hai đứng sau xe buýt để bổ sung ca "người + xe" cùng bị che.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)
   140|
- Hiện trạng: Bầu trời tối nhất lô (51.0 trên 60 hàng) và tổng độ sáng 72.3 — đây là ảnh đêm đúng nghĩa nhất. Mưa 76 580 vệt, 710 cột đường phản chiếu. Xe buýt 615×263 px (~7.5 m, visibility 0.987), người 48×140 px ở 6.3 m, visibility 1.000, và một xe con 181×59 px bên phải ở 12.4 m với visibility 0.968 — xe con thật, sáng, gần như không che.
- Nhận xét nhãn: Ba hộp đều sát mask và cả ba đều đáng giữ (xe con 181×59 px là mẫu `car` tốt nhất lô). Điểm thiếu nhãn rõ nhất: khối tối 12 573 px kèm vệt đèn đỏ 7×54 px tại (53,204) ở mép trái → một phương tiện đứng bên trái **không được gán**. Người 48×140 px aspect 0.34, `width_cv` 0.23 — trùng dáng chuẩn.
- Cần cải thiện kịch bản: Giữ nguyên preset tối của ảnh này làm chuẩn cho toàn lô; bù lại bằng `street_lights` bật để tạo điểm sáng nhân tạo; lùi xe buýt xuống 14–17 m và thêm xe con ở mép trái trong 12–18 m để lấp vùng (0–120) đang bị bỏ nhãn.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)
   150|
- Hiện trạng: Scene graph đông nhất lô — 43 vật thể (30 xe + 11 người ẩn) — nhưng chỉ 2 vật thấy được: xe buýt 564×230 px (~8.7 m, visibility 0.981) và người 38×122 px ở 7.2 m. Mưa 65 814 vệt, 666 cột phản chiếu, trời ấm (B-R = −7.8). Ảnh này cho thấy rõ mâu thuẫn cốt lõi của S-01: mật độ 40 xe/20 người bị khai báo nhưng không thấy được vì xe buýt chắn ngang.
- Nhận xét nhãn: Hộp sát mask, không lỗi. Nhưng 41/43 vật thể có `bbox_xywh = null` — nếu đưa vào tập train thì 95% nhãn là "không có gì", tỉ lệ dương rất thấp. Bên trái khung có khối tối 11 961 px kèm đèn đỏ tại (80,219) → nhiều khả năng là xe, lại **không có nhãn**. Người 38×122 px `width_cv` 0.24 (cao nhất nhóm) nhưng vẫn là cùng dáng.
- Cần cải thiện kịch bản: Giảm mật độ khai báo xuống 12–18 vật và trải chúng theo bán kính 25–60 m theo chiều dọc đường để phần lớn *thấy được*; đưa camera vào làn trái để xe buýt chắn ngang ở góc phải thay vì giữa khung, nhờ vậy còn quan sát được đường phía trước và xe buýt không nuốt 100% tầm nhìn.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)
   160|
- Hiện trạng: Một trong hai ảnh có **hai người**: người chính 48×145 px (~6.1 m) trước xe buýt, và người thứ hai id7 53×187 px (rộng 53, cao 187) đứng sát mép phải ở 5.1 m, cao hơn và to hơn hẳn — có thể là người đứng gần camera hoặc là mô hình khác. Xe buýt 629×271 px (~7.3 m, visibility 0.978). Mưa 79 046 vệt, 914 cột đường phản chiếu, trời 51.6 ở trên cùng (B-R = −4.7) → đêm khá tối.
- Nhận xét nhãn: Người id7 có `width_cv` 0.32 (cao nhất) và 175/187 hàng có khe → dáng khác hẳn người id3 (`width_cv` 0.21), nên đây là asset người khác, đáng giữ. Nhưng cả hai đều visibility 1.000: **không ai bị xe buýt che**, dù S-01 nói "ở một số frame có thêm người khuất sau xe buýt" — người id7 đứng bên *cạnh* xe buýt chứ không phải sau. Vùng phải (719–960) có khối tối 28 514 px kèm nhiều vệt đèn đỏ nhưng không có nhãn.
- Cần cải thiện kịch bản: Di chuyển người id7 sang bị xe buýt che một phần (đặt cách thân xe ~1 m và lùi về sau) để có visibility 0.4–0.7, đúng tình huống "trẻ em / người thứ hai ló ra từ sau xe"; giữ lại người id3 làm nhóm tham chiếu; bổ sung nhãn cho vùng đèn ở góc phải.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)
   170|
- Hiện trạng: Giống 1351ff43 về mặt cấu trúc: chỉ 3 vật thể (1 xe ẩn), 2 vật thấy được. Xe buýt 656×298 px (~7.0 m, visibility 0.984), người 53×148 px ở 6.0 m, visibility 1.000. Bầu trời xanh nhạt (B-R = +2.2) trong khi S-01 là chập tối. Mưa 75 764 vệt và 906 cột đường phản chiếu → mưa thấy rõ nhưng trời sai màu.
- Nhận xét nhãn: Người 53×148 px là một trong những người rộng nhất lô, `width_cv` 0.22, khe chân 147/148 hàng → vẫn dáng chuẩn. Xe buýt `fill` 0.75, hộp 656 px nhưng thân xe chỉ 603 px. Không thiếu nhãn, không có vật quá nhỏ. Hai ảnh này (1351ff43, 8ebd5b5d) có RMSE 21.5 giữa cùng dải mép phải → nền lặp rõ.
- Cần cải thiện kịch bản: Bổ sung nhiều điểm spawn và nhiều town (Town01/02/05 xen kẽ Town03) để phá nền lặp; sửa preset trời để không còn bầu trời xanh ở chế độ −8°; thêm 2–3 xe đỗ dọc mép đường để tạo tương phản với một chiếc xe buýt duy nhất.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)
   180|
- Hiện trạng: Xe buýt rộng nhất lô: 726×292 px = **76% bề ngang khung** (~6.9 m, visibility 0.986) — gần như không còn đường nào để nhìn thấy. Người 52×163 px cao nhất lô ở 5.4 m, visibility 1.000. Mưa 80 247 vệt, **960/960 cột đường phản chiếu** (mặt đường ướt hoàn toàn), trời ấm (B-R = −4.2). 14 xe + 12 người ẩn.
- Nhận xét nhãn: `fill` 0.80, hộp xe buýt có 58 px dư bên phải do thân xe xiên. Người 52×163 px là mẫu rõ nhất để train `person` (4 290 px) — giữ. Vùng bên phải có khối tối 25 107 px kèm đèn đỏ tại (852,220) nhưng **không có nhãn**. Cảnh không có ca che khuất nào dù độ che của xe buýt là 0.014.
- Cần cải thiện kịch bản: Giảm FOV ngang xuống 70–75° và lùi xe buýt ra 15–18 m để bề ngang rơi về 45–50% khung, nhờ đó mới thấy được đường phía trước như S-01 mong đợi; thêm xe ở góc phải trong 12–20 m để lấp vùng 755–960; thêm một người đi bộ đứng sau xe buýt để tạo ca che khuất thật.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)
   190|
- Hiện trạng: Ảnh khá tối (71.1) với bầu trời xanh (B-R = +4.2) và **chỉ 239 cột đường phản chiếu** — mưa có (89 734 vệt) nhưng mặt đường gần như khô, không đọc được "đêm mưa". Xe buýt 582×237 px (~8.6 m, visibility 0.988), người 27×126 px ở 7.0 m, visibility 1.000.
- Nhận xét nhãn: Người 27×126 px là **hẹp nhất lô** (aspect 0.21, `width_cv` 0.15 — thấp nhất, tức silhouette gần như một thanh dọc). Đây là người đi bộ nhìn *nghiêng/xiên*, không phải người đang băng ngang đường như S-01 đòi: một người đi ngang qua đường phía trước xe buýt phải có bề rộng ngang tương đối ổn định. Với 2 306 px thì vẫn vượt ngưỡng 400 px² nên **giữ**, nhưng đây là nhãn lẻ 1 ảnh và cần kiểm chứng lại hướng đi. Không có vật thấy mà thiếu nhãn.
- Cần cải thiện kịch bản: Ràng buộc hướng đi của người đi bộ vuông góc với trục đường (yaw ≈ 90°) để đảm bảo dáng ngang; tăng `wetness` và bật đèn đường để vùng đường có phản chiếu ≥ 600 cột; thay thế nhân vật này bằng một người đi ngang điển hình hơn và để ảnh này làm ca "người ở xa".

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)
   200|
- Hiện trạng: Bầu trời hồng mạnh nhất nhóm sáng (B-R = −24.4, 81.6 ở 60 hàng trên), đường 793 cột phản chiếu, 6 cụm đèn, mưa 86 285 vệt. Xe buýt 594×258 px (~8.2 m, visibility 0.986), người 41×128 px ở 7.0 m, visibility 1.000. Vùng bên phải (816–957) dày đặc đèn đỏ — một hàng phương tiện đứng sát mép phải.
- Nhận xét nhãn: Vùng phải có khối tối 96 120 px và hàng chục cụm đèn đỏ rời rạc (mỗi cụm 50–300 px) nhưng **không có instance nào** ở đó → thiếu nhãn diện rộng, cả xe lẫn có thể là biển/đèn giao thông. Hộp xe buýt sát mask, người 41×128 px `width_cv` 0.23 — dáng chuẩn. 9 xe + 5 người ẩn.
- Cần cải thiện kịch bản: Ảnh này cho thấy camera đang hướng vào một hàng xe đỗ bên phải trong khi xe buýt ở giữa — nên điều chỉnh yaw của camera để xe buýt nằm ở 1/3 khung và hàng xe phải chỉ chiếm 1/4, vừa giảm tải nhãn vừa cho cảnh đúng tỉ lệ; bổ sung nhãn `car` cho các cụm đèn đỏ đã nêu; đưa 2–3 xe đó vào khoảng 15–25 m để chúng đủ lớn để gán box chuẩn.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)
   210|
- Hiện trạng: Gần như sáng nhất nhóm (92.4) với bầu trời xanh nhạt (B-R = +1.9) — lại không phải chập tối. Mưa 101 247 vệt, 960/960 cột đường phản chiếu. Xe buýt 687×271 px = 72% khung (~7.4 m, visibility 0.985), người 54×154 px — **lớn nhất lô** — ở 5.7 m, visibility 1.000.
- Nhận xét nhãn: Có đủ 4 vật: người chính, xe con bên trái 129×77 px (visibility 0.580, 6 502 px — bị che một phần bởi xe buýt, mẫu `car` có giá trị nhất lô), và xe con id2 chỉ 6×2 px, 9 px nhìn thấy, visibility 0.001 — **phải lọc**, là nhiễu từ bóng đèn hậu. Người 54×154 px `width_cv` 0.19 (thấp nhất) → dáng chuẩn nhưng không có biến thể. Bên phải không có vật nào khác; 1 xe ẩn.
- Cần cải thiện kịch bản: Giữ xe con bị che một phần ở góc trái như một "mẫu vàng" của ca che khuất; đặt `min_visible` ~ 0.15 và `min_area_px2` ~ 400 để loại đúng xe 6×2 px mà vẫn giữ xe 129×77 px; giảm FOV ngang để xe buýt 72% khung không còn nuốt tầm nhìn.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)
   220|
- Hiện trạng: Ảnh "tương phản" nhất lô: bầu trời hồng (B-R = −19.4, 81.6) nhưng vùng đường dưới rất tối (53.8) và chỉ 280 cột phản chiếu, độ sáng chung 67.8. 12 cụm đèn. Xe buýt 552×249 px (~8.0 m) nhưng **visibility chỉ 0.862** — thấp thứ hai trong lô, nghĩa là xe buýt bị che đáng kể. Người 44×137 px ở 6.5 m, visibility 1.000.
- Nhận xét nhãn: Xe buýt bị che nhưng mask vẫn liền (fill 0.79) và `visibility` 0.862 cho thấy phần bị che nằm ngoài khung ảnh hoặc phía sau — không phải lỗi mask. Người đi bộ lại hoàn toàn không che. Vậy ca che khuất trong ảnh này là *xe buýt bị che*, không phải *người bị xe buýt che* — ngược với điều S-01 cần. Vùng dưới khung tối (hàng 480–539 chỉ 46–54) và không có nhãn nào ở đó.
- Cần cải thiện kịch bản: Giữ kiểu chiếu ngược sáng này nhưng hạ mức che của xe buýt về ≥ 0.95 (lùi thêm 1–2 m) và thay vào đó cho *người* bị che; bật đèn đường dọc đường để vùng đường dưới không bị tối đen và có nhãn/ánh sáng nhất quán; tăng `wetness` để 280 cột phản chiếu lên ≥ 600.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)
   230|
- Hiện trạng: **Sáng nhất toàn lô**: 110.4, bầu trời 93.2 với tông cam đậm nhất (B-R = −48.1), 13 480 px bão hoà màu tươi (đèn đường/đèn xe), 960/960 cột đường phản chiếu, mưa 96 312 vệt. Xe buýt 683×282 px = 71% khung (~7.2 m, visibility 0.984), người 49×153 px ở 5.8 m, visibility 1.000. Về mặt "đêm mưa" đây là ảnh sáng trưng, gần như giờ vàng sớm.
- Nhận xét nhãn: Nhãn sạch: 3 vật thể, hộp sát mask, không thiếu, không quá nhỏ. Bên trái khung có khối tối 22 925 px kèm đèn đỏ tại (17,205) → phương tiện bị cắt cụt ở mép trái, **không có nhãn**. Người 49×153 px `width_cv` 0.19, aspect 0.32 — dáng chuẩn.
- Cần cải thiện kịch bản: Hạ `sun_altitude` xuống −12° và giảm `exposure` để ảnh này về mức trung bình 85–95 giống các ảnh khác; giảm bão hoà đèn (`bloom`) vì 13 480 px bão hoà làm mất chi tiết vật thể và khó gán nhãn; thêm nhãn cho vùng mép trái đang bị cắt.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)
   240|
- Hiện trạng: Ảnh tối nhất nhóm sáng và là ca che khuất mạnh nhất lô: độ sáng chung 49.1, vùng đường dưới chỉ 24.3 (hàng 420–539 là 19) — gần như đen, mưa không nhìn thấy dù có 86 284 vệt và 191 cột phản chiếu. 15 cụm đèn, trời hồng (B-R = −17.6). Xe buýt 628×274 px (~7.2 m) với **visibility 0.660 — thấp nhất lô**, người 53×150 px ở 5.9 m, visibility 1.000.
- Nhận xét nhãn: Đây là ảnh có **lỗi nhãn rõ ràng nhất**: mask xe buýt chỉ tồn tại ở các cột x = 218–303 và 549–845, với một dải trống hoàn toàn rộng ~240 px (x ≈ 309–548) nằm giữa bbox (`fill` chỉ 0.52). Trong dải trống đó không có instance nào (chỉ id 0 và id 3 = người) và độ sáng 26.3, tức là **một vật thể lớn đã che xe buýt nhưng không được gán nhãn** — đây là lý do `visibility` xe buýt tụt xuống 0.66. Ngoài ra mặt đường tối đen không có nhãn đường nào.
- Cần cải thiện kịch bản: Sửa lỗi nhãn trước: gán instance cho vật che xe buýt ở dải x = 309–548 và tách mask xe buýt theo đúng phần nhìn thấy; bật đèn đường/đèn pha để mặt đường không xuống 19–24/255; giảm `cloudiness` và tăng `sun_altitude` lên −5° cho ảnh này nếu giữ vai trò "đêm sâu" thì phải tăng đèn nhân tạo tương ứng; đặt `visibility` mục tiêu cho xe buýt trong khoảng 0.85–0.95 thay vì 0.66 để giữ mức che có kiểm soát.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)
   250|
- Hiện trạng: Tối thứ hai (40.0) và **không có hiệu ứng mưa nào đọc được**: 0 cụm đèn, chỉ 14/960 cột đường phản chiếu, mặt đường 37.2 và p95 chỉ 82; 50 517 vệt mưa là nhiễu nền. Trời xanh (B-R = +4.7). Xe buýt 547×248 px (~8.6 m, visibility 0.987), người 33×117 px ở 7.6 m, visibility 1.000.
- Nhận xét nhãn: Hai xe con ở đây là ví dụ rõ cho ngưỡng lọc: id2 chỉ 3×3 px / 7 px nhìn thấy / visibility 0.002 → **bắt buộc lọc**; id6 57×36 px với visibility 0.457 là ca bị che một phần đáng giữ. Người 33×117 px (2 154 px) thì giữ được. Nhưng vấn đề lớn nhất là *chất lượng ảnh*: ở 40/255 với p95 = 82, gần như không phân biệt được vật thể, nên nhãn dù đúng cũng khó dùng để train detector.
- Cần cải thiện kịch bản: Loại ảnh này khỏi tập train hoặc render lại với `exposure` cao hơn và bật đèn đường (mục tiêu mean ≥ 70, p95 ≥ 130); đặt ngưỡng `min_area_px2` = 400 và `min_visible` = 0.05 để loại chính xác xe 3×3 px; bật `wetness` + `puddle` để đường có phản chiếu.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)
   260|
- Hiện trạng: Trời hồng đậm (B-R = −25.2, 78.8 ở trên cùng), mưa 93 231 vệt, 722 cột đường phản chiếu, 7 cụm đèn. Xe buýt 654×279 px (~7.4 m, visibility 0.987), người 48×146 px ở 6.0 m, visibility 1.000. Xe con id4 chỉ 9×4 px.
- Nhận xét nhãn: Xe id4 là case đặc biệt: **visibility = 1.000 nhưng chỉ 27 px nhìn thấy** — nghĩa là nó không bị che, chỉ là rất xa và rất nhỏ. Đây là bằng chứng rõ ràng rằng `visibility` không dùng để đánh giá "đủ lớn để train"; phải dùng `min_area_px2` mới loại được (9×4 = 36 px < 400). Hộp nằm ở (113,230) rất gần đường chân trời nên trông như một vệt sáng, dễ gán nhầm. Còn lại hộp xe buýt và người đều sát mask, không thiếu nhãn.
- Cần cải thiện kịch bản: Đặt xe con "một xe con phía trước" vào 12–15 m để cao hơn 60–80 px thay vì 4 px; bổ sung tiêu chí lọc theo chiều cao box (≥ 12 px) bên cạnh diện tích, vì xe 9×4 có diện tích 36 px² cũng lọt dưới ngưỡng diện tích nếu đặt quá thấp; giữ bầu trời hồng của ảnh này làm chuẩn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)
   270|
- Hiện trạng: **Tối nhất toàn lô**: 30.7, bầu trời 40.5, mặt đường 23.2, p95 chỉ 90, 0 cụm đèn, 33 cột phản chiếu, và chỉ 37 158 vệt mưa — trông như đêm tối không mưa. Xe buýt 492×243 px (~8.2 m) với **visibility 0.797**, người 29×131 px ở 6.8 m, visibility 1.000.
- Nhận xét nhãn: Người 29×131 px là **hẹp nhất lô** cùng 9aa52ae6 (aspect 0.22, `width_cv` 0.17) → cùng kiểu nhân vật nhìn nghiêng, dáng dẹt; 2 601 px thì vẫn giữ được nhưng cần rà lại hướng đi. Xe buýt `fill` 0.78 và cột đuôi phải trống 0.67 — hộp 492 px nhưng thân chỉ 444 px, đuôi xe vắng mặt, nên box hơi dư. Không có vật thấy mà thiếu nhãn.
- Cần cải thiện kịch bản: Tăng `exposure` để mean ≥ 70 và p95 ≥ 130 cho ảnh này (đây là ảnh duy nhất dưới 31/255, không thể dùng để train); bật đèn đường và `rain` về 42 cố định thay vì mưa tự biến thành 37 158 vệt; xoay xe buýt 10–15° để đuôi xe không bị cắt cụt; thay nhân vật nghiêng bằng người đi ngang để bổ sung sự đa dạng dáng.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)
   280|
- Hiện trạng: Ảnh có mật độ scene cao (38 vật thể, 22 xe + 13 người ẩn) nhưng chỉ 3 vật thấy được, và là ảnh có **hai người**: id3 53×152 px ở 5.8 m trước xe buýt và id29 40×92 px ở 10.2 m sát mép phải. Xe buýt 670×274 px (~7.1 m, visibility 0.980). Mưa 97 892 vệt, 960/960 cột đường phản chiếu, trời 55.7 (B-R = −6.0) → đêm mưa khá đúng.
- Nhận xét nhãn: Người id29 `width_cv` 0.38 (cao nhất lô), body_w 29.0 so với head_w 11.1 → dáng khác hẳn người id3 (`width_cv` 0.24), và cao 92 px thấp hơn hẳn → có thể là trẻ em hoặc người bị cắt bởi vật khác. Nó đứng sát mép phải (x=904) và **không hề bị xe buýt che** (visibility 0.999) — S-01 muốn người *khuất sau* xe buýt thì chưa đạt. Hộp xe buýt và người id3 sát mask, không thiếu nhãn.
- Cần cải thiện kịch bản: Đẩy người id29 ra sau thân xe buýt để tạo `visibility` 0.3–0.6 (đây là ca "trẻ em ló ra từ sau xe buýt" của nhóm G1 ở phần ảnh AI); giữ nguyên preset tối + mưa của ảnh này; kéo camera lùi 2–3 m để lấy được xe buýt 71% khung và cả hai người trong khung.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)
   290|
- Hiện trạng: Ảnh trung tính nhất (84.4) nhưng bầu trời lại xanh (B-R = +2.4) — không phải chập tối. Mưa 89 724 vệt, 755 cột đường phản chiếu, 3 cụm đèn. Xe buýt 598×245 px (~8.3 m, visibility 0.982), người 40×131 px ở 6.8 m, visibility 1.000. 10 vật thể ẩn.
- Nhận xét nhãn: Hộp xe buýt sát mask (`fill` 0.79, thân xe 552/598 px), người 40×131 px `width_cv` 0.20 — dáng chuẩn. Vùng (300–340) có một sợi đèn đỏ 122 px tại (308,297) không nằm trong instance nào → có thể là một chiếc xe rất xa hoặc nhiễu đèn; cần kiểm chứng. Không có vật quá nhỏ, không có ca che khuất.
- Cần cải thiện kịch bản: Sửa preset trời để loại bỏ các ảnh bầu trời xanh trong lô (7 ảnh có B-R > 0: 1351ff43, 316d1bd3, 506e3c94, 8ebd5b5d, 9aa52ae6, a3cc7d29, cac46a37, dc597ecd, e2d4c819); lùi xe buýt ra 15 m và cho thêm 2 xe ở 25–30 m để có nhãn `car` xa với kích thước dùng được; giữ `rain` cố định 42.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)
   300|
- Hiện trạng: 84.0, trời ấm (B-R = −7.6), 72 924 vệt mưa nhưng chỉ 626 cột phản chiếu, 3 cụm đèn. Xe buýt 539×226 px (~8.8 m, visibility 0.985), người 38×117 px ở 7.6 m, visibility 1.000, và một xe con 81×11 px lấp ló sau xe buýt (visibility 0.094). Scene graph 37 vật thể nhưng chỉ 3 vật thấy được.
- Nhận xét nhãn: Xe con id2 là ca "bị che gần hết" điển hình: 81×11 px, visibility 0.094, 428 px nhìn thấy — đúng ý nghĩa S-01 nhưng 11 px cao thì **nên lọc khỏi tập train**, chỉ giữ làm minh hoạ ca che khuất. Người 38×117 px (2 247 px) giữ được. Bên trái khung có khối tối 8 938 px kèm đèn đỏ tại (11,221) → phương tiện bị cắt cụt ở mép, **không có nhãn**. Hộp xe buýt sát mask.
- Cần cải thiện kịch bản: Lùi xe buýt ra 15–18 m để không phải lấp bằng mọi xe khác; thêm xe ở 12–20 m bên trái để vùng mép trái có nhãn; bật `wetness` để đường đạt ≥ 800 cột phản chiếu như 0043cbf5; đặt ngưỡng `min_area_px2` ~ 400–600 px² để lọc dải 11 px.

## Tổng kết cả lô

- **3 vấn đề lặp lại nhiều nhất:**
  1. **Xe buýt quá gần, chiếm quá nhiều khung hình.** Với FOV ngang 90°, ống kính ở 1.6 m, xe buýt đo được chiều rộng 492–726 px tức 51–76% bề ngang khung 960 px; khoảng cách suy ra từ hình học là 6.7–9.3 m, trong khi S-01 yêu cầu 10–12 m. Ở mức này người đi bộ bị ép xuống 27–54 px và không còn nhìn thấy ngữ cảnh đường — mọi ảnh đều giống nhau ở góc nhìn. Đề xuất: FOV ngang 70–75°, xe buýt 15–18 m, người 10–13 m.
  2. **Kịch bản "người bị xe buýt che" gần như không tồn tại.** Trong cả 30 ảnh, `visibility` của người đi bộ luôn bằng 1.000 (kể cả hai ảnh có người thứ hai là 8a6f0943 và e04b23dc). Người luôn đứng *trước* thân xe buýt. `visibility` < 0.9 chỉ xảy ra ở **xe buýt** (4 ảnh: 1ec8b76a 0.926, 097fbf54 0.938, aa16401a 0.862, dc597ecd 0.797) và ở **xe con** (8 ảnh), chưa ảnh nào có người bị che nửa. Đề xuất: bắt buộc có 8–10 ảnh có người sau xe buýt với `visibility` 0.3–0.7, và thêm biến thể "người ló ra từ mép xe buýt".
  3. **Nhãn thiếu vật thể ở mép khung và ngưỡng lọc chưa được kiểm chứng.** Trong 9 ảnh xuất hiện khối tối + đèn đuôi đỏ nằm ngoài mọi instance (0043cbf5 827 px tại (906,237); 097fbf54 8 422 + 11 702 px bên trái; 1ec8b76a 8 549 px; 40394169 21 347 px; 3c3a5540 13 922 px; 4cdef839 4 819 px; 72f550e0 11 961 px; 6b3f55f3 12 573 px; 8a6f0943 28 514 px; 96ed17c4 25 107 px; a126bc19 96 120 px; b5167bd2 22 925 px; f49a4e3a 8 938 px) — đều là phương tiện **thấy được mà không có nhãn**. Ngược lại có 8 xe con chỉ 2–11 px cao với `visibility` 0.001–0.094 (2b359456, 40394169, 659549ba, a3cc7d29, cac46a37, d5f2d73a, f49a4e3a) là nhiễu phải lọc. Đề xuất: chạy detector đèn đuôi đỏ để sinh nhãn `car` bị thiếu, đặt `min_area_px2` = 400–600 px² và thêm điều kiện chiều cao ≥ 12 px.
- **Tình huống còn thiếu:** (a) người đi bộ bị xe buýt che một phần — ca quan trọng nhất, hiện 0/30 ảnh; (b) trẻ em / người nhỏ hơn bước chân — mới có 2 ảnh có người thứ hai; (c) người đi bộ đa dạng về tư thế và trang phục — cả 30 ảnh dùng *một* nhân vật duy nhất (aspect 0.32, `width_cv` 0.19–0.24 trùng nhau); (d) mưa nặng với vũng nước và vệt nước rơi rõ trên kính — phản chiếu đường dao động từ 14 đến 960 cột; (e) mật độ giao thông thật sự nhìn thấy — 30 ảnh có tới 41 vật thể trong scene graph nhưng chỉ 2–4 vật thấy được; (f) góc nhìn đa dạng — hiện 100% là cùng một góc chính diện giữa làn; (g) nền cảnh lặp: dải mép phải của 097fbf54 và 72f550e0 có RMSE 14.3, của 1351ff43 và 8ebd5b5d là 21.5; (h) người đi bộ đứng im, ngồi, cầm vật, đi theo nhóm.
- **Đề xuất kịch bản cho lần chạy sau:**
  - Tách thành 4 preset thời tiết cố định thay vì random từng frame: (i) đêm mưa nặng `sun=-12°, rain=60, cloud=80, wetness=0.8, street_lights=on`; (ii) đêm mưa vừa `sun=-8°, rain=42, cloud=66, wetness=0.6` (bám đúng SCENARIO.md); (iii) sương mù `fog=45, rain=15`; (iv) hoàng hôn khô `sun=-4°, rain=0`. Mỗi preset chiếm ~8 ảnh và có 3 biến thể bù sáng.
  - Tham số camera: `fov=72°`, `height=1.5 m`, `pitch=-6°`, `fov_y` giữ theo tỉ lệ 16:9, và **xoay yaw ngẫu nhiên ±20°** để xe buýt không luôn nằm giữa khung.
  - Xe buýt: khoảng cách 15–18 m, góc lệch ngang 60–90° so với trục đường (nghiêng so với chính diện), 2–3 biến thể xe (Fuso Rosa, xe khách 2 tầng, xe buýt trường học).
  - Người đi bộ: khoảng cách 10–14 m, **yaw = 90°** (đi ngang đường), 6–8 nhân vật khác nhau về cao (1.55–1.85 m) và trang phục; 40% số ảnh đặt người *sau* xe buýt với `visibility` 0.3–0.7, 10% đặt trẻ em ló ra từ mép xe.
  - Giao thông: `max_vehicles=15`, `max_walkers=6`, đặt trong bán kính 20–60 m dọc đường để ≥ 3 xe/người thấy được mỗi ảnh; thêm 1–2 xe đỗ dọc mép phải.
  - Ánh sáng nhân tạt: bật `street_lights` trong mọi preset đêm, giữ bloom ở mức thấp (mục tiêu < 3 000 px bão hoà/ảnh thay vì 13 480 px như ở b5167bd2), đặt mức phơi sáng mục tiêu mean 80–100 và p95 ≥ 140 để loại 3 ảnh quá tối (dc597ecd 30.7, cac46a37 40.0, ba18d40f 49.1).
  - Bản đồ: xen kẽ Town01/Town02/Town03/Town05 và 8–10 điểm spawn khác nhau để giảm nền lặp (hiện 2 cặp ảnh có RMSE mép phải < 22).
  - Kiểm chứng nhãn tự động trước khi review: đối chiếu `instance`/`class` với `objects.json` (đã chạy cho lô này — khớp hoàn toàn, hộp sát mask trong mọi ảnh), phát hiện cụm đèn đỏ ngoài instance để bắt nhãn `car` thiếu, và kiểm tra `visibility` của mọi vật có bbox null.
