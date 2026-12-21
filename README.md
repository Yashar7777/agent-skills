# Agent Skills

مجموعهٔ منظم اسکیل‌های شخصی برای استفاده در همهٔ ایجنت‌های هوش مصنوعی (**Antigravity**، **Claude Code**، **Cursor**، **Codex** و **Gemini CLI**).

هر اسکیل جدید به‌صورت یک پوشهٔ مستقل زیر `skills/` اضافه می‌شود تا مخازن گیت‌هاب شلوغ نشوند و پیدا کردن اسکیل‌ها همیشه ساده بماند.

---

## فهرست اسکیل‌ها (Catalog)

| اسکیل | کاربرد | مسیر |
| :--- | :--- | :--- |
| **`startup-pitch-deck`** | طراحی و ساخت پیچ‌دک استارتاپی به سبک مینیمال Airbnb (خروجی پاورپوینت قابل‌ویرایش `.pptx` و `.pdf`، پیش‌فرض فارسی RTL با فونت Vazirmatn + راهنمای داستان‌گویی و تمرین سخنرانی) | [`skills/startup-pitch-deck/SKILL.md`](./skills/startup-pitch-deck/SKILL.md) |

---

## نحوهٔ استفاده در ایجنت‌های مختلف

- **Antigravity (سراسری روی سیستم):**
  پوشهٔ هر اسکیل را در `~/.gemini/config/skills/<skill-name>/` کپی کنید (یا فقط برای یک پروژه در `.agents/skills/<skill-name>/`).
- **Claude Code / Cursor / Codex:**
  پوشهٔ `skills/<skill-name>/` را در مسیر اسکیل‌های ایجنت (مثل `.claude/skills/` یا `.agents/skills/`) قرار دهید یا مستقیم لینک `SKILL.md` را به ایجنت بدهید.
