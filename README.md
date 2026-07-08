# تقريري الشامل — مشروع NexOrder
### من المهندس فريد محمد، مؤسس المشروع
### التاريخ: 8 يوليو 2026

---

## 1. الملخص التنفيذي (Executive Summary)

### ما هو NexOrder؟
NexOrder هو منصة **SaaS متعددة المستأجرين (Multi-Tenant)** مخصصة لقطاع المطاعم والمقاهي في السعودية، تُحوّل عملية استقبال الطلبات من موظف بشري إلى **وكيل ذكاء اصطناعي (AI Agent) يتحدث العربية** يستقبل الطلبات عبر **واتساب**، **تيليجرام**، و**مكالمات صوتية**، ثم يدفعها آليًا إلى نظام الكاشير (POS)، ويُصدر رابط دفع، ويُنسّق مع مزوّد التوصيل، ويُبقي العميل على اطّلاع بحالة طلبه.

من الناحية التقنية، المشروع عبارة عن **Monorepo** يضم:
- **Backend**: NestJS + PostgreSQL (عبر Prisma) + Redis + BullMQ.
- **Frontend**: Next.js (App Router) بلوحة تحكم كاملة للمطاعم (عربي/إنجليزي).
- طبقة تكاملات خارجية غنية (Meta WhatsApp، Telegram، Twilio، ElevenLabs، Foodics، MyFatoorah، مزوّدي توصيل).

### ما المشكلة التجارية التي يحلّها؟
في السوق السعودي (وسوق الخليج عمومًا)، نسبة كبيرة من طلبات المطاعم الصغيرة والمتوسطة تتم عبر **مكالمة هاتفية أو رسالة واتساب مباشرة للفرع**، وليس عبر تطبيقات التوصيل الكبرى (التي تفرض عمولات مرتفعة 15-30%). هذا يعني:
- ساعات ذروة = مكالمات فائتة = طلبات ضائعة.
- موظف استقبال بشري = تكلفة راتب ثابتة + أخطاء بشرية في تدوين الطلب.
- لا يوجد "ذاكرة" لتفضيلات العميل المتكرر، ولا بيع إضافي (Upsell) منهجي.

NexOrder يستبدل ذلك بوكيل AI عربي أولاً (Arabic-first) لا ينام ولا يفوّت مكالمة، يتذكّر العميل المتكرر، ويقترح إضافات تلقائيًا.

### من هم العملاء المستهدفون؟
- **أصحاب/مدراء المطاعم والمقاهي الصغيرة والمتوسطة** في السعودية (خاصة تلك التي تعتمد على الطلب المباشر بدل تطبيقات التوصيل الوسيطة).
- ليس تطبيق طلب للمستهلك النهائي (لا يوجد تطبيق موبايل للعميل) — العميل النهائي يتفاعل عبر قنوات يستخدمها أصلاً (واتساب، تيليجرام، هاتف).

### الميزات الأساسية (كما يظهر من الكود، وليس فقط من التسويق)
| الميزة | حالتها الفعلية في الكود |
|---|---|
| استقبال طلبات عبر واتساب | ✅ بنية تحتية كاملة (Webhook + Queue + Processor) لكن **الذكاء الاصطناعي نفسه Stub/وهمي حاليًا** |
| استقبال طلبات عبر تيليجرام | ✅ نفس الوضع — بنية كاملة، AI ردّ ثابت |
| طلبات صوتية عبر مكالمة هاتفية | ✅ عبر Twilio + ElevenLabs (Adapter Pattern يدعم مزوّدين) |
| مزامنة قائمة الطعام من الكاشير | ✅ تكامل مع Foodics + Cashier adapter عام |
| إنشاء الطلب ودفعه لنظام الكاشير | ✅ Tool معرّف لكن غير مفعّل فعليًا لعدم وجود AI حقيقي بعد |
| رابط دفع إلكتروني | ✅ تكامل MyFatoorah + adapter عام للبوابات |
| توصيل (Tookan/Yango) | ✅ Adapter عام، دالة Dispatch جاهزة |
| ذاكرة العميل والتفضيلات | ✅ جداول مخصصة (CustomerProfile مبنية على hash للهاتف لحماية الخصوصية) |
| اقتراح بيع إضافي (Upsell) | ✅ خدمة ومنطق موجود، غير موصول بمسار المحادثة الحي بعد |
| لوحة تحكم متعددة اللغات (عربي RTL / إنجليزي) | ✅ next-intl، تصميم كامل |
| مصادقة JWT متعددة المستأجرين | ✅ مكتملة وتعمل |

### لماذا سيدفع أحدهم مقابل هذا؟
- **توفير تكلفة موظف استقبال** (راتب شهري) مقابل اشتراك SaaS أرخص.
- **عدم تفويت أي طلب** في أوقات الذروة (قيمة مباشرة في الإيرادات).
- **تجربة عملاء أفضل** (رد فوري بالعربية، ذاكرة تفضيلات) تزيد معدل التكرار (Retention).
- **زيادة متوسط قيمة الطلب** عبر البيع الإضافي الآلي.
- **البقاء خارج عمولات تطبيقات التوصيل الوسيطة** الكبيرة (Jahez/HungerStation) على الطلب المباشر.

**⚠️ ملاحظة جوهرية للـ Executive Summary**: كل هذه القيمة التجارية تعتمد بشكل كامل على "الدماغ" — أي محرك الذكاء الاصطناعي الذي يدير المحادثة ويستدعي الأدوات (Tool Calling). هذا الجزء **غير موجود فعليًا في الكود المرفوع** (راجع قسم "الميزات الناقصة"). المشروع حاليًا هو **هيكل عظمي احترافي جدًا** حول محرك AI لم يُبنَ بعد.

---

## 2. تدفّق العمل التجاري (Business Flow)

```mermaid
flowchart TD
    A[العميل] -->|رسالة واتساب / تيليجرام أو مكالمة هاتفية| B{القناة}
    B -->|واتساب| C1[Meta Cloud API Webhook]
    B -->|تيليجرام| C2[Telegram Bot Webhook]
    B -->|مكالمة صوتية| C3[Twilio Webhook]

    C1 --> D[BullMQ: whatsapp queue]
    C2 --> D2[BullMQ: telegram queue]
    C3 --> D3[BullMQ: voice queue]

    D --> E[Processor: يحمّل بيانات المستأجر + الذاكرة + المحادثة]
    D2 --> E
    D3 --> E3[Voice Processor + ElevenLabs Conversational Agent]

    E --> F[وكيل AI ذو Tool Calling]
    F -->|get_menu| G[قائمة الطعام المخزّنة]
    F -->|create_order| H[إنشاء الطلب في قاعدة البيانات]
    F -->|create_payment_link| I[بوابة الدفع MyFatoorah/عامة]
    F -->|dispatch_delivery| J[مزوّد التوصيل Tookan/Yango]

    H --> K[دفع الطلب لنظام الكاشير/POS]
    K --> L[المطبخ يستلم الطلب PREPARING]
    L --> M[الطلب جاهز READY]
    M -->|DELIVERY| J
    M -->|PICKUP| N[استلام من الفرع]
    J --> O[DISPATCHED → IN_TRANSIT → DELIVERED]
    N --> P[DELIVERED]

    O --> Q[إشعار العميل عبر نفس القناة]
    P --> Q
    I -->|Webhook تأكيد الدفع| K
```

رسالة العميل تدخل عبر القناة المناسبة، تُوضع في طابور معالجة، ثم يتولى الوكيل الذكي إنشاء الطلب ودفعه للكاشير والدفع والتوصيل تباعًا.
كل خطوة تُحدّث حالة الطلب وتنتهي بإشعار العميل بنفس القناة التي بدأ منها.

---

## 3. الهندسة المعمارية العليا (High-Level Architecture)

### 3.1 هندسة النظام العامة
```mermaid
graph TB
    subgraph Client["طبقة العميل"]
        WA[واتساب]
        TG[تيليجرام]
        PH[مكالمة هاتفية]
        DASH[لوحة تحكم المطعم - Next.js]
    end

    subgraph Edge["حافة النظام"]
        VERCEL[Vercel - استضافة Frontend]
        RAILWAY[Railway - استضافة Backend عبر Docker]
    end

    subgraph Backend["NestJS Backend"]
        API[REST API + Webhooks]
        QUEUE[BullMQ Workers]
        WS[Socket.io مع Redis Adapter]
    end

    subgraph Data["طبقة البيانات"]
        PG[(PostgreSQL 16)]
        REDIS[(Redis 7 - طوابير + Pub/Sub)]
    end

    subgraph External["تكاملات خارجية"]
        META[Meta WhatsApp Cloud API]
        TGAPI[Telegram Bot API]
        TWILIO[Twilio Voice]
        EL[ElevenLabs Conversational AI]
        FOODICS[Foodics POS]
        MYFAT[MyFatoorah Payment]
        DELIVERY[Tookan / Yango]
    end

    WA --> META --> API
    TG --> TGAPI --> API
    PH --> TWILIO --> API
    DASH --> VERCEL --> API

    API --> QUEUE
    QUEUE --> PG
    QUEUE --> REDIS
    API --> PG
    API --> WS --> REDIS

    QUEUE --> META
    QUEUE --> TGAPI
    QUEUE --> EL
    QUEUE --> FOODICS
    QUEUE --> MYFAT
    QUEUE --> DELIVERY

    RAILWAY -.يستضيف.-> Backend
```

### 3.2 تواصل الخدمات (Service Communication)
```mermaid
sequenceDiagram
    participant C as العميل (واتساب)
    participant W as WhatsAppController
    participant Q as BullMQ Queue
    participant P as WhatsAppProcessor
    participant DB as PostgreSQL
    participant AI as محرك AI (مخطط - غير مفعّل)
    participant M as MetaService

    C->>W: POST /webhooks/whatsapp (رسالة)
    W->>W: تحقق HMAC signature
    W->>Q: enqueue job
    W-->>C: 200 OK فوري
    Q->>P: process(job)
    P->>DB: جلب/إنشاء Customer + Conversation
    P->>DB: حفظ رسالة المستخدم
    P->>DB: جلب سجل المحادثة (آخر 20 رسالة)
    P->>AI: [مخطط] استدعاء LLM مع الأدوات
    AI-->>P: [حاليًا: رد ثابت Stub]
    P->>DB: حفظ رد المساعد
    P->>M: إرسال الرد عبر Meta API
    M->>C: رسالة واتساب
```

### 3.3 التكاملات الخارجية
```mermaid
graph LR
    T[Tenant واحد] --> WA2[Meta WhatsApp<br/>metaPhoneNumberId/metaAccessToken]
    T --> TG2[Telegram Bot<br/>telegramBotToken]
    T --> TW[Twilio<br/>twilioAccountSid/AuthToken]
    T --> EL2[ElevenLabs<br/>elevenLabsApiKey/AgentId]
    T --> POS[Foodics / Cashier عام<br/>cashierApiKey]
    T --> PAY[MyFatoorah / بوابة عامة<br/>paymentGatewayApiKey]
    T --> DEL[Tookan / Yango<br/>deliveryApiKey]
```
كل مستأجر له مفاتيحه الخاصة لكل خدمة، مخزّنة مشفّرة على صفه في قاعدة البيانات.
تُفكّ هذه المفاتيح تلقائيًا فقط عند الحاجة الفعلية لاستخدامها في التكامل.

### 3.4 دورة حياة الطلب (Request Lifecycle) لطلب HTTP عادي من اللوحة
```mermaid
sequenceDiagram
    participant U as متصفح المستخدم
    participant N as Next.js Server Action
    participant Mid as proxy.ts (middleware)
    participant API as NestJS API
    participant G as JwtAuthGuard
    participant S as Service
    participant DB as Prisma/PostgreSQL

    U->>N: طلب صفحة /orders
    N->>Mid: تحقق JWT من الكوكيز httpOnly
    Mid-->>N: مسموح
    N->>API: fetch مع Authorization Bearer
    API->>G: تحقق التوكن
    G->>API: يحقن JwtPayload (يحوي tenantId)
    API->>S: OrdersService.findAll(tenantId, filters)
    S->>DB: SELECT ... WHERE tenantId = ?
    DB-->>S: النتائج
    S-->>API: JSON
    API-->>N: JSON
    N-->>U: صفحة مُرندرة
```

### 3.5 تدفّق المصادقة (Authentication Flow)
```mermaid
flowchart TD
    A[POST /auth/login] --> B{البريد موجود؟}
    B -->|لا| C[401]
    B -->|نعم| D[bcrypt.compare]
    D -->|فشل| C
    D -->|نجاح| E[توليد access_token 15m + refresh_token 7d]
    E --> F[Frontend Server Action يضع الكوكيز httpOnly/sameSite=strict]
    F --> G[كل طلب لاحق: JwtAuthGuard يتحقق ويحقن tenantId+role]
```

### 3.6 تدفّق الطلب (Order Flow) — آلة الحالات
```mermaid
stateDiagram-v2
    [*] --> PENDING: AI أنشأ الطلب
    PENDING --> CONFIRMED: تأكيد العميل / دفع للكاشير
    CONFIRMED --> PREPARING: المطبخ استلم (Webhook الكاشير)
    PREPARING --> READY
    READY --> DISPATCHED: طلب توصيل
    READY --> DELIVERED: طلب استلام (Pickup)
    DISPATCHED --> DELIVERED
    PENDING --> CANCELLED
    CONFIRMED --> CANCELLED
```

### 3.7 تدفّق الذكاء الاصطناعي (AI Flow) — كما هو **مخطَّط له** في الكود (Tool Factory)
```mermaid
flowchart TD
    A[رسالة العميل] --> B[بناء System Prompt<br/>يشمل: هوية الوكيل + ساعات العمل + ذاكرة العميل]
    B --> C[استدعاء LLM مع Function/Tool Calling]
    C --> D{القرار}
    D -->|استفسار قائمة| E[get_menu tool]
    D -->|تأكيد طلب| F[create_order tool]
    D -->|طلب دفع| G[create_payment_link tool]
    D -->|طلب توصيل| H[dispatch_delivery tool]
    D -->|رد نصي فقط| I[إرسال نص مباشرة]
    E --> C
    F --> C
    G --> C
    H --> C
```
هذا هو التدفّق المخطَّط له، والأدوات نفسها جاهزة ومبنية بالفعل حسب مزايا كل مستأجر.
لكن حلقة استدعاء النموذج نفسها غير مكتوبة بعد في الكود الحالي.

### 3.8 تدفّق النشر (Deployment Flow)
```mermaid
flowchart LR
    DEV[مطوّر / وكيل Claude Code] -->|git push| BR[فرع claude/*]
    BR -->|Pull Request| MAIN[main]
    MAIN -->|نشر يدوي/تلقائي| RAILWAY2[Railway: Dockerfile build]
    MAIN -->|نشر تلقائي| VERCEL2[Vercel: Next.js]
    RAILWAY2 --> MIGRATE[npx prisma migrate deploy]
    MIGRATE --> RUN[node dist/main]
```
النشر يعتمد على ربط Railway وVercel مباشرة مع Git، بدون أي خط أنابيب CI/CD مؤتمت حتى الآن.
أي فحص للكود (lint/test/build) قبل الدمج يعتمد حاليًا على انضباط المطوّر يدويًا.

### 3.9 علاقات قاعدة البيانات (Database Relations)
راجع القسم 8 للمخطط الكامل والتفصيل.

---

## 4. هيكل المشروع (Project Structure)

```
NexOrder-1-main/
├── src/                        # Backend NestJS
│   ├── modules/                # الوحدات الوظيفية (Feature Modules)
│   │   ├── auth/                # تسجيل الدخول والتسجيل + JWT
│   │   ├── tenants/              # إدارة المستأجرين + فك تشفير الأسرار
│   │   ├── menu/                 # قائمة الطعام المخزّنة + المزامنة
│   │   ├── orders/                # دورة حياة الطلب
│   │   ├── whatsapp/              # قناة واتساب (webhook+queue+processor)
│   │   ├── telegram/              # قناة تيليجرام (نفس النمط)
│   │   ├── voice/                 # المكالمات الصوتية (Adapter Pattern)
│   │   ├── payments/               # بوابة الدفع + webhook التأكيد
│   │   ├── pos/                    # مزامنة الكاشير/POS
│   │   ├── delivery/                # مزوّدي التوصيل
│   │   ├── customer-memory/         # ذاكرة العميل (Privacy-preserving)
│   │   ├── upsell/                   # منطق البيع الإضافي
│   │   └── dashboard/                 # نقاط API للوحة التحكم (إعدادات AI، تحليلات، تكاملات)
│   ├── integrations/            # عملاء HTTP لكل مزوّد خارجي (Meta/Telegram/Twilio/
│   │                              ElevenLabs/Foodics/MyFatoorah/Cashier/Delivery/PaymentGateway)
│   ├── tools/                   # تعريفات أدوات AI (Function Calling schemas) + المصنع
│   ├── queues/                  # ثوابت أسماء الطوابير + وحدة BullMQ العامة
│   ├── redis/                   # RedisService عام (Pub/Sub, Socket.io adapter)
│   ├── adapters/                 # RedisIoAdapter لدعم Socket.io موزّع
│   ├── prisma/                   # PrismaService (تغليف PrismaClient كخدمة Nest)
│   ├── config/                    # تحميل متغيرات البيئة (ConfigModule)
│   ├── common/                     # Guards, Decorators مشتركة (JwtAuthGuard, CurrentUser)
│   ├── app.module.ts / main.ts / app.controller.ts / app.service.ts
├── prisma/
│   ├── schema.prisma              # المخطط الكامل (476 سطر، 17 نموذج)
│   └── migrations/                 # سجل الهجرات الزمني
├── scripts/                      # seed-dev.ts, seed-mudghoot-quf.ts (بيانات تجريبية)
├── frontend/                      # تطبيق Next.js منفصل بالكامل (package.json خاص به)
│   ├── src/app/[locale]/           # التوجيه مع دعم اللغة (ar/en) عبر App Router
│   │   ├── (marketing)/              # الصفحة التسويقية العامة
│   │   ├── (dashboard)/               # لوحة تحكم محمية: orders, menu, ai-settings,
│   │   │                                 integrations, settings, dashboard (تحليلات)
│   │   ├── login/, register/, waitlist/
│   │   └── api/orders/                # نقطة API داخلية بالـ Next.js نفسه (Proxy محتمل)
│   ├── src/components/              # ui/ (عناصر أساسية) + sections/ (تسويقية) + features/
│   ├── src/actions/                  # Server Actions (auth.ts, integrations.ts...)
│   ├── src/messages/                  # ar.json / en.json — كل نصوص الواجهة
│   ├── src/i18n/                       # إعداد next-intl والتوجيه المترجم
│   └── src/proxy.ts                    # Middleware يحمي المسارات غير العامة
├── context/                        # "نظام السياق السداسي" — توثيق حي لقواعد العمل مع وكلاء AI
│   ├── 01-project-overview.md, 02-architecture.md, 03-code-standards.md,
│   │   04-ai-workflow-rules.md, 05-ui-context.md, 06-progress-tracker.md
├── docs/                            # مستندات عمل: أبحاث سوق، خطة إطلاق، تحليل نموذج عمل
├── docker-compose.yml               # PostgreSQL + Redis + Ngrok (بنية تحتية فقط، Backend يعمل محليًا)
├── Dockerfile                        # Multi-stage build لنشر الـ Backend على Railway
├── railway.toml                       # إعداد Railway (Dockerfile builder)
├── nexorder-design-system/             # مشروع فرعي/تجربة لنظام تصميم مستقل
├── CLAUDE.md / frontend/CLAUDE.md      # تعليمات لوكلاء AI البرمجية (Claude Code)
└── frontend/AGENTS.md                   # تحذيرات خاصة بإصدار Next.js المثبّت
```

### لماذا هذا الهيكل منطقي؟
- **فصل Backend/Frontend الكامل** (مستودعان منطقيان بـ package.json مستقلَّين) يسمح بنشر مستقل (Railway للـ API، Vercel للواجهة) وتوسّع مستقل لكل فريق.
- **Modules في NestJS** تتبع حرفيًا حدود الأعمال (Bounded Contexts): كل قناة اتصال (واتساب/تيليجرام/صوت) لها وحدة مستقلة رغم تكرار نمط منطقي متشابه — قرار معماري واضح.
- **`integrations/` منفصلة عن `modules/`**: تفصل "كيف نتحدث مع مزوّد خارجي" (HTTP client، تنسيق Payload) عن "منطق العمل الخاص بنا" — هذا انفصال جيد بين Infrastructure وApplication layers.
- **`context/`**: نمط غير تقليدي لكنه ذكي جدًا — توثيق مصمم خصيصًا ليُقرأ من قبل وكلاء AI برمجية (Claude Code) في كل جلسة عمل، لضمان الاستمرارية عبر الجلسات (انظر قسم "جودة الكود").

---

## 5. تحليل الـ Backend

Backend مبني بـ NestJS بنمط Modular Monolith، كل قناة تواصل (واتساب/تيليجرام/صوت) في وحدة مستقلة بنفس الطبقات: Controller → Service → Prisma، مع Processor خاص بها للمعالجة عبر BullMQ.

---

## 6. تحليل الـ Frontend

Frontend مبني بـ Next.js App Router، مع دعم لغتين (عربي/إنجليزي) عبر `next-intl`، ولوحة تحكم محمية بالكامل خلف مصادقة JWT مخزّنة في كوكيز آمنة.

---

## 7. تحليل قاعدة البيانات

Prisma + PostgreSQL، 17 نموذج (Model)، عزل منطقي بالكامل عبر عمود `tenantId` (بدون Row-Level Security على مستوى قاعدة البيانات — يُذكر صراحة في التوثيق كقرار واعٍ).

### مخطط العلاقات (ER Diagram)
```mermaid
erDiagram
    Tenant ||--o{ TenantUser : "has"
    Tenant ||--o| AiSettings : "has"
    Tenant ||--o{ MenuCategory : "has"
    Tenant ||--o{ MenuItem : "has"
    Tenant ||--o{ Customer : "has"
    Tenant ||--o{ Order : "has"
    Tenant ||--o{ Conversation : "has"

    MenuCategory ||--o{ MenuItem : "contains"
    MenuItem ||--o{ OrderItem : "referenced by"

    Customer ||--o{ Order : "places"
    Customer ||--o{ Conversation : "has"

    Order ||--o{ OrderItem : "contains"
    Order }o--|| Conversation : "sourced from (optional)"

    Conversation ||--o{ Message : "contains"
    Conversation ||--o| CallLog : "has (voice only)"
    Conversation ||--o{ Order : "generates"

    CustomerProfile ||--o| CustomerPreferences : "has"
    CustomerProfile ||--o{ OrderMemory : "has"

    Tenant {
        string id PK
        string slug UK
        TenantPlan plan
        TenantStatus status
        json onboardingInfo
        string metaAccessToken "encrypted"
        string telegramBotToken "encrypted"
        string twilioAuthToken "encrypted"
        string elevenLabsApiKey "encrypted"
        string cashierApiKey "encrypted"
        string paymentGatewayApiKey "encrypted"
        string deliveryApiKey "encrypted"
    }
    Order {
        string id PK
        string orderNumber "unique per tenant"
        OrderType type
        OrderStatus status
        decimal subtotal
        decimal total
        PaymentStatus paymentStatus
        DeliveryStatus deliveryStatus
        string cashierOrderId
    }
```
قاعدة البيانات مبنية حول `Tenant` كجذر يتفرّع منه كل شيء (مستخدمين، قائمة طعام، عملاء، طلبات، محادثات).
العزل بين المطاعم يتم عبر عمود `tenantId` في كل جدول، والعملاء لهم جداول ذاكرة منفصلة لحماية خصوصيتهم.

---

## 8. التكاملات الخارجية (تفصيلي)

| التكامل | الحالة | ملاحظات |
|---|---|---|
| **واتساب (Meta Cloud API)** | ✅ مكتمل بنيويًا | تحقق GET (Verify Token) + POST (HMAC signature)، `MetaService.sendTextMessage` |
| **تيليجرام (Bot API)** | ✅ مكتمل بنيويًا | ربط ديناميكي من اللوحة (Self-service Connect)، `setWebhook` تلقائي، سر Webhook مولّد من السيرفر (لا يُعرض للمستخدم أبدًا) |
| **بوابة الدفع (Twilio Voice)** | ✅ مكتمل بنيويًا | Adapter Pattern يدعم Twilio فعليًا + Hatif Stub |
| **POS/الكاشير** | ✅ تكاملان: `Foodics` (مزوّد سعودي/خليجي معروف فعليًا) + `Cashier` عام (Adapter لأي نظام كاشير آخر) | ازدواجية مقصودة على الأرجح: Foodics كتكامل أول حقيقي، والـ Adapter العام كطبقة تجريد لإضافة أنظمة أخرى لاحقًا |
| **الدفع الإلكتروني** | ✅ `MyFatoorah` (بوابة دفع خليجية معروفة فعليًا) + `PaymentGateway` عام | نفس نمط الازدواجية |
| **التوصيل** | ✅ Adapter عام يدعم `tookan`/`yango` عبر اسم المزوّد المخزّن في `Tenant.deliveryProviderName` | لم أفحص كل تفاصيل الـ payload الخاصة بكل مزوّد لكن البنية جاهزة |
| **الصوت (ElevenLabs)** | ✅ | الوكيل المحادثاتي بأكمله (STT+LLM+TTS) مُفوَّض لـ ElevenLabs Agent، NexOrder يوجّه المكالمة فقط ويستقبل Webhook الطلب |
| **البريد الإلكتروني (Email)** | ❌ غير موجود | لا تكامل SMTP/SendGrid/Resend ظاهر — لا إشعارات بريدية (لا حتى بريد ترحيب عند التسجيل) |
| **الرسائل النصية (SMS)** | ❌ غير موجود مستقل | Twilio موجود لكن فقط لتوجيه المكالمات الصوتية، لا استخدام SMS مباشر ظاهر |

---

## 9. الميزات الناقصة (Missing Features)

### أهم فجوة — نظام AI غير مفعّل
- لا استدعاء فعلي لأي LLM في أي معالج قناة (واتساب/تيليجرام مؤكد 100%؛ الصوت مفوَّض بالكامل لـ ElevenLabs الخارجي وليس مبنيًا داخليًا).
- الأدوات (`create_order`, `get_menu`, إلخ) معرّفة لكن غير مستدعاة من أي حلقة وكيل.
- منطق البيع الإضافي (Upsell) مكتوب بالكامل داخل تعليقات كود معطّلة، بانتظار ربطه بمخرجات AI حقيقية.

### TODOs وكود غير مكتمل موثّق صراحة (من `06-progress-tracker.md` نفسه)
- صفحتا `/profile` و`/support` في اللوحة: روابط موجودة في القائمة الجانبية لكن **بدون ملفات صفحة فعلية → 404**.
- قسم رفع ملفات تدريب AI (`MenuUploadSection.tsx`) **واجهة وهمية بالكامل**: لا `<input type="file">`، لا معالج أحداث، ولا نقطة API خلفية للرفع.
- قيد Unique Constraint على `(tenantId, tgChatId, isActive)` لمنع سباق إنشاء محادثات مكرّرة — مؤجَّل عمدًا ("belongs in one shared spec/migration") ولم يُنفَّذ بعد، وينطبق نفس القيد على نمط واتساب المشابه.
- واجهة اللوحة لإدخال بيانات اعتماد Twilio (بعد إزالتها بطلب من صاحب المنتج) — البطاقة أُزيلت لكن الحاجة الوظيفية (ربط رقم صوتي) لم تُستبدل بواجهة أخرى واضحة.
- تحقق حالة الإنتاج المكتشف: نشر Backend قديم على `api.nexai-sa.com` لا يحتوي `/auth/register` بعد — يتطلب إعادة نشر يدوية (بند تشغيلي وليس كودي، لكنه يعني عدم تطابق كود `main` مع ما يعمل فعليًا في الإنتاج وقت آخر جلسة موثّقة).

### كود ميت / ملفات غير مستخدمة محتملة
- `test-socket.js` في جذر المشروع — ملف اختبار يدوي منفرد خارج بنية Jest، يستحق أن يُنقل لمجلد `scripts/` أو `test/` أو يُحذف إن لم يعد ضروريًا.
- `nexorder-design-system/` — مجلد فرعي منفصل بالكامل (له `README.md` و`project/` خاصين به)؛ غير واضح إن كان جزءًا فعّالًا من البناء الحالي للـ Frontend أو تجربة/نموذج أولي منفصل — يستحق توضيحًا من الفريق (هل يُستورد فعليًا في `frontend/`؟).
- ملفات `.gitkeep` متعددة داخل `integrations/*/`، `dto/`، إلخ — طبيعية لحفظ بنية مجلدات فارغة في Git، ليست مشكلة.

### أخطاء محتملة (Potential Bugs)
- سباق التزامن عند إنشاء محادثة (رسالتان من نفس العميل في نفس اللحظة قد يُنشئان محادثتين نشطتين بدل واحدة).
- عدم التحقق الواضح من IDOR في `/tenants/:id` — يحتاج تأكيدًا مباشرًا من الكود.
- بناء `systemPrompt` في `WhatsAppProcessor` يُضاف له سياق العميل لكن **لا يُستخدم فعليًا** (المتغير يُبنى ولا يُستهلك) — كود "ميت وظيفيًا" حاليًا بانتظار Phase 11.

---

## 10. خطة التحسين (Improvement Plan)

أنا شايف إن المنتج أساسه قوي، لكن أقدر أضيف قيمة في جزئين رئيسيين مرتبطين بخبرتي مباشرة:

**الأول — من ناحية الـ DevOps والبنية التحتية**: زي تحسين الـ CI/CD، إضافة Monitoring وLogging، واستخدام Kubernetes وTerraform عشان يبقى الـ Deployment أسهل والـ Scaling تلقائي.

**والجزء التاني — من ناحية الـ AI**: أقدر أساعد في تطوير الـ AI Agent نفسه بإضافة Customer Memory، Recommendation Engine، وتحليلات ذكية لصاحب المطعم، بحيث المنصة متبقاش مجرد بتستقبل أوردرات، لكن تساعد المطعم يزود مبيعاته ويحسن تجربة العميل.

وبشكل عام، بما إن خلفيتي DevOps + AI Automation، هركّز جهدي على ثلاث نقاط تحديدًا:
- **تحسين الـ Infrastructure**: CI/CD، Monitoring، Kubernetes، Terraform.
- **AI Automation**: Customer Memory، Recommendations، AI Manager.
- **Observability**: مراقبة السيستم ومراقبة أداء الـ AI نفسه.

---

## 11. التقييم العام (Overall Evaluation)

| المعيار | التقييم (1-10) | التبرير المختصر |
|---|:---:|---|
| التعقيد (Complexity) | 7/10 | تعدد قنوات، تعدد تكاملات، عزل متعدد مستأجرين — تعقيد حقيقي لكن مُدار بانضباط |
| الهندسة المعمارية (Architecture) | 8/10 | تصميم نظيف، فصل واضح للطبقات، أنماط مناسبة (Adapter/Factory)، قرارات موثّقة بوعي |
| قابلية التوسّع (Scalability) | 6/10 | جيدة للمدى القريب (Redis+BullMQ+Socket Adapter)، لكن عزل منطقي فقط للمستأجرين يحدّ السقف الأعلى |
| قابلية الصيانة (Maintainability) | 8/10 | توثيق داخلي استثنائي الجودة، نظام سياق حي، لكن تكرار كود بين معالجات القنوات ينقص نقطة |
| الأمان (Security) | 5/10 | أساسيات جيدة (تشفير، HMAC، كوكيز آمنة) لكن غياب RBAC فعلي وRate Limiting نقص جوهري |
| تصميم الذكاء الاصطناعي (AI Design) | 6/10 | تصميم البنية التحتية للـ AI (Tools, Memory, Prompts) ممتاز نظريًا؛ لكن **صفر تنفيذ فعلي** لمحرك الاستدعاء نفسه يمنع تقييمًا أعلى |
| جاهزية الإنتاج (Production Readiness) | 4/10 | لا CI/CD، لا مراقبة حقيقية، والميزة الجوهرية (AI) غير مفعّلة — المنتج غير جاهز للإطلاق التجاري الفعلي بصيغته الحالية |
| جودة الكود (Code Quality) | 8/10 | نظيف، منظم، موثّق جيدًا، يتبع معايير NestJS القياسية بانضباط |
| الإمكانية التجارية (Business Potential) | 8/10 | فكرة قوية بمشكلة حقيقية وسوق واضح (F&B الخليج)، بشرط إكمال محرك AI |
