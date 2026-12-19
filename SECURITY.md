<div align="center">

# 🛡️ ZLM Software Security Policy

**One policy for every published ZLM Software app.** · **سياسة أمان واحدة لكل تطبيقات ZLM Software المنشورة.**

[English](#english) · [العربية](#arabic)

</div>

---

<a id="english"></a>

## English

### Scope
This policy covers the ZLM Software apps published on GitHub and the repositories that ship them:

| App | Repository | Latest release |
|---|---|---|
| ZLM Media Downloader | [z3yim/ZLM-Media-Downloader](https://github.com/z3yim/ZLM-Media-Downloader) | [![Latest](https://img.shields.io/github/v/release/z3yim/ZLM-Media-Downloader?style=flat-square&label=&color=0E7C86)](https://github.com/z3yim/ZLM-Media-Downloader/releases/latest) |
| ZLM Photo AI | [z3yim/ZLM-Photo-AI](https://github.com/z3yim/ZLM-Photo-AI) | [![Latest](https://img.shields.io/github/v/release/z3yim/ZLM-Photo-AI?style=flat-square&label=&color=0E7C86)](https://github.com/z3yim/ZLM-Photo-AI/releases/latest) |
| ZLM Audio Studio AI | [z3yim/ZLM-Audio-Studio-AI](https://github.com/z3yim/ZLM-Audio-Studio-AI) | [![Latest](https://img.shields.io/github/v/release/z3yim/ZLM-Audio-Studio-AI?style=flat-square&label=&color=0E7C86)](https://github.com/z3yim/ZLM-Audio-Studio-AI/releases/latest) |
| ZLM Clean Pro (Microsoft Store) | [z3yim/ZLM-Clean-Pro](https://github.com/z3yim/ZLM-Clean-Pro) | [![Latest](https://img.shields.io/github/v/release/z3yim/ZLM-Clean-Pro?style=flat-square&label=&color=0E7C86)](https://github.com/z3yim/ZLM-Clean-Pro/releases/latest) |
| MP3zero | [z3yim/MP3zero](https://github.com/z3yim/MP3zero) | [![Latest](https://img.shields.io/github/v/release/z3yim/MP3zero?style=flat-square&label=&color=0E7C86)](https://github.com/z3yim/MP3zero/releases/latest) |
| ZLM Converter | [z3yim/ZLM-Converter](https://github.com/z3yim/ZLM-Converter) | [![Latest](https://img.shields.io/github/v/release/z3yim/ZLM-Converter?style=flat-square&label=&color=0E7C86)](https://github.com/z3yim/ZLM-Converter/releases/latest) |

A repository without its own `SECURITY.md` uses this file. Future ZLM apps published on GitHub join this table.

### Supported versions
| Version | Security fixes |
|---|---|
| The **latest release** of each app (badges above) | ✅ Supported |
| Any older release | ❌ Not supported: update to the latest release |

- Security fixes ship only as a new release. Older releases are not patched.
- Older releases stay on GitHub for transparency, for the licence source archives some of them carry, and for the
  in-app "Restore previous version". Each one has a warning at the top that links to the latest release.
- **Before signed updates:** Media Downloader 1.1.2 and older, Photo AI 0.5.2 and older and Audio Studio AI 0.6.1 and
  older check updates with SHA-256 only. Update once to a signed release; from then on every update is checked with the
  publisher signature as well.

### Reporting a vulnerability
**Report privately. Do not open a public issue, discussion or pull request for a security problem.**

1. Open the app's repository, then **Security › Report a vulnerability**
   (for example, [Media Downloader](https://github.com/z3yim/ZLM-Media-Downloader/security/advisories/new),
   [Photo AI](https://github.com/z3yim/ZLM-Photo-AI/security/advisories/new),
   [Audio Studio AI](https://github.com/z3yim/ZLM-Audio-Studio-AI/security/advisories/new)).
2. Include:
   - the app name and version, and your Windows version;
   - what is affected and the possible impact;
   - steps to reproduce, or a small proof of concept;
   - screenshots or logs, with personal data removed.
3. Do not include passwords, API keys, tokens or other people's personal data.

**What happens next**

The times below are estimated targets, not guaranteed commitments.

| Step | Estimated target |
|---|---|
| First reply | About 7 days |
| Assessment and a fix plan | About 30 days |
| Fix released | As soon as it is ready, as a new signed release |
| Public advisory | After the fix is released, through GitHub Security Advisories, with credit if you want it |

Please give us up to 90 days (also an estimate) to release a fix before you publish details. ZLM Software is a small team, so we will tell
you if a fix needs longer.

### In scope
- The published apps and their installers and update checks.
- Signature and checksum checks, and downloads of engines and AI models made by the apps.
- Anything that could run code, delete or expose user files, or install a file that was not published by ZLM Software.

### Out of scope
- Third-party engines and models themselves (FFmpeg, yt-dlp, Deno, PyTorch, ONNX Runtime and others): please report
  those to their projects. Tell us if the way a ZLM app *uses* them is unsafe.
- Modified or repackaged installers, or files downloaded from anywhere other than the official release pages.
- Findings that need an already compromised PC or administrator access to it.
- Denial of service against GitHub, spam, or social engineering.

### Good-faith research
We will not take action against research that follows this policy: test only on your own PC and accounts, do not access
other people's data, do not degrade any service, and give us time to fix before you publish.

<a id="verify"></a>

### How updates are protected
Every update to Media Downloader 1.1.3+, Photo AI 0.5.3+, Audio Studio AI 0.6.2+, MP3zero 2.0.0+ and ZLM Converter 1.0.0+ passes these checks before it is
installed:

| Check | What it means |
|---|---|
| **HTTPS from GitHub** | The app finds the update only on the official repository's latest release. |
| **SHA-256** | The downloaded file must match the checksum GitHub publishes for that release asset. |
| **Publisher signature** | A detached `.zlmsig` signature (ECDSA P-256 with SHA-256) made with the ZLM Software key. The private key is never on GitHub, so an attacker who could change a release still cannot sign a file. |
| **Bound to the app and version** | The signed message is `ZLM-UPDATE-V1|<app id>|<version>|<sha256>`, so a signature cannot be reused for another app or version. |
| **No downgrade** | An update with a lower version is refused. |
| **Kept data** | Settings, engines and models are kept. If any check fails, nothing is installed. |

Releases are published with GitHub **Immutable Releases**: once published, their files cannot be replaced.
The installers are not Authenticode code-signed yet, so Windows SmartScreen may warn on first run. Do not disable your
antivirus or SmartScreen; check the file as shown below instead.

### Check a download yourself
**1. SHA-256.** Compare the result with the `.sha256` file or `SHA256SUMS.txt` in the same release, and with the
checksum GitHub shows next to the file:
```powershell
Get-FileHash .\<file> -Algorithm SHA256
```

**2. Publisher signature (optional).** Download `<file>.zlmsig` from the same release into the same folder, then run
this in Windows PowerShell. Set the app id (`ZLM.MediaDownloader`, `ZLM.PhotoAI`, `ZLM.AudioStudioAI` or `ZLM.Converter`) and the
release version without the `v` (for example `1.1.3`):
```powershell
$File = '.\<file>'; $AppId = 'ZLM.MediaDownloader'; $Version = '1.1.3'
$pub = [Convert]::FromBase64String('e3PUrAynwTsU4ffAL3sBoVvTvYRRFgzrFsgZSAX/k/KfpdqjpjNBLl0/EiZ43xTg3oLhTAta89A9uDoDRP0dUA==')
$sha = (Get-FileHash $File -Algorithm SHA256).Hash.ToLower()
$keyId, $sig = (Get-Content "$File.zlmsig" -Raw).Trim() -split '\s+'
$p = New-Object Security.Cryptography.ECParameters
$p.Curve = [Security.Cryptography.ECCurve+NamedCurves]::nistP256
$q = New-Object Security.Cryptography.ECPoint; $q.X = $pub[0..31]; $q.Y = $pub[32..63]; $p.Q = $q
$ec = [Security.Cryptography.ECDsa]::Create($p)
$msg = [Text.Encoding]::UTF8.GetBytes("ZLM-UPDATE-V1|$AppId|$Version|$sha")
"$keyId signature valid: " + $ec.VerifyData($msg, [Convert]::FromBase64String($sig), [Security.Cryptography.HashAlgorithmName]::SHA256)
```
`True` means the file was signed by ZLM Software for that app and version. The current key id is `zlm-update-2026-01`.
If the key ever changes, the release notes and this page will say so.

### Privacy
The apps process files locally, send no telemetry and upload no user files. The network is used for update checks and
for downloads that you confirm.

### Official downloads only
Download these apps only from the **Releases** pages of the repositories above. Copies on other download sites are not
published by ZLM Software and are not covered by this policy.

---

<div dir="rtl" lang="ar">

<a id="arabic"></a>

## العربية

### النطاق
تشمل هذه السياسة تطبيقات ZLM Software المنشورة على GitHub ومستودعات إصداراتها:

| التطبيق | المستودع |
|---|---|
| ZLM Media Downloader | [z3yim/ZLM-Media-Downloader](https://github.com/z3yim/ZLM-Media-Downloader) |
| ZLM Photo AI | [z3yim/ZLM-Photo-AI](https://github.com/z3yim/ZLM-Photo-AI) |
| ZLM Audio Studio AI | [z3yim/ZLM-Audio-Studio-AI](https://github.com/z3yim/ZLM-Audio-Studio-AI) |
| ZLM Clean Pro (متجر Microsoft) | [z3yim/ZLM-Clean-Pro](https://github.com/z3yim/ZLM-Clean-Pro) |
| MP3zero | [z3yim/MP3zero](https://github.com/z3yim/MP3zero) |
| ZLM Converter | [z3yim/ZLM-Converter](https://github.com/z3yim/ZLM-Converter) |

أي مستودع ليس فيه ملف `SECURITY.md` خاص به يعتمد هذا الملف، وتنضم تطبيقات ZLM المستقبلية المنشورة إلى هذا الجدول.

### الإصدارات المدعومة
| الإصدار | الإصلاحات الأمنية |
|---|---|
| **أحدث إصدار** من كل تطبيق | ✅ مدعوم |
| أي إصدار أقدم | ❌ غير مدعوم، يُرجى التحديث إلى أحدث إصدار |

- تصدر الإصلاحات الأمنية في إصدار جديد فقط، ولا تُعدَّل الإصدارات القديمة.
- تبقى الإصدارات القديمة على GitHub للشفافية، ولأرشيفات المصدر المرخّصة المرفقة ببعضها، ولميزة «استعادة الإصدار السابق» داخل التطبيق. وفي أعلى كل منها تحذير برابط إلى أحدث إصدار.
- **قبل التحديثات الموقّعة:** يتحقق Media Downloader 1.1.2 وما قبله، وPhoto AI 0.5.2 وما قبله، وAudio Studio AI 0.6.1 وما قبله من التحديثات ببصمة SHA-256 فقط. حدّث مرة واحدة إلى إصدار موقّع، وبعدها يُفحص كل تحديث بتوقيع الناشر أيضًا.

### الإبلاغ عن ثغرة
**أبلغ بشكل خاص. لا تفتح Issue أو نقاشًا أو Pull Request عامًا لأي مشكلة أمنية.**

1. افتح مستودع التطبيق ثم **Security › Report a vulnerability**.
2. اذكر:
   - اسم التطبيق وإصداره، وإصدار Windows؛
   - ما المتأثر وما الأثر المحتمل؛
   - خطوات إعادة المشكلة، أو مثالًا صغيرًا يثبتها؛
   - لقطات شاشة أو سجلات بعد حذف البيانات الشخصية منها.
3. لا تكتب كلمات مرور ولا مفاتيح API ولا رموز دخول ولا بيانات شخصية لغيرك.

**ما يحدث بعد البلاغ**

المدد التالية أهداف تقديرية وليست التزامات زمنية مضمونة.

| الخطوة | الهدف التقديري |
|---|---|
| أول رد | نحو 7 أيام |
| التقييم وخطة الإصلاح | نحو 30 يومًا |
| نشر الإصلاح | فور جاهزيته، في إصدار جديد موقّع |
| الإعلان العام | بعد نشر الإصلاح، عبر GitHub Security Advisories، مع ذكر اسمك إن رغبت |

نرجو منحنا حتى 90 يومًا تقريبًا لنشر الإصلاح قبل نشر التفاصيل. ZLM Software فريق صغير، وسنخبرك إن احتاج الإصلاح وقتًا أطول.

### ما يشمله البلاغ
- التطبيقات المنشورة ومثبتاتها وفحص تحديثاتها.
- فحص التواقيع والبصمات، وتنزيل المحركات والنماذج من داخل التطبيقات.
- أي خلل قد يشغّل كودًا، أو يحذف ملفات المستخدم أو يكشفها، أو يثبّت ملفًا لم تنشره ZLM Software.

### ما لا يشمله
- المحركات والنماذج الخارجية نفسها (FFmpeg وyt-dlp وDeno وPyTorch وONNX Runtime وغيرها)، فأبلغ عنها مشاريعها. وأخبرنا إن كانت طريقة استخدام تطبيق ZLM لها غير آمنة.
- المثبتات المعدّلة أو المعاد تغليفها، والملفات المنزّلة من غير صفحات الإصدارات الرسمية.
- ما يتطلب جهازًا مخترقًا مسبقًا أو صلاحيات المسؤول عليه.
- تعطيل خدمات GitHub، والرسائل المزعجة، والهندسة الاجتماعية.

### البحث بحسن نية
لن نتخذ أي إجراء ضد بحث يلتزم بهذه السياسة: اختبر على جهازك وحساباتك فقط، ولا تصل إلى بيانات غيرك، ولا تعطّل أي خدمة، وامنحنا وقتًا للإصلاح قبل النشر.

### كيف تُحمى التحديثات
كل تحديث لـ Media Downloader 1.1.3 وما بعده، وPhoto AI 0.5.3 وما بعده، وAudio Studio AI 0.6.2 وما بعده، وMP3zero 2.0.0 وما بعده، وZLM Converter 1.0.0 وما بعده يمر بهذه الفحوص قبل تثبيته:

| الفحص | معناه |
|---|---|
| **HTTPS من GitHub** | لا يبحث التطبيق عن التحديث إلا في أحدث إصدار من المستودع الرسمي. |
| **SHA-256** | يجب أن يطابق الملف المنزّل البصمة التي ينشرها GitHub لذلك الملف. |
| **توقيع الناشر** | توقيع منفصل `.zlmsig` بخوارزمية ECDSA P-256 مع SHA-256 بمفتاح ZLM Software. المفتاح الخاص ليس على GitHub إطلاقًا، فمن يستطيع تغيير إصدار لا يستطيع توقيع ملف. |
| **مرتبط بالتطبيق والإصدار** | الرسالة الموقّعة هي `ZLM-UPDATE-V1|<معرّف التطبيق>|<الإصدار>|<البصمة>`، فلا يصلح التوقيع لتطبيق آخر أو إصدار آخر. |
| **منع الرجوع لإصدار أقدم** | يُرفض أي تحديث برقم إصدار أقل. |
| **حفظ البيانات** | تبقى الإعدادات والمحركات والنماذج، وإذا فشل أي فحص فلا يُثبَّت شيء. |

تُنشر الإصدارات بخاصية **Immutable Releases** في GitHub، فلا يمكن استبدال ملفاتها بعد النشر. المثبتات غير موقّعة بشهادة Authenticode حتى الآن، فقد يظهر تحذير SmartScreen عند أول تشغيل. لا تعطّل برنامج الحماية ولا SmartScreen، وتحقق من الملف بدلًا من ذلك.

### تحقق من الملف بنفسك
**1. البصمة:** شغّل الأمر التالي وطابق النتيجة مع ملف `.sha256` أو `SHA256SUMS.txt` في الإصدار نفسه، ومع البصمة التي يعرضها GitHub بجانب الملف.

</div>

```powershell
Get-FileHash .\<file> -Algorithm SHA256
```

<div dir="rtl" lang="ar">

**2. توقيع الناشر (اختياري):** نزّل ملف `<file>.zlmsig` من الإصدار نفسه إلى المجلد نفسه، ثم شغّل [أمر التحقق في القسم الإنجليزي](#verify) في Windows PowerShell، بعد ضبط معرّف التطبيق (`ZLM.MediaDownloader` أو `ZLM.PhotoAI` أو `ZLM.AudioStudioAI` أو `ZLM.Converter`) ورقم الإصدار بدون `v`، مثل `1.1.3`. النتيجة `True` تعني أن ZLM Software وقّعت الملف لهذا التطبيق وهذا الإصدار. معرّف المفتاح الحالي `zlm-update-2026-01`، وإذا تغيّر المفتاح يومًا فستذكر ذلك ملاحظات الإصدار وهذه الصفحة.

### الخصوصية
تعالج التطبيقات الملفات على جهازك، ولا ترسل بيانات استخدام، ولا ترفع ملفاتك. ويُستخدم الإنترنت للتحقق من التحديثات وللتنزيلات التي توافق عليها.

### التنزيل من المصدر الرسمي فقط
نزّل هذه التطبيقات من صفحات **Releases** في المستودعات أعلاه فقط. النسخ الموجودة على مواقع تنزيل أخرى لم تنشرها ZLM Software ولا تشملها هذه السياسة.

</div>

---

<div align="center"><sub>ZLM Software · <a href="https://github.com/z3yim/.github/blob/main/SUPPORT.md">Support · الدعم</a> · <a href="https://github.com/z3yim/.github/blob/main/CONTRIBUTING.md">Contributing · المساهمة</a></sub></div>
