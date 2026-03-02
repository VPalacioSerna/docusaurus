# Documentación de Ejercicios SQL - Tabla `users`

## Contexto

Todos los ejercicios se realizan sobre la tabla `users`.  
Las consultas están hechas en MySQL.

---

# Nivel Básico

## 1. Listar todos los usuarios

**Objetivo:** Mostrar todos los registros de la tabla.

```sql
SELECT *
FROM users u;
```

---

## 2. Mostrar solo first_name, last_name y email

**Objetivo:** Mostrar solo algunas columnas específicas.

```sql
SELECT first_name, last_name, email
FROM users u;
```

---

## 3. Filtrar usuarios cuyo role sea 'admin'

**Objetivo:** Mostrar únicamente los administradores.

```sql
SELECT *
FROM users u
WHERE u.role = 'admin';
```

---

## 4. Filtrar usuarios con document_type = 'CC'

```sql
SELECT *
FROM users u
WHERE u.document_type = 'CC';
```

---

## 5. Mostrar usuarios mayores de 18 años

Se calcula la edad usando `birth_date`.

```sql
SELECT *
FROM users u
WHERE DATE_ADD(u.birth_date, INTERVAL 18 YEAR) <= CURDATE();
```

---

## 6. Mostrar usuarios cuyo ingreso sea mayor a 5,000,000

```sql
SELECT *
FROM users u
WHERE u.monthly_income > 5000000;
```

---

## 7. Mostrar usuarios cuyo nombre empiece por "A"

```sql
SELECT *
FROM users u
WHERE LOWER(u.first_name) LIKE 'a%';
```

---

## 8. Mostrar usuarios que no tengan company

```sql
SELECT *
FROM users u
WHERE u.company IS NULL;
```

---

## 9. Usuarios mayores de 25 años que sean 'employee'

```sql
SELECT *
FROM users u
WHERE DATE_ADD(u.birth_date, INTERVAL 25 YEAR) <= CURDATE()
AND u.role = 'employee';
```

---

## 10. Usuarios con 'CC' que estén activos

```sql
SELECT *
FROM users u
WHERE u.document_type = 'CC'
AND u.is_active = 1;
```

---

## 11. Usuarios mayores de edad sin empleo

```sql
SELECT *
FROM users u
WHERE DATE_ADD(u.birth_date, INTERVAL 18 YEAR) <= CURDATE()
AND u.role = 'user';
```

---

## 12. Usuarios con empleo y con ingresos mayores a 3,000,000

```sql
SELECT *
FROM users u
WHERE u.role = 'employee'
AND u.monthly_income > 3000000;
```

---

## 13. Usuarios casados con al menos 1 hijo

```sql
SELECT *
FROM users u
WHERE u.marital_status = 'Casado'
AND u.children_count >= 1;
```

---

## 14. Usuarios entre 30 y 40 años

```sql
SELECT *
FROM users u
WHERE DATE_ADD(u.birth_date, INTERVAL 30 YEAR) <= CURDATE()
AND DATE_ADD(u.birth_date, INTERVAL 40 YEAR) > CURDATE();
```

---

## 15. Usuarios 'admin' mayores de 25 años

```sql
SELECT *
FROM users u
WHERE u.role = 'admin'
AND DATE_ADD(u.birth_date, INTERVAL 25 YEAR) <= CURDATE();
```

---

# Nivel Intermedio

## 16. Contar usuarios por role

```sql
SELECT role, COUNT(*) AS total
FROM users u
GROUP BY role;
```

---

## 17. Contar usuarios por document_type

```sql
SELECT document_type, COUNT(*) AS total
FROM users u
GROUP BY document_type;
```

---

## 18. Contar cuántos usuarios están desempleados

```sql
SELECT COUNT(*) AS no_empleados
FROM users u
WHERE u.company IS NULL;
```

---

## 19. Calcular el promedio general de ingresos

```sql
SELECT AVG(u.monthly_income) AS promedio_general
FROM users u;
```

---

## 20. Calcular el promedio de ingresos por role

```sql
SELECT role, AVG(monthly_income) AS promedio
FROM users u
GROUP BY u.role;
```

---

## 21. Mostrar profesiones con más de 10 personas

```sql
SELECT profession, COUNT(*) AS total
FROM users u
GROUP BY u.profession
HAVING COUNT(*) > 10;
```

---

## 22. Mostrar la ciudad con más usuarios

```sql
SELECT city, COUNT(*) AS total
FROM users u
GROUP BY u.city
ORDER BY total DESC
LIMIT 1;
```

---

## 23. Comparar cantidad de menores vs mayores de edad

```sql
SELECT 
SUM(DATE_ADD(u.birth_date, INTERVAL 18 YEAR) <= CURDATE()) AS Mayores,
SUM(DATE_ADD(u.birth_date, INTERVAL 18 YEAR) > CURDATE()) AS Menores
FROM users u;
```

---

# Nivel Avanzado

## 24. Promedio de ingresos por ciudad ordenado de mayor a menor

```sql
SELECT
city,
ROUND(AVG(monthly_income), 2) AS avg_monthly_income
FROM users
WHERE city IS NOT NULL
AND monthly_income IS NOT NULL
GROUP BY city
ORDER BY avg_monthly_income DESC;
```

---

## 25. Mostrar las 5 personas con mayor ingreso

```sql
SELECT
id,
first_name,
last_name,
monthly_income
FROM users
ORDER BY monthly_income DESC
LIMIT 5;
```

---

## 26. Clasificar usuarios como Menor, Adulto o Adulto mayor

```sql
SELECT
id,
first_name,
last_name,
birth_date,
CASE
WHEN birth_date > DATE_SUB(CURDATE(), INTERVAL 18 YEAR) THEN 'Menor'
WHEN birth_date <= DATE_SUB(CURDATE(), INTERVAL 65 YEAR) THEN 'Adulto mayor'
ELSE 'Adulto'
END AS clasificacion
FROM users
WHERE birth_date IS NOT NULL;
```

---

## 27. Contar cuántos usuarios hay en cada clasificación

```sql
SELECT
CASE
WHEN birth_date > DATE_SUB(CURDATE(), INTERVAL 18 YEAR) THEN 'Menor'
WHEN birth_date <= DATE_SUB(CURDATE(), INTERVAL 65 YEAR) THEN 'Adulto mayor'
ELSE 'Adulto'
END AS clasificacion,
COUNT(*) AS cantidad
FROM users
WHERE birth_date IS NOT NULL
GROUP BY clasificacion;
```

---

## 28. Ranking de ingresos por ciudad

```sql
SELECT
city,
ROUND(AVG(monthly_income), 2) AS avg_monthly_income
FROM users
WHERE city IS NOT NULL
AND monthly_income IS NOT NULL
GROUP BY city
ORDER BY avg_monthly_income DESC;
```

---

## 29. Profesión con mayor ingreso promedio

```sql
SELECT
profession,
ROUND(AVG(monthly_income), 2) AS avg_monthly_income
FROM users
WHERE profession IS NOT NULL
AND monthly_income IS NOT NULL
GROUP BY profession
ORDER BY avg_monthly_income DESC
LIMIT 1;
```

---

## 30. Usuarios cuyo ingreso esté por encima del promedio general

```sql
SELECT
id,
first_name,
last_name,
city,
profession,
monthly_income
FROM users
WHERE monthly_income IS NOT NULL
AND monthly_income > (
SELECT AVG(monthly_income)
FROM users
WHERE monthly_income IS NOT NULL
)
ORDER BY monthly_income DESC;
```

---
