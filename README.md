# MC Voucher — OTA Updates Repository

مستودع التحديثات الهوائية (OTA) الرسمي لتطبيق **موزّعي الكروت (MC Voucher)** على نظام أندرويد.

Official Over-The-Air (OTA) distribution repository for the **MC Voucher** Android application.

---

## هيكل المستودع | Repository Structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── ota/
    ├── version.json      # بيانات الإصدار الحالي لمدقق التحديثات داخل التطبيق
    └── CHANGELOG.md      # سجل التحديثات والميزات باللغة العربية
```

- **`ota/version.json`**: يقرأه التطبيق مباشرة عبر:
  `https://raw.githubusercontent.com/escalez/my-app-updates/main/ota/version.json`
- **`ota/CHANGELOG.md`**: سجل التغييرات التفصيلي لكل إصدار.
- **GitHub Releases**: يستضيف ملف التثبيت `app-release.apk` على الرابط الثابت:
  `https://github.com/escalez/my-app-updates/releases/latest/download/app-release.apk`

---

## حقول `ota/version.json` | Manifest Schema

| Field | Type | Description |
| --- | --- | --- |
| `versionCode` | `number` | رقم الإصدار الداخلي (يجب أن يطابق `versionCode` في التطبيق) |
| `versionName` | `string` | اسم الإصدار الظاهر للمستخدم (مثل `"1.0.0"`) |
| `apkUrl` | `string` | رابط تحميل ملف APK المباشر من أحدث Release |
| `changelog` | `string` | ملخص التحديث الظاهر في نافذة التحديث داخل التطبيق |
| `forceUpdate` | `boolean` | تفعيل التحديث الإجباري (`true` / `false`) |

---

## آلية نشر إصدار جديد | Publishing a New Release

1. بناء ملف `app-release.apk` الموقّع بالإصدار الجديد (`versionCode` و `versionName` محدثين).
2. تحديث `ota/CHANGELOG.md` بملاحظات الإصدار الجديد.
3. تحديث `ota/version.json` بالقيم الجديدة ودفع التغييرات إلى فرع `main`.
4. إنشاء **GitHub Release** جديد بالوسم المطابق للإصدار (مثلاً `v1.0.0`) وإرفاق ملف `app-release.apk` باسمه الدقيق `app-release.apk`.
