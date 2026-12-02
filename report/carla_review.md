# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối, mặt đường hơi ướt, không có mưa hay sương mù rõ rệt. Chỉ có 1 xe bus ngang đường và 1 người đi bộ.
- Nhận xét nhãn: Box bus#1 và person#1 có box ôm sát, không thiếu nhãn, giữ nguyên cả 2.
- Cần cải thiện kịch bản: Cần thêm nhiều phương tiện và người xung quanh. Tăng hiển thị mưa hoặc sương.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Trời tối, mặt đường ẩm ướt, không có mưa hay sương mù. Vẫn chỉ có 1 xe bus và 1 người đi bộ phần lá cây che mất 1/4 xe bus và cả người đi bộ.  
- Nhận xét nhãn: Bus #1 và Person #1 đều có box ôm sát, không thiếu nhãn tuy Bus #1 chị che 1 chút, không đáng kể. Vẫn giữ nguyên 2 nhãn. 
- Cần cải thiện kịch bản: Cần thêm nhiều phương tiện và người đi đường hơn. Hiển thị điều kiện môi trường nhiều hơn. 

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Trời tối tại giao lộ có đèn giao thông và tòa nhà trắng phía sau; mặt đường ướt phản chiếu đèn nhưng không thấy hạt mưa hay sương mù. Chỉ có 1 xe buýt chắn ngang đường và 1 người đi bộ phía trước, thiếu xe con và các phương tiện xung quanh.
- Nhận xét nhãn: `bus #1 (vis=0.99)` và `person #3 (vis=1.00)` có box và mask ôm sát (gồm cả gương xe buýt), không thiếu nhãn, giữ nguyên cả hai.
- Cần cải thiện kịch bản: Spawn thêm xe con phía trước và xe/người xung quanh để đúng mật độ S-01; tăng hiệu ứng mưa/sương rõ hơn.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Trời tối, mặt đường hơi ướt phản chiếu đèn nhưng không thấy hạt mưa hay sương mù. Có 1 xe buýt ngang đường (góc trên trái bị tán cây che nhẹ, đuôi xe trùm vỉa hè trái), 1 người đi bộ sát lề trái và 1 xe con đỏ phía xa bên phải; vẫn thiếu các xe/người xung quanh.
- Nhận xét nhãn: `bus #1 (vis=0.93)` bị cây và người che nhẹ nhưng mask/box vẫn ôm sát phần nhìn thấy; `person #3 (vis=1.00)` và `car #16 (vis=1.00)` chuẩn xác, không thiếu nhãn, giữ nguyên cả ba.
- Cần cải thiện kịch bản: Đặt xe buýt gọn trên lòng đường (tránh vỉa hè trái), tăng mật độ xe/người xung quanh và làm rõ hiệu ứng mưa/sương.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Trời tối tại quảng trường lát gạch có chậu hoa bên phải, mặt đường ướt nhưng không thấy hạt mưa/sương. Có 1 xe buýt ngang đường (bánh trước chạm vỉa hè), 1 người đi bộ phía trước và 1 xe con bị che gần hết dưới gầm xe buýt; thiếu các xe/người xung quanh.
- Nhận xét nhãn: Giữ `bus #1 (vis=0.99)` và `person #3 (vis=1.00)`; lọc bỏ `car #4 (vis=0.01, 77×5 px)` vì bị che >98%, chỉ còn vệt gầm xe dễ gây nhiễu khi train.
- Cần cải thiện kịch bản: Tăng mật độ xe/người xung quanh cho đúng S-01, tránh đặt xe buýt đè vỉa hè và tăng hiển thị hạt mưa.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường cong gần tường bê tông bên trái và nhà dân bên phải; trời tối, mặt đường hơi ướt nhưng không thấy hạt mưa hay sương. Chỉ có 1 xe buýt đỗ sát lề phải và 1 người đi bộ băng qua phía trước, thiếu xe con và xe chạy tự do.
- Nhận xét nhãn: `bus #1 (vis=0.98)` và `person #3 (vis=1.00)` bám sát đối tượng, không bị che khuất đáng kể, giữ nguyên cả hai.
- Cần cải thiện kịch bản: Bổ sung xe con phía trước và tăng mật độ phương tiện/người đi bộ; tăng cường độ mưa và sương mù.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Trời tối tại giao lộ có tòa nhà đỏ bên phải, mặt đường ẩm bóng nhưng không thấy hạt mưa hay sương mù. Có 1 xe buýt, 1 người đi bộ phía trước, 1 xe con xanh bên trái và 1 xe con lấp ló dưới gầm xe buýt; vẫn thiếu xe/người chạy tự do.
- Nhận xét nhãn: Giữ `bus #1 (vis=0.99)`, `person #3 (vis=1.00)`, `car #12 (vis=0.94)` và `car #7 (vis=0.18)` vì `car #7` vẫn thấy rõ phần gầm/lốp để học ca che khuất một phần.
- Cần cải thiện kịch bản: Bổ sung thêm mật độ phương tiện và người đi bộ xung quanh; tăng hiệu ứng mưa/sương rõ hơn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm chui có cột bê tông trái và tường gạch trắng phải, mặt đường ướt phản chiếu đèn nhưng không có mưa/sương. Có 1 xe buýt ngang đường, 1 người đi bộ phía trước và 1 xe con bị che gần hết sau đuôi xe buýt; thiếu các xe khác.
- Nhận xét nhãn: Giữ `bus #1 (vis=0.99)` và `person #3 (vis=1.00)`; lọc bỏ `car #2 (vis=0.03, 38×9 px)` vì bị che >96%, không đủ đặc trưng để nhận diện.
- Cần cải thiện kịch bản: Tăng mật độ xe lưu thông trong hầm và hạn chế đặt kịch bản mưa ngoài trời vào trong hầm kín.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Trước tòa nhà trắng bên phải, bánh trước xe buýt hơi trèo lên vỉa hè; mặt đường ướt bóng nhưng thiếu hạt mưa và sương mù. Đường vắng hoàn toàn, chỉ có 1 xe buýt và 1 người đi bộ băng ngang phía trước.
- Nhận xét nhãn: `bus #1 (vis=0.99)` và `person #3 (vis=1.00)` có box/mask chuẩn xác, không sót nhãn, giữ nguyên cả hai.
- Cần cải thiện kịch bản: Chỉnh vị trí spawn xe buýt để không đè lên vỉa hè, thêm xe con và phương tiện xung quanh, đồng thời tăng hiệu ứng mưa.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong khu dân cư tối, đầu xe buýt lấn sát mép cỏ bên phải; có lớp sương mờ nhẹ nhưng không thấy hạt mưa. Chỉ có 1 xe buýt và 1 người đi bộ gần bánh sau, thiếu xe con phía trước và xe chạy tự do.
- Nhận xét nhãn: `bus #1 (vis=0.98)` và `person #3 (vis=1.00)` ôm sát đối tượng, không có vật bị sót, giữ nguyên cả hai.
- Cần cải thiện kịch bản: Giữ xe buýt nằm gọn trong lòng đường, tăng mật độ xe/người xung quanh và làm rõ hiệu ứng mưa.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đoạn đường có tường gạch đỏ và cây bên phải, mặt đường hơi bóng phản chiếu đèn nhưng không thấy hạt mưa hay sương mù. Chỉ có 1 xe buýt chắn ngang đường và 1 người đi bộ phía trước, thiếu xe con và các xe khác.
- Nhận xét nhãn: `bus #1 (vis=0.99)` và `person #3 (vis=1.00)` có box và mask sát vật thể, không thiếu nhãn, giữ nguyên cả hai.
- Cần cải thiện kịch bản: Thêm xe con phía trước và phương tiện xung quanh cho đúng kịch bản S-01; tăng hiển thị mưa.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Trước tòa chung cư nhiều ban công bên phải, mặt đường ướt phản chiếu đèn nhưng không thấy mưa rơi hay sương. Xe buýt ở rất gần, có 1 người đi bộ đứng ngay trước bánh sau; đường vắng xe con và người khác.
- Nhận xét nhãn: `bus #1 (vis=0.98)` và `person #3 (vis=1.00)` ôm sát, tách biệt rõ ràng, giữ nguyên cả hai nhãn.
- Cần cải thiện kịch bản: Bổ sung thêm xe con và phương tiện giao thông xung quanh, tăng hiệu ứng hạt mưa/sương.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường có tường chắn cao bên phải (đèn xe buýt rọi sát tường), mặt đường hơi ướt nhưng không thấy hạt mưa/sương. Có 1 xe buýt, 1 người đi bộ và 2 xe con bị che khuất phía sau đuôi xe buýt; thiếu xe chạy tự do.
- Nhận xét nhãn: Giữ `bus #1 (vis=0.99)`, `person #3 (vis=1.00)` và `car #17 (vis=0.27)` (ló phần đầu bên trái); lọc bỏ `car #2 (vis=0.03, 80×6 px)` vì bị che >97%.
- Cần cải thiện kịch bản: Đặt xe buýt cách xa tường hơn, thêm xe/người xung quanh và tăng hiển thị mưa/sương.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Trời tối gần tường chắn cao bên phải, mặt đường ẩm bóng nhưng không thấy hạt mưa hay sương. Có 1 xe buýt ngang đường, 1 người đi bộ băng qua phía trước (bóng chân hơi lơ lửng) và 1 xe con đỏ phía trước bên phải; thiếu các xe chạy tự do khác.
- Nhận xét nhãn: `bus #1 (vis=0.99)`, `person #3 (vis=1.00)` và `car #14 (vis=0.97)` có box và mask ôm sát (xe con hơi chạm mép phải khung hình), không thiếu nhãn, giữ nguyên cả ba.
- Cần cải thiện kịch bản: Tăng mật độ xe/người xung quanh cho đúng S-01, tăng hiển thị hạt mưa và chỉnh bóng tiếp xúc dưới chân người đi bộ.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đoạn đường có tường cao bên phải và vỉa hè rộng bên trái (bánh sau xe buýt đè sát mép vỉa hè), mặt đường ướt bóng nhưng không thấy hạt mưa/sương. Có 1 xe buýt và 1 người đi bộ bước ngay trước đầu xe; thiếu xe con và xe chạy tự do.
- Nhận xét nhãn: `bus #1 (vis=0.98)` và `person #3 (vis=1.00)` có mask và box bám sát, không thiếu nhãn, giữ nguyên cả hai.
- Cần cải thiện kịch bản: Đặt xe buýt gọn trên lòng đường, thêm xe con và mật độ xe xung quanh, tăng hiển thị mưa.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường hẹp có ghế công viên và hàng rào cây bên phải, mặt đường hơi ướt nhưng không thấy mưa rơi hay sương. Có 1 xe buýt ngang đường, 1 người đi bộ gần đầu xe và thêm 1 người đứng trên vỉa hè bên phải; thiếu xe con và các phương tiện khác.
- Nhận xét nhãn: `bus #1 (vis=0.98)`, `person #3 (vis=1.00)` và `person #7 (vis=1.00)` đều có box/mask ôm sát, tách biệt rõ ràng, giữ nguyên cả ba nhãn.
- Cần cải thiện kịch bản: Bổ sung xe con và phương tiện xung quanh, đặt xe buýt ở đoạn đường rộng hơn và tăng hiệu ứng mưa.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường lớn gần tường gạch đỏ và cầu vượt phía xa, mặt đường ẩm bóng nhưng không thấy hạt mưa hay sương mù. Chỉ có 1 xe buýt chắn ngang đường và 1 người đi bộ phía sau trục bánh sau, thiếu xe con và các xe khác.
- Nhận xét nhãn: `bus #1 (vis=0.98)` và `person #3 (vis=1.00)` ôm sát đối tượng, visibility cao, giữ nguyên cả hai.
- Cần cải thiện kịch bản: Tăng mật độ xe/người đi bộ xung quanh, thêm xe con phía trước và tăng hiệu ứng mưa/sương.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường 2 làn hẹp có hàng rào trắng và cây xanh bên phải, đuôi xe buýt trùm lên vỉa hè trái; mặt đường ướt nhưng không thấy hạt mưa hay sương. Có 1 xe buýt và 1 người đi bộ ở giữa đường phía trước, thiếu xe con và xe khác.
- Nhận xét nhãn: `bus #1 (vis=0.99)` và `person #3 (vis=1.00)` chuẩn xác, ôm sát phần nhìn thấy, giữ nguyên cả hai.
- Cần cải thiện kịch bản: Chọn vị trí đường rộng hơn để xe buýt không đè vỉa hè, thêm xe con và phương tiện xung quanh, làm rõ mưa.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư rộng có đèn đỏ hai bên và dãy nhà gạch, mặt đường phản chiếu nhẹ nhưng không thấy hạt mưa hay sương mù. Xe buýt đỗ ngang giữa ngã tư với 1 người đi bộ phía trước, thiếu hoàn toàn xe con và xe chạy tự do.
- Nhận xét nhãn: `bus #1 (vis=0.99)` và `person #3 (vis=1.00)` có box/mask ôm sát, không thiếu nhãn, giữ nguyên cả hai.
- Cần cải thiện kịch bản: Bổ sung xe con và các phương tiện khác quanh ngã tư để đúng mật độ S-01; tăng hiệu ứng mưa/sương.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới gầm cầu vượt có trụ bê tông lớn ngay sát đầu xe buýt bên phải; mặt đường ướt bóng nhưng không thấy hạt mưa/sương. Chỉ có 1 xe buýt ngang đường và 1 người đi bộ gần đầu xe, thiếu xe con và xe xung quanh.
- Nhận xét nhãn: `bus #1 (vis=0.99)` và `person #3 (vis=1.00)` bám sát đối tượng, không sót nhãn, giữ nguyên cả hai.
- Cần cải thiện kịch bản: Tránh spawn xe buýt quá sát trụ cầu, thêm xe con phía trước và tăng mật độ xe/người, làm rõ hiệu ứng mưa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Dưới gầm cầu vượt tại giao lộ có đèn tín hiệu bên phải, mặt đường hơi ướt nhưng thiếu hạt mưa và sương mù. Có 1 xe buýt, 1 người đi bộ, 1 xe con xanh phía sau đuôi xe buýt và 1 xe bị che khuất hoàn toàn dưới gầm.
- Nhận xét nhãn: Giữ `bus #1 (vis=0.98)`, `person #3 (vis=1.00)` và `car #4 (vis=0.58)`; lọc bỏ `car #2 (vis=0.00, 6×2 px)` vì quá nhỏ và bị che >99%.
- Cần cải thiện kịch bản: Tăng mật độ xe/người xung quanh và làm rõ hiệu ứng mưa/sương theo đúng S-01.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm chui tối, trụ bê tông lớn bên trái che mất phần đuôi xe buýt; mặt đường ẩm bóng nhưng không có mưa/sương. Chỉ có 1 xe buýt và 1 người đi bộ phía trước, thiếu xe con và phương tiện khác.
- Nhận xét nhãn: `bus #1 (vis=0.86)` và `person #3 (vis=1.00)` có box/mask ôm sát phần nhìn thấy, giữ nguyên cả hai làm ca che khuất một phần.
- Cần cải thiện kịch bản: Thêm xe con và phương tiện xung quanh trong hầm, đồng thời ưu tiên cảnh ngoài trời để thể hiện thời tiết mưa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới gầm cầu vượt (bên trái có ghế công viên và hàng cây, bên phải có nhà gạch), mặt đường ẩm bóng nhưng không thấy mưa rơi hay sương. Xe buýt chắn ngang đường (bánh trước chạm vỉa hè), 1 người đi bộ ở giữa đường; thiếu xe con và xe khác.
- Nhận xét nhãn: `bus #1 (vis=0.98)` và `person #3 (vis=1.00)` ôm sát, rõ nét, giữ nguyên cả hai nhãn.
- Cần cải thiện kịch bản: Thêm xe con phía trước và phương tiện xung quanh, giữ xe buýt gọn trong làn đường và tăng hiển thị mưa.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm chui tối, trụ bê tông lớn ở giữa che mất 1/3 thân xe buýt; người đi bộ đứng ngay sát vùng tối của trụ nên rất khó quan sát bằng mắt thường. Thiếu hoàn toàn xe con và xe chạy tự do.
- Nhận xét nhãn: `bus #1 (vis=0.66)` và `person #3 (vis=1.00)` bám sát (box `bus #1` nối hai phần bị trụ cắt), nên giữ làm ca che khuất khó.
- Cần cải thiện kịch bản: Tăng ánh sáng trong hầm (hoặc bổ sung đèn xe) để người đi bộ không chìm vào bóng tối, thêm xe xung quanh.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Tại vạch sang đường đi bộ ban đêm, mặt đường ướt phản chiếu đèn nhưng không thấy hạt mưa hay sương mù. Có 1 xe buýt, 1 người đi bộ trên vạch kẻ, 1 xe con đỏ ló nửa đầu bên phải và 1 xe gần như bị che kín sau bánh sau.
- Nhận xét nhãn: Giữ `bus #1 (vis=0.99)`, `person #3 (vis=1.00)` và `car #6 (vis=0.46)`; lọc bỏ `car #2 (vis=0.00, 3×3 px)` vì quá nhỏ và che >99%.
- Cần cải thiện kịch bản: Bổ sung thêm mật độ xe/người xung quanh và tăng cường độ hiển thị hạt mưa.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới gầm cầu vượt, đầu xe buýt sát vỉa hè phải, mặt đường hơi ướt nhưng không thấy hạt mưa/sương. Có 1 xe buýt, 1 người đi bộ phía trước và 1 xe con ở rất xa bên trái; thiếu xe xung quanh.
- Nhận xét nhãn: Giữ `bus #1 (vis=0.99)` và `person #3 (vis=1.00)`; lọc bỏ `car #4 (vis=1.00, 9×4 px)` vì kích thước quá nhỏ (`< 20×20 px`), dễ gây nhiễu.
- Cần cải thiện kịch bản: Spawn xe con ở khoảng cách gần hơn (đúng tầm quan sát), tăng mật độ xe/người và làm rõ mưa.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Trong hầm chui rất tối ở góc trái, tường/trụ tối che mất phần đuôi xe buýt và người đi bộ đứng trong vùng tối sát đuôi xe nên khó nhận diện. Thiếu xe con và các phương tiện khác.
- Nhận xét nhãn: `bus #1 (vis=0.80)` và `person #3 (vis=1.00)` ôm sát phần nhìn thấy, giữ nguyên làm ca thiếu sáng và che khuất một phần.
- Cần cải thiện kịch bản: Tăng cường ánh sáng đèn hầm hoặc đèn xe, thêm phương tiện xung quanh và ưu tiên cảnh ngoài trời có mưa.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Trước tòa nhà nhiều cửa kính bên phải, mặt đường ướt phản chiếu đèn nhưng không thấy hạt mưa/sương. Có 1 xe buýt ngang đường, 1 người đi bộ ngay trước đầu xe và thêm 1 người đứng trên vỉa hè bên phải; thiếu xe con phía trước và xe xung quanh.
- Nhận xét nhãn: `bus #1 (vis=0.98)`, `person #3 (vis=1.00)` và `person #29 (vis=1.00)` có box và mask chuẩn xác, không thiếu nhãn, giữ nguyên cả ba.
- Cần cải thiện kịch bản: Spawn thêm xe con phía trước và phương tiện giao thông xung quanh cho đúng S-01; tăng hiệu ứng mưa/sương.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu và cột đèn sát đầu xe buýt bên phải; mặt đường ít bóng ướt, không thấy hạt mưa hay sương mù. Chỉ có 1 xe buýt và 1 người đi bộ gần bánh sau, thiếu xe con và các phương tiện khác.
- Nhận xét nhãn: `bus #1 (vis=0.98)` và `person #3 (vis=1.00)` có box và mask chuẩn xác, giữ nguyên cả hai.
- Cần cải thiện kịch bản: Bổ sung xe con phía trước và xe/người xung quanh cho đúng S-01; tăng hiệu ứng mưa và mặt đường ướt.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đoạn đường có tường cao bên phải (đèn pha rọi sát tường), mặt đường hơi ướt nhưng không thấy hạt mưa hay sương mù. Có 1 xe buýt, 1 người đi bộ và 1 xe con bị che gần hết dưới gầm đuôi xe buýt; thiếu xe khác.
- Nhận xét nhãn: Giữ `bus #1 (vis=0.98)` và `person #3 (vis=1.00)`; lọc bỏ `car #2 (vis=0.09, 81×11 px)` vì bị che >90%, chỉ lộ mép gầm/lốp.
- Cần cải thiện kịch bản: Đặt xe buýt cách xa tường, thêm xe con và phương tiện xung quanh, đồng thời tăng hiệu ứng mưa/sương.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Thời tiết chưa đạt kịch bản S-01 (mặt đường hơi bóng nhưng hầu như không thấy hạt mưa rơi hay sương mù); (2) Mật độ giao thông quá thưa, phần lớn ảnh chỉ có 1 xe buýt + 1 người đi bộ, thiếu xe con phía trước và xe chạy tự do; (3) Xe buýt đặt vuông góc chắn ngang đường (nhiều frame trèo vỉa hè, sát tường/trụ cầu) và xuất hiện nhãn `car` bị che >90% hoặc siêu nhỏ (`< 20×20 px`) dưới gầm xe buýt.
- Tình huống còn thiếu: Người đi bộ ló dần từ sau xe buýt (chuỗi frame che khuất động), đa dạng đối tượng (trẻ em, nhiều người đi bộ, xe máy/xe đạp), giao thông đông đúc giờ tan tầm, ngõ hẹp, mưa lớn/sương mù dày và ngược sáng đèn pha.
- Đề xuất kịch bản cho lần chạy sau: Tăng hiệu ứng hạt mưa và sương mù để thể hiện rõ điều kiện thời tiết xấu; ép spawn đủ xe con phía trước và tăng mật độ xe/người xung quanh; kiểm tra khoảng cách vật cản khi đặt xe buýt; bổ sung lọc tự động các nhãn có `visibility < 0.10` hoặc kích thước `< 20×20 px` trước khi huấn luyện.
