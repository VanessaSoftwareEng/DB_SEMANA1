# ☕ Proyecto Base de Datos: Dulce Aroma Cafetería

**Autores:** Vanessa Gómez López y Santiago Restrepo Arismendy  

---

## 📆 Resumen por Actividades

---

## 📌 Día 1 – Actividad 1: Pensar como una Base de Datos

**Objetivo:** Comprender el negocio y estructurar los primeros datos para modelarlos en SQL y NoSQL.

### 🔹 Análisis del negocio
- Dulce Aroma es una cafetería que ofrece café, postres y comidas rápidas.
- Se atiende tanto en el local como por pedidos a domicilio.

### 🔹 Pensamiento relacional (SQL)
- Entidades principales: Clientes, Pedidos, Productos.
- Se identificaron claves primarias y foráneas.
- Se propuso una tabla intermedia para los productos por pedido.

### 🔹 Pensamiento NoSQL
- Se organizó la información como un documento JSON anidado por cliente.
- Útil para consultas rápidas de historial por cliente.

### 🔹 Conclusión
- Se recomendó usar **SQL**, ya que permite mejor gestión contable y de inventario, ideal para la cafetería.

---

## 📌 Día 2 – Actividad 2: Modelo Relacional y DER

**Objetivo:** Diseñar visualmente la base de datos e implementar un modelo relacional.

### 🔹 Diagrama Entidad-Relación (DER)
- Entidades: Clientes, Pedidos, Productos, DetallePedidos.
- Relaciones: 1:N entre Cliente y Pedido, N:M entre Pedido y Producto.

### 🔹 Modelo Relacional
Se definieron las siguientes tablas:

- **Clientes**: id_cliente (PK), nombre, telefono  
- **Productos**: id_producto (PK), nombre, precio  
- **Pedidos**: id_pedido (PK), fecha, id_cliente (FK)  
- **DetallePedidos**: id_detalle (PK), id_pedido (FK), id_producto (FK), cantidad

### 🔹 Script SQL
Se creó un script con comandos para construir toda la base de datos en MySQL Workbench.

---

## 📌 Día 3 – Actividad 3: Normalización del Modelo Relacional

**Objetivo:** Aplicar las tres primeras formas normales para optimizar el modelo.

### 🔹 Primera Forma Normal (1FN)
- ✔ Todos los campos tienen valores únicos por celda.
- 📌 No hay listas ni datos agrupados.

### 🔹 Segunda Forma Normal (2FN)
- ✔ No hay claves compuestas con dependencia parcial.
- 📌 Cada campo depende de su clave primaria.

### 🔹 Tercera Forma Normal (3FN)
- ✔ No hay campos calculables como "Impuesto".
- 📌 Se calculan al momento con consultas (por ejemplo: `precio * 0.19`).

### 🔹 Conclusión de Normalización
- El modelo no necesitó cambios, ya cumplía 1FN, 2FN y 3FN.
- Se mantiene integridad y escalabilidad.

---

## 🛠 Herramientas Utilizadas

- MySQL Workbench  
- Draw.io  
- Visual Studio Code  