# Tam ngữ — hướng dẫn cài đặt

Tam ngữ là ứng dụng dịch và học tiếng chạy trong trình duyệt. Bạn nhập một câu tiếng Việt và nhận bản dịch tiếng Anh, tiếng Trung, tiếng Nga, kèm phiên âm, giọng đọc và phân tích từng từ. Có sổ từ, thẻ ôn tập và lịch sử.

- **Không cần đăng nhập.** Mỗi máy chỉ cần dán khoá API **một lần**.
- **Mã nguồn không chứa khoá.** Khoá chỉ lưu trên máy của bạn, nên đưa trang lên mạng vẫn an toàn.
- **Cài được như ứng dụng** trên điện thoại và máy tính (PWA): có biểu tượng riêng, mở toàn màn hình, và xem được lịch sử cùng sổ từ khi không có mạng.

## Trong thư mục này

| Tệp | Dùng để |
|---|---|
| `index.html` | Toàn bộ ứng dụng |
| `manifest.webmanifest` | Thông tin để cài thành ứng dụng (tên, biểu tượng, màu) |
| `sw.js` | Lưu giao diện để mở được khi không có mạng |
| `icons/` | Biểu tượng ứng dụng |

---

## Bước 1 — Lấy khoá API (chọn một)

**Google Gemini (có gói miễn phí — nên dùng trước)**

1. Mở https://aistudio.google.com/apikey và đăng nhập Google.
2. Bấm **Create API key**, rồi sao chép khoá.
3. Gói miễn phí giới hạn số lượt mỗi ngày. Google có thể dùng nội dung bạn gửi lên để cải thiện sản phẩm, nên đừng dịch thông tin riêng tư.

**Claude (Anthropic) — trả phí, giải thích kỹ hơn**

1. Mở https://console.anthropic.com, tạo khoá API và nạp tiền vào tài khoản.
2. Phí tính theo lượng chữ gửi đi và nhận về. Mô hình `claude-haiku-5-5` rẻ và nhanh nhất.

## Bước 2 — Đưa ứng dụng lên mạng (miễn phí, làm một lần)

Bạn cần tạo tài khoản **một lần** để đăng ứng dụng. Sau đó, người dùng (là bạn) chỉ cần mở đường link, không phải đăng nhập gì.

### Cách A: GitHub Pages (khuyên dùng)

1. Tạo tài khoản tại https://github.com (nếu chưa có).
2. Bấm **New repository**, đặt tên (ví dụ `tam-ngu`) và chọn **Public**. (Gói miễn phí chỉ bật được Pages cho repository Public. Điều này không sao vì mã nguồn không chứa khoá.)
3. Bấm **uploading an existing file**, kéo **toàn bộ nội dung** thư mục này vào (gồm cả thư mục `icons`), rồi bấm **Commit changes**.
4. Vào **Settings → Pages**. Ở mục *Branch* chọn `main` và `/ (root)`, rồi bấm **Save**.
5. Đợi 1–2 phút. Link sẽ có dạng `https://ten-cua-ban.github.io/tam-ngu/`.

### Cách B: Netlify hoặc Cloudflare Pages

- **Netlify:** đăng nhập https://app.netlify.com, chọn *Add new site → Deploy manually* và kéo thư mục này vào.
- **Cloudflare Pages:** đăng nhập https://dash.cloudflare.com, chọn *Workers & Pages → Create → Pages → Upload assets* và kéo thư mục này vào.

### Cách C: Chỉ dùng trên máy tính, không cần đưa lên mạng

Bấm đúp `index.html` để mở bằng Chrome hoặc Edge. Dịch và giọng đọc vẫn chạy, nhưng **không cài thành ứng dụng được** và không có chế độ ngoại tuyến. Muốn dùng trên điện thoại thì hãy dùng cách A hoặc B.

## Bước 3 — Mở và cài lên máy

1. Mở link ứng dụng. Vào tab **Cài đặt**, chọn dịch vụ, dán khoá, rồi bấm **Lưu** và **Kiểm tra khoá**.
2. Cài thành ứng dụng:
   - **iPhone / iPad:** mở link bằng **Safari**, bấm nút Chia sẻ rồi chọn **Thêm vào MH chính**.
   - **Android:** mở link bằng **Chrome**, bấm menu ⋮ rồi chọn **Cài đặt ứng dụng** (hoặc *Thêm vào màn hình chính*).
   - **Máy tính:** trong Chrome hoặc Edge, bấm biểu tượng cài đặt ở cuối thanh địa chỉ (hoặc nút **Cài ứng dụng** trong trang).

> Ứng dụng cài trên mỗi máy có dữ liệu riêng: khoá, sổ từ, lịch sử. Muốn chuyển dữ liệu sang máy khác, vào **Cài đặt → Sao lưu**, bấm *Tải bản sao lưu* ở máy cũ, rồi bấm *Khôi phục từ tệp* ở máy mới.

## Giọng đọc

Ứng dụng dùng giọng đọc có sẵn trên máy, nên miễn phí và chạy được khi không có mạng. Nếu bấm Nghe mà không có tiếng hoặc giọng sai ngôn ngữ, hãy cài thêm giọng:

- **iPhone / iPad:** Cài đặt → Trợ năng → Nội dung được đọc → Giọng nói → tải giọng tiếng Trung (Trung Quốc đại lục), tiếng Nga, tiếng Anh.
- **Android:** Cài đặt → tìm “Chuyển văn bản thành giọng nói” → chọn công cụ của Google → Cài đặt dữ liệu giọng nói → tải tiếng Trung, tiếng Nga, tiếng Anh.
- **Windows:** Cài đặt → Thời gian và ngôn ngữ → Giọng nói → Thêm giọng nói.

Sau khi cài thêm giọng, vào **Cài đặt → Giọng đọc** để chọn giọng bạn thích và bấm nghe thử.

## Gặp lỗi?

| Thông báo | Cách xử lý |
|---|---|
| Khoá API không đúng | Sao chép lại khoá, dán vào Cài đặt và bấm Kiểm tra khoá. |
| Không dùng được mô hình | Tên mô hình đã thay đổi. Vào Cài đặt, chọn mô hình khác trong danh sách hoặc gõ tên mới mà Google AI Studio hay Anthropic đang hiển thị. |
| Đã hết lượt tạm thời | Gói miễn phí giới hạn số lượt. Đợi một lát, hoặc tắt chế độ “Dịch 3 ngôn ngữ song song” để mỗi câu chỉ tốn 1 lượt. |
| Tài khoản API hết tiền | Áp dụng với Claude: nạp thêm tiền trong trang quản lý API. |

## Cập nhật ứng dụng

Khi có bản `index.html` mới, tải nó lên đè vào chỗ cũ (GitHub: mở tệp rồi chọn *Upload files*). Nếu thay đổi lớn, sửa dòng `const V = 'tamngu-v1'` trong `sw.js` thành `tamngu-v2` để máy tải lại giao diện mới. Khoá, sổ từ và lịch sử trên máy vẫn được giữ nguyên.
