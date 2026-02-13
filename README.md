# MotoTracker

Sistema de gestión y control de vehículos personales (motos/carros) para seguimiento de mantenimientos, gastos y estado general.

## 🎯 Objetivo

Proporcionar una herramienta web profesional para que propietarios de vehículos puedan:
- Registrar y gestionar sus vehículos
- Llevar control detallado de mantenimientos
- Monitorear gastos operativos
- Visualizar estadísticas y tendencias
- Recibir alertas de mantenimiento preventivo

## 🏗️ Arquitectura

**Backend:**
- Java 17 + Spring Boot 3
- PostgreSQL
- JWT Authentication
- Swagger/OpenAPI

**Frontend:**
- React + TypeScript
- Vite
- TailwindCSS
- React Query

**DevOps:**
- Docker & Docker Compose
- GitHub Actions CI/CD
- Deploy: Vercel (Frontend) + Railway/Render (Backend)

## 📁 Estructura del Proyecto

```
mototracker/
├── docs/              # Documentación técnica y de producto
├── backend/           # API REST en Spring Boot
├── frontend/          # Aplicación React
├── database/          # Scripts SQL y migraciones
├── docker/            # Configuración Docker
└── .github/workflows/ # CI/CD pipelines
```

## 📚 Documentación

- [Definición de Producto](docs/01-product-definition.md)
- [Diseño de Base de Datos](docs/02-database-design.md)
- [Arquitectura del Sistema](docs/03-architecture.md)
- [Especificación de API](docs/04-api-specification.md)

## 🚀 Quick Start

_(Por definir cuando tengamos código)_

## 👨‍💻 Autor

Andre - Full Stack Developer

## 📄 Licencia

MIT License
