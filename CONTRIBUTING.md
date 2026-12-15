<div align="center">

# Contributing · المساهمة

[English](#english) · [العربية](#arabic)

</div>

---

<a id="english"></a>

## English

Thank you for helping improve ZLM Software apps.

### What you can contribute
| Repository | Bug reports and ideas | Code (pull requests) |
|---|---|---|
| [ZLM Media Downloader](https://github.com/z3yim/ZLM-Media-Downloader) (MIT, source code) | ✅ Issues | ✅ Pull requests |
| [ZLM Photo AI](https://github.com/z3yim/ZLM-Photo-AI) (releases only) | ✅ Issues | ❌ The source code is not published |
| [ZLM Audio Studio AI](https://github.com/z3yim/ZLM-Audio-Studio-AI) (releases only) | ✅ Issues | ❌ The source code is not published |

Security problems are never reported in issues or pull requests: see the
[security policy](https://github.com/z3yim/.github/blob/main/SECURITY.md).

### Pull requests (Media Downloader)
1. Open an issue first for anything larger than a small fix, so we can agree on the approach.
2. Keep each pull request to one change. Build the solution and run the tests in `tests/`.
3. Keep the app's rules:
   - no telemetry, no uploading of user files, and no new network access without discussion;
   - external programs are started with an argument list, never through a shell command line;
   - files are deleted only inside approved folders, never through links or junctions;
   - English and Arabic (right-to-left) text for every new string in the interface.
4. Never commit passwords, API keys, tokens, certificates, signing keys or `.env` files.
5. By contributing you agree that your contribution is licensed under the repository's MIT licence.

Releases, installers and update signatures are made only by the maintainer; pull requests do not change them.

---

<div dir="rtl" lang="ar">

<a id="arabic"></a>

## العربية

شكرًا لمساعدتك في تحسين تطبيقات ZLM Software.

### ما يمكنك المساهمة به
| المستودع | البلاغات والأفكار | الكود (Pull Requests) |
|---|---|---|
| ZLM Media Downloader (ترخيص MIT، الكود منشور) | ✅ عبر Issues | ✅ عبر Pull Requests |
| ZLM Photo AI (إصدارات فقط) | ✅ عبر Issues | ❌ الكود غير منشور |
| ZLM Audio Studio AI (إصدارات فقط) | ✅ عبر Issues | ❌ الكود غير منشور |

لا تُرسل المشكلات الأمنية في Issues ولا في Pull Requests، بل راجع [سياسة الأمان](https://github.com/z3yim/.github/blob/main/SECURITY.md).

### طلبات الدمج (Media Downloader)
1. افتح Issue أولًا لأي تغيير أكبر من إصلاح صغير، لنتفق على الطريقة.
2. اجعل كل طلب دمج لتغيير واحد، وابنِ المشروع وشغّل الاختبارات في مجلد `tests/`.
3. التزم بقواعد التطبيق:
   - لا قياس استخدام، ولا رفع لملفات المستخدم، ولا اتصال جديد بالإنترنت دون نقاش؛
   - تُشغَّل البرامج الخارجية بقائمة وسائط، وليس عبر سطر أوامر Shell؛
   - لا يُحذف أي ملف إلا داخل مجلدات معتمدة، ودون تتبّع الروابط الرمزية أو نقاط الربط (Junctions)؛
   - نص عربي (من اليمين إلى اليسار) وإنجليزي لكل نص جديد في الواجهة.
4. لا ترفع أبدًا كلمات مرور أو مفاتيح API أو رموز دخول أو شهادات أو مفاتيح توقيع أو ملفات `.env`.
5. بمساهمتك توافق على أن مساهمتك مرخّصة بترخيص MIT الخاص بالمستودع.

الإصدارات والمثبتات وتواقيع التحديث يصدرها المشرف وحده، ولا تغيّرها طلبات الدمج.

</div>
