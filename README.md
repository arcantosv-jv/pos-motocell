# Sistema de Inventario y Punto de Venta para Accesorios de Celular

Monorepo listo para arrancar con **FastAPI + PostgreSQL + React/Vite + Docker Compose**.

## Lo que incluye

- Autenticación JWT
- Roles iniciales: **admin** y **cashier**
- Sucursales y restricción por sucursal para cajeros
- Catálogo de productos con alcance global o por sucursal
- Precio base, costo sensible solo para admin, stock mínimo
- Inventario por sucursal
- POS con descuento fijo o precio final editable
- Venta aunque el stock llegue a 0 o negativo
- Alertas por correo al llegar a stock mínimo, 0 o negativo
- Historial de movimientos
- Cancelación de ventas con reversa de inventario
- Gastos por sucursal
- Dashboard admin y dashboard cajero
- Reportes financieros, ventas, cortes diarios y cierres de caja
- Exportación a Excel y PDF
- Importación masiva de productos desde CSV/XLSX
- Ticket imprimible
- Prueba básica de humo

## Stack elegido

Se eligió **Python con FastAPI** porque permite entregar más cobertura funcional en menos tiempo sin perder mantenibilidad:

- desarrollo rápido de API y validaciones
- integración simple con Excel/PDF/correo
- SQLAlchemy para PostgreSQL
- frontend independiente y ligero con React

## Estructura

```text
inventario_pos_celulares/
├─ backend/
│  ├─ app/main.py
│  ├─ requirements.txt
│  ├─ Dockerfile
│  └─ tests/test_smoke.py
├─ frontend/
│  ├─ src/App.jsx
│  ├─ src/main.jsx
│  ├─ src/styles.css
│  ├─ package.json
│  ├─ vite.config.js
│  └─ Dockerfile
├─ docs/templates/product_import_template.csv
├─ scripts/dev.sh
├─ scripts/test_backend.sh
├─ docker-compose.yml
├─ .env.example
└─ README.md
```

## Arranque rápido

1. Copia variables:

```bash
cp .env.example .env
```

2. Levanta todo:

```bash
docker compose up --build
```

3. Frontend:

- http://localhost:5173

4. Backend:

- http://localhost:8000
- Docs: http://localhost:8000/docs

## Usuario inicial

- Email: `admin@example.com`
- Password: `Admin123*`

Se crea automáticamente en el primer arranque.

## Variables relevantes

- `DATABASE_URL`: conexión a PostgreSQL
- `SECRET_KEY`: JWT
- `DEFAULT_ADMIN_EMAIL`
- `DEFAULT_ADMIN_PASSWORD`
- `SMTP_*`: para alertas por correo
- `FRONTEND_URL`: CORS
- `VITE_API_BASE`: URL base del backend para el frontend

## Flujo funcional principal

### Admin

- crea sucursales
- crea cajeros y los asigna a una sucursal
- crea y actualiza productos
- ve costos, utilidad, reportes globales y top vendidos
- registra entradas de mercancía
- consulta inventario negativo y mínimos
- revisa gastos y resultados por sucursal

### Cajero

- inicia sesión solo para su sucursal
- vende, cancela ventas y consulta su operación
- registra gastos en su sucursal
- visualiza su resumen y cortes propios
- no ve costos de compra ni datos de otras sucursales

## Importación masiva

Endpoint:

- `POST /imports/products`

Archivo esperado con columnas:

- `internal_code`
- `name`
- `product_type`
- `scope` (`global` o `branch`)
- `branch_name`
- `base_price`
- `purchase_cost`
- `min_stock`
- `active`

Se usa `internal_code` como referencia principal para crear o actualizar.

## Pruebas

```bash
docker compose exec backend pytest -q
```

## Scripts auxiliares

```bash
bash scripts/dev.sh
bash scripts/test_backend.sh
```

## Observaciones

- El backend es funcional y coherente para pruebas reales.
- La UI está pensada para operar rápido y servir como base productiva inicial.
- Para producción conviene añadir migraciones formales con Alembic, refresh tokens, auditoría ampliada, colas para correo y pruebas más profundas.
# pos-motocell
