# Етап 4. ER-діаграма

## Сутності та атрибути

### customers (Клієнти)
- **customer_id** : INT, PK, AUTO_INCREMENT
- **name** : VARCHAR(100), NOT NULL
- **address** : VARCHAR(255), NOT NULL

### products (Товари)
- **product_id** : INT, PK, AUTO_INCREMENT
- **name** : VARCHAR(100), NOT NULL

### orders (Замовлення)
- **order_id** : INT, PK, AUTO_INCREMENT
- **customer_id** : INT, FK → customers(customer_id), NOT NULL
- **order_date** : DATE, NOT NULL

### order_items (Деталі замовлення)
- **order_item_id** : INT, PK, AUTO_INCREMENT
- **order_id** : INT, FK → orders(order_id), NOT NULL
- **product_id** : INT, FK → products(product_id), NOT NULL
- **quantity** : INT, NOT NULL

## Зв'язки (Relationships)

```
customers (1) ────── (N) orders
    Один клієнт може мати багато замовлень

orders (1) ────── (N) order_items
    Одне замовлення може містити багато позицій товарів

products (1) ────── (N) order_items
    Один товар може бути у багатьох деталях замовлень
```

## ER-діаграма (текстове представлення)

```
┌─────────────────┐       ┌──────────────────────┐
│   customers     │       │      orders           │
├─────────────────┤       ├──────────────────────┤
│ PK customer_id  │───┐   │ PK order_id           │
│    name         │   └──>│ FK customer_id         │
│    address      │       │    order_date          │
└─────────────────┘       └──────────┬─────────────┘
                                     │
                                     │ 1:N
                                     ▼
┌─────────────────┐       ┌──────────────────────┐
│   products      │       │    order_items        │
├─────────────────┤       ├──────────────────────┤
│ PK product_id   │───┐   │ PK order_item_id      │
│    name         │   └──>│ FK order_id            │
└─────────────────┘       │ FK product_id          │
                          │    quantity            │
                          └──────────────────────┘
```

> **Примітка:** Для створення візуальної ER-діаграми використовуйте MySQL Workbench:
> File → New Model → Add Diagram, або виконайте Reverse Engineer (Database → Reverse Engineer)
> після створення таблиць за допомогою SQL-скрипта з файлу p5_create_tables.sql.
