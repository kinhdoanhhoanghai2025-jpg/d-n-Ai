# Chatbot bán hàng 24/7 bằng n8n (Zalo + Facebook Messenger)

Khách nhắn lúc nào bot cũng trả lời. Bot tra **bảng giá** trong Google Sheets để báo giá và gửi link ảnh. Khi khách muốn mua và **đồng ý cho gọi lại**, bot ghi tên, số điện thoại và nhu cầu vào **sổ khách** để sales gọi.

| File | Dùng để |
|---|---|
| `chatbot-zalo.json` | Quy trình (workflow) chatbot Zalo, nhập vào n8n |
| `chatbot-messenger.json` | Quy trình chatbot Facebook Messenger, nhập vào n8n |
| `mau-BangGia.csv`, `mau-SoKhach.csv` | Dòng tiêu đề cho 2 trang tính trong Google Sheets |

Bot dùng **Gemini** (Google có gói miễn phí). Trong lời dặn cho bot đã có sẵn các quy tắc của **luật quảng cáo y tế**: không nói "chữa khỏi", không cam kết 100%, không so sánh với đối thủ, không bịa giá. Lời dặn cũng có quy tắc của **Nghị định 13/2023**: phải hỏi khách đồng ý rồi mới ghi số điện thoại.

---

## Bước 1. Tạo tài khoản n8n Cloud
1. Vào **n8n.io**, bấm **Get started** và đăng ký. Bạn được dùng thử miễn phí, sau đó trả phí theo tháng.
2. Đặt tên không gian làm việc, ví dụ `hoanghai`. Địa chỉ n8n của bạn sẽ là `https://hoanghai.app.n8n.cloud`.

## Bước 2. Tạo file Google Sheets
1. Tạo một file Google Sheets mới, ví dụ đặt tên "Chatbot - Bảng giá & Sổ khách".
2. Đổi tên trang tính thứ nhất thành **`BangGia`**. Dán dòng tiêu đề từ `mau-BangGia.csv` rồi nhập sản phẩm của bạn vào bên dưới.
   - Cột **Mô tả ngắn**: chỉ ghi công dụng **đúng như giấy xác nhận nội dung quảng cáo**, vì bot sẽ nói lại nguyên văn.
   - Cột **Link ảnh**: link ảnh công khai, ví dụ link Google Drive đã bật "Bất kỳ ai có đường liên kết".
3. Tạo trang tính thứ hai tên **`SoKhach`** và dán dòng tiêu đề từ `mau-SoKhach.csv`.
4. Copy link của file, bạn sẽ cần ở bước 4.

## Bước 3. Lấy API key Gemini
Vào **aistudio.google.com**, chọn **Get API key**, rồi **Create API key** và copy key.

## Bước 4. Nhập quy trình vào n8n (làm cho từng file .json)
1. Trong n8n, bấm **Create workflow**. Ở menu **⋯** góc trên phải, chọn **Import from File…** rồi chọn file `.json`.
2. Bấm vào nút **Gemini**, chọn **Create new credential** và dán API key Gemini.
3. Bấm vào nút **Tra bảng giá**, ở mục **Credential** chọn **Sign in with Google**. Ở ô **Document** dán link Google Sheets.
4. Làm giống vậy với nút **Ghi sổ khách**.
5. Bấm **Save**.

## Bước 5a. Zalo
1. Trên Zalo, tìm **Zalo Bot Manager** (hoặc vào bot.zaloplatforms.com), chọn **Tạo bot** và đặt tên. Bot sẽ gửi cho bạn một **Bot Token**.
2. Trong quy trình **Chatbot Zalo bán hàng**:
   - Nút **Đọc tin nhắn Zalo**: thay `DAT_MA_BI_MAT_O_DAY` bằng một mã bạn tự đặt, ví dụ `HoangHai2026bot`.
   - Nút **Gửi trả lời Zalo**: trong ô URL, thay `DAN_TOKEN_ZALO_BOT_O_DAY` bằng Bot Token.
   - Nút **Zalo gửi tin đến**: copy **Production URL**.
3. Bấm **Active** (góc trên phải) để bật quy trình.
4. Nút **Cấu hình đăng ký**: điền Bot Token, Production URL vừa copy và mã bí mật (phải trùng với mã ở trên). Bấm **Execute workflow** **một lần**. Nút **Đăng ký webhook với Zalo** phải trả về `"ok": true`.
5. Nhắn thử vào bot Zalo.

## Bước 5b. Facebook Messenger
1. Vào **developers.facebook.com**, chọn **My Apps**, rồi **Create App** (loại **Business**). Thêm sản phẩm **Messenger**.
2. Ở mục **Messenger → Messenger API Settings**:
   - Mục **Generate access tokens**: nối Fanpage và copy **Page Access Token**.
3. Trong quy trình **Chatbot Messenger bán hàng**:
   - Nút **Trả mã xác minh cho Facebook**: thay `DAT_MA_XAC_MINH` bằng mã bạn tự đặt.
   - Nút **Gửi trả lời Messenger**: chọn **Credential**, rồi **Create new**, kiểu **Query Auth**. Ô **Name** ghi `access_token`, ô **Value** dán Page Access Token.
   - Nút **Messenger gửi tin đến**: copy **Production URL**.
   - Bấm **Active**.
4. Quay lại Meta, mục **Configure webhooks**: Callback URL là Production URL ở trên, Verify token là mã bạn tự đặt. Bấm **Verify and save**. Ở mục **Webhook fields**, đăng ký **messages**.
5. Khi app còn ở chế độ thử nghiệm (Development), bot chỉ trả lời tài khoản có vai trò trong app. Muốn trả lời mọi khách, cần gửi **App Review** xin quyền `pages_messaging`, rồi chuyển app sang **Live**.

## Còn TikTok?
TikTok **không mở API nhắn tin** cho tài khoản bình thường. API tin nhắn doanh nghiệp của TikTok chỉ dành cho một số đối tác và khu vực, nên chưa thể làm bot trả lời tin nhắn TikTok bằng n8n. Có hai cách thay thế:
- Đặt link Zalo hoặc Messenger ở **tiểu sử TikTok** và trong video, để khách nhắn vào kênh có bot.
- Tự động **trả lời bình luận** TikTok qua Windsor.ai (đã nối sẵn). Việc này có thể làm thêm sau.

## Lưu ý
- **Token là mật khẩu.** Không gửi file quy trình đã điền token cho người khác. Muốn chia sẻ thì xuất file từ bản chưa điền.
- Bot chỉ hỗ trợ. Mỗi tuần nên vào **Executions** trong n8n đọc lại vài cuộc trò chuyện, xem bot có trả lời sai luật hay sai giá không.
- Muốn đổi cách bot nói chuyện, sửa ô **System Message** trong nút **Trợ lý bán hàng**.
- Mỗi tin nhắn tốn một lượt gọi Gemini. Gói miễn phí của Gemini có giới hạn số lượt mỗi phút và mỗi ngày.
