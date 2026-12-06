# Задача для ШІ: компонентна модель онлайн-бібліотеки (сформульовано за запитами в чаті)

Перевір, що вже є в репозиторії, і прочитай `lab-1/spec.md`, `lab-1/model/er-model.mmd`, `lab-2/spec.md`, `lab-2/reserve-book.feature`, `lab-3/spec.md`, `lab-3/diagrams/*.mmd`, `lab-4/spec.md`, `lab-4/diagrams/reserve-book-process.mmd`.

Вимоги:
- Модулі: UI, API, сервіси, Data Access, БД. Кожен сервіс закриває конкретні UC і EARS із lab-2.
- Для кожного компонента визначити provided- і required-інтерфейси з операціями; назви операцій ті самі, що в sequence lab-3 і activity lab-4 (`validateUser`, `submitReservation`, `quoteDelivery`, `confirmPayment`, `charge`, `refund`).
- Чітка межа системи: актори lab-2 і зовнішні інтеграції поза межею, через межу проходять лише інтерфейси. Для кожної можливої інтеграції (Payment, SMS/Email, OAuth/Identity) пояснити, є вона чи ні і чому.
- Не додавай сутностей і полів, яких немає в `er-model.mmd`. Модель лаби 1 не змінюється.
- Аудит: кожен компонент і кожна залежність трасуються до даних (lab-1), вимог (lab-2), взаємодії (lab-3) і процесу (lab-4); топ-3 розбіжностей і менші розбіжності.

Результат `lab-5/diagrams/component-diagram.puml`. Рендер `.png`/`.svg` робиться в VS Code (розширення PlantUML).
