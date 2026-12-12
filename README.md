# Звіт з лабораторної роботи №5
**Керування БД, оптимізація продуктивності та автоматизація**

## Загальна інформація
- ПІБ студента: Кондратюк Дмитро Михайлович
- Група: ІПЗ-33
- Предметна область: інтернет-магазин «ТехноМарт», база `technomart`
- Рівень виконання: 3
- Репозиторій: https://github.com/tatshu33-bit/lab5

## Середовище
Результати нижче отримані на локальному PostgreSQL 16 (UTF-8). Запуск: `./scripts/run_lab5.sh`.

Для аналізу згенеровано тестові дані (`00_seed_perf_data.sql`): 50 015 клієнтів, 2 025 товарів, 300 031 замовлення, 900 047 позицій.

## 1. Аналіз продуктивності до та після оптимізації
Запити з `explain_queries.sql` виконувались двічі: перший прогін прогріває кеш, другий вимірюється.

| Запит | Індекс | До, мс | Після, мс | Покращення |
|---|---|---|---|---|
| Q1. Історія замовлень клієнта | `idx_orders_customer_date` | 26.178 | 0.312 | 98.8 % |
| Q2. Продажі одного товару | `idx_order_items_product_cover` | 52.068 | 3.430 | 93.4 % |
| Q3. Замовлення менеджерів за місяць | `idx_orders_date_status` | 23.424 | 8.181 | 65.1 % |
| Q4. Відкриті замовлення (частковий) | `idx_orders_open_date` | 39.822 | 10.686 | 73.2 % |
| Q5. Юридичні особи міста (частковий) | `idx_customers_company_city` | 4.899 | 0.022 | 99.6 % |

### Q1. Історія замовлень клієнта
До:

```
->  Parallel Seq Scan on orders o  (cost=0.00..5268.11 rows=4 width=17) (actual time=4.242..21.612 rows=3 loops=2)
               ->  Index Scan using order_items_order_id_product_id_key on order_items oi  (cost=0.42..15.99 rows=3 width=19) (actual time=0.017..0.024 rows=3 loops=6)
 Execution Time: 26.178 ms
```

Після:

```
->  Bitmap Heap Scan on orders o  (cost=4.47..27.75 rows=6 width=17) (actual time=0.025..0.043 rows=6 loops=1)
                           ->  Bitmap Index Scan on idx_orders_customer_date  (cost=0.00..4.47 rows=6 width=0) (actual time=0.014..0.014 rows=6 loops=1)
                     ->  Index Scan using order_items_order_id_product_id_key on order_items oi  (cost=0.42..15.98 rows=3 width=19) (actual time=0.015..0.022 rows=3 loops=6)
 Execution Time: 0.312 ms
```

### Q2. Продажі одного товару
До:

```
->  Index Scan using products_pkey on products p  (cost=0.28..8.29 rows=1 width=36) (actual time=0.011..0.015 rows=1 loops=1)
                           ->  Parallel Seq Scan on order_items oi  (cost=0.00..11416.74 rows=187 width=23) (actual time=0.059..44.285 rows=150 loops=3)
                           ->  Index Scan using orders_pkey on orders o  (cost=0.42..7.33 rows=1 width=13) (actual time=0.005..0.005 rows=1 loops=450)
 Execution Time: 52.068 ms
```

Після:

```
->  Index Scan using products_pkey on products p  (cost=0.28..8.29 rows=1 width=36) (actual time=0.010..0.011 rows=1 loops=1)
                     ->  Index Only Scan using idx_order_items_product_cover on order_items oi  (cost=0.42..20.25 rows=447 width=23) (actual time=0.016..0.074 rows=450 loops=1)
                     ->  Index Scan using orders_pkey on orders o  (cost=0.42..7.32 rows=1 width=13) (actual time=0.006..0.006 rows=1 loops=450)
 Execution Time: 3.430 ms
```

### Q3. Замовлення менеджерів за місяць
До:

```
->  Parallel Seq Scan on orders o  (cost=0.00..5709.33 rows=5169 width=13) (actual time=0.014..17.252 rows=4440 loops=2)
                                       ->  Seq Scan on employees e  (cost=0.00..1.10 rows=10 width=122) (actual time=0.009..0.010 rows=10 loops=2)
 Execution Time: 23.424 ms
```

Після:

```
->  Bitmap Heap Scan on orders o  (cost=127.72..3323.32 rows=8907 width=13) (actual time=0.947..5.207 rows=8880 loops=1)
                     ->  Bitmap Index Scan on idx_orders_date_status  (cost=0.00..125.49 rows=8907 width=0) (actual time=0.614..0.615 rows=8880 loops=1)
                     ->  Seq Scan on employees e  (cost=0.00..1.10 rows=10 width=122) (actual time=0.007..0.008 rows=10 loops=1)
 Execution Time: 8.181 ms
```

### Q4. Відкриті замовлення (частковий)
До:

```
->  Parallel Seq Scan on orders  (cost=0.00..5709.33 rows=7942 width=12) (actual time=0.016..29.107 rows=6898 loops=2)
 Execution Time: 39.822 ms
```

Після:

```
->  Bitmap Heap Scan on orders  (cost=159.53..3429.10 rows=13838 width=12) (actual time=1.011..6.310 rows=13797 loops=1)
         ->  Bitmap Index Scan on idx_orders_open_date  (cost=0.00..156.07 rows=13838 width=0) (actual time=0.665..0.665 rows=13797 loops=1)
 Execution Time: 10.686 ms
```

### Q5. Юридичні особи міста (частковий)
До:

```
Seq Scan on customers  (cost=0.00..1567.22 rows=1 width=42) (actual time=0.010..4.812 rows=3 loops=1)
 Execution Time: 4.899 ms
```

Після:

```
Index Scan using idx_customers_company_city on customers  (cost=0.13..8.15 rows=1 width=43) (actual time=0.012..0.013 rows=3 loops=1)
 Execution Time: 0.022 ms
```

## 2. Індекси та обґрунтування

```sql
-- ===== Рівень 1 =====
-- I1: Q1. Відбір замовлень клієнта вже відсортованих за датою (без окремого сортування).
CREATE INDEX IF NOT EXISTS idx_orders_customer_date ON orders (customer_id, order_date DESC);

-- I2: Q2. Пошук позицій за товаром; INCLUDE дозволяє читати кількість/ціну/знижку без звернення до таблиці
-- (index-only scan, якщо visibility map актуальна - див. VACUUM у 00_seed).
CREATE INDEX IF NOT EXISTS idx_order_items_product_cover
    ON order_items (product_id) INCLUDE (order_id, quantity, unit_price, discount);

-- I3: Q3. Діапазон дат + групування за статусом: статус у складі індексу, щоб не читати таблицю.
CREATE INDEX IF NOT EXISTS idx_orders_date_status ON orders (order_date, order_status);

-- ===== Рівень 2: часткові індекси =====
-- P1: лише відкриті замовлення (~15 % таблиці). Предикат збігається з умовою Q4, тому планувальник його використає.
CREATE INDEX IF NOT EXISTS idx_orders_open_date ON orders (order_date DESC)
    WHERE order_status IN ('pending', 'processing');

-- P2: юридичні особи - крихітна частка таблиці клієнтів.
CREATE INDEX IF NOT EXISTS idx_customers_company_city ON customers (city)
    WHERE customer_type = 'company';
```

- `idx_orders_customer_date`: замість паралельного перебору `orders` знаходяться лише замовлення потрібного клієнта.
- `idx_order_items_product_cover`: покриваючий індекс дає Index Only Scan по позиціях.
- `idx_orders_date_status`: відбирає замовлення за діапазоном дат.
- Часткові індекси містять тільки ті рядки, які потрібні запитам, тому значно менші за повні.

Порівняння розмірів:

```
index_name               |  size   
----------------------------------------+---------
 idx_orders_open_date (частковий)       | 336 kB
 повний індекс orders(order_date)       | 2128 kB
 idx_customers_company_city (частковий) | 16 kB
 повний індекс customers(city)          | 368 kB
(4 rows)
```

## 3. SQL-код представлень та тригерів
### 3.1. Представлення та RULES

```sql
-- Представлення 1: каталог товарів, доступних до замовлення
CREATE OR REPLACE VIEW v_product_catalog AS
SELECT p.product_id, p.product_name, c.category_name, s.company_name AS supplier_name,
       p.unit_price, p.units_in_stock,
       CASE WHEN p.unit_price >= 30000 THEN 'premium'
            WHEN p.unit_price >= 5000  THEN 'middle'
            ELSE 'budget' END AS price_segment
FROM products p
JOIN categories c ON c.category_id = p.category_id
LEFT JOIN suppliers s ON s.supplier_id = p.supplier_id
WHERE NOT p.discontinued AND p.units_in_stock > 0;

-- Представлення 2: рейтинг клієнтів усередині регіону (віконна функція над існуючим представленням ЛР №4)
CREATE OR REPLACE VIEW v_regional_customer_ranking AS
SELECT s.region_name, s.customer_id, s.contact_name, s.total_orders, s.total_amount,
       RANK() OVER (PARTITION BY s.region_name ORDER BY s.total_amount DESC) AS region_rank
FROM customer_orders_summary s
WHERE s.total_orders > 0;

-- Рівень 2: представлення з JOIN (не оновлюється автоматично) + правила UPDATE / INSERT / DELETE
CREATE OR REPLACE VIEW v_customer_contacts AS
SELECT c.customer_id, c.contact_name, c.company_name, c.email, c.phone, c.city, r.region_name
FROM customers c
LEFT JOIN regions r ON r.region_id = c.region_id;

-- UPDATE: змінюються лише контактні поля; customer_id та region_name через представлення змінити не можна
CREATE OR REPLACE RULE v_customer_contacts_upd AS
ON UPDATE TO v_customer_contacts
DO INSTEAD
    UPDATE customers
    SET contact_name = NEW.contact_name,
        email        = NEW.email,
        phone        = NEW.phone,
        city         = NEW.city
    WHERE customer_id = OLD.customer_id;

-- INSERT: тип клієнта визначається наявністю назви компанії
CREATE OR REPLACE RULE v_customer_contacts_ins AS
ON INSERT TO v_customer_contacts
DO INSTEAD
    INSERT INTO customers (contact_name, company_name, email, phone, city, customer_type)
    VALUES (NEW.contact_name, NEW.company_name, NEW.email, NEW.phone, NEW.city,
            CASE WHEN NEW.company_name IS NULL THEN 'individual' ELSE 'company' END);

-- DELETE: клієнтів з історією замовлень видаляти не можна - правило просто нічого не робить
CREATE OR REPLACE RULE v_customer_contacts_del AS
ON DELETE TO v_customer_contacts
DO INSTEAD NOTHING;
```

### 3.2. Логування та аудит

```sql
CREATE TABLE IF NOT EXISTS audit_log (
    audit_id        BIGSERIAL PRIMARY KEY,
    operation       VARCHAR(10)  NOT NULL CHECK (operation IN ('INSERT', 'UPDATE', 'DELETE')),
    table_name      VARCHAR(63)  NOT NULL,
    record_id       TEXT,
    old_values      JSONB,
    new_values      JSONB,
    changed_columns TEXT[],
    changed_by      VARCHAR(100) NOT NULL DEFAULT session_user,
    changed_at      TIMESTAMPTZ  NOT NULL DEFAULT now()
);
CREATE INDEX IF NOT EXISTS idx_audit_log_table_time ON audit_log (table_name, changed_at DESC);
COMMENT ON TABLE audit_log IS 'ЛР5: журнал змін (операція, таблиця, час, користувач, старі/нові значення)';

-- ===== Рівень 1: простий тригер логування INSERT/UPDATE для постачальників =====
-- SECURITY DEFINER: запис у журнал можливий навіть для ролей без прав на audit_log;
-- ім'я користувача беремо з session_user, бо current_user у такій функції - це власник.
CREATE OR REPLACE FUNCTION log_supplier_changes() RETURNS TRIGGER
LANGUAGE plpgsql SECURITY DEFINER SET search_path = public, pg_temp AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log (operation, table_name, record_id, new_values)
        VALUES ('INSERT', TG_TABLE_NAME, NEW.supplier_id::text, to_jsonb(NEW));
    ELSE
        INSERT INTO audit_log (operation, table_name, record_id, old_values, new_values)
        VALUES ('UPDATE', TG_TABLE_NAME, NEW.supplier_id::text, to_jsonb(OLD), to_jsonb(NEW));
    END IF;
    RETURN NEW;
END;
$$;

DROP TRIGGER IF EXISTS trg_supplier_log ON suppliers;
CREATE TRIGGER trg_supplier_log
AFTER INSERT OR UPDATE ON suppliers
FOR EACH ROW EXECUTE FUNCTION log_supplier_changes();

-- ===== Рівень 2: універсальний аудит INSERT / UPDATE / DELETE =====
-- Назва ключового стовпця передається аргументом тригера (TG_ARGV[0]), тому функція підходить для будь-якої таблиці.
CREATE OR REPLACE FUNCTION fn_audit_log() RETURNS TRIGGER
LANGUAGE plpgsql SECURITY DEFINER SET search_path = public, pg_temp AS $$
DECLARE
    v_pk      TEXT := TG_ARGV[0];
    v_changed TEXT[];
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log (operation, table_name, record_id, new_values)
        VALUES ('INSERT', TG_TABLE_NAME, to_jsonb(NEW) ->> v_pk, to_jsonb(NEW));
        RETURN NEW;
    ELSIF TG_OP = 'UPDATE' THEN
        IF to_jsonb(NEW) = to_jsonb(OLD) THEN
            RETURN NEW;                                   -- нічого не змінилось - не логуємо
        END IF;
        SELECT array_agg(n.key ORDER BY n.key) INTO v_changed
        FROM jsonb_each(to_jsonb(NEW)) n
        JOIN jsonb_each(to_jsonb(OLD)) o USING (key)
        WHERE n.value IS DISTINCT FROM o.value;
        INSERT INTO audit_log (operation, table_name, record_id, old_values, new_values, changed_columns)
        VALUES ('UPDATE', TG_TABLE_NAME, to_jsonb(NEW) ->> v_pk, to_jsonb(OLD), to_jsonb(NEW), v_changed);
        RETURN NEW;
    ELSE
        INSERT INTO audit_log (operation, table_name, record_id, old_values)
        VALUES ('DELETE', TG_TABLE_NAME, to_jsonb(OLD) ->> v_pk, to_jsonb(OLD));
        RETURN OLD;
    END IF;
END;
$$;

DROP TRIGGER IF EXISTS trg_audit_log ON products;
CREATE TRIGGER trg_audit_log AFTER INSERT OR UPDATE OR DELETE ON products
FOR EACH ROW EXECUTE FUNCTION fn_audit_log('product_id');

DROP TRIGGER IF EXISTS trg_audit_log ON categories;
CREATE TRIGGER trg_audit_log AFTER INSERT OR UPDATE OR DELETE ON categories
FOR EACH ROW EXECUTE FUNCTION fn_audit_log('category_id');

DROP TRIGGER IF EXISTS trg_audit_log ON employees;
CREATE TRIGGER trg_audit_log AFTER INSERT OR UPDATE OR DELETE ON employees
FOR EACH ROW EXECUTE FUNCTION fn_audit_log('employee_id');
```

### 3.3. Валідація

```sql
-- ===== Рівень 2: тригери валідації (BEFORE) =====
CREATE OR REPLACE FUNCTION fn_validate_customer() RETURNS TRIGGER AS $$
BEGIN
    IF btrim(NEW.contact_name) = '' THEN
        RAISE EXCEPTION 'Ім''я контактної особи не може бути порожнім'
            USING ERRCODE = 'check_violation', HINT = 'Вкажіть ПІБ клієнта';
    END IF;
    IF NEW.email IS NOT NULL AND NEW.email !~ '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$' THEN
        RAISE EXCEPTION 'Некоректний формат email: %', NEW.email
            USING ERRCODE = 'check_violation', HINT = 'Приклад: name@example.com';
    END IF;
    IF NEW.phone IS NOT NULL AND NEW.phone !~ '^\+?[0-9 ()-]{7,20}$' THEN
        RAISE EXCEPTION 'Некоректний формат телефону: %', NEW.phone
            USING ERRCODE = 'check_violation', HINT = 'Приклад: +380501234567';
    END IF;
    IF NEW.registration_date > CURRENT_DATE THEN
        RAISE EXCEPTION 'Дата реєстрації не може бути в майбутньому: %', NEW.registration_date
            USING ERRCODE = 'check_violation';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS trg_validate_customer ON customers;
CREATE TRIGGER trg_validate_customer BEFORE INSERT OR UPDATE ON customers
FOR EACH ROW EXECUTE FUNCTION fn_validate_customer();

CREATE OR REPLACE FUNCTION fn_validate_product() RETURNS TRIGGER AS $$
BEGIN
    IF btrim(NEW.product_name) = '' THEN
        RAISE EXCEPTION 'Назва товару не може бути порожньою' USING ERRCODE = 'check_violation';
    END IF;
    IF NEW.unit_price <= 0 THEN
        RAISE EXCEPTION 'Ціна товару має бути більшою за 0 (отримано %)', NEW.unit_price
            USING ERRCODE = 'check_violation';
    END IF;
    -- захист від помилки в порядку (наприклад, зайвий нуль): ціна не може зрости більш ніж втричі за одну зміну
    IF TG_OP = 'UPDATE' AND OLD.unit_price > 0 AND NEW.unit_price > OLD.unit_price * 3 THEN
        RAISE EXCEPTION 'Підозріла зміна ціни: % -> % (зростання більш ніж у 3 рази)', OLD.unit_price, NEW.unit_price
            USING ERRCODE = 'check_violation', HINT = 'Змінюйте ціну поетапно або перевірте значення';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS trg_validate_product ON products;
CREATE TRIGGER trg_validate_product BEFORE INSERT OR UPDATE ON products
FOR EACH ROW EXECUTE FUNCTION fn_validate_product();
```

### 3.4. Матеріалізоване представлення та каскадні тригери

```sql
-- ===== Матеріалізоване представлення =====
DROP MATERIALIZED VIEW IF EXISTS mv_daily_sales;
CREATE MATERIALIZED VIEW mv_daily_sales AS
SELECT o.order_date                                                        AS sale_date,
       count(DISTINCT o.order_id)                                          AS orders_count,
       sum(oi.quantity)                                                    AS items_sold,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount)), 2)      AS revenue
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.order_status <> 'cancelled'
GROUP BY o.order_date;

-- Унікальний індекс обов'язковий для REFRESH ... CONCURRENTLY
CREATE UNIQUE INDEX ux_mv_daily_sales_date ON mv_daily_sales (sale_date);

-- SECURITY DEFINER: REFRESH може виконати лише власник представлення, а викликати тригер буде модератор
CREATE OR REPLACE FUNCTION fn_refresh_mv_daily_sales() RETURNS TRIGGER
LANGUAGE plpgsql SECURITY DEFINER SET search_path = public, pg_temp AS $$
BEGIN
    REFRESH MATERIALIZED VIEW CONCURRENTLY mv_daily_sales;
    RETURN NULL;
END;
$$;

-- Оновлюємо лише після подій, що змінюють суми: позиції замовлень та зміна статусу/дати замовлення
DROP TRIGGER IF EXISTS trg_mv_refresh_items ON order_items;
CREATE TRIGGER trg_mv_refresh_items
AFTER INSERT OR UPDATE OR DELETE ON order_items
FOR EACH STATEMENT EXECUTE FUNCTION fn_refresh_mv_daily_sales();

DROP TRIGGER IF EXISTS trg_mv_refresh_orders ON orders;
CREATE TRIGGER trg_mv_refresh_orders
AFTER UPDATE OF order_status, order_date ON orders
FOR EACH STATEMENT EXECUTE FUNCTION fn_refresh_mv_daily_sales();

-- ===== Каскад 1: позиція замовлення -> лояльність клієнта -> сповіщення =====
CREATE TABLE IF NOT EXISTS customer_loyalty (
    customer_id    INTEGER PRIMARY KEY REFERENCES customers(customer_id) ON DELETE CASCADE,
    lifetime_value NUMERIC(14,2) NOT NULL DEFAULT 0,
    orders_count   INTEGER       NOT NULL DEFAULT 0,
    tier           VARCHAR(10)   NOT NULL DEFAULT 'standard' CHECK (tier IN ('standard', 'silver', 'gold')),
    updated_at     TIMESTAMPTZ   NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS customer_notifications (
    notification_id BIGSERIAL PRIMARY KEY,
    customer_id     INTEGER NOT NULL REFERENCES customers(customer_id) ON DELETE CASCADE,
    message         TEXT    NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE OR REPLACE FUNCTION fn_loyalty_tier(p_value NUMERIC) RETURNS TEXT AS $$
    SELECT CASE WHEN p_value >= 1000000 THEN 'gold'
                WHEN p_value >= 300000  THEN 'silver'
                ELSE 'standard' END;
$$ LANGUAGE sql IMMUTABLE;

CREATE OR REPLACE FUNCTION fn_recalc_customer_loyalty(p_customer_id INT) RETURNS VOID
LANGUAGE plpgsql SECURITY DEFINER SET search_path = public, pg_temp AS $$
BEGIN
    INSERT INTO customer_loyalty (customer_id, lifetime_value, orders_count, tier)
    SELECT c.customer_id, COALESCE(x.v, 0), COALESCE(x.n, 0), fn_loyalty_tier(COALESCE(x.v, 0))
    FROM customers c
    LEFT JOIN (
        SELECT o.customer_id,
               sum(oi.quantity * oi.unit_price * (1 - oi.discount)) AS v,
               count(DISTINCT o.order_id)                           AS n
        FROM orders o
        JOIN order_items oi ON oi.order_id = o.order_id
        WHERE o.customer_id = p_customer_id AND o.order_status <> 'cancelled'
        GROUP BY o.customer_id
    ) x ON x.customer_id = c.customer_id
    WHERE c.customer_id = p_customer_id
    ON CONFLICT (customer_id) DO UPDATE
        SET lifetime_value = EXCLUDED.lifetime_value,
            orders_count   = EXCLUDED.orders_count,
            tier           = EXCLUDED.tier,
            updated_at     = now();
END;
$$;

-- Початкове заповнення для всіх клієнтів
INSERT INTO customer_loyalty (customer_id, lifetime_value, orders_count, tier)
SELECT c.customer_id,
       COALESCE(x.v, 0), COALESCE(x.n, 0), fn_loyalty_tier(COALESCE(x.v, 0))
FROM customers c
LEFT JOIN (
    SELECT o.customer_id,
           sum(oi.quantity * oi.unit_price * (1 - oi.discount)) AS v,
           count(DISTINCT o.order_id) AS n
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
    WHERE o.order_status <> 'cancelled'
    GROUP BY o.customer_id
) x ON x.customer_id = c.customer_id
ON CONFLICT (customer_id) DO NOTHING;

-- Ланка 1а: змінилась позиція замовлення
CREATE OR REPLACE FUNCTION fn_cascade_items_to_loyalty() RETURNS TRIGGER
LANGUAGE plpgsql SECURITY DEFINER SET search_path = public, pg_temp AS $$
DECLARE v_customer INT;
BEGIN
    SELECT customer_id INTO v_customer FROM orders WHERE order_id = COALESCE(NEW.order_id, OLD.order_id);
    IF v_customer IS NOT NULL THEN
        PERFORM fn_recalc_customer_loyalty(v_customer);
    END IF;
    RETURN NULL;
END;
$$;

DROP TRIGGER IF EXISTS trg_cascade_items_loyalty ON order_items;
CREATE TRIGGER trg_cascade_items_loyalty
AFTER INSERT OR UPDATE OR DELETE ON order_items
FOR EACH ROW EXECUTE FUNCTION fn_cascade_items_to_loyalty();

-- Ланка 1б: змінився статус замовлення (скасування зменшує суму клієнта)
CREATE OR REPLACE FUNCTION fn_cascade_order_status_to_loyalty() RETURNS TRIGGER
LANGUAGE plpgsql SECURITY DEFINER SET search_path = public, pg_temp AS $$
BEGIN
    PERFORM fn_recalc_customer_loyalty(NEW.customer_id);
    RETURN NULL;
END;
$$;

DROP TRIGGER IF EXISTS trg_cascade_status_loyalty ON orders;
CREATE TRIGGER trg_cascade_status_loyalty
AFTER UPDATE OF order_status ON orders
FOR EACH ROW WHEN (OLD.order_status IS DISTINCT FROM NEW.order_status)
EXECUTE FUNCTION fn_cascade_order_status_to_loyalty();

-- Ланка 2: змінився рівень лояльності -> сповіщення клієнту + запис в audit_log
CREATE OR REPLACE FUNCTION fn_loyalty_tier_notify() RETURNS TRIGGER
LANGUAGE plpgsql SECURITY DEFINER SET search_path = public, pg_temp AS $$
BEGIN
    INSERT INTO customer_notifications (customer_id, message)
    VALUES (NEW.customer_id, format('Рівень лояльності змінено: %s -> %s', OLD.tier, NEW.tier));
    INSERT INTO audit_log (operation, table_name, record_id, old_values, new_values, changed_columns)
    VALUES ('UPDATE', 'customer_loyalty', NEW.customer_id::text,
            jsonb_build_object('tier', OLD.tier), jsonb_build_object('tier', NEW.tier), ARRAY['tier']);
    RETURN NULL;
END;
$$;

DROP TRIGGER IF EXISTS trg_loyalty_tier_notify ON customer_loyalty;
CREATE TRIGGER trg_loyalty_tier_notify
AFTER UPDATE OF tier ON customer_loyalty
FOR EACH ROW WHEN (OLD.tier IS DISTINCT FROM NEW.tier)
EXECUTE FUNCTION fn_loyalty_tier_notify();

-- ===== Каскад 2: продаж -> залишок (trg_order_items_stock з ЛР №4) -> заявка на поповнення =====
CREATE TABLE IF NOT EXISTS restock_requests (
    request_id SERIAL PRIMARY KEY,
    product_id INTEGER NOT NULL REFERENCES products(product_id) ON DELETE CASCADE,
    quantity   INTEGER NOT NULL CHECK (quantity > 0),
    status     VARCHAR(10) NOT NULL DEFAULT 'open' CHECK (status IN ('open', 'done')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
-- Частковий унікальний індекс: на товар може бути лише одна відкрита заявка
CREATE UNIQUE INDEX IF NOT EXISTS ux_restock_open_per_product ON restock_requests (product_id) WHERE status = 'open';

CREATE OR REPLACE FUNCTION fn_products_restock_request() RETURNS TRIGGER
LANGUAGE plpgsql SECURITY DEFINER SET search_path = public, pg_temp AS $$
BEGIN
    INSERT INTO restock_requests (product_id, quantity)
    VALUES (NEW.product_id, GREATEST(NEW.reorder_level * 3, 10))
    ON CONFLICT (product_id) WHERE status = 'open' DO NOTHING;
    RETURN NULL;
END;
$$;

DROP TRIGGER IF EXISTS trg_products_restock ON products;
CREATE TRIGGER trg_products_restock
AFTER UPDATE OF units_in_stock ON products
FOR EACH ROW WHEN (NEW.units_in_stock <= NEW.reorder_level AND NOT NEW.discontinued
                   AND OLD.units_in_stock > NEW.units_in_stock)
EXECUTE FUNCTION fn_products_restock_request();

ANALYZE customer_loyalty;
```

### 3.5. Процедура обслуговування

```sql
-- ЛР №5 / 07 (рівень 3): процедура автоматизованого обслуговування БД
\set ON_ERROR_STOP on

CREATE TABLE IF NOT EXISTS maintenance_log (
    log_id      SERIAL PRIMARY KEY,
    operation   TEXT NOT NULL,
    object_name TEXT,
    duration_ms NUMERIC(12,2),
    details     TEXT,
    executed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Викликати поза явною транзакцією (CALL maintain_database();): процедура робить COMMIT після кожної таблиці,
-- щоб REINDEX не тримав блокування на всіх таблицях одночасно.
-- VACUUM у процедурі неможливий (не працює в транзакції) - його виконує autovacuum або vacuumdb за розкладом;
-- тут лише перевіряємо частку мертвих кортежів і повідомляємо, кому потрібне очищення.
CREATE OR REPLACE PROCEDURE maintain_database(p_reindex BOOLEAN DEFAULT TRUE, p_dead_ratio NUMERIC DEFAULT 0.2)
LANGUAGE plpgsql AS $$
DECLARE
    r  RECORD;
    t0 TIMESTAMPTZ;
BEGIN
    FOR r IN SELECT tablename FROM pg_tables WHERE schemaname = 'public' ORDER BY tablename LOOP
        t0 := clock_timestamp();
        EXECUTE format('ANALYZE public.%I', r.tablename);
        INSERT INTO maintenance_log (operation, object_name, duration_ms)
        VALUES ('ANALYZE', r.tablename, extract(epoch FROM clock_timestamp() - t0) * 1000);

        IF p_reindex THEN
            t0 := clock_timestamp();
            EXECUTE format('REINDEX TABLE public.%I', r.tablename);
            INSERT INTO maintenance_log (operation, object_name, duration_ms)
            VALUES ('REINDEX', r.tablename, extract(epoch FROM clock_timestamp() - t0) * 1000);
        END IF;
        COMMIT;
    END LOOP;

    t0 := clock_timestamp();
    REFRESH MATERIALIZED VIEW CONCURRENTLY mv_daily_sales;
    INSERT INTO maintenance_log (operation, object_name, duration_ms)
    VALUES ('REFRESH MV', 'mv_daily_sales', extract(epoch FROM clock_timestamp() - t0) * 1000);

    FOR r IN
        SELECT relname, n_dead_tup, n_live_tup
        FROM pg_stat_user_tables
        WHERE n_dead_tup > 1000 AND n_dead_tup > p_dead_ratio * GREATEST(n_live_tup, 1)
    LOOP
        INSERT INTO maintenance_log (operation, object_name, details)
        VALUES ('VACUUM NEEDED', r.relname, format('dead=%s live=%s', r.n_dead_tup, r.n_live_tup));
        RAISE NOTICE 'Таблиці % потрібен VACUUM (мертвих: %, живих: %)', r.relname, r.n_dead_tup, r.n_live_tup;
    END LOOP;
    COMMIT;
    RAISE NOTICE 'Обслуговування завершено';
END;
$$;

-- Запуск: CALL maintain_database();   Результат: SELECT * FROM maintenance_log ORDER BY log_id DESC LIMIT 20;
```

### 3.6. Моніторинг
Скрипт `08_monitor.sql`; повний вивід зберігається в `lab5_results/monitor_output.txt`.

## 4. Перевірка роботи тригерів
### Логування та аудит

```
--- Рівень 1: тригер логування (suppliers) ---
 operation | table_name | record_id | changed_by |          changed_at          
-----------+------------+-----------+------------+------------------------------
 UPDATE    | suppliers  | 11        | postgres   | 2026-12-12 13:44:39.37922+00
 INSERT    | suppliers  | 11        | postgres   | 2026-12-12 13:44:39.37922+00
(2 rows)

--- Рівень 2: повний аудит INSERT/UPDATE/DELETE (categories) ---
 operation | table_name | record_id | changed_columns | has_old | has_new 
-----------+------------+-----------+-----------------+---------+---------
 DELETE    | categories | 11        |                 | t       | f
 UPDATE    | categories | 11        | {description}   | t       | t
 INSERT    | categories | 11        |                 | f       | t
(3 rows)
```

### Валідація (помилки очікувані)

```
ERROR:  Некоректний формат email: invalid-email
ERROR:  Некоректний формат телефону: abc
ERROR:  Дата реєстрації не може бути в майбутньому: 2026-12-13
ERROR:  Підозріла зміна ціни: 29999.00 -> 299990.00 (зростання більш ніж у 3 рази)
```

### RULES

```
--- Рівень 2: оновлюване представлення (RULES) ---
 customer_id |         email         
-------------+-----------------------
           1 | rule.test@example.com
(1 row)

 still_exists 
--------------
            1
(1 row)
```

### Каскадні тригери
Замовлення 8 одиниць товару змінює рівень клієнта на silver, створює сповіщення та заявку на поповнення.

```
--- Рівень 3: каскад «позиція -> лояльність -> сповіщення» та «продаж -> склад -> заявка» ---
   tier   | lifetime_value 
----------+----------------
 standard |       88804.23
(1 row)

 create_order 
--------------
       300032
(1 row)

  tier  | lifetime_value 
--------+----------------
 silver |      328796.23
(1 row)

 request_id | product_id | quantity | status |          created_at           
------------+------------+----------+--------+-------------------------------
          1 |          1 |       30 | open   | 2026-12-12 13:44:39.394137+00
(1 row)

 notification_id | customer_id |                    message                    |          created_at           
-----------------+-------------+-----------------------------------------------+-------------------------------
               1 |           1 | Рівень лояльності змінено: standard -> silver | 2026-12-12 13:44:39.394137+00
(1 row)
```

### Матеріалізоване представлення

```
--- Рівень 3: матеріалізоване представлення оновлюється тригером ---
 revenue 
---------
(0 rows)

 create_order 
--------------
       300033
(1 row)

 revenue 
---------
  699.00
(1 row)
```

## 5. Права доступу та резервне копіювання
### Користувач і ієрархія ролей
`report_viewer` читає довідники та частину стовпців клієнтів. Ролі: `role_viewer` → `role_moderator` → `role_admin`.

```sql
-- ЛР №5 / 06: користувач з обмеженими правами (рівень 1) та ієрархія ролей (рівень 3)
-- УВАГА: паролі нижче - навчальні. У реальній системі задавайте власні та не зберігайте їх у репозиторії.
\set ON_ERROR_STOP on

-- ===== Підготовка: функції тригерів мають працювати з правами власника, а не викликача =====
-- Без цього модератор, що вставляє в order_items, отримав би «permission denied» на products / activity_log.
ALTER FUNCTION fn_order_items_stock()        SECURITY DEFINER SET search_path = public, pg_temp;
ALTER FUNCTION fn_orders_cancel_restock()    SECURITY DEFINER SET search_path = public, pg_temp;
ALTER FUNCTION fn_audit_row()                SECURITY DEFINER SET search_path = public, pg_temp;
ALTER FUNCTION log_activity(INT, VARCHAR, VARCHAR, INT, JSONB) SECURITY DEFINER SET search_path = public, pg_temp;

-- Історія цін: DEFAULT current_user став би власником функції, тому явно пишемо session_user
CREATE OR REPLACE FUNCTION fn_products_price_audit() RETURNS TRIGGER
LANGUAGE plpgsql SECURITY DEFINER SET search_path = public, pg_temp AS $$
BEGIN
    INSERT INTO product_price_history (product_id, old_price, new_price, changed_by)
    VALUES (NEW.product_id, OLD.unit_price, NEW.unit_price, session_user);
    RETURN NEW;
END;
$$;

-- ===== Рівень 1: користувач report_viewer =====
DO $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'report_viewer') THEN
        CREATE ROLE report_viewer LOGIN PASSWORD 'Viewer#Lab5_change_me' CONNECTION LIMIT 5;
    END IF;
    EXECUTE format('GRANT CONNECT ON DATABASE %I TO report_viewer', current_database());
END $$;

ALTER ROLE report_viewer SET statement_timeout = '30s';
GRANT USAGE ON SCHEMA public TO report_viewer;
REVOKE ALL ON ALL TABLES IN SCHEMA public FROM report_viewer;

-- Таблиці без персональних даних і представлення-звіти
GRANT SELECT ON products, categories, regions,
                v_product_catalog, v_regional_customer_ranking,
                customer_orders_summary, monthly_sales_report TO report_viewer;
-- Стовпцеві права: контакти (email, phone, address) приховані
GRANT SELECT (customer_id, contact_name, city, region_id, customer_type, registration_date) ON customers TO report_viewer;

-- ===== Рівень 3: ієрархія ролей viewer < moderator < admin =====
DO $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'role_viewer')    THEN CREATE ROLE role_viewer NOLOGIN; END IF;
    IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'role_moderator') THEN CREATE ROLE role_moderator NOLOGIN IN ROLE role_viewer; END IF;
    IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'role_admin')     THEN CREATE ROLE role_admin NOLOGIN IN ROLE role_moderator; END IF;
    EXECUTE format('GRANT CONNECT ON DATABASE %I TO role_viewer', current_database());
END $$;

-- viewer: лише читання бізнес-даних, без журналів, користувачів і сповіщень
GRANT USAGE ON SCHEMA public TO role_viewer;
GRANT SELECT ON regions, suppliers, categories, products, customers, employees, orders, order_items,
                order_totals, order_details, customer_orders_summary, product_sales_summary,
                monthly_sales_report, employee_performance, low_stock_products,
                v_product_catalog, v_regional_customer_ranking, v_customer_contacts,
                mv_daily_sales, customer_loyalty TO role_viewer;

-- moderator (успадковує viewer): змінює дані, читає журнали, але не видаляє довідники й клієнтів
GRANT INSERT, UPDATE ON customers, products, orders, order_items, restock_requests TO role_moderator;
GRANT DELETE ON orders, order_items TO role_moderator;                -- потрібно для delete_order()
GRANT SELECT ON audit_log, activity_log, product_price_history, restock_requests, customer_notifications TO role_moderator;
GRANT UPDATE ON v_customer_contacts TO role_moderator;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO role_moderator;

-- admin (успадковує moderator): повний доступ до даних + моніторинг; НЕ суперкористувач
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO role_admin;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO role_admin;
GRANT EXECUTE ON ALL ROUTINES IN SCHEMA public TO role_admin;
GRANT pg_monitor TO role_admin;

-- Нові таблиці, створені поточним власником, автоматично доступні для читання
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO role_viewer;

-- Користувачі-приклади
DO $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'lab5_viewer') THEN
        CREATE ROLE lab5_viewer LOGIN PASSWORD 'View#Lab5_change_me' IN ROLE role_viewer;
    END IF;
    IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'lab5_moderator') THEN
        CREATE ROLE lab5_moderator LOGIN PASSWORD 'Mod#Lab5_change_me' IN ROLE role_moderator;
    END IF;
    IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'lab5_admin') THEN
        CREATE ROLE lab5_admin LOGIN PASSWORD 'Admin#Lab5_change_me' IN ROLE role_admin;
    END IF;
END $$;
```

Перевірка:

```
--- Рівень 1: report_viewer (читання дозволене, решта - ні) ---
 products_visible 
------------------
             2025
(1 row)

 customer_id |       contact_name        |  city  
-------------+---------------------------+--------
           1 | Петров Іван Миколайович   | Київ
           2 | Іванова Марія Сергіївна   | Харків
           3 | Коваленко Андрій Петрович | Київ
(3 rows)

--- Рівень 3: ієрархія ролей ---
 count  
--------
 300031
(1 row)

 count 
-------
     0
(1 row)

 count 
-------
     0
(1 row)
```

Заборонені операції:

```
ERROR:  permission denied for table customers
ERROR:  permission denied for table products
ERROR:  permission denied for table users
ERROR:  permission denied for table order_items
ERROR:  permission denied for table customers
```

### pg_dump та відновлення
`scripts/backup_lab5.sh` створює копії у форматах custom (16 МБ) і SQL (62 МБ) та відновлює базу в `technomart_restore`.

```
== 3. Порівняння кількості рядків ==
OK: дані в оригіналі та відновленій БД збігаються
== 4. Перевірка об'єктів у відновленій БД ==
 triggers | indexes | views | matviews 
----------+---------+-------+----------
       20 |      43 |    12 |        1
(1 row)
```

## 6. Висновки та рекомендації
- Усі п'ять запитів прискорились. Найбільше Q5 (99.6 %) і Q1 (98.8 %), бо вони вибирають дуже мало рядків.
- Найменший виграш у Q3 (65.1 %): за місяць вибираються тисячі рядків, і після пошуку в індексі все одно треба читати таблицю.
- Часткові індекси суттєво менші за повні (336 kB проти 2120 kB, 16 kB проти 368 kB).
- Кожен індекс займає місце і сповільнює запис. Покриваючий індекс для `order_items` займає 36 МБ.
- Оновлення `mv_daily_sales` після кожного оператора триває близько секунди; для реального магазину краще оновлювати за розкладом.
- Рекомендації: переглядати невикористані індекси, замість RULES у нових проєктах застосовувати тригери `INSTEAD OF`, змінити навчальні паролі.

### Труднощі
- На малій кількості даних ефект від індексів не видно, тому знадобилась генерація тестових даних.
- У `backup_lab5.sh` команда `head` разом із `pipefail` обривала скрипт, а без `ORDER BY` порівняння рядків давало хибну різницю. Обидві помилки виправлено.
