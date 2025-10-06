# Практическая работа № 4

## Построение диаграммы классов UML при проектировании программного обеспечения

**Тема:** 1.13. Разработка информационной системы "KinoYikes"

**Реализация подсистем:** Отдел закупок, Отдел продаж, Склад, Отдел кадров, Бухгалтерия

---

## Цели работы

1. Закрепить теоретические знания по принципам создания диаграммы классов.
2. Получить практические навыки по построению диаграммы классов.

---

## Описание предметной области

**KinoYikes** — это сеть кинотеатров, которая организует показ фильмов и обеспечивает весь сопутствующий сервис: продажу билетов, работу баров и сувенирных лавок, проведение премьер и специальных мероприятий.

### Основная цель

Предложить зрителю современный и комфортный кино-опыт, одновременно обеспечивая рост выручки от билетов и дополнительных услуг.

### Основные процессы

- Закупка прав на фильмы и сопутствующих товаров
- Формирование и обновление расписания сеансов
- Продажа билетов (офлайн и онлайн)
- Продажа сопутствующих товаров в баре и сувенирных лавках
- Управление складскими запасами
- Набор и развитие персонала
- Бухгалтерский учет и финансовая отчетность
- Маркетинг и продвижение премьер

### Подсистемы информационной системы

1. **Подсистема «Отдел закупок»**
   - Планирование и оформление закупок прав на фильмы и товарных запасов
   - Участники: менеджер по закупкам, директор по операциям, поставщики

2. **Подсистема «Расписание и продажи»**
   - Формирование сеансов и продажа билетов
   - Участники: кассиры, онлайн-операторы, менеджер по продажам

3. **Подсистема «Склад и логистика»**
   - Учёт, хранение и перемещение товарных запасов
   - Участники: кладовщик, логист, менеджер по закупкам

4. **Подсистема «Отдел кадров»**
   - Подбор, учет и развитие сотрудников
   - Участники: HR-специалист, руководители залов, администраторы

5. **Подсистема «Бухгалтерия»**
   - Учёт финансовых операций, расчёт заработной платы, налоговая отчётность
   - Участники: бухгалтер, финансовый директор, аудиторы

---

## 1. Диаграмма вариантов использования (Use Case Diagram)

### 1.1. Описание актёров

| **Актёр** | **Описание** | **Функции** |
|-----------|--------------|-------------|
| **Клиент** | Посетитель кинотеатра | Покупка билетов, покупка товаров, просмотр расписания |
| **Кассир** | Сотрудник продаж | Продажа билетов и товаров, обработка возвратов, формирование отчётов |
| **Администратор** | Управление сеансами | Создание расписания, управление залами, контроль оборудования |
| **Менеджер по закупкам** | Управление закупками | Заказ фильмов, закупка товаров, контроль складских остатков |
| **Бухгалтер** | Финансовый учёт | Учёт финансов, расчёт зарплаты, формирование отчётности, налоги |
| **HR-специалист** | Управление персоналом | Подбор персонала, обучение сотрудников, учёт кадров |
| **Директор** | Стратегическое управление | Анализ KPI, стратегическое планирование, контроль качества |

### 1.2. Диаграмма вариантов использования

```mermaid
flowchart LR
    Client([Клиент])
    Cashier([Кассир])
    Admin([Администратор])
    PurchaseManager([Менеджер по закупкам])
    Accountant([Бухгалтер])
    HR([HR-специалист])
    Director([Директор])
    
    Client --> UC1(Просмотр расписания)
    Client --> UC2(Бронирование билета)
    Client --> UC3(Покупка билета)
    Client --> UC4(Покупка товаров)
    Client --> UC5(Оставить отзыв)
    
    Cashier --> UC6(Продажа билетов)
    Cashier --> UC7(Продажа товаров)
    Cashier --> UC8(Обработка возврата)
    Cashier --> UC9(Генерация отчёта о продажах)
    
    Admin --> UC10(Создание расписания)
    Admin --> UC11(Управление сеансами)
    Admin --> UC12(Контроль оборудования)
    Admin --> UC13(Управление залами)
    
    PurchaseManager --> UC14(Заказ фильмов)
    PurchaseManager --> UC15(Закупка товаров)
    PurchaseManager --> UC16(Управление складом)
    PurchaseManager --> UC17(Контроль остатков)
    
    Accountant --> UC18(Учёт финансов)
    Accountant --> UC19(Расчёт зарплаты)
    Accountant --> UC20(Формирование отчётности)
    Accountant --> UC21(Налоговая отчётность)
    
    HR --> UC22(Подбор персонала)
    HR --> UC23(Обучение сотрудников)
    HR --> UC24(Учёт кадров)
    
    Director --> UC25(Анализ KPI)
    Director --> UC26(Стратегическое планирование)
    Director --> UC27(Контроль качества)
```

### 1.3. Описание основных вариантов использования

**UC1: Просмотр расписания**
- **Актёр:** Клиент
- **Описание:** Клиент просматривает доступные киносеансы с информацией о времени, фильме и доступных местах
- **Результат:** Отображение расписания сеансов

**UC3: Покупка билета**
- **Актёр:** Клиент, Кассир
- **Описание:** Оформление покупки билета на выбранный сеанс с выбором мест и оплатой
- **Исходная информация:** Расписание сеансов, доступные места, информация о клиенте
- **Результат:** Проданный билет (электронный/бумажный), платёжная транзакция

**UC10: Создание расписания**
- **Актёр:** Администратор
- **Описание:** Формирование расписания сеансов на основе доступных фильмов и залов
- **Исходная информация:** Список фильмов с лицензиями, доступность залов
- **Результат:** Утверждённое расписание сеансов

**UC15: Закупка товаров**
- **Актёр:** Менеджер по закупкам
- **Описание:** Оформление заказов на товары для бара и сувенирной лавки
- **Исходная информация:** Минимальные остатки, прайс-листы поставщиков
- **Результат:** Заказы поставщикам, договоры, приходные накладные

**UC18: Учёт финансов**
- **Актёр:** Бухгалтер
- **Описание:** Ведение учёта всех финансовых операций компании
- **Исходная информация:** Данные о продажах, расходах, зарплатах
- **Результат:** Финансовые отчёты, анализ прибыли и убытков

---

## 2. Диаграмма базы данных в нотации IDEF1X

### 2.1. Описание сущностей

**Основные сущности информационной системы KinoYikes:**

| **Сущность** | **Описание** | **Ключевые атрибуты** |
|--------------|--------------|------------------------|
| **CINEMA** | Кинотеатр сети | cinema_id (PK), name, address, phone |
| **HALL** | Зал в кинотеатре | hall_id (PK), cinema_id (FK), capacity |
| **MOVIE** | Фильм | movie_id (PK), title, genre, duration_minutes |
| **SESSION** | Киносеанс | session_id (PK), movie_id (FK), hall_id (FK) |
| **TICKET** | Билет | ticket_id (PK), session_id (FK), price |
| **SEAT** | Место в зале | seat_id (PK), hall_id (FK), row_number |
| **CLIENT** | Клиент | client_id (PK), first_name, email |
| **EMPLOYEE** | Сотрудник | employee_id (PK), position, salary |
| **PRODUCT** | Товар (для бара/лавки) | product_id (PK), product_name, price |
| **SALE** | Продажа товара | sale_id (PK), total_amount |
| **SUPPLIER** | Поставщик | supplier_id (PK), company_name |
| **PURCHASE** | Закупка | purchase_id (PK), purchase_date, total_amount |
| **INVENTORY** | Складские остатки | inventory_id (PK), quantity |

### 2.2. Диаграмма IDEF1X

```mermaid
erDiagram
    CINEMA ||--o{ HALL : "has"
    CINEMA ||--o{ EMPLOYEE : "employs"
    CINEMA ||--o{ INVENTORY : "stores"
    
    HALL ||--o{ SEAT : "contains"
    HALL ||--o{ SESSION : "hosts"
    
    MOVIE ||--o{ SESSION : "shown_in"
    MOVIE }o--|| SUPPLIER : "licensed_by"
    
    SESSION ||--o{ TICKET : "sold_for"
    
    SEAT ||--o{ TICKET : "assigned_to"
    
    CLIENT ||--o{ TICKET : "purchases"
    CLIENT ||--o{ SALE : "buys"
    
    EMPLOYEE ||--o{ TICKET : "sells"
    EMPLOYEE ||--o{ SALE : "processes"
    EMPLOYEE ||--o{ PURCHASE : "creates"
    
    PRODUCT ||--o{ SALE_ITEM : "sold_in"
    PRODUCT ||--o{ INVENTORY : "tracked_in"
    PRODUCT }o--|| SUPPLIER : "supplied_by"
    
    SUPPLIER ||--o{ PURCHASE : "fulfills"
    
    PURCHASE ||--o{ PURCHASE_ITEM : "contains"
    PURCHASE_ITEM }o--|| PRODUCT : "includes"
    
    SALE ||--o{ SALE_ITEM : "contains"
    SALE_ITEM }o--|| PRODUCT : "includes"
    
    CINEMA {
        int cinema_id PK
        string name
        string address
        string phone
        string email
        date opening_date
    }
    
    HALL {
        int hall_id PK
        int cinema_id FK
        string hall_name
        int capacity
        string hall_type
        boolean is_3d
        boolean is_imax
    }
    
    SEAT {
        int seat_id PK
        int hall_id FK
        int row_number
        int seat_number
        string seat_type
        boolean is_vip
    }
    
    MOVIE {
        int movie_id PK
        int supplier_id FK
        string title
        string genre
        int duration_minutes
        string director
        date release_date
        string rating
        decimal license_cost
        date license_start
        date license_end
    }
    
    SESSION {
        int session_id PK
        int movie_id FK
        int hall_id FK
        datetime session_datetime
        decimal base_price
        int available_seats
        string session_type
    }
    
    TICKET {
        int ticket_id PK
        int session_id FK
        int seat_id FK
        int client_id FK
        int employee_id FK
        datetime purchase_datetime
        decimal price
        string payment_method
        string ticket_status
        string booking_code
    }
    
    CLIENT {
        int client_id PK
        string first_name
        string last_name
        string email
        string phone
        date birth_date
        date registration_date
        int loyalty_points
    }
    
    EMPLOYEE {
        int employee_id PK
        int cinema_id FK
        string first_name
        string last_name
        string position
        decimal salary
        date hire_date
        string phone
        string email
        string department
    }
    
    PRODUCT {
        int product_id PK
        int supplier_id FK
        string product_name
        string category
        decimal price
        decimal cost
        string unit
        int min_stock_level
    }
    
    SALE {
        int sale_id PK
        int client_id FK
        int employee_id FK
        datetime sale_datetime
        decimal total_amount
        string payment_method
    }
    
    SALE_ITEM {
        int sale_item_id PK
        int sale_id FK
        int product_id FK
        int quantity
        decimal unit_price
        decimal subtotal
    }
    
    INVENTORY {
        int inventory_id PK
        int cinema_id FK
        int product_id FK
        int quantity
        date last_updated
        string storage_location
    }
    
    SUPPLIER {
        int supplier_id PK
        string company_name
        string contact_person
        string phone
        string email
        string address
        string supplier_type
    }
    
    PURCHASE {
        int purchase_id PK
        int supplier_id FK
        int employee_id FK
        date purchase_date
        decimal total_amount
        string status
        date delivery_date
    }
    
    PURCHASE_ITEM {
        int purchase_item_id PK
        int purchase_id FK
        int product_id FK
        int quantity
        decimal unit_cost
        decimal subtotal
    }
```

### 2.3. Описание связей

| **Связь** | **Тип** | **Описание** |
|-----------|---------|--------------|
| CINEMA → HALL | 1:N | Один кинотеатр содержит несколько залов |
| HALL → SEAT | 1:N | Один зал содержит множество мест |
| HALL → SESSION | 1:N | В одном зале проходят множество сеансов |
| MOVIE → SESSION | 1:N | Один фильм показывается на множестве сеансов |
| SESSION → TICKET | 1:N | На один сеанс продаётся множество билетов |
| CLIENT → TICKET | 1:N | Один клиент может купить множество билетов |
| EMPLOYEE → TICKET | 1:N | Один сотрудник может продать множество билетов |
| SUPPLIER → MOVIE | 1:N | Один поставщик лицензирует множество фильмов |
| SUPPLIER → PRODUCT | 1:N | Один поставщик поставляет множество товаров |
| PRODUCT → INVENTORY | 1:N | Один товар отслеживается в складских записях |

---

## 3. Макеты окон информационной системы

### 3.1. Макет для Клиента - Главная страница

| **Элемент интерфейса** | **Описание** | **Функционал** |
|-------------------------|--------------|----------------|
| **Шапка сайта** | Логотип KinoYikes, меню навигации | Переход по разделам, авторизация |
| Мой профиль | Кнопка доступа к профилю | Управление аккаунтом, история заказов |
| Корзина | Иконка корзины с количеством товаров | Просмотр выбранных билетов/товаров |
| Выход | Кнопка выхода из системы | Завершение сессии пользователя |
| **Навигационное меню** | | |
| Расписание | Вкладка с расписанием сеансов | Просмотр всех доступных сеансов |
| Фильмы | Каталог всех фильмов | Информация о фильмах в прокате |
| Акции | Специальные предложения | Скидки и промо-акции |
| О нас | Информация о сети кинотеатров | Контакты, адреса, правила |
| **Фильтры поиска** | | |
| Выбор даты | Календарь с датами | Фильтрация сеансов по дате |
| Выбор кинотеатра | Выпадающий список кинотеатров | Фильтрация по локации |
| Жанр | Фильтр по жанрам | Боевик, Комедия, Драма, Триллер |
| Формат | Выбор формата показа | 2D, 3D, IMAX |
| **Карточка фильма** | | |
| Постер | Изображение постера фильма | Визуальное представление |
| Название | Название фильма | Основная информация |
| Жанр | Жанр фильма | Категория фильма |
| Рейтинг | Оценка 1-10 | Средний рейтинг пользователей |
| Длительность | Время в минутах | Продолжительность фильма |
| Кнопка "Купить билет" | Основное действие | Переход к выбору сеанса |

### 3.2. Макет для Кассира - Рабочее место

| **Раздел** | **Элементы** | **Описание** |
|------------|--------------|--------------|
| **Шапка** | Кассир: ФИО | ФИО текущего кассира |
| | Смена: Время | Время работы смены |
| **Быстрые действия** | | |
| | 🎫 [Продать билет] | Открыть окно продажи билетов |
| | 🍿 [Продать товар] | Открыть окно продажи товаров |
| | ↩️ [Возврат билета] | Обработка возврата |
| | 📊 [Отчёт смены] | Генерация отчёта за смену |
| **Таблица сеансов** | Фильм, Время, Зал, Цена | Список доступных сеансов с кнопкой [Выбрать] |
| **Корзина** | Позиции заказа | Билеты и товары в текущем заказе |
| | Итого | Общая сумма заказа |
| | Оплата | 💳 [Оплата картой] 💵 [Наличные] |
| **Статистика смены** | Продано билетов, Выручка | Текущие показатели за смену |

### 3.3. Макет для Администратора - Управление расписанием

#### Фильтры

| **Поле** | **Значение** |
|----------|--------------|
| Период | 📅 Выбор диапазона дат |
| Кинотеатр | 🏢 Выпадающий список: Все / Central / Plaza / Mall |
| Зал | 🎭 Выпадающий список: Все / Зал 1 / Зал 2 / Зал 3 |

#### Таблица расписания сеансов

| **Время** | **Зал 1** | **Зал 2** | **Зал 3** |
|-----------|-----------|-----------|-----------|
| **10:00** | Фильм 1<br>45/100 мест<br>[✏️ Изменить] | Фильм 3<br>78/80 мест<br>[✏️ Изменить] | —<br><br>[➕ Добавить] |
| **13:00** | Фильм 2<br>12/100 мест<br>[✏️ Изменить] | —<br><br>[➕ Добавить] | Фильм 4<br>56/120 мест<br>[✏️ Изменить] |
| **16:00** | —<br><br>[➕ Добавить] | Фильм 1<br>89/100 мест<br>[✏️ Изменить] | Фильм 3<br>102/120 мест<br>[✏️ Изменить] |

**Легенда:** XX/YY - продано мест / всего мест

#### Форма создания сеанса

| **Поле** | **Ввод** |
|----------|----------|
| Фильм | Выпадающий список [Выбрать из списка ▼] |
| Зал | Выпадающий список [Выбрать зал ▼] |
| Дата | Календарь [__.__.____] 📅 |
| Время | Поле ввода [__:__] ⏰ |
| Базовая цена | Поле ввода [___] ₽ |
| Тип сеанса | ○ Обычный  ○ Премьера  ○ VIP |
| **Действия** | [💾 Создать сеанс] [❌ Отмена] |

### 3.4. Макет для Менеджера по закупкам

#### Складские остатки

| **Товар** | **Остаток** | **Min** | **Статус** |
|-----------|-------------|---------|------------|
| Попкорн 100г | 45 шт | 50 | 🔴 Заказать |
| Кола 0.5л | 120 шт | 100 | 🟢 В норме |
| Начос | 25 шт | 30 | 🟡 Низкий |
| Постеры | 8 шт | 10 | 🟡 Низкий |

**Действия:** [📦 Создать заказ] [📊 Полный отчёт]

#### Форма создания заказа

| **Поле** | **Значение** |
|----------|--------------|
| Поставщик | Выпадающий список [Выбрать ▼] |
| Дата доставки | Календарь [__.__.____] 📅 |
| **Товары в заказе** | |
| Товар 1 | Попкорн 100г  x [100] шт  = 5000₽  [❌ Удалить] |
| Товар 2 | Кола 0.5л  x [50] шт  = 2500₽  [❌ Удалить] |
| | [➕ Добавить товар] |
| **Итого к оплате** | **7500₽** |
| **Действия** | [💾 Оформить заказ] [❌ Отмена] |

#### Заказ прав на фильмы

| **Фильм** | **Период** | **Стоимость** |
|-----------|------------|---------------|
| Новинка 2025 | 01-31.11.2025 | 150 000₽ |
| Блокбастер | 15.10-15.11.2025 | 200 000₽ |

**Действие:** [🎬 Заказать права на фильм]

### 3.5. Макет для Бухгалтера

#### Финансовая сводка за месяц

| **Категория** | **Сумма** |
|---------------|-----------|
| **Доходы** | |
| 💰 Выручка от билетов | 2 450 000₽ |
| 🍿 Выручка от товаров | 680 000₽ |
| **Итого доходы** | **3 130 000₽** |
| **Расходы** | |
| Лицензии фильмов | 850 000₽ |
| Зарплата персонала | 620 000₽ |
| Закупка товаров | 180 000₽ |
| Аренда и коммунальные | 250 000₽ |
| Прочие расходы | 95 000₽ |
| **Итого расходы** | **1 995 000₽** |
| **📈 Чистая прибыль** | **1 135 000₽** |

**Действия:** [📄 Детальный отчёт] [📊 Экспорт в Excel]

#### Расчёт зарплаты

| **Сотрудник** | **Должность** | **Оклад** | **К выплате** |
|---------------|---------------|-----------|---------------|
| Иванов И.И. | Кассир | 45 000₽ | 39 150₽ |
| Петров П.П. | Администратор | 60 000₽ | 52 200₽ |
| Сидорова С.С. | Кассир | 45 000₽ | 39 150₽ |

**Действия:** [💳 Выплатить зарплату] [📊 Ведомость]

---

## 4. Диаграмма классов (Class Diagram)

### 4.1. Описание основных классов

**Диаграмма классов** информационной системы KinoYikes включает следующие основные классы, организованные по подсистемам:

#### Классы предметной области:
- **Cinema** - кинотеатр
- **Hall** - зал
- **Seat** - место
- **Movie** - фильм
- **Session** - сеанс
- **Ticket** - билет

#### Классы пользователей (иерархия наследования):
- **User** (абстрактный) - базовый класс пользователя
- **Client** - клиент
- **Employee** (абстрактный) - сотрудник (базовый)
  - **Cashier** - кассир
  - **Administrator** - администратор
  - **PurchaseManager** - менеджер по закупкам
  - **Accountant** - бухгалтер
  - **HRSpecialist** - HR-специалист
  - **Director** - директор

#### Классы товаров и продаж:
- **Product** - товар
- **Sale** - продажа
- **SaleItem** - элемент продажи

#### Классы закупок:
- **Supplier** - поставщик
- **Purchase** - закупка
- **PurchaseItem** - элемент закупки
- **Inventory** - складской учёт

#### Служебные классы:
- **Payment** - платёж
- **Report** - отчёт
- **Schedule** - расписание

### 4.2. Диаграмма классов

```mermaid
classDiagram
    class Cinema {
        -int cinemaId
        -string name
        -string address
        -string phone
        -string email
        -Date openingDate
        +addHall(Hall) void
        +removeHall(int) void
        +getHalls() List~Hall~
        +getRevenue(Date, Date) decimal
    }
    
    class Hall {
        -int hallId
        -string hallName
        -int capacity
        -string hallType
        -boolean is3D
        -boolean isIMAX
        +addSeat(Seat) void
        +getSeat(int, int) Seat
        +getAvailableSeats(int) int
        +createSession(Movie, DateTime, decimal) Session
    }
    
    class Seat {
        -int seatId
        -int rowNumber
        -int seatNumber
        -string seatType
        -boolean isVIP
        +isAvailable(int) boolean
        +reserve() void
        +release() void
        +getPrice() decimal
    }
    
    class Movie {
        -int movieId
        -string title
        -string genre
        -int durationMinutes
        -string director
        -Date releaseDate
        -string rating
        -decimal licenseCost
        -Date licenseStart
        -Date licenseEnd
        +isLicenseValid() boolean
        +getDuration() int
        +getInfo() string
    }
    
    class Session {
        -int sessionId
        -DateTime sessionDateTime
        -decimal basePrice
        -int availableSeats
        -string sessionType
        +sellTicket(Seat, Client, Employee) Ticket
        +cancelTicket(int) void
        +updateAvailableSeats() void
        +getOccupancy() decimal
        +canBook() boolean
    }
    
    class Ticket {
        -int ticketId
        -DateTime purchaseDateTime
        -decimal price
        -string paymentMethod
        -string ticketStatus
        -string bookingCode
        +generateBookingCode() string
        +cancel() void
        +refund() Payment
        +validate() boolean
        +print() void
    }
    
    class User {
        <<abstract>>
        -int userId
        -string firstName
        -string lastName
        -string email
        -string phone
        -string passwordHash
        +login(string, string) boolean
        +logout() void
        +updateProfile() void
        +changePassword(string) void
    }
    
    class Client {
        -Date birthDate
        -Date registrationDate
        -int loyaltyPoints
        +buyTicket(Session, Seat) Ticket
        +viewSchedule() List~Session~
        +addLoyaltyPoints(int) void
        +getBookingHistory() List~Ticket~
        +leaveReview(Movie, int, string) void
    }
    
    class Employee {
        <<abstract>>
        -string position
        -decimal salary
        -Date hireDate
        -string department
        +clockIn() void
        +clockOut() void
        +getWorkHours() int
        +generateReport() Report
    }
    
    class Cashier {
        -int salesCount
        -decimal dailyRevenue
        +sellTicket(Session, Seat, Client) Ticket
        +sellProduct(Product, int, Client) Sale
        +processPayment(decimal, string) Payment
        +processRefund(Ticket) void
        +getDailyReport() Report
    }
    
    class Administrator {
        -string accessLevel
        +createSession(Hall, Movie, DateTime, decimal) Session
        +updateSession(Session) void
        +cancelSession(int) void
        +manageSchedule() Schedule
        +monitorHalls() List~Hall~
        +generateOccupancyReport() Report
    }
    
    class PurchaseManager {
        +createPurchaseOrder(Supplier, List~PurchaseItem~) Purchase
        +approvePurchase(int) void
        +orderMovie(Movie, Supplier) void
        +checkInventory() List~Inventory~
        +requestRestock(Product, int) void
        +analyzeSuppliers() Report
    }
    
    class Accountant {
        -string department
        +recordTransaction(decimal, string) void
        +calculateSalary(Employee) decimal
        +generateFinancialReport(Date, Date) Report
        +processTaxes() void
        +auditAccounts() Report
        +generatePayroll() List~Payment~
    }
    
    class HRSpecialist {
        +hireEmployee(Employee) void
        +terminateEmployee(int) void
        +createVacancy(string, string) void
        +scheduleTraining(string, Date) void
        +evaluatePerformance(Employee) Report
        +managePayroll() void
    }
    
    class Director {
        +viewDashboard() Report
        +analyzeKPI() Report
        +makeStrategicDecision(string) void
        +approveExpense(decimal) boolean
        +reviewFinancials(Date, Date) Report
        +setCompanyGoals(List~string~) void
    }
    
    class Product {
        -int productId
        -string productName
        -string category
        -decimal price
        -decimal cost
        -string unit
        -int minStockLevel
        +updatePrice(decimal) void
        +checkStock() int
        +needsRestock() boolean
        +getProfit() decimal
    }
    
    class Sale {
        -int saleId
        -DateTime saleDateTime
        -decimal totalAmount
        -string paymentMethod
        +addItem(Product, int, decimal) void
        +removeItem(int) void
        +calculateTotal() decimal
        +processPayment(Payment) boolean
        +generateReceipt() void
    }
    
    class SaleItem {
        -int saleItemId
        -int quantity
        -decimal unitPrice
        -decimal subtotal
        +calculateSubtotal() decimal
        +updateQuantity(int) void
    }
    
    class Supplier {
        -int supplierId
        -string companyName
        -string contactPerson
        -string phone
        -string email
        -string address
        -string supplierType
        +createContract(Date, Date) void
        +getProducts() List~Product~
        +getMovies() List~Movie~
        +getRating() decimal
    }
    
    class Purchase {
        -int purchaseId
        -Date purchaseDate
        -decimal totalAmount
        -string status
        -Date deliveryDate
        +addItem(Product, int, decimal) void
        +approve() void
        +receive() void
        +calculateTotal() decimal
        +updateInventory() void
    }
    
    class PurchaseItem {
        -int purchaseItemId
        -int quantity
        -decimal unitCost
        -decimal subtotal
        +calculateSubtotal() decimal
    }
    
    class Inventory {
        -int inventoryId
        -int quantity
        -Date lastUpdated
        -string storageLocation
        +addStock(int) void
        +removeStock(int) void
        +checkLevel() int
        +needsRestock() boolean
        +updateLocation(string) void
    }
    
    class Payment {
        -int paymentId
        -decimal amount
        -string paymentMethod
        -DateTime paymentDateTime
        -string status
        -string transactionId
        +process() boolean
        +refund() boolean
        +verify() boolean
        +generateReceipt() void
    }
    
    class Report {
        -int reportId
        -string reportType
        -DateTime generatedAt
        -string generatedBy
        -string content
        +generate() void
        +export(string) void
        +print() void
        +save() void
    }
    
    class Schedule {
        -int scheduleId
        -Date startDate
        -Date endDate
        +addSession(Session) void
        +removeSession(int) void
        +getSessions(Date) List~Session~
        +optimize() void
        +validate() boolean
    }
    
    %% Отношения наследования
    User <|-- Client
    User <|-- Employee
    Employee <|-- Cashier
    Employee <|-- Administrator
    Employee <|-- PurchaseManager
    Employee <|-- Accountant
    Employee <|-- HRSpecialist
    Employee <|-- Director
    
    %% Композиция и агрегация
    Cinema "1" *-- "1..*" Hall : contains
    Hall "1" *-- "1..*" Seat : contains
    Hall "1" o-- "0..*" Session : hosts
    
    %% Ассоциации
    Movie "1" -- "0..*" Session : shown in
    Session "1" -- "0..*" Ticket : sold for
    Seat "1" -- "0..*" Ticket : assigned
    Client "1" -- "0..*" Ticket : purchases
    Cashier "1" -- "0..*" Ticket : sells
    
    Cinema "1" -- "1..*" Employee : employs
    Cinema "1" -- "0..*" Inventory : stores
    
    Client "1" -- "0..*" Sale : makes
    Cashier "1" -- "0..*" Sale : processes
    
    Sale "1" *-- "1..*" SaleItem : contains
    SaleItem "0..*" -- "1" Product : includes
    
    Supplier "1" -- "0..*" Movie : licenses
    Supplier "1" -- "0..*" Product : supplies
    Supplier "1" -- "0..*" Purchase : fulfills
    
    Purchase "1" *-- "1..*" PurchaseItem : contains
    PurchaseItem "0..*" -- "1" Product : orders
    
    PurchaseManager "1" -- "0..*" Purchase : creates
    
    Product "1" -- "0..*" Inventory : tracked in
    
    Ticket "1" -- "1" Payment : paid by
    Sale "1" -- "1" Payment : paid by
    
    Employee "1" -- "0..*" Report : generates
    
    Administrator "1" -- "1..*" Schedule : manages
    Schedule "1" -- "0..*" Session : organizes
```

### 4.3. Пояснения к диаграмме классов

#### 4.3.1. Иерархия наследования

**Базовый класс User:**
- Абстрактный класс, содержащий общие атрибуты всех пользователей системы
- От него наследуются `Client` (клиент) и `Employee` (сотрудник)
- Инкапсулирует базовую функциональность: авторизация, управление профилем, смена пароля

**Иерархия сотрудников:**
- `Employee` - абстрактный базовый класс для всех типов сотрудников
- Содержит общие поля: position (должность), salary (зарплата), hireDate (дата найма)
- Конкретные классы наследуют базовую функциональность и добавляют специфичные методы:
  - `Cashier` - методы продажи билетов и товаров
  - `Administrator` - методы управления расписанием и залами
  - `PurchaseManager` - методы управления закупками и складом
  - `Accountant` - методы финансового учёта и отчётности
  - `HRSpecialist` - методы управления персоналом
  - `Director` - методы стратегического управления и аналитики

#### 4.3.2. Композиция (жёсткая связь)

Отношение **композиции** (solid diamond ◆) используется, когда класс-часть не может существовать без класса-целого:

- **Cinema ◆→ Hall**: Кинотеатр содержит залы. Залы не существуют отдельно от кинотеатра.
- **Hall ◆→ Seat**: Зал содержит места. Места принадлежат конкретному залу и не существуют отдельно.
- **Sale ◆→ SaleItem**: Продажа содержит элементы продажи. Элементы не существуют без самой продажи.
- **Purchase ◆→ PurchaseItem**: Закупка содержит элементы закупки. Элементы неотделимы от закупки.

#### 4.3.3. Агрегация (мягкая связь)

Отношение **агрегации** (hollow diamond ◇) используется, когда класс-часть может существовать независимо:

- **Hall ◇→ Session**: Зал проводит сеансы, но сеансы могут существовать как концептуальные объекты независимо от зала.

#### 4.3.4. Ассоциации

**Основные бизнес-процессы:**

| **Связь** | **Мультипликативность** | **Описание** |
|-----------|-------------------------|--------------|
| Movie → Session | 1:N | Один фильм показывается на многих сеансах |
| Session → Ticket | 1:N | На один сеанс продаётся много билетов |
| Client → Ticket | 1:N | Один клиент покупает много билетов |
| Cashier → Ticket | 1:N | Один кассир продаёт много билетов |
| Seat → Ticket | 1:N | Одно место может быть продано на разные сеансы |

**Продажи товаров:**

| **Связь** | **Мультипликативность** | **Описание** |
|-----------|-------------------------|--------------|
| Client → Sale | 1:N | Клиент совершает покупки |
| Cashier → Sale | 1:N | Кассир обрабатывает продажи |
| Product → SaleItem | 1:N | Товар включается в элементы продаж |

**Закупки:**

| **Связь** | **Мультипликативность** | **Описание** |
|-----------|-------------------------|--------------|
| Supplier → Movie | 1:N | Поставщик лицензирует фильмы |
| Supplier → Product | 1:N | Поставщик поставляет товары |
| Supplier → Purchase | 1:N | Поставщик выполняет закупки |
| PurchaseManager → Purchase | 1:N | Менеджер создаёт закупки |

**Складской учёт:**

| **Связь** | **Мультипликативность** | **Описание** |
|-----------|-------------------------|--------------|
| Product → Inventory | 1:N | Товар отслеживается в складских записях |
| Cinema → Inventory | 1:N | Кинотеатр хранит товарные запасы |

**Платежи и отчёты:**

| **Связь** | **Мультипликативность** | **Описание** |
|-----------|-------------------------|--------------|
| Ticket → Payment | 1:1 | Билет оплачивается платежом |
| Sale → Payment | 1:1 | Продажа оплачивается платежом |
| Employee → Report | 1:N | Сотрудник генерирует отчёты |

**Управление расписанием:**

| **Связь** | **Мультипликативность** | **Описание** |
|-----------|-------------------------|--------------|
| Administrator → Schedule | 1:N | Администратор управляет расписанием |
| Schedule → Session | 1:N | Расписание организует сеансы |

#### 4.3.5. Уровни видимости

В диаграмме классов используются следующие уровни видимости:

| **Символ** | **Уровень** | **Описание** | **Пример** |
|------------|-------------|--------------|------------|
| **-** | private | Доступ только внутри класса | `-int cinemaId` |
| **+** | public | Доступ из любой части программы | `+addHall(Hall) void` |
| **#** | protected | Доступ внутри класса и производных классов | Не используется в данной диаграмме |
| **~** | package | Доступ внутри пакета | Не используется в данной диаграмме |

#### 4.3.6. Основные методы классов

**Классы предметной области:**

**Cinema:**
- `addHall(Hall)` - добавляет новый зал в кинотеатр
- `getRevenue(Date, Date)` - рассчитывает выручку за период

**Session:**
- `sellTicket(Seat, Client, Employee)` - продаёт билет на сеанс
- `updateAvailableSeats()` - обновляет количество доступных мест
- `getOccupancy()` - возвращает процент заполняемости зала

**Ticket:**
- `generateBookingCode()` - генерирует уникальный код бронирования
- `cancel()` - отменяет бронирование билета
- `refund()` - оформляет возврат средств

**Классы сотрудников:**

**Cashier (Кассир):**
- `sellTicket(Session, Seat, Client)` - продаёт билет клиенту
- `sellProduct(Product, int, Client)` - продаёт товары
- `processPayment(decimal, string)` - обрабатывает платёж
- `processRefund(Ticket)` - оформляет возврат билета
- `getDailyReport()` - генерирует отчёт за смену

**Administrator (Администратор):**
- `createSession(Hall, Movie, DateTime, decimal)` - создаёт новый сеанс
- `updateSession(Session)` - обновляет информацию о сеансе
- `cancelSession(int)` - отменяет сеанс
- `manageSchedule()` - управляет расписанием сеансов
- `generateOccupancyReport()` - формирует отчёт о заполняемости залов

**PurchaseManager (Менеджер по закупкам):**
- `createPurchaseOrder(Supplier, List<PurchaseItem>)` - создаёт заказ поставщику
- `approvePurchase(int)` - утверждает закупку
- `orderMovie(Movie, Supplier)` - заказывает права на показ фильма
- `checkInventory()` - проверяет складские остатки
- `requestRestock(Product, int)` - запрашивает пополнение запасов

**Accountant (Бухгалтер):**
- `recordTransaction(decimal, string)` - записывает финансовую транзакцию
- `calculateSalary(Employee)` - рассчитывает зарплату сотрудника
- `generateFinancialReport(Date, Date)` - формирует финансовый отчёт за период
- `processTaxes()` - обрабатывает налоговую отчётность
- `generatePayroll()` - формирует ведомость выплаты зарплаты

**HRSpecialist (HR-специалист):**
- `hireEmployee(Employee)` - принимает на работу нового сотрудника
- `terminateEmployee(int)` - увольняет сотрудника
- `createVacancy(string, string)` - создаёт вакансию
- `scheduleTraining(string, Date)` - планирует обучение
- `evaluatePerformance(Employee)` - оценивает эффективность сотрудника

**Director (Директор):**
- `viewDashboard()` - просматривает панель управления с KPI
- `analyzeKPI()` - анализирует ключевые показатели эффективности
- `makeStrategicDecision(string)` - принимает стратегические решения
- `approveExpense(decimal)` - утверждает расходы
- `reviewFinancials(Date, Date)` - проверяет финансовые показатели

**Служебные классы:**

**Payment (Платёж):**
- `process()` - обрабатывает платёж
- `refund()` - возвращает средства
- `verify()` - верифицирует платёж
- `generateReceipt()` - генерирует чек

**Report (Отчёт):**
- `generate()` - генерирует отчёт
- `export(string)` - экспортирует отчёт в указанный формат
- `print()` - печатает отчёт
- `save()` - сохраняет отчёт

**Inventory (Складской учёт):**
- `addStock(int)` - добавляет товар на склад
- `removeStock(int)` - списывает товар со склада
- `checkLevel()` - проверяет текущий уровень запасов
- `needsRestock()` - определяет необходимость пополнения

---

## Выводы

В процессе выполнения практической работы были достигнуты следующие результаты:

### 1. Построена диаграмма вариантов использования

Диаграмма показывает взаимодействие **7 типов актёров** с **27 вариантами использования** системы:
- Клиент: просмотр расписания, покупка билетов и товаров
- Кассир: продажи, возвраты, формирование отчётов
- Администратор: управление расписанием и залами
- Менеджер по закупкам: управление закупками и складом
- Бухгалтер: финансовый учёт и отчётность
- HR-специалист: управление персоналом
- Директор: стратегическое управление и аналитика

### 2. Разработана диаграмма базы данных в нотации IDEF1X

Диаграмма включает:
- **14 основных сущностей** предметной области
- Связи между сущностями с указанием мультипликативности (1:1, 1:N)
- Полный набор атрибутов для каждой сущности с типами данных
- Первичные ключи (PK) и внешние ключи (FK)
- Правильное отображение зависимостей между сущностями

### 3. Созданы макеты пользовательских интерфейсов

Разработаны макеты для всех ключевых актёров системы в виде структурированных таблиц:
- Интерфейс клиента (главная страница, покупка билетов)
- Рабочее место кассира (продажи, корзина, статистика смены)
- Панель администратора (управление расписанием, создание сеансов)
- Интерфейс менеджера по закупкам (складские остатки, создание заказов)
- Панель бухгалтера (финансовая сводка, расчёт зарплаты, налоги)

### 4. Построена полная диаграмма классов UML

Диаграмма демонстрирует:

**Иерархию классов:**
- Абстрактный базовый класс `User` с наследниками `Client` и `Employee`
- Абстрактный класс `Employee` с 6 специализированными классами сотрудников
- Правильное использование абстракции для общей функциональности

**Типы отношений:**
- **Композиция** (◆): Cinema-Hall-Seat, Sale-SaleItem, Purchase-PurchaseItem
- **Агрегация** (◇): Hall-Session
- **Ассоциация** (→): более 15 связей между классами с правильной мультипликативностью
- **Наследование** (△): иерархия User и Employee

**Структуру классов:**
- 22 класса с полным описанием атрибутов и методов
- Правильное использование уровней видимости (-, +)
- Указание типов данных для полей и методов
- Указание параметров методов

### Применённые принципы ООП

**Инкапсуляция:**
- Все атрибуты объявлены приватными (-) 
- Доступ к данным обеспечивается через публичные методы (+)

**Наследование:**
- Построена иерархия классов User → Employee → специализированные роли
- Повторное использование кода через базовые классы
- Расширение функциональности в производных классах

**Полиморфизм:**
- Абстрактные классы User и Employee определяют общий интерфейс
- Производные классы реализуют специфическую функциональность

**Разделение ответственности:**
- Каждый класс имеет чётко определённую область ответственности
- Классы организованы по подсистемам (продажи, закупки, учёт)

### Преимущества разработанной архитектуры

1. **Масштабируемость:** Система легко расширяется добавлением новых типов сотрудников, товаров, отчётов
2. **Поддерживаемость:** Чёткое разделение классов и обязанностей упрощает внесение изменений
3. **Повторное использование:** Базовые классы используются для создания специализаций
4. **Соответствие предметной области:** Структура классов отражает реальные бизнес-процессы кинотеатра

### Практическое применение

Разработанная информационная система KinoYikes обеспечивает:
- Автоматизацию всех критически важных процессов сети кинотеатров
- Удобные интерфейсы для всех категорий пользователей
- Полный цикл управления от продажи билетов до стратегического планирования
- Интеграцию всех подсистем через общую базу данных

---

**© 2025 Практическая работа №4 | Информационная система KinoYikes**
