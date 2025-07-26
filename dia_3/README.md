
# 📘 Aplicar la Normalización al Modelo Relacional

**Proyecto:** Dulce Aroma Cafetería  
**Autores:** Vanessa Gómez López y Santiago Restrepo Arismendy  

---

## ✅ Modelo Relacional Inicial (antes de la normalización)

**CLIENTES**
- id_cliente (PK)
- nombre
- telefono

**PRODUCTOS**
- id_producto (PK)
- nombre
- precio

**PEDIDOS**
- id_pedido (PK)
- fecha
- id_cliente (FK)

**DETALLE_PEDIDOS**
- id_detalle_producto (PK)
- id_pedido (FK)
- id_producto (FK)
- cantidad

---

## ✅ Análisis de las Formas Normales

### 🔹 Primera Forma Normal (1FN)
- **¿Qué se detectó?** Ningún campo contiene valores múltiples.
- **¿Qué se cambió?** No fue necesario cambiar nada.
- **¿Por qué?** Todos los campos tienen valores atómicos. Ej: un teléfono por fila.

### 🔹 Segunda Forma Normal (2FN)
- **¿Qué se detectó?** No hay claves compuestas con dependencias parciales.
- **¿Qué se cambió?** Nada, el modelo ya usaba claves primarias simples.
- **¿Por qué?** Todos los atributos dependen completamente de la PK.

### 🔹 Tercera Forma Normal (3FN)
- **¿Qué se detectó?** No hay atributos que dependan de otros que no sean la clave primaria.
- **¿Qué se cambió?** No se almacena el impuesto como campo calculable.
- **¿Por qué?** Se evita la redundancia y se mejora la consistencia de los datos.

---

## ✅ Modelo Relacional Final (normalizado)

**CLIENTES**
- id_cliente (PK)
- nombre
- telefono

**PRODUCTOS**
- id_producto (PK)
- nombre
- precio

**PEDIDOS**
- id_pedido (PK)
- fecha
- id_cliente (FK)

**DETALLE_PEDIDOS**
- id_detalle (PK)
- id_pedido (FK)
- id_producto (FK)
- cantidad

[Ver PDF del Proyecto](ModeloRelacional(normalización).drawio.pdf)

---

## 📝 Justificación Final

El modelo cumple con las 3 formas normales:  
1FN garantiza datos atómicos.  
2FN asegura dependencia completa de las claves.  
3FN elimina dependencias transitivas.  
No fue necesario rediseñar el modelo original.  
Se mantiene integridad y escalabilidad para futuras ampliaciones.

