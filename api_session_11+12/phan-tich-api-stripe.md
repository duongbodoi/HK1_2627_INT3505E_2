# Phân tích Stripe API theo các mẫu thiết kế API


## 1. Giới thiệu API được chọn

Stripe là nền tảng thanh toán trực tuyến. Qua API, lập trình viên có thể:

- tạo và quản lý khách hàng (`Customer`);
- thực hiện thanh toán (`PaymentIntent`);
- gắn phương thức thanh toán vào khách hàng (`PaymentMethod`);
- quản lý thuê bao định kỳ (`Subscription`, `SubscriptionItem`);
- xuất báo cáo (`ReportRun`);
- nhận thông báo sự kiện qua webhook.

**Lý do chọn Stripe:**

1. Là API thanh toán, nên các câu hỏi "gọi lại có an toàn không?" và "nhận trùng sự kiện thì sao?" ảnh hưởng trực tiếp tới tiền. Stripe vì vậy thể hiện rất rõ phần 2 của bài: idempotency, retry, webhook.
2. Tài liệu công khai, chi tiết, có request/response mẫu cho từng endpoint.
3. Gần với bài hands-on trên lớp (thiết kế webhook cho hệ thống thanh toán – slide 33).

**Phạm vi:** bài này tập trung vào **API v1**. Stripe còn có API v2 với một số quy ước khác (body JSON, tham số `include` thay cho `expand`, cửa sổ idempotency dài hơn). v2 chỉ được nhắc khi cần so sánh.

---

## 2. Bảng tổng hợp các pattern

Ký hiệu: ✅ có dùng · ⚠️ dùng một phần hoặc biến thể · ❌ không dùng

| Họ pattern (slide 36) | Mẫu | Stripe | Ví dụ trong Stripe |
|---|---|:---:|---|
| **CRUD lõi** | Standard methods | ⚠️ | `GET` / `POST` / `DELETE` trên `/v1/customers` – nhưng update cũng dùng `POST` |
| | Partial update | ✅ | `POST /v1/customers/:id` chỉ đổi các tham số được gửi |
| | Custom methods | ✅ | `POST /v1/payment_intents/:id/confirm`, `/capture`, `/cancel` |
| **Truy vấn & batch** | Partial retrieval | ⚠️ | Không có field mask; có thuộc tính "includable" chỉ trả về khi yêu cầu qua `expand` |
| | Pagination (cursor) | ✅ | `limit`, `starting_after`, `ending_before`, `has_more` |
| | Filtering | ✅ | `GET /v1/customers?email=...&created[gte]=...` |
| | Batch | ⚠️ | Batch Jobs API (v2, preview): bất đồng bộ, **không atomic** |
| **Quan hệ** | Cross reference + nhúng có chọn lọc | ✅ | `"customer": "cus_..."` + `expand[]=customer` |
| | Nested resources | ✅ | `GET /v1/customers/:id/payment_methods` |
| | Association resource | ✅ | `SubscriptionItem` nối `Subscription` ↔ `Price`, kèm `quantity` |
| | Add/Remove custom methods | ✅ | `POST /v1/payment_methods/:id/attach` và `/detach` |
| **Bất đồng bộ** | Long-running operation | ✅ | `POST /v1/reporting/report_runs` → `pending` → `succeeded` |
| | Rerunnable job | ⚠️ | `Subscription` hoạt động tương tự: cấu hình một lần, mỗi kỳ sinh ra một hóa đơn |
| | Webhook | ✅ | Ký bằng header `Stripe-Signature`, retry có backoff |
| **Bền vững** | Idempotency key | ✅ | Header `Idempotency-Key` cho mọi request `POST` |
| | Retry + backoff + jitter | ✅ | `429` kèm khuyến nghị exponential backoff có ngẫu nhiên; header `Stripe-Should-Retry` |

---

## 3. Phân tích chi tiết

### 3.1. CRUD lõi

#### a) Standard methods (slide 6–7)

Tài nguyên `Customer` có đủ bộ thao tác chuẩn:

| Thao tác | Endpoint Stripe | Ghi chú |
|---|---|---|
| Get | `GET /v1/customers/:id` | |
| List | `GET /v1/customers` | Sắp xếp theo thời gian tạo, mới nhất trước |
| Create | `POST /v1/customers` | |
| Update | `POST /v1/customers/:id` | **Không dùng PATCH/PUT** – xem antipattern ở mục 4.1 |
| Delete | `DELETE /v1/customers/:id` | Customer đã xóa **vẫn GET lại được** để tra lịch sử |

Điểm đáng chú ý là `DELETE` khớp với slide 6: xóa **không nhất thiết là xóa vật lý**. Stripe giữ lại bản ghi customer đã xóa để phục vụ việc tra lịch sử.

#### b) Partial update (slide 10)

Update của Stripe có hành vi **cập nhật một phần**: tham số nào không gửi thì giữ nguyên. Nhờ vậy Stripe tránh được "bẫy của PUT" (gửi thiếu trường làm mất dữ liệu).

```bash
# Chỉ đổi metadata, các trường khác (name, email, address...) giữ nguyên
curl https://api.stripe.com/v1/customers/cus_NffrFeUfNV2Hib \
  -u "sk_test_...:" \
  -d "metadata[order_id]=6735"
```

Ngữ nghĩa giống PATCH / JSON Merge Patch trong slide 10, chỉ khác là dùng method `POST` và body dạng form-encoded.

#### c) Custom methods (slide 11)

`PaymentIntent` có các động tác nghiệp vụ không phải đọc–ghi thông thường:

```
POST /v1/payment_intents/:id/confirm   → xác nhận khách muốn thanh toán
POST /v1/payment_intents/:id/capture   → thu tiền đã được giữ (authorize)
POST /v1/payment_intents/:id/cancel    → hủy thanh toán
```

- **Đúng tinh thần mẫu:** tên động tác rõ nghĩa và gắn với tài nguyên cụ thể. Stripe không nhét action vào query flag kiểu `?do=cancel` (antipattern ở slide 38).
- **Khác quy ước Geewax:** Stripe dùng thêm một đoạn path (`/cancel`) thay vì dấu hai chấm (`:cancel`). Hệ quả được phân tích ở mục 4.2.
- Custom method còn đi kèm **kiểm tra trạng thái**. Ví dụ `capture` chỉ chạy khi PaymentIntent đang ở `requires_capture`, và `cancel` trả lỗi nếu PaymentIntent đã bị hủy hoặc không còn ở trạng thái hủy được.

---

### 3.2. Truy vấn & batch

#### a) Partial retrieval (slide 9)

Stripe **không có field mask** kiểu `?fields=name,email` để bớt trường. Thay vào đó Stripe đi theo hướng ngược lại:

- Một số thuộc tính nặng được **ẩn mặc định** và gắn nhãn "includable". Client chỉ nhận chúng khi chủ động yêu cầu qua `expand`. Ví dụ: `line_items` của Checkout Session, hay `number`/`cvc` của thẻ Issuing.
- Kết quả là response mặc định gọn hơn. Đây vẫn là một dạng *partial retrieval* theo nghĩa "không trả về mọi thứ". Tuy vậy client không tự cắt bớt được các trường thông thường.

#### b) Pagination – cursor (slide 15)

Mọi List API của Stripe dùng chung cấu trúc phân trang bằng cursor:

```bash
curl -G https://api.stripe.com/v1/customers \
  -u "sk_test_...:" \
  -d limit=3 \
  -d starting_after=cus_4QFJOjw2pOmAGJ
```

```json
{
  "object": "list",
  "url": "/v1/customers",
  "has_more": true,
  "data": [ ... ]
}
```

- **Cursor chính là id của object:** `starting_after` lấy trang cũ hơn sau object đó, `ending_before` lấy trang mới hơn. Hai tham số này không dùng chung được trong một request.
- Kết quả luôn theo **thứ tự thời gian giảm dần**. Đây là "thứ tự ổn định" mà slide 15 yêu cầu cho cursor.
- `limit` từ 1 đến 100, mặc định 10. `has_more` cho biết còn trang tiếp hay không.
- SDK có sẵn **auto-pagination**, tự gọi tiếp cho tới khi `has_more = false`.
- Stripe không dùng offset/page cho List API, nên tránh được vấn đề lệch trang khi dữ liệu thay đổi (câu 3 Quiz phần 1).

#### c) Filtering (slide 16)

```bash
GET /v1/customers?email=jenny@example.com&created[gte]=1700000000&limit=10
```

- Lọc bằng **query params** trên cùng endpoint List, không tạo endpoint riêng cho từng biến thể (đúng ý 01 của slide 16).
- **Tập trường lọc được giới hạn**: List Customers chỉ lọc theo `email` (khớp chính xác, phân biệt hoa thường), khoảng thời gian `created` (`gt`/`gte`/`lt`/`lte`) và một vài tham số khác. Client không lọc được theo mọi cột (đúng ý 02).
- Lọc **kết hợp với cursor pagination** trong cùng request (đúng ý 03).
- Muốn tìm kiếm linh hoạt hơn thì Stripe tách sang **Search API** riêng (`/v1/customers/search?query=...`). Search API có đặc điểm riêng, được phân tích ở mục 4.3.

#### d) Batch operations (slide 17)

API v1 truyền thống không có endpoint kiểu `POST /customers:batchDelete`. Năm 2026 Stripe bổ sung **Batch Jobs API** (v2, đang ở dạng preview), với cách làm khác hẳn mô tả của Geewax:

1. `POST /v2/core/batch_jobs`: tạo job và chỉ định **một endpoint đích** (ví dụ `POST /v1/customers`).
2. Upload file chứa danh sách request.
3. Theo dõi trạng thái bằng **webhook hoặc polling** `GET /v2/core/batch_jobs/{id}`.
4. Tải file kết quả.

| Geewax (slide 17) | Stripe Batch Jobs |
|---|---|
| Batch **nên atomic** – thành công hết hoặc thất bại hết | **Không atomic**: có kết quả từng phần, từng request có thể lỗi riêng |
| Đồng bộ, một request trả kết quả | **Bất đồng bộ**, kết hợp với mẫu long-running operation |
| – | Chỉ hỗ trợ `POST`/`DELETE`, không có `GET`; **không đảm bảo thứ tự** xử lý |

Nhận xét: Stripe chọn đánh đổi khác. Vì phục vụ khối lượng rất lớn như migration, Stripe bỏ tính atomic và thay bằng báo cáo kết quả từng phần. Đây chính là trường hợp slide 17 nói: "nếu hỗ trợ lỗi từng phần, phải quy định rõ".

---

### 3.3. Quan hệ giữa tài nguyên

Stripe dùng đủ cả 4 cách biểu diễn quan hệ trong bài (slide 22–26).

#### a) Cross reference + nhúng có chọn lọc (slide 23)

Mặc định, quan hệ được biểu diễn bằng **id thuần**:

```json
{ "id": "ch_3Ln0...", "object": "charge", "customer": "cus_NffrFeUfNV2Hib" }
```

Khi cần chi tiết, client dùng `expand` để **nhúng object đầy đủ ngay trong response**:

```bash
curl -G https://api.stripe.com/v1/charges/ch_3Ln0... \
  -u "sk_test_...:" \
  -d "expand[]=customer" \
  -d "expand[]=payment_intent.customer"   # expand nhiều cấp bằng dấu chấm
```

- Cách này giải quyết đúng đánh đổi ở slide 23. Mặc định là id gọn nhẹ và không bị dữ liệu cũ. Khi muốn hiển thị thì nhúng, và không cần gọi thêm request.
- Có giới hạn: expand tối đa **4 cấp**. Trong danh sách thì dùng tiền tố `data.` (ví dụ `expand[]=data.customer`).
- Tài liệu Stripe cũng cảnh báo: expand sâu trên request List có thể làm request chậm. Điều này khớp với slide 32: "mỗi mẫu đều có cái giá".

#### b) Nested resources (slide 22)

```
GET /v1/customers/:id/payment_methods        → các phương thức thanh toán của 1 customer
GET /v1/customers/:id/payment_methods/:pm_id
GET /v1/invoices/:id/lines                   → các dòng của 1 hóa đơn
```

Stripe dùng lồng nhau **khi quan hệ thật sự là cha–con**: dòng hóa đơn thuộc về đúng một hóa đơn. Độ sâu thường chỉ 1–2 cấp, nên tránh được antipattern "hierarchies quá sâu" ở slide 38.

#### c) Association resource (slide 24, 26)

`SubscriptionItem` là ví dụ rất rõ của **tài nguyên cầu nối**:

- nối `Subscription` với `Price` (gói giá), là quan hệ nhiều–nhiều;
- **mang dữ liệu riêng** như `quantity` (số lượng), `metadata`, thuế, ngưỡng tính tiền. Những dữ liệu này không thuộc riêng Subscription hay riêng Price;
- có **CRUD riêng**:

```
POST   /v1/subscription_items          { subscription, price, quantity: 2 }
GET    /v1/subscription_items/:id
POST   /v1/subscription_items/:id      { quantity: 5 }     → đổi số lượng, giữ liên kết
DELETE /v1/subscription_items/:id                         → bỏ 1 gói, KHÔNG hủy cả subscription
```

Điều này khớp với worked example ở slide 26. Khi mối liên kết có dữ liệu riêng (ở đây là `quantity`), tài nguyên cầu nối cho phép sửa dữ liệu đó mà không phải xóa rồi tạo lại liên kết.

#### d) Add/Remove custom methods (slide 25)

Quan hệ PaymentMethod ↔ Customer được quản lý bằng cặp custom method:

```bash
POST /v1/payment_methods/pm_123/attach   -d customer=cus_456   # gắn vào customer
POST /v1/payment_methods/pm_123/detach                        # gỡ khỏi customer
```

- Đúng tinh thần mẫu: quan hệ chỉ là "thuộc / không thuộc", không có metadata riêng cho liên kết, nên Stripe không tạo tài nguyên cầu nối.
- Điểm khác với slide 25: tên method chỉ là `attach`/`detach`, không ghép tên cả hai tài nguyên. Muốn biết `attach` vào cái gì thì phải đọc tham số `customer` trong body.
- **Không đối xứng:** theo tài liệu, PaymentMethod đã `detach` **không thể dùng lại hay attach lại**. Như vậy "remove" ở đây thực chất mang ý nghĩa vô hiệu hóa, client cần đọc kỹ tài liệu.

---

### 3.4. Bất đồng bộ

#### a) Long-running operation (slide 12–13)

**Reporting API** gần như trùng khớp với worked example "xuất dữ liệu lớn" ở slide 13:

```bash
# Bước 1: tạo report run
curl https://api.stripe.com/v1/reporting/report_runs \
  -u "sk_live_...:" \
  -d report_type=balance.summary.1 \
  -d "parameters[interval_start]=1680000000" \
  -d "parameters[interval_end]=1680100000"
```

```json
{ "id": "frr_1MrQ...", "object": "reporting.report_run",
  "status": "pending", "result": null, "succeeded_at": null }
```

```
Bước 2: GET /v1/reporting/report_runs/frr_1MrQ...   → status: pending
Bước 3: GET /v1/reporting/report_runs/frr_1MrQ...   → status: succeeded, result.url = file kết quả
```

- Request tạo trả về ngay một **object có id và trạng thái**. Client không phải giữ kết nối HTTP trong lúc chờ.
- Có trạng thái lỗi (`failed`, kèm thông tin lỗi), đúng yêu cầu "cần có trạng thái lỗi" ở slide 12.
- **Kết hợp với webhook:** khi chạy xong, Stripe gửi sự kiện `reporting.report_run.succeeded` hoặc `reporting.report_run.failed`. Client nhờ đó không cần poll liên tục. Đây là đúng gợi ý "poll hoặc đăng ký webhook" ở slide 32.
- Đây cũng là câu trả lời cho câu hỏi thảo luận ở slide 13: client tắt máy giữa chừng thì chỉ cần giữ `frr_...` để quay lại lấy kết quả, không phải chạy lại báo cáo.

`PaymentIntent` cũng mang tinh thần của mẫu này. Mỗi thanh toán là một tài nguyên có **máy trạng thái** (`requires_payment_method` → `requires_confirmation` → `requires_action` → `processing` → `succeeded` / `canceled`), và client theo dõi trạng thái thay vì chờ một response duy nhất.

#### b) Rerunnable job (slide 27) – biến thể

Stripe không có tài nguyên "job" tổng quát, nhưng `Subscription` vận hành theo cùng ý tưởng:

| Rerunnable job (slide 27) | Subscription của Stripe |
|---|---|
| Lưu **spec** một lần | Lưu customer + các `items` (gói giá, số lượng) một lần |
| Có **lịch** chạy | Chu kỳ tính tiền (tháng/năm) |
| Bật/tắt | Tạm dừng / hủy subscription |
| Mỗi lần chạy sinh **một execution riêng** | Mỗi kỳ sinh **một Invoice riêng**, có lịch sử và trạng thái riêng |

#### c) Webhook (slide 28–30)

Webhook của Stripe là ví dụ đầy đủ cho phần "Vấn đề thật sự phía sau webhook" (slide 29):

| Vấn đề (slide 29) | Cách Stripe xử lý |
|---|---|
| **Thất bại** | Endpoint phải trả `2xx`. Nếu không, Stripe coi là thất bại. |
| **Gửi lại** | Live mode: retry với **exponential backoff trong tối đa 3 ngày**. Test mode: 3 lần trong vài giờ. Hết hạn mà vẫn lỗi thì endpoint có thể bị vô hiệu hóa. |
| **Nhận trùng** | Tài liệu nói rõ endpoint có thể nhận cùng một sự kiện nhiều lần. Khuyến nghị **lưu event id (`evt_...`) đã xử lý và bỏ qua nếu gặp lại**. |
| **Sai thứ tự** | Stripe **không đảm bảo thứ tự** giao sự kiện. Khi cần trạng thái chính xác, receiver nên GET lại object từ API. |
| **Xác thực** | Header `Stripe-Signature` gồm timestamp `t=` và chữ ký `v1=` (HMAC-SHA256). Thư viện mặc định từ chối sự kiện có timestamp lệch quá **5 phút** để chống replay. |

Thiết kế này khớp với kết luận của slide 29: webhook có retry là **at-least-once**, nên receiver phải chống trùng và chịu được sự kiện đến sai thứ tự.

---

### 3.5. Tính bền vững (resilience)

#### a) Idempotency key (slide 30)

Stripe là nguồn gốc phổ biến của mẫu này (blog *"Designing robust and predictable APIs with idempotency"*):

```bash
curl https://api.stripe.com/v1/customers \
  -u "sk_test_...:" \
  -H "Idempotency-Key: KG5LxwFBepaKHyUD" \
  -d description="My First Test Customer"
```

| Quy tắc (slide 30) | Stripe |
|---|---|
| 1. Client sinh key duy nhất cho mỗi ý định | Client tự sinh, khuyến nghị dùng giá trị ngẫu nhiên như UUID v4. **Không dùng email hay dữ liệu cá nhân làm key.** |
| 2. Server lưu key + kết quả theo phạm vi và thời hạn | Lưu status code + body của lần đầu **sau khi endpoint bắt đầu thực thi**, kể cả lỗi `500`. Key có thể bị xóa sau **ít nhất 24 giờ**. |
| 3. Cùng key + cùng payload → dùng lại kết quả | Đúng như vậy. Response phát lại có header `Idempotent-Replayed: true`. |
| (bổ sung) Cùng key + **khác** payload | Trả lỗi `idempotency_error`. |
| (bổ sung) Hai request cùng key chạy song song | Trả `409 Conflict`. |

- Mọi `POST` đều nhận idempotency key. `GET` và `DELETE` thì **không cần**, vì Stripe đảm bảo hai method này idempotent theo định nghĩa (đúng slide 7).
- Request lỗi validate hoặc bị rate limit **trước khi thực thi** thì không bị lưu kết quả, nên client có thể sửa lỗi rồi gửi lại với cùng key.

#### b) Retry + exponential backoff + jitter (slide 31)

- `429 Too Many Requests` đi kèm header `Stripe-Rate-Limited-Reason` cho biết loại giới hạn bị vượt (global rate, concurrency...).
- Stripe khuyến nghị retry `429` theo **exponential backoff có thêm ngẫu nhiên (jitter)** để tránh hiệu ứng "thundering herd". Đây đúng là quy tắc ở slide 31.
- Header **`Stripe-Should-Retry: true/false`** cho client biết chắc request có nên retry hay không, thay vì phải đoán từ status code.
- SDK chính thức có thể tự sinh idempotency key và tự retry bằng exponential backoff, nhưng cần cấu hình.
- Lỗi `4xx` do client (`400` thiếu tham số, `401` sai key, `404`...) thì phải sửa nguyên nhân trước, không retry mù quáng (đúng slide 31).

---

## 4. Antipattern

### 4.1. ⛔ (Antipattern chính) Dùng `POST` cho mọi thao tác ghi, kể cả update

```
POST /v1/customers                        → TẠO customer mới
POST /v1/customers/cus_123                → CẬP NHẬT customer
POST /v1/payment_intents/pi_1/cancel      → THỰC HIỆN hành động hủy
POST /v1/payment_methods/pm_1/attach      → TẠO quan hệ
```

**Vấn đề:** Slide 6 đặt nguyên tắc *"Một bộ phương thức, nghĩa nhất quán – client chỉ cần học một tập hành vi"*. Ở Stripe, cùng một method `POST` mang ít nhất 4 nghĩa khác nhau: tạo, sửa một phần, hành động nghiệp vụ, tạo quan hệ. Vì vậy:

1. **Không dự đoán được từ method:** client, gateway hay công cụ giám sát không phân biệt được "tạo mới" với "sửa" nếu chỉ nhìn HTTP method. Phải dựa vào hình dạng URL và tài liệu.
2. **Mất ngữ nghĩa idempotent của HTTP:** cập nhật một phần về bản chất có thể làm idempotent, nhưng vì dùng `POST`, mọi thư viện HTTP và proxy đều coi nó là không an toàn để gọi lại. Stripe phải bù bằng cách yêu cầu `Idempotency-Key` cho mọi `POST`, kể cả các lệnh update vốn có thể tự idempotent.
3. **Khó tài liệu hóa và sinh code tự động:** công cụ đọc OpenAPI không suy ra được loại thao tác từ method.

**Cách làm theo mẫu chuẩn:**

```
PATCH  /v1/customers/cus_123              → partial update (slide 10)
POST   /v1/payment_intents/pi_1:cancel    → custom method (slide 11)
```

**Ghi chú công bằng:** hành vi update của Stripe vẫn là **partial update** (giữ nguyên trường không gửi), nên không dính "bẫy PUT". Thiệt hại thực tế chủ yếu là mất tính nhất quán và tính dự đoán của bộ method chuẩn, không phải mất dữ liệu. Cách thiết kế này có thể xuất phát từ lý do lịch sử, khi API v1 ra đời đầu những năm 2010 và dùng body form-encoded.

### 4.2. ⚠️ Action và collection con có cùng hình dạng URL

```
GET  /v1/customers/cus_123/payment_methods   → collection con (danh từ)
POST /v1/payment_intents/pi_1/cancel         → hành động (động từ)
```

Hai URL trên có cùng cấu trúc `/{collection}/{id}/{segment}`, nhưng `payment_methods` là tài nguyên con còn `cancel` là động từ. Người đọc phải dựa vào ngữ nghĩa tiếng Anh hoặc tài liệu để phân biệt. Quy ước `:verb` của Geewax (slide 11, 25) tách bạch hai trường hợp: `/payment_intents/pi_1:cancel` nhìn vào là biết ngay đó là hành động.

### 4.3. ⚠️ Hai cơ chế đọc danh sách không nhất quán (List API và Search API)

| | List API | Search API |
|---|---|---|
| Endpoint | `GET /v1/customers` | `GET /v1/customers/search?query=...` |
| Phân trang | `starting_after` / `ending_before` (id object) | `page` (request) / `next_page` (response) |
| Độ mới dữ liệu | Tài liệu không cảnh báo độ trễ như Search | **Có độ trễ**: thường dưới 1 phút, khi sự cố có thể đến khoảng 1 giờ |

- Client phải học **hai kiểu phân trang** cho cùng một loại tài nguyên, trái với tiêu chí "Dự đoán được – hành vi nhất quán" (slide 3).
- Search API **eventually consistent**: tài liệu khuyên không dùng cho luồng read-after-write. Kết quả tìm kiếm có thể trả về object với trạng thái đã khác với điều kiện truy vấn (ví dụ tìm `status = requires_capture` nhưng nhận về object đã `succeeded`).
- Stripe có tài liệu hóa rõ đánh đổi này nên đây không phải lỗi thiết kế nghiêm trọng. Tuy vậy, developer không đọc kỹ rất dễ dùng sai.

### 4.4. ⚠️ (Nhẹ) Xóa giá trị một trường bằng chuỗi rỗng

Vì body là form-encoded, không có giá trị `null`, nên muốn **xóa** một trường hay một key metadata thì phải gửi **chuỗi rỗng**:

```bash
-d "metadata[order_id]="       # xóa key order_id khỏi metadata
-d "metadata="                 # xóa toàn bộ metadata
```

Đây là một quy ước ngầm: không đọc tài liệu thì không biết `""` nghĩa là "đặt thành rỗng" hay "xóa trường". So với JSON Merge Patch trong slide 10, nơi `null` được quy định rõ là xóa, cách này kém rõ ràng hơn.

---

## 5. Đánh giá tác động hiệu năng (đối chiếu slide 32)

| Mẫu | Phía client | Phía server (Stripe) |
|---|---|---|
| `expand` (nhúng có chọn lọc) | Giảm số request (1 thay vì N) | Response lớn hơn; expand sâu trên List có thể chậm, nên Stripe giới hạn 4 cấp |
| Cursor pagination | Phải giữ id object cuối trang; tối đa 100 item mỗi trang | Truy vấn theo id/thời gian, tránh chi phí `OFFSET` lớn |
| Batch Jobs | Một job thay vì hàng nghìn request; không bị rate limit từng request | Lưu file, xử lý nền, quản lý kết quả từng phần |
| Long-running operation (Report Run) | Phải poll hoặc nghe webhook | Lưu object report run, quản lý hàng đợi, lưu file kết quả |
| Webhook + idempotency | Endpoint phải xác thực chữ ký, lưu event id, trả `2xx` nhanh | Ký sự kiện, lưu và retry trong tối đa 3 ngày |
| Idempotency key | Sinh và lưu key, gửi lại đúng key khi retry | Lưu key + response ít nhất 24 giờ |
| Search API | Truy vấn linh hoạt | Index riêng, chấp nhận độ trễ (eventual consistency) |

---

## 6. Kết luận

- Stripe áp dụng **gần như đủ 5 họ pattern** trong bài. Nổi bật nhất là phần **bền vững** (Idempotency-Key, `Stripe-Should-Retry`, webhook ký số có retry) và phần **quan hệ** (dùng cả id tham chiếu + `expand`, nested, association resource, attach/detach).
- Một số mẫu được Stripe biến tấu có chủ đích: batch **không atomic** và chạy **bất đồng bộ**; partial retrieval theo hướng **"mặc định ẩn, cần thì expand"** thay vì field mask.
- Antipattern chính là **dùng `POST` cho mọi thao tác ghi**, làm mất tính nhất quán của bộ method chuẩn. Kèm theo là các điểm trừ nhỏ hơn: action và collection con cùng hình dạng URL, hai cơ chế phân trang khác nhau, quy ước chuỗi rỗng để xóa trường.
- Bài học khi thiết kế API: **chọn mẫu theo yêu cầu vận hành**. Với thanh toán, Stripe ưu tiên "gọi lại an toàn" và "không mất sự kiện" lên trên hết, và sẵn sàng trả giá bằng độ phức tạp ở phía client (lưu key, chống trùng, đọc tài liệu kỹ).

---

## Tài liệu tham khảo

- Stripe API Reference – Idempotent requests: https://docs.stripe.com/api/idempotent_requests
- Stripe – Advanced error handling (idempotency, `Stripe-Should-Retry`): https://docs.stripe.com/error-low-level
- Stripe API Reference – Pagination: https://docs.stripe.com/api/pagination
- Stripe – How pagination works: https://docs.stripe.com/pagination
- Stripe – Expanding responses: https://docs.stripe.com/expand
- Stripe API Reference – Expanding responses: https://docs.stripe.com/api/expanding_objects
- Stripe API Reference – List / Update customers: https://docs.stripe.com/api/customers/list · https://docs.stripe.com/api/customers/update
- Stripe API Reference – Payment Intents (confirm/capture/cancel): https://docs.stripe.com/api/payment_intents
- Stripe API Reference – Attach / Detach PaymentMethod: https://docs.stripe.com/api/payment_methods/attach · https://docs.stripe.com/api/payment_methods/detach
- Stripe API Reference – Subscription Items: https://docs.stripe.com/api/subscription_items/create
- Stripe API Reference – Report Run object: https://docs.stripe.com/api/reporting/report_run/object
- Stripe – Report types & report run webhooks: https://docs.stripe.com/reports/report-types
- Stripe – Search (data freshness): https://docs.stripe.com/search
- Stripe – Batch Jobs: https://docs.stripe.com/batch-api
- Stripe – Rate limits: https://docs.stripe.com/rate-limits
- Stripe – Webhooks: https://docs.stripe.com/webhooks
- Stripe Blog – Designing robust and predictable APIs with idempotency: https://stripe.com/blog/idempotency
- JJ Geewax, *API Design Patterns*, Manning, 2021
- Slide bài giảng Buổi 11 & 12 – API Design Patterns, Khoa CNTT, Trường ĐH Công nghệ – ĐHQGHN
