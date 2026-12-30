<div align="center" dir="rtl">

# 🎵 ربات مینی‌اپ گپ‌موزیک

### ربات موزیک تلگرام + پلیر مینی‌اپ (نسخهٔ Node.js) — آرشیو آنلاین موسیقی

**نسل دوم — اولین نسخهٔ Node.js** · نسخهٔ 2.0.0

[![پلیر زنده](https://img.shields.io/badge/🌐_پلیر_زنده-gapmusic.mohammadcore.ir-7c3aed?style=for-the-badge)](https://gapmusic.mohammadcore.ir)
[![ربات تلگرام](https://img.shields.io/badge/🤖_ربات_تلگرام-@spotigap__bot-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/spotigap_bot)
[![اپ اندروید](https://img.shields.io/badge/📱_اپ_اندروید-NYC_Player-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/NYCDevM/NYC-Player)

**[English](README.md)** · [پلیر زنده](https://gapmusic.mohammadcore.ir) · [ربات تلگرام](https://t.me/spotigap_bot) · [NYC Player اندروید](https://github.com/NYCDevM/NYC-Player)

</div>

<div dir="rtl">

## ✨ دربارهٔ پروژه

بخشی از پلتفرم **گپ‌موزیک** — ربات موزیک تلگرام و پلیر مینی‌اپ با آرشیوی اختصاصی از **بیش از ۱۴٬۰۰۰ آهنگ** که هر روز بزرگ‌تر می‌شه. جستجو کن، آنلاین گوش بده، علاقه‌مندی بساز و دانلود کن، مستقیم داخل تلگرام.

> ℹ️ این نسل قدیمی‌تر پروژه‌ست و برای مرجع عمومی مونده. نسخهٔ فعلی و زنده: [Site-GapMusic](https://github.com/NYCDevM/Site-GapMusic).

## 🚀 امکانات

- 🔎 جستجوی فوری در آرشیو (عنوان انگلیسی و فارسی)
- 🆕 جدیدترین‌ها و 🏆 پربازدیدترین‌ها، 🎲 آهنگ شانسی
- ❤️ علاقه‌مندی‌های شخصی، 📩 درخواست آهنگ
- ▶️ پخش آنلاین با جابه‌جایی در آهنگ و کاور
- ⬇️ دانلود / ارسال به تلگرام با یک کلیک
- 🗄️ کوئری سریع آرشیو با `better-sqlite3`
- 🛠️ دستورات ادمین: `/admin`، `/del`، `/export_db`

## 🧬 سیر تکامل پروژه

| نسل | ریپو | تکنولوژی |
|---|---|---|
| ۱ | [Music-bot-in-Telegram](https://github.com/NYCDevM/Music-bot-in-Telegram) | پایتون + FastAPI |
| ۲ | [mini-app-music-bot](https://github.com/NYCDevM/mini-app-music-bot) | Node.js + better-sqlite3 |
| ۳ | [mini-app-music-bot-vol.2](https://github.com/NYCDevM/mini-app-music-bot-vol.2) | Node.js، Neo-Tokyo + متن آهنگ |
| ۴ (فعلی) | [Site-GapMusic](https://github.com/NYCDevM/Site-GapMusic) | Node.js، زنده روی gapmusic.mohammadcore.ir |
| 📱 اندروید | [NYC Player](https://github.com/NYCDevM/NYC-Player) | Kotlin + Jetpack Compose |

## ⚙️ اجرا روی سیستم خودت

</div>

```bash
git clone https://github.com/NYCDevM/mini-app-music-bot.git
cd mini-app-music-bot
npm install
cp .env.example .env   # fill in BOT_TOKEN
npm start
```

<div dir="rtl">

متغیرهای محیطی (`.env` — فقط مقدار نمونه؛ رمز واقعی رو هیچ‌وقت کامیت نکن):

</div>

```env
BOT_TOKEN=your_telegram_bot_token
MINI_APP_URL=https://your-domain.example
PORT=8080
```

<div dir="rtl">

> ⚠️ **نکتهٔ امنیتی:** توکن رو توی `.env` یا مدیریت رمز هاست نگه دار و هر توکن لو‌رفته‌ای رو توی BotFather ریووک کن.

## 👤 سازنده

ساختهٔ **[محمد](https://github.com/NYCDevM)** — دانشجوی مهندسی کامپیوتر و توسعه‌دهندهٔ ربات‌های تلگرام.

- 🌐 پلیر زنده: [gapmusic.mohammadcore.ir](https://gapmusic.mohammadcore.ir)
- 🤖 ربات: [@spotigap_bot](https://t.me/spotigap_bot)
- 📱 اپ اندروید: [NYC Player](https://github.com/NYCDevM/NYC-Player)

---

<div align="center">

**GapMusic** — آرشیو موزیکت، داخل تلگرام 🎧

</div>

</div>
