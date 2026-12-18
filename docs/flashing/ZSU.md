# موديول Tuya ZSU: الـ firmware، الحرق، والتشغيل مع ESP32-S3 و Zigbee2MQTT

تركيب رأسي على لوحة SKYMICS Gateway، والاتصال عبر نقاط الصف السفلي السبع فقط.

| البند | القيمة |
|---|---|
| الشريحة | EFR32MG21A020F1024IM32: 1024 KB flash، و 96 KB RAM |
| الـ bootloader | Gecko Bootloader 3.2.0، في أول 16 KB من الـ flash (`0x00000000` إلى `0x00003FFF`) |
| الـ NCP | EmberZNet 9.1.2، ويبدأ من `0x00004000` |
| الملفات | `tuya_zsu_bootloader_*.hex/.gbl` و `tuya_zsu_zigbee_ncp_*_115200_hw_flow.hex/.gbl` |
| الـ UART | USART0 بسرعة 115200 8N1، مع تحكم تدفق RTS/CTS في الـ firmware |
| الكريستال | HFXO بتردد 38.4 MHz، والقيمة `CTUNE = 128` |

---

## 1. توزيع النقاط والتوصيل إلى ESP32-S3

| نقطة ZSU | الوظيفة | ESP32-S3 | على اللوحة |
|---|---|---|---|
| VCC | 3.3V | — | عبر Q2 (AO3401A)، ويتحكم به **IO13** (`ZSU_PWR_OFF`) |
| GND | GND | GND | |
| PA04 | UART RX | **IO38** (TX) | مقاومة R29 على التوالي |
| PA03 | UART TX | **IO39** (RX) | مقاومة R32 على التوالي |
| PA00 | CTS (دخل) | **IO40** (RTS) | R28 على التوالي، و R27 رفع إلى VCC |
| PB00 | RTS (خرج) | **IO41** (CTS) | R31 على التوالي، و R11 رفع |
| PB01 | دخول الـ bootloader (LOW عند الإقلاع) | **IO42** | R26 على التوالي، و R25 رفع |

> الـ sketch المرجعي هو `ZSU_TCP_Bridge.ino`، وفيه نفس توزيع الأطراف، فلا يحتاج تعديلاً عند الانتقال من التجربة على الطاولة إلى اللوحة.
> **`USE_HW_FLOW 1`** هو الإعداد المعتمد، وقد اختُبر على العتاد بدون أي أخطاء ASH.

---

## 2. لماذا هذا الـ firmware مختلف: SWO على PA03

في EFR32MG21، النقطة **PA03 هي طرف الـ SWO (SWV) الوحيد**، وهي أيضاً خط TX للـ UART في الـ ZSU. مكوّنات الـ Debug في مشروع الـ NCP تستدعي `sl_debug_swo_init()`، وهذه الدالة توجّه الـ SWO إلى PA03 فتأخذه من الـ USART.

**العَرَض:** يرد الـ NCP على أمر ASH RST ببايت أو بايتين فقط (`FF 1A`)، ثم تفسد بقية البيانات، فيفشل Zigbee2MQTT بالخطأ `HOST_FATAL_ERROR`.

**الإصلاح:** الإعداد `SL_DEBUG_SWO_ENABLE: 0` في `manifests/tuya/tuya_zsu_zigbee_ncp.yaml`. يبقى ITM/TPIU كما هو، لكن الـ SWO لا يُوجَّه إلى أي طرف. هذا يخص الـ ZSU وحده: TX في الـ ZS3L على PD00، وفي الـ ZS2S على PA05.

---

## 3. سعة المنسّق (مضبوطة لـ 96 KB RAM)

القيم العامة في المشروع الأساسي لعائلة xg21 مصممة لشريحة F768 ذات 64 KB RAM، وهي شريحة الـ ZS3L. أما الـ ZSU فيرفع هذه القيم:

| الإعداد | العام لـ xg21 | ZSU | الفائدة |
|---|---|---|---|
| `SL_ZIGBEE_PACKET_BUFFER_HEAP_SIZE` | LARGE (8 KB) | **HUGE (16 KB)** | يستوعب الرسائل عندما ترسل أجهزة كثيرة في اللحظة نفسها |
| `SL_ZIGBEE_MAX_END_DEVICE_CHILDREN` | 32 | **64** | عدد أجهزة البطارية المتصلة مباشرة بالمنسّق |
| `SL_ZIGBEE_ADDRESS_TABLE_SIZE` | 32 | **64** | الربط (binding)، والتحديث اللاسلكي (OTA)، واستعلامات Zigbee2MQTT |
| `SL_ZIGBEE_APS_UNICAST_MESSAGE_COUNT` | 64 | **128** | عدد الرسائل التي تنتظر تأكيد الاستلام في الوقت نفسه |
| `SL_ZIGBEE_APS_DUPLICATE_REJECTION_MAX_ENTRIES` | 5 | **32** | الرسائل المعاد إرسالها من أجهزة كثيرة تُرفض ولا تُسلَّم مرتين |

سجل البناء يطبع ما تبقى من الـ RAM، ويوقف البناء إذا قلّ عن `min_free_ram`.

**حدود الشبكة عملياً:**
- **الـ UART** بسرعة 115200 يكفي لأكثر من 300 جهاز، يرسل كل منها تقريراً كل 3 ثوانٍ.
- **الحد الحقيقي هو هواء Zigbee نفسه:** نحو 100 إلى 150 جهازاً كثير الإرسال لكل منسّق.
- **للتقارير:** اضبط في Zigbee2MQTT أقل مدة بين تقريرين وأدنى قيمة تغيير للحساسات والعدادات.
- **للشبكة:** أضف موجّهاً موصولاً بالكهرباء في كل غرفة أو غرفتين.
- **لما هو أكبر من ذلك:** أضف منسّقاً ثانياً على قناة Zigbee مختلفة.

---

## 4. الحرق الأول عبر SWD بالـ J-Link (مرة واحدة)

الموديول يأتي من المصنع بـ firmware خاص بـ Tuya، لذلك يجب أن يكون الحرق الأول عبر SWD.

| J-Link (موصل 20 طرفاً) | ZSU |
|---|---|
| VTref (1) | 3.3V |
| GND | GND |
| SWDIO (7) | PA02 |
| SWCLK (9) | PA01 |
| nRESET (15) | NRST: **لا يلزم**، فالـ J-Link يعيد التشغيل عبر SWD |

**خطوات J-Link Commander:**
1. ضع الملفات في مجلد اسمه بالإنجليزية وبدون مسافات، مثل `C:\zsu_fix\`، فالـ J-Link لا يقرأ الحروف العربية في المسارات.
2. افتح `JLink.exe`، ثم اكتب **داخل** موجّه `J-Link>`:
```
device EFR32MG21AxxxF1024
si SWD
speed 1000
connect
erase
loadfile C:\zsu_fix\bootloader.hex
loadfile C:\zsu_fix\ncp.hex
r
g
q
```
3. تأكد من ظهور `Flash size: 0x00000400` بعد `connect`، ومن ظهور `O.K.` بعد كل `loadfile`.

**ملاحظات:**
- **اختر الجهاز `EFR32MG21AxxxF1024` بالضبط.** إذا اخترت Cortex-M33 العام يظهر الخطأ `Writing target memory failed`.
- **إذا ظهرت قيم غير منطقية** مثل `Flash size: 0x3` أو `Failed to read RAM`، فإشارة SWD غير مستقرة. ثبّت الأسلاك وخفّض السرعة إلى 1000 kHz.
- **لا تقرأ أي عنوان يبدأ بـ `0x4…`** أثناء الـ Debug، فهي عناوين non-secure وتطلق المقاطعة SMU_SECURE (IRQ3). اقرأ عناوين `0x5…` بدلاً منها.
- **لتحديث الـ NCP فقط** بالـ J-Link، احذف `erase` و `loadfile bootloader.hex`. تبقى الشبكة المحفوظة في NVM3.
- **الأمر `erase`** يحذف firmware Tuya الأصلي نهائياً. أما عنوان EUI64 فمحفوظ في DEVINFO ولا يُمسح.

بعد الحرق افصل الـ J-Link كاملاً.

---

## 5. Zigbee2MQTT

```yaml
serial:
  adapter: ember
  port: tcp://<ESP32_IP>:6638
  baudrate: 115200
  rtscts: false   # TCP: تحكم التدفق يتم بين الـ ESP32 والـ ZSU، وليس في Zigbee2MQTT
```

---

## 6. تحديث الـ firmware لاحقاً عبر الـ ESP32 (بدون J-Link)

1. أوقف Zigbee2MQTT.
2. من أي كمبيوتر على الشبكة:
```bash
pip install universal-silabs-flasher
universal-silabs-flasher --device socket://<ESP32_IP>:6638 \
    flash --firmware tuya_zsu_zigbee_ncp_<ver>_115200_hw_flow.gbl
```
   الأداة ترسل أمر EZSP يدخل الـ ZSU إلى الـ bootloader، ثم ترسل ملف `.gbl` عبر الـ ESP.
3. شغّل Zigbee2MQTT من جديد.

**تحديث الـ bootloader** (نادراً): نفس الأمر مع ملف `tuya_zsu_bootloader_<ver>.gbl`.

---

## 7. الاسترجاع بعد firmware خاطئ أو معلّق

1. الـ ESP يسحب **IO42 (PB01)** إلى LOW.
2. يقطع تغذية الـ ZSU عبر **IO13 و Q2** لمدة 200ms، ثم يعيدها.
3. يقلع الـ ZSU داخل الـ bootloader، وتظهر قائمة XMODEM على 115200.
4. الـ ESP يعيد IO42 إلى HIGH.
5. نفّذ أمر `universal-silabs-flasher` من الخطوة 6 بالملف الصحيح.

> **على الطاولة بدون Q2:** اسحب PB01 إلى GND يدوياً، وافصل تغذية الـ ZSU ثم أعدها.
> **انتبه:** إذا اشتغل الـ ZSU والـ ESP يعيد تشغيله، يكون IO42 عائماً. وبدون مقاومة الرفع R25 قد يدخل الـ ZSU الـ bootloader. على اللوحة تمنع R25 ذلك.

---

## 8. التشخيص من Serial Monitor (الـ sketch `ZSU_TCP_Bridge.ino`)

| الأمر | الوظيفة | النتيجة السليمة |
|---|---|---|
| `a` | يرسل ASH RST ويعرض الرد | `1A C1 02 0B 0A 52 7E` (7 بايت) |
| `b` | يفحص هل الـ ZSU في قائمة الـ bootloader | لا رد، أي أنه ليس في الـ bootloader |
| `w` | يفحص الأسلاك | IO39 و IO41 = `driven, OK`، و IO40 = `FLOATING, OK` |
| `p` | يقرأ مستوى IO41 | `0` = الـ ZSU جاهز للاستقبال |

| العَرَض | السبب |
|---|---|
| `FF 1A` فقط | firmware قديم يُخرج SWO على PA03 (القسم 2) |
| 0 بايت | الـ ZSU بلا تغذية، أو في الـ bootloader، أو سلك PA00 أو PA04 غير ثابت |
| يظهر `[STAT]` كل 10 ثوانٍ بنفس الأرقام | طبيعي: لا توجد حركة في الشبكة |
| يتكرر `[TCP] client … connected` | الاتصال ينقطع: الواي فاي ضعيف (الهدف أفضل من ‎-65 dBm)، أو Zigbee2MQTT يعيد التشغيل |
