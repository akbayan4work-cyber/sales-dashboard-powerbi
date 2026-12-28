# RetailHub: аналитика e-commerce

Дашборд Power BI для руководителя розничной компании: продажи, склады, клиенты и персонал в одном отчёте.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square) ![DAX](https://img.shields.io/badge/DAX-1F4E79?style=flat-square) ![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

[Открыть отчёт в PDF](%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D1%82%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D0%B9%20%D0%BE%D1%82%D1%87%D0%B5%D1%82.pdf)

![Продажи и прибыль](images/02-sales.png)

> Учебный проект. Компания, клиенты и сотрудники вымышлены.

## Задача

Собрать разрозненные таблицы интернет-магазина в одну модель и ответить на пять вопросов руководства: где проседают продажи, как устроена доставка, сколько заказов возвращают, есть ли сезонность и где узкие места в штате.

## Ключевые показатели

| Выручка | Заказы | Средний чек | Возвраты | Клиенты | Сотрудники |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 227,2 млн ₸ | 2 001 | 144,4 тыс. ₸ | 17% | 201 | 101 |

Период данных: 29 января 2024 – 28 января 2025 года.

## Главные выводы

| Что видно в данных | Цифры |
|---|---|
| Больше половины выручки дают две категории | Electronics 28% и Accessories 24% |
| Слабее всего продаётся косметика | 27,9 млн ₸, 12% выручки |
| Продажи сильнее всего в октябре, слабее всего в декабре | 21,1 млн ₸ против 16,6 млн ₸ |
| Возвращают каждый шестой заказ | 340 из 2 001 (17%) |
| Самый большой штат не даёт самой большой выручки | склад № 7: 18 сотрудников и 5-е место по выручке из 10 |
| Склад № 4 справляется малым составом | 5 сотрудников и 2-е место по выручке |

## Рекомендации

1. **Готовить запас к октябрю.** Заранее пополнять ходовые товары, прежде всего планшеты и джинсы, а к январю и августу снижать объём закупок.
2. **Перераспределить персонал.** Часть сотрудников склада № 7 перевести на более загруженные склады, например № 4 и № 9.

## Страницы отчёта

<details open>
<summary><b>Логистика и склады</b>: остатки, выручка складов, тарифы доставки</summary>

![Логистика и склады](images/03-logistics.png)
</details>

<details open>
<summary><b>Клиенты и регионы</b>: география, активность городов, новые клиенты</summary>

![Клиенты и регионы](images/04-clients.png)
</details>

<details>
<summary><b>Сотрудники и эффективность</b>: штат, фонд оплаты труда, выручка на человека</summary>

![Сотрудники и эффективность](images/05-staff.png)
</details>

<details>
<summary><b>Главная страница</b>: навигация по отчёту</summary>

![Главная страница](images/01-cover.png)
</details>

## Модель данных

Данные загружены из MySQL. Основные связи модели:

```mermaid
erDiagram
    CLIENTS ||--o{ ORDERS : "client_id"
    ORDER_STATUS ||--o{ ORDERS : "status_id"
    ORDERS ||--o{ SALES : "order_id"
    NOMENCLATURE ||--o{ SALES : "item_id"
    NOMENCLATURE ||--o{ STOCKS : "item_id"
    WAREHOUSES ||--o{ STOCKS : "warehouse_id"
    WAREHOUSES ||--o{ STAFF : "warehouse_id"
    WAREHOUSES ||--o{ WAREHOUSE_REVENUE : "warehouse_id"
```

## Примеры мер DAX

В отчёте 18 мер, собранных в отдельной таблице.

```dax
Себестоимость =
SUMX (
    'Student public_sales',
    'Student public_sales'[quantity] * RELATED ( 'Student public_items'[price] )
)

Средний чек =
AVERAGEX (
    VALUES ( 'Student public_orders'[order_id] ),
    CALCULATE ( SUM ( 'Student public_sales'[sale_amount] ) )
)

Доля возвратов =
DIVIDE (
    CALCULATE (
        COUNTROWS ( 'Student public_orders' ),
        'Student public_order_status'[status_name] = "Returned"
    ),
    COUNTROWS ( 'Student public_orders' ),
    0
)
```

## Как считаются показатели

- **Выручка:** сумма продаж по всем заказам.
- **Себестоимость:** количество проданных товаров, умноженное на цену из справочника.
- **Затраты на доставку:** базовые тарифы и дополнительные расходы из справочника тарифов.
- **Доля возвратов:** заказы со статусом Returned, делённые на все заказы.

---

Дашборд, модель и меры DAX разработаны мной. README подготовлен с помощью Claude.

**Автор:** Акбаян Молдашова, аналитик данных · [другие проекты](https://github.com/akbayan4work-cyber?tab=repositories)
