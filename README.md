# مكتبة secrets للغة APL

كلمات عربية إضافية للغة APL (secrets).

## التثبيت

```
عمار مكتبة تحميل secrets
```

أو من داخل مشروعك:

```apl
استورد secrets
```

## الاستخدام

المكتبة مكتوبة بـ Python القياسي بس، مفيش أي حزمة خارجية.

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `سر_سداسي` | `secrets.token_hex` | دالة |
| `سر_آمن_لرابط` | `secrets.token_urlsafe` | دالة |
| `سر_بايتات` | `secrets.token_bytes` | دالة |
| `سر_حددي` | `secrets.token_int` | دالة |
| `سر_في_مجال` | `_apl_secret_int` | دالة |
| `اختر_عشوائي` | `secrets.choice` | دالة |
| `مقارنة_آمنة` | `secrets.compare_digest` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `secrets_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

PSF-2.0. المكتبة دي مكتوبة لـ APL، وAPL نفسها مبنية على Python ومرخّصة بنفس رخصة Python.
