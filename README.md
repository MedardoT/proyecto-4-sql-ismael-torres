# ✈️ Proyecto 4: Consultas SQL - Introducción a Bases de Datos

Este repositorio contiene la resolución práctica de consultas SQL sobre la base de datos relacional de la aerolínea **Bookings (Demo Postgres)**.

---

## 🛠️ Tecnologías Utilizadas

* **Base de Datos:** PostgreSQL
* **Herramientas:** `psql`, VSCode, Git & GitHub

---

## 📊 Ejercicios Resueltos (`IntroBBDD.sql`)

### 🔹 Obligatorios
1. **Estado de Vuelos:** Selección de vuelos y rutas con estado `'On Time'`.
2. **Filtro de Reservas:** Consulta de reservas con montos superiores a 1,000,000 de rublos.
3. **Flota de Aviones:** Listado completo de modelos de la tabla `airplanes_data`.
4. **Vuelos por Modelo:** Identificación de vuelos operados específicamente por el modelo **Boeing 737** (`7M7`).
5. **Búsqueda de Pasajeros:** Consulta de billetes adquiridos por pasajeros llamados **Irina** (utilizando `ILIKE` para flexibilidad de mayúsculas/minúsculas).

### 🔹 Opciones de Práctica / Avanzadas
6. **Agregación de Aeropuertos:** Identificación de ciudades con más de un aeropuerto activo (`GROUP BY` + `HAVING`).
7. **Volumen de Vuelos por Avión:** Conteo total de vuelos realizados por cada modelo de aeronave.
8. **Reservas Grupales:** Detección de código de reserva con más de un billete asociado.
9. **Análisis de Retrasos:** Filtrado de vuelos con demoras en la salida superiores a 1 hora mediante intervalos de tiempo.

---

## 🚀 Cómo Ejecutar el Proyecto

1. Clona este repositorio:
```bash
git clone https://github.com/MedardoT/proyecto-4-sql-ismael-torres.git
```

2. Conéctate a PostgreSQL en tu terminal:
```bash
psql -U postgres -d demo
```

3. Ejecuta el script con todas las consultas:
```sql
\i IntroBBDD.sql
```

---
**Autor:** Ismael Torres
