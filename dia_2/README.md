# 🍰 Proyecto Base de Datos: Dulce Aroma

Este proyecto modela el sistema de pedidos de una tienda llamada **Dulce Aroma**, donde se gestionan clientes, pedidos y productos a través de una base de datos relacional en MySQL.

---

## 📌 Contenido

- [1. Modelo Entidad-Relación (DER)](#1-modelo-entidad-relación-der)
- [2. Modelo Relacional](#2-modelo-relacional)
- [3. Script de Creación SQL](#3-script-de-creación-sql)
- [4. Consideraciones](#4-consideraciones)

---

## 1. Modelo Entidad-Relación (DER)

### DiagramaEntidad-Relación (DER)

[Ver PDF del Proyecto](DiagramaEntidad-Relación(DER).drawio.pdf)

### Modelo Relacional

[Ver PDF del Proyecto](ModeloRelacional.drawio.pdf)

---

## 2. Modelo Relacional

| Tabla             | Columnas                                                                 |
|------------------|--------------------------------------------------------------------------|
| **clientes**      | `id_cliente (PK)`, `nombre`, `telefono`                                 |
| **productos**     | `id_producto (PK)`, `nombre`, `precio`                                  |
| **pedidos**       | `id_pedido (PK)`, `fecha`, `id_cliente (FK)`                            |
| **detalle_pedidos**| `id_detalle (PK)`, `id_pedido (FK)`, `id_producto (FK)`, `cantidad`    |

---

## 3. Script de Creación SQL

```sql
CREATE DATABASE dulce_aroma;
USE dulce_aroma;

-- Tabla Clientes
CREATE TABLE clientes (
  id_cliente INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL,
  telefono VARCHAR(15)
);

-- Tabla Productos
CREATE TABLE productos (
  id_producto INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL,
  precio DECIMAL(10,2)
);

-- Tabla Pedidos
CREATE TABLE pedidos (
  id_pedido INT AUTO_INCREMENT PRIMARY KEY,
  fecha DATE NOT NULL,
  id_cliente INT,
  FOREIGN KEY (id_cliente) REFERENCES clientes(id_cliente)
);

-- Tabla DetallePedidos
CREATE TABLE detalle_pedidos (
  id_detalle INT AUTO_INCREMENT PRIMARY KEY,
  id_pedido INT,
  id_producto INT,
  cantidad INT,
  FOREIGN KEY (id_pedido) REFERENCES pedidos(id_pedido),
  FOREIGN KEY (id_producto) REFERENCES productos(id_producto)
);
```

![Texto alternativo](DataBase.png)

![Texto alternativo](Action_output.png)

---

## 4. Consideraciones

- Integridad referencial: Todas las claves foráneas están correctamente enlazadas.
- Normalización: El modelo está en 3FN (Tercera Forma Normal), evitando redundancias.
- Escalabilidad: Es fácil agregar funcionalidades como inventario, pagos o usuarios administradores.

---

## 🛠 Herramientas Utilizadas

    MySQL Workbench

    Draw.io para diagramas


---

**Autores**: Vanessa Gómez López y Santiago Restrepo Arismendy  