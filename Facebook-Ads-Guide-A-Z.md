# HƯỚNG DẪN CHẠY FACEBOOK ADS TỪ A-Z

> Tài liệu chuẩn hóa quy trình chạy quảng cáo Facebook (Meta Ads) — từ chuẩn bị tài khoản đến tối ưu & scale.
> Cập nhật: 2026. Dùng được cho người mới lẫn team marketing.

---

## MỤC LỤC

1. [Tổng quan hệ sinh thái Meta Ads](#1-tổng-quan-hệ-sinh-thái-meta-ads)
2. [Chuẩn bị trước khi chạy](#2-chuẩn-bị-trước-khi-chạy)
3. [Thiết lập Business Manager & tài khoản quảng cáo](#3-thiết-lập-business-manager--tài-khoản-quảng-cáo)
4. [Pixel, Conversions API & tracking](#4-pixel-conversions-api--tracking)
5. [Cấu trúc chiến dịch (Campaign → Ad Set → Ad)](#5-cấu-trúc-chiến-dịch)
6. [Chọn mục tiêu (Objective)](#6-chọn-mục-tiêu-objective)
7. [Targeting – Nhắm đối tượng](#7-targeting--nhắm-đối-tượng)
8. [Ngân sách & đấu giá (Budget & Bidding)](#8-ngân-sách--đấu-giá)
9. [Sáng tạo nội dung quảng cáo (Creative)](#9-sáng-tạo-nội-dung-quảng-cáo-creative)
10. [Quy trình launch một chiến dịch](#10-quy-trình-launch-một-chiến-dịch)
11. [Xử lý sự cố thường gặp](#11-xử-lý-sự-cố-thường-gặp)
12. [Thuật ngữ viết tắt](#12-thuật-ngữ-viết-tắt)

---

## 1. TỔNG QUAN HỆ SINH THÁI META ADS

Facebook Ads (nay là **Meta Ads**) phân phối quảng cáo trên 4 nền tảng:
- **Facebook** (Newsfeed, Reels, Stories, Marketplace, Video feeds)
- **Instagram** (Feed, Reels, Stories, Explore)
- **Messenger**
- **Audience Network** (app/web đối tác)

**Cách Meta hoạt động (cốt lõi cần hiểu):**
Meta là một **cỗ máy đấu giá + machine learning**. Bạn không "mua vị trí", bạn nói cho Meta biết **mục tiêu** (ví dụ: mua hàng) và **ai bạn muốn tiếp cận**, rồi thuật toán tự tìm người có khả năng thực hiện hành động đó với chi phí thấp nhất. → Vì vậy **dữ liệu (Pixel/CAPI) và creative tốt** quan trọng hơn việc target chi tiết.

---

## 2. CHUẨN BỊ TRƯỚC KHI CHẠY

### 2.1. Tài sản cần có
| Tài sản | Bắt buộc | Ghi chú |
|---|---|---|
| Fanpage | ✅ | Đặt tên rõ ràng, có avatar/cover, thông tin đầy đủ |
| Tài khoản cá nhân FB (admin) | ✅ | Nên dùng nick chính chủ, đã xác minh, có lịch sử lâu |
| Business Manager (BM) | ✅ | Quản lý tập trung page, ad account, pixel, thành viên |
| Tài khoản quảng cáo | ✅ | Tạo trong BM |
| Thẻ thanh toán | ✅ | Visa/Master/thẻ ghi nợ quốc tế hoặc ví |
| Website/Landing page | ⚠️ | Cần nếu chạy chuyển đổi/traffic ngoài |
| Pixel + Conversions API | ⚠️ | Bắt buộc nếu bán hàng qua web |

### 2.2. Trước khi đốt tiền – tự trả lời 5 câu hỏi
1. **Mục tiêu kinh doanh** là gì? (đơn hàng / tin nhắn / lead / nhận diện)
2. **Khách hàng mục tiêu** là ai? (tuổi, giới, vị trí, hành vi, nỗi đau)
3. **USP** – sản phẩm hơn đối thủ ở điểm nào?
4. **Offer** – ưu đãi/lý do mua ngay là gì?
5. **Ngân sách & KPI** – chi bao nhiêu/ngày, chấp nhận CPA bao nhiêu?

> 💡 80% thất bại đến từ offer/sản phẩm/creative yếu, KHÔNG phải do "target sai".

---

## 3. THIẾT LẬP BUSINESS MANAGER & TÀI KHOẢN QUẢNG CÁO

1. Truy cập **business.facebook.com** → Tạo Business Manager (tên doanh nghiệp, email công việc).
2. **Add Page**: Business Settings → Accounts → Pages → Add.
3. **Tạo Ad Account**: Business Settings → Ad Accounts → Add → Create New (chọn múi giờ **GMT+7**, tiền tệ **VND/USD** — *không đổi được sau khi tạo*).
4. **Thêm phương thức thanh toán**: Billing → Payment Settings → Add Payment Method.
5. **Phân quyền người dùng**: Add People → gán quyền (Admin/Employee) cho từng tài sản.
6. **Bảo mật**: Bật **2FA** cho mọi admin. Bật **Security Center**.

> ⚠️ Múi giờ & tiền tệ cố định vĩnh viễn → chọn đúng ngay từ đầu.

---

## 4. PIXEL, CONVERSIONS API & TRACKING

Tracking = "mắt" của thuật toán. Không có tracking = chạy mù.

### 4.1. Cài Pixel (Dataset)
1. Events Manager → Connect Data Sources → Web → tạo **Pixel/Dataset**.
2. Cài đặt:
   - **WordPress/WooCommerce**: dùng plugin "Meta for WooCommerce" hoặc GTM.
   - **Shopify/Haravan/Sapo**: kết nối sẵn trong app.
   - **Manual**: dán base code vào `<head>`.
3. Cài qua **Google Tag Manager** (khuyến nghị) để dễ quản lý event.

### 4.2. Conversions API (CAPI) – *bắt buộc thời nay*
Do iOS14+ và trình chặn cookie, Pixel mất ~20-40% dữ liệu. **CAPI** gửi event server-to-server → khớp dữ liệu tốt hơn.
- Bật qua plugin (WooCommerce/Shopify) hoặc **Conversions API Gateway / Stape.io**.
- Đặt **Deduplication** (event_id) để không đếm trùng Pixel + CAPI.

### 4.3. Các event chuẩn cần track
`PageView` → `ViewContent` → `AddToCart` → `InitiateCheckout` → `Purchase` (kèm `value` + `currency`).
Lead gen: `Lead`, `CompleteRegistration`, `Contact`.

### 4.4. Domain & Aggregated Events
- **Verify domain** trong Business Settings → Brand Safety → Domains.
- Cấu hình **8 sự kiện ưu tiên** (Aggregated Event Measurement) cho domain.

---

## 5. CẤU TRÚC CHIẾN DỊCH

Meta Ads có 3 tầng:

```
CAMPAIGN (Mục tiêu + ngân sách CBO)
│   └─ chọn Objective, bật/tắt Advantage+ Budget
│
├── AD SET (Đối tượng + ngân sách + lịch + vị trí)
│     └─ targeting, budget (ABO), placement, optimization event
│
│     └── AD (Mẫu quảng cáo)
│           └─ hình/video, copy, headline, CTA, link
```

| Tầng | Quyết định gì |
|---|---|
| Campaign | Mục tiêu, loại đấu giá, ngân sách CBO (nếu dùng) |
| Ad Set | AI tối ưu cho hành động nào, target ai, đặt ở đâu, bao nhiêu tiền |
| Ad | Người dùng nhìn thấy gì |

---

## 6. CHỌN MỤC TIÊU (OBJECTIVE)

Meta hiện gom thành 6 nhóm (ODAX):

| Objective | Khi nào dùng | Kết quả tối ưu |
|---|---|---|
| **Awareness** | Phủ thương hiệu, sản phẩm mới | Reach, lượt xem |
| **Traffic** | Kéo người vào web/app/Messenger | Click, landing page view |
| **Engagement** | Tăng tương tác, tin nhắn, video view | Like, comment, message |
| **Leads** | Thu form/lead (Instant Form, CRM) | Lead |
| **App Promotion** | Cài đặt/hành vi trong app | Install, in-app event |
| **Sales** | Bán hàng (ecom, conversions) | Purchase, ROAS |

> 🎯 **Quy tắc vàng**: chọn objective = đúng kết quả bạn muốn. Muốn đơn hàng → chọn **Sales/Conversions**, KHÔNG chọn Engagement cho rẻ.

---

## 7. TARGETING – NHẮM ĐỐI TƯỢNG

### 7.1. Ba loại đối tượng
1. **Core Audience (đối tượng lạnh)** – theo vị trí, tuổi, giới, sở thích, hành vi.
2. **Custom Audience (đối tượng ấm)** – người đã tương tác:
   - Khách từ Pixel (xem web, add to cart, mua)
   - Danh sách khách hàng (upload SĐT/email)
   - Người tương tác Page/IG, xem video, mở form.
3. **Lookalike Audience (đối tượng giống)** – Meta tìm người *giống* tệp nguồn (1%–10%). LAL 1% = giống nhất.

### 7.2. Chiến lược target hiện đại (2026)
- **Broad targeting** đang thắng: để rộng (chỉ tuổi/giới/vị trí), thả cho AI tìm. Hiệu quả khi có dữ liệu Pixel tốt.
- **Advantage+ Audience**: Meta tự mở rộng — nên dùng khi đủ ngân sách & dữ liệu.
- **Detailed targeting** (sở thích) chỉ nên dùng khi tệp ngách rõ, hoặc test ý tưởng.
- **Loại trừ**: exclude người đã mua / đã là khách để tránh lãng phí.

### 7.3. Phễu Retargeting (rất quan trọng)
```
TOP    – Cold: Broad / LAL / Interest        → nhận biết
MIDDLE – Warm: xem web, xem video 50%+, IG    → cân nhắc
BOTTOM – Hot: AddToCart/Checkout chưa mua      → chốt đơn (offer mạnh)
```

### 7.4. Targeting riêng cho xe phân khối lớn (PKL / mô tô)

Đây là sản phẩm **giá trị cao, quyết định lâu, tệp ngách** → khác hẳn hàng tiêu dùng. Đừng để Broad hoàn toàn ngay từ đầu khi chưa có dữ liệu Pixel.

**Đặc điểm khách:**
- Chủ yếu **nam, 25–45 tuổi**, thu nhập khá, đã có bằng A2.
- Quyết định theo cảm xúc + cộng đồng (hội nhóm, review, test ride) hơn là click mua ngay.
- Hành trình dài: thấy quảng cáo → tìm hiểu → hỏi tư vấn → ra showroom → mua. → Ưu tiên mục tiêu **Leads / Messages**, không kỳ vọng Purchase trực tiếp.

**Detailed targeting (sở thích/hành vi) gợi ý:**
- Thương hiệu & dòng xe: Harley-Davidson, Ducati, Kawasaki, Honda CBR/Rebel, Yamaha, BMW Motorrad, Triumph, Royal Enfield, Cleveland Cyclewerks…
- Chủ đề: "Motorcycling", "Motorcycle clubs", "Sport bikes", "Cruiser", "Touring", "Café racer", "Motorcycle safety".
- Hành vi/khác: "Motorcycle (đã thể hiện sở thích)", người theo dõi tạp chí/trang xe, sự kiện mô tô.

**Custom & Lookalike (mạnh nhất cho ngành này):**
- Custom Audience từ: người xem video review/test ride 50%+, người nhắn tin/để lại lead, khách đã ra showroom (upload SĐT), người tương tác Page/sự kiện.
- **LAL 1–3%** từ tệp khách đã mua hoặc đã để lại lead chất lượng → tệp giống biker thực thụ.
- Khi đã đủ dữ liệu lead → mở **Advantage+ Audience** dùng các tệp trên làm gợi ý.

**Loại trừ:**
- Người đã mua / đã là khách (trừ khi bán phụ kiện, đồ chơi xe, dịch vụ bảo dưỡng — lúc đó lại target chính nhóm này).
- Tuổi < 18 (và cân nhắc < 24 nếu sản phẩm phân khối rất lớn/giá cao).

> 💡 Vì tệp ngách & đắt, hãy chạy song song: 1 ad set **Detailed (sở thích biker)** + 1 ad set **LAL từ lead/khách**, để Meta so sánh. Khi có ≥ vài chục lead chất lượng thì chuyển dần sang Broad/Advantage+.

---

## 8. NGÂN SÁCH & ĐẤU GIÁ

### 8.1. CBO vs ABO
- **ABO (Ad Set Budget)**: bạn đặt ngân sách từng ad set → kiểm soát chặt, hợp để **test**.
- **CBO / Advantage+ Campaign Budget**: ngân sách ở cấp campaign, Meta tự chia cho ad set tốt nhất → hợp để **scale**.

### 8.2. Ngân sách khởi điểm
- Tối thiểu để thuật toán học: ngân sách/ad set ≥ **2–3x CPA mục tiêu**/ngày.
- Cần ~**50 sự kiện chuyển đổi/ad set/tuần** để thoát "learning phase".
- Người mới: bắt đầu **200k–500k VND/ngày/ad set**, test 3–5 ngày rồi đánh giá.

### 8.3. Chiến lược đấu giá
| Bid strategy | Dùng khi |
|---|---|
| **Highest Volume** (mặc định) | Tối đa kết quả với ngân sách, mới chạy |
| **Cost per Result Goal** | Muốn giữ CPA quanh mức X |
| **ROAS Goal** | Ecom, muốn giữ tỷ suất lợi nhuận |
| **Bid Cap** | Người có kinh nghiệm, kiểm soát giá thầu |

> ⚠️ Đừng chỉnh sửa ad set liên tục — mỗi lần sửa lớn (ngân sách >20%, target, creative) reset learning phase.

---

## 9. SÁNG TẠO NỘI DUNG QUẢNG CÁO (CREATIVE)

**Creative quyết định 60-70% hiệu quả.** Thuật toán giỏi đến đâu cũng không cứu được mẫu quảng cáo dở.

### 9.1. Định dạng
- **Single Image** – nhanh, dễ test.
- **Video / Reels** – CTR & cost tốt nhất hiện nay, ưu tiên dọc 9:16.
- **Carousel** – nhiều sản phẩm/tính năng.
- **Collection / Catalog (DPA)** – ecom, tự động hiện sản phẩm theo hành vi.

### 9.2. Tỷ lệ khung hình (ratio) & kích thước chuẩn

| Placement | Ratio khuyến nghị | Kích thước chuẩn | Ghi chú |
|---|---|---|---|
| Feed FB/IG (ảnh) | **1:1** hoặc **4:5** | 1080×1080 / 1080×1350 | 4:5 chiếm nhiều diện tích màn hình mobile hơn |
| Feed (video) | **4:5** | 1080×1350 | 1:1 cũng chấp nhận được |
| **Stories / Reels** | **9:16** | 1080×1920 | Dọc full màn hình — placement hiệu quả nhất hiện nay |
| Carousel | 1:1 | 1080×1080 | Mọi thẻ trong carousel phải cùng ratio |
| In-stream video | 16:9 | 1920×1080 | Video ngang |
| Right column (desktop) | 1.91:1 | 1200×628 | Ít quan trọng, thường để Meta tự crop |

**Thông số kỹ thuật:**
- **Ảnh**: JPG/PNG, ≤ 30MB, tối thiểu **1080px** chiều ngang. Tránh ảnh mờ/vỡ khi bị crop.
- **Video**: MP4/MOV (codec H.264, audio AAC), ≤ 4GB, tối thiểu 1080p, 30fps.
- **Reels**: tối đa 90 giây, **hiệu quả nhất 15–30 giây**. Luôn gắn **phụ đề** — đa số người xem không bật tiếng.
- Mỗi creative nên xuất **tối thiểu 2 phiên bản**: 9:16 (Stories/Reels) + 4:5 hoặc 1:1 (Feed). Đừng để Meta tự crop từ một bản duy nhất — dễ mất chữ, mất logo.

### 9.3. Safe zone (vùng an toàn) theo từng ratio

Giao diện app che mất một phần creative tùy placement. Đặt text/logo/CTA vào vùng bị che = khách không đọc được. Mỗi ratio có vùng an toàn khác nhau:

#### a) 1:1 — 1080×1080 (Feed FB/IG)
An toàn nhất, gần như không bị UI che. Chỉ cần chừa **lề ~5–10% (~60–110px)** mỗi cạnh để tránh sát mép.
- Caption/headline hiển thị **bên ngoài** ảnh (phía dưới) → không tốn diện tích ảnh.

#### b) 4:5 — 1080×1350 (Feed video, ảnh dọc)
Chiếm nhiều màn hình mobile, nhưng **có thể bị crop về 1:1** ở một số bề mặt (vài placement, share lại).
- Giữ **nội dung quan trọng (logo, text chính) trong vùng vuông 1:1 ở giữa** (chừa trên & dưới mỗi bên ~135px).
- Phần trên/dưới chỉ để hình nền, không đặt chữ.

#### c) 9:16 — 1080×1920 (Stories & Reels)
Bị UI che nhiều nhất:

| Vùng | Phạm vi cần chừa trống | Bị che bởi |
|---|---|---|
| **Trên** | ~14% (~250px) | Tên trang, nút Follow, icon camera |
| **Dưới (Stories)** | ~20% (~350px) | CTA "Xem thêm", thanh nhập tin nhắn |
| **Dưới (Reels)** | ~35% (~670px) | Caption, tên page, CTA, nhạc nền |
| **Phải (Reels)** | ~10% (~115px) | Cột nút Like / Comment / Share |
| **Trái** | ~6% (~60px) | Lề an toàn |

→ Vùng an toàn thực tế của Reels khá hẹp: **dải giữa** (trên 250px, dưới 670px, phải 115px).

#### d) 16:9 — 1920×1080 (In-stream video)
Video ngang, ít overlay. Chừa **lề an toàn ~10%** mỗi cạnh; tránh đặt chữ sát đáy (có thể bị thanh điều khiển video che).

> 💡 **Quy tắc chung**: logo, text chính, giá, CTA → luôn nằm trong **vùng giữa an toàn**. Luôn bấm **Preview từng placement** trong Ads Manager trước khi publish.

### 9.4. Công thức copy (AIDA / PAS)
- **PAS**: Problem (nêu nỗi đau) → Agitate (khoét sâu) → Solution (sản phẩm).
- Cấu trúc post: **Hook 3 giây đầu** → lợi ích → bằng chứng (review/số liệu) → **CTA rõ ràng** → ưu đãi/khan hiếm.

### 9.5. Nguyên tắc creative thắng
- Hook mạnh trong **3 giây đầu** (video) / dòng đầu (text).
- Nói **lợi ích**, không chỉ tính năng.
- Có **bằng chứng xã hội**: review, UGC, số lượng đã bán.
- **CTA** rõ: "Nhắn tin ngay", "Mua ngay -20%".
- Hạn chế text trên ảnh (< 20% diện tích) — quy tắc 20% không còn bị chặn tự động nhưng ảnh dày chữ vẫn bị giảm phân phối.
- Test **nhiều góc nội dung** (angle), không chỉ đổi màu nút.

### 9.6. Từ ngữ bị cấm & hạn chế (đọc kỹ trước khi viết copy)

Meta quét **cả copy, text trên ảnh/video, headline lẫn landing page**. Dính từ cấm → ad bị reject; tái phạm nhiều → hạn chế/khóa tài khoản quảng cáo.

| Nhóm | Từ/cụm từ điển hình | Hệ quả |
|---|---|---|
| **Cam kết tuyệt đối** | "cam kết 100%", "khỏi hẳn", "đảm bảo kết quả", "hiệu quả tức thì", "vĩnh viễn", "duy nhất", "số 1", "tốt nhất" (không có chứng minh) | Reject |
| **Y tế / bệnh lý** | "chữa", "trị", "đặc trị", "điều trị", "khỏi bệnh", "thuốc" (cho TPCN), tên bệnh cụ thể đi kèm cam kết: ung thư, tiểu đường, huyết áp, xương khớp, vô sinh… | Reject, dễ khóa account |
| **Giảm cân / ngoại hình** | "giảm X kg trong Y ngày", "đánh bay mỡ", "trắng cấp tốc", ảnh so sánh **trước/sau** | Reject |
| **Thuộc tính cá nhân** | Câu nhắm thẳng vào người xem: "Bạn đang béo?", "Da bạn xấu?", "Bạn đang nợ nần?", ám chỉ tuổi, bệnh, tài chính, tôn giáo, giới tính của người xem | Reject — vi phạm nặng |
| **Tài chính** | "làm giàu nhanh", "lãi X%/ngày", "thu nhập khủng không cần làm", "vay nóng", "không cần thế chấp"; crypto/cho vay cần giấy phép riêng | Reject / yêu cầu xác minh |
| **Hàng cấm & hạn chế** | Thuốc lá, vape, chất kích thích, vũ khí, cờ bạc – cá độ, hàng nhái ("rep 1:1", "super fake", "F1"), động vật hoang dã | Reject, nguy cơ khóa vĩnh viễn |
| **Xe phân khối lớn / mô tô** | Cổ vũ tốc độ & lái nguy hiểm: "đua xe", "đua tốc độ", "tốc độ tối đa X km/h", "phóng nhanh", "bốc đầu", "wheelie", "drift", "bay trên đường"; lái không mũ bảo hiểm, đi bằng 1 bánh trong creative | Reject (vi phạm "nội dung lái xe nguy hiểm") |
| **Xe không hợp lệ** | "xe không giấy tờ", "xe lụi", "xe nhập lậu", "xe trốn thuế", "không cần bằng lái", "độ xe / độ pô / xe độ" (thay đổi kết cấu trái phép), xe phân khối lớn không rõ nguồn gốc | Reject, nguy cơ khóa account |
| **Giật gân / clickbait** | "SỐC", "KINH HOÀNG", "bí mật bị che giấu", "bác sĩ cũng không ngờ" | Giảm phân phối / reject |
| **Lạm dụng thương hiệu Meta** | "Facebook chứng nhận", dùng logo FB/IG sai quy cách trong creative | Reject |

**Cách viết thay thế an toàn:**

| ❌ Từ cấm | ✅ Viết lại |
|---|---|
| "Chữa khỏi viêm da" | "Hỗ trợ cải thiện tình trạng da" |
| "Giảm 5kg trong 1 tuần" | "Hỗ trợ kiểm soát cân nặng, lấy lại vóc dáng" |
| "Bạn đang béo phì?" | "Giải pháp cho người muốn vóc dáng gọn gàng" (nói về giải pháp, không nói về "bạn") |
| "Thuốc giảm cân" (TPCN) | "Viên uống hỗ trợ", "sản phẩm" |
| "Số 1 Việt Nam" | "Được 50.000+ khách hàng tin dùng" (số liệu thật, chứng minh được) |
| "Cam kết khỏi 100%" | "Hoàn tiền nếu không hài lòng" (nếu có chính sách thật) |
| "Xe phân khối lớn tốc độ 300km/h, bốc đầu cực đã" | "Mô tô phân khối lớn — thiết kế mạnh mẽ, trải nghiệm vận hành đầm chắc" (nhấn thiết kế/cảm giác lái, người mẫu đội mũ bảo hiểm) |
| "Xe không giấy tờ, không cần bằng lái" | "Xe chính hãng, đầy đủ giấy tờ, hỗ trợ đăng ký" |

> ⛔ **Đừng "lách luật"** bằng cách viết sai chính tả, chèn ký tự ("ch.ữ.a kh.ỏ.i", "g.i.ả.m c.â.n") — AI của Meta vẫn nhận diện được, và hành vi cố tình lách bị đánh giá nặng hơn: tăng nguy cơ khóa cả tài khoản chứ không chỉ reject một ad.

### 9.7. Advantage+ Creative
Bật để Meta tự tối ưu (crop, nhạc, text variation). Tốt cho test nhanh, nhưng kiểm soát kỹ với brand cao cấp.

---

## 10. QUY TRÌNH LAUNCH MỘT CHIẾN DỊCH

**Bước 1 – Campaign**
- Ads Manager → Create → chọn Objective (vd: Sales).
- Đặt tên theo cú pháp: `[Mục tiêu]_[Sản phẩm]_[Ngày]` vd `Sales_KemDuong_0612`.
- Bật/tắt Advantage+ Budget (CBO).

**Bước 2 – Ad Set**
- Chọn **conversion event** (vd: Purchase).
- Đặt ngân sách & lịch chạy.
- Chọn **đối tượng** (broad/LAL/custom).
- **Placements**: để **Advantage+ (Automatic)** lúc đầu.
- Đặt tên ad set theo tệp: `Broad_18-45`, `LAL1%_Buyers`...

**Bước 3 – Ad**
- Chọn Page + IG account.
- Upload creative, viết copy + headline + description.
- Đặt **link đích** + UTM tracking (`utm_source=facebook&utm_campaign=...`).
- Chọn **CTA button**.
- Kiểm tra Pixel tracking ON.

**Bước 4 – Review & Publish**
- Xem preview trên mọi placement.
- Publish → chờ duyệt (15 phút–24h).

> 🧪 **Cấu trúc test cho người mới**: 1 Campaign → 1–3 Ad Set (khác đối tượng) → mỗi Ad Set 2–3 Ad (khác creative). Tổng ~6 mẫu để Meta chọn.

---

## 11. XỬ LÝ SỰ CỐ THƯỜNG GẶP

| Vấn đề | Nguyên nhân | Cách xử lý |
|---|---|---|
| **Ad bị từ chối (rejected)** | Vi phạm chính sách, text quá đà, từ cấm (xem [mục 9.6](#96-từ-ngữ-bị-cấm--hạn-chế-đọc-kỹ-trước-khi-viết-copy)) | Đọc lý do, sửa creative/copy, kháng nghị (Request Review) |
| **Tài khoản bị khóa/hạn chế** | Hoạt động bất thường, thanh toán lỗi, vi phạm | Vào Account Quality → kháng nghị, xác minh danh tính |
| **Không tiêu được tiền (no delivery)** | Đối tượng quá nhỏ, bid thấp, đang chờ duyệt | Mở rộng target, tăng ngân sách, kiểm tra trạng thái |
| **CPM tăng đột biến** | Cạnh tranh mùa vụ, frequency cao | Làm mới creative, đổi đối tượng |
| **Pixel không nhận event** | Cài sai, bị chặn cookie | Kiểm tra bằng Meta Pixel Helper, bật CAPI |
| **Learning Limited** | Không đủ 50 sự kiện/tuần | Gộp ad set, tăng ngân sách, đổi event tối ưu nông hơn |
| **Đơn ảo / lead rác** | Tối ưu sai event, đối tượng rộng | Tối ưu event sâu hơn, lọc form chất lượng |

### Chính sách cần tránh (gây reject/khóa):
- Cam kết tuyệt đối ("chữa khỏi 100%"), so sánh trước/sau gây sốc.
- Ngành nhạy cảm: tài chính, giảm cân, sức khỏe, người lớn → câu chữ cẩn thận.
- Thuộc tính cá nhân ("Bạn đang béo phì?") — cấm.
- Vi phạm bản quyền hình ảnh/nhạc.

→ Danh sách từ cấm chi tiết & cách viết thay thế: xem **mục 9.6**.

---

## 12. THUẬT NGỮ VIẾT TẮT

| Viết tắt | Đầy đủ | Nghĩa |
|---|---|---|
| BM | Business Manager | Trình quản lý doanh nghiệp |
| CBO | Campaign Budget Optimization | Ngân sách ở cấp campaign |
| ABO | Ad Set Budget Optimization | Ngân sách ở cấp ad set |
| CPM | Cost Per Mille | Giá/1000 hiển thị |
| CTR | Click-Through Rate | Tỷ lệ click |
| CPC | Cost Per Click | Giá mỗi click |
| CPA | Cost Per Action | Giá mỗi hành động/kết quả |
| ROAS | Return On Ad Spend | Doanh thu/chi phí quảng cáo |
| LAL | Lookalike Audience | Đối tượng tương tự |
| CAPI | Conversions API | API chuyển đổi server-side |
| DPA | Dynamic Product Ads | Quảng cáo sản phẩm động (catalog) |
| UGC | User Generated Content | Nội dung do người dùng tạo |
| CR | Conversion Rate | Tỷ lệ chuyển đổi |
| AEM | Aggregated Event Measurement | Đo lường sự kiện tổng hợp (iOS14+) |

---
*Tài liệu nội bộ — chỉnh sửa & bổ sung theo ngành hàng cụ thể của bạn.*
