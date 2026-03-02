# Ejercicios de Node con Express y MySQL (Nivel 2)
## Consultas Intermedias

## Ejercicio 11
**Descripción:** Generar un recibo detallado (código de orden, fecha, producto, precio vendido) para una orden específica.  
**Tablas usadas:** `orders`, `order_product`, `products`
```js
export async function exercise11(req, res) {
    try {
        const sql = `
            SELECT 
                o.order_number,
                o.order_date,
                p.name AS product_name,
                op.price_at_purchase AS sold_price
            FROM orders o
            INNER JOIN order_product op ON op.order_id = o.id
            INNER JOIN products p ON p.id = op.product_id
            WHERE o.order_number = ?
            ORDER BY p.name;
        `;

        const [rows] = await pool.query(sql, ["ORD-2026-MJLBOJ"]);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 12
**Descripción:** Calcular el ingreso total generado por cada categoría de productos.  
**Tablas usadas:** `categories`, `products`, `order_product`, `orders`
```js
export async function exercise12(req, res) {
    try {
        const sql = `
            SELECT
                c.name AS category_name,
                SUM(op.quantity * op.price_at_purchase) AS total_income
            FROM categories c
            INNER JOIN products p ON p.category_id = c.id
            INNER JOIN order_product op ON op.product_id = p.id
            INNER JOIN orders o ON o.id = op.order_id
            GROUP BY c.id, c.name
            ORDER BY total_income DESC;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 13
**Descripción:** Listar los nombres únicos de productos comprados por un cliente específico (filtrando por nombre del cliente).  
**Tablas usadas:** `users`, `orders`, `order_product`, `products`
```js
export async function exercise13(req, res) {
    try {
        const sql = `
            SELECT DISTINCT
                p.name AS product_name
            FROM users u
            INNER JOIN orders o ON o.user_id = u.id
            INNER JOIN order_product op ON op.order_id = o.id
            INNER JOIN products p ON p.id = op.product_id
            WHERE u.name = ?
            ORDER BY p.name;
        `;

        const [rows] = await pool.query(sql, ["Juana"]);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 14
**Descripción:** Identificar los 5 productos más vendidos según la cantidad total de unidades vendidas.  
**Tablas usadas:** `products`, `order_product`
```js
export async function exercise14(req, res) {
    try {
        const sql = `
            SELECT
                p.id,
                p.name,
                SUM(op.quantity) AS units_sold
            FROM products p
            INNER JOIN order_product op ON op.product_id = p.id
            GROUP BY p.id, p.name
            ORDER BY units_sold DESC
            LIMIT 5;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 15
**Descripción:** Obtener la última fecha en la que se vendió cada producto.  
**Tablas usadas:** `products`, `order_product`, `orders`
```js
export async function exercise15(req, res) {
    try {
        const sql = `
            SELECT
                p.name AS product_name,
                MAX(o.order_date) AS last_sold_date
            FROM products p
            INNER JOIN order_product op ON op.product_id = p.id
            INNER JOIN orders o ON o.id = op.order_id
            GROUP BY p.id, p.name
            ORDER BY last_sold_date DESC;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 16
**Descripción:** Listar usuarios que hayan comprado al menos un producto cuyo nombre contenga la palabra `Gamer`.  
**Tablas usadas:** `users`, `orders`, `order_product`, `products`
```js
export async function exercise16(req, res) {
    try {
        const sql = `
            SELECT DISTINCT
                u.id,
                u.name,
                u.email
            FROM users u
            INNER JOIN orders o ON o.user_id = u.id
            INNER JOIN order_product op ON op.order_id = o.id
            INNER JOIN products p ON p.id = op.product_id
            WHERE p.name LIKE '%Gamer%';
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 17
**Descripción:** Calcular los ingresos totales de la tienda agrupados por día.  
**Tablas usadas:** `orders`
```js
export async function exercise17(req, res) {
    try {
        const sql = `
            SELECT
                DATE(o.order_date) AS day,
                SUM(o.total) AS total_income
            FROM orders o
            GROUP BY DATE(o.order_date)
            ORDER BY day;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 18
**Descripción:** Identificar categorías que tienen productos registrados pero que nunca han sido vendidos.  
**Tablas usadas:** `categories`, `products`, `order_product`
```js
export async function exercise18(req, res) {
    try {
        const sql = `
            SELECT
                c.id,
                c.name
            FROM categories c
            INNER JOIN products p ON p.category_id = c.id
            LEFT JOIN order_product op ON op.product_id = p.id
            WHERE op.id IS NULL
            GROUP BY c.id, c.name;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 19
**Descripción:** Mostrar el ticket promedio (promedio del total de órdenes) por cada usuario.  
**Tablas usadas:** `users`, `orders`
```js
export async function exercise19(req, res) {
    try {
        const sql = `
            SELECT
                u.id,
                u.name,
                AVG(o.total) AS avg_ticket
            FROM users u
            INNER JOIN orders o ON o.user_id = u.id
            GROUP BY u.id, u.name
            ORDER BY avg_ticket DESC;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 20
**Descripción:** Listar productos que estaban incluidos en órdenes que terminaron canceladas.  
**Tablas usadas:** `orders`, `order_product`, `products`
```js
export async function exercise20(req, res) {
    try {
        const sql = `
            SELECT DISTINCT
                p.name AS product_name
            FROM orders o
            INNER JOIN order_product op ON op.order_id = o.id
            INNER JOIN products p ON p.id = op.product_id
            WHERE o.status IN ('cancelled')
            ORDER BY p.name;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```
