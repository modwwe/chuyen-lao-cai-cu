# Hướng dẫn dùng bộ dữ liệu cho dựng cảnh

Phạm vi: toàn khuôn viên và nội thất các khu chính. Đây là tài liệu chuẩn bị, chưa phải thiết kế game hay mô hình trường.

## 1. Chọn thời điểm và nguồn

Lấy **cơ sở đang sử dụng** làm đích. Ảnh năm 2025 cho biết hình khối lúc hoàn thiện; ảnh trường/CLB năm 2026 bổ sung sân và chi tiết sau bàn giao. Mỗi thay đổi phát hiện giữa hai mốc phải ghi lại, không trộn vật tư thi công vào hiện trạng.

Thứ tự ưu tiên khi hai nguồn khác nhau:

1. Số đo/ảnh hiện trạng có ngày, vị trí và vật chuẩn rõ.
2. Hồ sơ hoàn công hoặc bản thiết kế có phiên bản, đã đối chiếu hiện trạng.
3. Ảnh thực tế nhiều góc cùng khu, đã đối chiếu đúng cơ sở.
4. Quy hoạch và phối cảnh: dùng định hướng, giữ nhãn phương án/chỉ tiêu.

Hiện bộ này chưa có nguồn loại 1 và 2 đủ cho toàn trường. Thông tin còn thiếu phải là `unknown`/`null`, không tự lấp bằng con số tròn.

## 2. Căn bản vẽ đúng tỷ lệ

- Giữ nguyên hình gốc, không kéo méo chiều ngang/dọc.
- Dùng tờ kiến trúc cảnh quan `S01-02` để nhận diện quan hệ khối; `S01-03` để đối chiếu đất; `S01-04` để đối chiếu đường. `S01-01` là hiện trạng phục vụ đồ án, không phải bản đồ hiện trạng mới nhất.
- Thước đồ họa trên từng tờ là cơ sở căn tỷ lệ raster. Đo khoảng cách pixel giữa hai vạch đã ghi mét, tính `mỗi pixel = khoảng cách mét / khoảng cách pixel`; ghi hai đầu đo, tên tệp và sai số.
- Kiểm tra lại ở một đoạn thứ hai và bằng kích thước thực địa. Không dùng diện tích 137.400 m² để ép một hình chữ nhật bao ảnh thành ranh giới trường.
- Không coi mép trang là ranh giới đất. Không mặc định hướng lên của ảnh là Bắc; đọc mũi tên trên tờ vẽ.
- Chưa có tọa độ khống chế, đa giác ranh giới đã số hóa hay lưới cao độ kiểm chứng trong bộ. Mọi số hóa bổ sung phải giữ trường nguồn và mức chắc chắn.

PDF nêu nền 1/500 nhưng tờ cảnh quan ghi 1:1.000. Khác biệt được giữ để kiểm tra; chưa kết luận lý do. Các chỉ tiêu 25 m/15 m là giới hạn quy hoạch, không dùng làm chiều cao bắt buộc của mô hình.

## 3. Dựng phần khối trước

Đề xuất thứ tự công việc sau khi dữ liệu tối thiểu được xác nhận:

1. Ranh giới, đồi thông/đồi cây, nền sân và tuyến đường chính.
2. Dấu chân và mái các hợp khối học, hiệu bộ, thư viện/hội trường.
3. Khối thể thao, KTX/bếp, căng tin và bãi xe.
4. Cầu nối, thang và các kết nối có thể đi lại.
5. Một lớp mẫu, thư viện/không gian đọc, hội trường, phòng họp, KTX/căng tin theo phạm vi được chọn.
6. Cửa, lam, tay vịn, bàn ghế, cây và vật liệu.

Các mã `2, 3, 4...` ở `campus-components` là ký hiệu chú giải quy hoạch. Các chữ A/B/C trong bài báo là hệ đặt tên khác; chưa có bảng đối chiếu chắc chắn. Không gán hai hệ này cho nhau chỉ dựa vào số tầng hoặc màu sơn.

## 4. Các cặp ảnh nên xem cùng nhau

| Mục cần dựng | Ảnh/bản vẽ | Điểm cần kiểm tra |
|---|---|---|
| Tổng mặt bằng và quan hệ đồi–nhà–sân | `S01-02`, `S06-01`, `S06-02`, `S06-03` | Phương án và thực tế khác nhau ở đâu; trạng thái thi công tại ngày ảnh. |
| Cầu kính | `S05-06`, `S05-10`, `S06-09`, `S23-02` | Trong/ngoài cầu, kết cấu chéo, đầu nối; thiếu chiều dài/rộng và cao độ. |
| Thang ngoài và lam mặt đứng | `S22-01`, `S22-02`, `S22-04`, `S05-07` | Góc sân và mặt đứng; không đếm cửa bị khuất thành số chắc chắn. |
| Lớp học mẫu | `S25-05` đến `S25-08` | Bảng, cửa sổ, đèn/quạt, dầm trần, bàn ghế; cần đo phòng. |
| Không gian đọc/thư viện | `S26-05`, `S26-12`, `S26-18`, `S06-11`, `S06-12` | Ảnh lắp đặt và hình thiết kế/tham khảo có thực sự khớp; cần ảnh hiện trạng sau bàn giao. |
| Hành lang | `S26-17`, `S26-22`, `S26-25`, `S25-03` | Cửa, lam, cột và thang; chưa khẳng định cùng tòa hay cùng tầng. |
| Sân và bậc cấp | `FB-07`, `FB-12`, `S23-02`, `S23-03` | Mép sân, lối lên và cây; lều/hàng rào sự kiện có thể tháo đi. |
| KTX | `S09-*`, `S26-24`, `S26-29`, `S26-30` | Xác nhận ảnh thật và đúng loại phòng trước khi dựng như hiện trạng. |

## 5. Tách thông tin đã biết và giả định khi dựng

Mỗi đối tượng 3D về sau nên có bảng theo dõi:

`object_id, campus_zone, source_asset_ids, measurement_basis, measured_dimensions, inferred_dimensions, uncertainty_notes, captured_date, verified_by_user`

Khi chưa đo, để `measured_dimensions` trống. Nếu cần một hình khối tạm để thử di chuyển, ghi rõ kích thước tạm trong `inferred_dimensions`; không đẩy ngược vào `measurements.json` như dữ liệu thật.

Ảnh có người chỉ được dùng cho bối cảnh và tỷ lệ tham khảo thô, không suy ra chiều cao thật của người làm mốc chính xác. Cửa, gạch lát và bàn ghế cũng không mặc định theo kích thước tiêu chuẩn khi chưa đo vật thật.

## 6. Bộ đồ vật và vật liệu

Xem `asset-inventory.csv` để biết nhóm cửa/lam/cột/thang, bàn ghế, quầy cong, tủ, giá sách, biển phòng, trụ bóng, cây và bồn. Hiện chỉ có ảnh tham chiếu; chưa có file mesh hoặc bộ texture.

Để làm vật liệu dùng được trong game, cần ảnh chụp riêng có quyền sử dụng, ánh sáng đều và vật chuẩn kích thước. Tách sơn cam/trắng, gạch sân, nền nhà, kim loại sơn, kính, gỗ và vải. Ảnh sự kiện/nội thất có ánh sáng và bóng đổ không phải trực tiếp một bộ albedo/normal/roughness.

## 7. Tiêu chí kết thúc thu thập theo phạm vi đã chọn

- Mỗi khu chính có vị trí, ảnh ngoài đủ mặt quan trọng, đường vào và quan hệ với khu lân cận.
- Mỗi nội thất chính được chọn có ít nhất sơ đồ phòng, các góc tường/sàn/trần, vị trí cửa và một bộ số đo kiểm tra.
- Cầu/thang có kết nối hai đầu và số đo đủ để người chơi đi lại đúng tương quan.
- Những hạng mục chỉ có trong quy hoạch được xác nhận có/không ngoài thực tế.
- Từng kích thước có nguồn, ngày và mức chắc chắn; các giả định được ghi riêng.
- Những khoảng trống P0 trong `capture-plan.csv` được giải quyết hoặc người dùng chấp nhận rõ việc dựng gần đúng.

Theo tiêu chí này, bộ hiện tại **chưa đạt trạng thái đầy đủ cho bản sao chính xác**, đặc biệt ở mặt bằng tầng, cao độ, cổng, nhà đa năng/bể bơi, KTX và bếp/căng tin. Có thể dùng ngay để tổ chức tham chiếu và nghiên cứu dựng khối.
