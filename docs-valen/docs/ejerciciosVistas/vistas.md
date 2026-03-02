# Vistas en MySQL 

## Ejercicio 1 — Vista de usuarios mayores de edad

**Descripción breve:**  
Crea una vista que muestra datos básicos del usuario y calcula su edad. Solo incluye usuarios con edad mayor o igual a 18 años.

```sql
CREATE OR REPLACE VIEW valentina_view_adult_users AS
SELECT
  id,
  first_name,
  last_name,
  document_type,
  document_number,
  city,
  country,
  TIMESTAMPDIFF(YEAR, birth_date, CURDATE()) AS age
FROM users
WHERE TIMESTAMPDIFF(YEAR, birth_date, CURDATE()) >= 18;

SELECT * FROM valentina_view_adult_users;
```


## Ejercicio 2 — Vista de contactos consolidados

**Descripción breve:**  
Nombre completo y teléfono principal (mobile, phone o “Sin teléfono”).

```sql
CREATE OR REPLACE VIEW valentina_view_user_contacts AS
SELECT
  id,
  CONCAT(first_name, ' ', last_name) AS full_name,
  email,
  COALESCE(NULLIF(mobile, ''), NULLIF(phone, ''), 'Sin teléfono') AS contact_number,
  address,
  city,
  state,
  country
FROM users;

SELECT * FROM valentina_view_adult_users;
```


## Ejercicio 3 — Vista financiera de usuarios

**Descripción breve:**  
Usuarios con ingreso mensual mayor a 0, ordenados por ingreso.

```sql
CREATE OR REPLACE VIEW valentina_view_users_with_income AS
SELECT
  id,
  first_name,
  last_name,
  profession,
  monthly_income
FROM users
WHERE monthly_income IS NOT NULL
  AND monthly_income > 0;


SELECT *
FROM valentina_view_users_with_income
ORDER BY monthly_income DESC;
```


## Ejercicio 4 — Vista demográfica

**Descripción breve:**  
Datos demográficos con edad, y conteo de usuarios por ciudad.

```sql
CREATE OR REPLACE VIEW valentina_view_demographic_summary AS
SELECT
  id,
  CONCAT(first_name, ' ', last_name) AS full_name,
  TIMESTAMPDIFF(YEAR, birth_date, CURDATE()) AS age,
  gender,
  marital_status,
  education_level,
  city,
  country
FROM users;


SELECT
  city,
  COUNT(*) AS total_users
FROM valentina_view_demographic_summary
GROUP BY city
ORDER BY total_users DESC;
```

## Ejercicio 5 — Vista de perfil ejecutivo

**Descripción breve:**  
Perfil completo y filtro por ingresos mayores a 3,000,000.

```sql
CREATE OR REPLACE VIEW valentina_view_user_profile AS
SELECT
  id,
  CONCAT(first_name, ' ', last_name) AS full_name,
  document_type,
  document_number,
  TIMESTAMPDIFF(YEAR, birth_date, CURDATE()) AS age,
  profession,
  education_level,
  company,
  monthly_income,
  city,
  country
FROM users;


SELECT *
FROM valentina_view_user_profile
WHERE monthly_income > 3000000
ORDER BY city;
```