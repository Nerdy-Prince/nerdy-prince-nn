# <img src=".github/np/logo.svg" width="44" height="44" align="absmiddle" alt=""> NightyNerd

Give your agent a project and a stopping time. NightyNerd organizes the work into repeated improvement cycles that run overnight.

![NightyNerd — Overnight agent workflows](.github/np/banner.png)

<p align="center">
  <a href="https://github.com/Nerdy-Prince/nerdy-prince-nn/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/Nerdy-Prince/nerdy-prince-nn?style=flat-square&color=b78bff"></a>
  <a href="https://github.com/Nerdy-Prince/nerdy-prince-nn/network/members"><img alt="Forks" src="https://img.shields.io/github/forks/Nerdy-Prince/nerdy-prince-nn?style=flat-square&color=6ee7f0"></a>
  <a href="https://github.com/Nerdy-Prince/nerdy-prince-nn/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/Nerdy-Prince/nerdy-prince-nn?style=flat-square&color=ffd98a"></a>
  <img alt="Type" src="https://img.shields.io/badge/Type-Agent%20Skill-b78bff?style=flat-square">
  <a href="https://github.com/Nerdy-Prince"><img alt="Author" src="https://img.shields.io/badge/by-Nerdy%20Prince-ff8fd0?style=flat-square"></a>
  <a href="https://x.com/Nerdy_Prince1"><img alt="X" src="https://img.shields.io/badge/X-%40Nerdy__Prince1-000000?style=flat-square&logo=x&logoColor=white"></a>
</p>

**Made by [Nerdy Prince](https://github.com/Nerdy-Prince)** · **X: [@Nerdy_Prince1](https://x.com/Nerdy_Prince1)** · **Repo: [nerdy-prince-nn](https://github.com/Nerdy-Prince/nerdy-prince-nn)**

**NN (NightyNerd)** یک اسکیل (Skill) عمومی و مستقل از پروژه برای ایجنت‌های کدنویس است
که یک کمپین ارتقاء طولانی و شبانه را روی **هر پروژه‌ای** اجرا می‌کند: چندین «دور»
پشت‌سرهم کار می‌کند تا به ساعت هدف برسد، پس از هر دور ساعت را چک می‌کند، تست‌ها و
پایداری را تضمین می‌کند و در پایان گزارش جامع می‌دهد.

برخلاف تایمر ساده، NN «تنظیم زنگ و خوابیدن» نیست؛ یک حلقهٔ کاری پیوسته است که
همین حالا شروع می‌شود و تا رسیدن به ساعت هدف دور به دور ادامه می‌دهد.

---

## فارسی

### چه کاری می‌کند؟
- کمپین چنددوری (multi-cycle) روی هر پروژه: کد، وب‌اپ، کتابخانه، اسکریپت، افزونه، مستندات و…
- بررسی سلامت و تست‌های پروژه **قبل از** هر تغییر
- در هر دور: تحقیق → پیاده‌سازی → اعتبارسنجی چندسناریویی → نگه‌داری فقط در صورت نبود پسرفت (no-regression) → اجرای دوبارهٔ تست‌ها
- گزارش کوتاه بعد از هر دور + گزارش نهایی صبحگاهی
- حفظ امنیت پروژه، تغییرات کوچک و برگشت‌پذیر (پشتیبان/کامیت) و ثبت ایده‌های ردشده برای جلوگیری از دوباره‌کاری
- بیدارباش درون‌حلقه‌ای با `schedule` تا نشست وسط شب از دست نرود

### نصب
فایل [`SKILL.md`](./SKILL.md) را در پوشهٔ اسکیل‌های ایجنت خود کپی کنید:

```sh
# Antigravity / Gemini-style config
mkdir -p ~/.gemini/config/skills/NN
cp SKILL.md ~/.gemini/config/skills/NN/SKILL.md

# Claude Code (اختیاری)
mkdir -p ~/.claude/skills/NN
cp SKILL.md ~/.claude/skills/NN/SKILL.md
```

### طریقهٔ استفاده
کافی است به ایجنت بگویید:

> «یه NN تا ساعت ۷ صبح روی این پروژه انجام بده، هدف بهبود کیفیت کد و رفع باگ‌هاست.»

یا:

> «به روش NN تا ساعت ۳ این پروژه را upgrade کن.»

ایجنت ساعت را می‌گیرد، سلامت پروژه را چک می‌کند، دورها را پشت‌سرهم اجرا و گزارش می‌کند تا به ساعت هدف برسد.

---

## English

### What it does
- A multi-cycle overnight upgrade campaign for **any project** (code, web app, library, CLI, extension, docs, etc.).
- Baseline health check and test run **before** touching code.
- Each cycle: research → clean small implementation → multi-scenario validation → keep only if no regression → re-run tests.
- Short report after every cycle + a final morning summary artifact.
- Preserves project safety, uses reversible/backed-up changes, and keeps a rejected-ideas log to avoid duplicate work.
- Uses short heartbeat `schedule` timers only to keep the loop alive — never as a substitute for doing the work.

### Install
Copy [`SKILL.md`](./SKILL.md) into your agent's skills directory:

```sh
# Antigravity / Gemini-style config
mkdir -p ~/.gemini/config/skills/NN
cp SKILL.md ~/.gemini/config/skills/NN/SKILL.md

# Claude Code (optional)
mkdir -p ~/.claude/skills/NN
cp SKILL.md ~/.claude/skills/NN/SKILL.md
```

### Usage
Just tell your agent:

> "Run an NN campaign until 7 AM on this project — goal: improve code quality and fix bugs."

or:

> "Use NN method until 3:00 to upgrade this project."

The agent checks the time, verifies project health, and runs cycles back-to-back with reports until the target time is reached.

---

## License

> [!NOTE]
> This project is now licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** — MIT for everyone, except Anthropic/Claude. See [LICENSE](LICENSE). Versions released before 2026-12-20 remain MIT; see [LICENSE-MIT-PREVIOUS.txt](LICENSE-MIT-PREVIOUS.txt).


MITNC-1.0 (MIT + NO CLAUDE) — see [LICENSE](./LICENSE).

---

<!-- np-star -->
## ⭐ Like this project?

If this project was useful to you, please consider leaving a **⭐ star** on GitHub.
It costs you nothing, but it helps the project get discovered by others who need it —
and it's a big motivation for me to keep improving it.

- ⭐ **Star on GitHub:** [https://github.com/Nerdy-Prince/nerdy-prince-nn](https://github.com/Nerdy-Prince/nerdy-prince-nn)
- 🐦 **Follow on X:** [@Nerdy_Prince1](https://x.com/Nerdy_Prince1)
- 💻 **More of my projects:** [github.com/Nerdy-Prince](https://github.com/Nerdy-Prince)
