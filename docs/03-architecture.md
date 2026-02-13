# Arquitectura del Sistema - MotoTracker

## 🏗️ Arquitectura General

```
┌─────────────────────────────────────────────────────────────┐
│                        FRONTEND                              │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   React UI   │  │ React Query  │  │  TailwindCSS │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         React Router (Navigation)                     │  │
│  └──────────────────────────────────────────────────────┘  │
└───────────────────────────┬──────────────────────────────────┘
                            │
                            │ HTTP/REST + JWT
                            │
┌───────────────────────────▼──────────────────────────────────┐
│                      BACKEND API                              │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           Spring Security + JWT Filter                │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌───────────┐  ┌────────────┐  ┌──────────┐  ┌─────────┐ │
│  │Controllers│  │  Services  │  │Repository│  │ Entities│ │
│  │   Layer   │→ │   Layer    │→ │  Layer   │→ │  (JPA) │ │
│  └───────────┘  └────────────┘  └──────────┘  └─────────┘ │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         Exception Handler + Validators                │  │
│  └──────────────────────────────────────────────────────┘  │
└───────────────────────────┬──────────────────────────────────┘
                            │
                            │ JDBC/JPA
                            │
┌───────────────────────────▼──────────────────────────────────┐
│                      DATABASE                                 │
│                    PostgreSQL 15+                             │
│                                                              │
│    [users] [vehicles] [maintenances] [expenses]             │
└──────────────────────────────────────────────────────────────┘
```

---

## 🎨 Frontend - React Architecture

### Estructura de Carpetas

```
frontend/
├── src/
│   ├── components/          # Componentes reutilizables
│   │   ├── common/          # Buttons, Inputs, Cards, etc.
│   │   ├── layout/          # Header, Sidebar, Footer
│   │   └── forms/           # Form components
│   ├── pages/               # Páginas principales
│   │   ├── auth/            # Login, Register
│   │   ├── dashboard/       # Dashboard principal
│   │   ├── vehicles/        # CRUD de vehículos
│   │   ├── maintenances/    # CRUD de mantenimientos
│   │   └── expenses/        # CRUD de gastos
│   ├── services/            # Llamadas a la API
│   │   ├── api.ts           # Configuración Axios
│   │   ├── authService.ts
│   │   ├── vehicleService.ts
│   │   ├── maintenanceService.ts
│   │   └── expenseService.ts
│   ├── hooks/               # Custom hooks
│   │   ├── useAuth.ts
│   │   ├── useVehicles.ts
│   │   └── useDebounce.ts
│   ├── context/             # Context API
│   │   └── AuthContext.tsx
│   ├── types/               # TypeScript interfaces
│   │   └── index.ts
│   ├── utils/               # Utilidades
│   │   ├── formatters.ts
│   │   └── validators.ts
│   ├── App.tsx
│   └── main.tsx
├── public/
├── package.json
├── tsconfig.json
├── vite.config.ts
└── tailwind.config.js
```

### Librerías Principales

```json
{
  "dependencies": {
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "react-router-dom": "^6.22.0",
    "@tanstack/react-query": "^5.20.0",
    "axios": "^1.6.0",
    "date-fns": "^3.3.0",
    "recharts": "^2.12.0",
    "react-hook-form": "^7.50.0",
    "zod": "^3.22.0"
  },
  "devDependencies": {
    "typescript": "^5.3.0",
    "vite": "^5.1.0",
    "tailwindcss": "^3.4.0",
    "@types/react": "^18.2.0"
  }
}
```

### Flujo de Datos

1. **Usuario interactúa** → Component
2. **Component dispara** → React Query Hook
3. **Hook llama** → Service (Axios)
4. **Service hace request** → Backend API
5. **Response vuelve** → React Query cache
6. **Component re-renderiza** con nuevos datos

### Autenticación Flow

```
Login Component
    ↓
authService.login(email, password)
    ↓
POST /api/auth/login
    ↓
Backend valida y retorna JWT
    ↓
Token guardado en localStorage
    ↓
AuthContext actualizado
    ↓
Redirect a Dashboard
```

---

## ⚙️ Backend - Spring Boot Architecture

### Estructura de Carpetas

```
backend/
├── src/
│   ├── main/
│   │   ├── java/com/mototracker/
│   │   │   ├── MotoTrackerApplication.java
│   │   │   ├── config/
│   │   │   │   ├── SecurityConfig.java
│   │   │   │   ├── JwtConfig.java
│   │   │   │   └── CorsConfig.java
│   │   │   ├── controller/
│   │   │   │   ├── AuthController.java
│   │   │   │   ├── VehicleController.java
│   │   │   │   ├── MaintenanceController.java
│   │   │   │   └── ExpenseController.java
│   │   │   ├── service/
│   │   │   │   ├── AuthService.java
│   │   │   │   ├── VehicleService.java
│   │   │   │   ├── MaintenanceService.java
│   │   │   │   └── ExpenseService.java
│   │   │   ├── repository/
│   │   │   │   ├── UserRepository.java
│   │   │   │   ├── VehicleRepository.java
│   │   │   │   ├── MaintenanceRepository.java
│   │   │   │   └── ExpenseRepository.java
│   │   │   ├── entity/
│   │   │   │   ├── User.java
│   │   │   │   ├── Vehicle.java
│   │   │   │   ├── Maintenance.java
│   │   │   │   └── Expense.java
│   │   │   ├── dto/
│   │   │   │   ├── request/
│   │   │   │   └── response/
│   │   │   ├── security/
│   │   │   │   ├── JwtTokenProvider.java
│   │   │   │   ├── JwtAuthenticationFilter.java
│   │   │   │   └── UserDetailsServiceImpl.java
│   │   │   ├── exception/
│   │   │   │   ├── GlobalExceptionHandler.java
│   │   │   │   ├── ResourceNotFoundException.java
│   │   │   │   └── UnauthorizedException.java
│   │   │   └── util/
│   │   │       └── DateUtils.java
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-dev.yml
│   │       └── application-prod.yml
│   └── test/
├── pom.xml
└── Dockerfile
```

### Dependencias Principales (pom.xml)

```xml
<dependencies>
    <!-- Spring Boot -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>
    
    <!-- Database -->
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
    </dependency>
    
    <!-- JWT -->
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-api</artifactId>
        <version>0.12.3</version>
    </dependency>
    
    <!-- Swagger/OpenAPI -->
    <dependency>
        <groupId>org.springdoc</groupId>
        <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
        <version>2.3.0</version>
    </dependency>
    
    <!-- Lombok -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
    </dependency>
</dependencies>
```

### Capas y Responsabilidades

#### 1. **Controller Layer**
- Recibe HTTP requests
- Valida inputs con `@Valid`
- Delega lógica al Service
- Retorna ResponseEntity con DTOs

```java
@RestController
@RequestMapping("/api/vehicles")
public class VehicleController {
    
    @PostMapping
    public ResponseEntity<VehicleResponse> createVehicle(
        @Valid @RequestBody VehicleRequest request,
        @AuthenticationPrincipal UserDetails userDetails
    ) {
        // Delega al service
    }
}
```

#### 2. **Service Layer**
- Contiene lógica de negocio
- Valida reglas de negocio
- Orquesta llamadas a repositories
- Transforma Entities a DTOs

```java
@Service
@Transactional
public class VehicleService {
    
    public VehicleResponse createVehicle(VehicleRequest request, Long userId) {
        // Validaciones de negocio
        // Guardar en DB
        // Retornar DTO
    }
}
```

#### 3. **Repository Layer**
- Acceso a datos con Spring Data JPA
- Queries personalizadas con `@Query`
- No contiene lógica de negocio

```java
public interface VehicleRepository extends JpaRepository<Vehicle, Long> {
    List<Vehicle> findByUserIdAndIsActiveTrue(Long userId);
}
```

#### 4. **Entity Layer**
- Mapeo JPA de tablas
- Validaciones básicas con annotations
- Relationships con otras entidades

---

## 🔐 Seguridad

### JWT Authentication Flow

```
1. POST /api/auth/login {email, password}
    ↓
2. AuthService valida credenciales
    ↓
3. JwtTokenProvider genera token
    ↓
4. Response: {token, user}
    ↓
5. Cliente guarda token en localStorage
    ↓
6. Requests subsiguientes incluyen:
   Header: Authorization: Bearer <token>
    ↓
7. JwtAuthenticationFilter valida token
    ↓
8. SecurityContext cargado con usuario
    ↓
9. Controller accede a @AuthenticationPrincipal
```

### Configuración de Seguridad

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) {
        http
            .csrf(csrf -> csrf.disable())
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/swagger-ui/**", "/v3/api-docs/**").permitAll()
                .anyRequest().authenticated()
            )
            .sessionManagement(session -> 
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            )
            .addFilterBefore(jwtAuthenticationFilter(), 
                UsernamePasswordAuthenticationFilter.class);
        
        return http.build();
    }
}
```

---

## 📡 API Design Principles

### RESTful Conventions

- **GET** `/api/vehicles` - Listar vehículos
- **GET** `/api/vehicles/{id}` - Obtener un vehículo
- **POST** `/api/vehicles` - Crear vehículo
- **PUT** `/api/vehicles/{id}` - Actualizar vehículo completo
- **PATCH** `/api/vehicles/{id}` - Actualizar parcial
- **DELETE** `/api/vehicles/{id}` - Eliminar vehículo

### Response Format

**Success (200 OK):**
```json
{
  "data": { ... },
  "message": "Success"
}
```

**Error (4xx/5xx):**
```json
{
  "error": "Resource not found",
  "message": "Vehicle with id 123 does not exist",
  "timestamp": "2026-02-12T10:30:00Z",
  "path": "/api/vehicles/123"
}
```

### Paginación

```
GET /api/vehicles?page=0&size=20&sort=createdAt,desc
```

**Response:**
```json
{
  "content": [...],
  "totalElements": 100,
  "totalPages": 5,
  "number": 0,
  "size": 20
}
```

---

## 🐳 Docker & Deployment

### docker-compose.yml (Desarrollo)

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: mototracker_dev
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  backend:
    build: ./backend
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: dev
      DB_HOST: postgres
      DB_PORT: 5432
      DB_NAME: mototracker_dev
      DB_USER: postgres
      DB_PASSWORD: postgres
      JWT_SECRET: your-secret-key-change-in-prod
    depends_on:
      - postgres

  frontend:
    build: ./frontend
    ports:
      - "5173:5173"
    volumes:
      - ./frontend:/app
      - /app/node_modules
    environment:
      VITE_API_URL: http://localhost:8080

volumes:
  postgres_data:
```

### Deployment Strategy

**Frontend:** Vercel
- Auto-deploy desde GitHub main branch
- Variables de entorno: `VITE_API_URL`

**Backend:** Railway / Render
- Auto-deploy desde GitHub main branch
- PostgreSQL managed database
- Variables de entorno: DB credentials, JWT secret

---

## 📊 Monitoring & Logging

### Backend Logging (Logback)

```xml
<configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>
    
    <logger name="com.mototracker" level="DEBUG"/>
    <logger name="org.springframework.web" level="INFO"/>
    
    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
    </root>
</configuration>
```

### Frontend Error Tracking

- Console logging en desarrollo
- Sentry integration (futuro) para producción

---

**Versión:** 1.0  
**Fecha:** Febrero 2026  
**Autor:** Andre
