# AGENTS.md — Порахувати, скільки коштує кожен напій у кав'ярні

Завдання DevGuide: https://devguide.com.ua/practice/coffee-cost-calculator · starter v1.0.0 · категорія: automation

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- inputs: Є 15 напоїв і 12 інгредієнтів з одиницями виміру.
- cost: Формули автоматично рахують вартість рецепту.
- recalculation: Зміна ціни інгредієнта оновлює лише відповідні напої.
- margin: Маржа менше 60% позначена, рівно 60% — ні.
- target-price: Рекомендована ціна враховує задану цільову маржу.

Паспорт: `task.slug` = `coffee-cost-calculator`, `task.version` = `1.0.0`.
