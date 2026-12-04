## 1. UI

**Web UI** — клієнтський застосунок для Guest, Customer і Admin. Сторінки: події (пошук, деталі), checkout (вибір місця, промокод, оплата), кабінет (профіль, квитки, історія, обрані, відгуки), адмін-панель. Бізнес-логіки не містить. Використовує `REST /api`.

## 2. API

**API Gateway** — єдина точка входу в Backend через порт `HTTP in`. Складається з двох частин:

- **Router** — маршрутизує запити безпосередньо до контролерів модулів: AuthController, EventController, PromoController, BookingController, ReviewController, AdminController.
- **AuthMiddleware** — перевіряє токен і роль (Guest, Customer, Admin) через `IAuth` перед передачею запиту модулю.

## 3. Сервіси

### Identity

- **AuthController** — приймає запити реєстрації, входу, редагування профілю, перегляду клієнтів; викликає AuthService.
- **AuthService** — реєстрація, автентифікація, видача і перевірка токена, визначення ролі; надає `IAuth`; викликає CustomerRepository.

### Catalog

- **EventController** — приймає запити пошуку, перегляду, обраних, додавання і редагування події (UC1, UC2, UC6, UC10, UC11); викликає EventService.
- **EventService** — логіка каталогу: фільтрація подій, робота з категоріями й жанрами, обрані події, створення, зміна і скасування події (статус); надає `ICatalog`; викликає EventRepository і LocationRepository.

### Promotions

- **PromoController** — запити адміністратора на керування промокодами; викликає PromoService.
- **PromoService** — перевірка промокоду (чинність, термін) і повернення відсотка знижки, створення і зміна промокодів; надає `IPromotions`; викликає PromocodeRepository.

### Booking

- **BookingController** — запити вибору місця, застосування промокоду, оплати, історії, завантаження квитка, запиту повернення, сканування; викликає BookingService.
- **BookingService** — основна логіка купівлі: перевірка доступності місця, резервування на 10 хв, розрахунок ціни зі знижкою, виклик оплати, видача квитка, відміна резерву при невдалій оплаті, зміна статусу квитка (USED, REFUNDED), надання даних про квитки; надає `IBooking`; використовує `ICatalog`, `IPromotions`, `IPayments`, `INotifications`; викликає SeatRepository і TicketRepository.
- **ReservationExpiryJob** — задача за розкладом (cron): знімає резерви, що перевищили 10 хвилин; викликає BookingService.

### Payments

- **PaymentService** — виклик зовнішнього шлюзу для оплати (UC20) і повернення коштів (UC21), збереження статусу платежу (success, failed, refunded); контролера не має, клієнт його напряму не викликає; надає `IPayments`; використовує `Payments API` через порт `PSP out`; викликає PaymentRepository.

### Reviews

- **ReviewController** — запит створення відгуку (UC17); викликає ReviewService.
- **ReviewService** — перевіряє через `IBooking`, що клієнт відвідав подію, і створює відгук; викликає ReviewRepository.

### Administration

- **AdminController** — адміністративні запити: аналітика, повернення коштів, скасування події; викликає AdminService.
- **AdminService** — оркестрація операцій, що охоплюють кілька модулів: при скасуванні події змінює статус події (`ICatalog`), бере список квитків (`IBooking`), повертає кошти (`IPayments`), сповіщає клієнтів (`INotifications`); репозиторію не має.

### Notifications

- **NotificationService** — формує і надсилає листи (квиток після купівлі, скасування події), приймає статус доставки, при помилці пише в журнал і планує повтор; контролера не має; надає `INotifications`; використовує `Email API` через порт `email out`; викликає DeliveryLogRepository.
- **EmailRetryJob** — задача за розкладом (cron): повторно відправляє листи, які не були доставлені; викликає NotificationService.

## 4. Data Access

Кожен репозиторій працює лише зі схемою свого модуля через власний порт `SQL out`.

- **CustomerRepository** (Identity) — читання і запис Customer: створення, пошук за email, оновлення профілю.
- **EventRepository** (Catalog) — Event, Event_categories, Event_genres: пошук і фільтрація, створення, зміна, статус події.
- **LocationRepository** (Catalog) — Location: адреса, місто, кількість місць.
- **PromocodeRepository** (Promotions) — зберігання і пошук промокодів: код, відсоток знижки, термін дії.
- **SeatRepository** (Booking) — Seat: місця локації, сектор, перевірка зайнятості місця на подію.
- **TicketRepository** (Booking) — Ticket: створення, резерв, статус (RESERVED, ACTIVE, USED, REFUNDED), вибірка за клієнтом і подією.
- **PaymentRepository** (Payments) — Payment: статус, сума, спосіб і час оплати, зв'язок з квитком.
- **ReviewRepository** (Reviews) — Review: оцінка, коментар, час створення.
- **DeliveryLogRepository** (Notifications) — журнал спроб відправки листів: квиток, статус, кількість спроб.

## 5. БД

**Event Ticketing DB** — реляційна база даних, окремий процес поза Backend. Одна БД з окремою схемою на кожен модуль із репозиторієм: identity, catalog, promotions, booking, payments, reviews, notifications. Кожен порт `SQL ...` веде в схему свого модуля. Модуль не читає чужу схему.

## 6. Зовнішні інтеграції

Поза межею системи (`<<external>>`).

- **Payment Gateway** — зовнішній платіжний сервіс. Надає `Payments API`: `processPayment` і `processRefund`. Використовує PaymentService через `PSP out`. Відповідь синхронна; відсутність відповіді означає незавершену оплату.
- **Email Service** — зовнішній сервіс листів. Надає `Email API`: відправка листа з квитком і листа про скасування, повернення статусу доставки. Використовує NotificationService через `email out`.
