# Geolocation OSINT — định vị địa lý từ ảnh/video (học 18/12/2026)

Kích hoạt: anh gửi ảnh/video/clip hỏi "ở đâu", "kiểm chứng thông tin này", tin đồn địa điểm,
hoặc hỏi cách bảo vệ vị trí của mình. Nguồn gốc: clip Facebook 18/12/2026 về "Window Trace"
(noclipepe, GPT-6.3 Astra đoán nhà từ 1 khung webcam, khớp 97,8%) — đã kiểm chứng: **chưa có
bằng chứng demo thật, nhiều dấu hiệu visualization dựng sẵn/thổi phồng** (UI tùy biến không phải
của OpenAI, không prompt/log/nguồn dữ liệu, số 26m vs 52m mâu thuẫn, 284 đoạn phố là phạm vi
đã chuẩn bị sẵn chứ không phải rà toàn cầu, % khớp không định nghĩa). AI định vị ảnh là thật
nhưng cấp phố còn yếu: PIGEON 5,4% @1km, GeoToken tốt nhất ~19% @1km trên IM2GPS3k;
model đa phương thức sai số trung vị ~4,4–4,6km trên ảnh iPhone thật (DoxBench), dùng công cụ
tra cứu thì tốt hơn hẳn. GeoSpy đã đóng công khai, đổi tên Raven bán cho cơ quan xác minh —
trang "GeoSpy free" là mượn tên, đừng upload ảnh nhạy cảm. Picarta còn công khai (1 lượt free).

## Ranh giới cứng
Chỉ dữ liệu công khai hợp pháp, phục vụ kiểm chứng tin/thông tin. KHÔNG định vị nhà riêng,
lịch trình, vị trí hiện tại của cá nhân riêng tư; không công bố tọa độ nơi ở người thường.
Kết quả AI chỉ là đầu mối, bắt buộc kiểm chứng tay; định vị sai gây hại cho người bị đoán nhầm.

## Tư duy: phễu thu hẹp
Châu lục → quốc gia → vùng → thành phố → khu phố → điểm đứng camera. 1 manh mối = giả thuyết;
2 khớp = khả nghi cao; ≥3 khớp + ≥1 định danh duy nhất (biển hiệu có chữ, tòa nhà đặc trưng)
+ khớp Street View/vệ tinh cùng góc = xác nhận. Luôn hỏi kèm: ở đâu, khi nào (chronolocation),
file thật không, đã xuất hiện trước chưa. Không tái lập được phương pháp = chưa chứng minh.

## Quy trình 9 bước
0. Lưu trữ: tải gốc chất lượng cao nhất, lưu URL/tài khoản/giờ đăng, archive trang.
1. EXIF/metadata (exiftool, Metadata2go): GPS/giờ/máy — chỉ gợi ý, mạng xã hội strip gần hết,
   metadata sửa được. Video tách frame ffmpeg (đầu/giữa/cuối + frame cảnh mới).
2. Reverse image đa engine ≥3: Google Lens (landmark), Yandex Images (địa điểm, chữ biển,
   ngoài phương Tây), Bing Visual, TinEye (bản sớm nhất). Crop từng vùng search lại.
3. Kiểm kê manh mối toàn bộ + manh mối âm (thứ không có). Video nghe audio: ngôn ngữ,
   chuông, còi, loa phường.
4. Thu hẹp quốc gia bằng "meta" hạ tầng: bollard, cột điện, vạch kẻ, biển số, chiều lái —
   chắc hơn landmark (đất của GeoGuessr pro; tra geohints.com, plonkit).
5. Biến tổ hợp đối tượng thành truy vấn bản đồ: Bellingcat OSM Search
   (osm-search.bellingcat.com, không cần code) hoặc Overpass Turbo. LƯU Ý VM này gọi thẳng
   Overpass API bị 406 (test 18/12/2026) — dùng giao diện web qua trình duyệt; Nominatim
   (nominatim.openstreetmap.org) gọi API được.
6. Đối chiếu vệ tinh (Google Earth Pro lịch sử/3D/thước, Copernicus Sentinel-2 10m) và mặt đất
   (Street View, Mapillary, KartaView, Yandex Panoramas): đứng đúng chỗ camera, đúng hướng.
7. Tam giác hóa: hướng camera từ bóng nắng/mặt tiền; 2 landmark đã biết tọa độ + góc lệch
   trong khung (FOV điện thoại ~60–70°) → 2 tia giao nhau = điểm đứng, landmark 3 kiểm sai số;
   khoảng cách từ kích thước biểu kiến (cửa 2,1m, làn 3,5m, người 1,7m); khớp footprint mái/sân
   trên vệ tinh xoay cùng hướng khung hình; skyline núi dùng PeakVisor PhotoFit overlay.
8. Chronolocation: bóng nắng SunCalc/ShadowFinder (tỉ lệ bóng/cao → góc cao mặt trời,
   test: tỉ lệ 1,0 → 45°), thời tiết lịch sử, trạng thái công trình theo vệ tinh từng thời kỳ,
   quảng cáo/sự kiện trong khung. Bóng sai hướng so giờ tuyên bố = tuyên bố sai.
9. Báo cáo: tọa độ + sai số, manh mối khớp, ứng viên đã loại + lý do, ngày ảnh đối chiếu,
   thang tin cậy: Xác nhận / Rất khả thi / Khả thi / Chưa đủ.

## Manh mối & sức nặng (rút gọn)
- Chữ/ngôn ngữ/biển hiệu/số điện thoại/tên miền: quốc gia → thành phố; tên riêng+số nhà = điểm.
- Biển số: màu/định dạng = quốc gia; VN 2 số đầu = tỉnh đăng ký.
- Hạ tầng: bollard, cột điện (gỗ/bê tông, lỗ, thang), vạch kẻ vàng/trắng, hộ lan, nắp cống.
- Chiều lái trái (~35% thế giới) cắt 2/3 bản đồ; hãng xe, xe máy vs ô tô.
- Kiến trúc: mái dốc/phẳng, vật liệu, nhà ống VN, footprint chữ L/U/sân trong.
- Thực vật/đất: bạch đàn, bạch dương, cọ, đất đỏ laterit, cây trồng, mùa lá.
- Địa hình/skyline, sông, bờ biển. Bóng nắng: hướng + giờ + vĩ độ.
- Bố cục: góc giao lộ, vòng xuyến, vị trí tương đối nhà thờ–cây xăng–cầu.
- Nhỏ: ổ cắm, lịch, giá xăng (tiền tệ), QR thanh toán (MoMo/PromptPay/QRIS), trang phục.
- VN đặc thù: nhà ống mặt tiền hẹp, cửa cuốn, biển chữ Việt + SĐT 10 số, cột điện bê tông vuông
  + búi dây, nón bảo hiểm, quán cà phê vỉa hè; Bắc/Nam qua giọng nói, món ăn trên biển hiệu,
  cây đường phố, màu đất.

## Loại trừ & bẫy
Hỏi "điều gì trong ảnh KHÔNG THỂ có ở ứng viên này?" — 1 mâu thuẫn cứng (chiều lái, hệ chữ,
khí hậu, bóng sai, tòa nhà chưa xây lúc đó) loại ứng viên bất kể điểm khớp mềm.
Bẫy: ảnh cũ caption mới, screenshot mất chi tiết, Street View/vệ tinh cũ hơn hiện trường,
chuỗi nhượng quyền khắp nơi, biển số tỉnh khác, cây cảnh, ảnh lật gương (chữ ngược),
ảnh AI (tay/chữ/bóng méo), thiên kiến xác nhận.

## AI hỗ trợ (chỉ gợi ý ứng viên)
Ba họ: phân loại ô địa lý (PIGEON/PlaNet — tốt mức vùng), truy xuất embedding Street View
(StreetCLIP/G3 — đạt mức phố khi có ảnh tham chiếu), suy luận manh mối VLM/agent (GPT/Gemini —
đọc biển hiệu, tra bản đồ). Ảnh phố đô thị có biển hiệu dễ nhất; trong nhà/nông thôn/đêm/mờ tụt mạnh.
Số quảng cáo 94–99% thường test tự dựng/ảnh dễ/đúng mức thành phố — luôn hỏi benchmark nào, @1km bao nhiêu.

## Phòng thủ vị trí của mình
Xóa EXIF cần nhưng KHÔNG đủ — AI đọc nội dung ảnh.
1. Tắt gắn vị trí camera điện thoại.
2. Strip metadata trước gửi file gốc (email/Drive/file gốc Messenger giữ EXIF; feed thường tự xóa).
3. Soát nền như kẻ do thám: biển hiệu, số nhà, biển số, logo, giấy tờ, màn hình, phản chiếu
   kính/mắt kính/gương. Che vệt đặc, không blur nhẹ/mosaic thưa.
4. Webcam/livestream: đóng rèm/che cửa sổ (skyline là manh mối mạnh nhất), nền ảo kiểm tra
   viền tóc/vai, tránh đồng hồ/lịch/giấy tờ/vật đặc trưng địa phương.
5. Chống ghép mảnh: nhiều ảnh + giờ đăng + thói quen = lịch trình/địa chỉ. Đăng trễ, không
   đăng nhà/văn phòng thời gian thực. Nội thất nhà từng rao bán cũng là dấu vân tay.
6. Giảm độ phân giải khi đăng công khai; tự test ảnh mình bằng model/Picarta trước khi đăng
   (cẩn thận upload dịch vụ lạ = tự lộ ảnh).

## Nguồn
Bellingcat (shadow, OSM Search, PeakVisor, đo vật), GIJN verification handbook, Berkeley
Protocol, geohints.com, PIGEON arxiv 2307.05845, OSV-5M, DoxBench arxiv 2504.19373,
FairLocator, Graylark/Raven. Clip gốc: ~/workspace/downloads/fb-reel-1570274518342964/.
