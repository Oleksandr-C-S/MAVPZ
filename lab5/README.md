# Lab5 — Архітектура системи бронювання аудиторій

Модель PlantUML для UC-02 «Створити бронювання». Схема показує Web UI, API, бізнес-логіку, репозиторії, окрему БД та зовнішній університетський Auth через `ISessionValidation`. `BookingService` керує послідовністю, а `BookingRepository` відповідає за транзакційну перевірку та запис (REQ-02A).

| Шлях | Зміст |
|---|---|
| `model/components.puml` | UML Component Diagram (вихідний код) |
| `renders/components.png` | Рендер актуальної версії PlantUML |
| `spec.md` | Намір, компоненти, критерії прийняття, поза обсягом |
| `AUDIT.md` | Топ-3 історичних виправлень та післяревізійні зміни |
| `DEFENSE.md` | Огляд рішень за DoD §4 |
| `ai/prompts.md` | Реальні звернення до ChatGPT та його відповіді |
| `adr/001-atomic-booking.md` | Альтернативи й наслідки транзакційної межі |

Для перевірки: відкрити `model/components.puml` у PlantUML Preview, виконати експорт PNG до `renders/components.png` та порівняти візуально. Відмінності Lab3 від Lab5 описано в `AUDIT.md`.
