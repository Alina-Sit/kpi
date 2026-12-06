# Spec: Sequence-діаграми для UC «Забронювати книгу»

## 1. Прецедент

**UC:** «Забронювати книгу» із Завдання 2: [lab-2/spec.md, розділ 3](../lab-2/spec.md), сценарії: [lab-2/reserve-book.feature](../lab-2/reserve-book.feature).

Описую лише цей UC, а не всю систему. Діаграми показують, хто всередині системи кого викликає на кожному кроці Gherkin.

У `.feature` 5 сценаріїв (1, 2, 2а, 3 і «Структура сценарію» 4), тому діаграм теж 5. Сценарій 4 це один Scenario Outline з таблицею «Приклади», тому одна діаграма, де кожен рядок таблиці став гілкою `alt`.

| № | Сценарій | Тип | Діаграма |
|---|---|---|---|
| 1 | Бронь із самовивозом | happy path | [uc-reserve-s1-self-pickup](diagrams/uc-reserve-s1-self-pickup.mmd) |
| 2 | Бронь із платною прискореною доставкою | альтернативний (extend «Оплатити») | [uc-reserve-s2-express-paid](diagrams/uc-reserve-s2-express-paid.mmd) |
| 2а | Оплата не вдалася | альтернативний | [uc-reserve-s2a-payment-failed](diagrams/uc-reserve-s2a-payment-failed.mmd) |
| 3 | Уже 3 активні броні | помилковий | [uc-reserve-s3-limit-reached](diagrams/uc-reserve-s3-limit-reached.mmd) |
| 4 | Порушено іншу умову (4 приклади) | помилковий | [uc-reserve-s4-other-rejections](diagrams/uc-reserve-s4-other-rejections.mmd) |

Поруч із кожним `.mmd` лежать рендери `.png` і `.svg` (mermaid-cli).

## 2. Учасники (спільні для всіх діаграм)

| Роль | Учасник |
|---|---|
| Актор | Читач |
| UI | Веб-клієнт |
| Контролер / сервіс | ReservationService, AuthService |
| Репозиторії / БД | Reservation, Fine, Delivery, Copy, PickupPoint, Payment (repo) |
| Зовнішні системи | Платіжний сервіс, DeliveryPlanner (розрахунок вартості й швидкості) |

## 3. Сценарії

### Сценарій 1. Бронь із самовивозом

![s1](diagrams/uc-reserve-s1-self-pickup.png)

**Учасники:** Читач, Веб-клієнт, AuthService, ReservationService, Reservation, Fine, Delivery, Copy, PickupPoint.
**Передумови:** читач увійшов; штрафів і прострочених броней немає; активних броней менше 3; вільний примірник належить бібліотеці Б.
**Постумови:** є `Reservation` на 60 днів і `Delivery` типу `self_pickup` з `cost = 0`, `speed = 0`; `Payment` немає.

| № | Крок | Gherkin |
|---|---|---|
| 1 | `submitReservation(copyId, 60, self_pickup, Б)` | Коли читач обирає примірник на 60 днів і самовивіз |
| 2 | `validateUser(sessionToken)` → `userId` | Передумова: читач увійшов |
| 3 | `par`: `findActiveByUser`, `loop` по бронях (`findByReservation`, `findById`), `existsUnpaidByUser`, `findById(copyId)`, `existsActiveByCopy` | Дано: немає штрафів і прострочень, броней < 3; вільний примірник у бібліотеці Б |
| 4 | `checkLimit … checkCopyFree` у порядку EARS-16 | ті самі «Дано» |
| 5 | `PickupPoint.findById`, `validateSelfPickup` (EARS-7, EARS-8); далі `alt`: усе пройдено / `COPY_NOT_AVAILABLE` / `PICKUP_POINT_NOT_ALLOWED` / причина EARS-16 | Дано: примірник у бібліотеці Б |
| 6 | `critical`: `Reservation.create(…, +60)` | Тоді система оформлює бронь на 60 днів |
| 7 | `Delivery.create(self_pickup, 0, 0)` | І оформлює доставку self_pickup з вартістю 0 і швидкістю 0 |
| 8 | `Payment.create` не викликається; `201 ReservationCreated` | І платіж не з'являється |

**Фрагменти:** `par` (незалежні запити), `loop` (по активних бронях), `alt` (усе гаразд / відмова), `critical` (транзакція).

### Сценарій 2. Платна прискорена доставка

![s2](diagrams/uc-reserve-s2-express-paid.png)

**Учасники:** Читач, Веб-клієнт, ReservationService, DeliveryPlanner, Платіжний сервіс, Copy, PickupPoint, Reservation, Delivery, Payment.
**Передумови:** як у сценарії 1, але примірник у бібліотеці А, пункт видачі — бібліотека Б, express коштує > 0.
**Постумови:** є `Reservation`, `Delivery` типу `express` у пункт Б, `Payment` на суму `cost`.

| № | Крок | Gherkin |
|---|---|---|
| 1 | `quoteDelivery(copyId, express, Б)` → `findById`×2, `validatePointType`, `calculateCost` → `DeliveryQuote(cost > 0)` | Дано: прискорена доставка в Б коштує більше 0 |
| 2 | `submitReservation(…, express, Б, paymentToken)` | Коли читач обирає прискорену доставку в Б |
| 3 | `validateUser + checkEligibility` → `eligible = true` | Передумова правила |
| 4 | `charge(paymentToken, cost)` → `PaymentResult(status)`; `alt status = succeeded` | І успішно її оплачує |
| 5 | `critical`: повторна `existsActiveByCopy`, `Reservation.create` | Тоді система оформлює бронь |
| 6 | `Delivery.create(express, cost, Б)` | І оформлює доставку express у пункт Б |
| 7 | `Payment.create(deliveryId, cost, prepayment)`; після `critical` → `alt commit` → `201` | І зберігає платіж на суму вартості доставки |
| — | `option isReserved`: `rollback()`; після `critical` → `alt rollback`: `refund`, `409 COPY_NOT_AVAILABLE` | немає в Gherkin (аудит, розбіжність 1) |

**Фрагменти:** `alt` (результат оплати), `critical` з `option` (транзакція і її відкат), вкладений `alt` після транзакції (`201` або `refund` + `409`). Відповідь і `refund` стоять поза `critical`, бо платіжний сервіс зовнішній і в транзакцію БД не входить.

### Сценарій 2а. Оплата не вдалася

![s2a](diagrams/uc-reserve-s2a-payment-failed.png)

**Учасники:** Читач, Веб-клієнт, ReservationService, DeliveryPlanner, Платіжний сервіс, Reservation, Delivery.
**Передумови:** як у сценарії 2.
**Постумови:** є `Reservation`, `Delivery` типу `slow` у той самий пункт Б з `cost = 0`; `Payment` немає.

| № | Крок | Gherkin |
|---|---|---|
| 1 | розрахунок вартості як у сценарії 2 | Дано: express у Б коштує більше 0 |
| 2 | `submitReservation(…, express, Б, paymentToken)` | Коли читач обирає прискорену доставку |
| 3 | `charge()` → `PaymentResult(status)` | І оплата не проходить |
| 4 | `alt status = declined`: `estimateSpeed(slow)`, `fallbackToSlow(Б)` | (EARS-11) |
| 5 | `critical`: `Reservation.create` | Тоді система все одно оформлює бронь |
| 6 | `Delivery.create(slow, cost = 0, Б)` | І оформлює доставку slow з вартістю 0 |
| 7 | `Payment.create` не викликається; `201` | І платіж не з'являється |

**Фрагменти:** `alt` (результат оплати), `critical` (транзакція).

### Сценарій 3. Ліміт 3 броні

![s3](diagrams/uc-reserve-s3-limit-reached.png)

**Учасники:** Читач, Веб-клієнт, AuthService, ReservationService, Reservation, Fine, Delivery, Copy.
**Передумови:** читач увійшов; 3 броні з порожнім `returned_at`; штрафів і прострочень немає; є вільний примірник.
**Постумови:** нових `Reservation` і `Delivery` немає; читач бачить «ліміт 3 броні».

| № | Крок | Gherkin |
|---|---|---|
| 1 | `submitReservation(…)` | Коли читач пробує забронювати |
| 2 | `validateUser` | Передумова |
| 3 | `par`: `findActiveByUser`, `loop`, `existsUnpaidByUser`, `findById`, `existsActiveByCopy` | Дано: 3 броні; штрафів і прострочень немає; вільний примірник |
| 4 | `checkLimit` → `activeCount`, `checkUnpaidFine`, `checkOverdue` | ті самі «Дано» |
| 5 | `alt activeCount ≥ 3`: `pickReason` → `LIMIT_REACHED` | Тоді система відмовляє «ліміт 3 броні» |
| 6 | `create()` не викликається, `409` | І ні бронь, ні доставка не з'являються |

**Фрагменти:** `par`, `loop`, `alt`.

### Сценарій 4. Порушено іншу умову

![s4](diagrams/uc-reserve-s4-other-rejections.png)

**Учасники:** Читач, Веб-клієнт, AuthService, ReservationService, Reservation, Fine, Delivery, Copy.
**Передумови:** читач увійшов; броней менше 3; вільний примірник; порушено рівно одну умову з таблиці «Приклади».
**Постумови:** нових `Reservation` і `Delivery` немає; читач бачить одну причину з EARS-16.

| № | Крок | Gherkin |
|---|---|---|
| 1 | `submitReservation(…, termDays)` | Коли читач пробує забронювати |
| 2 | `validateUser` | Передумова |
| 3 | `par`: `findActiveByUser`, `loop` (`received_at`, `book_id`), `existsUnpaidByUser`, `findById(copyId)`, `existsActiveByCopy` | Дано: броней < 3; вільний примірник; `<ситуація>` |
| 4 | `evaluateRules()` у порядку EARS-16 | — |
| 5 | `alt`: `UNPAID_FINE` / `OVERDUE_RESERVATION` / `BOOK_ALREADY_RESERVED` / `TERM_TOO_LONG` | Тоді система відмовляє з `<причина>` (4 рядки «Приклади») |
| 6 | `create()` не викликається, `409` | І ні бронь, ні доставка не з'являються |

**Фрагменти:** `par`, `loop`, `alt` на 4 гілки.

## 4. Activation bars

`ReservationService` активується викликом `submitReservation()` до першого фрагмента, а `deactivate RS` стоїть після `end`. Усередині гілок `alt` сервіс лише відповідає (`RS-->>UI` без `-`), тому смуга не обривається в жодній гілці. Виклики репозиторіїв (`+`/`-`) відкриваються й закриваються в межах однієї гілки.

## 5. Поза обсягом

- Як `DeliveryPlanner` рахує вартість і швидкість: у моделі немає тарифів і відстаней (див. аудит, розбіжність 3).
- Тайм-аут платіжного сервісу.
- Прибуття в пункт і видача книги (інші UC).

## 6. Аудит

### 6.1. Учасник → ER-модель (Завдання 1)

| Учасник | Сутність / сервіс | Поля | Примітка |
|---|---|---|---|
| Читач | `User` | `id` | актор |
| Веб-клієнт | — | — | інтерфейс, не дані |
| AuthService | `User` | `id` | сервіс, повертає `userId` |
| ReservationService | — | — | логіка UC, не дані |
| Reservation (repo) | `Reservation` | `user_id`, `copy_id`, `start_date`, `end_date`, `returned_at` | ✓ |
| Fine (repo) | `Fine` | `is_paid`, `reservation_id` | ✓; `user_id` немає, тому на діаграмах `existsUnpaidByUser(userId) [JOIN Reservation, …]` |
| Delivery (repo) | `Delivery` | `type`, `speed`, `cost`, `received_at`, `pickup_point_id`, `reservation_id` | ✓ |
| Copy (repo) | `Copy` | `book_id`, `library_id`, `purchase_id` | ✓; поля статусу немає (розбіжність 1) |
| PickupPoint (repo) | `PickupPoint` | `type`, `library_id` | ✓ |
| Payment (repo) | `Payment` | `delivery_id`, `amount`, `kind`, `paid_at` | ✓ |
| Платіжний сервіс | — | — | зовнішня система, не актор (lab-2) |
| DeliveryPlanner | — | — | **даних для нього в ER немає** (розбіжність 3) |

Не з'являються на діаграмах: `Library`, `Book` (лише через `library_id` і `book_id`), а також `Author`, `Purchase`, `DigitalVersion`, `Collection`, `ReaderGroup`, `ReadingProgress`, бо до UC не стосуються.

### 6.2. Крок Gherkin → повідомлення на діаграмі

| Gherkin | Повідомлення | Діаграма |
|---|---|---|
| Передумова: читач увійшов | `validateUser(sessionToken)` | s1, s3, s4 (у s2/s2а згорнуто) |
| Немає штрафів | `existsUnpaidByUser [JOIN Reservation]` + `checkUnpaidFine` | s1, s3 |
| Немає прострочених броней | `loop` + `checkOverdue` | s1, s3 |
| Броней менше 3 | `findActiveByUser` + `checkLimit` (s1); `findActiveByUser` + `evaluateRules` (s4) | s1, s4 |
| Вільний примірник належить бібліотеці (Б / А) | `Copy.findById` + `existsActiveByCopy` | s1, s3, s4; у s2 повторно в `critical` |
| Прискорена коштує більше 0 | `quoteDelivery` → `calculateCost` | s2, s2а |
| Обирає … на 60 днів / прискорену | `submitReservation(...)` | усі |
| Успішно оплачує / оплата не проходить | `charge()` → succeeded / declined | s2 / s2а |
| Оформлює бронь | `Reservation.create` | s1, s2, s2а |
| Доставка self_pickup / express / slow | `Delivery.create(type, …)` | s1 / s2 / s2а |
| Зберігає платіж | `Payment.create` | s2 |
| Платіж не з'являється | `Payment.create` відсутній, Note | s1, s2а |
| Відмова «ліміт 3 броні» | `409 LIMIT_REACHED` | s3 |
| 4 рядки «Приклади» | 4 гілки `alt` | s4 |
| Ні бронь, ні доставка не з'являються | `create()` відсутній, Note | s3, s4 |

У зворотний бік (є на діаграмі, немає в Gherkin): повторна перевірка й `refund` у s2, гілки `COPY_NOT_AVAILABLE` і `PICKUP_POINT_NOT_ALLOWED` у s1, окремий запит `quoteDelivery`. Пояснення нижче.

### 6.3. Топ-3 розбіжностей

1. **Оплата до броні, а статусу примірника немає.**
   *Що не збігається:* EARS-10 і сценарій 2 кажуть «спершу оплата, потім бронь». У ER немає `Copy.status`, «вільний» обчислюється (EARS-5). Поки йде оплата (до 10 с), той самий примірник може забронювати інший читач, і гроші вже списано. До того ж `Payment.delivery_id` → `Delivery` → `Reservation`, тож запис платежу не може з'явитися раніше за бронь.
   *Чому:* модель лаби 1 свідомо не змінювалась, а EARS-10 писався без урахування паралельних запитів.
   *Що виправила:* **на діаграмі s2** — списання (`charge`) до броні, запис `Payment` після неї в одній транзакції; у `critical` повторна `existsActiveByCopy`, в `option` відкат транзакції, а після неї повернення коштів (`refund`) і відмова `COPY_NOT_AVAILABLE`. ER не змінюю. Gherkin лаби 2 не змінюю, бо його вже здано: відсутній сценарій «примірник зайняли під час оплати» фіксую тут як відомий пробіл.
2. **Перевірки без причини відмови.**
   *Що не збігається:* система перевіряє EARS-5 (примірник не вільний), EARS-7 (пункт не library), EARS-8 (самовивіз не з тієї бібліотеки), але в переліку причин EARS-16 і в «Приклади» сценарію 4 їх немає. Гілка відмови в s1 повертала узагальнений `reason`, якого в переліку не існує.
   *Чому:* у лабі 2 для цих EARS описано лише позитивний випадок (див. `lab-2/traceability.md`).
   *Що виправила:* **на діаграмі s1** гілку відмови розділено на конкретні причини `COPY_NOT_AVAILABLE` (EARS-5) і `PICKUP_POINT_NOT_ALLOWED` (EARS-7, EARS-8), тепер кожна перевірка має свою відповідь. EARS-16 і Gherkin лаби 2 не змінюю, бо їх уже здано; у наступній версії вимог ці дві причини треба додати в перелік EARS-16 і в «Приклади» сценарію 4.
3. **Вартість доставки нема з чого рахувати.**
   *Що не збігається:* s2 викликає `calculateCost(express, А, Б)`, а в ER немає ні тарифу, ні відстані між бібліотеками; є лише результат `Delivery.cost`.
   *Чому:* у лабі 1 сказано тільки, що express платна й триває 1–14 днів.
   *Що виправила:* **на діаграмі** розрахунок винесено в зовнішній `DeliveryPlanner`, а в цьому spec він записаний у «Поза обсягом». ER не змінюю, бо нова сутність тарифу суперечить рішенню лаби 2.

Менші розбіжності (не в топ-3): `Payment.kind = prepayment` для express ніде не визначено; не описано, як служба доставки дізнається про нову доставку; не визначено поведінку при тайм-ауті оплати.
