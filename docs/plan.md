# Kế hoạch: Trợ lý Marketing AI cho phòng MKT
## 1. Bối cảnh: vì sao làm

Phòng marketing (2–8 người) của một công ty **thiết bị y tế / dược**, bán cho **cả bệnh viện, phòng khám (B2B) và người dùng cuối (B2C)**. Ý tưởng bài, lịch đăng, file thiết kế, số liệu quảng cáo và lead đang nằm rải rác ở Zalo, Drive, Excel và Facebook/TikTok. Hậu quả: trễ lịch, làm trùng bài, quên bài đang chờ duyệt, nội dung y tế dễ vi phạm luật quảng cáo, và không biết chiến dịch nào ra đơn.

**Mục tiêu:** một app web dùng chung, nơi đội lên lịch, nhờ AI viết bài, soát luật, duyệt 2 bước, **tự đăng đúng giờ**, theo dõi chiến dịch và lead đến khi chốt đơn.

## 2. Những điều đã chốt khi phỏng vấn

| Chủ đề | Quyết định |
|---|---|
| Ai dùng | Chỉ công ty mình (một không gian làm việc). Thiết kế đủ gọn để sau này mở rộng được. |
| Thương hiệu | **Nhiều thương hiệu** (hiện có: "Mytocel MSK Việt Nam", "Thành Linh - Linhtech Solution"). Mỗi thương hiệu có giọng văn, logo và kênh đăng riêng. |
| Bản đầu gồm | Đủ 4 phần: lịch + duyệt, AI viết + soát luật, chiến dịch + lead, trợ lý hỏi đáp + kho tài sản. Làm lần lượt theo thứ tự ở mục 6. |
| Duyệt bài | **2 bước:** trưởng phòng duyệt nội dung, sau đó **pháp chế** duyệt phần luật. |
| Đăng bài | **App tự đăng đúng giờ qua Windsor.ai.** Kênh: Facebook Page và TikTok (video). Instagram, LinkedIn: để đợt sau. **Không làm Zalo OA và email.** |
| Số liệu quảng cáo | Bản đầu: nhập tay hoặc tải file Excel/CSV xuất từ Meta/TikTok Ads. Đợt sau: Windsor tự kéo số liệu mỗi ngày. |
| Lead và sales | Sales hiện theo dõi khách bằng Excel/Google Sheets. Thêm **vai trò Sales** để sales tự cập nhật kết quả lead trong app; có nút xuất Excel. |
| Giấy phép quảng cáo | Lưu **danh mục sản phẩm kèm giấy phép** (số lưu hành, số giấy xác nhận nội dung quảng cáo, ngày hết hạn, file PDF, các câu chữ đã được duyệt). |
| Đăng nhập | **Link gửi qua email**, không cần mật khẩu. Chỉ người được mời mới vào được. |
| Công nghệ | Next.js (làm giao diện và phần xử lý), Supabase (cơ sở dữ liệu, đăng nhập, lưu file), Vercel (đưa app lên mạng), Claude API (AI), Windsor.ai (đăng bài). Giao diện tiếng Việt, có nút chuyển sang tiếng Anh. |

## 3. Ai được làm gì (phân quyền)

| Việc | Trưởng phòng | Nhân viên MKT | Pháp chế | Sales |
|---|---|---|---|---|
| Xem lịch nội dung chung | ✅ | ✅ | ✅ | ❌ |
| Tạo bài, nhờ AI viết | ✅ | ✅ | ❌ | ❌ |
| Sửa bài | Mọi bài | Chỉ bài mình phụ trách | ❌ (chỉ góp ý) | ❌ |
| Duyệt bước 1 (nội dung) | ✅ | ❌ | ❌ | ❌ |
| Duyệt bước 2 (luật) | ❌ | ❌ | ✅ | ❌ |
| Đổi giờ đăng, hủy hẹn giờ | ✅ | Bài mình phụ trách | ❌ | ❌ |
| Chiến dịch: tạo, sửa, nhập số liệu | ✅ | Chiến dịch mình phụ trách | ❌ | ❌ |
| Xem ngân sách và chi phí | ✅ | ✅ | ❌ | ❌ |
| Lead: thêm | ✅ | ✅ | ❌ | ✅ |
| Lead: cập nhật kết quả | ✅ | ❌ | ❌ | ✅ (lead được giao) |
| Sản phẩm và giấy phép | ✅ | Xem | ✅ Sửa | ❌ |
| Kho tài sản | ✅ | ✅ | Xem | ❌ |
| Thương hiệu, kênh, mời thành viên, kết nối Windsor | ✅ | ❌ | ❌ | ❌ |
| Trợ lý AI hỏi đáp | ✅ | ✅ | ✅ | ✅ (chỉ hỏi về lead) |

Quyền này được kiểm tra ở **cơ sở dữ liệu**, chứ không chỉ ẩn nút trên màn hình. Vì vậy dù ai đó cố tình gọi thẳng vào hệ thống cũng không vượt quyền được. Supabase gọi cách này là "Row Level Security".

## 4. Các màn hình

1. **Đăng nhập:** nhập email, nhận link vào app.
2. **Trang chủ "Việc của tôi":** bài mình đang viết, bài chờ mình duyệt, bài sắp đăng trong 48 giờ, bài đăng lỗi, giấy phép sắp hết hạn.
3. **Lịch nội dung:** xem theo tháng hoặc tuần. Mỗi bài là một thẻ có màu theo trạng thái và biểu tượng kênh. Lọc theo thương hiệu, kênh, người phụ trách, chiến dịch. Kéo thả để đổi ngày.
4. **Chi tiết bài:** nội dung theo từng kênh, ảnh/video đính kèm, sản phẩm liên quan, chiến dịch, giờ đăng, kết quả soát AI, lịch sử duyệt, bình luận, và link bài sau khi đăng.
5. **Dán brief để AI lên bài:** chọn thương hiệu, dán nội dung, AI đề xuất 3–5 ý tưởng, chọn một ý tưởng, AI viết nháp cho Facebook và TikTok. Người dùng sửa xong mới bấm **Lưu thành bài**.
6. **Hàng chờ duyệt:** danh sách bài chờ mình duyệt, với nút Duyệt hoặc Yêu cầu sửa (bắt buộc ghi lý do).
7. **Chiến dịch:** danh sách và chi tiết (mục tiêu, ngân sách, kênh, ngày chạy, bài thuộc chiến dịch, số liệu theo ngày, chi phí/lead, số đơn chốt). Có nút **Nhập file CSV/Excel**.
8. **Lead:** bảng lead lọc theo chiến dịch và trạng thái, giao cho sales. Trạng thái: Mới → Đã liên hệ → Báo giá → Chốt đơn hoặc Mất. Có nút xuất Excel. Có thêm một **form công khai** (đường link riêng cho từng chiến dịch) để khách tự điền.
9. **Báo cáo:** chi phí, lượt tiếp cận, lead, chi phí/lead, tỉ lệ chốt, so sánh theo chiến dịch và theo tháng.
10. **Kho tài sản:** logo, ảnh, video, mẫu bài, bộ nhận diện. Lọc theo thương hiệu và thẻ (tag).
11. **Sản phẩm và giấy phép:** danh mục sản phẩm, giấy phép, ngày hết hạn, các câu chữ đã được duyệt.
12. **Trợ lý AI:** khung chat ở góc màn hình, hỏi bằng lời.
13. **Cài đặt (chỉ trưởng phòng):** thương hiệu (giọng văn, từ nên/không nên dùng), kênh đăng (Page hoặc tài khoản TikTok nào thuộc thương hiệu nào), thành viên và vai trò, kết nối Windsor.

## 5. Dữ liệu cần lưu

| Bảng | Lưu gì |
|---|---|
| Thành viên | tên, email, vai trò (trưởng phòng / nhân viên / pháp chế / sales), ngôn ngữ ưa thích |
| Thương hiệu | tên, logo, mô tả giọng văn, từ nên dùng, từ cấm, câu cảnh báo bắt buộc |
| Kênh đăng | thương hiệu nào, loại kênh (Facebook / TikTok), mã tài khoản trên Windsor, tên hiển thị |
| Sản phẩm | thương hiệu, tên, nhóm (thiết bị y tế / dược / khác), đối tượng (B2B / B2C) |
| Giấy phép | sản phẩm, loại giấy, số giấy, ngày cấp, ngày hết hạn, file PDF, các câu chữ đã duyệt |
| Bài đăng | thương hiệu, chiến dịch, sản phẩm, người phụ trách, trạng thái, giờ đăng, ghi chú |
| Nội dung theo kênh | bài nào, kênh nào, chữ, hashtag, file đính kèm, mã bài sau khi đăng, link bài, lỗi nếu có |
| Lượt duyệt | bài nào, bước 1 hay bước 2, ai duyệt, Duyệt hay Yêu cầu sửa, lý do, thời điểm |
| Bình luận | bài nào, ai viết, nội dung |
| Kết quả soát AI | bài nào, danh sách cảnh báo (mức độ, câu bị cảnh báo, lý do, gợi ý sửa) |
| Brief | ai dán, nội dung gốc, ý tưởng AI đề xuất |
| Chiến dịch | thương hiệu, tên, mục tiêu, ngân sách, kênh, ngày bắt đầu và kết thúc, người phụ trách |
| Số liệu chiến dịch | chiến dịch, ngày, kênh, chi phí, lượt tiếp cận, lượt hiển thị, lượt nhấp, số lead báo về; nguồn (tay / file / Windsor) |
| Lead | chiến dịch, nguồn, loại (B2B: tên cơ sở y tế, người liên hệ; B2C: cá nhân), điện thoại, email, nhu cầu, sales phụ trách, trạng thái, giá trị đơn, đồng ý cho liên hệ (có/không) |
| Tài sản | thương hiệu, loại file, tên, thẻ, đường dẫn file |
| Nhật ký | ai làm gì, lúc nào (để tra lại khi cần) |

**Lưu ý luật dữ liệu cá nhân (Nghị định 13/2023):** form lead phải có ô "Tôi đồng ý cho công ty liên hệ". Số điện thoại của lead chỉ người có quyền mới xem được.

## 6. Quy trình một bài đăng

```
Ý tưởng → Đang viết → Chờ trưởng phòng duyệt → Chờ pháp chế duyệt → Đã duyệt (đã hẹn giờ) → Đã đăng
                ↑______________ Yêu cầu sửa (bắt buộc ghi lý do) ______________|
                                                                     Đăng lỗi → báo người phụ trách
```
- Bài **phải chạy soát AI** trước khi gửi duyệt. Nếu còn cảnh báo mức "Nghiêm trọng", người viết phải sửa hoặc ghi giải thích.
- **Sửa chữ hoặc ảnh** của bài đã duyệt thì bài quay về "Chờ trưởng phòng duyệt". **Chỉ đổi giờ đăng** (kéo thả) thì giữ nguyên trạng thái duyệt.
- Không cho hẹn giờ nếu giấy phép của sản phẩm trong bài đã hết hạn hoặc hết hạn trước ngày đăng.

## 7. Thứ tự làm, từng bước nhỏ

Mỗi bước làm xong là bạn tự mở app lên kiểm tra được, theo cột "Cách kiểm tra".

| # | Bước | Cách kiểm tra |
|---|---|---|
| 1 | **Khung app:** tạo dự án Next.js, nối Supabase, đưa lên Vercel, có nút chuyển Việt/Anh | Mở link Vercel, thấy trang chào; bấm nút thì đổi ngôn ngữ |
| 2 | **Đăng nhập và mời thành viên:** link qua email, trưởng phòng mời người khác và gán vai trò | Mời một email thứ hai, người đó vào được và chỉ thấy đúng menu của vai trò mình |
| 3 | **Thử đăng qua Windsor (kiểm tra rủi ro sớm):** app gửi một bài thử lên Page và TikTok qua Windsor | Bài thử hiện trên Facebook Page; video thử lên TikTok (để chế độ riêng tư). Nếu Windsor không cho app gọi từ bên ngoài, chuyển Facebook sang nối thẳng Meta, rồi báo bạn trước khi làm tiếp |
| 4 | **Cài đặt thương hiệu và kênh:** giọng văn, từ cấm, gán Page/TikTok cho từng thương hiệu | Tạo 2 thương hiệu, mỗi thương hiệu thấy đúng kênh của mình |
| 5 | **Sản phẩm và giấy phép:** danh mục, tải PDF, cảnh báo sắp hết hạn | Nhập một giấy phép còn 20 ngày là hết hạn, trang chủ hiện cảnh báo |
| 6 | **Lịch nội dung:** tạo bài, xem theo tháng/tuần, lọc, kéo thả đổi ngày | Tạo 5 bài, kéo một bài sang ngày khác, tải lại trang vẫn giữ ngày mới |
| 7 | **Duyệt 2 bước:** hàng chờ duyệt, Yêu cầu sửa kèm lý do, bình luận, lịch sử duyệt | Nhân viên gửi bài, trưởng phòng duyệt, pháp chế duyệt, bài sang "Đã duyệt". Nhân viên không bấm duyệt được |
| 8 | **Kho tài sản:** tải lên, gắn thẻ, đính kèm vào bài | Tải logo và một video, đính video vào một bài TikTok |
| 9 | **AI viết bài từ brief:** dán brief, AI ra ý tưởng, viết nháp theo kênh và giọng thương hiệu | Dán một đoạn chat Zalo thật, nhận nháp Facebook và TikTok; chưa bấm lưu thì chưa có gì được lưu |
| 10 | **AI soát lỗi và luật y tế:** chính tả, giọng văn, cam kết quá mức, so sánh đối thủ, nói như thuốc chữa bệnh, thiếu số giấy phép hoặc câu cảnh báo, so với câu chữ đã duyệt | Dùng một bộ khoảng 15 câu "bẫy" có sẵn, AI bắt được ít nhất 13 câu; câu bình thường không bị cảnh báo nhầm |
| 11 | **Tự đăng đúng giờ:** bộ hẹn giờ chạy mỗi 5 phút, đăng bài "Đã duyệt" đến giờ qua Windsor, lưu link, báo lỗi nếu hỏng | Hẹn một bài 10 phút sau, bài tự lên Page và chuyển "Đã đăng" có link. Thử với một kênh đã ngắt kết nối thì bài chuyển "Đăng lỗi" và có thông báo |
| 12 | **Chiến dịch:** tạo chiến dịch, gắn bài, nhập số liệu tay | Tạo chiến dịch tháng 11 và nhập số liệu 3 ngày, thấy tổng chi phí |
| 13 | **Nhập file CSV/Excel** từ Meta Ads và TikTok Ads, xem trước rồi mới lưu, không nhập trùng | Tải cùng một file 2 lần, số liệu không bị nhân đôi |
| 14 | **Lead và vai trò Sales:** nhập lead, form công khai theo chiến dịch, giao sales, cập nhật trạng thái, xuất Excel | Điền form công khai, lead hiện đúng chiến dịch; sales chuyển sang "Chốt đơn"; file Excel mở được |
| 15 | **Báo cáo:** chi phí/lead, tỉ lệ chốt, so sánh chiến dịch | Số trên báo cáo khớp với tính tay trong Excel |
| 16 | **Trợ lý AI hỏi đáp:** trả lời từ dữ liệu thật và tôn trọng quyền | Hỏi "Tuần này còn bài nào chưa duyệt?" và "Chiến dịch nào tháng 11 có chi phí/lead thấp nhất?", câu trả lời khớp màn hình. Tài khoản sales không hỏi ra được ngân sách |
| 17 | **Hoàn thiện:** thông báo (trong app và qua email), nhật ký, sao lưu, hướng dẫn sử dụng tiếng Việt | Cả đội dùng thử 1 tuần, ghi lại lỗi |

**Đợt sau (chưa làm ở bản đầu):** Windsor tự kéo số liệu Meta/TikTok Ads mỗi ngày; số liệu bài đăng tự nhiên (lượt xem, tương tác); đăng Instagram và LinkedIn; đồng bộ lead với Google Sheets của sales.

## 8. Rủi ro cần biết trước

- **Windsor là cầu nối đăng bài.** Hiện bạn dùng Windsor qua Claude. Để app tự đăng, app cần **khóa API của Windsor** và Windsor phải cho phép gọi các lệnh đăng bài từ app. Bước 3 sẽ kiểm tra việc này trước tiên. Có thể cần gói Windsor trả phí.
- **TikTok qua Windsor chỉ đăng được video**, không đăng bài chữ hoặc ảnh. Tài khoản TikTok đang nối là "Thành Linh"; cần gán đúng thương hiệu.
- **Nội dung là chuyện pháp lý.** AI chỉ hỗ trợ soát; người chịu trách nhiệm cuối cùng là pháp chế. App sẽ ghi rõ điều này trên màn hình.
- **Chi phí hằng tháng:** Supabase và Vercel (có gói miễn phí để thử), Claude API (tính theo lượng dùng, sẽ đặt hạn mức), Windsor.

## 9. Cách kiểm tra tổng thể khi xong bản đầu

Đi trọn một vòng với dữ liệu thật:
1. Dán brief, AI viết nháp, soát luật, sửa.
2. Gửi duyệt; trưởng phòng duyệt, pháp chế duyệt.
3. Hẹn giờ; bài tự lên Facebook Page.
4. Gắn bài vào chiến dịch, nhập file số liệu Ads, khách điền form lead.
5. Sales chốt đơn; báo cáo hiện đúng chi phí/lead và số đơn.
6. Hỏi trợ lý AI, câu trả lời khớp với màn hình.
7. Đăng nhập bằng từng vai trò để chắc mỗi người chỉ thấy và làm đúng phần của mình.

