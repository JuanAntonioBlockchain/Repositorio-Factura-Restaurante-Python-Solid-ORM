# Ejercicio final: Restaurante con SQLAlchemy y SOLID

Aplicación en Python que gestiona productos y pedidos de un restaurante usando **SQLAlchemy** (ORM) sobre **MySQL**, organizada según los principios **SOLID** (cada módulo tiene una única responsabilidad).

## Estructura del proyecto

| Archivo | Responsabilidad |
|---|---|
| `producto.py` | Modelo `Producto`, configuración del motor de base de datos y la sesión |
| `pedido.py` | Modelos `Pedido` y `PedidoProducto` (relación pedido-producto) y cálculo del total |
| `descuento.py` | Aplicación de un porcentaje de descuento a un pedido |
| `factura.py` | Generación del texto de la factura de un pedido |
| `api.py` | Consulta de un pedido por nombre de cliente |
| `reporte.py` | Generación de un reporte en PDF con todos los pedidos |
| `main.py` | Punto de entrada: ejecuta el flujo completo de ejemplo |

## Modelo de datos

- **productos**: `id`, `nombre`, `tipo`, `precio`, `disponible`
- **pedidos**: `id`, `cliente`, `fecha`, `total`
- **pedido_producto**: `id`, `pedido_id`, `producto_id`, `cantidad` (tabla intermedia)

## Requisitos

- Python 3.10 o superior
- MySQL en `localhost:3306` con una base de datos llamada `restauranteBD`
- Librerías de Python:

```bash
pip install sqlalchemy pymysql reportlab
```

## Configuración

La contraseña de MySQL (usuario `root`) se lee de la variable de entorno `DB_PASSWORD`. Hay un ejemplo en `.env.example`. **No subas tu contraseña real a GitHub.**

En Linux o Mac:

```bash
export DB_PASSWORD="tu_contraseña"
```

Crea la base de datos antes de ejecutar:

```sql
CREATE DATABASE restauranteBD;
```

## Ejecución

```bash
python main.py
```

El programa hace lo siguiente:

1. Crea dos productos (Pizza margarita y Coca Cola).
2. Crea un pedido para un cliente y le añade los productos.
3. Calcula el total del pedido.
4. Aplica un descuento del 10 %.
5. Muestra la factura por pantalla.
6. Consulta el pedido por nombre de cliente.
7. Genera el archivo `reporte_pedidos.pdf`.

## Autor

Juan Antonio, ejercicio del curso de Python con ORM y SOLID.
