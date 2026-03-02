# Ejercicios de Node con Express y MySQL (Nivel 3)
## Consultas Complejas y Reportes

## Ejercicio 21
**Descripción:** Reporte global con usuario, ciudad, orden, producto, categoría, cantidad y subtotal por ítem.  
**Tablas usadas:** `users`, `orders`, `order_product`, `products`, `categories`
```js
export async function exercise21(req, res) {
    try {
        const sql = `
            SELECT
                CONCAT(u.name, ' ', u.last_name) AS user_name,
                u.city,
                o.order_number,
                p.name AS product_name,
                c.name AS category_name,
                op.quantity,
                (op.quantity * op.price_at_purchase) AS item_subtotal
            FROM users u
            INNER JOIN orders o ON o.user_id = u.id
            INNER JOIN order_product op ON op.order_id = o.id
            INNER JOIN products p ON p.id = op.product_id
            INNER JOIN categories c ON c.id = p.category_id
            ORDER BY o.order_date DESC, o.order_number;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 22
**Descripción:** Calcular el ingreso generado por ventas de una categoría (Ropa y Moda) en una ciudad específica.  
**Tablas usadas:** `users`, `orders`, `order_product`, `products`, `categories`
```js
export async function exercise22(req, res) {
    try {
        const sql = `
            SELECT
                u.city,
                c.name AS category_name,
                SUM(op.quantity * op.price_at_purchase) AS total_income
            FROM users u
            INNER JOIN orders o ON o.user_id = u.id
            INNER JOIN order_product op ON op.order_id = o.id
            INNER JOIN products p ON p.id = op.product_id
            INNER JOIN categories c ON c.id = p.category_id
            WHERE c.name = 'Ropa y Moda'
            AND u.city = ?
            GROUP BY u.city, c.id, c.name;
        `;

        const [rows] = await pool.query(sql, ["Monterrey"]);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 23
**Descripción:** Identificar el “Cliente del Año” (usuario con mayor gasto total en la plataforma).  
**Tablas usadas:** `users`, `orders`
```js
export async function exercise23(req, res) {
    try {
        const sql = `
            SELECT
                u.id,
                CONCAT(u.name, ' ', u.last_name) AS user_name,
                u.email,
                SUM(o.total) AS total_spent
            FROM users u
            INNER JOIN orders o ON o.user_id = u.id
            GROUP BY u.id, u.name, u.last_name, u.email
            ORDER BY total_spent DESC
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

## Ejercicio 24
**Descripción:** Listar productos que no han tenido ninguna venta registrada.  
**Tablas usadas:** `products`, `order_product`
```js
export async function exercise24(req, res) {
    try {
        const sql = `
            SELECT
                p.id,
                p.name
            FROM products p
            LEFT JOIN order_product op ON op.product_id = p.id
            WHERE op.id IS NULL;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 25
**Descripción:** Calcular la ganancia total (profit) usando precio de venta histórico (`price_at_purchase`) y costo de compra (`purchase_price`).  
**Tablas usadas:** `order_product`, `products`
```js
export async function exercise25(req, res) {
    try {
        const sql = `
            SELECT
                SUM(op.quantity * (op.price_at_purchase - p.purchase_price)) AS total_profit
            FROM order_product op
            INNER JOIN products p ON p.id = op.product_id;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 26
**Descripción:** Mostrar usuarios que compraron productos de “Videojuegos” pero no compraron productos de “Hogar”.  
**Tablas usadas:** `users`, `orders`, `order_product`, `products`, `categories`
```js
export async function exercise26(req, res) {
    try {
        const sql = `
            SELECT DISTINCT
                u.id,
                CONCAT(u.name, ' ', u.last_name) AS user_name,
                u.email
            FROM users u
            INNER JOIN orders o ON o.user_id = u.id
            INNER JOIN order_product op ON op.order_id = o.id
            INNER JOIN products p ON p.id = op.product_id
            INNER JOIN categories c ON c.id = p.category_id
            WHERE c.name = 'Videojuegos'
            AND u.id NOT IN (
                SELECT DISTINCT u2.id
                FROM users u2
                INNER JOIN orders o2 ON o2.user_id = u2.id
                INNER JOIN order_product op2 ON op2.order_id = o2.id
                INNER JOIN products p2 ON p2.id = op2.product_id
                INNER JOIN categories c2 ON c2.id = p2.category_id
                WHERE c2.name = 'Hogar'
            );
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 27
**Descripción:** Ranking de las 3 ciudades con mayor ingreso generado (suma de `orders.total`).  
**Tablas usadas:** `users`, `orders`
```js
export async function exercise27(req, res) {
    try {
        const sql = `
            SELECT
                u.city,
                SUM(o.total) AS total_income
            FROM users u
            INNER JOIN orders o ON o.user_id = u.id
            GROUP BY u.city
            ORDER BY total_income DESC
            LIMIT 3;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 28
**Descripción:** Encontrar la orden con mayor variedad de productos distintos (más ítems únicos).  
**Tablas usadas:** `orders`, `order_product`
```js
export async function exercise28(req, res) {
    try {
        const sql = `
            SELECT
                o.order_number,
                COUNT(DISTINCT op.product_id) AS unique_products
            FROM orders o
            INNER JOIN order_product op ON op.order_id = o.id
            GROUP BY o.id, o.order_number
            ORDER BY unique_products DESC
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

## Ejercicio 29
**Descripción:** Listar productos que se vendieron antes a un precio menor que su precio actual de catálogo (`sale_price`).  
**Tablas usadas:** `products`, `order_product`
```js
export async function exercise29(req, res) {
    try {
        const sql = `
            SELECT DISTINCT
                p.id,
                p.name,
                p.sale_price AS current_sale_price,
                op.price_at_purchase AS past_sold_price
            FROM products p
            INNER JOIN order_product op ON op.product_id = p.id
            WHERE op.price_at_purchase < p.sale_price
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

## Ejercicio 30
**Descripción:** Mostrar historial de compras de un producto (quién lo compró, cuándo y a qué precio).  
**Tablas usadas:** `products`, `order_product`, `orders`, `users`
```js
export async function exercise30(req, res) {
    try {
        const sql = `
            SELECT
                CONCAT(u.name, ' ', u.last_name) AS buyer,
                o.order_date,
                op.price_at_purchase AS sold_price,
                op.quantity
            FROM products p
            INNER JOIN order_product op ON op.product_id = p.id
            INNER JOIN orders o ON o.id = op.order_id
            INNER JOIN users u ON u.id = o.user_id
            WHERE p.name = 'aspernatur est labore'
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