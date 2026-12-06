# Spec: Компонентна модель онлайн-бібліотеки

## 1. Що описує модель

Архітектура онлайн-бібліотеки на рівні компонентів: модулі, їхні provided/required-інтерфейси, залежності, межа системи й зовнішні інтеграції. Модель збирає разом попередні роботи:

| Лаба | Що з неї береться |
|---|---|
| 1. Дані | сутності ER (`lab-1/model/er-model.mmd`) → компоненти Data Access і БД |
| 2. Вимоги | актори, UC, EARS, NFR (`lab-2/spec.md`) → UI, сервіси, межа системи, зовнішні інтеграції |
| 3. Взаємодія | учасники й виклики sequence (`lab-3/diagrams/*.mmd`) → інтерфейси сервісів і репозиторіїв |
| 4. Процес | доріжки й повідомлення activity (`lab-4/diagrams/reserve-book-process.mmd`) → межа системи й зовнішні повідомлення |

Діаграма: [diagrams/component-diagram.puml](diagrams/component-diagram.puml), рендер `.png` і `.svg` поруч.

Нотація: PlantUML component. Лінія від компонента до кружечка (lollipop) — provided-інтерфейс; пунктирна стрілка від компонента до інтерфейсу — required-інтерфейс (залежність); помаранчеві компоненти `<<external>>` — зовнішні системи; прямокутник «Онлайн-бібліотека» — межа системи; пакети всередині — шари UI, API, Сервіси, Data Access, БД. Щоб діаграма лишалась читабельною, 11 інтерфейсів репозиторіїв на ній згорнуто в один `I*Repository`; повний перелік і те, які репозиторії потрібні кожному сервісу, — у таблицях 2.3 і 2.4. Технологічний стек не фіксую, як і в lab-2: компоненти названо за відповідальністю, а не за фреймворком.

## 2. Модулі

### 2.1. UI

| Компонент | Хто користується | Required |
|---|---|---|
| **Веб-клієнт** | Незареєстрований користувач, Читач, Автор, Бібліотекар (lab-2); браузери й ширина від 360 px (NFR) | `REST API` |

Один веб-клієнт для всіх ролей: що показувати, вирішує роль із сесії. Окремого застосунку для бібліотекаря в lab-2 немає.

### 2.2. API

| Компонент | Provided | Required |
|---|---|---|
| **REST API** (контролери, лише HTTPS, NFR) | `REST API` для веб-клієнта; `IArrivalCallback` для служби доставки | `IAuth`, `IReservation`, `IPurchase`, `ICirculation`, `ICatalog`, `IReading`, `IDelivery` |

REST API нічого не вирішує сам: перевіряє сесію через `IAuth` і передає запит сервісу.

### 2.3. Сервіси

| Компонент | Provided (операції) | Required | UC / EARS |
|---|---|---|---|
| **AuthService** | `IAuth`: `register()`, `login()`, `validateUser(sessionToken)` | `IUserRepository` | Зареєструватися; NFR «Безпека», «Ліміт сесій» |
| **ReservationService** | `IReservation`: `submitReservation()`, `quoteDelivery()`, `confirmPayment(paymentToken)` | `IReservationRepository`, `IFineRepository`, `ICopyRepository`, `IPickupPointRepository`, `IDelivery`, `IPayment` | Забронювати книгу; EARS-1…EARS-11, EARS-16 |
| **PurchaseService** | `IPurchase`: `submitPurchase()` | `IPurchaseRepository`, `ICopyRepository`, `IDelivery`, `IPayment` | Купити книгу (include «Оплатити», «Оформити доставку») |
| **CirculationService** | `ICirculation`: `issueBook()`, `acceptReturn()`, `createFine()`, `payFine()` | `IReservationRepository`, `IDeliveryRepository`, `IFineRepository`, `IPayment` | Видати книгу, Прийняти повернення, Створити штраф, Сплатити штраф; EARS-13, EARS-13а |
| **CatalogService** | `ICatalog`: `addBook()`, `addClassic()`, `uploadDigitalVersion()`, `registerCopy()`, `createCollection()`, `search()` | `IBookRepository`, `ICopyRepository`, `ICollectionRepository`, `IFileStorage` | Додати книгу, Завантажити цифрову версію, Додати класику, Зареєструвати примірник, Створити добірку |
| **ReadingService** | `IReading`: `openBook()`, `saveProgress()`, `getHistory()` | `IReadingProgressRepository`, `IReservationRepository`, `IPurchaseRepository`, `IFileStorage` | Читати онлайн, Переглянути історію |
| **DeliveryService** | `IDelivery`: `quote()`, `createDelivery()`, `onArrival()` | `IDeliveryRepository`, `ICopyRepository`, `IDeliveryQuote` | include «Оформити доставку», Повідомити про прибуття; EARS-7, EARS-9, EARS-12 |
| **PaymentAdapter** | `IPayment`: `charge()`, `refund()` | `IPaymentProvider`, `IPaymentRepository` | «Оплатити» (include/extend); EARS-10, EARS-11; NFR «Оплата» (10 с) |
| **NotificationService** | `INotify`: `notify(userId, message)` | — (сховища немає, розбіжність 3) | EARS-15 (нагадування в застосунку) |
| **ReminderScheduler** | — (запускається за часом) | `IReservationRepository`, `IDeliveryRepository`, `INotify` | EARS-14, EARS-15 (раз на добу) |


### 2.4. Data Access

| Компонент | Provided | Сутності ER |
|---|---|---|
| **Data Access (репозиторії)** | `IUserRepository`, `IBookRepository`, `ICopyRepository`, `ICollectionRepository`, `IReservationRepository`, `IPurchaseRepository`, `IDeliveryRepository`, `IPickupPointRepository`, `IPaymentRepository`, `IFineRepository`, `IReadingProgressRepository` | `User`, `Author`; `Book`, `DigitalVersion`; `Copy`, `Library`; `Collection`, `ReaderGroup`; `Reservation`; `Purchase`; `Delivery`; `PickupPoint`; `Payment`; `Fine`; `ReadingProgress` |

Методи репозиторіїв ті самі, що в sequence lab-3: `findActiveByUser`, `existsUnpaidByUser [JOIN Reservation]`, `existsActiveByCopy`, `findByReservation`, `findById`, `create`. Транзакції (`critical` у lab-3, «Транзакція» в lab-4) теж тут.

### 2.5. БД

| Компонент | Provided | Що зберігає |
|---|---|---|
| **БД (реляційна)** | `SQL` | усі сутності ER lab-1, 3NF (критерій 16 lab-1) |

## 3. Зовнішні інтеграції

| Система | Provided нам | Required від нас | Звідки |
|---|---|---|---|
| **Платіжний сервіс** | `IPaymentProvider`: `charge(token, amount)` → `PaymentResult(status, chargeId)`, `refund(chargeId \| paymentToken)` → `RefundResult(status)` | — | lab-2 (не актор, синхронна оплата), lab-3 s2/s2а, lab-4 доріжка «Платіжний сервіс» |
| **Служба доставки** | `IDeliveryQuote`: `calculateCost(type, from, to)`, `estimateSpeed(type, from, to)` | `IArrivalCallback`: `notifyArrival(deliveryId)` | lab-2 (актор «Повідомити про прибуття»), lab-3 `DeliveryPlanner` |
| **Файлове сховище** | `IFileStorage`: `put(file)` → `file_url`, `get(file_url)` | — | `DigitalVersion.file_url` (lab-1) |

**Чого немає і чому:**
- **OAuth / зовнішній Identity.** Вхід власний: пароль як bcrypt-хеш, сесія 30 хв (NFR lab-2).
- **SMS / Email.** Нагадування про прострочення надходять у застосунку (EARS-15), інші канали в lab-2 не описані.
- **Таймер як зовнішня система.** У lab-2 Таймер прибрано з акторів: перевірка прострочень іде всередині системи, тому `ReminderScheduler` стоїть усередині межі.

## 4. Межа системи

Усередині межі «Онлайн-бібліотека»: веб-клієнт, REST API, 10 сервісів, Data Access, БД. Поза межею: актори (Незареєстрований користувач, Читач, Автор, Бібліотекар) і три зовнішні системи. Через межу проходять лише інтерфейси:

| Інтерфейс | Напрям | Протокол |
|---|---|---|
| `REST API` | користувачі (через веб-клієнт) → система | HTTPS (TLS 1.2+) |
| `IArrivalCallback` | служба доставки → система | HTTPS |
| `IPaymentProvider` | система → платіжний сервіс | HTTPS, тайм-аут 10 с |
| `IDeliveryQuote` | система → служба доставки | HTTPS |
| `IFileStorage` | система → файлове сховище | HTTPS |

## 5. Аудит

### 5.1. Компонент → попередні моделі

| Компонент | Дані (lab-1) | Вимоги (lab-2) | Взаємодія (lab-3) | Процес (lab-4) |
|---|---|---|---|---|
| Веб-клієнт | — | актори, NFR «Пристрої» | `Веб-клієнт` | доріжка «Читач» |
| REST API | — | NFR «Безпека» (HTTPS) | точка входу `submitReservation`, `quoteDelivery` | межа між доріжками «Читач» і «Система» |
| AuthService | `User` | Зареєструватися, NFR «Безпека», «Ліміт сесій» | `AuthService.validateUser` | `validateUser(sessionToken)` |
| ReservationService | `Reservation`, `Copy`, `Fine`, `PickupPoint` | Забронювати книгу, EARS-1…11, 16 | `ReservationService` (s1–s4) | доріжка «Система» |
| PurchaseService | `Purchase`, `Copy.sold_price` | Купити книгу | — | — |
| CirculationService | `Reservation`, `Delivery.received_at`, `Fine` | Видати книгу, Прийняти повернення, Створити / Сплатити штраф, EARS-13, 13а | — | — |
| CatalogService | `Book`, `Author`, `Copy`, `DigitalVersion`, `Collection`, `ReaderGroup`, `Library` | UC Автора й Бібліотекаря | — | — |
| ReadingService | `ReadingProgress`, `DigitalVersion` | Читати онлайн, Переглянути історію | — | — |
| DeliveryService | `Delivery`, `PickupPoint`, `Copy.library_id` | Оформити доставку, Повідомити про прибуття, EARS-7, 9, 12 | `Delivery (repo)`, `DeliveryPlanner` | `quoteDelivery: calculateCost` |
| PaymentAdapter | `Payment` | Оплатити, EARS-10, 11, NFR «Оплата» | `Платіжний сервіс`, `Payment (repo)` | повідомлення `charge`, `refund` |
| NotificationService | — (розбіжність 3) | EARS-15 | — | — |
| ReminderScheduler | `Reservation`, `Delivery` | EARS-14, 15 | — | — |
| Data Access | усі сутності | — | усі `(repo)` | транзакції |
| БД | усі сутності, 3NF | — | — | — |

### 5.2. Залежності → попередні моделі

| Залежність | Звідки |
|---|---|
| ReservationService → `IDelivery`, `IPayment` | include «Оформити доставку», extend «Оплатити» (lab-2); `quoteDelivery`, `charge` (lab-3 s2) |
| PurchaseService → `IDelivery`, `IPayment` | include «Оформити доставку», include «Оплатити» (lab-2) |
| PaymentAdapter → `IPaymentProvider` | повідомлення `charge`/`refund` між доріжками (lab-4) |
| Служба доставки → `IArrivalCallback` | UC «Повідомити про прибуття», EARS-12 (lab-2) |
| DeliveryService → `IDeliveryQuote` | `calculateCost` у `DeliveryPlanner` (lab-3 s2) |
| CirculationService → `IDeliveryRepository` | EARS-13а: дата видачі в `received_at` |
| ReminderScheduler → `INotify` | EARS-15 |

Циклічних залежностей між сервісами немає: між собою сервіси пов'язані лише через `IDelivery`, `IPayment`, `INotify`, а ці компоненти від сервісів UC не залежать. Решта залежностей іде до репозиторіїв і зовнішніх інтерфейсів (`IFileStorage`, `IPaymentProvider`, `IDeliveryQuote`).

### 5.3. Топ-3 розбіжностей

1. **Де рахується вартість доставки.**
   *Що не збігається:* у lab-3 `DeliveryPlanner` — зовнішня система; у lab-4 крок `quoteDelivery: calculateCost` стоїть усередині доріжки «Система»; у ER даних для розрахунку (тарифів, відстаней) немає.
   *Що вирішила:* розрахунок — це інтерфейс `IDeliveryQuote` зовнішньої служби доставки, а `DeliveryService` усередині системи лише його викликає. Так `quoteDelivery` справді всередині системи (як у lab-4), а сам тариф поза нею (як у lab-3), і модель даних не змінюється.
2. **Бібліотекар не прив'язаний до бібліотеки.**
   *Що не збігається:* `CirculationService` має перевіряти, що видає книгу бібліотекар тієї бібліотеки, де вона лежить, але в ER немає зв'язку бібліотекаря з бібліотекою (розбіжність 1 lab-2).
   *Що вирішила:* `IAuth` повертає роль, але не бібліотеку; перевірку «своя бібліотека» компонентна модель не забезпечує. Ба більше, у `User` (lab-1) немає поля ролі, тож за ER бібліотекаря від читача взагалі не відрізнити, і роль, яку повертає `IAuth`, ніде не зберігається. Модель lab-1 не змінюю, фіксую тут.
3. **Нагадування нікуди зберігати й нічим надсилати.**
   *Що не збігається:* EARS-15 вимагає щоденних нагадувань у застосунку, а в lab-3 і lab-4 компонента для цього немає (нагадування поза UC «Забронювати книгу»), і в ER немає сутності для повідомлень.
   *Що вирішила:* додала `ReminderScheduler` (запуск раз на добу, EARS-14 обчислює прострочення з `received_at`, `end_date`, `returned_at`) і `NotificationService`. Сховище нагадувань позначила як відсутнє в ER.

**Менші:**
- **Служба доставки не отримує замовлення** (розбіжність 3 lab-4): `IArrivalCallback` є, а інтерфейсу «створити перевезення» немає. Лишаю поза обсягом, як у lab-4.
- **`refund(paymentToken)`** на тайм-аут `charge` (lab-4) вимагає, щоб платіжний сервіс приймав повернення за токеном, а не лише за `chargeId`. У `IPaymentProvider` записано обидва варіанти.
- **Файлове сховище** раніше як система не згадувалось, але `DigitalVersion.file_url` (lab-1) вимагає місця, де лежить файл.
- **Оплату штрафу нікуди записати.** Ланцюжок `CirculationService` → `IPayment` → `PaymentAdapter` → `IPaymentRepository`, але `Payment` в ER має лише `delivery_id`, тому платіж за штраф зберегти не можна; фіксується лише `Fine.is_paid`.
- **Інші виклики, ніж у lab-3.** У lab-3 `ReservationService` сам викликав `validateUser`, `charge` і `Delivery (repo)`; тут сесію перевіряє REST API через `IAuth`, а оплата й доставка йдуть через `PaymentAdapter` і `DeliveryService`. Операції ті самі, додались проміжні компоненти.
- **Автентифікація без даних.** Для bcrypt і сесій на 30 хв (NFR lab-2) в ER немає ні `password_hash`, ні сутності сесії.

## 6. Поза обсягом

- Технологічний стек і розгортання (сервери, контейнери).
- Передача замовлення службі доставки.
- Адміністрування й модерація (у lab-2 адміністратора немає).
