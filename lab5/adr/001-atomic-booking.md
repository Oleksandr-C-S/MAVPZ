# ADR-001 — Координація створення бронювання і транзакційна межа

**Статус:** прийняте архітектурне рішення Lab5 для UC-02.

## Контекст

Після попередньої перевірки AvailabilityService інший користувач може зайняти аудиторію. Lab2 REQ-02A потребує перевірки на момент запису. Lab3 зображує `BookingService` як координатора `beginAtomicBooking` → `insertBooking`/`rollbackTransaction`.

## Рішення

`BookingService` визначає наступну дію за `availabilityResult`. `BookingRepository` в одній транзакції блокує Room (`beginTransactionAndLockRoom`), перевіряє `findBlockingBookings`, після чого виконує INSERT+commit або rollback. Створюваний запис має статус `Pending`. `[start,end)` та `BookingStatus.blocks_room` визначають конфлікт.

## Альтернативи

1. `createBookingAtomically(...)` як єдиний виклик репозиторію: простіший інтерфейс, але приховує розгалуження, описане в Lab3.
2. Попередня перевірка AvailabilityService без блокування: простіша реалізація, але не гарантує відсутність гонки.
