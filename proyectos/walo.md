# WALO | Plataforma SaaS multitenant

> Proyecto de título — Analista Programador, Duoc UC. Desarrollo Full Stack en equipo.

[![Repositorio del equipo](https://img.shields.io/badge/Repositorio-WALO-7552A0?style=flat-square&logo=github&logoColor=white)](https://github.com/cocontador/walo-saas)

## El desafío

Facilitar que microemprendedores chilenos puedan digitalizar su negocio y gestionar una tienda online sin requerir conocimientos técnicos, utilizando una plataforma de suscripción con catálogos públicos y canales de venta digitales.

## La solución del equipo

WALO es una plataforma SaaS de comercio electrónico con arquitectura multitenant. Una misma aplicación permite administrar tiendas independientes, manteniendo el alcance de la información asociado a cada negocio.

### Alcance del proyecto colaborativo

| Dominio | Funcionalidades |
| --- | --- |
| Identidad y acceso | Registro, autenticación y administración de tiendas |
| Catálogo | Productos, categorías, imágenes, filtros y visibilidad |
| Comercio | Vitrina pública por tienda, carrito, pedidos vía WhatsApp |
| Pagos | Integración Khipu y confirmación por webhook |
| Suscripciones | Planes Inicial, Pro y Business, límites de uso |
| Gestión | Panel de administración, analítica y moderación de tiendas |
| Infraestructura | Persistencia relacional, imágenes en la nube y despliegue |

## Mi participación — Paulina Zúñiga

Formé parte del Development Team como desarrolladora Full Stack, en colaboración con Constanza Contador (Scrum Master) y César Mongez (Tech Lead).

Mis principales aportes:

- Desarrollo del CRUD de productos, incluyendo creación, listado, edición y control de estados de visibilidad.
- Gestión de imágenes de productos y tiendas mediante almacenamiento en Cloudflare R2.
- Desarrollo de componentes y lógica relacionados con planes y límites de suscripción.
- Aportes al modelado de datos con Prisma para el aislamiento multitenant.
- Pruebas unitarias y de componentes con Vitest, incluyendo consultas de productos y límites de planes.
- Trabajo en equipo mediante historias de usuario, Scrum, ramas Git y pull requests.

### Arquitectura general del equipo

```mermaid
flowchart TD
  A["Emprendedores / clientes"] --> B["Next.js + React"]
  B --> C["Features y API Routes"]
  C --> AUTH["Auth.js"]
  C --> P["Prisma ORM"]
  P --> DB["PostgreSQL / DigitalOcean"]
  C --> R2["Cloudflare R2<br/>Imágenes"]
  C --> K["Khipu<br/>Pagos y webhooks"]
  CI["GitHub Actions"] --> D["Docker / DigitalOcean"]
  D --> B
```

## Stack del proyecto

- **Frontend:** Next.js 16 (App Router), React, TypeScript y Tailwind CSS.
- **Backend:** Node.js, funciones de servidor, API Routes, Auth.js y Zod.
- **Datos:** PostgreSQL y Prisma ORM 7.
- **Integraciones:** Cloudflare R2 y Khipu.
- **Infraestructura:** Docker, Docker Compose, DigitalOcean y GitHub Actions.
- **Calidad:** Vitest, MSW, ESLint y colaboración con pull requests.

## Metodología y resultado

El equipo organizó el trabajo mediante Scrum, con entregas por sprint, seguimiento de requerimientos y validación de incrementos. El proyecto integra funcionalidades de comercio electrónico, suscripciones y aislamiento de datos en una aplicación modular.

La experiencia me permitió aplicar desarrollo Full Stack en un equipo, modelado relacional, integración de servicios externos y buenas prácticas de calidad de software.

## Evidencia

- [Repositorio original y documentación técnica](https://github.com/cocontador/walo-saas)
- [Guía de testing del proyecto](https://github.com/cocontador/walo-saas/blob/main/TESTING_GUIDE.md)
- [Perfil de GitHub](https://github.com/pauzunigaa)

---

Este caso de estudio documenta mi participación en el proyecto colaborativo; el código fuente y la documentación completa se mantienen en el repositorio original del equipo.
