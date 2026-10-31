# jz — دليل عميل سطر الأوامر

`jz` هو عميل سطر الأوامر الرسمي لشبكة جنزير: ملف تنفيذي أصلي واحد (لينكس وويندوز؛ لا حاجة إلى جافا) أو ملف jar لأي بيئة JVM 17 فما فوق. يقرأ السلسلة، ويتابعها مباشرة، ويحتفظ بمحفظة **مشفّرة** على جهازك، ويرسل المعاملات، ويدير العقدة. مفتوح المصدر برخصة Apache-2.0 (https://github.com/janzeerOrg/janzeer-cli) ومبني على حزمة Kotlin الرسمية، فكل ما يوقّعه مطابق بايتًا ببايت لما توقّعه أي حزمة أخرى من حزم جنزير.

**غير وصائي.** أسرار المحفظة تبقى في ملفات مشفّرة على حاسوبك فقط (PBKDF2-HMAC-SHA256 بـ 250,000 دورة و AES-256-GCM، وهو تنسيق الخزنة نفسه في حزم التطوير). تستلم العقدة معاملات موقَّعة، ولا تستلم مفتاحًا أبدًا.

## 1. التثبيت والتحقق

نزّل الملف المناسب لمنصّتك من صفحة الإصدارات (https://github.com/janzeerOrg/janzeer-cli/releases) أو من https://downloads.janzeer.org/cli/. لكل إصدار ملف `SHA256SUMS` موقَّع بمفتاح minisign الخاص بالمشروع، وهو المفتاح نفسه الذي توقَّع به إصدارات العقدة:

```
RWQBrkWzg4V5n5wUBa9GNPpa95Z7WFT2EY5QrabMv/DP+KG+gJsPIgdr
```

```bash
minisign -Vm SHA256SUMS -P RWQBrkWzg4V5n5wUBa9GNPpa95Z7WFT2EY5QrabMv/DP+KG+gJsPIgdr
sha256sum -c SHA256SUMS --ignore-missing
tar xzf jz-<version>-linux-x64.tar.gz
sudo install -m 755 jz-<version>-linux-x64/jz /usr/local/bin/jz
jz completion bash > ~/.local/share/bash-completion/completions/jz      # أو zsh أو fish
```

| المنصّة | الملف |
|---|---|
| لينكس x86-64 | `jz-<v>-linux-x64.tar.gz` (glibc 2.34 فما فوق)؛ آرتش لينكس: `janzeer-cli-bin-<v>-1-x86_64.pkg.tar.zst` |
| لينكس arm64 (راسبيري باي واللوحات المشابهة) | `jz-<v>-linux-arm64.tar.gz` |
| ويندوز x64 | `jz-<v>-windows-x64.zip` |
| ماك | ملف jar (لا يوجد بناء أصلي بعد) |
| أي JVM 17 فما فوق | `jz-<v>.jar` — `java -jar jz-<v>.jar …` |

مشغّلو العقد يحصلون عليه مع العقدة: حزم العقدة بعد الإصدار 0.1.10 تحمل `jz` بجوار الملف التنفيذي `janzeer`.

## 2. الخطوات الأولى

```bash
jz info                       # الشبكة الرئيسية عبر explorer.janzeer.org: الإصدار، ورأس السلسلة، والحقبة، والمدقّقون، والأقران، والمزامنة
jz block tip --txs            # أحدث كتلة ومعاملاتها
jz address 0x… --txs          # الرصيد، والأرقام التسلسلية، والمعاملات المعلّقة، والسجل
jz validators --active        # مجموعة المنتجين الحالية
jz watch blocks               # بثّ مباشر؛ Ctrl-C للتوقف
```

أضف `--json` إلى أي أمر لتحصل على JSON الخام من العقدة، مستندًا واحدًا على المخرج القياسي؛ والأخطاء تخرج على مخرج الأخطاء بصيغة JSON أيضًا. يطبع `jz balance 0x…` و `jz nonce 0x…` قيمة واحدة.

## 3. المحافظ

```bash
jz wallet new                 # عبارة من 12 كلمة تُعرض مرة واحدة؛ تُخزَّن مشفّرة في ~/.config/janzeer/wallets/main.json
jz wallet new --name savings --words 24
jz wallet import --name old --mnemonic "…"      # أو --private-key HEX أو --vault-file blob.json
jz wallet list                # الأسماء والعناوين، بلا كلمة مرور
jz wallet show main --verify  # يفتح الخزنة ويعيد اشتقاق العنوان
jz wallet export main --blob  # كتلة الخزنة الخام التي تفتحها حزم TypeScript و Dart و Python و Kotlin
jz wallet export main --reveal   # يطبع العبارة بعد أن تكتب "reveal"
```

تُطلب كلمة المرور في الطرفية من دون إظهار. تستخدم البرامج النصية `--password-file FILE` أو `JZ_PASSWORD_FILE` (السطر الأول من الملف). لا يوجد خيار `--password` عن قصد: أسطر الأوامر تبقى في سجل الصدفة وقوائم العمليات.

**اكتب العبارة على ورقة.** ملف المحفظة يحمل السرّ المشفّر فقط؛ من دون العبارة ومن دون كلمة المرور لا يمكن استرجاع العملات.

## 4. الإرسال

```bash
jz send 0xRECIPIENT 12.5 --memo "invoice 7" --wait
jz token create --symbol JZX --name "My token" --decimals 2 --mint 100000 --wait
jz token transfer <tokenId> 250 0xRECIPIENT --wait
jz validator register --key <nodeKey> --wait     # يدفع وديعة 2,000 JNZ ولا تُردّ أبدًا
jz validator exit --key <nodeKey>
```

تمرّ كل عملية كتابة بمسار واحد: تُفتح المحفظة → يُقارن معرّف شبكة العقدة بما في ملفك الشخصي → يأتي الرقم التسلسلي من العقدة (أو من `--nonce`) → تأتي الرسوم من تقدير العقدة (الرسوم الثابتة لا تتغيّر؛ ويمكن رفع الحد الأدنى بـ `--fee`) → تبني الحزمة المعاملة وتوقّعها → يُعرض ملخّص → تؤكّد (يتخطّى `--yes` التأكيد) → تُرسل المعاملة → ومع `--wait` ينتظر jz حتى تُثبَّت الكتلة ويطبع ارتفاعها. يتوقف `--dry-run` بعد التوقيع ويطبع نصّ الطلب كما هو. الرقم التسلسلي الذي لم تتوقّعه العقدة يُصحَّح مرة واحدة تلقائيًا ما لم تحدّده أنت بـ `--nonce`.

كميات الرموز أعداد صحيحة من الوحدات الأساسية: مع `--decimals 2` تعني `250` القيمة 2.50.

## 5. إدارة العقدة

```bash
jz --node http://localhost:7019 node status      # الإصدار، والمزامنة، ورأس السلسلة، والأقران، والصحة، وهل يوجد تحديث
jz --profile local node sync                     # رمز الخروج 4 ما دامت العقدة غير متزامنة
jz --profile local node update                   # رمز الخروج 10 عند وجود إصدار أحدث (يشغّل update.sh --check)
jz --profile local node update --run             # ينزّل، ويتحقق من التوقيع، ويبدّل الملف التنفيذي، ويعيد تشغيل الخدمة
jz --profile local node logs -f
```

يحتاج `node update` و `node logs` إلى مجلد تثبيت العقدة: `--node-dir`، أو `JZ_NODE_DIR`، أو `node_dir` في الملف الشخصي، أو مجلد الحزمة الذي يقع فيه `jz` نفسه.

## 6. الملفات الشخصية والإعدادات

يكتب `jz config init` الملف `~/.config/janzeer/jz.toml` (وفي ويندوز `%APPDATA%\janzeer\jz.toml`):

```toml
default_profile = "mainnet"
default_wallet  = "main"

[profiles.mainnet]
node = "https://explorer.janzeer.org"
network_id = "janzeer"

[profiles.local]
node = "http://localhost:7019"
network_id = "janzeer"
node_dir = "/opt/janzeer"
```

اختيار العقدة، والأول يفوز: `--node URL` ← `JZ_NODE` ← `--profile NAME` ← `JZ_PROFILE` ← `default_profile` ← الشبكة الرئيسية. تُرفض عقدة على شبكة غير التي يعلنها الملف الشخصي (رمز الخروج 9). يمكن كتابة الخيارات العامة في أي موضع من السطر.

## 7. رموز الخروج

| الرمز | المعنى |
|---|---|
| 0 | نجاح |
| 1 | خطأ غير متوقع |
| 2 | خطأ في الاستخدام أو إلغاء التأكيد |
| 3 | لا يمكن الوصول إلى العقدة |
| 4 | العقدة مشغولة أو غير جاهزة (حدّ المعدل، أو غير متزامنة، أو الصحة ليست UP) |
| 5 | رفضت العقدة المعاملة |
| 6 | غير موجود |
| 7 | انتهى وقت انتظار النهائية — يواصل `jz tx <hash> --wait` الانتظار |
| 8 | مشكلة في المحفظة (مفقودة، أو كلمة مرور خاطئة، أو لا طرفية للمطالبة) |
| 9 | عدم تطابق الشبكة بين العقدة والملف الشخصي |
| 10 | يوجد تحديث |
| 130 | تمت المقاطعة |

## 8. أدوات المطوّر

```bash
jz key derive --mnemonic "…" [--reveal]          # العنوان والمفاتيح لعبارة ما (اشتقاق جنزير، المسار m/0/0/0)
jz key sign --hash HEX --wallet main             # توقيع RFC-6979 منخفض S بصيغة DER، مرمّز Base64 — تنسيق العقدة
jz key verify --hash HEX --signature B64 --public-key HEX
jz vectors check                                 # يعيد إنتاج متجهات التوافق العامة بالحزمة الموجودة داخل jz
```

تصف صفحة حزم التطوير في دليل المطوّر العمليات نفسها بوصفها نداءات مكتبة.
