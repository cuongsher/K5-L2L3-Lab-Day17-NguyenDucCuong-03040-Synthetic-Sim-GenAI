# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, đường ướt nhưng không thấy mưa rơi. Xe buýt chắn ngang, người đi bộ băng qua ngay trước thân xe, nhìn rõ toàn thân. Đuôi xe buýt lấn lên vỉa hè sát nhà. Đúng ý S-01 (xe buýt chắn, người băng qua) nhưng thiếu mưa và không có xe con phía trước.
- Nhận xét nhãn: Box và mask xe buýt, người đều sát. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa lên mức mưa to để nhìn thấy hạt mưa. Đặt xe buýt cách xa vỉa hè hơn.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đêm, có đèn đường, tường đá bên phải, mặt đường ướt rõ. Một cái cây đâm xuyên qua nóc và thân xe buýt, nhìn rất giả. Người đứng sát đầu xe, không bị che. Đúng bố cục S-01 nhưng cảnh bị lỗi.
- Nhận xét nhãn: Mask xe buýt bị thủng đúng chỗ cây xuyên qua. Box người sát. Nên lọc cả ảnh vì cảnh không thật.
- Cần cải thiện kịch bản: Kiểm tra va chạm khi đặt xe buýt, không đặt ở chỗ có cây.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng, khá sáng so với chập tối, không thấy mưa. Người đi giữa thân xe buýt, nhìn rõ. Không có xe con nào trong khung, nhà cao tầng ở xa. Có xe buýt và người như S-01 nhưng cảnh trống, thiếu xe con.
- Nhận xét nhãn: Box và mask sát. Nhãn đủ.
- Cần cải thiện kịch bản: Hạ thấp góc mặt trời cho tối hơn. Cho xe chạy gần camera để có xe con trong khung.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Chập tối, có một xe con đỏ đỗ phía xa bên phải. Người đứng sát gốc cây bên trái, trước đuôi xe buýt. Thân cây che một phần đuôi xe buýt, đuôi xe lấn lên vỉa hè. Có thêm xe con nên gần S-01 hơn các ảnh khác.
- Nhận xét nhãn: Box xe con đỏ và người sát. Mask xe buýt bị cây cắt đúng chỗ.
- Cần cải thiện kịch bản: Giữ ảnh. Thêm vài frame người đang bước ra từ sau đuôi xe buýt để có ca bị che một phần.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt quá gần camera, che gần hết khung. Đầu xe nằm trên vỉa hè, bánh trước lơ lửng. Người đứng giữa thân xe, nhìn rõ. Có chậu hoa và nhà cao tầng bên phải. Xe buýt gần hơn mức S-01 yêu cầu.
- Nhận xét nhãn: Có một box xe con chỉ là vệt mỏng dưới gầm xe buýt, gần như không thấy: nên lọc. Box người và xe buýt sát.
- Cần cải thiện kịch bản: Lùi xe buýt ra đúng khoảng cách kịch bản và cho bánh xe chạm đất.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Ảnh tối, đường vắng, nhà một tầng bên phải, đường chỉ hơi ướt, không thấy mưa. Người đi gần đầu xe buýt, không bị che. Đúng bố cục S-01 nhưng gần như giống hệt ảnh 01 và 03.
- Nhận xét nhãn: Box sát. Không có vật nào khác. Nhãn đủ.
- Cần cải thiện kịch bản: Đổi góc xe buýt hoặc góc camera giữa các frame cho đỡ lặp.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đêm, có xe con đỗ bên trái, đèn hậu đỏ phản chiếu xuống đường ướt nên trông giống trời mưa nhất lô. Người đi trước thân xe buýt, nhìn rõ. Có xe con nên khá đúng S-01.
- Nhận xét nhãn: Box xe con bên trái sát. Có một box xe con nhỏ dưới gầm xe buýt, gần như bị che hết: nên lọc. Box người sát.
- Cần cải thiện kịch bản: Giữ ảnh. Thêm xe đỗ ven đường như ảnh này ở các frame khác.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Dưới gầm cầu, đèn huỳnh quang sáng, mặt đường ướt phản chiếu rõ. Người đứng sát cột cầu bên trái, không bị che. Đầu xe buýt đâm vào tường gạch bên phải. Ánh sáng khác hẳn các ảnh khác.
- Nhận xét nhãn: Có một box xe con rất nhỏ dưới gầm xe buýt: nên lọc. Box người sát.
- Cần cải thiện kịch bản: Giữ ảnh vì ánh sáng lạ. Xoay hoặc dịch xe buýt để không đâm vào tường.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Ảnh sáng, giống hoàng hôn hơn là chập tối. Đầu xe buýt đâm vào trong nhà bên phải, nhìn rất giả. Người đi trước bánh trước, không bị che. Lỗi hình học nên không đạt S-01.
- Nhận xét nhãn: Box sát, nhưng phần đầu xe nằm trong tường vẫn được tính là nhìn thấy. Nên lọc cả ảnh.
- Cần cải thiện kịch bản: Kiểm tra va chạm xe buýt với nhà. Hạ góc mặt trời cho tối hơn.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong, nhiều cây và nhà thấp, ảnh tối, không thấy mưa. Người đứng trước bánh sau xe buýt, nhìn rõ. Đúng bố cục S-01, bối cảnh đường cong khác các ảnh còn lại.
- Nhận xét nhãn: Box và mask sát. Nhãn đủ.
- Cần cải thiện kịch bản: Giữ ảnh. Thêm vài frame xe đang vào cua.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường thẳng, có cây lá vàng và tường gạch bên phải, đường hơi ướt. Bánh trước xe buýt nhấc khỏi mặt đất. Người đi giữa thân xe, không bị che. Đúng bố cục S-01 nhưng xe buýt đặt lỗi.
- Nhận xét nhãn: Box và mask sát. Nhãn đủ.
- Cần cải thiện kịch bản: Cho xe buýt chạm đất trước khi chụp. Đổi vị trí người cho khác các ảnh trước.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Khu chung cư, ảnh sáng. Xe buýt rất gần camera, chiếm gần hết khung. Người đứng sát bánh trước, gần như dính vào xe. Đúng ý S-01 nhưng xe buýt gần hơn yêu cầu.
- Nhận xét nhãn: Box người và xe buýt sát, mask xe buýt đã trừ phần người đứng trước. Nhãn đủ.
- Cần cải thiện kịch bản: Lùi xe buýt ra đúng khoảng cách kịch bản.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đêm, đường ướt rõ. Trên tường bên phải có một đốm đèn rất chói, chắc là đèn pha của xe bị xe buýt che. Người đi trước thân xe buýt, nhìn rõ. Có ca chói đèn, khá đúng không khí S-01.
- Nhận xét nhãn: Có hai box xe con rất nhỏ, một ở mép trái và một dưới gầm xe buýt, gần như không thấy: nên lọc. Xe gây chói không có box vì bị che hết, đúng.
- Cần cải thiện kịch bản: Giữ ảnh làm ca chói đèn. Thêm vài frame chiếc xe đó ló ra một nửa khỏi đuôi xe buýt.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đêm, tường cao, cột đèn bên trái. Có xe con đỏ đỗ bên phải phía sau xe buýt. Người đi trước thân xe buýt, không bị che. Có xe con nhưng là xe đỗ ở rìa, không phải xe phía trước như S-01.
- Nhận xét nhãn: Box xe con đỏ và người sát. Nhãn đủ.
- Cần cải thiện kịch bản: Giữ ảnh. Thêm một xe con chạy trong làn phía trước camera.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tường đá và đèn đường giống hệt ảnh 02. Người đứng sát đầu xe buýt, không bị che. Không có xe khác. Đúng bố cục S-01 nhưng nền bị lặp.
- Nhận xét nhãn: Box và mask sát. Nhãn đủ.
- Cần cải thiện kịch bản: Lấy cảnh ở nhiều chỗ khác nhau trên bản đồ hoặc đổi bản đồ.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu dân cư, có ghế và thùng rác. Có thêm một người phụ nữ đứng trên vỉa hè bên phải, khác hẳn người chính. Người chính đứng cạnh đầu xe buýt. Đúng S-01 và có thêm người, đa dạng hơn.
- Nhận xét nhãn: Box cả hai người đều sát. Nhãn đủ.
- Cần cải thiện kịch bản: Giữ ảnh. Cho nhiều người đi bộ xuất hiện gần camera hơn.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt bị nghiêng, đầu xe hạ thấp, bánh lơ lửng. Người đi trước bánh sau, nhìn rõ. Tường gạch bên phải, đường hơi ướt. Đúng bố cục S-01 nhưng xe buýt đặt lỗi.
- Nhận xét nhãn: Box và mask sát. Nhãn đủ.
- Cần cải thiện kịch bản: Cho xe buýt đứng thẳng, bánh chạm đất.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Khu dân cư có hàng rào gỗ, mũi tên rẽ trên đường, ảnh khá sáng. Người đi giữa đường, không bị che. Không có xe khác. Đúng bố cục S-01 nhưng giống nhiều ảnh khác.
- Nhận xét nhãn: Box và mask sát. Nhãn đủ.
- Cần cải thiện kịch bản: Đổi góc nhìn camera ở một số frame cho vật có kích thước khác nhau.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn đỏ, nhà phố bên phải, ảnh tối. Xe buýt hơi nhấc bánh. Người đi giữa thân xe, nhìn rõ. Không có xe nào dù đang ở ngã tư. Thiếu xe con so với S-01.
- Nhận xét nhãn: Box người hơi hẹp nhưng vẫn sát. Nhãn đủ.
- Cần cải thiện kịch bản: Thêm xe dừng chờ đèn đỏ ở ngã tư.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới cầu cạn, cột bê tông bên phải. Đầu xe buýt đâm vào cột, bánh sau lơ lửng. Người đứng trước bánh trước, không bị che. Lỗi hình học nên không đạt S-01.
- Nhận xét nhãn: Box và mask sát, nhưng nên lọc ảnh vì cảnh bị lỗi.
- Cần cải thiện kịch bản: Kiểm tra va chạm xe buýt với cột cầu khi đặt xe.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đêm, cầu cạn phía sau. Có xe con đen bật đèn pha bên trái, khuất một phần sau xe buýt. Người đi trước bánh trước, nhìn rõ. Có xe con và đèn chói, khá đúng S-01.
- Nhận xét nhãn: Box xe con đen sát. Có một box xe con siêu nhỏ gần như không thấy: nên lọc. Box người sát.
- Cần cải thiện kịch bản: Giữ ảnh. Thêm nhiều xe bật đèn như ảnh này.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, đèn huỳnh quang. Cột lớn bên trái che đuôi xe buýt. Người đi trước đầu xe, không bị che. Có ca xe buýt bị che, đúng tinh thần S-01.
- Nhận xét nhãn: Mask xe buýt bị cột cắt đúng chỗ, box sát. Nhãn đủ.
- Cần cải thiện kịch bản: Giữ ảnh làm ca bị che. Thêm vài frame người đi ra từ sau cột.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Ảnh sáng nhất lô, không giống chập tối mưa. Bãi cỏ và ghế bên trái, dãy garage bên phải. Người đi giữa thân xe buýt, không bị che. Sai thời điểm so với S-01.
- Nhận xét nhãn: Box và mask sát. Nhãn đủ.
- Cần cải thiện kịch bản: Hạ góc mặt trời cho tối hơn.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm, rất tối. Cột cầu che khúc giữa xe buýt. Người đứng sát chân cột, chìm trong bóng tối, mắt thường gần như không thấy. Ca khó, rất hợp với S-01.
- Nhận xét nhãn: Mask xe buýt bị cột cắt đúng. Nhãn ghi người nhìn thấy đủ vì không bị vật che, nhưng thực tế quá tối để nhận ra. Vẫn nên giữ làm ca khó.
- Cần cải thiện kịch bản: Giữ ảnh. Ghi chú thêm những ảnh quá tối để lọc khi cần.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Tối, có vạch đi bộ và vòng xuyến bên phải. Một xe phía sau xe buýt bật đèn, khuất một nửa. Người đi trước đầu xe buýt, nhìn rõ. Có vạch đi bộ nên rất đúng cảnh băng qua đường của S-01.
- Nhận xét nhãn: Box xe con bên phải sát. Có một box xe con siêu nhỏ gần như không thấy: nên lọc. Box người sát.
- Cần cải thiện kịch bản: Giữ ảnh. Chọn nhiều chỗ có vạch đi bộ hơn.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu có khung thép, đường hơi ướt. Người đi giữa thân xe buýt, không bị che. Có một xe con rất nhỏ ở xa bên trái. Đúng bố cục S-01.
- Nhận xét nhãn: Box xe con ở xa quá nhỏ: nên lọc. Box người và xe buýt sát.
- Cần cải thiện kịch bản: Khi xuất nhãn, tự bỏ các vật quá nhỏ.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Rất tối, tường đen bên trái che đuôi xe buýt. Người đứng sát tường, chìm trong bóng tối, khó nhận ra. Ca khó, hợp với S-01.
- Nhận xét nhãn: Mask xe buýt bị tường cắt đúng. Nhãn ghi người nhìn thấy đủ nhưng thực tế rất khó thấy.
- Cần cải thiện kịch bản: Giữ ảnh. Thêm frame có đèn xe chiếu vào để người hiện ra một phần.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Khu nhà cao tầng. Có thêm một người đứng trên vỉa hè bên phải. Người chính đứng sát đầu xe buýt, không bị che. Đúng S-01 và có thêm người.
- Nhận xét nhãn: Box cả hai người sát. Nhãn đủ.
- Cần cải thiện kịch bản: Giữ ảnh. Đổi trang phục, dáng người chính vì ảnh nào cũng là một người áo nâu.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn giao thông, ảnh tối vừa. Xe buýt hơi nhấc bánh trước. Người đi trước bánh sau, nhìn rõ. Không có xe khác. Thiếu xe con so với S-01.
- Nhận xét nhãn: Box và mask sát. Nhãn đủ.
- Cần cải thiện kịch bản: Đổi kiểu người đi bộ giữa các frame. Thêm xe ở ngã tư.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tường đá có đốm đèn chói giống ảnh 13, cột đèn bên trái. Người đi giữa thân xe buýt, không bị che. Đúng bố cục S-01 nhưng nền lặp lại.
- Nhận xét nhãn: Có một box xe con nhỏ dưới gầm xe buýt, gần như bị che hết: nên lọc. Box người sát.
- Cần cải thiện kịch bản: Bớt số frame chụp ở cùng một chỗ.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Cảnh lặp lại: ảnh nào cũng một người áo nâu, cùng xe buýt đứng ngang đường, cùng góc nhìn, nhiều nền trùng nhau. (2) Xe buýt đặt lỗi: đâm vào cây, tường, cột (02, 08, 09, 20) hoặc bánh lơ lửng, lấn vỉa hè (05, 11, 17, 19, 29). (3) Không thấy mưa rơi, chỉ thấy đường ướt; có ảnh quá sáng (09, 23), có ảnh quá tối (24, 27). Ngoài ra nhiều box xe con rất nhỏ dưới gầm xe buýt cần lọc.
- Tình huống còn thiếu: Chưa có ảnh nào người bị xe buýt che một phần, trong khi đây là ý chính của S-01. Không thấy xe con chạy phía trước. Thiếu trẻ em, nhiều người cùng lúc, người đi xe máy, xe buýt đứng chéo và cảnh xe vào cua.
- Đề xuất kịch bản cho lần chạy sau: Tăng mưa lên mức mưa to, hạ góc mặt trời cho đúng chập tối. Đặt xe buýt chạm đất, không chạm vật khác và xoay nhiều góc. Cho người bước ra từ sau đầu hoặc đuôi xe buýt ở nhiều frame. Đổi nhiều kiểu người đi bộ, thêm trẻ em. Thêm một xe con chạy phía trước. Lấy cảnh ở nhiều chỗ và nhiều bản đồ. Khi xuất nhãn, bỏ vật quá nhỏ hoặc gần như bị che hết.
