<img src="icon.png" width="96" alt="Veli">

# نصب Veli روی روتر

[English](README.md) · [Русский](README.ru.md) · [简体中文](README.zh.md) · [العربية](README.ar.md) · **فارسی**

<div dir="rtl">

یک بار Veli را روی روتر نصب کنید تا تلویزیون، کنسول بازی و هر چیز دیگری در خانه از آن بگذرد. رایگان.

[راهنما](https://velivpn.com/fa/docs/routers/) · [سایت](https://velivpn.com/fa/router/)

- [کدام روترها](#کدام-روترها)
- [چه چیزی لازم دارید](#چه-چیزی-لازم-دارید)
- [نصب از برنامه](#نصب-از-برنامه)
- [نصب با یک فرمان](#نصب-با-یک-فرمان)
- [روترهای Keenetic، Netcraze و ASUS](#روترهای-keenetic-netcraze-و-asus)
- [روترهای MikroTik](#روترهای-mikrotik)
- [چه کسی از Veli بگذرد](#چه-کسی-از-veli-بگذرد)
- [فرمان‌های مفید](#فرمان‌های-مفید)
- [اگر کار نکرد](#اگر-کار-نکرد)
- [حذف](#حذف)

## کدام روترها

| فریم‌ور | چطور |
|---|---|
| OpenWrt 21.02 تا 25.12، ImmortalWrt 24.10 | یک بسته، با صفحه‌ای در LuCI |
| Keenetic، Netcraze، ASUS با Merlin | از طریق Entware، فریم‌ور خود روتر می‌ماند. فعلاً روی شبیه‌ساز بررسی شده است |
| MikroTik با RouterOS 7.21.2 و جدیدتر، ARM و x86 | داخل کانتینر، دستی. فعلاً روی شبیه‌ساز بررسی شده است |

| پردازنده | برای مثال |
|---|---|
| ARM 64 بیتی | GL.iNet GL-MT3000 و GL-MT6000، Xiaomi AX3000T، Cudy WR3000، NanoPi R4S |
| ARM 32 بیتی | Netgear R7800، Linksys WRT3200ACM، GL.iNet GL-B1300، Turris Omnia، Netgear R7000 |
| MIPS، little-endian | Xiaomi Mi Router 4A Gigabit، Redmi AC2100، GL.iNet GL-MT300N-V2 |
| MIPS، big-endian | TP-Link Archer C7 و A7، GL.iNet GL-AR750S |
| x86-64 | مینی‌پی‌سی، کامپیوتر قدیمی، ماشین مجازی |
| RISC-V | VisionFive 2 |

**مناسب نیستند:** روترهایی با 8 مگابایت حافظهٔ فلش، MikroTik با پردازندهٔ MIPS و فریم‌ور کارخانه‌ای TP-Link، Xiaomi، Huawei و Tenda. روی بسیاری از آن‌ها می‌توان OpenWrt نصب کرد: مدل خود را در openwrt.org پیدا کنید.

برای شناختن پردازنده، `cat /etc/openwrt_release` را روی روتر اجرا کنید و `DISTRIB_ARCH` را ببینید. نصب‌کننده هم آن را بررسی می‌کند و اگر برای این روتر Veli وجود نداشته باشد، همین را می‌گوید و چیزی را تغییر نمی‌دهد.

## چه چیزی لازم دارید

- حافظهٔ فلش 16 مگابایت و رم 64 مگابایت، 128 مگابایت بهتر است
- دسترسی SSH به روتر. در OpenWrt از ابتدا روشن است
- چیزی که به آن وصل شوید: لینک سرور Veli خودتان یا اشتراکی که سرورهای Veli در آن باشد

هنوز سرور ندارید؟ [Veli برای کامپیوتر](https://github.com/velivpn/veli) در حدود 15 دقیقه یکی راه می‌اندازد.

## نصب از برنامه

<p>
<img src="images/en/install.webp" width="70%" alt="نصب Veli روی روتر از برنامه">
</p>

ساده‌ترین راه. کامپیوتر باید در شبکهٔ روتر باشد.

1. در [Veli برای کامپیوتر](https://github.com/velivpn/veli) به Profiles بروید، «Add» را بزنید و «Router» را انتخاب کنید.
2. نشانی روتر را که معمولاً `192.168.1.1` است و رمز عبور صفحهٔ آن را وارد کنید. OpenWrt تازه رمز عبور ندارد.
3. انتخاب کنید روتر با چه چیزی وصل شود: سرور شما، یک اشتراک یا لینکی دیگر.
4. دکمهٔ «Install» را بزنید.

روتر یک ردیف در Profiles می‌شود. آنجا انتخاب می‌کنید چه کسی از Veli بگذرد، سرور را عوض می‌کنید و Veli را به‌روز می‌کنید.

## نصب با یک فرمان

در SSH روتر:

</div>

```
wget -O- https://velivpn.com/routers/install.sh | sh
```

<div dir="rtl">

بعد در صفحهٔ روتر «Services» و سپس «Veli» را باز کنید، لینک یا اشتراک را جای‌گذاری کنید و Veli را روشن کنید. همان کار با فرمان‌ها:

</div>

```
echo 'veli://…' | veli-node router set --from -
uci set veli.main.enabled=1
uci commit veli
/etc/init.d/veli restart
```

<div dir="rtl">

این صفحه به زبان LuCI است. برای اینکه زبان را خودتان انتخاب کنید، <code dir="ltr">--lang en</code>، `ru`، `zh-cn` یا `ar` را اضافه کنید:

</div>

```
wget -O- https://velivpn.com/routers/install.sh | sh -s -- --lang en
```

<div dir="rtl">

برای به‌روزرسانی Veli فرمان را دوباره اجرا کنید. روش افزودن مخزن و نصب دستی بسته‌ها: [نصب دستی](https://velivpn.com/fa/docs/routers/command/).

## روترهای Keenetic، Netcraze و ASUS

روی این روترها Veli کنار فریم‌ور خود روتر و از طریق Entware نصب می‌شود.

**روترهای Keenetic و Netcraze.** در تنظیمات روتر اجزای «Open Package support» و «Kernel modules for Netfilter» را اضافه کنید. اگر دومی در فهرست نیست، اول «IPv6» را اضافه کنید. سپس Entware را طبق دستور سازنده نصب کنید. برای SSH با حساب Entware وارد شوید: کاربر `root`، پورت 222 و رمز عبور که بلافاصله پس از نصب `keenetic` است. آن را عوض کنید.

**روترهای ASUS.** فریم‌ور Merlin و یک فلش USB لازم دارید. SSH را روشن کنید، وارد شوید، `amtm` را اجرا کنید و `ep` را انتخاب کنید: این کار Entware را نصب می‌کند.

سپس از برنامه نصب کنید، یا در SSH مربوط به Entware:

</div>

```
opkg update
opkg install wget-ssl ca-bundle
wget -O- https://velivpn.com/routers/install.sh | sh
```

<div dir="rtl">

در رابط خود روتر صفحهٔ Veli وجود ندارد: تنظیمات در برنامه است. فرمان‌های `uci` در این صفحه فقط برای OpenWrt هستند.

## روترهای MikroTik

روی این روترها Veli داخل کانتینر اجرا می‌شود و RouterOS همان‌طور که هست می‌ماند. نصب دستی است: ایمیج، دو اسکریپت و سه فرمان در [راهنما](https://velivpn.com/fa/docs/routers/) هستند. RouterOS 7.21.2 یا جدیدتر روی ARM، ARM64 یا x86 لازم دارید. مدل‌های hEX، hEX Refresh، hAP lite و hAP ac lite مناسب نیستند.

## چه کسی از Veli بگذرد

از ابتدا کل خانه. برای اینکه فقط بعضی دستگاه‌ها از Veli بگذرند، آن‌ها را در صفحهٔ روتر در برنامه انتخاب کنید، یا با فرمان‌ها:

</div>

```
uci set veli.main.devices=only              # all, only یا except
uci add_list veli.main.device=192.168.1.20
uci commit veli
/etc/init.d/veli restart
```

<div dir="rtl">

در تنظیمات DHCP روتر به این دستگاه‌ها نشانی ثابت بدهید.

سایت‌های کشور خودتان می‌توانند مستقیم بروند تا بانک‌ها و سرویس‌های داخلی مثل همیشه باز شوند. گزینهٔ آن در صفحهٔ روتر در برنامه و در صفحهٔ Veli در LuCI است.

خوب است بدانید:

- تا وقتی Veli سرور را عوض می‌کند، خانه بیرون از آن به اینترنت نمی‌رود
- تا وقتی Veli کار می‌کند، IPv6 در خانه خاموش است، وگرنه دستگاه‌ها می‌توانستند آن را دور بزنند
- اگر اشتراک تمام شود، خانه تا تمدید آن مستقیم به اینترنت می‌رود
- شب‌ها Veli خودش را به‌روز می‌کند

## فرمان‌های مفید

</div>

```
veli-node router status      # با چه چیزی وصل است، سرورها و مدت
logread | grep veli          # الان چه کار می‌کند
/etc/init.d/veli stop        # توقف، روتر مثل قبل به اینترنت می‌رود
/etc/init.d/veli restart
veli-node router forget      # پاک کردن لینک از روتر
```

<div dir="rtl">

## اگر کار نکرد

| چه می‌بینید | چه کار کنید |
|---|---|
| برنامه وارد روتر نمی‌شود | نشانی همان نشانی صفحهٔ روتر است. کامپیوتر باید در شبکهٔ آن باشد. اگر هرگز رمز عبوری تعیین نشده، کادر را خالی بگذارید |
| `opkg` یا `apk` از امضا ایراد می‌گیرد | فرمان نصب را دوباره اجرا کنید: کلید ما را اضافه می‌کند |
| بعد از روشن کردن اینترنت نیست | ساعت روتر را بررسی کنید. تا وقتی سرور زمان جواب ندهد، Veli منتظر می‌ماند. سپس `logread \| grep veli` را بخوانید |
| اینترنت چند ثانیه قطع شد | روتر به سرور دیگری رفت |
| روتر به velivpn.com دسترسی ندارد | از برنامه نصب کنید: فایل‌ها را خودش می‌آورد |

بیشتر: [اگر مشکلی هست](https://velivpn.com/fa/docs/routers/trouble/)

## حذف

روتر را به حالت قبل برمی‌گرداند و لینک و کلیدها را پاک می‌کند:

</div>

```
wget -O- https://velivpn.com/routers/install.sh | sh -s -- remove
```

<div dir="rtl">

## پرسش و گزارش خطا

یک [issue در velivpn/veli](https://github.com/velivpn/veli/issues) باز کنید و مدل روتر و نسخهٔ فریم‌ور آن را بنویسید. لطفاً لینک‌ها و کلیدهای خود را منتشر نکنید.

بسته‌ها روی velivpn.com هستند و امضا شده‌اند: روتر خودش امضا را بررسی می‌کند. کد فعلاً خصوصی است. این مخزن برای لینک‌های دانلود و راهنماست.

[شرایط](https://velivpn.com/fa/terms/) · [حریم خصوصی](https://velivpn.com/fa/privacy/)

</div>
