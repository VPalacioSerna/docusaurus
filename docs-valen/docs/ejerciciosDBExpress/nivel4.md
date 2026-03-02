# Ejercicios de Node con Express y MySQL (Nivel 4)
## Lógica de Negocio y Analítica Avanzada

## Ejercicio 31
**Descripción:** Listar usuarios cuyo gasto total acumulado es mayor que el promedio de gasto de todos los clientes.  
**Tablas usadas:** `users`, `orders`
```js
export async function exercise31(req, res) {
    try {
        const sql = `
            SELECT
                u.id,
                CONCAT(u.name, ' ', u.last_name) AS user_name,
                SUM(o.total) AS total_spent
            FROM users u
            JOIN orders o ON o.user_id = u.id
            GROUP BY u.id, u.name, u.last_name
            HAVING total_spent > (
                SELECT AVG(user_total)
                FROM (
                    SELECT SUM(o2.total) AS user_total
                    FROM orders o2
                    GROUP BY o2.user_id
                ) t
            )
            ORDER BY total_spent DESC;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 32
**Descripción:** Identificar productos “estrella” que generan más del 2% del ingreso total de la empresa.  
**Tablas usadas:** `products`, `order_product`
```js
export async function exercise32(req, res) {
    try {
        const sql = `
            SELECT
                p.id,
                p.name,
                SUM(op.quantity * op.price_at_purchase) AS product_income
            FROM products p
            JOIN order_product op ON op.product_id = p.id
            GROUP BY p.id, p.name
            HAVING product_income > (
                SELECT 0.02 * SUM(op2.quantity * op2.price_at_purchase)
                FROM order_product op2
            )
            ORDER BY product_income DESC;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 33
**Descripción:** Listar usuarios que compraron en el pasado pero no han comprado en los últimos 6 meses (churn).  
**Tablas usadas:** `users`, `orders`
```js
export async function exercise33(req, res) {
    try {
        const sql = `
            SELECT
                u.id,
                CONCAT(u.name, ' ', u.last_name) AS user_name,
                MAX(o.order_date) AS last_order_date
            FROM users u
            JOIN orders o ON o.user_id = u.id
            GROUP BY u.id, u.name, u.last_name
            HAVING last_order_date < DATE_SUB(CURDATE(), INTERVAL 6 MONTH)
            ORDER BY last_order_date;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 34
**Descripción:** Clasificar clientes por nivel (VIP/Frecuente/Regular) según su gasto total.  
**Tablas usadas:** `users`, `orders`
```js
export async function exercise34(req, res) {
    try {
        const sql = `
            SELECT
                u.id,
                CONCAT(u.name, ' ', u.last_name) AS user_name,
                IFNULL(SUM(o.total), 0) AS total_spent,
                CASE
                    WHEN IFNULL(SUM(o.total), 0) > 5000 THEN 'VIP'
                    WHEN IFNULL(SUM(o.total), 0) >= 1000 THEN 'Frecuente'
                    ELSE 'Regular'
            END AS level
            FROM users u
            LEFT JOIN orders o ON o.user_id = u.id
            GROUP BY u.id, u.name, u.last_name
            ORDER BY total_spent DESC;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 35
**Descripción:** Encontrar el mes y año con mayor facturación total en la historia de la tienda.  
**Tablas usadas:** `orders`
```js
export async function exercise35(req, res) {
    try {
        const sql = `
            SELECT
                YEAR(order_date) AS year,
                MONTH(order_date) AS month,
                SUM(total) AS billing
            FROM orders
            GROUP BY YEAR(order_date), MONTH(order_date)
            ORDER BY billing DESC
            LIMIT 1;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 36
**Descripción:** Listar órdenes pendientes que incluyen productos con stock menor a 5 unidades (alerta de inventario).  
**Tablas usadas:** `orders`, `order_product`, `products`
```js
export async function exercise36(req, res) {
    try {
        const sql = `
            SELECT DISTINCT
                o.order_number,
                o.order_date,
                p.name AS product_name,
                p.stock
            FROM orders o
            JOIN order_product op ON op.order_id = o.id
            JOIN products p ON p.id = op.product_id
            WHERE o.status = 'pending'
                AND p.stock < 5
            ORDER BY o.order_date DESC;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 37
**Descripción:** Calcular el porcentaje de ventas totales que representa cada categoría.  
**Tablas usadas:** `categories`, `products`, `order_product`
```js
export async function exercise37(req, res) {
    try {
        const sql = `
            SELECT
                c.name AS category,
                SUM(op.quantity * op.price_at_purchase) AS category_income,
                (SUM(op.quantity * op.price_at_purchase) / (
                    SELECT SUM(op2.quantity * op2.price_at_purchase)
                    FROM order_product op2
                )) * 100 AS pct
            FROM categories c
            JOIN products p ON p.category_id = c.id
            JOIN order_product op ON op.product_id = p.id
            GROUP BY c.id, c.name
            ORDER BY category_income DESC;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 38
**Descripción:** Comparar las ventas totales de cada ciudad contra el promedio de ventas de todas las ciudades.  
**Tablas usadas:** `users`, `orders`
```js
export async function exercise38(req, res) {
    try {
        const sql = `
            SELECT
                city_sales.city,
                city_sales.total_sales,
                avg_city.avg_sales
            FROM (
                SELECT u.city AS city, SUM(o.total) AS total_sales
                FROM users u
                JOIN orders o ON o.user_id = u.id
                GROUP BY u.city
            ) city_sales
            JOIN (
                SELECT AVG(t.total_sales) AS avg_sales
                FROM (
                    SELECT u2.city, SUM(o2.total) AS total_sales
                    FROM users u2
                    JOIN orders o2 ON o2.user_id = u2.id
                    GROUP BY u2.city
                ) t
            ) avg_city
            ORDER BY city_sales.total_sales DESC;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 39
**Descripción:** Calcular la tasa de cancelación mensual (porcentaje de órdenes canceladas respecto al total por mes).  
**Tablas usadas:** `orders`
```js
export async function exercise39(req, res) {
    try {
        const sql = `
            SELECT
                YEAR(order_date) AS year,
                MONTH(order_date) AS month,
                COUNT(*) AS total_orders,
                SUM(CASE WHEN status = 'cancelled' THEN 1 ELSE 0 END) AS cancelled_orders,
                (SUM(CASE WHEN status = 'cancelled' THEN 1 ELSE 0 END) / COUNT(*)) * 100 AS cancel_pct
            FROM orders
            GROUP BY YEAR(order_date), MONTH(order_date)
            ORDER BY year, month;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 40
**Descripción:** Identificar pares de productos que se venden juntos con mayor frecuencia en la misma orden (análisis de canasta).  
**Tablas usadas:** `order_product`, `products`
```js
export async function exercise40(req, res) {
    try {
        const sql = `
            SELECT
                p1.name AS product_1,
                p2.name AS product_2,
                COUNT(*) AS times_together
            FROM order_product op1
            JOIN order_product op2
                ON op1.order_id = op2.order_id
                AND op1.product_id < op2.product_id
            JOIN products p1 ON p1.id = op1.product_id
            JOIN products p2 ON p2.id = op2.product_id
            GROUP BY p1.name, p2.name
            ORDER BY times_together DESC
            LIMIT 10;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```