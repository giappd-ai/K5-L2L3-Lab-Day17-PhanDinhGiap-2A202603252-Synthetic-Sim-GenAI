# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đường 2 chiều có vạch vàng đôi, nhà gạch đỏ và nhà trắng hai bên, trời xám tím chưa tối hẳn (độ sáng TB ~96/255), không giống mặt trời −8°. Mặt đường chỉ hơi loang ướt, không thấy vệt mưa hay giọt nước trên ống kính. Xe buýt nằm ngang đúng kịch bản, ~10 m; người đi bộ (áo kaki) đi trước giữa thân xe. Không có xe con phía trước, không có xe nào khác dù kịch bản cho tối đa 40 xe.
- Nhận xét nhãn: Box bus [224,73,579,242] và person [528,208,42,128] sát vật, mask khớp. Có 14 bản ghi car `bbox: null` (visibility 0): xe con phía trước bị xe buýt che hết, nên lọc khỏi file train, không xuất box rỗng. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Đổi sun altitude từ −8° xuống khoảng −15° và bật đèn đường để có đêm thật; tăng rain lên ~70 kèm precipitation_deposits ~60 để mặt đường đọng nước rõ. Đặt xe con phía trước lệch làn 1–2 m để nó ló ra một phần, không bị che 100%.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đèn đường bên phải, tường đá ốp lục giác. **Lỗi mô phỏng rõ:** đầu xe buýt cắm xuyên vào tường đá, và tán cây thông mọc xuyên qua nóc/kính xe. Mặt đường có vệt phản chiếu đèn (ướt) nhưng không thấy mưa rơi. Người đi bộ đứng sát bánh trước xe buýt. Đúng kịch bản về bus + person, sai về vị trí xe buýt (va chạm hình học).
- Nhận xét nhãn: Bus vis=0.94 do cây che một phần; box bus vẫn bao cả phần cây che nên đúng quy tắc 'phần nhìn thấy' theo chiều ngang. Mask bus bị cắt ngang tại tường (phần xe trong tường không có pixel) là đúng hình học, nhưng ảnh có va chạm nên **lọc khỏi tập train**. 39 bản ghi car null.
- Cần cải thiện kịch bản: Thêm kiểm tra va chạm khi spawn xe buýt (bounding box xe không giao với static mesh: tường, cây), hoặc chỉ spawn trên waypoint có lane width đủ ~12 m. Loại các frame có overlap > 0.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng với cột đèn đôi, nhà trắng phía sau, có đèn tín hiệu đỏ xa. Ánh sáng xám đều, sương nhẹ làm mờ nền (khớp fog 12). Mặt đường khô gần như toàn bộ, chỉ có ít vệt sáng, không có mưa. Bus ngang đường, người đi giữa thân xe. Không có xe nào khác.
- Nhận xét nhãn: Box bus và person sát; person vis 0.999 (hầu như không che). 5 bản ghi car null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ngã tư là chỗ tốt để thêm xe cắt ngang và người chờ đèn: tăng số người đi bộ thực spawn quanh ngã tư (hiện chỉ 1), bật lại traffic manager cho xe con chạy qua để mật độ gần 40 xe như kịch bản.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đèn đường bên phải, cây trên vỉa hè bên trái che đuôi xe buýt. Người đi bộ đứng ngay trước bánh sau, sát cây. Xe con đỏ đang chạy ở làn bên phải phía sau xe buýt — một trong ít frame có xe khác. Mặt đường có phản chiếu đèn nhưng không có mưa rơi. Đúng kịch bản (bus + person + car).
- Nhận xét nhãn: Car #16 [774,227,129,39] vis 1.0, box sát. Bus vis 0.93 do thân cây che, box vẫn đúng. Person box sát. Ổn, giữ ảnh này.
- Cần cải thiện kịch bản: Giữ cảnh kiểu này. Thêm biến thể người đi bộ bị cây/xe buýt che một nửa (đặt người lùi 1–2 m về sau đuôi xe) để có ca visibility 0.3–0.6.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất gần (box rộng 713 px, gần 3/4 ảnh), khoảng cách có vẻ < 8 m, gần hơn mức 10–12 m của kịch bản. Đầu xe đè lên vỉa hè lát gạch và chồng lên chậu hoa. Mưa không thấy, đường khô. Vật màu đỏ sau đầu xe buýt là ki-ốt bán hàng, không phải xe (mask không có nhãn ở đó là đúng).
- Nhận xét nhãn: Car #4 [444,295,77,5] vis 0.012 — box chỉ cao 5 px là dải xe con nhìn qua gầm xe buýt, **nên lọc** (vis < 0.1, cao < 20 px). Không có vật thiếu nhãn. Bus, person sát.
- Cần cải thiện kịch bản: Ràng buộc khoảng cách bus 10–12 m bằng cách kiểm tra khoảng cách sau khi spawn và loại frame ngoài khoảng. Không đặt bus trên vỉa hè.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường khu nhà ở, nhà trắng mái nâu, đèn đường bên trái, tối hơn (TB ~73). Mặt đường khô hoàn toàn, không phản chiếu, không mưa — sai kịch bản mưa 42. Bus ngang, người đi trước đầu xe.
- Nhận xét nhãn: Bus, person sát, mask khớp. 10 car null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Kiểm tra lại weather preset có thực sự áp dụng cho frame này (wetness = 0?). Đặt `wetness` và `precipitation_deposits` > 50 để luôn có mặt đường ướt.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Nhà gạch đỏ nhiều tầng bên phải, cây và cột điện bên trái. Xe con xanh đậu trên vỉa hè/làn trái. Có ánh đỏ (đèn hậu xe con) dưới gầm xe buýt. Mặt đường có loang ướt. Người đi giữa xe buýt. Đúng kịch bản, có xe con.
- Nhận xét nhãn: Car #12 [0,233,207,71] vis 0.94, box sát. Car #7 [428,283,82,18] vis 0.18 — dải xe nhìn qua gầm, cao 18 px: lọc hoặc gắn cờ `occluded`/ignore. Bus, person sát.
- Cần cải thiện kịch bản: Frame tốt. Để xe con phía trước lệch làn hẳn để thấy rõ hơn (vis > 0.5) thay vì chỉ thấy qua gầm.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: **Trong hầm/gầm cầu** có đèn huỳnh quang, tường gạch men trắng, cột bê tông bên trái. Sáng mạnh (std ~66), không phải đêm mưa ngoài trời — nhưng sàn vẫn có vũng nước: không thật vì trong hầm không có mưa. Đầu xe buýt xuyên vào tường gạch bên phải. Người đi gần bánh sau.
- Nhận xét nhãn: Car #2 [240,286,38,9] vis 0.03 — 9 px cao, lọc. Bus, person sát. Ảnh có va chạm hình học nên **lọc khỏi tập train**.
- Cần cải thiện kịch bản: Loại các spawn point trong hầm/gầm cầu khỏi kịch bản 'đêm mưa' (hoặc tắt wetness khi trong hầm). Nếu muốn ca hầm thì tách thành kịch bản riêng.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Phố có tòa nhà trắng có cục nóng điều hòa bên phải. Đầu xe buýt cắm vào tường nhà. Mặt đường có loang ướt và phản chiếu đèn. Người đi phía trước nửa đầu xe. Trời sáng hơn mong đợi (TB ~103).
- Nhận xét nhãn: Bus, person sát. 6 car null. Không thiếu nhãn. Lọc vì xe buýt xuyên tường.
- Cần cải thiện kịch bản: Như ảnh 02: kiểm tra va chạm khi đặt xe buýt; giảm độ sáng bằng sun altitude thấp hơn.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khúc cua/vòng xuyến khu biệt thự, cỏ và cây hai bên. Xe buýt nằm trên đoạn cong, đầu xe lấn ra bãi cỏ. Đường khô, không mưa. Người đi ngay trước bánh sau. Cảnh khác biệt so với phần lớn lô (đường cong) — tốt cho đa dạng.
- Nhận xét nhãn: Bus vis 0.98, person sát. Chỉ có 5 bản ghi, 3 car null. Ổn.
- Cần cải thiện kịch bản: Giữ đoạn đường cong; thêm mưa thực sự và đặt bus trên làn đường, không lấn cỏ.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường có cây lá vàng (mùa thu), tường gạch, cột đèn. Sương mờ rõ ở nền. Mặt đường ướt nhẹ, có phản chiếu. Người đi gần đầu xe. Chỉ 3 actor trong file (bus, person, 1 car null) — mật độ thấp xa kịch bản (40 xe/20 người).
- Nhận xét nhãn: Bus, person sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Kiểm tra lý do mật độ thấp: có thể traffic manager không spawn được ở khu này. Đặt số actor tối thiểu trong bán kính 50 m (ví dụ ≥ 5 xe, ≥ 3 người).

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bus rất gần (box 680×302), chung cư nhiều tầng bên phải. Người đi ngay trước bánh sau, gần như chạm. Mặt đường có vệt mưa/ướt nhẹ. Sáng hơn đêm (TB ~103).
- Nhận xét nhãn: Bus vis 0.98, person vis 1.0 sát. 34 car null — nhiều actor nhưng không ai thấy được.
- Cần cải thiện kịch bản: Giới hạn khoảng cách 10–12 m; nhiều xe đã spawn (36 actor) nhưng đều khuất sau bus → đặt camera/xe ego lệch góc 10–20° để thấy được xe phía sau.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Tường đá ốp lục giác bên phải với vệt chói đèn pha rất sáng (đèn pha xe buýt chiếu vào tường) — đầu xe buýt gần như chạm/xuyên tường. Đèn đường chiếu sáng. Mặt đường có phản chiếu nhẹ. Có xe con lấp ló bên trái sau đuôi xe buýt.
- Nhận xét nhãn: Car #17 [222,235,23,29] vis 0.27 — box nhỏ ~23×29 sát ngưỡng 20 px, nên gắn `occluded`; car #2 [256,284,80,6] vis 0.03 cao 6 px — lọc. Bus, person sát.
- Cần cải thiện kịch bản: Tránh spawn bus sát tường; đèn pha chói là chi tiết hay (lóa sáng) nên giữ nhưng đặt xe đúng làn.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Tường cao bên phải, cột đèn bên trái, xe thể thao đỏ ở làn phải, bị cắt ở mép ảnh. Đường ướt có phản chiếu. Người đi giữa thân xe. Đúng kịch bản với bus + person + car.
- Nhận xét nhãn: Car #14 [779,227,181,59] vis 0.97 bị cắt ở mép phải (truncated) — box sát nhưng nên đánh dấu truncated. Bus, person sát. Ổn.
- Cần cải thiện kịch bản: Giữ. Thêm frame xe khác chạy ngược chiều có đèn pha để tăng chói/phản chiếu đêm mưa.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tường đá bên phải, đầu xe buýt **xuyên vào tường**. Người đi bộ đứng ở góc trước đầu xe, giữa xe và tường — vị trí không hợp lý. Mặt đường có vũng phản chiếu. 43 actor nhưng không ai khác thấy được.
- Nhận xét nhãn: Person [650,211,38,122] sát. 41 car null. Lọc ảnh vì va chạm.
- Cần cải thiện kịch bản: Kiểm tra va chạm bus-tường; đặt người đi bộ trên đường băng qua ở khoảng giữa làn, không kẹt giữa xe và tường.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Phố có nhà đá, công viên có ghế, thùng rác bên phải. **Frame duy nhất có người thứ hai rõ ràng**: phụ nữ áo ba lỗ xanh đứng trên vỉa hè — ăn mặc mùa hè, không ô, không áo mưa, không hợp đêm mưa. Đuôi xe buýt đè lên lề. Đường ướt nhẹ.
- Nhận xét nhãn: Person #3 và person #7 [759,187,53,187] đều vis 1.0, box sát. Bus vis 0.98. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ ảnh vì có 2 người. Cho người đi bộ dùng asset có ô/áo mưa hoặc animation che đầu; đa dạng hóa trang phục theo thời tiết.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Bus gần, tường gạch đỏ bên phải, cây và mái nhà nền. Người đi ngay trước bánh sau xe. Mặt đường có loang ướt. Chỉ 3 actor (mật độ rất thấp).
- Nhận xét nhãn: Bus, person sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mật độ actor; người đi bộ hầu như luôn sát bánh xe — đa dạng hóa vị trí người (trước đầu xe, giữa làn, sau đuôi xe đang ló ra).

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường có mũi tên rẽ, hàng rào gỗ trắng và bụi cây bên phải. Bus rất gần (box rộng 726). Đường ướt với phản chiếu đèn rõ. Người đi giữa thân xe.
- Nhận xét nhãn: Bus vis 0.99, person [530,205,52,163] sát. 26 car null.
- Cần cải thiện kịch bản: Giữ phản chiếu đèn trên đường — là chi tiết đúng 'đêm mưa'. Lùi bus về 10–12 m.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn tín hiệu đỏ, dãy nhà gạch kiểu phố cổ. **Xe buýt lơ lửng** — bánh không chạm mặt đường, không có bóng đổ dưới gầm. Người đi giữa xe. Đường ướt loang. Trong xe buýt có đèn xanh lạ (đèn tín hiệu phía sau nhìn xuyên kính).
- Nhận xét nhãn: Person [501,210,27,126] khá mảnh (27 px rộng) nhưng sát. Bus sát. Lọc hoặc gắn cờ vì xe lơ lửng.
- Cần cải thiện kịch bản: Snap xe buýt xuống mặt đường (dùng waypoint.transform z + kiểm tra raycast) và chờ vài tick vật lý trước khi chụp.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới cầu cạn/đường ray trên cao, cột bê tông bên phải. Đầu xe buýt **xuyên vào cột**. Bus cũng có vẻ lơ lửng (bánh sau không chạm đất). Đường ướt có phản chiếu. Người đứng cạnh bánh trước.
- Nhận xét nhãn: Bus, person sát. Lọc vì va chạm và lơ lửng.
- Cần cải thiện kịch bản: Như trên: kiểm tra va chạm và snap mặt đất. Khu gầm cầu cạn lặp lại trong ảnh 21, 23, 26 — giảm tỉ lệ spawn ở đây.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đường rộng, nhà và cầu cạn ở nền, đèn tín hiệu xa. Xe con đen (Tesla) bên trái lấp sau đuôi xe buýt, bật đèn pha. Đường ướt loang. Người đi gần bánh sau.
- Nhận xét nhãn: Car #4 [49,234,129,77] vis 0.58, box sát phần thấy — tốt, gắn `occluded`. Car #2 [307,294,6,2] vis 0.001 — box 6×2 px vô nghĩa, **phải lọc**.
- Cần cải thiện kịch bản: Ca che khuất tốt (xe bị bus che ~40%). Thêm ca tương tự cho người đi bộ (hiện chưa có).

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong gầm/hầm có đèn huỳnh quang, cột bê tông lớn bên trái che đuôi xe buýt. Tối và tương phản mạnh (std 58). Không mưa (trong hầm). Người đi cạnh bánh trước.
- Nhận xét nhãn: Bus vis 0.86 do cột che, box bao từ mép cột — đúng. Person sát.
- Cần cải thiện kịch bản: Ca hầm lặp lại (08, 22, 24) — không phải kịch bản đêm mưa ngoài trời, nên chuyển sang kịch bản riêng hoặc loại.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Sáng nhất lô (TB ~114). Gầm cầu cạn, ghế công viên và bụi cây bên trái, cửa cuốn xanh bên phải. Đầu xe chồng lên vỉa hè/cửa cuốn. Đường khô hoàn toàn, có bóng phản quang nhẹ — gần như không phải đêm mưa.
- Nhận xét nhãn: Bus, person sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ảnh quá sáng so với sun −8° do đèn gầm cầu; giảm intensity đèn hoặc tránh vị trí này. Bật mưa thực.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Gầm cầu/bãi đỗ ngầm, cột bê tông lớn che giữa thân xe buýt. Người đi bộ đứng **ngay trước cột trong bóng tối**, gần như không nhìn thấy bằng mắt (chỉ còn bóng tối mờ). Đầu xe xuyên vào hàng cột phía sau. Bus lơ lửng.
- Nhận xét nhãn: Bus vis 0.66 do cột che, box bao cả phần cột — chấp nhận được. **Person vis = 1.0 nhưng thực tế gần như không thấy được do thiếu sáng** — visibility chỉ đo che khuất hình học, không đo độ tương phản. Nên gắn cờ `hard/low-light` thay vì coi như người rõ.
- Cần cải thiện kịch bản: Bổ sung chỉ số 'độ tương phản trong box' khi lọc nhãn. Giữ ảnh như ca khó về ánh sáng, nhưng loại phần xe buýt xuyên cột.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Tối nhất trong nhóm ngoài trời (TB ~40), **frame duy nhất có vạch qua đường (zebra)**, vòng xuyến có bồn cỏ. Ánh đỏ dưới gầm xe (đèn hậu xe khác). Đường khô. Một xe con bị đầu xe buýt che khoảng một nửa, chỉ thấy đèn pha. Tối gần đúng với 'chập tối'.
- Nhận xét nhãn: Car #6 [664,235,57,36] vis 0.46 — gắn `occluded`. Car #2 [294,283,3,3] vis 0.002 — lọc. Person vis 1.0 sát.
- Cần cải thiện kịch bản: Ảnh gần kịch bản nhất về ánh sáng. Nên đặt người đi đúng trên vạch zebra (hiện ở sau vạch) và chọn nhiều spawn point có vạch qua đường.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Gầm cầu cạn bên trái, nhà kiểu châu Âu bên phải. Đường ướt có phản chiếu rõ. Có xe con nhỏ ở rất xa bên trái. Người đi giữa xe.
- Nhận xét nhãn: Car #4 [113,230,9,4] vis 1.0 — xe xa chỉ 9×4 px, dưới ngưỡng 20 px, **nên lọc** dù không bị che. Bus, person sát.
- Cần cải thiện kịch bản: Thêm ngưỡng kích thước tối thiểu khi xuất nhãn (≥ 20×20 px).

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Tối nhất lô (TB ~31). Ngõ hẹp giữa tường cao, đầu xe buýt xuyên vào tường bên phải. Người đi bộ đứng ở đuôi xe, gần như chìm trong bóng tối; chỉ có một vệt đèn trên mặt đường. Không mưa.
- Nhận xét nhãn: Bus vis 0.80 do tường trái che đuôi; person [383,209,29,131] vis 1.0 nhưng độ tương phản rất thấp — gắn cờ low-light. Lọc vì va chạm.
- Cần cải thiện kịch bản: Kiểm tra lane width trước khi spawn bus nằm ngang — ngõ hẹp không đủ chỗ cho xe 7 m nằm ngang.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố chung cư cao tầng. **Có người thứ hai** (áo kẻ ca rô) đứng xa bên phải trên vỉa hè. Người chính đứng sát đầu xe. Đường ướt loang, đèn đường. Đúng kịch bản nhiều người hơn.
- Nhận xét nhãn: Person #29 [904,207,40,92] vis 0.999, sát (bị cắt mép phải nhẹ). Person #3, bus sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ. Tăng số người đi bộ hiển thị lên 3–5 người/frame như mật độ 20 người kịch bản yêu cầu.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu, cột đèn trắng bên phải. **Xe buýt lơ lửng** — bánh trước không chạm đất. Người đi gần bánh sau. Đường ướt nhẹ.
- Nhận xét nhãn: Bus, person sát. Lọc hoặc gắn cờ vì lỗi vật lý.
- Cần cải thiện kịch bản: Snap mặt đất và chờ ổn định vật lý; kiểm tra bóng đổ dưới gầm.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tường đá bên phải bị đèn pha xe buýt chiếu chói. Đầu xe sát/xuyên tường. Cột đèn bên trái. Ánh đỏ dưới gầm (xe con phía trước bị che). Đường ướt.
- Nhận xét nhãn: Car #2 [295,278,81,11] vis 0.09 cao 11 px — lọc. Bus, person sát.
- Cần cải thiện kịch bản: Bus sát tường lặp lại ở 02, 13, 15, 27, 30 — cần ràng buộc khoảng trống ≥ 1 m giữa xe và static mesh.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) **Xe buýt đặt sai hình học**: xuyên tường/cột/cây hoặc đè vỉa hè ở 02, 05, 08, 09, 13, 15, 20, 24, 27, 30 và lơ lửng ở 19, 20, 24, 29 (~1/3 lô). Xe luôn nằm ngang 90° cùng một mẫu Fuso Rosa, cùng tư thế. (2) **'Đêm mưa' không đạt**: không frame nào thấy hạt mưa rơi hay giọt nước trên ống kính, chỉ có vết loang ướt; 06, 23, 25, 27 đường gần khô; độ sáng TB dao động 31–114 và đa số ~90–100, sáng hơn mặt trời −8°; 4 frame trong hầm/gầm cầu (08, 22, 24, 27). (3) **Đa dạng và mật độ thấp**: cùng một người đi bộ (áo kaki) ở cả 30 frame, luôn đi ngang, visibility luôn 1.0 — không có frame nào có người khuất sau xe buýt như kịch bản; chỉ 2 frame có người thứ hai (16, 28), 0–2 xe thấy được dù kịch bản 40 xe; xe con phía trước gần như luôn `bbox null` hoặc chỉ là dải vài px dưới gầm (05, 08, 13, 21, 25, 30). Nhãn: box/mask sát vật, nhưng cần lọc các box cao < 20 px hoặc vis < 0.1 và bỏ bản ghi null.
- Tình huống còn thiếu: Người bị xe buýt che một phần (vis 0.2–0.7) và người ló ra từ sau xe buýt; trẻ em, người dùng ô/áo mưa, xe máy (bối cảnh VN); nhiều người cùng băng qua; xe buýt đỗ dọc lề (không chỉ nằm ngang); xe ngược chiều có đèn pha gây chói trong mưa; mưa nặng thật với giọt nước trên kính; góc nhìn không vuông góc; khoảng cách bus đa dạng (5–20 m).
- Đề xuất kịch bản cho lần chạy sau: S-01b: sun −15°, rain 70, precipitation_deposits 60, wetness 80, fog 20, bật đèn đường và đèn xe; spawn bus trên waypoint có lane width ≥ 7 m, kiểm tra va chạm + snap mặt đất, yaw ngẫu nhiên 60–120° và 0° (đỗ dọc lề), khoảng cách 8–15 m; người đi bộ chọn ngẫu nhiên ≥ 10 blueprint (có trẻ em), 30% frame người ở sau đuôi/đầu xe với vis 0.2–0.7; traffic manager ≥ 20 xe trong bán kính 50 m; loại spawn point trong hầm. Khi xuất nhãn: bỏ bbox null, bỏ box < 20×20 px hoặc vis < 0.1, gắn cờ `occluded` khi vis < 0.7 và cờ `low_light` khi độ tương phản trong box thấp.
