<img src="icon.png" width="96" alt="Veli">

# تشغيل Veli على الراوتر

[English](README.md) · [Русский](README.ru.md) · [简体中文](README.zh.md) · **العربية** · [فارسی](README.fa.md)

<div dir="rtl">

ثبّت Veli على الراوتر مرة واحدة، فيمر عبره التلفاز وجهاز الألعاب وكل ما في المنزل. مجانًا.

[التوثيق](https://velivpn.com/ar/docs/routers/) · [الموقع](https://velivpn.com/ar/router/)

- [أي راوتر يناسب](#أي-راوتر-يناسب)
- [ما الذي تحتاجه](#ما-الذي-تحتاجه)
- [التثبيت من التطبيق](#التثبيت-من-التطبيق)
- [التثبيت بأمر واحد](#التثبيت-بأمر-واحد)
- [أجهزة Keenetic وNetcraze وASUS](#أجهزة-keenetic-وnetcraze-وasus)
- [أجهزة MikroTik](#أجهزة-mikrotik)
- [من يمر عبر Veli](#من-يمر-عبر-veli)
- [أوامر مفيدة](#أوامر-مفيدة)
- [إذا لم يعمل](#إذا-لم-يعمل)
- [الإزالة](#الإزالة)

## أي راوتر يناسب

| البرنامج الثابت | الطريقة |
|---|---|
| OpenWrt من 21.02 إلى 25.12، وImmortalWrt 24.10 | حزمة، مع صفحة في LuCI |
| Keenetic وNetcraze، وASUS مع Merlin | عبر Entware، ويبقى البرنامج الثابت للراوتر كما هو. جُرّب حتى الآن على محاكٍ فقط |
| MikroTik مع RouterOS 7.21.2 والأحدث، ARM وx86 | داخل حاوية، يدويًا. جُرّب حتى الآن على محاكٍ فقط |

| المعالج | أمثلة |
|---|---|
| ARM بـ 64 بت | GL.iNet GL-MT3000 وGL-MT6000، وXiaomi AX3000T، وCudy WR3000، وNanoPi R4S |
| ARM بـ 32 بت | Netgear R7800، وLinksys WRT3200ACM، وGL.iNet GL-B1300، وTurris Omnia، وNetgear R7000 |
| MIPS، little-endian | Xiaomi Mi Router 4A Gigabit، وRedmi AC2100، وGL.iNet GL-MT300N-V2 |
| MIPS، big-endian | TP-Link Archer C7 وA7، وGL.iNet GL-AR750S |
| x86-64 | حاسوب مصغّر، أو كمبيوتر قديم، أو آلة افتراضية |
| RISC-V | VisionFive 2 |

**لا يصلح:** الراوتر الذي فيه ذاكرة فلاش 8 ميغابايت، وأجهزة MikroTik بمعالج MIPS، والبرنامج الثابت الأصلي من TP-Link وXiaomi وHuawei وTenda. يمكن تثبيت OpenWrt على كثير من هذه الأجهزة: ابحث عن طرازك في openwrt.org.

لتعرف معالجك نفّذ `cat /etc/openwrt_release` على الراوتر وانظر إلى `DISTRIB_ARCH`. ويتحقق المثبّت من ذلك أيضًا، وإن لم يوجد Veli لهذا الراوتر قال ذلك ولم يغيّر شيئًا.

## ما الذي تحتاجه

- ذاكرة فلاش 16 ميغابايت وذاكرة 64 ميغابايت، والأفضل 128 ميغابايت
- دخول إلى الراوتر عبر SSH. وهو مفعّل في OpenWrt من البداية
- ما يتصل به الراوتر: رابط خادم Veli الخاص بك أو اشتراك فيه خوادم Veli

ليس لديك خادم بعد؟ يجهّزه لك [Veli للكمبيوتر](https://github.com/velivpn/veli) في نحو 15 دقيقة.

## التثبيت من التطبيق

<p>
<img src="images/ar/install.webp" width="70%" alt="التطبيق يثبّت Veli على الراوتر">
</p>

أسهل طريقة. يجب أن يكون الكمبيوتر على شبكة الراوتر.

1. في [Veli للكمبيوتر](https://github.com/velivpn/veli) افتح «ملفات التعريف» ← «إضافة» ← «الراوتر».
2. أدخل عنوان الراوتر، وهو عادةً `192.168.1.1`، وكلمة مرور صفحته. في OpenWrt الجديد لا توجد كلمة مرور.
3. اختر بماذا يتصل: خادمك أو اشتراك أو رابط آخر.
4. اضغط «تثبيت».

يصبح الراوتر صفًا في «ملفات التعريف». هناك تختار من يمر عبر Veli، وتغيّر الخادم، وتحدّث Veli على الراوتر.

## التثبيت بأمر واحد

في SSH الراوتر:

</div>

```
wget -O- https://velivpn.com/routers/install.sh | sh
```

<div dir="rtl">

ثم افتح «الخدمات» ← «Veli» في صفحة الراوتر، والصق الرابط أو الاشتراك وشغّل Veli. والشيء نفسه بالأوامر:

</div>

```
echo 'veli://…' | veli-node router set --from -
uci set veli.main.enabled=1
uci commit veli
/etc/init.d/veli restart
```

<div dir="rtl">

تظهر الصفحة بلغة LuCI. لتختار اللغة بنفسك أضف &lrm;<code dir="ltr">--lang en</code> أو `ru` أو `zh-cn` أو `ar`:

</div>

```
wget -O- https://velivpn.com/routers/install.sh | sh -s -- --lang en
```

<div dir="rtl">

لتحديث Veli شغّل الأمر مرة أخرى. كيف تضيف المستودع وتثبّت الحزم يدويًا: [التثبيت يدويًا](https://velivpn.com/ar/docs/routers/command/).

## أجهزة Keenetic وNetcraze وASUS

يُثبَّت Veli بجانب البرنامج الثابت للراوتر، عبر Entware.

**أجهزة Keenetic وNetcraze.** في إعدادات الراوتر أضف المكوّنين «Open Package support» و«Kernel modules for Netfilter». إن لم يكن الثاني في القائمة فأضف «IPv6» أولًا. ثم ثبّت Entware حسب تعليمات الشركة المصنّعة. الدخول عبر SSH هو دخول Entware: المستخدم `root`، والمنفذ 222، وكلمة المرور بعد التثبيت مباشرة `keenetic`. غيّرها.

**أجهزة ASUS.** تحتاج إلى برنامج Merlin الثابت وذاكرة USB. فعّل SSH وادخل وشغّل `amtm` واختر `ep`: هكذا يُثبَّت Entware.

ثم ثبّت من التطبيق، أو في SSH الخاص بـ Entware:

</div>

```
opkg update
opkg install wget-ssl ca-bundle
wget -O- https://velivpn.com/routers/install.sh | sh
```

<div dir="rtl">

لا توجد صفحة لـ Veli في واجهة الراوتر نفسه: الإعدادات في التطبيق. أوامر `uci` في هذه الصفحة لنظام OpenWrt فقط.

## أجهزة MikroTik

يعمل Veli داخل حاوية، ويبقى RouterOS كما هو. يُثبَّت يدويًا: الصورة ونصّان برمجيان وثلاثة أوامر في [التوثيق](https://velivpn.com/ar/docs/routers/). يلزم RouterOS 7.21.2 أو أحدث على ARM أو ARM64 أو x86. لا تصلح hEX وhEX Refresh وhAP lite وhAP ac lite.

## من يمر عبر Veli

المنزل كله من البداية. لتمرير بعض الأجهزة فقط، اخترها في شاشة الراوتر في التطبيق، أو بالأوامر:

</div>

```
uci set veli.main.devices=only              # all أو only أو except
uci add_list veli.main.device=192.168.1.20
uci commit veli
/etc/init.d/veli restart
```

<div dir="rtl">

أعطِ هذه الأجهزة عناوين ثابتة في إعدادات DHCP في الراوتر.

يمكن أن تمر مواقع بلدك مباشرة، فتُفتح البنوك والخدمات المحلية كالمعتاد. تشغّل هذا الخيار أو توقفه في شاشة الراوتر في التطبيق وفي صفحة Veli في LuCI.

من المفيد أن تعرف:

- أثناء انتقال Veli إلى خادم آخر لا يتصل المنزل بالإنترنت متجاوزًا Veli
- ما دام Veli يعمل يكون IPv6 في المنزل معطّلًا، وإلا أمكن للأجهزة أن تتجاوز Veli
- إذا انتهى الاشتراك يتصل المنزل بالإنترنت مباشرة إلى أن يُجدَّد
- يحدّث Veli نفسه ليلًا

## أوامر مفيدة

</div>

```
veli-node router status      # بماذا يتصل، والخوادم والمدة
logread | grep veli          # ماذا يفعل
/etc/init.d/veli stop        # إيقاف، ويتصل الراوتر كما كان من قبل
/etc/init.d/veli restart
veli-node router forget      # إزالة الرابط من الراوتر
```

<div dir="rtl">

## إذا لم يعمل

| ماذا ترى | ماذا تفعل |
|---|---|
| التطبيق لا يدخل إلى الراوتر | العنوان هو عنوان صفحة الراوتر. يجب أن يكون الكمبيوتر على شبكته. إن لم تُضبط كلمة المرور قط فاترك الحقل فارغًا |
| يشكو `opkg` أو `apk` من التوقيع | شغّل أمر التثبيت مرة أخرى: فهو يضيف مفتاحنا |
| لا إنترنت بعد التشغيل | تحقق من وقت الراوتر. ينتظر Veli إلى أن يستجيب خادم الوقت. ثم اقرأ `logread \| grep veli` |
| انقطع الإنترنت لبضع ثوانٍ | انتقل الراوتر إلى خادم آخر |
| الراوتر لا يصل إلى velivpn.com | ثبّت من التطبيق: فهو يجلب الملفات بنفسه |

المزيد: [إذا حدث خلل](https://velivpn.com/ar/docs/routers/trouble/)

## الإزالة

يعيد هذا الأمر الراوتر كما كان، ويحذف الرابط والمفاتيح:

</div>

```
wget -O- https://velivpn.com/routers/install.sh | sh -s -- remove
```

<div dir="rtl">

## الأسئلة والأخطاء

افتح [issue في velivpn/veli](https://github.com/velivpn/veli/issues) واذكر طراز الراوتر وإصدار البرنامج الثابت. ومن فضلك لا تنشر روابطك ومفاتيحك.

الحزم موجودة على velivpn.com وموقّعة: يتحقق الراوتر من التوقيع بنفسه. الشيفرة خاصة في الوقت الحالي. هذا المستودع لروابط التنزيل والتوثيق.

[الشروط](https://velivpn.com/ar/terms/) · [الخصوصية](https://velivpn.com/ar/privacy/)

</div>
