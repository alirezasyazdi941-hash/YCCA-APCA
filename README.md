# Ycc-AI — Nononick AI Widget

آیکون شناور + چت هوشمند که مدل Qwen را داخل مرورگر بازدیدکننده اجرا می‌کند (WebGPU، با WASM به‌عنوان جایگزین).
کد روی GitHub Pages است؛ **مدل روی گیت‌هاب نیست** و از Hugging Face (یا میرور خودت) دانلود و در Cache مرورگر ذخیره می‌شود.

## کد نصب در هر سایت

```html
<script src="https://alirezasyazdi941-hash.github.io/Ycc-AI/widget.js"
        data-lang="fa" data-title="Nononick AI"></script>
```
(اگر نام کاربری یا ریپو فرق دارد، آدرس را عوض کن.)

## فایل‌ها (ساختار تخت، بدون پوشه)

| فایل | کار |
|---|---|
| `widget.js` | آیکون شناور و پنل چت؛ تنها فایلی که در سایت‌ها لود می‌شود |
| `engine.html` + `bridge.js` | موتور پنهان (iframe) شامل YCCA، حافظه و مدل Qwen |
| `index.html` | کنسول کامل YCCA (همان اپ قبلی) |
| `demo.html` | صفحهٔ تست ویجت |
| `icon.svg` | آیکون گوی آبی |
| `index-*.js`, `index-*.css`, `transformers.web-*.js`, `ort-wasm-*.wasm.part1/.part2` | بیلد اپ و Transformers.js/ONNX Runtime |
| بقیه (`*.html`, `*.md`, `*.json`) | مستندات و دادهٔ دانش |

## تنظیمات اختیاری (attribute روی تگ script)

| attribute | مقدار | توضیح |
|---|---|---|
| `data-lang` | `fa` / `en` | زبان رابط (پیش‌فرض `fa`) |
| `data-title` | متن | عنوان پنل |
| `data-position` | `right` / `left` | جای آیکون |
| `data-model` | `onnx-community/Qwen2.5-0.5B-Instruct` (پیش‌فرض) یا `onnx-community/Qwen2.5-1.5B-Instruct` | مدل؛ 1.5B قوی‌تر ولی سنگین‌تر (حدود ۱ گیگابایت+) و برای موبایل پرریسک است |
| `data-model-host` | مثلاً `https://hf-mirror.example/` | میرور سازگار با Hugging Face، اگر دسترسی مستقیم نبود |
| `data-autoload` | `true` | بدون دکمه، مدل خودکار لود شود |
| `data-mode` | `local` / `server` / `lite` | `lite` فقط دانش داخلی، بدون مدل |
| `data-icon` | آدرس تصویر | آیکون دلخواه |
| `data-engine` | آدرس `engine.html` | اگر engine جای دیگری میزبانی شده |

## انتشار

1. ریپوی `Ycc-AI` را بساز و همهٔ فایل‌های این پوشه را در ریشه بگذار (حتماً `.nojekyll` هم باشد).
2. Settings → Pages → Branch: `main` / root.
3. بعد از چند دقیقه `https://USER.github.io/Ycc-AI/demo.html` را باز کن و تست کن.

**آپلود از سایت GitHub:** فایل wasm به دو تکهٔ `.part1` و `.part2` (هر کدام حدود ۱۳ مگابایت) تقسیم شده تا زیر حد ۲۵ مگابایت بماند. هر دو را حتماً آپلود کن؛ اسکریپت موقع اجرا آن‌ها را به هم می‌چسباند. فایل `.nojekyll` لازم نیست.

## نکته‌های فنی

- ویجت یک iframe پنهان از `engine.html` می‌سازد و با `postMessage` صحبت می‌کند؛ به‌خاطر ایزوله بودن، با React/Vue سایت میزبان تداخلی ندارد.
- مرورگرهای جدید حافظهٔ ذخیره‌شده را برای هر سایت میزبان جدا نگه می‌دارند، پس مدل روی هر دامنه یک‌بار دانلود می‌شود.
- وزن مدل آموزش داده نمی‌شود. بهبود کیفیت از راه دانش، حافظه و بازخورد ✓/✕ در YCCA انجام می‌شود. برای ارتقای واقعی وزن‌ها باید LoRA را روی Colab/Kaggle فاین‌تیون کنی، به ONNX کوانتایز تبدیل کنی و در `data-model-host` یا Hugging Face خودت بگذاری.
