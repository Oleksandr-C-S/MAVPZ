# DEFENSE — Lab5 / UC-02

**Група:** ІМ-о51 · **Система:** бронювання навчальних аудиторій

**Запити до AI.** Для аналізу діаграми, інтерфейсів і виправлень використовував ChatGPT; перевірювані приклади звернень та відповіді наведені в [`ai/prompts.md`](ai/prompts.md). AI запропонував варіанти PlantUML і текстових пояснень; висновок має спиратися на фактичні відмінності між моделями.

**Топ-3 аудиту**

| Пункт | Розбіжність | Виправлення | Мій слід |
|---|---|---|---|
| AUD-01 | Відсутній `Building` | Узгоджено перелік сутностей із Lab1 | `256e6ac` |
| AUD-02 | Контракти лише як підписи | Додано provided/required інтерфейси | `b3a23be` |
| AUD-03 | Нечітка атомарність | Спочатку введено `createBookingAtomically`; після відгуку — узгоджено послідовність із Lab3 | `95f1327`; зміна після відгуку `882f2ff` |

**Ключове рішення.** `BookingService` координує `beginAtomicBooking(...)`, потім `insertBooking(..., Pending)` або `rollbackTransaction()`, як у Lab3. `BookingRepository` утримує транзакцію, блокує Room, перевіряє `findBlockingBookings` і виконує INSERT/commit або rollback. Інакше між попередньою перевіркою й записом можливе конкурентне бронювання. Альтернатива — одна команда `createBookingAtomically(...)` — відхилена в поточній моделі, бо не відповідає поділу викликів у Lab3. Конкретне блокування — архітектурне припущення, а не вибір певної СУБД.

**Межі й інтеграція.** `Backend` має справжні порти `portin HTTP` і `portout Auth`; університетський Auth — компонент `<<external>>`, який надає `ISessionValidation`. В Lab3 Auth показаний як логічний учасник, а `Booking API`, `AvailabilityService`, `AuthenticationAdapter`, `RoomRepository` додані під час деталізації Lab5. UC-03–UC-05, NFR-04 та REQ-07 не показані, бо схема присвячена UC-02.

**Перевірка.** Порівняти `model/components.puml` з `renders/components.png`, запустити PlantUML Preview, звірити `BookingStatus.blocks_room`, `[start,end)`, `Pending`, `valid(userId)` / `invalid` / `timeout`, перевірити реальні SHA в AUDIT і посилання на журнал AI. `DEFENSE.md` також потрібно прикріпити до Classroom.
