# Diseño de Base de Datos - MotoTracker

## 📊 Diagrama Entidad-Relación

```
┌─────────────────┐
│     USERS       │
├─────────────────┤
│ id (PK)         │
│ email           │
│ password_hash   │
│ first_name      │
│ last_name       │
│ created_at      │
│ updated_at      │
└────────┬────────┘
         │
         │ 1:N
         │
┌────────▼────────────┐
│     VEHICLES        │
├─────────────────────┤
│ id (PK)             │
│ user_id (FK)        │
│ brand               │
│ model               │
│ year                │
│ license_plate       │
│ vehicle_type        │ (MOTO/CAR)
│ current_mileage     │
│ purchase_date       │
│ notes               │
│ is_active           │
│ created_at          │
│ updated_at          │
└────────┬────────────┘
         │
         ├──────────────┐
         │              │
         │ 1:N          │ 1:N
         │              │
┌────────▼──────────┐  │
│  MAINTENANCES     │  │
├───────────────────┤  │
│ id (PK)           │  │
│ vehicle_id (FK)   │  │
│ maintenance_date  │  │
│ maintenance_type  │  │ (OIL/FILTERS/BRAKES/TIRES/CHAIN/OTHER)
│ description       │  │
│ cost              │  │
│ mileage           │  │
│ workshop          │  │
│ notes             │  │
│ created_at        │  │
│ updated_at        │  │
└───────────────────┘  │
                       │
                ┌──────▼──────────┐
                │    EXPENSES     │
                ├─────────────────┤
                │ id (PK)         │
                │ vehicle_id (FK) │
                │ expense_date    │
                │ expense_type    │ (FUEL/PARTS/ACCESSORIES/INSURANCE/TAXES/OTHER)
                │ amount          │
                │ mileage         │
                │ description     │
                │ notes           │
                │ created_at      │
                │ updated_at      │
                └─────────────────┘
```

## 🗂️ Tablas Detalladas

### 1. USERS (Usuarios)

Almacena la información de los usuarios de la aplicación.

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
```

**Campos:**
- `id`: Identificador único del usuario
- `email`: Email único para login
- `password_hash`: Contraseña encriptada (BCrypt)
- `first_name`: Nombre del usuario
- `last_name`: Apellido del usuario
- `created_at`: Fecha de registro
- `updated_at`: Última actualización

---

### 2. VEHICLES (Vehículos)

Almacena la información de los vehículos registrados por cada usuario.

```sql
CREATE TYPE vehicle_type_enum AS ENUM ('MOTO', 'CAR');

CREATE TABLE vehicles (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    brand VARCHAR(100) NOT NULL,
    model VARCHAR(100) NOT NULL,
    year INTEGER NOT NULL CHECK (year >= 1900 AND year <= 2100),
    license_plate VARCHAR(20) UNIQUE,
    vehicle_type vehicle_type_enum NOT NULL,
    current_mileage INTEGER NOT NULL CHECK (current_mileage >= 0),
    purchase_date DATE,
    notes TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_vehicles_user_id ON vehicles(user_id);
CREATE INDEX idx_vehicles_license_plate ON vehicles(license_plate);
CREATE INDEX idx_vehicles_is_active ON vehicles(is_active);
```

**Campos:**
- `id`: Identificador único del vehículo
- `user_id`: Referencia al propietario
- `brand`: Marca (ej: KTM, Honda, Toyota)
- `model`: Modelo (ej: 390 Duke, CB190R, Corolla)
- `year`: Año del vehículo
- `license_plate`: Placa única
- `vehicle_type`: Tipo (MOTO o CAR)
- `current_mileage`: Kilometraje actual
- `purchase_date`: Fecha de compra
- `notes`: Notas adicionales
- `is_active`: Si el vehículo está activo
- `created_at`: Fecha de registro
- `updated_at`: Última actualización

---

### 3. MAINTENANCES (Mantenimientos)

Registra todos los mantenimientos realizados a cada vehículo.

```sql
CREATE TYPE maintenance_type_enum AS ENUM (
    'OIL',        -- Cambio de aceite
    'FILTERS',    -- Cambio de filtros
    'BRAKES',     -- Frenos
    'TIRES',      -- Llantas
    'CHAIN',      -- Cadena (motos)
    'BATTERY',    -- Batería
    'OTHER'       -- Otros
);

CREATE TABLE maintenances (
    id BIGSERIAL PRIMARY KEY,
    vehicle_id BIGINT NOT NULL REFERENCES vehicles(id) ON DELETE CASCADE,
    maintenance_date DATE NOT NULL,
    maintenance_type maintenance_type_enum NOT NULL,
    description VARCHAR(255) NOT NULL,
    cost DECIMAL(10, 2) NOT NULL CHECK (cost >= 0),
    mileage INTEGER NOT NULL CHECK (mileage >= 0),
    workshop VARCHAR(200),
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_maintenances_vehicle_id ON maintenances(vehicle_id);
CREATE INDEX idx_maintenances_date ON maintenances(maintenance_date DESC);
CREATE INDEX idx_maintenances_type ON maintenances(maintenance_type);
```

**Campos:**
- `id`: Identificador único del mantenimiento
- `vehicle_id`: Referencia al vehículo
- `maintenance_date`: Fecha del mantenimiento
- `maintenance_type`: Tipo de mantenimiento
- `description`: Descripción breve
- `cost`: Costo del mantenimiento
- `mileage`: Kilometraje al momento del mantenimiento
- `workshop`: Taller donde se realizó
- `notes`: Notas adicionales
- `created_at`: Fecha de registro
- `updated_at`: Última actualización

---

### 4. EXPENSES (Gastos Operativos)

Registra todos los gastos operativos del vehículo.

```sql
CREATE TYPE expense_type_enum AS ENUM (
    'FUEL',        -- Combustible
    'PARTS',       -- Repuestos
    'ACCESSORIES', -- Accesorios
    'INSURANCE',   -- Seguro (SOAT, todo riesgo)
    'TAXES',       -- Impuestos
    'PARKING',     -- Parqueadero
    'TOLLS',       -- Peajes
    'WASH',        -- Lavado
    'OTHER'        -- Otros
);

CREATE TABLE expenses (
    id BIGSERIAL PRIMARY KEY,
    vehicle_id BIGINT NOT NULL REFERENCES vehicles(id) ON DELETE CASCADE,
    expense_date DATE NOT NULL,
    expense_type expense_type_enum NOT NULL,
    amount DECIMAL(10, 2) NOT NULL CHECK (amount >= 0),
    mileage INTEGER CHECK (mileage >= 0),
    description VARCHAR(255),
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_expenses_vehicle_id ON expenses(vehicle_id);
CREATE INDEX idx_expenses_date ON expenses(expense_date DESC);
CREATE INDEX idx_expenses_type ON expenses(expense_type);
```

**Campos:**
- `id`: Identificador único del gasto
- `vehicle_id`: Referencia al vehículo
- `expense_date`: Fecha del gasto
- `expense_type`: Tipo de gasto
- `amount`: Monto del gasto
- `mileage`: Kilometraje al momento del gasto (opcional)
- `description`: Descripción del gasto
- `notes`: Notas adicionales
- `created_at`: Fecha de registro
- `updated_at`: Última actualización

---

## 🔐 Seguridad y Restricciones

### Integridad Referencial
- `ON DELETE CASCADE`: Si se elimina un usuario, se eliminan sus vehículos y todos sus registros
- `ON DELETE CASCADE`: Si se elimina un vehículo, se eliminan sus mantenimientos y gastos

### Validaciones a Nivel de Base de Datos
- Años entre 1900 y 2100
- Kilometrajes no negativos
- Costos y montos no negativos
- Emails únicos
- Placas únicas

### Índices para Performance
- Índices en foreign keys (user_id, vehicle_id)
- Índices en campos de búsqueda frecuente (email, license_plate)
- Índices en fechas con orden descendente (para consultas recientes)
- Índices en tipos enum (para filtros)

---

## 📈 Consultas Comunes Optimizadas

### 1. Obtener todos los vehículos de un usuario con último mantenimiento
```sql
SELECT v.*, m.maintenance_date as last_maintenance
FROM vehicles v
LEFT JOIN LATERAL (
    SELECT maintenance_date
    FROM maintenances
    WHERE vehicle_id = v.id
    ORDER BY maintenance_date DESC
    LIMIT 1
) m ON true
WHERE v.user_id = ? AND v.is_active = true
ORDER BY v.created_at DESC;
```

### 2. Calcular gasto total por vehículo en el mes actual
```sql
SELECT 
    v.id,
    v.brand,
    v.model,
    COALESCE(SUM(m.cost), 0) as maintenance_cost,
    COALESCE(SUM(e.amount), 0) as expenses_cost,
    COALESCE(SUM(m.cost), 0) + COALESCE(SUM(e.amount), 0) as total_cost
FROM vehicles v
LEFT JOIN maintenances m ON v.id = m.vehicle_id 
    AND DATE_TRUNC('month', m.maintenance_date) = DATE_TRUNC('month', CURRENT_DATE)
LEFT JOIN expenses e ON v.id = e.vehicle_id 
    AND DATE_TRUNC('month', e.expense_date) = DATE_TRUNC('month', CURRENT_DATE)
WHERE v.user_id = ?
GROUP BY v.id, v.brand, v.model;
```

### 3. Historial completo de un vehículo
```sql
(
    SELECT 
        'MAINTENANCE' as type,
        maintenance_date as date,
        maintenance_type::text as category,
        description,
        cost as amount,
        mileage
    FROM maintenances
    WHERE vehicle_id = ?
)
UNION ALL
(
    SELECT 
        'EXPENSE' as type,
        expense_date as date,
        expense_type::text as category,
        description,
        amount,
        mileage
    FROM expenses
    WHERE vehicle_id = ?
)
ORDER BY date DESC, type;
```

---

## 🔄 Migraciones y Versionamiento

Usaremos **Flyway** o **Liquibase** para control de versiones de la base de datos.

Estructura de archivos:
```
database/
├── migrations/
│   ├── V1__create_users_table.sql
│   ├── V2__create_vehicles_table.sql
│   ├── V3__create_maintenances_table.sql
│   ├── V4__create_expenses_table.sql
│   └── V5__create_indexes.sql
└── seeds/
    └── dev_data.sql
```

---

**Versión:** 1.0  
**Fecha:** Febrero 2026  
**Autor:** Andre
