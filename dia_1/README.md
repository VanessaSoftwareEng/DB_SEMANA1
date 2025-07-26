# Dulce Aroma Cafetería – Pensando como una Base de Datos

**Autores**: Vanessa Gómez López y Santiago Restrepo Arismendy  
**Proyecto**: Ejercicio Grupal – Modelo de Datos para Dulce Aroma Cafetería

---

## Paso 1: Definir el negocio

**Dulce Aroma Cafetería** es un negocio que ofrece café, postres y comidas rápidas. Atiende tanto en el local como por pedidos a domicilio.

---

## Paso 2: Pensar en los datos (Base de datos relacional – SQL)

### ✅ Modelo SQL

#### 1. Tabla: Clientes
- `IDclientes` (clave primaria)
- `Nombre`
- `Teléfono`

#### 2. Tabla: Pedidos
- `IDpedidos` (clave primaria)
- `Fecha`
- `ClienteID` (clave foránea que se relaciona con `Clientes.ID`)

#### 3. Tabla: Productos
- `IDproductos` (clave primaria)
- `Nombre`
- `Precio`

### Relaciones
- Cada **Pedido** pertenece a un **Cliente** (relación uno a muchos).
- Un **Pedido** puede incluir varios **Productos** (se puede usar una tabla intermedia opcional como `DetallePedidos`).

---

## Paso 3: Pensar en los datos (Base de datos NoSQL)

```json
{
  "cliente": {
    "nombre": "Carlos Pérez",
    "telefono": "987654321",
    "pedidos": [
      {
        "fecha": "2025-07-20",
        "productos": [
          { "nombre": "Café latte", "cantidad": 1, "precio": 3.50 },
          { "nombre": "Croissant", "cantidad": 2, "precio": 2.00 }
        ]
      },
      {
        "fecha": "2025-07-22",
        "productos": [
          { "nombre": "Empanada", "cantidad": 3, "precio": 1.50 }
        ]
      }
    ]
  }
}
```

---

## Paso 4: Conclusión del equipo

### ✅ ¿Qué ventaja tiene guardar los datos en tablas?
- Facilita la organización estructurada.
- Evita la duplicación de datos.
- Permite consultas complejas con relaciones claras entre entidades.

### ✅ ¿Qué ventaja tiene tener todo junto en un documento?
- Acceso rápido y directo a toda la información relacionada con un cliente.
- Ideal para aplicaciones con lecturas frecuentes y estructura estable.

### ✅ ¿Qué sistema sería mejor para nuestra cafetería y por qué?
- Recomendamos un sistema relacional (SQL) porque:
- Necesitamos gestionar inventario.
- Es importante registrar ventas con precisión.
- Requiere generar reportes contables.
- Las relaciones entre clientes, pedidos y productos están bien definidas, lo que lo hace ideal para una base de datos estructurada.

---

## Conclusión

Aunque NoSQL puede ofrecer simplicidad y velocidad en ciertas lecturas, un sistema SQL nos da la estructura y control necesarios para operar eficientemente nuestro negocio.