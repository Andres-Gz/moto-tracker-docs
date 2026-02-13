# Especificación de API REST - MotoTracker

## 📋 Información General

**Base URL (Dev):** `http://localhost:8080/api`  
**Base URL (Prod):** `https://api.mototracker.com/api`  
**Autenticación:** JWT Bearer Token  
**Content-Type:** `application/json`  
**Versión API:** v1

---

## 🔐 Autenticación

### 1. Registro de Usuario

**Endpoint:** `POST /auth/register`  
**Autenticación:** No requerida

**Request Body:**
```json
{
  "email": "andre@example.com",
  "password": "SecurePass123!",
  "firstName": "Andre",
  "lastName": "García"
}
```

**Response (201 Created):**
```json
{
  "id": 1,
  "email": "andre@example.com",
  "firstName": "Andre",
  "lastName": "García",
  "createdAt": "2026-02-12T10:30:00Z"
}
```

**Errores:**
- `400 Bad Request` - Email ya existe, contraseña débil
- `422 Unprocessable Entity` - Validación fallida

---

### 2. Login

**Endpoint:** `POST /auth/login`  
**Autenticación:** No requerida

**Request Body:**
```json
{
  "email": "andre@example.com",
  "password": "SecurePass123!"
}
```

**Response (200 OK):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "type": "Bearer",
  "expiresIn": 86400,
  "user": {
    "id": 1,
    "email": "andre@example.com",
    "firstName": "Andre",
    "lastName": "García"
  }
}
```

**Errores:**
- `401 Unauthorized` - Credenciales inválidas

---

### 3. Obtener Perfil de Usuario

**Endpoint:** `GET /auth/me`  
**Autenticación:** Requerida

**Headers:**
```
Authorization: Bearer {token}
```

**Response (200 OK):**
```json
{
  "id": 1,
  "email": "andre@example.com",
  "firstName": "Andre",
  "lastName": "García",
  "createdAt": "2026-02-12T10:30:00Z"
}
```

---

## 🚗 Vehículos

### 1. Listar Vehículos del Usuario

**Endpoint:** `GET /vehicles`  
**Autenticación:** Requerida

**Query Parameters:**
- `isActive` (optional): `true` | `false`
- `page` (optional): número de página (default: 0)
- `size` (optional): tamaño de página (default: 20)

**Response (200 OK):**
```json
{
  "content": [
    {
      "id": 1,
      "brand": "KTM",
      "model": "390 Duke",
      "year": 2026,
      "licensePlate": "ABC123",
      "vehicleType": "MOTO",
      "currentMileage": 1500,
      "purchaseDate": "2026-01-15",
      "notes": "Mi primera moto",
      "isActive": true,
      "createdAt": "2026-01-15T08:00:00Z",
      "updatedAt": "2026-02-12T10:30:00Z"
    }
  ],
  "totalElements": 1,
  "totalPages": 1,
  "number": 0,
  "size": 20
}
```

---

### 2. Obtener un Vehículo

**Endpoint:** `GET /vehicles/{id}`  
**Autenticación:** Requerida

**Response (200 OK):**
```json
{
  "id": 1,
  "brand": "KTM",
  "model": "390 Duke",
  "year": 2026,
  "licensePlate": "ABC123",
  "vehicleType": "MOTO",
  "currentMileage": 1500,
  "purchaseDate": "2026-01-15",
  "notes": "Mi primera moto",
  "isActive": true,
  "createdAt": "2026-01-15T08:00:00Z",
  "updatedAt": "2026-02-12T10:30:00Z"
}
```

**Errores:**
- `404 Not Found` - Vehículo no existe o no pertenece al usuario

---

### 3. Crear Vehículo

**Endpoint:** `POST /vehicles`  
**Autenticación:** Requerida

**Request Body:**
```json
{
  "brand": "KTM",
  "model": "390 Duke",
  "year": 2026,
  "licensePlate": "ABC123",
  "vehicleType": "MOTO",
  "currentMileage": 0,
  "purchaseDate": "2026-01-15",
  "notes": "Mi primera moto"
}
```

**Validaciones:**
- `brand`: requerido, max 100 caracteres
- `model`: requerido, max 100 caracteres
- `year`: requerido, entre 1900 y 2100
- `licensePlate`: opcional, único, max 20 caracteres
- `vehicleType`: requerido, valores: `MOTO` | `CAR`
- `currentMileage`: requerido, >= 0
- `purchaseDate`: opcional, formato ISO 8601
- `notes`: opcional, max 1000 caracteres

**Response (201 Created):**
```json
{
  "id": 1,
  "brand": "KTM",
  "model": "390 Duke",
  "year": 2026,
  "licensePlate": "ABC123",
  "vehicleType": "MOTO",
  "currentMileage": 0,
  "purchaseDate": "2026-01-15",
  "notes": "Mi primera moto",
  "isActive": true,
  "createdAt": "2026-02-12T10:30:00Z",
  "updatedAt": "2026-02-12T10:30:00Z"
}
```

---

### 4. Actualizar Vehículo

**Endpoint:** `PUT /vehicles/{id}`  
**Autenticación:** Requerida

**Request Body:** (igual que crear, todos los campos)

**Response (200 OK):** (igual que crear)

---

### 5. Actualizar Kilometraje

**Endpoint:** `PATCH /vehicles/{id}/mileage`  
**Autenticación:** Requerida

**Request Body:**
```json
{
  "currentMileage": 1500
}
```

**Response (200 OK):**
```json
{
  "id": 1,
  "currentMileage": 1500,
  "updatedAt": "2026-02-12T10:30:00Z"
}
```

---

### 6. Eliminar Vehículo (Soft Delete)

**Endpoint:** `DELETE /vehicles/{id}`  
**Autenticación:** Requerida

**Response (204 No Content)**

---

## 🔧 Mantenimientos

### 1. Listar Mantenimientos de un Vehículo

**Endpoint:** `GET /vehicles/{vehicleId}/maintenances`  
**Autenticación:** Requerida

**Query Parameters:**
- `type` (optional): `OIL` | `FILTERS` | `BRAKES` | `TIRES` | `CHAIN` | `BATTERY` | `OTHER`
- `startDate` (optional): formato ISO 8601
- `endDate` (optional): formato ISO 8601
- `page`, `size`, `sort`

**Response (200 OK):**
```json
{
  "content": [
    {
      "id": 1,
      "vehicleId": 1,
      "maintenanceDate": "2026-02-10",
      "maintenanceType": "OIL",
      "description": "Cambio de aceite Motul 5100",
      "cost": 85000.00,
      "mileage": 1000,
      "workshop": "Taller KTM Bogotá",
      "notes": "Próximo cambio a los 5000 km",
      "createdAt": "2026-02-10T14:30:00Z",
      "updatedAt": "2026-02-10T14:30:00Z"
    }
  ],
  "totalElements": 1,
  "totalPages": 1
}
```

---

### 2. Crear Mantenimiento

**Endpoint:** `POST /vehicles/{vehicleId}/maintenances`  
**Autenticación:** Requerida

**Request Body:**
```json
{
  "maintenanceDate": "2026-02-10",
  "maintenanceType": "OIL",
  "description": "Cambio de aceite Motul 5100",
  "cost": 85000.00,
  "mileage": 1000,
  "workshop": "Taller KTM Bogotá",
  "notes": "Próximo cambio a los 5000 km"
}
```

**Validaciones:**
- `maintenanceDate`: requerido
- `maintenanceType`: requerido, enum válido
- `description`: requerido, max 255 caracteres
- `cost`: requerido, >= 0
- `mileage`: requerido, >= 0
- `workshop`: opcional, max 200 caracteres
- `notes`: opcional, max 1000 caracteres

**Response (201 Created):** (igual que el listado)

---

### 3. Actualizar Mantenimiento

**Endpoint:** `PUT /vehicles/{vehicleId}/maintenances/{id}`  
**Autenticación:** Requerida

**Request/Response:** Igual que crear

---

### 4. Eliminar Mantenimiento

**Endpoint:** `DELETE /vehicles/{vehicleId}/maintenances/{id}`  
**Autenticación:** Requerida

**Response (204 No Content)**

---

## 💰 Gastos

### 1. Listar Gastos de un Vehículo

**Endpoint:** `GET /vehicles/{vehicleId}/expenses`  
**Autenticación:** Requerida

**Query Parameters:**
- `type` (optional): `FUEL` | `PARTS` | `ACCESSORIES` | `INSURANCE` | `TAXES` | `PARKING` | `TOLLS` | `WASH` | `OTHER`
- `startDate`, `endDate`, `page`, `size`, `sort`

**Response (200 OK):**
```json
{
  "content": [
    {
      "id": 1,
      "vehicleId": 1,
      "expenseDate": "2026-02-12",
      "expenseType": "FUEL",
      "amount": 45000.00,
      "mileage": 1500,
      "description": "Lleno en Terpel",
      "notes": "Corriente",
      "createdAt": "2026-02-12T09:00:00Z",
      "updatedAt": "2026-02-12T09:00:00Z"
    }
  ],
  "totalElements": 1,
  "totalPages": 1
}
```

---

### 2. Crear Gasto

**Endpoint:** `POST /vehicles/{vehicleId}/expenses`  
**Autenticación:** Requerida

**Request Body:**
```json
{
  "expenseDate": "2026-02-12",
  "expenseType": "FUEL",
  "amount": 45000.00,
  "mileage": 1500,
  "description": "Lleno en Terpel",
  "notes": "Corriente"
}
```

**Validaciones:**
- `expenseDate`: requerido
- `expenseType`: requerido, enum válido
- `amount`: requerido, >= 0
- `mileage`: opcional, >= 0
- `description`: opcional, max 255 caracteres
- `notes`: opcional, max 1000 caracteres

**Response (201 Created):** (igual que listado)

---

### 3. Actualizar Gasto

**Endpoint:** `PUT /vehicles/{vehicleId}/expenses/{id}`  
**Autenticación:** Requerida

---

### 4. Eliminar Gasto

**Endpoint:** `DELETE /vehicles/{vehicleId}/expenses/{id}`  
**Autenticación:** Requerida

**Response (204 No Content)**

---

## 📊 Dashboard / Estadísticas

### 1. Obtener Resumen del Dashboard

**Endpoint:** `GET /dashboard`  
**Autenticación:** Requerida

**Response (200 OK):**
```json
{
  "totalVehicles": 1,
  "activeVehicles": 1,
  "currentMonthExpenses": 130000.00,
  "recentMaintenances": [
    {
      "id": 1,
      "vehicleId": 1,
      "vehicleName": "KTM 390 Duke",
      "maintenanceDate": "2026-02-10",
      "maintenanceType": "OIL",
      "cost": 85000.00
    }
  ],
  "upcomingMaintenances": [],
  "vehicleSummaries": [
    {
      "vehicleId": 1,
      "vehicleName": "KTM 390 Duke",
      "totalMaintenanceCost": 85000.00,
      "totalExpenses": 45000.00,
      "totalCost": 130000.00,
      "lastMaintenance": "2026-02-10"
    }
  ]
}
```

---

### 2. Obtener Estadísticas de un Vehículo

**Endpoint:** `GET /vehicles/{id}/stats`  
**Autenticación:** Requerida

**Query Parameters:**
- `startDate` (optional): formato ISO 8601
- `endDate` (optional): formato ISO 8601

**Response (200 OK):**
```json
{
  "vehicleId": 1,
  "period": {
    "startDate": "2026-01-01",
    "endDate": "2026-02-12"
  },
  "maintenances": {
    "total": 1,
    "totalCost": 85000.00,
    "byType": {
      "OIL": 1,
      "FILTERS": 0,
      "BRAKES": 0
    }
  },
  "expenses": {
    "total": 1,
    "totalAmount": 45000.00,
    "byType": {
      "FUEL": 1,
      "PARTS": 0
    }
  },
  "totalCost": 130000.00,
  "averageCostPerMonth": 65000.00
}
```

---

## 🔍 Búsqueda Global

### Buscar en Historial Completo

**Endpoint:** `GET /vehicles/{vehicleId}/history`  
**Autenticación:** Requerida

**Query Parameters:**
- `search` (optional): búsqueda en descripción/notas
- `startDate`, `endDate`
- `page`, `size`

**Response (200 OK):**
```json
{
  "content": [
    {
      "type": "MAINTENANCE",
      "id": 1,
      "date": "2026-02-10",
      "category": "OIL",
      "description": "Cambio de aceite Motul 5100",
      "amount": 85000.00,
      "mileage": 1000
    },
    {
      "type": "EXPENSE",
      "id": 1,
      "date": "2026-02-12",
      "category": "FUEL",
      "description": "Lleno en Terpel",
      "amount": 45000.00,
      "mileage": 1500
    }
  ],
  "totalElements": 2
}
```

---

## ⚠️ Manejo de Errores

### Estructura de Error

```json
{
  "timestamp": "2026-02-12T10:30:00Z",
  "status": 404,
  "error": "Not Found",
  "message": "Vehicle with id 123 not found",
  "path": "/api/vehicles/123"
}
```

### Códigos de Estado HTTP

- `200 OK` - Éxito
- `201 Created` - Recurso creado
- `204 No Content` - Éxito sin contenido (DELETE)
- `400 Bad Request` - Request inválido
- `401 Unauthorized` - No autenticado
- `403 Forbidden` - No autorizado
- `404 Not Found` - Recurso no existe
- `422 Unprocessable Entity` - Validación fallida
- `500 Internal Server Error` - Error del servidor

---

## 📝 Notas de Implementación

### Autenticación JWT
- Token expira en 24 horas
- Incluir en header: `Authorization: Bearer {token}`
- Si token expira: `401 Unauthorized`

### Paginación
- Default: `page=0`, `size=20`
- Max size: 100
- Sort format: `field,direction` (ej: `createdAt,desc`)

### Fechas
- Formato ISO 8601: `YYYY-MM-DD` o `YYYY-MM-DDTHH:mm:ssZ`
- Timezone: UTC

### Validaciones
- Campos requeridos retornan `422` si faltan
- Formatos inválidos retornan `400`
- Recursos no existentes retornan `404`

---

**Versión:** 1.0  
**Fecha:** Febrero 2026  
**Autor:** Andre
