---
team: S5A
doc: data-model
version: "0.4"
---

# Data Model: S5A Reviews, Media & Trust

<div dir="rtl">

طراحی پایگاه داده PostgreSQL سرویس S5A (نظر، رسانه و اعتماد)، تیم Prometheus.

## ۱. تصمیم‌های اصلی

| موضوع | تصمیم | دلیل |
| --- | --- | --- |
| امکان خاص PostgreSQL | به PostGIS نیازی نیست. از `JSONB` فقط برای بدنه رخدادها استفاده می‌شود. | سرویس هیچ جست‌وجوی مکانی ندارد و مختصات عکس فقط داده خصوصی آن است. شکل بدنه هر نوع رخداد متفاوت است. |
| داده سرویس‌های دیگر | فقط شناسه نگه داشته می‌شود و نسخه‌ای از داده ذخیره نمی‌شود. برای قاعده `R3`، تا روشن شدن `OQ-06`، زمان نخستین فعالیت کاربر از داده خود S5A محاسبه می‌شود. | داده همیشه به‌روز می‌ماند و مالک آن همان سرویس اصلی است. |
| کلید عمومی صادرکنندگان مجوز | در پایگاه داده نیست و حداکثر ۲۴ ساعت در حافظه نهان (Redis) می‌ماند (`DE-07`). بدون کلید، ثبت نظر رد می‌شود. | کلید داده S2، S3 و S4 است و ممکن است عوض شود. |
| فایل‌های رسانه | فایل در ذخیره‌ساز شیء است و پایگاه داده فقط `storage_key` را دارد. دسترسی به فایل اصلی باید هنگام استفاده از URL نیز کنترل شود؛ URLهای قبلی بعد از `hidden` یا `deleted` نباید امکان دریافت فایل را باقی بگذارند. | پایگاه داده کوچک می‌ماند و کاربر فایل را مستقیم بارگذاری می‌کند. |
| داده خصوصی عکس | زمان و مکان عکاسی در جدول جدا و حداکثر ۹۰ روز نگه داشته می‌شود. EXIF پس از استخراج از همه فایل‌ها، از جمله فایل اصلی، پاک می‌شود. زاویه‌های پانوراما خصوصی نیستند و پیش از پاک شدن فراداده در `s5a_panorama_view` ذخیره می‌شوند. | حذف ردیف جدول کافی نیست اگر همان داده در فایل اصلی باقی بماند. |
| پردازش پس‌زمینه | کارها با Celery اجرا می‌شوند و Redis واسط صف است. وضعیت و تعداد تلاش‌ها در `s5a_media` می‌ماند. یک کار دوره‌ای رسانه‌های مانده در `processing` را دوباره به صف می‌فرستد. کارگر ردیف را قفل می‌کند و اگر وضعیت دیگر `processing` نباشد، کاری نمی‌کند. | با پاک شدن Redis یا خاموش شدن کارگر، هیچ کاری گم یا دو بار انجام نمی‌شود (`NFR-05`). |
| نشانی webhook | نشانی webhook هر تیم گیرنده، همراه با کد آن تیم، در تنظیمات سرویس است و در پایگاه داده نیست. | نشانی‌ها کم‌اند، به‌ندرت عوض می‌شوند و در درخواست هر تیم اعلام می‌شوند (`DE-14`). |
| قاعده‌های تقلب | تعریف قاعده‌ها، آستانه‌ها و مجموعه‌های A و B در تنظیمات نسخه‌دار سرویس است و پایگاه داده فقط کد، نسخه و مقدار سنجیده‌شده هر پرچم را دارد. | قاعده‌ها همراه کد تغییر می‌کنند و ویرایش آن‌ها هنگام اجرا لازم نیست. |
| پاک‌سازی داده | متن، امتیاز و نسخه‌های نظر `deleted` یا نظر `hidden` قطعی، و فایل‌ها، ردیف‌های `s5a_media_variant` و `s5a_panorama_view`، `phash` و فراداده رسانه `deleted` یا `hidden`، حداکثر پس از ۳۰ روز پاک می‌شوند (`NFR-09`). ردیف `s5a_media`، شناسه و وضعیت نظر و مجوز مصرف‌شده باقی می‌مانند. هر رخداد و ردیف‌های ارسال آن ۳۰ روز پس از تحویل موفق به همه گیرنده‌های ثبت‌شده حذف می‌شود. رخدادهای تحویل‌نشده صرفاً به علت گذشت ۹۰ روز حذف نمی‌شوند، زیرا این کار با تضمین تلاش مجدد در `FR-10.2` ناسازگار است. برای رخدادِ حاوی داده شخصی که تا ۹۰ روز تحویل نشود، سیاست حذف یا کمینه‌سازی محتوای پیام و نحوه اعلام شکست به مربی هنوز باید تعیین شود (`OQ-08`)؛ این مورد به عنوان ریسک حفظ حریم خصوصی باز می‌ماند. | داده شخصی، از جمله متن گزارش آسیب در `payload` رخداد، بیش از نیاز نمی‌ماند؛ برای گیرنده‌ای که هیچ‌وقت پاسخ نمی‌دهد، جمع کردن تضمین تحویل و سقف نگهداری اطلاعات شخصی نیازمند سیاست نهایی است. با این حال، مجوز قدیمی دوباره قابل استفاده نمی‌شود. |
| ارسال رخداد | رخدادها در جدول خروجی ثبت و با درخواست POST به نشانی هر تیم فرستاده می‌شوند. | سند فاز ۴ خبر دادن به سرویس‌ها را با webhook تعریف کرده است؛ جدول خروجی تحویل حداقل یک‌بار را تضمین می‌کند. |
| سطح نرمال | طراحی تا 3NF است. تنها استثنا `s5a_target_rating` است که از نظرها قابل محاسبه است. | امتیاز تا ۱۰۰ هدف در یک درخواست خواسته می‌شود و محاسبه هر بار آن از همه نظرها کند است. مقدار آن در همان تراکنش تغییر نظر به‌روز می‌شود. |
| پشتیبان‌گیری | هر شب یک نسخه کامل با `pg_dump` گرفته و ۷ روز نگه داشته می‌شود. از ذخیره‌ساز فایل هم روزانه نسخه گرفته می‌شود. | حجم داده کم است و از دست رفتن حداکثر یک روز داده در محیط درس پذیرفتنی است. |

**وضعیت هماهنگی (پیش‌نویس ۱۴۰۵/۱۰/۱۲):** انتشار قرارداد 0.1.0 به معنای توافق یا تأیید تیم‌های مصرف‌کننده نیست. مواردی که نیازمند پاسخ S7، S8A، S8B، C1 یا تصمیم کادر درس بوده‌اند، در این نسخه با فرض‌های محدود مستند می‌شوند و بدون پاسخ آن‌ها «مورد توافق» محسوب نمی‌شوند. رخداد `contentRemoved` فقط `hidden` و `deleted` را پوشش می‌دهد؛ خارج شدن نظر منتشرشده از دید عموم به علت ویرایش و بازگشت نظر پس از اعتراض هنوز رخداد قراردادی ندارند. مصرف‌کنندگان نباید وب‌هوک فعلی را تصویر کاملی از تغییرات وضعیت نظر فرض کنند.

**موارد باز:**

- `OQ-02`: سند S7 گزارش خام را از S5 و تصمیم درباره وضعیت اثر را از S7 می‌داند، ولی مربی هنوز تأیید نکرده است. اگر S7 مالک باشد، `s5a_damage_report`، `s5a_damage_report_media` و ستون `damage_report_id` در `s5a_moderation_case` حذف می‌شوند.
- `OQ-01`: مالک ویژگی‌های مکان (S5A یا C1) هنوز مشخص نیست. اگر C1 مالک باشد، `s5a_place_attribute` و `s5a_attribute_answer` حذف می‌شوند.
- `OQ-05`: فیلدهای `s5a_panorama_view` پیشنهاد S5A است و منتظر تأیید S8A و S8B است.
- `OQ-08`: مدت نگهداری `s5a_consumed_license` و `s5a_moderation_decision` هنوز مشخص نیست.
- نوع شناسه کاربر در هسته سامانه `BIGINT` فرض شده است.

## ۲. نمودار ER

</div>

```mermaid
erDiagram
    s5a_target ||--o{ s5a_review : "receives"
    s5a_target ||--o| s5a_target_rating : "summarized in"
    s5a_consumed_license ||--|| s5a_review : "authorizes"
    s5a_review ||--o{ s5a_review_media : "attaches"
    s5a_media ||--o{ s5a_review_media : "attached in"
    s5a_media ||--o{ s5a_media_variant : "has versions"
    s5a_media ||--o| s5a_media_metadata : "has private data"
    s5a_media ||--o| s5a_panorama_view : "viewed within"
    s5a_review ||--o{ s5a_review_revision : "edited from"
    s5a_review |o--o{ s5a_moderation_case : "judged in"
    s5a_media |o--o{ s5a_moderation_case : "judged in"
    s5a_damage_report |o--o{ s5a_moderation_case : "judged in"
    s5a_moderation_case ||--o{ s5a_fraud_flag : "opened by"
    s5a_moderation_case ||--o| s5a_moderation_decision : "closed by"
    s5a_moderation_case |o--o{ s5a_review_report : "groups"
    s5a_review ||--o{ s5a_review_report : "reported in"
    s5a_review ||--o| s5a_review_appeal : "appealed in"
    s5a_moderation_case ||--o| s5a_review_appeal : "examines"
    s5a_damage_report ||--|{ s5a_damage_report_media : "attaches"
    s5a_media ||--o{ s5a_damage_report_media : "attached in"
    s5a_target ||--o{ s5a_attribute_answer : "described by"
    s5a_place_attribute ||--o{ s5a_attribute_answer : "answered in"
    s5a_outbox_event ||--|{ s5a_outbox_delivery : "sent as"

    s5a_target {
        bigint id PK
        varchar target_type "place, trail, program"
        bigint external_id "NOT NULL, ID in C1, S4 or S3"
        bigint organizer_id "organizer in S3, only for program"
    }
    s5a_consumed_license {
        bigint id PK
        varchar issuer "S2, S3, S4"
        varchar jti "NOT NULL, license ID"
        timestamptz expires_at "NOT NULL"
        timestamptz consumed_at "NOT NULL"
    }
    s5a_review {
        bigint id PK
        bigint target_id FK "NOT NULL"
        bigint license_id FK, UK "NOT NULL"
        bigint author_id "NOT NULL, user in core"
        smallint rating "1 to 5, empty after purge"
        text body "up to 2000 characters, empty after purge"
        varchar status "published, pending_review, reported, hidden, deleted"
        integer status_version "NOT NULL"
        timestamptz status_changed_at "NOT NULL"
        timestamptz created_at "NOT NULL"
    }
    s5a_review_revision {
        bigint id PK
        bigint review_id FK "NOT NULL"
        smallint rating "NOT NULL, 1 to 5"
        text body "NOT NULL"
        timestamptz replaced_at "NOT NULL"
    }
    s5a_target_rating {
        bigint target_id PK, FK
        integer rating_sum "NOT NULL"
        integer review_count "NOT NULL"
        timestamptz updated_at "NOT NULL"
    }
    s5a_media {
        bigint id PK
        bigint owner_id "NOT NULL, user in core"
        varchar client_service "S4, S5A, S7, S8A, S8B"
        varchar media_type "image, panorama, audio"
        varchar mime_type "NOT NULL"
        bigint size_bytes "NOT NULL"
        varchar storage_key UK "NOT NULL"
        bigint phash "empty for audio and after purge"
        varchar status "awaiting_upload, processing, ready, failed, expired, hidden, deleted"
        text failure_reason "only for failed"
        smallint processing_attempts "NOT NULL, 0 to 3"
        integer status_version "NOT NULL"
        timestamptz status_changed_at "NOT NULL"
        timestamptz created_at "NOT NULL"
    }
    s5a_media_variant {
        bigint id PK
        bigint media_id FK "NOT NULL"
        varchar kind "thumbnail, medium, compressed_audio"
        varchar storage_key UK "NOT NULL"
        bigint size_bytes "NOT NULL"
    }
    s5a_media_metadata {
        bigint media_id PK, FK
        timestamptz captured_at
        numeric latitude "private"
        numeric longitude "private"
    }
    s5a_panorama_view {
        bigint media_id PK, FK
        numeric yaw_min "degrees, -180 to 180"
        numeric yaw_max "degrees, -180 to 180"
        numeric pitch_min "degrees, -90 to 90"
        numeric pitch_max "degrees, -90 to 90"
        numeric heading "degrees from north, 0 to 360"
    }
    s5a_review_media {
        bigint id PK
        bigint review_id FK "NOT NULL"
        bigint media_id FK "NOT NULL"
    }
    s5a_moderation_case {
        bigint id PK
        bigint review_id FK
        bigint media_id FK
        bigint damage_report_id FK
        varchar trigger_type "fraud_rule, user_reports, appeal, referral"
        text referral_note "only for referral"
        timestamptz queued_at "NOT NULL"
        timestamptz closed_at "empty while open"
    }
    s5a_fraud_flag {
        bigint id PK
        bigint case_id FK "NOT NULL"
        varchar rule_code "R1 to R5"
        integer rule_version "NOT NULL"
        numeric measured_value "NOT NULL"
    }
    s5a_review_report {
        bigint id PK
        bigint review_id FK "NOT NULL"
        bigint reporter_id "NOT NULL, user in core"
        varchar reason "offensive, advertising, irrelevant, fake"
        bigint case_id FK
        timestamptz created_at "NOT NULL"
    }
    s5a_review_appeal {
        bigint review_id PK, FK
        bigint case_id FK, UK "NOT NULL"
        text body "NOT NULL"
        timestamptz created_at "NOT NULL"
    }
    s5a_moderation_decision {
        bigint id PK
        bigint case_id FK, UK "NOT NULL"
        bigint moderator_id "NOT NULL, user in core"
        varchar decision "approve, hide, dismiss_reports, reject"
        text reason "required for hide and reject"
        timestamptz created_at "NOT NULL"
    }
    s5a_damage_report {
        bigint id PK
        bigint heritage_site_id "NOT NULL, heritage site in S7"
        bigint reporter_id "NOT NULL, user in core"
        text description "NOT NULL"
        varchar status "pending_review, awaiting_s7, accepted, rejected"
        text s7_reject_reason "only when S7 rejects"
        timestamptz status_changed_at "NOT NULL"
        timestamptz created_at "NOT NULL"
    }
    s5a_damage_report_media {
        bigint id PK
        bigint report_id FK "NOT NULL"
        bigint media_id FK "NOT NULL"
    }
    s5a_place_attribute {
        bigint id PK
        varchar code UK "NOT NULL"
        varchar title "NOT NULL"
    }
    s5a_attribute_answer {
        bigint id PK
        bigint target_id FK "NOT NULL"
        bigint attribute_id FK "NOT NULL"
        bigint user_id "NOT NULL, user in core"
        boolean answer "NOT NULL"
        timestamptz created_at "NOT NULL"
    }
    s5a_outbox_event {
        bigint id PK
        varchar event_type "content_removed, media_processed, damage_reported"
        jsonb payload "NOT NULL"
        timestamptz created_at "NOT NULL"
    }
    s5a_outbox_delivery {
        bigint id PK
        bigint event_id FK "NOT NULL"
        varchar consumer_code "NOT NULL, team code"
        smallint attempts "NOT NULL"
        timestamptz next_attempt_at "empty after delivery"
        timestamptz delivered_at "empty until delivered"
    }
```

<div dir="rtl">

## ۳. توضیح جدول‌ها

شناسه‌هایی که به سرویس دیگری تعلق دارند کلید خارجی ندارند و سرویس مالک آن‌ها در ستون «توضیح» آمده است.

### ۳.۱ نظر و امتیاز

#### `s5a_target`

**توضیح کلی:** چیزی که درباره آن نظر داده می‌شود: مکان، مسیر یا برنامه. نام و مشخصات هدف در سرویس مالک آن است و این جدول فقط شناسه آن را دارد. ردیف پس از نخستین مجوز معتبر یا تأیید سرویس مالک ساخته می‌شود؛ نبود ردیف یعنی «وجود هدف تأیید نشده» (`FR-08.1`).

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | کلید اصلی | شناسه ردیف |
| `target_type` | `VARCHAR(10)` | غیرخالی؛ یکی از `place`، `trail`، `program` | نوع هدف |
| `external_id` | `BIGINT` | غیرخالی؛ همراه با `target_type` یکتا | شناسه هدف در سرویس مالک: مکان در C1، مسیر در S4، برنامه در S3 |
| `organizer_id` | `BIGINT` | اختیاری؛ فقط برای `program` | شناسه برگزارکننده در S3؛ از `organizer_id` مجوز نظر S3 خوانده می‌شود (`N-04`) |

**داده نمونه:**

| `id` | `target_type` | `external_id` | `organizer_id` |
| --- | --- | --- | --- |
| `1` | `trail` | `88` | NULL |
| `2` | `place` | `4821` | NULL |
| `3` | `program` | `640` | `72` |

#### `s5a_consumed_license`

**توضیح کلی:** مجوزهای نظری که یک بار مصرف شده‌اند. قید یکتایی باعث می‌شود یک مجوز حتی در درخواست‌های همزمان فقط یک بار پذیرفته شود (`FR-01.3`). ردیف در همان تراکنش ذخیره نظر ساخته می‌شود (`FR-01.8`).

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | کلید اصلی | شناسه ردیف |
| `issuer` | `VARCHAR(4)` | غیرخالی؛ یکی از `S2`، `S3`، `S4` | سرویس صادرکننده مجوز |
| `jti` | `VARCHAR(64)` | غیرخالی؛ همراه با `issuer` یکتا | شناسه یکتای مجوز |
| `expires_at` | `TIMESTAMPTZ` | غیرخالی | زمان انقضای مجوز |
| `consumed_at` | `TIMESTAMPTZ` | غیرخالی | زمان مصرف مجوز |

**داده نمونه:**

| `id` | `issuer` | `jti` | `expires_at` | `consumed_at` |
| --- | --- | --- | --- | --- |
| `1` | `S4` | `a91f-0c27` | `2027-01-08T18:00:00+03:30` | `2027-01-01T19:10:00+03:30` |
| `2` | `S2` | `5d3e-77b0` | `2027-01-09T12:00:00+03:30` | `2027-01-02T20:05:00+03:30` |
| `3` | `S2` | `c480-19ea` | `2027-01-09T12:00:00+03:30` | `2027-01-02T20:31:00+03:30` |

#### `s5a_review`

**توضیح کلی:** نظر و امتیاز یک کاربر درباره یک هدف. نظرهای `published` و `reported` عمومی‌اند و در امتیاز حساب می‌شوند. هر کاربر برای هر هدف فقط یک نظر حذف‌نشده دارد (`FR-01.5`): زوج `(target_id, author_id)` میان ردیف‌های غیر از `deleted` یکتاست.

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | کلید اصلی | شناسه نظر |
| `target_id` | `BIGINT` | غیرخالی؛ کلید خارجی به `s5a_target` | هدف نظر |
| `license_id` | `BIGINT` | غیرخالی؛ یکتا؛ کلید خارجی به `s5a_consumed_license` | مجوزی که نظر با آن ثبت شده است |
| `author_id` | `BIGINT` | غیرخالی | شناسه نویسنده در هسته سامانه |
| `rating` | `SMALLINT` | بین ۱ تا ۵؛ فقط پس از پاک‌سازی نظر `hidden` یا `deleted` خالی | امتیاز کاربر |
| `body` | `TEXT` | حداکثر ۲۰۰۰ نویسه؛ فقط پس از پاک‌سازی نظر `hidden` یا `deleted` خالی | متن نظر |
| `status` | `VARCHAR(20)` | غیرخالی؛ یکی از `published`، `pending_review`، `reported`، `hidden`، `deleted` | وضعیت نظر در مدل حالت |
| `status_version` | `INTEGER` | غیرخالی؛ از ۱ | شماره نسخه وضعیت؛ با هر تغییر وضعیت یکی زیاد می‌شود و در رخدادها فرستاده می‌شود |
| `status_changed_at` | `TIMESTAMPTZ` | غیرخالی | زمان آخرین تغییر وضعیت؛ مبنای مهلت‌های پاک‌سازی |
| `created_at` | `TIMESTAMPTZ` | غیرخالی | زمان ثبت |

**داده نمونه:**

| `id` | `target_id` | `license_id` | `author_id` | `rating` | `body` | `status` | `status_version` | `status_changed_at` | `created_at` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `1` | `1` | `1` | `305` | `4` | بخش پایانی مسیر یخ زده بود. | `published` | `1` | `2027-01-01T19:10:00+03:30` | `2027-01-01T19:10:00+03:30` |
| `2` | `2` | `2` | `418` | `5` | فضای آرام و برخورد خوب. | `published` | `4` | `2027-01-03T10:30:00+03:30` | `2027-01-02T20:05:00+03:30` |
| `3` | `2` | `3` | `522` | `5` | عالی بود. | `pending_review` | `3` | `2027-01-04T09:15:00+03:30` | `2027-01-02T20:31:00+03:30` |

#### `s5a_review_revision`

**توضیح کلی:** نسخه‌های پیشین نظر که هنگام ویرایش نگه داشته می‌شوند و فقط داور آن‌ها را می‌بیند (`FR-03.2`). نسخه فعلی در `s5a_review` است.

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | کلید اصلی | شناسه نسخه |
| `review_id` | `BIGINT` | غیرخالی؛ کلید خارجی به `s5a_review` | نظر |
| `rating` | `SMALLINT` | غیرخالی؛ بین ۱ تا ۵ | امتیاز پیش از ویرایش |
| `body` | `TEXT` | غیرخالی؛ حداکثر ۲۰۰۰ نویسه | متن پیش از ویرایش |
| `replaced_at` | `TIMESTAMPTZ` | غیرخالی | زمان ویرایشی که این نسخه را کنار گذاشت |

**داده نمونه:**

| `id` | `review_id` | `rating` | `body` | `replaced_at` |
| --- | --- | --- | --- | --- |
| `1` | `1` | `2` | مسیر خوب بود. | `2027-01-02T08:00:00+03:30` |
| `2` | `1` | `4` | بخش پایانی یخ زده بود. | `2027-01-02T08:05:00+03:30` |

#### `s5a_target_rating`

**توضیح کلی:** جمع و تعداد امتیاز نظرهای عمومی هر هدف (`FR-05.2`). میانگین ذخیره نمی‌شود و هنگام پاسخ محاسبه می‌شود. ردیف در همان تراکنشی به‌روز می‌شود که امتیاز یا عمومی بودن نظر تغییر می‌کند.

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `target_id` | `BIGINT` | کلید اصلی؛ کلید خارجی به `s5a_target` | هدف |
| `rating_sum` | `INTEGER` | غیرخالی؛ بین `review_count` و ۵ برابر آن | جمع امتیازها |
| `review_count` | `INTEGER` | غیرخالی؛ صفر یا بیشتر | تعداد نظرهای عمومی |
| `updated_at` | `TIMESTAMPTZ` | غیرخالی | زمان آخرین به‌روزرسانی |

**داده نمونه:**

| `target_id` | `rating_sum` | `review_count` | `updated_at` |
| --- | --- | --- | --- |
| `1` | `4` | `1` | `2027-01-02T08:05:00+03:30` |
| `2` | `5` | `1` | `2027-01-03T10:30:00+03:30` |

### ۳.۲ رسانه

#### `s5a_media`

**توضیح کلی:** هر تصویر، پانوراما یا صوتی که از راه S5A بارگذاری شده است. خود فایل در ذخیره‌ساز شیء است و این جدول فقط نشانی و وضعیت آن را دارد. پیوند رسانه به محتوای S4، S7 و S8 در همان سرویس‌ها نگه داشته می‌شود.

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | کلید اصلی | شناسه رسانه |
| `owner_id` | `BIGINT` | غیرخالی | شناسه بارگذارنده در هسته سامانه |
| `client_service` | `VARCHAR(4)` | غیرخالی؛ یکی از `S4`، `S5A`، `S7`، `S8A`، `S8B` | سرویسی که رسانه برای آن بارگذاری شده است؛ `S5A` برای عکس نظر و گزارش آسیب |
| `media_type` | `VARCHAR(10)` | غیرخالی؛ یکی از `image`، `panorama`، `audio` | نوع رسانه |
| `mime_type` | `VARCHAR(50)` | غیرخالی | قالب فایل |
| `size_bytes` | `BIGINT` | غیرخالی؛ بیشتر از صفر | حجم فایل به بایت |
| `storage_key` | `VARCHAR(255)` | غیرخالی؛ یکتا | نشانی فایل اصلی در ذخیره‌ساز؛ پس از پردازش بدون فراداده خصوصی است و برای S7، S8A و S8B به‌عنوان فایل کامل داده می‌شود (`FR-09.2`) |
| `phash` | `BIGINT` | اختیاری؛ برای `audio` و پس از پاک‌سازی خالی | چکیده ادراکی ۶۴بیتی تصویر برای قاعده `R5` |
| `status` | `VARCHAR(20)` | غیرخالی؛ یکی از `awaiting_upload`، `processing`، `ready`، `failed`، `expired`، `hidden`، `deleted` | وضعیت رسانه در مدل حالت |
| `failure_reason` | `TEXT` | اختیاری؛ فقط برای `failed` | دلیل کلی شکست پردازش (`FR-02.13`) |
| `processing_attempts` | `SMALLINT` | غیرخالی؛ بین ۰ تا ۳ | تعداد تلاش‌های پردازش؛ کارگر پیش از هر تلاش آن را یکی زیاد می‌کند (`FR-02.8`) |
| `status_version` | `INTEGER` | غیرخالی؛ از ۱ | شماره نسخه وضعیت؛ با هر تغییر وضعیت یکی زیاد می‌شود و در رخدادها فرستاده می‌شود |
| `status_changed_at` | `TIMESTAMPTZ` | غیرخالی | زمان آخرین تغییر وضعیت؛ مبنای مهلت‌های پاک‌سازی |
| `created_at` | `TIMESTAMPTZ` | غیرخالی | زمان صدور نشانی بارگذاری؛ مبنای مهلت ۶۰ دقیقه‌ای تأیید |

**داده نمونه:**

| `id` | `owner_id` | `client_service` | `media_type` | `mime_type` | `size_bytes` | `storage_key` | `phash` | `status` | `failure_reason` | `processing_attempts` | `status_version` | `status_changed_at` | `created_at` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `1` | `305` | `S5A` | `image` | `image/jpeg` | `3481200` | `media/1/source` | `8110479632001234567` | `ready` | NULL | `1` | `3` | `2027-01-01T19:03:00+03:30` | `2027-01-01T19:02:00+03:30` |
| `2` | `522` | `S5A` | `image` | `image/jpeg` | `2950144` | `media/2/source` | `8110479632001234565` | `ready` | NULL | `1` | `3` | `2027-01-02T20:29:00+03:30` | `2027-01-02T20:28:00+03:30` |
| `3` | `305` | `S5A` | `image` | `image/png` | `1204880` | `media/3/source` | `-2214580071932004113` | `ready` | NULL | `1` | `3` | `2027-01-03T11:16:00+03:30` | `2027-01-03T11:15:00+03:30` |
| `4` | `412` | `S8B` | `panorama` | `image/jpeg` | `31457280` | `media/4/source` | `5521904417730091822` | `ready` | NULL | `1` | `3` | `2027-01-04T10:01:00+03:30` | `2027-01-04T10:00:00+03:30` |

#### `s5a_media_variant`

**توضیح کلی:** نسخه‌های پردازش‌شده هر رسانه برای نمایش عمومی، بدون EXIF (`FR-02.4` تا `FR-02.6`).

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | کلید اصلی | شناسه نسخه |
| `media_id` | `BIGINT` | غیرخالی؛ کلید خارجی به `s5a_media` | رسانه اصلی |
| `kind` | `VARCHAR(20)` | غیرخالی؛ یکی از `thumbnail`، `medium`، `compressed_audio`؛ همراه با `media_id` یکتا | نوع نسخه: تصویر ۳۲۰ پیکسلی، تصویر ۱۲۸۰ پیکسلی، صوت فشرده |
| `storage_key` | `VARCHAR(255)` | غیرخالی؛ یکتا | نشانی نسخه در ذخیره‌ساز |
| `size_bytes` | `BIGINT` | غیرخالی؛ بیشتر از صفر | حجم نسخه به بایت |

**داده نمونه:**

| `id` | `media_id` | `kind` | `storage_key` | `size_bytes` |
| --- | --- | --- | --- | --- |
| `1` | `1` | `thumbnail` | `media/1/thumbnail.webp` | `18240` |
| `2` | `1` | `medium` | `media/1/medium.webp` | `214300` |
| `3` | `3` | `thumbnail` | `media/3/thumbnail.webp` | `15980` |
| `4` | `4` | `thumbnail` | `media/4/thumbnail.webp` | `12460` |

#### `s5a_media_metadata`

**توضیح کلی:** زمان و مکان عکاسی که از EXIF خوانده شده است (`FR-02.7`). این داده فقط برای داور است، در قرارداد نمی‌آید و حداکثر ۹۰ روز پس از بارگذاری حذف می‌شود (`NFR-08`). به همین دلیل از `s5a_media` جداست.

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `media_id` | `BIGINT` | کلید اصلی؛ کلید خارجی به `s5a_media` | رسانه |
| `captured_at` | `TIMESTAMPTZ` | اختیاری | زمان عکاسی |
| `latitude` | `NUMERIC(9,6)` | اختیاری؛ بین ۹۰- و ۹۰ | عرض جغرافیایی |
| `longitude` | `NUMERIC(9,6)` | اختیاری؛ بین ۱۸۰- و ۱۸۰ | طول جغرافیایی |

**داده نمونه:**

| `media_id` | `captured_at` | `latitude` | `longitude` |
| --- | --- | --- | --- |
| `1` | `2027-01-01T14:20:00+03:30` | `35.83721` | `51.42188` |
| `2` | `2027-01-01T14:20:00+03:30` | NULL | NULL |

#### `s5a_panorama_view`

**توضیح کلی:** زاویه‌های هر پانوراما که پیش از پاک شدن فراداده از فایل خوانده می‌شوند (`FR-02.14`). فقط برای رسانه `panorama` ردیف دارد و به همین دلیل از `s5a_media` جداست. زاویه‌ای که در فایل نباشد خالی می‌ماند.

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `media_id` | `BIGINT` | کلید اصلی؛ کلید خارجی به `s5a_media` | پانوراما |
| `yaw_min` | `NUMERIC(6,2)` | اختیاری؛ بین ۱۸۰- و ۱۸۰ | کمترین زاویه افقی نسبت به مرکز تصویر، به درجه |
| `yaw_max` | `NUMERIC(6,2)` | اختیاری؛ بین ۱۸۰- و ۱۸۰ | بیشترین زاویه افقی نسبت به مرکز تصویر، به درجه |
| `pitch_min` | `NUMERIC(5,2)` | اختیاری؛ بین ۹۰- و ۹۰ | کمترین زاویه عمودی نسبت به افق، به درجه |
| `pitch_max` | `NUMERIC(5,2)` | اختیاری؛ بین ۹۰- و ۹۰ | بیشترین زاویه عمودی نسبت به افق، به درجه |
| `heading` | `NUMERIC(5,2)` | اختیاری؛ از ۰ تا کمتر از ۳۶۰ | جهت مرکز تصویر نسبت به شمال، ساعت‌گرد و به درجه |

**داده نمونه:**

| `media_id` | `yaw_min` | `yaw_max` | `pitch_min` | `pitch_max` | `heading` |
| --- | --- | --- | --- | --- | --- |
| `4` | `-90.00` | `90.00` | `-35.00` | `35.00` | `145.50` |

#### `s5a_review_media`

**توضیح کلی:** رسانه‌های پیوست هر نظر (رابطه چند به چند). هر نظر حداکثر ۵ رسانه `ready` متعلق به نویسنده خود دارد (`FR-02.11`)؛ این شرط در کد سرویس بررسی می‌شود.

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | کلید اصلی | شناسه ردیف |
| `review_id` | `BIGINT` | غیرخالی؛ کلید خارجی به `s5a_review`؛ همراه با `media_id` یکتا | نظر |
| `media_id` | `BIGINT` | غیرخالی؛ کلید خارجی به `s5a_media` | رسانه پیوست |

**داده نمونه:**

| `id` | `review_id` | `media_id` |
| --- | --- | --- |
| `1` | `1` | `1` |
| `2` | `3` | `2` |

### ۳.۳ اعتماد و داوری

#### `s5a_moderation_case`

**توضیح کلی:** پرونده‌های داوری. هر بار که نظر، رسانه یا گزارش آسیب به داور می‌رسد یک پرونده باز می‌شود و پرونده‌های باز به ترتیب `queued_at` و سپس `id` صف داوری‌اند (`FR-07.1`). در هر ردیف دقیقاً یکی از `review_id`، `media_id` و `damage_report_id` مقدار دارد و هر محتوا حداکثر یک پرونده باز دارد. اگر داور محتوایی را مستقیم پنهان کند، پرونده `referral` در همان لحظه باز و بسته می‌شود.

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | کلید اصلی | شناسه پرونده |
| `review_id` | `BIGINT` | اختیاری؛ کلید خارجی به `s5a_review` | نظر مورد داوری |
| `media_id` | `BIGINT` | اختیاری؛ کلید خارجی به `s5a_media` | رسانه مورد داوری |
| `damage_report_id` | `BIGINT` | اختیاری؛ کلید خارجی به `s5a_damage_report` | گزارش آسیب مورد داوری |
| `trigger_type` | `VARCHAR(20)` | غیرخالی؛ یکی از `fraud_rule`، `user_reports`، `appeal`، `referral` | علت ورود به صف: قاعده تقلب، گزارش کاربران، اعتراض، ارجاع مستقیم |
| `referral_note` | `TEXT` | فقط برای `referral` و در آن غیرخالی | دلیل ارجاع مستقیم |
| `queued_at` | `TIMESTAMPTZ` | غیرخالی | زمان ورود به صف |
| `closed_at` | `TIMESTAMPTZ` | اختیاری | زمان خروج از صف با تصمیم داور یا حذف محتوا؛ خالی یعنی پرونده باز است |

**داده نمونه:**

| `id` | `review_id` | `media_id` | `damage_report_id` | `trigger_type` | `referral_note` | `queued_at` | `closed_at` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `1` | `2` | NULL | NULL | `fraud_rule` | NULL | `2027-01-02T20:05:00+03:30` | `2027-01-02T21:00:00+03:30` |
| `2` | `3` | NULL | NULL | `fraud_rule` | NULL | `2027-01-02T20:31:00+03:30` | `2027-01-02T21:12:00+03:30` |
| `3` | `2` | NULL | NULL | `appeal` | NULL | `2027-01-03T09:00:00+03:30` | `2027-01-03T10:30:00+03:30` |
| `4` | `3` | NULL | NULL | `appeal` | NULL | `2027-01-04T09:15:00+03:30` | NULL |

#### `s5a_fraud_flag`

**توضیح کلی:** قاعده‌های تقلب که پرونده را باز کرده‌اند، همراه با شواهد آن‌ها. نظر یا گزارش آسیب مشکوک از راه پرونده به دست می‌آید. نسخه قاعده ثبت می‌شود تا علت پرچم و نتیجه ارزیابی قابل پیگیری باشد (`NFR-12`). برای گزارش آسیب فقط `R4` و `R5` اجرا می‌شوند (`DE-12`).

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | کلید اصلی | شناسه پرچم |
| `case_id` | `BIGINT` | غیرخالی؛ کلید خارجی به `s5a_moderation_case`؛ همراه با `rule_code` یکتا | پرونده داوری |
| `rule_code` | `VARCHAR(2)` | غیرخالی؛ یکی از `R1` تا `R5` | قاعده فعال‌شده: هجوم نظر، پرکاری نویسنده، حساب تازه، متن تکراری، عکس تکراری |
| `rule_version` | `INTEGER` | غیرخالی؛ از ۱ | نسخه قاعده هنگام اجرا |
| `measured_value` | `NUMERIC(10,3)` | غیرخالی | مقدار سنجیده‌شده: تعداد نظر (`R1` و `R2`)، ساعت از نخستین فعالیت (`R3`)، شباهت متن (`R4`)، فاصله `phash` (`R5`) |

**داده نمونه:**

| `id` | `case_id` | `rule_code` | `rule_version` | `measured_value` |
| --- | --- | --- | --- | --- |
| `1` | `1` | `R3` | `1` | `0.5` |
| `2` | `2` | `R5` | `1` | `1` |

#### `s5a_review_report`

**توضیح کلی:** گزارش کاربران درباره نظر نامناسب. هر کاربر هر نظر را یک بار گزارش می‌کند (`FR-06.2`). با سومین گزارش باز، نظر `published` به `reported` می‌رود، پرونده باز می‌شود و گزارش‌ها به آن وصل می‌شوند (`FR-06.3`). گزارش با بسته شدن پرونده‌اش بسته می‌شود.

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | کلید اصلی | شناسه گزارش |
| `review_id` | `BIGINT` | غیرخالی؛ کلید خارجی به `s5a_review`؛ همراه با `reporter_id` یکتا | نظر گزارش‌شده |
| `reporter_id` | `BIGINT` | غیرخالی | شناسه گزارش‌دهنده در هسته سامانه |
| `reason` | `VARCHAR(20)` | غیرخالی؛ یکی از `offensive`، `advertising`، `irrelevant`، `fake` | دلیل گزارش: توهین، تبلیغ، نامرتبط، جعلی |
| `case_id` | `BIGINT` | اختیاری؛ کلید خارجی به `s5a_moderation_case` | پرونده داوری؛ تا رسیدن به سه گزارش خالی |
| `created_at` | `TIMESTAMPTZ` | غیرخالی | زمان ثبت |

**داده نمونه:**

| `id` | `review_id` | `reporter_id` | `reason` | `case_id` | `created_at` |
| --- | --- | --- | --- | --- | --- |
| `1` | `2` | `305` | `advertising` | NULL | `2027-01-04T12:00:00+03:30` |
| `2` | `2` | `522` | `fake` | NULL | `2027-01-04T12:40:00+03:30` |

#### `s5a_review_appeal`

**توضیح کلی:** اعتراض نویسنده به پنهان شدن نظر. کلید اصلی بودن `review_id` باعث می‌شود هر نظر در کل عمر خود فقط یک اعتراض داشته باشد (`FR-07.6`). هر اعتراض یک پرونده تازه باز می‌کند.

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `review_id` | `BIGINT` | کلید اصلی؛ کلید خارجی به `s5a_review` | نظر پنهان‌شده |
| `case_id` | `BIGINT` | غیرخالی؛ یکتا؛ کلید خارجی به `s5a_moderation_case` | پرونده بررسی اعتراض |
| `body` | `TEXT` | غیرخالی | متن اعتراض |
| `created_at` | `TIMESTAMPTZ` | غیرخالی | زمان اعتراض؛ حداکثر ۱۴ روز پس از پنهان‌سازی |

**داده نمونه:**

| `review_id` | `case_id` | `body` | `created_at` |
| --- | --- | --- | --- |
| `2` | `3` | این تجربه خودم از بازدید همان روز است. | `2027-01-03T09:00:00+03:30` |
| `3` | `4` | عکس را خودم گرفته‌ام. | `2027-01-04T09:15:00+03:30` |

#### `s5a_moderation_decision`

**توضیح کلی:** تصمیم داور درباره هر پرونده. هر پرونده حداکثر یک تصمیم دارد و تاریخچه تصمیم‌های یک محتوا از پرونده‌های آن به دست می‌آید. تصمیم مجاز به نوع محتوا بستگی دارد و در کد سرویس بررسی می‌شود.

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | کلید اصلی | شناسه تصمیم |
| `case_id` | `BIGINT` | غیرخالی؛ یکتا؛ کلید خارجی به `s5a_moderation_case` | پرونده |
| `moderator_id` | `BIGINT` | غیرخالی | شناسه داور در هسته سامانه |
| `decision` | `VARCHAR(20)` | غیرخالی؛ نظر: `approve`، `hide`، `dismiss_reports`؛ رسانه: `approve`، `hide`؛ گزارش آسیب: `approve`، `reject` | تصمیم داور |
| `reason` | `TEXT` | برای `hide` و `reject` غیرخالی | دلیل تصمیم (`FR-07.5`) |
| `created_at` | `TIMESTAMPTZ` | غیرخالی | زمان تصمیم |

**داده نمونه:**

| `id` | `case_id` | `moderator_id` | `decision` | `reason` | `created_at` |
| --- | --- | --- | --- | --- | --- |
| `1` | `1` | `9` | `hide` | حساب تازه با امتیاز افراطی. | `2027-01-02T21:00:00+03:30` |
| `2` | `2` | `9` | `hide` | عکس با عکس کاربر دیگری یکسان است. | `2027-01-02T21:12:00+03:30` |
| `3` | `3` | `9` | `approve` | NULL | `2027-01-03T10:30:00+03:30` |

### ۳.۴ گزارش آسیب و ویژگی مکان

#### `s5a_damage_report`

**توضیح کلی:** گزارش کاربران درباره آسیب یک اثر تاریخی. گزارش بدون پرچم یا تأییدشده برای S7 فرستاده می‌شود و پاسخ S7 وضعیت آن را نهایی می‌کند (`FR-12.1` تا `FR-12.5`).

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | کلید اصلی | شناسه گزارش |
| `heritage_site_id` | `BIGINT` | غیرخالی | شناسه اثر در S7 |
| `reporter_id` | `BIGINT` | غیرخالی | شناسه گزارش‌دهنده در هسته سامانه |
| `description` | `TEXT` | غیرخالی | شرح آسیب |
| `status` | `VARCHAR(20)` | غیرخالی؛ یکی از `pending_review`، `awaiting_s7`، `accepted`، `rejected` | وضعیت گزارش در مدل حالت |
| `s7_reject_reason` | `TEXT` | اختیاری؛ فقط برای `rejected` | دلیل رد از سوی S7؛ دلیل رد داور در `s5a_moderation_decision` است |
| `status_changed_at` | `TIMESTAMPTZ` | غیرخالی | زمان آخرین تغییر وضعیت؛ مبنای مهلت‌های پاک‌سازی |
| `created_at` | `TIMESTAMPTZ` | غیرخالی | زمان ثبت |

**داده نمونه:**

| `id` | `heritage_site_id` | `reporter_id` | `description` | `status` | `s7_reject_reason` | `status_changed_at` | `created_at` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `1` | `215` | `305` | ترک تازه روی دیوار شمالی. | `awaiting_s7` | NULL | `2027-01-03T11:20:00+03:30` | `2027-01-03T11:20:00+03:30` |
| `2` | `198` | `305` | بخشی از کاشی‌کاری ورودی ریخته است. | `accepted` | NULL | `2027-01-05T10:00:00+03:30` | `2027-01-04T16:45:00+03:30` |

#### `s5a_damage_report_media`

**توضیح کلی:** عکس‌های هر گزارش آسیب (رابطه چند به چند). هر گزارش دست‌کم یک عکس `ready` متعلق به گزارش‌دهنده دارد (`FR-12.2`).

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | کلید اصلی | شناسه ردیف |
| `report_id` | `BIGINT` | غیرخالی؛ کلید خارجی به `s5a_damage_report`؛ همراه با `media_id` یکتا | گزارش آسیب |
| `media_id` | `BIGINT` | غیرخالی؛ کلید خارجی به `s5a_media` | عکس گزارش |

**داده نمونه:**

| `id` | `report_id` | `media_id` |
| --- | --- | --- |
| `1` | `1` | `3` |
| `2` | `2` | `1` |

#### `s5a_place_attribute`

**توضیح کلی:** فهرست ثابت ویژگی‌هایی که درباره مکان‌ها پرسیده می‌شود.

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | کلید اصلی | شناسه ویژگی |
| `code` | `VARCHAR(50)` | غیرخالی؛ یکتا | کد ویژگی در قرارداد |
| `title` | `VARCHAR(100)` | غیرخالی | عنوان نمایشی |

**داده نمونه:**

| `id` | `code` | `title` |
| --- | --- | --- |
| `1` | `wheelchair_access` | ورودی مناسب ویلچر |
| `2` | `parking` | پارکینگ |

#### `s5a_attribute_answer`

**توضیح کلی:** پاسخ هر کاربر درباره یک ویژگی یک مکان؛ فقط کاربری که برای آن مکان نظر منتشرشده دارد پاسخ می‌دهد (`FR-13.2`). تأیید ویژگی (دست‌کم ۳ پاسخ و ۷۵ درصد یکسان، `FR-13.3`) از همین پاسخ‌ها محاسبه می‌شود و ستون جدا ندارد.

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | کلید اصلی | شناسه پاسخ |
| `target_id` | `BIGINT` | غیرخالی؛ کلید خارجی به `s5a_target`؛ همراه با `attribute_id` و `user_id` یکتا | مکان |
| `attribute_id` | `BIGINT` | غیرخالی؛ کلید خارجی به `s5a_place_attribute` | ویژگی |
| `user_id` | `BIGINT` | غیرخالی | شناسه پاسخ‌دهنده در هسته سامانه |
| `answer` | `BOOLEAN` | غیرخالی | بله یا خیر |
| `created_at` | `TIMESTAMPTZ` | غیرخالی | زمان ثبت |

**داده نمونه:**

| `id` | `target_id` | `attribute_id` | `user_id` | `answer` | `created_at` |
| --- | --- | --- | --- | --- | --- |
| `1` | `2` | `1` | `418` | true | `2027-01-03T12:00:00+03:30` |
| `2` | `2` | `2` | `418` | false | `2027-01-03T12:01:00+03:30` |

### ۳.۵ رخدادهای خروجی

#### `s5a_outbox_event`

**توضیح کلی:** رخدادهایی که باید به سرویس‌های دیگر خبر داده شوند. رخداد در همان تراکنش تغییر اصلی ثبت می‌شود تا با قطع بودن سرویس مقصد از بین نرود (`FR-10.2`). شناسه ردیف همان شناسه یکتای رخداد است.

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | کلید اصلی | شناسه رخداد |
| `event_type` | `VARCHAR(30)` | غیرخالی؛ یکی از `content_removed`، `media_processed`، `damage_reported` | نوع رخداد |
| `payload` | `JSONB` | غیرخالی | بدنه پیام در لحظه رخداد |
| `created_at` | `TIMESTAMPTZ` | غیرخالی | زمان رخداد |

**داده نمونه:**

| `id` | `event_type` | `payload` | `created_at` |
| --- | --- | --- | --- |
| `1` | `content_removed` | `{"content_type": "review", "content_id": 3, "target_type": "place", "target_id": 4821, "status": "hidden", "status_version": 2, "reason": "moderation"}` | `2027-01-02T21:12:00+03:30` |
| `2` | `damage_reported` | `{"report_id": 1, "heritage_site_id": 215, "description": "…", "media_ids": [3]}` | `2027-01-03T11:20:00+03:30` |

#### `s5a_outbox_delivery`

**توضیح کلی:** وضعیت ارسال هر رخداد به هر سرویس گیرنده. خالی بودن `delivered_at` یعنی پیام هنوز تحویل نشده است. گیرنده‌ها هنگام ثبت رخداد بر اساس درخواست‌های صریح پذیرفته‌شده و نشانی وب‌هوک ثبت‌شده تعیین می‌شوند، نه صرفاً بر اساس نام تیم در SRS. برای نظر و رسانه پیوست آن، فقط از میان S1، S2 و S4 تیم‌هایی انتخاب می‌شوند که دریافت این رخداد را درخواست و نشانی معتبر ارائه کرده‌اند؛ در نبود درخواست، هیچ ارسال خودکاری برای آن‌ها ثبت نمی‌شود. برای رسانه تیم دیگر، در صورت ثبت گیرنده، `s5a_media.client_service` و برای عکس گزارش آسیبِ ارسال‌شده به S7، گیرنده S7 است. تلاش دوباره همان ردیف رخداد و همان شناسه را می‌فرستد.

| ستون | نوع | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | کلید اصلی | شناسه ارسال |
| `event_id` | `BIGINT` | غیرخالی؛ کلید خارجی به `s5a_outbox_event` | رخداد |
| `consumer_code` | `VARCHAR(4)` | غیرخالی؛ همراه با `event_id` یکتا | کد تیم گیرنده |
| `attempts` | `SMALLINT` | غیرخالی؛ صفر یا بیشتر | تعداد تلاش‌ها |
| `next_attempt_at` | `TIMESTAMPTZ` | اختیاری | زمان تلاش بعدی |
| `delivered_at` | `TIMESTAMPTZ` | اختیاری | زمان تحویل موفق |

**داده نمونه:**

| `id` | `event_id` | `consumer_code` | `attempts` | `next_attempt_at` | `delivered_at` |
| --- | --- | --- | --- | --- | --- |
| `1` | `2` | `S7` | `1` | NULL | `2027-01-03T11:20:02+03:30` |

### ۳.۶ قیدهای تکمیلی و قاعده‌های به‌روزرسانی

#### قیدهای چندستونی

</div>

```sql
-- s5a_moderation_case: exactly one subject, at most one open case per subject
ALTER TABLE s5a_moderation_case ADD CONSTRAINT s5a_moderation_case_one_subject
    CHECK (num_nonnulls(review_id, media_id, damage_report_id) = 1);
CREATE UNIQUE INDEX s5a_moderation_case_open_review
    ON s5a_moderation_case (review_id) WHERE closed_at IS NULL;
CREATE UNIQUE INDEX s5a_moderation_case_open_media
    ON s5a_moderation_case (media_id) WHERE closed_at IS NULL;
CREATE UNIQUE INDEX s5a_moderation_case_open_damage_report
    ON s5a_moderation_case (damage_report_id) WHERE closed_at IS NULL;

-- s5a_review: one non-deleted review per user and target (FR-01.5)
CREATE UNIQUE INDEX s5a_review_one_active
    ON s5a_review (target_id, author_id) WHERE status <> 'deleted';

-- s5a_review: content may be empty only after a purge
ALTER TABLE s5a_review ADD CONSTRAINT s5a_review_content
    CHECK (status IN ('hidden', 'deleted') OR (rating IS NOT NULL AND body IS NOT NULL));

-- s5a_moderation_decision: hiding and rejecting need a reason (FR-07.5)
ALTER TABLE s5a_moderation_decision ADD CONSTRAINT s5a_moderation_decision_reason
    CHECK (decision NOT IN ('hide', 'reject') OR reason IS NOT NULL);

-- s5a_panorama_view: each range goes from low to high; an empty angle is accepted
ALTER TABLE s5a_panorama_view ADD CONSTRAINT s5a_panorama_view_ranges
    CHECK (yaw_min <= yaw_max AND pitch_min <= pitch_max);
```

<div dir="rtl">

#### تغییر امتیاز هدف

هر تغییر زیر، `s5a_target_rating` را در همان تراکنش تغییر نظر به‌روز می‌کند. `r` امتیاز نظر است.

| تغییر نظر | `rating_sum` | `review_count` |
| --- | --- | --- |
| ثبت و انتشار مستقیم | افزودن `r` | یکی بیشتر |
| ثبت و ورود به `pending_review` | بدون تغییر | بدون تغییر |
| از `pending_review` به `published` | افزودن `r` | یکی بیشتر |
| از `pending_review` به `hidden` | بدون تغییر | بدون تغییر |
| از `published` به `reported` یا برعکس | بدون تغییر | بدون تغییر |
| از `published` یا `reported` به `hidden` یا `deleted` | کم کردن `r` | یکی کمتر |
| ویرایش و ماندن در `published` | کم کردن `r` قدیم و افزودن `r` جدید | بدون تغییر |
| ویرایش و رفتن به `pending_review` | کم کردن `r` قدیم | یکی کمتر |
| از `hidden` به `pending_review` (اعتراض) | بدون تغییر | بدون تغییر |
| از `pending_review` یا `hidden` به `deleted` | بدون تغییر | بدون تغییر |

#### تطبیق مجوز و نویسنده

این بررسی در کد سرویس و پیش از تراکنش ذخیره انجام می‌شود (`FR-01.1`):

1. امضا، صادرکننده و زمان انقضای مجوز بررسی می‌شود.
2. شناسه کاربر داخل مجوز با کاربر واردشده، و نوع و شناسه هدف آن با هدف نظر مقایسه می‌شود. در صورت تفاوت، نظر رد می‌شود.
3. همان شناسه کاربر در `s5a_review.author_id` ذخیره می‌شود.

شناسه کاربر در `s5a_consumed_license` تکرار نمی‌شود، چون همیشه با `author_id` نظر مربوط برابر است.

## ۴. قرارداد و داده

این جدول با نسخه `0.1.0` قرارداد (`contracts/s5a/openapi.yaml`) هماهنگ است. عملیات مربوط به نظر، ویژگی مکان، فهرست گزارش‌های کاربر و صف داوری هنوز در قرارداد نیستند، چون سرویس دیگری آن‌ها را نخواسته است. در قرارداد، `target_id` شناسه هدف در سرویس مالک است (`s5a_target.external_id`) و نه شناسه داخلی S5A.

| عملیات | فیلد پاسخ | منبع در پایگاه داده |
| --- | --- | --- |
| `listRatings` | `target_type`، `target_id` | `s5a_target.target_type`، `s5a_target.external_id` |
| `listRatings` | `average` | محاسبه از `s5a_target_rating.rating_sum` و `review_count` با میانگین بیزی؛ بدون نظر `null` |
| `listRatings` | `verified` | وجود ردیف هدف در `s5a_target` |
| `listRatings` | `review_count` | `s5a_target_rating.review_count`؛ بدون ردیف، صفر |
| `createReview`، `listReviews` | `id`، `author_id`، `rating`، `body`، `status`، `created_at` | ستون‌های هم‌نام در `s5a_review` |
| `createReview`، `listReviews` | `target_type`، `target_id` | `s5a_target.target_type`، `s5a_target.external_id` از راه `s5a_review.target_id` |
| `createReview`، `listReviews` | `media_ids` | `s5a_review_media.media_id`؛ در `listReviews` فقط رسانه‌های `ready` |
| `listReviews` | `media[].variants[].url` | نشانی ساخته‌شده از `s5a_media_variant.storage_key` |
| `createMedia` | `id`، `status` | ستون‌های هم‌نام در `s5a_media` |
| `createMedia` | `upload_url` | نشانی امضاشده موقت، ساخته‌شده از `s5a_media.storage_key` |
| `completeMediaUpload`، `getMedia` | `id`، `owner_id`، `client_service`، `media_type`، `status`، `status_version`، `failure_reason`، `created_at` | ستون‌های هم‌نام در `s5a_media`؛ `owner_id`، `client_service` و `failure_reason` فقط برای بارگذارنده و سرویس صاحب رسانه |
| `completeMediaUpload`، `getMedia` | `variants[].kind`، `variants[].url` | `s5a_media_variant.kind` و نشانی ساخته‌شده از `s5a_media_variant.storage_key` |
| `completeMediaUpload`، `getMedia` | `variants[]` با `kind` برابر `original` | نشانی ساخته‌شده از `s5a_media.storage_key`؛ فقط برای بارگذارنده و سرویس صاحب رسانه |
| `completeMediaUpload`، `getMedia` | `panorama` و زاویه‌های آن | ستون‌های هم‌نام در `s5a_panorama_view`؛ برای رسانه دیگر `null` |
| `getOrganizerRating` | `organizer_id` | `s5a_target.organizer_id` |
| `getOrganizerRating` | `average`، `review_count` | محاسبه از `s5a_target_rating` همه برنامه‌های همان `organizer_id` |
| `listPlaceAttributes` | `place_id`، `code`، `title` | `s5a_target.external_id`، `s5a_place_attribute.code`، `s5a_place_attribute.title` |
| `listPlaceAttributes` | `value`، `answer_count` | محاسبه از `s5a_attribute_answer.answer` |
| `listMyDamageReports` | `id`، `heritage_site_id`، `status`، `created_at` | ستون‌های هم‌نام در `s5a_damage_report` |
| `listMyDamageReports` | `reject_reason` | `s5a_damage_report.s7_reject_reason` یا `s5a_moderation_decision.reason` از راه پرونده گزارش |
| `answerDamageReport` | `status`، `reject_reason` | `s5a_damage_report.status`، `s5a_damage_report.s7_reject_reason` |
| `listModerationCases` | `id`، `trigger_type`، `queued_at` | ستون‌های هم‌نام در `s5a_moderation_case` |
| `listModerationCases` | `content_type`، `content_id` | ستون غیرخالی از `review_id`، `media_id` و `damage_report_id` در `s5a_moderation_case` |
| `listModerationCases` | `flags[].rule_code`، `flags[].measured_value` | ستون‌های هم‌نام در `s5a_fraud_flag` |
| `listModerationCases` | `reports[].reason` | `s5a_review_report.reason` |
| همه webhookها | `event_id`، `occurred_at` | `s5a_outbox_event.id`، `s5a_outbox_event.created_at` |
| `contentRemoved` (webhook) | `content_type`، `content_id`، `target_type`، `target_id`، `status`، `status_version`، `reason` | `s5a_outbox_event.payload`، از `s5a_review` یا `s5a_media` و `s5a_target`؛ `target_type` و `target_id` فقط برای نظر پر می‌شوند |
| `mediaProcessed` (webhook) | `media_id`، `client_service`، `status`، `status_version` | `s5a_outbox_event.payload`، از `s5a_media` |
| `damageReported` (webhook) | `report_id`، `heritage_site_id`، `description`، `media_ids` | `s5a_outbox_event.payload`، از `s5a_damage_report` و `s5a_damage_report_media` |

میانگین بیزی برابر `(C × m + rating_sum) ÷ (C + review_count)` است. مقدار `C` برابر ۵ و `m` میانگین امتیاز همه نظرهای عمومی همان نوع هدف است (`DE-01`).

برای اعتبار برگزارکننده (`FR-11.1`) همین فرمول به کار می‌رود:

- `rating_sum` و `review_count` جمع مقدارهای همه برنامه‌های آن برگزارکننده‌اند؛ یعنی همه نظرها روی هم حساب می‌شوند و نه میانگینِ میانگین برنامه‌ها.
- `m` میانگین امتیاز همه نظرهای عمومی نوع `program` در کل سامانه است.
- برنامه بدون `organizer_id` در اعتبار هیچ برگزارکننده‌ای نمی‌آید، اما در `m` حساب می‌شود.
- اگر نظری نباشد، `average` برابر `null` و `review_count` صفر است.

</div>
