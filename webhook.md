::: {align="center"}
# RUBKA

### WEBHOOK & INLINE INTERACTIONS

**راهنمای راه‌اندازی وب‌هوک و ساخت دکمه‌های تعاملی**

`Python` · `HTTP Webhook` · `InlineBuilder` · `Callbacks`
:::
```php
<?php

header("Content-Type: application/json; charset=utf-8");

$file_path = __DIR__ . "/message.json";
$max_entries = 20;

if ($_SERVER["REQUEST_METHOD"] !== "POST") {
    http_response_code(405);

    echo json_encode([
        "status" => "error",
        "message" => "Only POST requests are allowed"
    ], JSON_UNESCAPED_UNICODE);

    exit;
}

$input = file_get_contents("php://input");

if ($input === false || $input === "") {
    http_response_code(400);

    echo json_encode([
        "status" => "error",
        "message" => "No data received"
    ], JSON_UNESCAPED_UNICODE);

    exit;
}

$data = json_decode($input, true);

if (json_last_error() !== JSON_ERROR_NONE) {
    http_response_code(400);

    echo json_encode([
        "status" => "error",
        "message" => "Invalid JSON"
    ], JSON_UNESCAPED_UNICODE);

    exit;
}

$entry = [
    "received_at" => date("Y-m-d H:i:s"),
    "data" => $data
];

$fp = fopen($file_path, "c+");

if ($fp === false) {
    http_response_code(500);

    echo json_encode([
        "status" => "error",
        "message" => "Cannot open log file"
    ], JSON_UNESCAPED_UNICODE);

    exit;
}

if (!flock($fp, LOCK_EX)) {
    fclose($fp);

    http_response_code(503);

    echo json_encode([
        "status" => "error",
        "message" => "Cannot lock log file"
    ], JSON_UNESCAPED_UNICODE);

    exit;
}

$contents = stream_get_contents($fp);
$entries = [];

if ($contents !== false && $contents !== "") {
    $decoded = json_decode($contents, true);

    if (is_array($decoded)) {
        $entries = $decoded;
    }
}

$entries[] = $entry;

if (count($entries) > $max_entries) {
    $entries = array_slice($entries, -$max_entries);
}

$output = json_encode(
    $entries,
    JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE
);

$written = false;

if ($output !== false) {
    rewind($fp);
    $written = ftruncate($fp, 0) && fwrite($fp, $output) !== false;
    fflush($fp);
}

flock($fp, LOCK_UN);
fclose($fp);

if (!$written) {
    http_response_code(500);

    echo json_encode([
        "status" => "error",
        "message" => "Failed to write log"
    ], JSON_UNESCAPED_UNICODE);

    exit;
}

echo json_encode([
    "status" => "ok",
    "received_at" => $entry["received_at"]
], JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE);

?>
```

------------------------------------------------------------------------

## فهرست مطالب

-   [۱. آشنایی با Webhook](#۱-آشنایی-با-webhook)
-   [۲. راه‌اندازی Webhook در Rubka](#۲-راهاندازی-webhook-در-rubka)
-   [۳. ساخت صفحه‌کلید با
    InlineBuilder](#۳-ساخت-صفحهکلید-با-inlinebuilder)
-   [۴. مدیریت کلیک‌ها با Callback](#۴-مدیریت-کلیکها-با-callback)
-   [۵. نمونه کامل و قابل اجرا](#۵-نمونه-کامل-و-قابل-اجرا)
-   [۶. ساختار و چیدمان دکمه‌ها](#۶-ساختار-و-چیدمان-دکمهها)
-   [۷. تفاوت Webhook و Callback](#۷-تفاوت-webhook-و-callback)
-   [۸. عیب‌یابی و نکات امنیتی](#۸-عیبیابی-و-نکات-امنیتی)
-   [۹. Logger اختیاری PHP](#۹-logger-اختیاری-php)

------------------------------------------------------------------------

# ۱. آشنایی با Webhook

Webhook روشی برای دریافت رویدادها از طریق درخواست‌های HTTP است. در این
روش، به‌جای اینکه برنامه در بازه‌های زمانی مشخص برای دریافت پیام جدید
درخواست ارسال کند، سرویس رویداد را به آدرس Webhook معرفی‌شده ارسال می‌کند.

در روش Polling، برنامه مرتباً وضعیت پیام‌های جدید را بررسی می‌کند؛ اما در
روش Webhook، رویداد از سمت سرویس به آدرس مشخص‌شده فرستاده می‌شود.

### نمای کلی جریان دریافت رویداد

``` text
┌──────────────────┐
│   Rubika Server  │
└────────┬─────────┘
         │
         │ HTTP Request
         ▼
┌──────────────────┐
│   Webhook URL    │
│ webhook.rubka.ir │
└────────┬─────────┘
         │
         │ Event Delivery
         ▼
┌──────────────────┐
│   Rubka Robot    │
│                  │
│ Message Handler  │
│ Callback Handler │
└──────────────────┘
```

در این معماری، Webhook مسیر تحویل رویداد است و Handlerهای برنامه مشخص
می‌کنند بعد از دریافت رویداد چه عملی انجام شود.

# ۲. راه‌اندازی Webhook در Rubka

Rubka امکان تعیین آدرس Webhook را هنگام ساخت نمونه `Robot` فراهم می‌کند.

``` python
from rubka import Robot, InlineBuilder, Message

bot = Robot(
    token="YOUR_BOT_TOKEN",
    web_hook="https://webhook.rubka.ir"
)

bot.run()
```

### پارامترها

  پارامتر       توضیح
  ------------- ----------------------------------------------------
  `token`       توکن ربات که برای احراز هویت استفاده می‌شود.
  `web_hook`    آدرس Webhook که رویدادها از طریق آن دریافت می‌شوند.
  `bot.run()`   اجرای ربات و شروع فعالیت آن.

در این مثال از آدرس زیر استفاده شده است:

``` text
https://webhook.rubka.ir
```

این آدرس، نمونه آدرس Webhook در کد ارائه‌شده است. هنگام استفاده، آدرس
معتبر و مورد پشتیبانی نسخه کتابخانه و سرویس خود را قرار دهید.

> **توجه:** در این روش، لازم نیست برای استفاده از Webhook حتماً یک فایل
> PHP روی هاست شخصی بسازید. نمونه `Robot` مستقیماً با آدرس Webhook
> پیکربندی می‌شود. فایل PHP که در بخش Logger معرفی شده، یک ابزار اختیاری
> برای ثبت و مشاهده درخواست‌هاست و بخشی اجباری از راه‌اندازی این نمونه
> نیست.

## ۲.۱. دریافت پیام با Handler

برای پاسخ به پیام‌های کاربران می‌توان از `on_message` استفاده کرد.

``` python
@bot.on_message(commands=["start"])
async def start_handler(bot: Robot, message: Message):
    await message.reply("Welcome!")
```

در این مثال:

-   `on_message` یک Handler برای پیام‌های دریافتی ثبت می‌کند.
-   `commands=["start"]` اجرای تابع را به دستور `start` محدود می‌کند.
-   `message` شیء پیام دریافتی است.
-   `message.reply()` برای پاسخ دادن به پیام استفاده می‌شود.
-   چون تابع Async است، فراخوانی متد پاسخ با `await` انجام می‌شود.

# ۳. ساخت صفحه‌کلید با InlineBuilder

`InlineBuilder` ابزاری برای ساخت صفحه‌کلیدهای Inline است. با آن می‌توانید
دکمه‌ها را تعریف کنید، در ردیف‌های مختلف قرار دهید و خروجی نهایی را برای
ارسال به کاربر آماده کنید.

## ۳.۱. ساخت یک دکمه

``` python
from rubka import InlineBuilder

keyboard = (
    InlineBuilder()
    .row(
        InlineBuilder().button_simple(
            "one",
            "دکمه اول"
        )
    )
    .build()
)
```

در متد `button_simple` دو مقدار مشخص شده است:

  مقدار          کاربرد
  -------------- -----------------
  `"one"`        شناسه دکمه
  `"دکمه اول"`   متن نمایشی دکمه

شناسه دکمه برای تشخیص Callback مربوط به آن استفاده می‌شود. بنابراین بهتر
است شناسه‌ها واضح و یکتا باشند.

## ۳.۲. قرار دادن چند دکمه در یک ردیف

برای قرار دادن چند دکمه کنار یکدیگر، آن‌ها را به‌عنوان آرگومان‌های متد
`row()` ارسال کنید:

``` python
inline_keypad = (
    InlineBuilder()
    .row(
        InlineBuilder().button_simple("one", "دکمه اول"),
        InlineBuilder().button_simple("two", "دکمه دوم")
    )
    .build()
)
```

در این نمونه دو دکمه در یک ردیف قرار می‌گیرند.

## ۳.۳. ساخت چند ردیف

با فراخوانی چندباره `row()` می‌توانید ردیف‌های بیشتری بسازید:

``` python
inline_keypad = (
    InlineBuilder()
    .row(
        InlineBuilder().button_simple("one", "دکمه اول"),
        InlineBuilder().button_simple("two", "دکمه دوم")
    )
    .row(
        InlineBuilder().button_simple("three", "دکمه سوم")
    )
    .build()
)
```

چیدمان مفهومی این صفحه‌کلید:

``` text
┌──────────────────┬──────────────────┐
│    دکمه اول      │    دکمه دوم      │
└──────────────────┴──────────────────┘
┌─────────────────────────────────────┐
│             دکمه سوم                │
└─────────────────────────────────────┘
```

متد `build()` در انتها ساختار صفحه‌کلید را آماده می‌کند تا در متد ارسال
پیام استفاده شود.

# ۴. مدیریت کلیک‌ها با Callback

ساخت دکمه به‌تنهایی برای اجرای منطق برنامه کافی نیست. باید مشخص کنید وقتی
کاربر روی هر دکمه کلیک کرد، چه عملی انجام شود.

برای این کار می‌توان از دکوراتور `on_callback` استفاده کرد.

## ۴.۱. ثبت Callback برای یک دکمه

``` python
@bot.on_callback("one")
async def callback_handler(bot: Robot, message: Message):
    await message.answer("دکمه اول انتخاب شد.")
```

در این مثال:

-   `on_callback("one")` تابع را برای Callback با شناسه `one` ثبت می‌کند.
-   `message` اطلاعات رویداد دریافتی را در اختیار تابع قرار می‌دهد.
-   `message.answer()` پاسخ مربوط به رویداد را ارسال می‌کند.

شناسه‌ای که به `on_callback` می‌دهید باید با شناسه‌ای که هنگام ساخت دکمه
تعیین کرده‌اید یکسان باشد.

برای مثال، اگر دکمه این‌گونه ساخته شده باشد:

``` python
InlineBuilder().button_simple("one", "دکمه اول")
```

Callback متناظر آن باید با شناسه `"one"` ثبت شود:

``` python
@bot.on_callback("one")
async def callback_handler(bot: Robot, message: Message):
    await message.answer("دکمه اول انتخاب شد.")
```

## ۴.۲. Callbackهای جداگانه

برای هر دکمه می‌توانید Handler مستقل تعریف کنید:

``` python
@bot.on_callback("one")
async def callback_one(bot: Robot, message: Message):
    await message.answer("دکمه اول")


@bot.on_callback("two")
async def callback_two(bot: Robot, message: Message):
    await message.answer("دکمه دوم")


@bot.on_callback("three")
async def callback_three(bot: Robot, message: Message):
    await message.answer("دکمه سوم")
```

با این روش، کد هر دکمه از بقیه جدا می‌ماند و توسعه و نگهداری برنامه
ساده‌تر می‌شود.

> نام توابع در پایتون باید یکتا باشد. در صورت تعریف چند تابع با نام
> یکسان، تعریف‌های بعدی نام قبلی را در فضای نام پایتون جایگزین می‌کنند. به
> همین دلیل در این مثال از نام‌های `callback_one`، `callback_two` و
> `callback_three` استفاده شده است.

# ۵. نمونه کامل و قابل اجرا

در این نمونه، سه دکمه ساخته می‌شود. دو دکمه در ردیف اول و دکمه سوم در
ردیف دوم قرار می‌گیرد. با ارسال دستور `/start` صفحه‌کلید برای کاربر نمایش
داده می‌شود و هر دکمه Callback مستقل خود را دارد.

``` python
from rubka import Robot, InlineBuilder, Message


# ساخت صفحه‌کلید
inline_keypad = (
    InlineBuilder()
    .row(
        InlineBuilder().button_simple(
            "one",
            "دکمه اول"
        ),
        InlineBuilder().button_simple(
            "two",
            "دکمه دوم"
        )
    )
    .row(
        InlineBuilder().button_simple(
            "three",
            "دکمه سوم"
        )
    )
    .build()
)


# ساخت ربات و فعال‌سازی Webhook
bot = Robot(
    token="YOUR_BOT_TOKEN",
    web_hook="https://webhook.rubka.ir"
)


# Handler دستور start
@bot.on_message(commands=["start"])
async def start_handler(bot: Robot, message: Message):

    await message.reply(
        text=(
            "Welcome!\n"
            "یکی از گزینه‌های زیر را انتخاب کنید:"
        ),
        inline_keypad=inline_keypad
    )


# Callback دکمه اول
@bot.on_callback("one")
async def callback_one(bot: Robot, message: Message):

    await message.answer("دکمه اول انتخاب شد.")


# Callback دکمه دوم
@bot.on_callback("two")
async def callback_two(bot: Robot, message: Message):

    await message.answer("دکمه دوم انتخاب شد.")


# Callback دکمه سوم
@bot.on_callback("three")
async def callback_three(bot: Robot, message: Message):

    await message.answer("دکمه سوم انتخاب شد.")


# اجرای ربات
bot.run()
```

## ۵.۱. مراحل اجرای نمونه

۱. مقدار `YOUR_BOT_TOKEN` را با توکن ربات خود جایگزین کنید.

۲. آدرس Webhook معتبر را در پارامتر `web_hook` قرار دهید.

۳. برنامه را اجرا کنید.

۴. در گفت‌وگوی ربات دستور `/start` را ارسال کنید.

۵. صفحه‌کلید شامل سه دکمه نمایش داده می‌شود.

۶. با انتخاب هر دکمه، Callback متناظر اجرا شده و پاسخ مربوط به آن ارسال
می‌شود.

## ۵.۲. خروجی مورد انتظار

پس از ارسال دستور `/start`، چیدمان دکمه‌ها به این صورت خواهد بود:

``` text
┌──────────────────┬──────────────────┐
│    دکمه اول      │    دکمه دوم      │
└──────────────────┴──────────────────┘
┌─────────────────────────────────────┐
│             دکمه سوم                │
└─────────────────────────────────────┘
```

اگر کاربر دکمه دوم را انتخاب کند، Handler مربوط به شناسه `two` اجرا
می‌شود و پاسخ زیر ارسال خواهد شد:

``` text
دکمه دوم انتخاب شد.
```

# ۶. ساختار و چیدمان دکمه‌ها

متد `row()` برای تعیین چیدمان دکمه‌ها استفاده می‌شود.

### دو دکمه در یک ردیف

``` python
keyboard = (
    InlineBuilder()
    .row(
        InlineBuilder().button_simple("a", "گزینه A"),
        InlineBuilder().button_simple("b", "گزینه B")
    )
    .build()
)
```

### سه ردیف با یک دکمه در هر ردیف

``` python
keyboard = (
    InlineBuilder()
    .row(
        InlineBuilder().button_simple("a", "گزینه A")
    )
    .row(
        InlineBuilder().button_simple("b", "گزینه B")
    )
    .row(
        InlineBuilder().button_simple("c", "گزینه C")
    )
    .build()
)
```

### ترکیب ردیف‌های چنددکمه‌ای

``` python
keyboard = (
    InlineBuilder()
    .row(
        InlineBuilder().button_simple("a", "گزینه A"),
        InlineBuilder().button_simple("b", "گزینه B")
    )
    .row(
        InlineBuilder().button_simple("c", "گزینه C"),
        InlineBuilder().button_simple("d", "گزینه D")
    )
    .row(
        InlineBuilder().button_simple("e", "گزینه E")
    )
    .build()
)
```

تعداد دکمه‌های هر ردیف را متناسب با نیاز رابط کاربری انتخاب کنید. نحوه
نمایش نهایی ممکن است به کلاینت روبیکا نیز وابسته باشد.

# ۷. تفاوت Webhook و Callback

این دو مفهوم مکمل یکدیگر هستند، اما وظیفه یکسانی ندارند.

  بخش               وظیفه
  ----------------- ---------------------------------------
  Webhook           مسیر تحویل رویداد از سرویس به برنامه
  `on_message`      دریافت و پردازش پیام‌های معمولی
  `on_callback`     پردازش Callback مربوط به دکمه‌ها
  `Message`         دسترسی به اطلاعات پیام و متدهای مرتبط
  `InlineBuilder`   ساخت صفحه‌کلید و دکمه‌ها

برای درک بهتر، روند کلی به این شکل است:

``` text
User
 |
 | ارسال پیام یا انتخاب دکمه
 v
Rubika
 |
 | تحویل رویداد از مسیر Webhook
 v
Rubka Robot
 |
 +----------------------+
 |                      |
 v                      v
on_message          on_callback
 |                      |
 v                      v
Message Handler     Callback Handler
 |                      |
 v                      v
reply()              answer()
```

Webhook مسئول انتقال رویداد است؛ Handler مسئول اجرای منطق برنامه پس از
دریافت رویداد است.

# ۸. عیب‌یابی و نکات امنیتی

## ۸.۱. Callback اجرا نمی‌شود

موارد زیر را بررسی کنید:

-   شناسه دکمه در `button_simple` با شناسه `on_callback` دقیقاً یکسان
    باشد.
-   ربات با توکن معتبر اجرا شده باشد.
-   آدرس Webhook صحیح و قابل دسترسی باشد.
-   برنامه هنگام دریافت رویداد فعال باشد.
-   نسخه نصب‌شده Rubka از متدها و الگوی استفاده‌شده پشتیبانی کند.

## ۸.۲. پاسخ ارسال نمی‌شود

در نمونه Async، فراخوانی متدهای ناهمگام باید با `await` انجام شود:

``` python
await message.reply("متن پیام")
await message.answer("پاسخ Callback")
```

اگر `await` در جای لازم استفاده نشود، ممکن است عملیات مورد انتظار اجرا
نشود.

## ۸.۳. شناسه‌های تکراری

برای هر دکمه شناسه مستقل انتخاب کنید.

نمونه مناسب:

``` python
"main_profile"
"main_settings"
"support_ticket"
"payment_confirm"
```

شناسه‌های واضح، خوانایی و نگهداری کد را بهتر می‌کنند.

## ۸.۴. حفاظت از توکن

توکن ربات یک اطلاعات محرمانه است.

-   توکن را در مخزن عمومی GitHub قرار ندهید.
-   آن را در فایل‌های نمونه با مقدار ساختگی جایگزین کنید.
-   در پروژه‌های واقعی از متغیر محیطی یا فایل تنظیمات خارج از مخزن
    استفاده کنید.
-   اگر توکن در یک مخزن عمومی یا پیام عمومی منتشر شد، آن را افشاشده در
    نظر بگیرید و از مسیر رسمی سرویس آن را تعویض کنید.

## ۸.۵. استفاده از HTTPS

برای آدرس Webhook از HTTPS معتبر استفاده کنید. همچنین مطمئن شوید آدرس
معرفی‌شده از سمت سرویس قابل دسترسی است.

------------------------------------------------------------------------

# ۹. Logger اختیاری PHP

اگر می‌خواهید درخواست‌های HTTP دریافتی را برای بررسی و اشکال‌زدایی ذخیره
کنید، می‌توانید از یک فایل PHP به‌عنوان Logger استفاده کنید.

این روش با Webhook اصلی Rubka یکسان نیست و برای همه پروژه‌ها ضروری نیست.

## ۹.۱. ساخت فایل

فایلی با نام زیر بسازید:

``` text
webhook_logger.php
```

کد زیر یک نمونه ساده برای دریافت JSON و ذخیره آخرین ۲۰ درخواست در فایل
گزارش است:

``` php
<?php

header("Content-Type: application/json; charset=utf-8");

$file_path = __DIR__ . "/message.json";
$max_entries = 20;

if ($_SERVER["REQUEST_METHOD"] !== "POST") {
    http_response_code(405);

    echo json_encode([
        "status" => "error",
        "message" => "Only POST requests are allowed"
    ], JSON_UNESCAPED_UNICODE);

    exit;
}

$input = file_get_contents("php://input");

if ($input === false || $input === "") {
    http_response_code(400);

    echo json_encode([
        "status" => "error",
        "message" => "No data received"
    ], JSON_UNESCAPED_UNICODE);

    exit;
}

$data = json_decode($input, true);

if (json_last_error() !== JSON_ERROR_NONE) {
    http_response_code(400);

    echo json_encode([
        "status" => "error",
        "message" => "Invalid JSON"
    ], JSON_UNESCAPED_UNICODE);

    exit;
}

$entry = [
    "received_at" => date("Y-m-d H:i:s"),
    "data" => $data
];

$fp = fopen($file_path, "c+");

if ($fp === false) {
    http_response_code(500);

    echo json_encode([
        "status" => "error",
        "message" => "Cannot open log file"
    ], JSON_UNESCAPED_UNICODE);

    exit;
}

if (!flock($fp, LOCK_EX)) {
    fclose($fp);

    http_response_code(503);

    echo json_encode([
        "status" => "error",
        "message" => "Cannot lock log file"
    ], JSON_UNESCAPED_UNICODE);

    exit;
}

$contents = stream_get_contents($fp);
$entries = [];

if ($contents !== false && $contents !== "") {
    $decoded = json_decode($contents, true);

    if (is_array($decoded)) {
        $entries = $decoded;
    }
}

$entries[] = $entry;

if (count($entries) > $max_entries) {
    $entries = array_slice($entries, -$max_entries);
}

$output = json_encode(
    $entries,
    JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE
);

$written = false;

if ($output !== false) {
    rewind($fp);
    $written = ftruncate($fp, 0) && fwrite($fp, $output) !== false;
    fflush($fp);
}

flock($fp, LOCK_UN);
fclose($fp);

if (!$written) {
    http_response_code(500);

    echo json_encode([
        "status" => "error",
        "message" => "Failed to write log"
    ], JSON_UNESCAPED_UNICODE);

    exit;
}

echo json_encode([
    "status" => "ok",
    "received_at" => $entry["received_at"]
], JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE);

?>
```

## ۹.۲. ساختار فایل‌ها

پس از اجرای Logger، ساختار پوشه می‌تواند به این شکل باشد:

``` text
public_html/
│
├── webhook_logger.php
│
└── message.json
```

**نکته امنیتی:** فایل `message.json` را بدون محدودیت در دسترس عموم قرار
ندهید. گزارش‌ها ممکن است شامل اطلاعات کاربران یا داده‌های محرمانه باشند.
در محیط عملیاتی، فایل گزارش را خارج از مسیر عمومی وب نگهداری کنید یا
دسترسی آن را محدود کنید.

------------------------------------------------------------------------

::: {align="center"}
## RUBKA LIBRARY

**Python Library for Rubika Bot Development**

[GitHub Repository](https://github.com/Mahdy-Ahmadi/Rubka) ·
[Documentation](https://rubka.ir)

**Developer: Mahdi Ahmadi**
:::
