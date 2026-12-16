# Lab 5 — Architecture (Component Diagram)

## Предметна область
Система бронювання навчальних аудиторій для перевірки доступності приміщень і створення бронювань.

## Мета лабораторної роботи
Показати UML-компоненти, інтерфейси, залежності та інтеграцію із зовнішньою автентифікацією.

## Архітектура системи
Web UI, Backend і Booking Database формують систему; Backend включає Booking API, BookingService, AvailabilityService, AuthenticationAdapter, BookingRepository та RoomRepository. University Authentication Service — зовнішня залежність. Основний сценарій — UC-02.

## Компонентна діаграма
![Component Diagram](renders/component.png)

Вихідний код: [component.puml](model/component.puml).

## Зв'язок із Lab1–4
- **Lab1:** ER-модель визначає структуру даних.
- **Lab2:** вимоги та Use Cases визначають функціональність.
- **Lab3:** Sequence Diagram задає порядок операцій.
- **Lab4:** модель поведінки описує процес бронювання й обробку помилок.

## Структура проєкту
| Файл | Призначення |
|---|---|
| `task.md` | Умова лабораторної роботи |
| `README.md` | Огляд та навігація |
| `spec.md` | Специфікація архітектури |
| `model/component.puml` | Код UML-діаграми |
| `renders/component.png` | Зображення компонентної діаграми |
| `adr/adr-005.md` | Архітектурні рішення |
| `AUDIT.md` | Аудит моделі |
| `DEFENSE.md` | Документ захисту |
| `ai/prompts.md` | Журнал консультацій із ШІ |
| `ai/audit.md` | Аудит рекомендацій ШІ |
| `ai/lab5_workflow.md` | Методологія роботи із ШІ |
