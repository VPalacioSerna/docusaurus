# Ejercicios de Node con Express y MySQL (Nivel 1)
## Consultas Básicas y Relaciones Directas

## Ejercicio 1
**Descripción:** Listar el nombre, correo y `order_number` de todos los pedidos de un usuario específico.  
**Tablas usadas:** `users`, `orders`
```js
export async function exercise1(req, res) {
    try {
        const sql = `
            SELECT u.name, u.email, o.order_number
            FROM users u
            INNER JOIN orders o ON o.user_id = u.id
            WHERE dni_ruc = ?;
        `;
        const [rows] = await pool.query(sql, ["48762516316"]);
        return res.json(rows);
    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 2
**Descripción:** Obtener los pedidos (código y fecha) de un usuario a partir de su correo electrónico.  
**Tablas usadas:** `users`, `orders`
```js
export async function exercise2(req, res){
    try {
        const sql = `
            SELECT o.order_number, o.order_date
            FROM users u
            INNER JOIN orders o ON o.user_id = u.id
            WHERE u.email = 'isamel@pedrito.es'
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

## Ejercicio 3
**Descripción:** Mostrar cada producto junto con el nombre de la categoría a la que pertenece.  
**Tablas usadas:** `products`, `categories`
```js
export async function exercise3(req, res){
    try {
        const sql = `
            SELECT p.name AS product_name,
                c.name AS category_name
            FROM products p
            INNER JOIN categories c ON c.id = p.category_id
            ORDER BY c.name, p.name;
        `;
        const [rows] = await pool.query(sql);
        return res.json(rows);
    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 4
**Descripción:** Listar usuarios que están registrados pero no tienen ninguna compra (no tienen pedidos).  
**Tablas usadas:** `users`, `orders`
```js
export async function exercise4(req, res){
    try {
        const sql = `
            SELECT u.id, u.name, u.email
            FROM users u
            LEFT JOIN orders o ON o.user_id = u.id
            WHERE o.id IS NULL;
        `;
        const [rows] = await pool.query(sql);
        return res.json(rows);
    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 5
**Descripción:** Calcular el total gastado por un usuario en toda su historia de compras.  
**Tablas usadas:** `users`, `orders`
```js
export async function exercise5(req, res){
    try {
        const sql = `
            SELECT u.name,
                SUM(o.total) AS total_spent
            FROM users u
            INNER JOIN orders o ON o.user_id = u.id
            WHERE u.username = ?
            GROUP BY u.id, u.name;
        `;
        const [rows] = await pool.query(sql, ["mireia.rendon84"]);
        return res.json(rows);
    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 6
**Descripción:** Contar cuántos pedidos existen por cada estado (`status`).  
**Tablas usadas:** `orders`
```js
export async function exercise6(req, res){
    try {
        const sql = `
            SELECT o.status,
                COUNT(*) AS total_orders
            FROM orders o
            GROUP BY o.status;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 7
**Descripción:** Listar productos de una categoría específica ordenados por precio de venta de mayor a menor.  
**Tablas usadas:** `products`, `categories`
```js
export async function exercise7(req, res){
    try {
        const sql = `
            SELECT p.id, p.name, p.sale_price
            FROM products p
            INNER JOIN categories c ON c.id = p.category_id
            WHERE c.name = 'Libros y Papelería'
            ORDER BY p.sale_price DESC;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 8
**Descripción:** Dado un `order_number`, mostrar los productos comprados (IDs) y la cantidad de cada uno.  
**Tablas usadas:** `orders`, `order_product`
```js
export async function exercise8(req, res){
    try {
        const sql = `
            SELECT op.product_id,
                op.quantity
            FROM orders o
            INNER JOIN order_product op ON op.order_id = o.id
            WHERE o.order_number = 'ORD-2026-791GLM';
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 9
**Descripción:** Listar los nombres de usuarios de una ciudad específica que tengan al menos un pedido.  
**Tablas usadas:** `users`, `orders`
```js
export async function exercise9(req, res){
    try {
        const sql = `
            SELECT DISTINCT u.name
            FROM users u
            INNER JOIN orders o ON o.user_id = u.id
            WHERE u.city = ?;
        `;

        const [rows] = await pool.query(sql, ["Haro de Lemos"]);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```

## Ejercicio 10
**Descripción:** Calcular el valor promedio (`AVG`) de los pedidos por cada usuario.  
**Tablas usadas:** `users`, `orders`
```js
export async function exercise10(req, res){
    try {
        const sql = `
            SELECT u.id,
                u.name,
                AVG(o.total) AS avg_order_value
            FROM users u
            INNER JOIN orders o ON o.user_id = u.id
            GROUP BY u.id, u.name;
        `;

        const [rows] = await pool.query(sql);
        return res.json(rows);

    } catch (err) {
        console.error(err);
        res.status(500).send("Internal error");
    }
}
```