# Chuyên Lào Cai mới · Bộ tham chiếu dựng game 3D

**Toàn khuôn viên và nội thất các khu chính**

**Cập nhật 28/12/2026** · [Xem ảnh thư viện và mốc hai clip về đường dốc, hành lang](TU-LIEU-BO-SUNG-v02.md) · [Tải gói bổ sung](CLC-Bo-Sung-v02.zip)

Hai gói có tổng cộng **111 hình, 1 PDF và 6 liên kết video**. Gói mới gồm 13 ảnh nội thất, 1 ảnh vận chuyển và ghi chú 2 clip. Cả hai gói đều có trang xem ảnh ngoại tuyến riêng.

## Bộ gốc ngày 26/12/2026

**[Tải bộ tổng hợp hoàn chỉnh – ZIP](https://github.com/modwwe/chuyen-lao-cai-cu/releases/download/du-lieu-game-3d-2026-12-26/CLC-3D-Reference-2026-12-26.zip)** · [Bản phát hành](https://github.com/modwwe/chuyen-lao-cai-cu/releases/tag/du-lieu-game-3d-2026-12-26)

Bộ này gộp dữ liệu cơ sở mới đợt đầu, 13 ảnh CLB đã bổ sung và **22 ảnh mới được chọn**. Tổng **97 hình + 1 PDF**, **27 nguồn**, trong đó 24 ảnh Facebook. Bốn video TikTok vẫn là liên kết; không có tệp video trong bộ. Các hình bao gồm bản vẽ, phối cảnh, ảnh chụp và ảnh ghép, không phải 97 ảnh hiện trạng độc lập. Ảnh xem trước do công cụ tạo không được tính là nguồn/tư liệu mới.

**Đã đủ để nghiên cứu bố cục và dựng khối 3D sơ bộ có đối chiếu. Chưa đủ để cam kết bản sao đúng kích thước toàn trường hoặc toàn bộ nội thất.** Những thông số chưa có không được thay bằng số ước lượng rồi ghi như đã đo.

## Bắt đầu tra cứu

1. Tải ZIP, giải nén toàn bộ, mở **`index.html`**. Thư viện chạy ngoại tuyến, có tìm kiếm/lọc theo khu, loại hình và ưu tiên, xem bản vẽ lớn và bảng phần còn thiếu.
2. Đọc [HUONG-DAN-DUNG-3D.md](HUONG-DAN-DUNG-3D.md) để chọn đúng nguồn cho hình khối, nội thất, tỷ lệ và vật liệu.
3. Dùng [coverage.csv](coverage.csv) làm bảng độ đủ của 15 nhóm không gian; [capture-plan.csv](capture-plan.csv) là danh sách 14 tuyến/hạng mục cần chụp hoặc đo thêm.
4. Dữ liệu tệp ở [manifest.json](manifest.json), [assets.csv](assets.csv); nguồn ở [sources.json](sources.json), kiểm tra tệp bằng [checksums.sha256](checksums.sha256).

Các tệp `media/`, `previews/` và thư viện HTML nằm trong ZIP. Thư mục tài liệu GitHub chỉ lưu bảng danh mục và hướng dẫn; không phải một bản website đã triển khai.

## Dữ liệu phục vụ dựng cảnh

| Nhóm | Tài liệu có thể dùng | Mức sử dụng hiện tại |
|---|---|---|
| Tổng thể, giao thông, phân khu | 5 hình quy hoạch gốc, PDF quyết định, ảnh từ trên cao | Dựng bố cục/khối gần đúng; thiếu tọa độ và cao độ đo hiện trạng. |
| Mặt đứng khối học | Ảnh báo chí, trang trường, Wolves và Multimedia | Có nhiều góc mặt trước, sân, thang, lam; thiếu bộ đủ bốn mặt của từng khối. |
| Cầu kính, thang, hành lang | `S05-06`, `S25-03`, `S26-17`, `S26-22` | Có cấu tạo nhìn thấy; cần số đo và xác nhận kết nối từng tầng. |
| Lớp học mẫu | `S25-05` đến `S25-08` | Bộ góc nhìn bảng, cửa sổ, trần, quạt và bàn ghế; chưa xác nhận số phòng/tầng/kích thước. |
| Thư viện/không gian đọc | `S26-05`, `S26-12`, `S26-18`, `S26-28` | Có ảnh lắp đặt thực tế theo nguồn nhà cung cấp; cần xác nhận hiện trạng sau bàn giao. |
| Hội trường, phòng họp | `FB-08`, `FB-17`, hình báo chí | Có góc tham chiếu; tên phòng và mặt bằng còn thiếu, trang trí sự kiện có thể lắp tạm. |
| KTX và đồ nội thất | `S09-*`, các ảnh tủ/khung nội thất `S26-*` | Có mẫu; chưa đủ ảnh thật phòng ở hoàn chỉnh và khu vệ sinh/bếp ăn. |
| Sân thể thao, nhà đa năng, đồi rừng | Ảnh toàn cảnh, Wolves, quy hoạch | Bố cục có ảnh; nhà đa năng/bể bơi và các mặt khuất còn thiếu ảnh trong/ảnh sát. |
| Đồ vật, biển phòng, vật liệu | Ảnh bàn, tủ, giá sách, lam, gạch, biển | Tham khảo hình dáng và màu; chưa có bộ texture PBR hoặc mô hình 3D có giấy phép. |

## Số liệu đã kiểm tra

[measurements.json](measurements.json) và [measurements.csv](measurements.csv) chứa **25 mục số liệu**, dẫn số trang PDF. Đã kiểm tra hình các trang liên quan, không chỉ dùng văn bản OCR bị lỗi dấu.

Đây là **chỉ tiêu quy hoạch năm 2023**: diện tích đất, chiều cao/tầng tối đa, bề rộng đường và thông tin san nền/kè. Diện tích lô đất không phải diện tích dấu chân công trình; chiều cao tối đa không phải chiều cao tòa đã xây.

[campus-components.csv](campus-components.csv) ghi **26 mục chú giải** của tờ kiến trúc cảnh quan: cổng, khối học, nội thất công năng, sân, bãi xe, rừng/đồi, cầu đi bộ. Đây là danh mục theo phương án quy hoạch, không khẳng định mọi hạng mục đã xây hoặc đang dùng; không tự ánh xạ mã chú giải sang tòa A/B/C.

## Các điểm dễ làm sai mô hình

- PDF quyết định, trang 2 nêu lập trên nền tỷ lệ **1/500**, còn tờ `S01-02` ghi **1:1.000**. Giữ nguyên hai căn cứ; khi căn tỷ lệ hình raster phải dùng thước đồ họa trên đúng tờ, kiểm tra lại bằng số đo thực và không dựa riêng vào DPI/kích thước màn hình.
- Chú giải `S01-02` ghi khối KTX/bếp ăn **4 tầng**, trong khi quy hoạch lô GD-PT3 cho phép **tối đa 5 tầng**. Đây là hai loại thông tin khác nhau; chưa đủ để khẳng định số tầng hiện trạng.
- Một số hình nội thất `S06-11` đến `S06-14` và `S09-*` có loại hình chưa được xác nhận là ảnh chụp hay phối cảnh. Đã gắn `representation: image_type_unconfirmed`. Dùng ảnh lắp đặt để đối chiếu, không mặc định chúng mô tả hiện trạng đã bàn giao.
- Biển phòng 1109 trong `S25-01` được chụp khi gia công. Nó không chứng minh vị trí phòng, hoặc rằng bốn ảnh lớp mẫu thuộc phòng này.
- Bể bơi/tháp thiên văn/tháp nông nghiệp có trong phương án. Chưa đủ ảnh hiện trạng để xác nhận tình trạng từng hạng mục.
- Màu sơn, gạch, kính trong ảnh chịu ánh sáng và xử lý ảnh; không phải mẫu màu/PBR đã cân chuẩn. Vật tư, giàn giáo, bạt và lều Club Fair không mặc định là đối tượng cố định trong game.

## Phần cần có trước khi dựng sát thực tế

**Ưu tiên P0:** bản vẽ từng tầng hoặc sơ đồ phòng đã đối chiếu; dấu chân/cao tầng/nhịp cột; bốn mặt ngoài mỗi khối; kích thước cầu/thang và các đầu nối; cao độ sân–đồi–kè; ảnh cổng; ảnh trong nhà đa năng; một phòng KTX và lớp học có thước đo.

**Ưu tiên P1:** nội thất hoàn thiện thư viện/hội trường/phòng họp/căng tin; kích thước sân và đồ vật; ảnh vật liệu vuông góc, ánh sáng đều, có thước và quyền dùng làm texture.

Tệp **`BV THIẾT KẾ THI CÔNG BS CLC.pdf`**, mã gói **IB2500175424-00**, đã xác nhận tên trên nguồn đấu thầu nhưng yêu cầu đăng nhập để tải. Chưa có tệp và chưa đọc nội dung. Đây là bản vẽ **bổ sung**, chưa chứng minh là bộ toàn trường. [Chi tiết đầu mối](BAN-VE-CHI-TIET.md).

## Nguồn và quyền sử dụng

Ngày dưới ảnh là ngày đăng, không mặc định ngày chụp. Nguồn nhà cung cấp được ghi rõ; tuyên bố “100 phòng” không được dùng làm số phòng thực tế. [research-log.json](research-log.json) ghi ảnh được chọn/loại và các nguồn bị vướng truy cập.

Ảnh/bản vẽ giữ bản quyền của tác giả, CLB và nguồn xuất bản. Kho không cấp lại giấy phép ảnh của bên thứ ba. Dùng làm tham chiếu dựng hình không đồng nghĩa được phép chép ảnh vào texture, hình quảng bá hoặc game phát hành. Chưa có bộ quét photogrammetry, BIM/DWG, mesh 3D hay texture PBR.
