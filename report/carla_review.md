# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh phố chập tối đúng độ cao mặt trời âm, mặt đường ướt phản chiếu ánh đèn nhưng hoàn toàn không thấy hạt mưa hay sương rõ rệt như S-01 (mưa 42, sương 12). Xe buýt Fuso Rosa chắn ngang vạch kẻ vàng giữa đường, bánh sau chạm mép làn còn phần đầu gần vỉa hè phải, `person #3` đi ngang ngay trước thân xe buýt; không thấy xe con phía trước hay xe chạy tự do nào (0 xe `car` xuất hiện trong khung hình).
- Nhận xét nhãn: `bus #1` (`vis=0.986`, 579×242 px) và `person #3` (`vis=1.0`, 42×128 px) có mask và box ôm sát phần nhìn thấy, không thiếu nhãn vật thể hiển thị. Có 14 actor khác trong `objects.json` nhưng đều `visibility=0.0` nên không vẽ box; đây là khung hình sạch, có thể giữ toàn bộ các box đang hiển thị.
- Cần cải thiện kịch bản: Bổ sung hiệu ứng hạt mưa/vệt mưa trên kính và tăng `fog_density` lên khoảng 20–25 để đúng cảm giác đêm mưa; đặt xe buýt đỗ lệch vào làn phải (góc 15–30° thay vì 90° chắn hết đường) và spawn thêm 2–3 xe con ở làn đối diện hoặc phía sau để đạt mật độ 40 xe toàn map.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường hai làn cạnh bức tường chắn bên phải và dải cây bên trái. Xe buýt đặt vuông góc bị **xuyên trực tiếp qua thân cây** trên vỉa hè trái (lỗi va chạm nặng, không thật), đầu xe sát tường chắn phải; `person #3` lặp lại đúng trang phục bảo hộ nâu vàng đi trước đầu xe buýt. Không thấy hạt mưa, mặt đường bóng ướt nhưng vắng bóng hoàn toàn xe cộ xung quanh dù kịch bản cho phép tới 40 xe.
- Nhận xét nhãn: Mask `bus #1` (`vis=0.938`) bị tán lá và thân cây tách cắt đúng theo phần bị che khuất nên box vẫn bao trọn chiều dài xe; `person #3` (`vis=1.0`, 48×145 px) sát người, không sót vật thể nào. Tuy nhiên do xe buýt xuyên vật thể nên khung hình này kém chân thực cho huấn luyện ngoại trừ phần người đi bộ.
- Cần cải thiện kịch bản: Kiểm tra collision/footprint (khoảng trống hai bên đường ≥ 9 m) trước khi spawn xe buýt để không đè lên cây hay lề đường; đổi mẫu nhân vật và trang phục cho `person #3` thay vì dùng cố định một model.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng chập tối có đèn tín hiệu và cột đèn đường, mặt đường ẩm ướt phản xạ nhẹ nhưng không thấy vệt mưa rơi và sương mù khá mờ nhạt so với S-01. Xe buýt nằm ngang giữa nút giao, `person #3` bước ngang gần giữa thân xe; hoàn toàn trống trải ở hậu cảnh, không thấy xe con phía trước hay xe cộ lưu thông tự do.
- Nhận xét nhãn: Cả `bus #1` (`vis=0.987`, 569×240 px) và `person #3` (`vis=0.999`, 40×120 px) đều có mask và box rất chuẩn, không bị nhầm nền hay thiếu nhãn. Do không có vật bị che khuất hay vật quá nhỏ, cả hai nhãn đều đạt chất lượng giữ lại.
- Cần cải thiện kịch bản: Tăng xác suất spawn xe chạy tự do gần camera (bán kính 15–50 m) và thêm xe con phía trước đang chờ/phanh sau xe buýt đúng như mô tả S-01; bổ sung thêm một người đi bộ thứ hai đang ló ra từ phía mũi hoặc đuôi xe buýt.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cùng khu vực tường chắn xám giống `097fbf54.png` (lặp bối cảnh). Đuôi xe buýt leo hẳn lên vỉa hè trái và nằm ngay sau gốc cây; `person #3` bước từ vỉa hè xuống ngay sát bánh sau xe buýt, đúng tinh thần người bất ngờ xuất hiện nhưng vị trí thân cây che đuôi xe chưa tự nhiên. Bên phải có thêm một xe con màu đỏ sẫm chạy ngang ngã rẽ phía trước, khá hợp với kịch bản S-01.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.926`), `person #3` (`vis=1.0`, 44×123 px) và `car #16` (`vis=1.0`, 129×39 px) đều bám sát biên, mask tách chính xác phần thân cây che trước xe buýt. `car #16` ở rìa phải rõ nét và đủ lớn (3.487 px), nên giữ toàn bộ 3 nhãn này.
- Cần cải thiện kịch bản: Dịch tọa độ spawn xe buýt ra giữa lòng đường thay vì đè lên vỉa hè trái; bật ngẫu nhiên danh sách điểm spawn trên toàn `Town03` để tránh lặp lại đoạn đường tường chắn này.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Khu quảng trường gạch lát bên phải với các chậu hoa, độ sáng và phản xạ mặt đường ẩm khá ổn nhưng không thấy mưa rơi rõ ràng. Xe buýt đặt quá gần camera (`713×316 px`), phần mũi và bánh trước chèn lên mép vỉa hè và sát chậu hoa phải, hơi mất tự nhiên; `person #3` đi giữa thân xe. Phía sau gầm xe buýt có một xe con bị che gần hết, và rất xa bên phải dưới gương chiếu hậu có vệt đỏ mờ giống xe/vật thể nền.
- Nhận xét nhãn: `bus #1` (`vis=0.987`) và `person #3` (`vis=0.999`) chuẩn xác. Tuy nhiên `car #4` (`bbox=[444, 295, 77, 5]`, `vis=0.012`, chỉ 55 px) chỉ lộ một dải bánh/gầm cao 5 px dưới gầm xe buýt — nhãn này có `visibility` quá thấp và hình dáng không thể nhận biết là ô tô, **cần lọc bỏ** khi train detector (`min_visible ≥ 0.15–0.2` và `min_area ≥ 20×20 px`). Vệt đỏ xa bên phải dưới gương (khoảng 18×20 px) không có nhãn trong `objects.json` (hoặc `vis=0.0`/tĩnh).
- Cần cải thiện kịch bản: Giữ khoảng cách camera–xe buýt ổn định trong khoảng 10–12 m theo S-01 (ảnh này gần hơn khiến xe buýt chiếm quá khung hình) và ràng buộc xe buýt không đè lên lề quảng trường; đồng thời lọc các box `car` lộ dưới gầm xe buýt (`vis < 0.15`).

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Bối cảnh góc phố dân cư tối trời, có sương nhẹ và mặt đường ướt nhưng vẫn thiếu vệt mưa rơi trực quan theo S-01 (`mưa 42`). Xe buýt nằm chắn ngang vạch đường cong giao lộ, phần đầu vươn sát hàng rào sắt trên lề phải; `person #3` đi bộ gần bánh trước. Không có bất kỳ xe con hay người đi bộ phụ nào khác xuất hiện trong cảnh.
- Nhận xét nhãn: `bus #1` (`vis=0.985`, 628×255 px) và `person #3` (`vis=1.0`, 44×138 px) có mask và bbox sát khít, không phát hiện lỗi thiếu hay sai lớp. Dữ liệu nhãn sạch, giữ lại cả hai đối tượng.
- Cần cải thiện kịch bản: Đặt thêm 1 xe con phía trước hoặc đang tiến tới từ nhánh đường trái để tái hiện tình huống giao thông phức tạp hơn; đa dạng hướng di chuyển của người đi bộ (thêm người bước từ phải sang trái hoặc đứng chờ mép vỉa hè).

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Khu nhà gạch đỏ bên phải, có 1 xe sedan xanh đen (`car #12`) ở rìa trái và 1 xe con ẩn phía sau xe buýt (`car #7`), phản xạ đèn phanh đỏ xuống mặt đường ướt khá tốt. Tuy nhiên `car #12` đang chạy/đỗ đè lên phần vỉa hè bê tông bên trái, còn bánh sau xe buýt cũng sát mép vỉa hè đó, tạo cảm giác bố trí phương tiện thiếu thực tế; vẫn chưa thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.986`), `person #3` (`vis=1.0`), và `car #12` (`vis=0.935`, bị cắt ở biên trái ảnh) gán chính xác. Riêng `car #7` (`[428, 283, 82, 18]`, `vis=0.183`, 885 px) chỉ thò phần bánh và cản dưới gầm xe buýt (chiều cao 18 px, lại dính ngay cạnh chân `person #3`): nên cân nhắc **lọc bỏ** vì quá thấp/dẹt và dễ gây nhiễu false positive dưới gầm xe lớn.
- Cần cải thiện kịch bản: Ràng buộc waypoint cho xe tự do (`car #12`) chỉ chạy đúng trong làn đường chứ không cắt lên vỉa hè; điều chỉnh xe con phía sau ló ra khỏi đuôi hoặc đầu xe buýt tối thiểu 30–40% thân xe thay vì nằm lọt hoàn toàn sau gầm.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: **Lệch kịch bản S-01** vì camera và xe buýt được spawn **bên trong đường hầm**. Không có bầu trời chập tối (`mặt trời -8°`) hay mưa rơi ngoài trời, nhưng sàn hầm lại bóng loáng như đọng nước. Xe buýt đặt vừa khít giữa cột bê tông bên trái và tường gạch men bên phải, bịt kín toàn bộ đường hầm; `person #3` đứng sát đuôi xe gần cột trụ tối.
- Nhận xét nhãn: `bus #1` (`vis=0.986`) và `person #3` (`vis=1.0`) sát vật. Đáng chú ý có `car #2` (`[240, 286, 38, 9]`, `vis=0.031`, 185 px) chỉ lộ một dải xanh nhỏ 38×9 px ngay sau mắt cá chân `person #3` — đây là nhãn rác do che khuất gần như hoàn toàn (`vis=3%`), **bắt buộc phải lọc bỏ**.
- Cần cải thiện kịch bản: Loại bỏ các điểm spawn nằm trong đường hầm (`underpass/tunnel`) khỏi danh sách chọn vị trí cho kịch bản S-01 để đảm bảo đúng điều kiện thời tiết đêm mưa ngoài trời; áp dụng ngưỡng lọc `min_visible ≥ 0.15` cho toàn bộ lớp `car`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố tối với tòa nhà trắng gắn nhiều cục nóng điều hòa bên phải. Đầu xe buýt và bánh trước bên phải leo hẳn lên vỉa hè cao phía trước tòa nhà; `person #3` bước ngang phía trước cửa xe buýt. Ánh sáng đèn pha/đèn đường chiếu khá sáng mặt đường ẩm, không thấy hạt mưa, không có bất kỳ xe con nào khác trong tầm nhìn.
- Nhận xét nhãn: `bus #1` (`vis=0.988`, 614×275 px) và `person #3` (`vis=1.0`, 43×133 px) có mask và box chuẩn xác, không bị sót nhãn. Cả hai box đủ rõ để giữ lại trong tập sạch (sau khi cân nhắc yếu tố xe leo vỉa hè).
- Cần cải thiện kịch bản: Thu hẹp góc quay ngang của xe buýt hoặc dịch tâm spawn lùi về bên trái để cả 4 bánh nằm trên lòng đường nhựa; tăng mật độ xe lưu thông gần camera lên ít nhất 2–4 xe xuất hiện trong khung hình.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu dân cư tối có bãi cỏ bên phải, mũi xe buýt chồm qua mép cỏ và gần chạm vào ngôi nhà phía sau, trong khi góc nhìn cho thấy mặt đường tiền cảnh bị lộ **lưới ô vuông lặp lại (tiling artifact)** của shader đường ướt trông rất giả. `person #3` tiếp tục lặp lại đúng dáng đi cũ ngay trước trục sau xe buýt; không có xe khác xung quanh.
- Nhận xét nhãn: `bus #1` (`vis=0.98`, 604×255 px) và `person #3` (`vis=1.0`, 45×129 px) được bao sát phần nhìn thấy, không sai lớp và không thiếu nhãn nào. Có thể giữ lại nhãn nhưng chất lượng ảnh nền thấp do lỗi texture mặt đường.
- Cần cải thiện kịch bản: Giảm độ bóng/phản xạ đồng đều hoặc thêm nhiễu ngẫu nhiên (`roughness/puddles`) cho mặt đường CARLA để xóa hiện tượng ô vuông lặp lại; tránh spawn xe buýt chắn ngang tại đoạn đường hẹp có bãi cỏ sát nhà dân.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường hai làn cạnh tường gạch và hàng cây, đầu xe buýt lao lên thảm cỏ lề phải sát gốc cây. Tiền cảnh mặt đường tiếp tục lộ rõ các ô vuông bóng loáng lặp lại giống gạch lát mờ, không thấy hạt mưa rơi hay vệt nước bắn. `person #3` bước ngang trước phần đầu xe buýt; không có xe con nào xuất hiện trong khung hình.
- Nhận xét nhãn: `bus #1` (`vis=0.989`, 544×239 px) và `person #3` (`vis=1.0`, 38×115 px) đều sát vật thể và đúng lớp, không có đối tượng nào bị bỏ sót. Cả hai box đều hợp lệ về mặt hình học.
- Cần cải thiện kịch bản: Điều chỉnh vị trí spawn xe buýt không vượt ra ngoài vạch liền trắng bên phải; thêm yếu tố người đi bộ bất ngờ băng từ sau đầu/đuôi xe buýt hoặc người đứng đợi bên lề để đa dạng ngữ cảnh nguy hiểm.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố đô thị nhiều tầng bên phải, xe buýt đặt hơi gần (`680×302 px`) chắn ngang hai làn đường kẻ vạch vàng đôi, mũi xe sát mép vỉa hè. `person #3` đi ngang ngay trước bánh sau xe buýt; mặt đường vẫn có các mảng phản xạ vuông lặp lại và hoàn toàn không thấy hạt mưa rơi. Vẫn không có bất kỳ xe con nào khác hiện diện dù file nhãn liệt kê tới 22 actor `car` bị ẩn.
- Nhận xét nhãn: `bus #1` (`vis=0.978`) và `person #3` (`vis=1.0`, 52×146 px) có mask và box chính xác, không thiếu vật thể nào trong vùng nhìn thấy. Giữ lại cả hai box này.
- Cần cải thiện kịch bản: Đảm bảo khoảng cách camera–xe buýt đúng 10–12 m và chuyển bớt các xe `car` tự do vào đoạn đường phía trước/sau trong tầm FOV 90° thay vì để tất cả rơi ở các nhánh đường khuất (`vis=0.0`).

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Lại lặp đoạn đường tường chắn xám giống `097fbf54.png`, phần dãy nhà mái nhọn phía sau hàng rào cam lặp mẫu giống hệt nhau. Đầu xe buýt đâm sát vào bức tường chắn bên phải khiến đèn pha rọi thành quầng sáng trắng gắt trên tường (rất vô lý); phía sau đuôi xe có một xe con ló đầu ra bên trái và một xe khác ẩn dưới gầm. Không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.989`) và `person #3` (`vis=1.0`) chuẩn xác. `car #17` (`[222, 235, 23, 29]`, `vis=0.265`, 410 px) lộ phần đầu/đèn pha ở mép trái đuôi xe buýt — tuy kích thước hơi nhỏ (`23×29 px`) nhưng là ca che khuất có giá trị cảnh báo sớm, có thể cân nhắc giữ hoặc lọc tùy ngưỡng area (`~400–600 px²`). Riêng `car #2` (`[256, 284, 80, 6]`, `vis=0.028`, 144 px) chỉ là dải 6 px dưới gầm xe buýt nên **cần lọc bỏ**.
- Cần cải thiện kịch bản: Không đặt xe buýt quay đầu vuông góc đâm vào tường chắn; thay vào đó cho xe buýt đỗ song song hoặc chéo nhẹ theo chiều đường để phần đuôi và đầu xe tạo điểm mù tự nhiên cho `car #17` và người đi bộ ló ra.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Cùng bối cảnh tường chắn xám và hàng rào cam như `659549ba.png`, nhưng đặt tại nhánh rẽ nên hợp lý hơn một chút: xe coupe đỏ (`car #14`) chạy trên làn rẽ bên phải, đầu xe buýt dừng ngay mép giao lộ (chưa đâm tường), đuôi xe vẫn chạm nhẹ vỉa hè trái. `person #3` đi ngang giữa đường trước mặt xe buýt; mặt đường bóng loáng nhưng không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.987`), `person #3` (`vis=1.0`, 48×140 px) và `car #14` (`vis=0.968`, 181×59 px, hơi cắt ở biên phải) đều có mask và box ôm sát, không sót nhãn. Đây là một trong số ít ảnh có đủ cả 3 lớp `bus`, `person`, `car` rõ ràng, nên giữ toàn bộ.
- Cần cải thiện kịch bản: Bổ sung hạt mưa/độ mờ sương đúng thông số S-01 và thêm 1 người đi bộ thứ hai ở vùng khuất phía sau hoặc bên phải đầu xe buýt; thay đổi trang phục/giới tính/tuổi của `person #3`.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lại thêm một khung hình tại đúng đoạn tường chắn xám (giống `097fbf54.png` và `659549ba.png`). Bánh sau xe buýt nằm trọn trên mặt vỉa hè bên trái còn đầu xe lại hướng sát vào tường chắn bên phải; `person #3` đi gần bánh trước xe buýt. Ánh sáng đèn đường đủ rõ, mặt đường có vết ẩm nhưng không thấy mưa rơi, và không có bất kỳ xe `car` nào xuất hiện.
- Nhận xét nhãn: `bus #1` (`vis=0.981`, 564×230 px) và `person #3` (`vis=0.999`, 38×122 px) đều chính xác, không có nhãn thừa hoặc sót vật thể nào trong ảnh. Tuy nhiên góc cảnh quá trùng lặp với các ảnh trước đó trong lô.
- Cần cải thiện kịch bản: Hạn chế mật độ lấy mẫu quanh một tọa độ cố định trên Town03 (thêm khoảng cách tối thiểu giữa các frame/kịch bản khác nhau) và loại bỏ điểm spawn có tường chắn sát mép làn đường.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu công viên nhỏ với hàng rào cây xanh rực sáng bất thường, ghế băng và thùng rác nghiêng bên phải. Xe buýt đặt ngang đường, bánh trước leo lên mép vỉa hè phải. Ảnh này hiếm hoi có **2 người**: `person #3` đi gần đầu xe buýt và `person #7` mặc áo xanh đứng thẳng đơ trên vỉa hè phải trông hơi cứng, chưa tự nhiên; không có xe `car` nào và không thấy hạt mưa.
- Nhận xét nhãn: Cả `bus #1` (`vis=0.978`), `person #3` (`vis=1.0`, 48×145 px) và `person #7` (`vis=1.0`, 53×187 px) đều được gán nhãn mask và bbox cực kỳ sát, không sót vật thể nào. Nên giữ đủ cả 3 box, dù `person #7` đang đứng yên trên lề.
- Cần cải thiện kịch bản: Giảm ánh sáng nhân tạo quá gắt lên hàng cây/vỉa hè vào ban đêm để hợp độ tối `-8°`; gán hành vi di chuyển hoặc chuẩn bị sang đường cho `person #7` thay vì đứng yên một chỗ, và bổ sung thêm xe con trên đường.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường nhiều làn cạnh tường gạch bên phải và cầu vượt thép mờ xa bên trái. Xe buýt chắn ngang gần hết mặt đường, đầu xe sát lề phải; tiền cảnh mặt đường lộ mảng phản chiếu ô vuông rất rõ. `person #3` đi ở phía bên trái gần bánh sau xe buýt; không thấy hạt mưa và hoàn toàn không có xe con nào trong khung hình.
- Nhận xét nhãn: `bus #1` (`vis=0.984`, 656×298 px) và `person #3` (`vis=1.0`, 53×148 px) gán nhãn chính xác, không thiếu vật thể. Hai box đủ lớn và rõ nét để giữ lại.
- Cần cải thiện kịch bản: Khắc phục artifact ô vuông trên shader mặt đường ướt; sinh thêm xe con chạy phía sau hoặc đối diện và đặt thêm người đi bộ bị che khuất một phần phía sau đuôi xe buýt.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường phố tối có vạch mũi tên rẽ phải và hàng rào trắng bên phải, cây cối hai bên. Đuôi xe buýt vươn qua mép vỉa hè lát gạch bên trái còn đầu xe chạm sát hàng rào trắng bên phải; `person #3` đi ngang trước thân xe. Mặt đường phản chiếu mềm hơn nhưng vẫn thiếu hẳn hạt mưa rơi và không có xe con nào đi cùng làn hoặc ngược chiều.
- Nhận xét nhãn: `bus #1` (`vis=0.986`, 726×292 px) và `person #3` (`vis=1.0`, 52×163 px) đều bám sát đối tượng, không sai lớp và không sót đối tượng ẩn hiện nào khác. Giữ nguyên hai nhãn này.
- Cần cải thiện kịch bản: Thu ngắn hoặc xoay góc xe buýt (chếch 20–45°) để không chiếm hết từ vỉa hè trái sang hàng rào phải; bổ sung xe con phía trước xe buýt hoặc xe đang tới gần.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Nút giao có đèn đỏ và vạch dừng ngang khá hợp lý để đặt xe buýt băng qua, ánh sáng chập tối đạt hơn các cảnh sáng gắt khác nhưng vẫn thiếu hạt mưa rơi và sương hơi yếu. Xe buýt đặt chính giữa nút giao song song vạch dừng, `person #3` bước ngay trên vạch dừng trước cửa xe; tuy nhiên cả ngã tư rộng lớn lại không có bất kỳ xe con nào đang chờ đèn hay chạy ngang.
- Nhận xét nhãn: `bus #1` (`vis=0.988`, 582×237 px) và `person #3` (`vis=1.0`, 27×126 px) đều có box và mask sát vật, không thiếu nhãn. Nên giữ lại cả hai nhãn; tỷ lệ người hơi mảnh theo góc nghiêng bước đi nhưng hoàn toàn rõ ràng.
- Cần cải thiện kịch bản: Với bối cảnh ngã tư đèn đỏ, nên spawn 2–3 xe con dừng chờ ở làn bên cạnh hoặc đang rẽ vào giao lộ để tăng độ chân thực và khó cho bài toán nhận diện.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Bên dưới cầu vượt thép kết cấu vàng xám. Góc phải phía trước xe buýt **đâm hoặc kẹt sát vào trụ cầu bê tông lớn** (gương và góc kính chắn gió lấp sau/chạm trụ cầu), còn thân xe nằm ngang chắn hết đường. `person #3` đi ngang gần bánh trước; mặt đường dưới gầm cầu có bóng đèn đường nhưng không thấy mưa rơi và vắng bóng xe con.
- Nhận xét nhãn: `bus #1` (`vis=0.986`, 594×258 px) và `person #3` (`vis=1.0`, 41×128 px) sát vật thể, dù trụ cầu ở góc phải hơi che mép gương/mũi xe (`vis` giảm nhẹ còn 0.986). Không có nhãn thừa hay thiếu, giữ lại được về mặt nhãn nhưng cảnh bố trí xe đụng trụ cầu thiếu tự nhiên.
- Cần cải thiện kịch bản: Kiểm tra vùng va chạm quanh các trụ cầu vượt (`bridge pillars`) trước khi đặt xe buýt; tận dụng chính trụ cầu làm vật che khuất một phần cho người đi bộ phụ thay vì để xe buýt tông vào trụ.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Dưới cầu vượt thép tại ngã tư, phía sau nền có hai ngôi nhà lặp giống hệt nhau. `person #3` băng ngang gần đuôi xe buýt, đồng thời bên trái phía sau đuôi xe buýt có một xe con xanh sẫm (`car #4`) bật đèn pha ló đầu ra — đây là ca che khuất/nguy hiểm khá sát kịch bản S-01. Tuy nhiên không thấy hạt mưa rơi rõ rệt.
- Nhận xét nhãn: `bus #1` (`vis=0.985`), `person #3` (`vis=1.0`) và `car #4` (`vis=0.58`, 129×77 px, 6.502 px) đều rất chuẩn, `car #4` là ca bị che 42% rất đáng giữ để train. Ngược lại, `car #2` (`[307, 294, 6, 2]`, `vis=0.001`, chỉ 9 px) là một chấm nhỏ 6×2 px giữa chân người và bánh sau xe buýt — **nhãn rác cần lọc bỏ hoàn toàn**.
- Cần cải thiện kịch bản: Bật bộ lọc `min_area_px2 ≥ 400` và `min_visible ≥ 0.15` để tự động loại các mảnh vỡ mask như `car #2`; tăng hiệu ứng mưa rơi dưới ánh đèn pha của `car #4` để tạo phản chiếu chân thực hơn.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: **Lệch kịch bản S-01** vì đặt trong đường hầm kín giống `40394169.png`. Trụ hầm bê tông lớn bên trái che khuất khoảng 14% phần đuôi xe buýt (`bus #1 vis=0.862`), đầu xe gần chạm tường gạch men bên phải; mặt đường hầm bóng ướt dù ở trong mái che. `person #3` đi gần đầu xe, không có xe con nào khác xuất hiện.
- Nhận xét nhãn: Mask `bus #1` cắt rất chuẩn theo mép trụ bê tông bên trái nhưng box tổng vẫn kéo sát phần nhìn thấy ở mép trụ (`vis=0.862`, vẫn nên giữ); `person #3` (`vis=1.0`, 44×137 px) sát người, không thiếu nhãn vật nào khác.
- Cần cải thiện kịch bản: Cấm spawn kịch bản mưa ngoài trời S-01 bên trong đường hầm; nếu muốn có dữ liệu hầm tối, tách riêng thành một kịch bản không mưa với xe buýt chạy xuôi làn thay vì nằm chắn ngang giữa các cột hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới dầm cầu vượt thép (cảnh gần giống `a126bc19.png` và `d5f2d73a.png`, lặp bối cảnh). Xe buýt đặt ngang đường với bánh trước bên phải trèo hẳn lên vỉa hè bê tông trước cửa tòa nhà gạch đỏ; `person #3` đi ở chính giữa phía trước xe buýt. Mặt đường hơi bóng ẩm nhưng không có hạt mưa, không có xe con hay người đi bộ nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.984`, 683×282 px) và `person #3` (`vis=1.0`, 49×153 px) có mask và box rất sát, không phát hiện sót nhãn hay sai lớp. Cả hai nhãn đều rõ nét để giữ lại.
- Cần cải thiện kịch bản: Kiểm tra giới hạn làn đường khi đặt xe buýt để bánh trước không leo vỉa hè; dịch xa hơn khỏi vùng cầu vượt đã xuất hiện ở nhiều frame trước và thêm 1–2 xe đang di chuyển ở làn đối diện.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: **Lỗi nặng cả về kịch bản lẫn vật lý (clipping nghiêm trọng)**: trong đường hầm tối, **cột trụ bê tông lớn xuyên thẳng qua giữa thân xe buýt**, chia đôi chiếc xe buýt thành hai khúc; đồng thời `person #3` đứng/bước sát cạnh cột trụ trong vùng rất tối khó quan sát bằng mắt thường. Sai hoàn toàn với kịch bản S-01 ngoài trời mưa chập tối.
- Nhận xét nhãn: Về mặt kỹ thuật, mask của `bus #1` (`vis=0.66`) tách đúng hai phần thân xe thò ra hai bên cột và `person #3` (`vis=1.0`) vẫn bám sát dáng người dù tối. Tuy nhiên box `bus #1` trùm qua cả cây cột lớn giữa xe và ảnh sai vật lý nặng nên **nên loại bỏ cả frame này** khỏi tập huấn luyện chính (hoặc không dùng ở trạng thái xuyên cột).
- Cần cải thiện kịch bản: Bắt buộc kiểm tra giao cắt hình học (bounding box xe buýt không được chạm trụ hầm/tòa nhà/cây cối) trước khi lưu frame, đồng thời loại bỏ hoàn toàn các vị trí trong đường hầm khỏi S-01.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư có vạch kẻ cho người đi bộ ban đêm khá sát tinh thần kịch bản S-01: độ tối và sương nhẹ hợp lý, phía trước đầu xe buýt có xe con đỏ (`car #6`) bật đèn pha ló đầu ra, còn `person #3` băng ngang gần vạch qua đường trước mặt xe buýt. Tuy vậy vẫn chưa thấy hạt mưa rơi trong không khí.
- Nhận xét nhãn: `bus #1` (`vis=0.987`), `person #3` (`vis=1.0`) và `car #6` (`vis=0.457`, 57×36 px, 1.334 px — ca che khuất vừa phải phía trước đầu xe buýt) đều gán tốt và đáng giữ. Riêng `car #2` (`[294, 283, 3, 3]`, `vis=0.002`, 7 px) chỉ là 1 đốm pixel `3×3 px` sát bánh sau xe buýt — **nhãn lỗi cần lọc bỏ**.
- Cần cải thiện kịch bản: Thiết lập lọc `min_area_px2 ≥ 400` và `min_visible ≥ 0.15` cho `car` để loại bỏ `car #2`; thêm người đi bộ thứ hai ở rìa phải hoặc sau đầu xe buýt đang chuẩn bị sang đường trên vạch zebra.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Lặp lại đoạn đường dưới cầu vượt thép giống `b5167bd2.png` (chỉ dịch góc nhìn một chút), bánh trước bên phải xe buýt vẫn leo lên vỉa hè. `person #3` bước trước thân xe; mặt đường tiền cảnh lộ rõ các ô vuông bóng loáng lặp lại. Phía xa tít bên trái dưới cầu vượt có một chấm xe nhỏ (`car #4`).
- Nhận xét nhãn: `bus #1` (`vis=0.987`) và `person #3` (`vis=1.0`, 48×146 px) chuẩn xác. Riêng `car #4` (`[113, 230, 9, 4]`, `vis=1.0`, 27 px) tuy không bị che khuất (`vis=1.0`) nhưng kích thước chỉ `9×4 px` (diện tích 27 px²), mắt thường không thể phân biệt là ô tô hay vật thể nền — **nên lọc bỏ theo ngưỡng kích thước tối thiểu** (`≥ 20×20 px` hoặc `400 px²`).
- Cần cải thiện kịch bản: Đưa ra khỏi vị trí cầu vượt lặp lại; đặt thêm 1–2 xe ở cự ly 15–40 m để có kích thước rõ nét hơn thay vì ở xa tít `9×4 px`, và áp dụng bộ lọc diện tích tối thiểu cho mọi lớp.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Lối vào đường hầm tối om, bức tường bên trái che mất 20% phần đuôi xe buýt, mũi xe lại chĩa sát tường hầm bên phải. `person #3` đứng ở vùng rìa tối bên trái ngay sát bánh sau xe buýt, gần như chìm vào bóng đen rất khó nhận diện; ngoài ra cảnh hầm tiếp tục sai kịch bản trời mưa ngoài phố S-01 và không có xe cộ nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.797`) và `person #3` (`vis=1.0`, 29×131 px) có mask chính xác; `person #3` là ca ánh sáng cực yếu khá thú vị nếu giữ lại để đánh giá độ nhạy ban đêm, nhưng do nằm trong hầm sai S-01 và xe buýt chặn ngang lối vào hầm vô lý nên giá trị tổng thể của frame thấp.
- Cần cải thiện kịch bản: Loại bỏ khu vực cửa hầm/trong hầm khỏi kịch bản S-01; tăng cường độ sáng đèn pha của xe ego (đang gắn camera) hoặc đèn đường ngoài trời để phần chân/thân người đi bộ ở rìa tối vẫn giữ được độ tương phản hợp lý.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Ngã tư đô thị ban đêm có tòa nhà cao tầng bên phải, xuất hiện **2 người**: `person #3` đi ngang sát đầu xe buýt và `person #29` mặc áo caro đứng quay lưng trên vỉa hè bên phải. Xe buýt đặt hơi gần (`670×274 px`) chắn ngang cả hai làn, đầu xe gần vỉa hè phải; không có xe `car` nào và vẫn thiếu hiệu ứng mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.0`, 53×152 px) và `person #29` (`vis=0.999`, 40×92 px) đều có mask và box ôm sát, không sai lớp và không bị thiếu nhãn. Cả 3 box đều rõ ràng, nên giữ toàn bộ.
- Cần cải thiện kịch bản: Cho `person #29` quay mặt hoặc di chuyển theo hướng sang đường thay vì đứng bất động quay lưng; bổ sung 1–2 xe ô tô con trên đường và bật hiệu ứng hạt mưa/sương nhẹ đúng S-01.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư rộng chập tối, đầu xe buýt đặt sát sạt cột đèn tín hiệu màu trắng bên vỉa hè phải (gương chiếu hậu gần chạm cột), đuôi xe vươn tới mép dải phân cách trái. `person #3` bước ngang trước trục bánh sau xe buýt; mặt đường bóng loáng phản chiếu đèn nhưng không thấy hạt mưa rơi, hoàn toàn vắng bóng xe `car`.
- Nhận xét nhãn: `bus #1` (`vis=0.982`, 598×245 px) và `person #3` (`vis=1.0`, 40×131 px) được gắn mask và bbox chính xác, không sót đối tượng nào. Có thể giữ hai nhãn này.
- Cần cải thiện kịch bản: Thêm khoảng đệm an toàn với cột đèn giao thông/biển báo khi spawn xe buýt; tăng mật độ xe lưu thông gần camera và bổ sung nhân vật người đi bộ đa dạng hơn (trẻ em, người mặc áo mưa, người mang ô hoặc đồ tối màu).

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lặp lại đúng đoạn đường tường chắn xám như `097fbf54.png`, `659549ba.png`, `72f550e0.png`. Đầu xe buýt quay thẳng sát vào bức tường chắn bên phải khiến đèn pha tạo quầng sáng chói tròn trên tường; `person #3` đi bộ gần bánh trước xe buýt, mặt đường có mảng phản chiếu ô vuông mờ. Dưới gầm đuôi xe buýt lộ nhẹ bánh xe của một ô tô bị khuất phía sau.
- Nhận xét nhãn: `bus #1` (`vis=0.985`) và `person #3` (`vis=1.0`, 38×117 px) sát vật. Tuy nhiên `car #2` (`[295, 278, 81, 11]`, `vis=0.094`, 428 px) chỉ lộ một dải lốp/gầm cao 11 px dưới đuôi xe buýt (`vis < 0.1`), không đủ thông tin nhận dạng nên **cần lọc bỏ**.
- Cần cải thiện kịch bản: Loại bỏ các vị trí spawn quay ngang đâm tường chắn; giảm tỷ lệ lặp khung cảnh trên Town03 và tăng thêm tình huống người đi bộ ló ra từ sau xe buýt đang đỗ song song lề đường.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 
  1. **Đặt xe buýt vô lý và lỗi va chạm hình học:** Ở gần như toàn bộ 30 ảnh, xe buýt bị đặt vuông góc 90° chắn ngang cả 2 chiều đường; nhiều ảnh bánh/đầu xe leo vỉa hè (`1ec8b76a`, `2b359456`, `4cdef839`, `506e3c94`, `5b7d2bfe`, `72f550e0`, `8a6f0943`, `96ed17c4`, `b5167bd2`, `d5f2d73a`), đâm sát tường chắn (`659549ba`, `f49a4e3a`), hoặc **xuyên thân cây / cột hầm / cột cầu** (`097fbf54`, `ba18d40f`, `a126bc19`). Thậm chí 4/30 ảnh rơi hẳn vào trong đường hầm (`40394169`, `aa16401a`, `ba18d40f`, `dc597ecd`), sai hoàn toàn bối cảnh trời mưa ngoài trời.
  2. **Đơn điệu nhân vật, bối cảnh và thiếu mật độ giao thông:** Toàn bộ 30/30 ảnh chỉ lặp lại duy nhất một model người đi bộ chính (`person #3` mặc bộ đồ bảo hộ nâu vàng) ở cùng một tư thế đi bộ trước thân xe buýt; chỉ có 2 ảnh (`8a6f0943`, `e04b23dc`) có thêm người đứng yên trên vỉa hè và không có ca người phụ khuất sau xe buýt như S-01 mô tả. Mật độ `car` nhìn thấy cực thấp (chỉ 9/30 ảnh có box `car`, hầu hết các actor còn lại đều `visibility=0.0`); nhiều ảnh lặp đi lặp lại cùng đoạn đường tường chắn xám hoặc gầm cầu vượt thép.
  3. **Mưa không đạt và nhãn rác do che khuất dưới gầm xe:** Thông số S-01 yêu cầu `mưa 42, sương 12`, nhưng trên ảnh RGB không thấy hạt mưa rơi hay vệt nước trên kính mà chỉ có mặt đường bóng loáng (thậm chí lộ lỗi **lưới ô vuông phản xạ** ở `506e3c94`, `5b7d2bfe`, `6274601d`, `8ebd5b5d`, `d5f2d73a`). Về nhãn, có tới 6 ảnh tồn tại box `car` siêu nhỏ/bị che gần hết dưới gầm xe buýt hoặc ở xa tít (`2b359456`, `3c3a5540`, `40394169`, `659549ba`, `cac46a37`, `d5f2d73a`, `f49a4e3a` — `vis` từ `0.001` đến `0.183`, hoặc kích thước `3×3 px`, `9×4 px`) cần được lọc bỏ.
- Tình huống còn thiếu: 
  - Người đi bộ (đặc biệt là **trẻ em**) bất ngờ bước/chạy ra từ phía sau một **xe buýt đang đỗ gọn bên lề đường** (chứ không phải xe buýt chắn ngang đường).
  - Người đi bộ/người đi xe máy ban đêm mưa lớn có **ánh đèn pha chói, bóng đổ, vệt mưa và phản xạ loang lổ trên đường nhựa thực tế** (bối cảnh Việt Nam).
  - Ngõ hẹp ban ngày nhiều xe đỗ hai bên lề che khuất tầm nhìn và nhiều người đi bộ.
  - Điều kiện tầm nhìn kém như **sương mù dày đặc** hoặc **ngược sáng** (mặt trời chiếu thẳng hoặc đèn pha ngược chiều).
  - Giao thông **giờ tan tầm đông đúc** (nhiều ô tô, xe buýt, người đi bộ/xe hai bánh xen kẽ nhau) thay vì đường phố vắng tanh chỉ có 1 xe buýt và 1 người.
- Đề xuất kịch bản cho lần chạy sau: 
  - **Vị trí & góc xe buýt:** Chỉ spawn xe buýt ở các đoạn đường rộng ≥ 2 làn, không thuộc đường hầm (`exclude tunnels`), kiểm tra collision với cây/cột/vỉa hè (`margin ≥ 0.5 m`), và đổi góc đặt thành đỗ sát lề phải (`yaw` lệch `0–20°`) hoặc rẽ qua giao lộ thay vì nằm chắn ngang 90°.
  - **Đa dạng tác nhân & mật độ:** Xoay vòng ngẫu nhiên 10–15 blueprint người đi bộ (độ tuổi, trang phục sáng/tối, mang ô/balo) và thêm 1–2 người đi bộ ở trạng thái bị xe buýt che một phần (`visibility 0.3–0.7`); tập trung spawn 30–40 xe tự do trong bán kính 60 m quanh camera để khung hình có ít nhất 2–5 `car` rõ nét.
  - **Thời tiết & hậu xử lý nhãn:** Bật particle mưa rơi + post-process giọt nước/nhòe kính (`raindrop` / motion blur), tăng `fog_density` lên `20–30`, giảm độ bóng đồng nhất của mặt đường để tránh tiling ô vuông; đồng thời áp dụng bộ lọc nhãn sau xuất với `min_visible ≥ 0.15` và `min_area_px2 ≥ 400` (tối thiểu `20×20 px`) để loại bỏ các mảnh gầm xe dưới xe buýt và xe quá nhỏ ở xa.
