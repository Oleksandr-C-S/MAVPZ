# Spec: Lab5 — Component Diagram

## Намір та обсяг моделі
UML Component Diagram описує архітектуру системи бронювання навчальних аудиторій для UC-02 «Створити бронювання»: SC-02, SC-03, SC-07 (підтвердження після пошуку) і SC-08. Показано компоненти, залежності, provided/required інтерфейси, System Boundary, Backend та порти; повний пошук аудиторій не деталізується.

## Компоненти системи
- **Web UI** — взаємодія з користувачем; **Booking API** — HTTPS/JSON-запити й відповіді.
- **BookingService** — координація бронювання та бізнес-рішення; **AvailabilityService** — попередня перевірка доступності.
- **AuthenticationAdapter** — робота із зовнішньою автентифікацією та тайм-аутами.
- **BookingRepository** — транзакційна перевірка, блокування та запис; **RoomRepository** — читання даних аудиторій.
- **Booking Database** — зберігання даних згідно з ER-моделлю Lab1.

## Зовнішня інтеграція та межі
System Boundary охоплює Web UI, Backend і Booking Database; Backend містить Booking API, сервіси, AuthenticationAdapter і репозиторії. `HttpIn` (`portin`) на межі Backend відкриває доступ до `IBookingAPI` через HTTPS/JSON. `AuthOut` (`portout`) використовується адаптером для звернення до `ISessionValidation`, який надає `University Authentication Service` (`<<external>>`) поза системою. Недійсна сесія або тайм-аут означає відмову до початку транзакції. Адаптер ігнорує запізнілу відповідь.

## Provided / Required Interfaces
| Інтерфейс | Provided | Required |
|---|---|---|
| `IBookingAPI` | Booking API | Web UI |
| `IBookingCreation` | BookingService | Booking API |
| `IAvailabilityCheck` | AvailabilityService | BookingService |
| `IAuthentication` | AuthenticationAdapter | BookingService |
| `IBookingRepository` | BookingRepository | BookingService, AvailabilityService |
| `IRoomRepository` | RoomRepository | AvailabilityService |
| `ISessionValidation` | University Authentication Service | AuthenticationAdapter |

## Архітектурні обмеження
- **REQ-02:** `BookingService` координує виклики; `BookingRepository` блокує `Room`, повторно перевіряє конфлікти та записує бронювання в одній транзакції. Усі конкурентні операції дотримуються одного протоколу блокування.
- **REQ-02A:** при втраті доступності після пошуку користувач отримує повідомлення без створення запису; `searchContext` визначає тип повідомлення, а не поточну доступність. **REQ-03:** враховуються лише бронювання з `BookingStatus.blocks_room = true`.
- Інтервали — `[start, end)` за умови `starts_at < ends_at`; суміжні бронювання не конфліктують. Новий статус — `Pending`; успіх завершується `COMMIT`, конфлікт або помилка за активної транзакції — `ROLLBACK`.
- `Booking.user_id` береться з підтвердженої сесії. **NFR-04 / NFR-06:** HTTPS із TLS 1.2+, JSON; для майбутньої реалізації — C#/.NET 8 або новіша підтримувана LTS-версія.

## Узгодженість із Lab1–4
- **Lab1:** Booking Database містить сутності ER-моделі, репозиторії відповідають за бронювання й аудиторії.
- **Lab2:** рішення відображають REQ-02, REQ-02A, REQ-03 та відповідні NFR.
- **Lab3:** збережено `beginAtomicBooking()`, `insertBooking()`, `rollbackTransaction()`; Booking API, AvailabilityService, AuthenticationAdapter і RoomRepository — архітектурна деталізація Lab5. Повний пошук `findRoomsWithoutBlockingBookings()` зі SC-07 не деталізовано.
- **Lab4:** підтримано перевірку сесії, `searchContext`, створення бронювання та обробку конфліктів.

## Критерії прийняття
- [x] Показані компоненти UC-02, System Boundary і Backend.
- [x] Усі сім інтерфейсів мають коректні provided/required зв'язки.
- [x] Напрямки залежностей коректні, немає дублювань.
- [x] `HttpIn` та `AuthOut` пов'язані з відповідними контрактами.
- [x] Зовнішній Auth позначений `<<external>>` і відокремлений від системи.
- [x] Відображено атомарність REQ-02 та обробку REQ-02A / REQ-03.
- [x] Описано архітектурні обмеження NFR-04 / NFR-06.
- [x] `AUDIT.md` містить трасування компонентів і залежностей до Lab1–4, а нові рішення пояснені.
- [x] Лінія `HttpIn → IBookingAPI` залишається в Backend. Стрілки не перекривають підписи.
- [x] Примітка розрізняє атомарність, втрату доступності після пошуку та умови конфлікту.
- [x] Візуально звірено `renders/component.png` із `model/component.puml`.
- [x] Перевірено також стандартний рендер PlantUML.

## Поза обсягом
UC-03–UC-05, повний пошук аудиторій, перевірки права власності під час перегляду/зміни бронювань за NFR-04 і нагадування REQ-07 не деталізуються. Ідентифікація автора нового бронювання залишається в межах UC-02.
