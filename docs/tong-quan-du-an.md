# KidHabit Hero: mô tả dự án, những gì đã làm và định hướng

Cập nhật: 23/12/2026, theo mã nguồn ở `main` (commit `af59fa6`, 02/11/2026).

Tài liệu này dành cho người mới tham gia, nhà đầu tư, cộng tác viên hoặc chính chủ dự án khi cần nhìn lại toàn cảnh. Nó tóm tắt sản phẩm, kiến trúc, quá trình đã làm và hướng đi tiếp. Chi tiết từng phần nằm ở các tài liệu được liên kết.

Quy ước: mục nào ghi **(đề xuất, cần chủ dự án xác nhận)** là ý kiến của người viết, chưa có trong repo hay quyết định đã chốt.

## Mục lục

1. [Tóm tắt](#1-tom-tat)
2. [Sản phẩm](#2-san-pham)
3. [Tính năng](#3-tinh-nang)
4. [Gói và mô hình doanh thu](#4-goi-va-mo-hinh-doanh-thu)
5. [Kiến trúc kỹ thuật](#5-kien-truc-ky-thuat)
6. [Bảo mật, riêng tư và chất lượng](#6-bao-mat-rieng-tu-va-chat-luong)
7. [Những gì đã làm](#7-nhung-gi-da-lam)
8. [Trạng thái hiện tại](#8-trang-thai-hien-tai)
9. [Hạn chế và việc còn dở](#9-han-che-va-viec-con-do)
10. [Định hướng](#10-dinh-huong)
11. [Câu hỏi cần chủ dự án chốt](#11-cau-hoi-can-chu-du-an-chot)
12. [Tài liệu liên quan](#12-tai-lieu-lien-quan)

## 1. Tóm tắt

KidHabit Hero là ứng dụng web (PWA) giúp ba mẹ cùng con xây thói quen tốt từ những việc nhỏ mỗi ngày. Ba mẹ giao việc, bé tự đánh dấu hoàn thành trên máy của mình, ba mẹ duyệt, bé tích sao để đổi quà do ba mẹ đặt ra. Sản phẩm dựa trên khung 47 thói quen, 16 chân dung tính cách và logic thích ứng theo bốn pha của một thói quen.

| Hạng mục | Hiện trạng |
|---|---|
| Website giới thiệu | https://kidhabithero.com (trang tĩnh, blog, bảng giá, trang khoa học) |
| Ứng dụng | https://app.kidhabithero.com (Next.js 16 trên Cloudflare Workers) |
| Dữ liệu | Supabase (PostgreSQL, RLS theo gia đình) |
| Thanh toán | PayOS, VietQR |
| Ngôn ngữ | 9: vi, en, fr, de, it, es, zh, ja, ko |
| Quy mô mã | khoảng 81.000 dòng TypeScript trong `src/`, 87 migration SQL, 445 tệp kiểm thử |
| Lịch sử | 378 commit, 223 pull request, từ 18/09/2026 đến 02/11/2026 |

## 2. Sản phẩm

### Vấn đề

Ba mẹ muốn con tự giác với việc hằng ngày (đánh răng, dọn đồ, đọc sách, học bài) nhưng bảng dán tủ lạnh nhanh bị bỏ quên, nhắc nhiều thì thành cãi nhau, còn các ứng dụng game hóa thường thưởng nhiều mà ít giúp trẻ tự làm. KidHabit Hero muốn cho gia đình một vòng lặp đơn giản, trung thực và có cơ sở: việc rõ ràng, bé tự ghi nhận, ba mẹ xác nhận, hỗ trợ giảm dần khi bé đã tự làm được.

### Người dùng

| Vai trò | Dùng để |
|---|---|
| **Bé** (3 đến 13+ tuổi) | Xem việc hôm nay, đánh dấu xong, hẹn để sau, đếm giờ, nghe đọc to, tích sao, đổi quà, chơi trò tư duy, ghi cảm xúc |
| **Ba mẹ** (chủ gia đình) | Tạo hồ sơ các con, thiết kế thói quen, duyệt việc và quà, xem tiến triển, quản lý thiết bị, thanh toán |
| **Người chăm sóc** (ông bà, cô giữ trẻ) | Được mời vào gia đình, xem tiến độ hôm nay và 7 ngày |
| **Bé 0–3 tuổi** | Nhánh riêng do người lớn dẫn dắt: ba mẹ làm mẫu (thân giáo), bé không tự tick |
| **Người vận hành** | Trang admin: khách hàng, gói, giới thiệu, phễu kích hoạt, MFA |

Phân nhóm tuổi hiển thị: nhỏ (3–8), lớn (9–12), thiếu niên (13+). Thị trường mục tiêu chính chưa được chốt (xem [PRODUCT.md](../PRODUCT.md)).

### Nguyên tắc sản phẩm

- Việc hữu ích của người dùng đặt trước phần trang trí, thành tích.
- Chỉ xác nhận kết quả từ máy chủ; việc đang chờ duyệt không được tính như đã làm.
- Không dùng sao để so sánh hay đánh giá phẩm chất của trẻ. Bảng xếp hạng công khai mặc định tắt và chỉ dùng biệt danh.
- Không hứa kết quả giáo dục. Mọi câu quảng bá phải có trong [sổ kiểm chứng](claims-ledger.md).
- Thao tác nhạy cảm cần PIN phụ huynh được máy chủ xác minh.
- Giữ bản sắc ấm áp cho trẻ và gọn gàng cho phụ huynh theo [DESIGN.md](../DESIGN.md).

## 3. Tính năng

Mô tả đầy đủ theo góc nhìn người dùng ở [bộ hướng dẫn sử dụng](huong-dan/README.md). Dưới đây là bản tóm tắt.

### 3.1 Vào ứng dụng và thiết lập

- Ba cách vào: ba mẹ đăng nhập, bé vào bằng mã/QR ghép máy, hoặc thử bản demo `/?demo=1` (dữ liệu mẫu, không ghi lên máy chủ).
- Đăng nhập email bằng liên kết hoặc mã một lần (cờ `EMAIL_CODE_LOGIN`).
- Trình hướng dẫn thiết lập năm bước cho phụ huynh mới: hồ sơ con, chọn bộ thói quen, quà, ghép máy.
- Dùng thử 7 ngày, một lần cho mỗi gia đình.
- Chọn ngôn ngữ tự động theo lựa chọn đã lưu, quốc gia, trình duyệt; đổi cỡ chữ, phông, giao diện sáng tối, âm thanh.
- Cài như ứng dụng (PWA), có trang ngoại tuyến.

### 3.2 Màn hình của bé

- Nhiệm vụ theo buổi sáng, chiều, tối; hoàn thành, hẹn để sau (vuốt hoặc nút), đếm giờ, đọc to cho bé chưa biết chữ.
- Sao, cấp độ, chuỗi ngày, trạng thái "lửa" chỉ dựa trên việc đã được duyệt.
- Huy hiệu tự động (chuỗi ngày, nhiệm vụ, sao, chân dung) và màn chúc mừng.
- Đổi quà, đặt mục tiêu quà đồng bộ giữa các máy.
- Linh vật cá nhân hóa, thư buổi sáng của linh vật (cờ), nhật ký một câu (cờ), Thành phố ước mơ (cờ).
- Bảng xếp hạng gia đình và nhóm, chỉ hiện khi ba mẹ bật và bé tham gia.
- Giao diện theo tuổi (cờ `AGE_THEME`), tự ghi mức độ tự làm (`INDEPENDENCE`), ngày nhẹ nhàng (`DAILY_EASE`).

### 3.3 Không gian của bé (cờ `CHILD_SPACE`, mới nhất)

- Ghi cảm xúc trong ngày, ghi chú nhanh, "hộp bình tĩnh", báo cho ba mẹ khi bé cần.
- Hành trình cảm xúc 30 ngày, mục tiêu tuần (bé tự đánh dấu), thư gửi ba mẹ (tối đa 300 ký tự, ba mẹ đánh dấu đã đọc và thả tim).
- Trò chơi tư duy hằng ngày được chuyển vào đây thay cho nút nổi.

### 3.4 Trò chơi tư duy hằng ngày (cờ `THINKING_GAMES`)

- Mỗi ngày một lượt chính 60–120 giây, làm xong nhiệm vụ sớm mở thêm một lượt thưởng; tối đa hai lượt.
- Bản phát hành `release-365-v3`: 2.920 lượt chơi đã duyệt cho bốn nhóm tuổi 3–5, 6–8, 9–12, 13+ (365 ngày × 2 lượt × 4 nhóm). 24 dạng trò trong tám nhóm tư duy.
- Chấm đáp án trên máy chủ, không gửi lời giải xuống trình duyệt. Bé 3–5 có nút to hơn, đọc to và gợi ý chơi cùng ba mẹ.
- Kèm câu nói hay mỗi ngày và mục "Ngày này năm xưa".
- Ba mẹ bật/tắt bằng PIN: tắt có hiệu lực ngay, bật có hiệu lực từ ngày hôm sau.
- Nghiên cứu nguồn và lộ trình nội dung: [docs/research/2026-10-17-daily-thinking-games.md](research/2026-10-17-daily-thinking-games.md).

### 3.5 Phụ huynh: hôm nay và duyệt việc

- Hàng đợi việc và quà chờ duyệt cho cả nhà, duyệt hàng loạt, từ chối kèm lý do.
- Tổng quan từng bé, nhìn lại tuần, thống kê, xu hướng mức hỗ trợ.
- Thưởng hoặc trừ sao thủ công kèm lý do (được lưu).
- In bảng thói quen tuần hoặc báo cáo tuần; chia sẻ thành tích an toàn (không lộ danh tính).
- Gợi ý AI cho phụ huynh (chia nhỏ việc, tóm tắt tuần) qua Cloudflare Workers AI, có đồng ý riêng và hạn mức (cờ `PARENT_AI`).

### 3.6 Thiết kế thói quen

- Tạo và sửa việc, lịch theo ngày trong tuần, buổi, số sao.
- Thư viện **khung 47 thói quen** gắn với 16 chân dung tính cách, kèm bản "hai phút" cho từng thói quen.
- **Chương trình thói quen thích ứng** (cờ `HABIT_PROGRAMS`): bốn pha (bắt đầu, luyện, vững, tự lập), chuyển pha theo tỷ lệ hoàn thành và mức tự làm, lùi pha khi kẹt. Ngưỡng là tham số chỉnh được, không phải "sự thật khoa học". Đặc tả ở [habit-science-and-adaptive-logic.md](habit-science-and-adaptive-logic.md).
- Tín hiệu "sau khi… thì…" cho từng thói quen; "tốt nghiệp" thói quen khi bé đã tự làm.
- Bộ **thói quen sinh hoạt hằng ngày** (đánh răng, rửa mặt…) có thể tách sáng/tối (cờ `DAILY_LIVING_HABITS`).
- Lộ trình theo tuổi, kho quà mẫu.

### 3.7 Gia đình và cài đặt

- Hồ sơ nhiều con, ảnh đại diện, chân dung.
- Mã ghép riêng cho từng bé, quét QR, thu hồi thiết bị; mỗi phiên chỉ thấy đúng một bé.
- Mời người chăm sóc qua liên kết.
- Tạm nghỉ gia đình (giữ chuỗi ngày của bé), sao lưu dữ liệu gia đình, xóa gia đình.
- Đồng ý đo lường, đồng ý AI, quyền riêng tư bảng xếp hạng, PIN phụ huynh.
- Nhắc việc cho phụ huynh có đồng ý (cờ `PARENT_REENGAGEMENT`).

### 3.8 Email vòng đời

- Hàng đợi email giao dịch (outbox) qua Brevo: xác nhận thanh toán, sắp hết hạn…
- Chuỗi email chăm sóc phụ huynh bằng tiếng Việt và chuỗi email làm quen ngày 1/3/7 có liên kết video hướng dẫn. Cả hai mặc định tắt trong mã; cấu hình Worker hiện bật `LIFECYCLE_CARE_EMAILS_ENABLED`.

### 3.9 Giới thiệu bạn bè và đối tác

- Mỗi phụ huynh có mã giới thiệu. Gia đình được giới thiệu giảm 10% đơn gói năm đầu tiên; người giới thiệu nhận hoa hồng 20% trên đơn gói năm, có thời gian giữ, đóng băng khi tranh chấp, tự hoàn khi gia đình được hoàn tiền.
- Admin duyệt và chi trả hoa hồng. Chi tiết: [affiliate-program.md](affiliate-program.md).

### 3.10 Quản trị

- Trang admin có MFA: tổng quan, khách hàng, gia hạn và hoàn tiền thủ công, ưu đãi ra mắt, đối tác, phễu kích hoạt và giữ chân (chỉ số đếm).
- Các script `verify-live-*` kiểm tra ranh giới gia đình, vòng đời, trải nghiệm và giới thiệu trên production.

### 3.11 Website giới thiệu

- Trang chủ kể chuyện, bảng giá, FAQ theo nhóm, trang Cơ sở khoa học, blog cho phụ huynh, trang pháp lý (quyền riêng tư, điều khoản, hoàn tiền 30 ngày), điều khoản đối tác.
- Tách hẳn khỏi ứng dụng: website lo SEO, ứng dụng luôn `noindex`.

## 4. Gói và mô hình doanh thu

Giá theo [`src/lib/billing/plan-catalog.ts`](../src/lib/billing/plan-catalog.ts), đơn vị VND.

| Gói | Tháng | Năm | Ghi chú |
|---|---|---|---|
| Cơ bản (1 bé) | 49.000 | 399.000 | |
| Pro (tối đa 5 bé) | 69.000 | 590.000 | |
| Pro Plus | 79.000 | 790.000 | |
| Tiện ích AI | 29.000 / tháng | | mua thêm |
| Bộ tài liệu in | 99.000 một lần | | ẩn tới khi bật cờ `PRINTABLES_SALE` |

Khuyến mãi đang có trong mã:

- Ưu đãi ra mắt: 10 gia đình đầu mua Pro Năm được nâng Pro Plus cho năm đó.
- Pro Plus Năm 690.000 (200 suất) cho khách nâng cấp.
- Mua 1 tặng 1: Pro Plus 2 năm giá 790.000 (100 suất), **hết hạn 01/01/2027**.

Kích hoạt gói chỉ xảy ra khi webhook PayOS đã xác minh chữ ký, trong giao dịch idempotent; trình duyệt không thể tự cấp gói. Có đối soát đơn kẹt, cộng dồn thời gian, mã tặng (coupon), hoàn tiền và thu hồi quyền lợi.

## 5. Kiến trúc kỹ thuật

Chi tiết: [architecture.md](architecture.md), [deployment.md](deployment.md), [ADR 0001](adr/0001-family-tenancy-and-rls.md), [ADR 0002](adr/0002-transactional-email-outbox.md).

```
Trình duyệt (React 19, PWA)
   │  chỉ giữ trạng thái giao diện + Supabase public client
   ▼
Cloudflare Worker (Next.js 16 qua OpenNext)
   │  src/app/api: chặn yêu cầu chéo trang, kiểm tra schema (zod), rate limit, PIN
   │  Workers AI binding, PayOS client (chỉ ở server)
   ▼
Supabase PostgreSQL
   RLS theo family_id, RPC có khóa dòng và idempotent, outbox email, preflight/rollback cho mỗi migration

Website tĩnh (apps/marketing) ── Cloudflare Workers Static Assets, không import mã ứng dụng
```

| Lớp | Công nghệ |
|---|---|
| Giao diện | Next.js 16.4 (App Router), React 19.3, Tailwind CSS 4, lucide-react |
| Máy chủ | Cloudflare Workers qua `@opennextjs/cloudflare`, Workers AI |
| Dữ liệu | Supabase (Postgres, Auth, SSR cookies) |
| Thanh toán | PayOS, VietQR |
| Email | Brevo qua outbox |
| Kiểm thử | Vitest (unit, API, integration migration), Playwright (e2e, a11y với axe, WebKit hằng đêm), kiểm thử SQL trên Postgres thật |
| CI/CD | GitHub Actions: lint, typecheck, test, quét bí mật, audit gói, build Cloudflare, ngân sách hiệu năng, cổng phát hành |

Thư mục chính:

| Thư mục | Nội dung |
|---|---|
| `src/app` | Trang và route API |
| `src/components` | Giao diện bé, phụ huynh, admin |
| `src/lib/store*` | Trạng thái ứng dụng, chế độ demo |
| `src/lib/domain`, `billing`, `security`, `thinking-games`, `habit-framework`, `habit-programs` | Logic nghiệp vụ |
| `src/lib/i18n` | Bản dịch 9 ngôn ngữ |
| `content/` | Nội dung trò chơi tư duy (ứng viên và bản phát hành đã duyệt) |
| `supabase/migrations`, `supabase/preflight` | Schema và kiểm tra trước khi áp |
| `apps/marketing` | Website tĩnh |
| `scripts` | Build, kiểm tra phát hành, kiểm tra live |
| `plans`, `docs/superpowers` | Kế hoạch, thiết kế, báo cáo audit |

## 6. Bảo mật, riêng tư và chất lượng

Chi tiết: [security-privacy.md](security-privacy.md), [data-recovery.md](data-recovery.md), [runbooks](runbooks/).

- Cô lập gia đình bằng RLS; mọi lệnh ghi đi qua RPC kiểm tra gia đình.
- Thiết bị của bé dùng phiên HttpOnly; cơ sở dữ liệu chỉ lưu SHA-256 của token.
- Mã ghép có giới hạn thử, rate limit bằng HMAC fingerprint.
- PIN phụ huynh xác minh ở máy chủ; các hàm cần PIN đã đóng với mọi vai trò API, chỉ gọi qua wrapper phía server.
- CSP theo nonce từng yêu cầu, header bảo mật, chặn yêu cầu chéo trang ở mọi route ghi.
- Nội dung bé viết (nhật ký, Không gian của bé) không đi vào đo lường. Đo lường cần đồng ý của phụ huynh.
- AI chỉ nhận dữ liệu đã ẩn danh (tiêu đề việc, số đếm), có đồng ý riêng, hạn mức theo gia đình và trần 5.000 lượt/ngày toàn hệ thống.
- Hai đợt audit toàn dự án (27/10/2026 và phần còn lại) có báo cáo và nhật ký sửa trong `plans/audit-2026-10-27*`; lỗi P1/P2 đã sửa ở PR #208, #209.
- Mục tiêu WCAG 2.2 AA, hiển thị tốt ở 375/768/1280px, hỗ trợ giảm chuyển động. Đây là mục tiêu kiểm thử, chưa phải chứng nhận.

## 7. Những gì đã làm

### 7.1 Dòng thời gian

| Thời gian | Kết quả chính |
|---|---|
| 18–19/09 | Khởi tạo Next.js; phiên bản đầu tiên có 16 chân dung WIT, thanh toán PayOS, 9 ngôn ngữ, đồng bộ Supabase; mã ghép riêng từng bé |
| 19–22/09 | Kế hoạch "hoàn thiện sản phẩm" 9 giai đoạn: danh tính và RLS, ghép thiết bị an toàn, thanh toán, đồng bộ có thẩm quyền, onboarding, bản địa hóa, hiệu năng, quan sát vận hành. Chạy trên Cloudflare Workers |
| 22–26/09 | Làm mới trải nghiệm: linh vật, thư viện thói quen và quà chuẩn, trạng thái lửa, mục tiêu quà, tạm nghỉ gia đình, bản đồ hành trình, hẹn để sau, nhật ký, Thành phố ước mơ, nhắc việc, đo lường có đồng ý |
| 27–29/09 | Audit và khắc phục lớn (PR #1); tách website và ứng dụng (PR #5); viết lại quyền riêng tư, điều khoản, hoàn tiền 30 ngày; dùng thử 7 ngày; huy hiệu |
| 30/09 | Chương trình thói quen thích ứng 6 giai đoạn; trang Cơ sở khoa học; blog; bảng xếp hạng thật có công tắc riêng tư; sao lưu dữ liệu; chặn yêu cầu chéo trang |
| 01/10 | PIN xác minh ở máy chủ, CSP nonce, đọc to, in báo cáo tuần, phễu admin, đăng nhập bằng mã email, dịch khung 47 thói quen, chương trình đối tác |
| 03–04/10 | Người chăm sóc, dịch thêm 7 ngôn ngữ và rà soát bản dịch, duyệt hàng loạt, tốt nghiệp thói quen, AI qua Workers AI (tắt), đóng các hàm cần PIN, kiểm thử WebKit hằng đêm |
| 07–11/10 | Gói Cơ bản và Pro năm 5 bé, ưu đãi ra mắt, trang chủ kể chuyện; gia cố trước ra mắt (thanh toán, hoàn tiền, đối tác, đồng thời); trình thiết lập 5 bước; mô hình giá v2; Pro Plus, tiện ích AI, tài liệu in, khuyến mãi |
| 17–24/10 | Rà soát giao diện, thiết kế lại phông và nền tảng thị giác, xử lý mất phản hồi DB; ra mắt AI (đồng ý, công bố riêng tư); trò chơi tư duy: nghiên cứu, schema, nội dung 365 ngày, duyệt biên tập, đưa lên production trong ngân sách Worker |
| 24–26/10 | Thói quen sinh hoạt hằng ngày; tách đánh răng sáng/tối |
| 27–29/10 | Audit toàn dự án và phần còn lại; sửa bảo mật (PIN cho quản lý quà, chặn thói quen vai trò phụ huynh), khôi phục thanh toán trễ, a11y, CI |
| 30/10 | Trò chơi tư duy v2 rồi v3 cho cả bốn nhóm tuổi; bật có hiệu lực ngay; công tắc rõ ràng cho phụ huynh |
| 02/11 | Không gian của bé (giai đoạn 1 và 2), chuỗi email chăm sóc và làm quen, đưa trò chơi vào Không gian của bé |

### 7.2 Tài liệu và truyền thông đã có

- Bộ hướng dẫn sử dụng 13 chương ở [docs/huong-dan](huong-dan/README.md), đang dịch sang 7 ngôn ngữ (`docs/huong-dan/translations-pending`).
- Tài liệu kỹ thuật: kiến trúc, triển khai, bảo mật, khôi phục dữ liệu, đo lường, hợp đồng dữ liệu khung thói quen, sổ kiểm chứng, runbook sự cố, vòng đời và hoàn tiền, quan sát production.
- Video ra mắt (bản đầy đủ và bản điểm nổi bật) và 8 video hướng dẫn tiếng Việt có giọng đọc, phụ đề (bắt đầu, màn hình bé, đổi quà và thành phố, duyệt việc, thiết kế thói quen, gia đình và cài đặt, gói và dùng thử, cài ứng dụng). Các tệp nằm trong thư mục chung của dự án, không nằm trong repo; video quay ở bản demo ngày 30/10/2026.

## 8. Trạng thái hiện tại

- Ứng dụng và website đã chạy production trên tên miền `kidhabithero.com`.
- Nhiều tính năng nằm sau cờ `NEXT_PUBLIC_*`, mặc định tắt trong mã. Giá trị production lấy từ biến GitHub Actions nên repo không cho biết cờ nào đang bật; cần xem cấu hình CI để xác nhận. Danh sách cờ ở [`src/lib/experience-flags.ts`](../src/lib/experience-flags.ts).
- Cấu hình Worker (`wrangler.jsonc`) đang bật: trò chơi tư duy phía server, email vòng đời qua Brevo, email chăm sóc.
- Bản điều khoản ngày 11/10/2026 (thêm Pro Plus, tiện ích AI) được ghi trong commit là bản nháp chờ chủ dự án duyệt; trang pháp lý có cờ `LEGAL_PAGES_APPROVED`.
- Không có hoạt động mã nào sau 02/11/2026.

## 9. Hạn chế và việc còn dở

Những điểm sau có ghi trong repo:

- **Chưa có bằng chứng hiệu quả với trẻ thật.** Trò chơi tư duy chưa có duyệt biên tập độc lập hay thử nghiệm với trẻ; độ khó giữa các nhóm tuổi mới được đo bằng chỉ số cấu trúc. Không được quảng bá là "tăng IQ" hay "đã thử nghiệm".
- **Ứng viên nội dung v2** cần tạo lại và duyệt lại sau khi engine đổi (ghi chú PR #209); bản phát hành v3 không bị ảnh hưởng.
- Kiểm thử e2e trên hệ thống thật của trò chơi đang bị bỏ qua trong CI khi không có môi trường thật; chưa đo CPU chấm điểm trên Worker.
- Bản dịch hướng dẫn sử dụng cho 7 ngôn ngữ còn chờ.
- Khung 47 thói quen: bản tiếng Anh và Hàn là bản dịch tạm.
- Cloudflare khuyến nghị đánh giá `vinext` trước lần nâng cấp nền tảng tiếp theo (OpenNext hiện vẫn dùng được).
- Khuyến mãi Mua 1 tặng 1 hết hạn 01/01/2027.

## 10. Định hướng

### 10.1 Đã có thiết kế trong repo, chưa làm

| Hạng mục | Trạng thái | Tài liệu |
|---|---|---|
| **R4 "Cả nhà"**: việc chung cả nhà, ba mẹ làm mẫu, thử thách gia đình, thẻ "Nhà mình hôm nay", lời cảm ơn | Bản thiết kế chờ duyệt. Điều kiện bắt đầu: R1–R3 chạy thật ít nhất 4 tuần trên vài gia đình và có phản hồi. Cờ `FAMILY_HABITS` | [family-habits-design](superpowers/specs/2026-10-04-family-habits-design.md) |
| **R5 nhắc đẩy (Web Push)** | Mới khảo sát | [workers-ai-spike](superpowers/specs/2026-10-04-workers-ai-spike.md) |
| **Bán bộ tài liệu in** | Đã có trong thanh toán, chờ bật cờ | [addons plan](superpowers/plans/2026-10-11-addons-pro-plus-printables.md) |
| **Ebook / quà tặng về khoa học thói quen** | Ghi là "task riêng, làm sau" | [habit-science-and-adaptive-logic.md](habit-science-and-adaptive-logic.md) |
| **Mở rộng trò chơi tư duy** (generator câu đố, nhóm trò mới) | Đề xuất trong nghiên cứu | [daily-thinking-games.md](research/2026-10-17-daily-thinking-games.md) |

### 10.2 Lộ trình gợi ý (đề xuất, cần chủ dự án xác nhận)

**Ngắn hạn (đến hết tháng 1/2027): đo và ổn định**

1. Chốt cờ nào bật trên production và ghi lại vào repo.
2. Chạy thí điểm với 10–20 gia đình thật trong 4 tuần, thu phản hồi có cấu trúc. Đây cũng là điều kiện để bắt đầu R4.
3. Dùng phễu admin để theo dõi kích hoạt (ghép máy, việc đầu tiên được duyệt), giữ chân 7/30 ngày, chuyển đổi từ dùng thử sang trả phí.
4. Duyệt các bản điều khoản nháp và bật trang pháp lý chính thức.
5. Quyết định khuyến mãi sau 01/01/2027.
6. Bật dần chuỗi email làm quen, đo tỷ lệ mở và tỷ lệ quay lại.

**Trung hạn (quý 1/2027): giữ chân và lan tỏa**

1. Làm R4 "Cả nhà" nếu thí điểm cho thấy nhu cầu.
2. Thêm nhắc đẩy cho phụ huynh và bé sau khi có đồng ý.
3. Mở bán bộ tài liệu in và ebook khoa học thói quen.
4. Đẩy chương trình giới thiệu: tài liệu cho người giới thiệu, nội dung blog, video ngắn từ bộ video hướng dẫn.
5. Mời duyệt biên tập độc lập cho trò chơi tư duy và thử với nhóm trẻ nhỏ.

**Dài hạn (2027): mở rộng**

1. Chọn thị trường chính (Việt Nam trước hay song song quốc tế) dựa trên số liệu, vì sản phẩm đã có 9 ngôn ngữ nhưng thanh toán hiện chỉ PayOS/VietQR.
2. Nếu đi quốc tế: thêm cổng thanh toán quốc tế, hoàn tất bản dịch hướng dẫn và khung thói quen.
3. Cân nhắc ứng dụng di động gốc hoặc đóng gói PWA lên kho ứng dụng nếu nhắc đẩy trên iOS chưa đủ.
4. Phiên bản cho lớp học hoặc trường mầm non (giáo viên thay vai ba mẹ) nếu có nhu cầu.
5. Đánh giá chuyển sang `vinext` khi nâng cấp nền tảng.

## 11. Câu hỏi cần chủ dự án chốt

1. Thị trường và nhóm tuổi chính để ưu tiên (PRODUCT.md ghi "chưa biết").
2. Những cờ tính năng nào đang bật trên production, và cờ nào nên bật tiếp.
3. Mục tiêu kinh doanh cho 3–6 tháng tới (số gia đình trả phí, doanh thu, tỷ lệ giữ chân).
4. Có chạy thí điểm với gia đình thật để mở R4 không, và ai tổ chức.
5. Chính sách khuyến mãi sau khi Mua 1 tặng 1 hết hạn.
6. Thứ tự ưu tiên giữa R4 "Cả nhà", nhắc đẩy, tài liệu in, ebook và mở rộng quốc tế.

## 12. Tài liệu liên quan

- [README.md](../README.md): chạy local, biến môi trường, kiểm tra chất lượng
- [PRODUCT.md](../PRODUCT.md), [DESIGN.md](../DESIGN.md), [CONTRIBUTING.md](../CONTRIBUTING.md)
- [Hướng dẫn sử dụng](huong-dan/README.md)
- [Kiến trúc](architecture.md), [Triển khai](deployment.md), [Bảo mật và riêng tư](security-privacy.md)
- [Khoa học thói quen và logic thích ứng](habit-science-and-adaptive-logic.md)
- [Sổ kiểm chứng nội dung](claims-ledger.md), [Đo lường sản phẩm](product-analytics.md)
- [Chương trình đối tác](affiliate-program.md)
- Kế hoạch và audit: thư mục [`plans/`](../plans/)
