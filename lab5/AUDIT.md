# AUDIT — Lab5 Component Diagram

## Мета та обсяг аудиту

Мета аудиту — перевірити узгодженість компонентної діаграми Lab5 з ER-моделлю Lab1, вимогами Lab2, Sequence Diagram Lab3 та Activity Diagram Lab4. Перевіряються компоненти, інтерфейси, залежності, межі системи та відповідність транзакційної логіки попереднім моделям. Аудит зосереджений на UC-02 «Створити бронювання» і сценаріях SC-02, SC-03, SC-07 та SC-08; SC-07 розглядається лише в частині створення бронювання й обробки втрати доступності, без повного пошуку аудиторій.

## Джерела перевірки

| Лабораторна | Файл | Предмет перевірки |
|---|---|---|
| Lab1 | `lab1/model/er.mmd` | ER-сутності, зв'язки та обмеження даних |
| Lab1 | `lab1/spec.md` | Бізнес-правила та обмеження даних |
| Lab2 | `lab2/requirements.md` | REQ-02, REQ-02A, REQ-03 та NFR |
| Lab2 | `lab2/spec.md` | Специфікація взаємодій |
| Lab2 | `lab2/gherkin.md` | SC-02, SC-03, SC-07, SC-08 |
| Lab2 | `lab2/model/usecases.puml` | UC-02 та зв'язки з UC-06, UC-07 |
| Lab2 | `lab2/traceability.md` | Зв'язки вимог, UC та сценаріїв |
| Lab3 | `lab3/model/sequence-01.puml` | SC-02: створення бронювання |
| Lab3 | `lab3/model/sequence-02.puml` | SC-03: конфлікт бронювання |
| Lab3 | `lab3/model/sequence-03.puml` | SC-07: пошук і втрата доступності |
| Lab3 | `lab3/model/sequence-04.puml` | SC-08: суміжні інтервали без конфлікту |
| Lab3 | `lab3/spec.md` | Учасники взаємодії та транзакційні операції |
| Lab4 | `lab4/model/activity.puml` | Процес бронювання, альтернативні гілки й помилки |
| Lab4 | `lab4/spec.md` | `searchContext`, атомарність і бізнес-правила |
| Lab5 | `lab5/model/component.puml` | Компоненти, інтерфейси та залежності |
| Lab5 | `lab5/spec.md` | Обсяг і архітектурні обмеження |
| Lab5 | `lab5/adr/adr-005.md` | Обґрунтування архітектурних рішень |
| Lab5 | `lab5/task.md` | Вимоги до компонентної моделі та аудиту |

## Трасування компонентів до Lab1–4

| Компонент | Джерело | Вимога / операція / сутність | Тип відповідності | Обґрунтування |
|---|---|---|---|---|
| Web UI | Lab2 `gherkin.md`; Lab3 `sequence-01.puml` | UC-02, SC-02 | Пряма | Взаємодія користувача із системою бронювання. |
| Backend | Lab3 `sequence-01.puml`; Lab5 ADR D-05 | UC-02 | Деталізація | Окрема архітектурна межа для серверних компонентів, не учасник Lab3. |
| Booking API | Lab2 `requirements.md`; Lab3 `sequence-01.puml` | UC-02, NFR-04, NFR-06 | Деталізація | Обробка HTTPS/JSON-запитів відокремлена від бізнес-логіки. |
| BookingService | Lab3 `sequence-01.puml`; Lab4 `activity.puml` | UC-02, `beginAtomicBooking()` | Пряма | Координація бронювання та обробка результатів. |
| AvailabilityService | Lab2 `model/usecases.puml`, `requirements.md`; Lab3 `sequence-03.puml` | UC-07, REQ-02, SC-07 | Деталізація | Попередня перевірка доступності; повний пошук поза деталізацією. |
| AuthenticationAdapter | Lab3 `sequence-01.puml`; Lab4 `activity.puml`; Lab5 ADR D-02 | Перевірка сесії, timeout | Деталізація | Відокремлює бізнес-сервіс від зовнішнього контракту автентифікації. |
| BookingRepository | Lab3 `sequence-01.puml`, `sequence-02.puml`; Lab2 `requirements.md` | REQ-02, REQ-03, `insertBooking()` | Пряма | Доступ до бронювань, блокування й транзакційні операції. |
| RoomRepository | Lab1 `model/er.mmd`; Lab3 `sequence-03.puml`; Lab5 ADR D-04 | `Room` | Деталізація | Окремий контракт отримання даних аудиторій. |
| Booking Database | Lab1 `model/er.mmd`; Lab3 `sequence-01.puml` | `Room`, `Booking`, `BookingStatus`, операції DB | Пряма | База вже присутня в Lab3; структура визначена ER-моделлю. |
| University Authentication Service | Lab2 `model/usecases.puml`; Lab3 `sequence-01.puml` | UC-06, `validateSession(session)` | Пряма | Зовнішня система перевірки сесії з попередніх моделей. |

## Трасування залежностей до Lab1–4

| ID | Зв'язок | Тип | Джерело | Обґрунтування |
|---|---|---|---|---|
| DEP-01 | `UI → HttpIn` | Port connection | Lab3 SC-02; ADR D-05 | Web UI передає запити через вхідний порт Backend. |
| DEP-02 | `HttpIn → IBookingAPI` | Port connection | Lab2 NFR-04, NFR-06; ADR D-05 | Порт надає доступ до API-контракту. |
| DEP-03 | `BookingAPI → IBookingAPI` | Provided | Lab3 SC-02; ADR D-05 | Booking API реалізує контракт для Web UI. |
| DEP-04 | `BookingAPI → IBookingCreation` | Required | Lab3 SC-02 | API використовує сервіс створення бронювання. |
| DEP-05 | `BookingService → IBookingCreation` | Provided | Lab3 SC-02, SC-03 | BookingService надає операції створення бронювання. |
| DEP-06 | `BookingService → IAvailabilityCheck` | Required | Lab2 UC-07; Lab4 `activity.puml`; ADR D-04 | Lab4 визначає необхідність перевірки доступності загалом. Окрема попередня перевірка через AvailabilityService — деталізація Lab5; остаточна атомарна перевірка — у BookingRepository. |
| DEP-07 | `AvailabilityService → IAvailabilityCheck` | Provided | Lab2 UC-07; Lab3 SC-07 | AvailabilityService надає контракт попередньої перевірки. |
| DEP-08 | `BookingService → IAuthentication` | Required | Lab2 UC-06; Lab4 `activity.puml` | Перед створенням бронювання перевіряється сесія. |
| DEP-09 | `AuthAdapter → IAuthentication` | Provided | Lab2 UC-06; ADR D-02 | Адаптер надає внутрішній контракт автентифікації. |
| DEP-10 | `BookingService → IBookingRepository` | Required | Lab3 SC-02, SC-03; ADR D-03 | Сервіс використовує репозиторій для транзакційних операцій. |
| DEP-11 | `AvailabilityService → IBookingRepository` | Required | Lab3 SC-07; Lab5 `model/component.puml`; ADR D-04 | Запланований метод `getBookingsForRoom()` для читання бронювань — новий контракт Lab5, не операція Lab3. |
| DEP-12 | `BookingRepository → IBookingRepository` | Provided | Lab3 SC-02, SC-03; ADR D-03 | Репозиторій надає доступ до бронювань і транзакцій. |
| DEP-13 | `AvailabilityService → IRoomRepository` | Required | Lab1 `Room`; ADR D-04 | Перевірка доступності використовує дані аудиторій. |
| DEP-14 | `RoomRepository → IRoomRepository` | Provided | Lab1 `model/er.mmd`; ADR D-04 | Репозиторій надає контракт доступу до аудиторій. |
| DEP-15 | `AuthAdapter → AuthOut` | Port connection | Lab2 UC-06; ADR D-02, D-05 | Адаптер звертається до зовнішньої автентифікації через порт. |
| DEP-16 | `AuthOut → ISessionValidation` | Required / Port connection | Lab2 UC-06; Lab3 `validateSession(session)`; ADR D-05 | Вихідний порт використовує зовнішній контракт перевірки сесії. |
| DEP-17 | `AuthService → ISessionValidation` | Provided | Lab2 UC-06; Lab3 SC-02 | Зовнішній сервіс надає операцію перевірки сесії. |
| DEP-18 | `BookingRepository → DB` | Data access | Lab1 `Room`, `Booking`, `BookingStatus`; Lab3 SC-02, SC-03, SC-08; ADR D-03 | Репозиторій виконує блокування `Room`, перевірку конфліктів і транзакційний запис. Для SC-08 враховуються інтервали `[start, end)`, тому суміжні бронювання не конфліктують. |
| DEP-19 | `RoomRepository → DB` | Data access | Lab1 `Room`; Lab3 SC-07; ADR D-04 | Окремий доступ до даних аудиторій — деталізація Lab5; у Lab3 їх отримував BookingRepository. |

## Топ-3 виявлені розбіжності

### AUD-02 — Неправильне трасування атомарності

**Джерело:** Lab2 `requirements.md`, Lab3 `sequence-01.puml`, Lab5 `model/component.puml`.

**Проблема:** Під час проєктування атомарну перевірку й створення бронювання спочатку пов'язували з REQ-02A замість REQ-02.

**Причина:** Змішування атомарності та обробки втрати доступності після пошуку.

**Виправлення:** Транзакційні операції BookingRepository пов'язано з REQ-02; роль `searchContext` і повідомлення користувачу віднесено до REQ-02A.

**Результат перевірки:** У першому зафіксованому варіанті `component.puml` (коміт `20a259b`) атомарність уже позначена REQ-02. Окремого коміту-виправлення немає.

### AUD-03 — Неявний ROLLBACK при конфлікті

**Джерело:** Lab2 `requirements.md`, Lab3 `sequence-02.puml`, Lab5 `model/component.puml`.

**Проблема:** У початковому описі архітектури не було явно зазначено відкат активної транзакції при конфлікті.

**Причина:** Завершення неуспішної транзакції спочатку не було деталізовано.

**Виправлення:** До примітки BookingRepository внесено правило «Конфлікт або помилка: ROLLBACK»; воно застосовується, якщо транзакцію вже почато і вона ще активна.

**Результат перевірки:** Правило міститься в першому коміті діаграми `20a259b`; окремого коміту-виправлення немає.

### AUD-05 — Відсутність HTTPS/JSON у початковому описі

**Джерело:** Lab2 `requirements.md`, Lab5 `model/component.puml`, `spec.md`.

**Проблема:** У ранньому описі компонентів спосіб обміну між Web UI та Backend не був явно вказаний.

**Причина:** Увагу було зосереджено на компонентах та інтерфейсах.

**Виправлення:** На зв'язку `UI --> HttpIn` зазначено `HTTPS / JSON`; у специфікації описано TLS 1.2 або вище.

**Результат перевірки:** HTTPS/JSON присутній у першій зафіксованій версії діаграми `20a259b`. Реалізацію TLS не тестували; окремого коміту-виправлення немає.

## Виправлення та коміти

| ID розбіжності | Файли із зафіксованими виправленнями | Хеш коміту | Результат перевірки |
|---|---|---|---|
| AUD-02 | `lab5/model/component.puml` | `20a259b` | У початковому коміті діаграми атомарність пов'язана з REQ-02. |
| AUD-03 | `lab5/model/component.puml` | `20a259b` | У початковому коміті явно зазначено ROLLBACK при конфлікті або помилці. |
| AUD-05 | `lab5/model/component.puml` | `20a259b` | У початковому коміті вказано HTTPS/JSON між Web UI та Backend. |

**Обмеження доказовості:** коміт `20a259b` (`add model and render`, 14.12.2026) уперше додає `lab5/model/component.puml` і `lab5/renders/component.png`. Він підтверджує наявність виправлених положень у першій версії компонентної діаграми, **але не підтверджує окремих комітів-виправлень**. Історію змін до першого коміту відновити з цього коміту неможливо.

## Залишкові обмеження

- **Обсяг моделі:** архітектура зосереджена на UC-02 і не деталізує решту Use Cases.
- **AUD-04:** повний пошук аудиторій зі SC-07 не покритий; описано створення бронювання й реакцію на втрату доступності.
- **Конкурентність:** атомарність і блокування `Room` запроєктовані, але одночасні запити не тестувалися.
- **HTTPS/TLS:** вимоги до захищеного з'єднання визначені, але реалізацію не перевіряли.
- **ISP:** спільний `IBookingRepository` залишається компромісом, оскільки різним сервісам потрібні різні операції.
- **Git-історія:** AUD-02, AUD-03 та AUD-05 опрацьовано до першого коміту діаграми `20a259b`; окремих комітів-виправлень немає.
- **Тайм-аут автентифікації:** перенесення обробки до AuthenticationAdapter потребує перевірки збереження поведінки Lab4: результат `timeout`, ігнорування запізнілої відповіді та відмова без початку транзакції.

## Висновок

Під час аудиту перевірено узгодженість компонентної діаграми Lab5 з моделями Lab1–4 у межах UC-02 «Створити бронювання». Виконано трасування 10 архітектурних елементів і 19 залежностей до попередніх моделей та архітектурних рішень. Опрацьовано три основні розбіжності: AUD-02 (атомарність), AUD-03 (ROLLBACK при конфлікті) та AUD-05 (HTTPS/JSON). Модель можна використовувати для подальшого проєктування UC-02, однак повний пошук аудиторій зі SC-07 та інші Use Cases залишаються поза її деталізацією. Практичне тестування конкурентних транзакцій і HTTPS/TLS не проводилося, а окремі Git-коміти виправлень відсутні.
