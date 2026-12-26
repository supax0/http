<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# ويب

**عملاء وخوادم HTTP/1.1 وHTTP/2، وWebSocket**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

أجزاء خدمة الويب، من محلل البروتوكول إلى الموجه. ودالة الخدمة نفسها تجيب HTTP/1.1 وHTTP/2، على اتصال عادي أو عبر TLS 1.3.

## الميزات

- خوادم: خادم متتابع بسيط، وخادم بالأحداث لاتصالات كثيرة
- عميل يدعم TLS
- توجيه بمعاملات، ومنه جداول تبنى وقت الترجمة
- JSON والنماذج والأجسام متعددة الأجزاء والكعكات ومعاملات الاستعلام
- WebSocket للخوادم والعملاء (RFC 6455)
- حماية مفعلة ابتداء: حدود للترويسات والأجسام وعدد الاتصالات، ومهل للعملاء البطيئين
- إيقاف متدرج عند الطلب أو عند إشارة الإيقاف

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add http
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `ويب.خادم` | `http.server` | تشغيل الخادم وإعداداته |
| `ويب.عميل` | `http.client` | إرسال الطلبات |
| `ويب.موجه` | `http.router` | مطابقة الطلبات بمعالجاتها |
| `ويب.جدول_المسارات` | `http.route_table` | جداول مسارات تبنى وقت الترجمة |
| `ويب.نموذج` | `http.model` | الطلبات والاستجابات والخدمات |
| `ويب.جسم` | `http.body` | أجسام الطلبات والاستجابات الجاهزة |
| `ويب.ترويسات` | `http.headers` | قراءة الترويسات وتغييرها |
| `ويب.استعلام` | `http.query` | معاملات الاستعلام |
| `ويب.كعكات` | `http.cookies` | الكعكات |
| `ويب.متعدد_الأجزاء` | `http.multipart` | بيانات النماذج متعددة الأجزاء |
| `ويب.نوع_الوسائط` | `http.media_type` | ترويسة نوع المحتوى |
| `ويب.لغة_الطلب` | `http.locale` | لغات القارئ من الطلب |
| `ويب.حدود` | `http.limits` | حدود الأحجام والأخطاء |
| `ويب.مهلة` | `http.deadline` | مهل الطلبات وإلغاؤها |
| `ويب.إيقاف` | `http.shutdown` | الإيقاف المتدرج |
| `ويب.مقبس_ويب` | `http.websocket` | اتصالات WebSocket |
| `ويب.إطار_مقبس_ويب` | `http.websocket_frame` | صيغة إطارات WebSocket |
| `ويب.ناقل` | `http.transport` | الاتصال العادي واتصال TLS نوعا واحدا |
| `ويب.تسليم` | `http.handover` | تسليم الاتصال إلى البرنامج |
| `ويب.ويب1.اتصال` | `http.http1.connection` | اتصالات HTTP/1.1 وحالتها |
| `ويب.ويب1.محلل_الطلب` | `http.http1.request_parser` | تحليل الطلبات |
| `ويب.ويب1.كاتب_الطلب` | `http.http1.request_writer` | كتابة الطلبات |
| `ويب.ويب1.محلل_الاستجابة` | `http.http1.response_parser` | تحليل الاستجابات |
| `ويب.ويب1.كاتب_الاستجابة` | `http.http1.response_writer` | كتابة الاستجابات |
| `ويب.ويب1.عروض` | `http.http1.views` | قراءة الطلب دون نسخه |
| `ويب.ويب1.مجزأ` | `http.http1.chunked` | الأجسام المرسلة أجزاء |
| `ويب.ويب1.مشترك` | `http.http1.common` | تعريفات تشترك فيها الوحدات السابقة |
| `ويب.ويب2.عميل` | `http.http2.client` | عميل HTTP/2 |
| `ويب.ويب2.خادم` | `http.http2.server` | خادم HTTP/2 |
| `ويب.ويب2.اتصال` | `http.http2.connection` | اتصالات HTTP/2 وتياراتها (RFC 9113) |
| `ويب.ويب2.إطار` | `http.http2.frame` | صيغة إطارات HTTP/2 |
| `ويب.ويب2.إتش_باك` | `http.http2.hpack` | ضغط الترويسات (RFC 7541) |
| `ويب.ويب2.مشترك` | `http.http2.common` | تعريفات تشترك فيها الوحدات السابقة |

## ملاحظات

- لا يتبع العميل إعادة التوجيه.
- تحفظ أجسام الطلبات والاستجابات في الذاكرة، والحد الافتراضي لجسم الطلب 8 مبيبايت.
- HTTP/3 غير مدعوم.

## الاعتماديات

تثبت تلقائيا: [async](https://github.com/supax0/async)، [cancellation](https://github.com/supax0/cancellation)، [crypto](https://github.com/supax0/crypto)، [data_encoding](https://github.com/supax0/data_encoding)، [datetime](https://github.com/supax0/datetime)، [json](https://github.com/supax0/json)، [poll](https://github.com/supax0/poll)، [signal](https://github.com/supax0/signal)، [tls](https://github.com/supax0/tls)، [uri](https://github.com/supax0/uri)

## الترخيص

[MIT](LICENSE)

</div>
