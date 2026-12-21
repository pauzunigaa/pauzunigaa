# WALO | Plataforma de comercio electrónico para microemprendedores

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
- Desarrollo de la gestión de categorías y aportes a la relación muchos-a-muchos con productos.
- Participación en la moderación de tiendas: controles de activación, autorización administrativa y pruebas.
- Implementación de aceptación de términos durante el registro y onboarding, con migración de datos y validaciones.
- Mejoras del dashboard y recorridos guiados con Driver.js para facilitar el uso del sistema.
- Trabajo en equipo mediante historias de usuario, Scrum, ramas Git y pull requests.

## Demostración y capturas reales

La grabación corresponde a la ejecución local del proyecto. Se seleccionaron únicamente pantallas de demostración y se recortaron o cubrieron los identificadores de cuenta y tienda. El archivo de video no contiene audio ni pantallas de configuración de pagos.

### Presentación de WALO

![Página inicial de WALO](../assets/projects/walo/portada.jpg)

### Mis aportes en la interfaz

| Gestión de productos | Gestión de categorías |
| --- | --- |
| [![Listado de productos y acciones de gestión](../assets/projects/walo/productos.jpg)](../assets/projects/walo/productos.jpg) | [![Administración y creación de categorías](../assets/projects/walo/categorias.jpg)](../assets/projects/walo/categorias.jpg) |

**Creación de un producto:** el fragmento muestra el formulario, el guardado y la aparición del nuevo producto en el listado.

**[Ver o descargar la demostración en video (MP4 · 16 segundos)](../assets/projects/walo/demo-productos.mp4)**

| Planes y suscripciones | Recorrido guiado con Driver.js |
| --- | --- |
| [![Detalle del plan y límites de uso](../assets/projects/walo/planes.jpg)](../assets/projects/walo/planes.jpg) | [![Ayuda contextual del recorrido guiado](../assets/projects/walo/recorrido.jpg)](../assets/projects/walo/recorrido.jpg) |

### Experiencia de compra — alcance del equipo

![Vitrina de productos y carrito, con la identificación de la tienda cubierta](../assets/projects/walo/carrito.jpg)

El carrito muestra productos, cantidades, opciones de entrega y acceso a las alternativas de pedido mediante Khipu y WhatsApp. No se muestra una transacción de pago completada.

## Arquitectura general del equipo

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

## Evidencia de contribuciones

Se localizaron **13 pull requests de mi cuenta `pauzunigaa` integrados en el repositorio del equipo**. Los siguientes enlaces permiten revisar los cambios y el historial colaborativo.

| Área | Pull requests integrados |
| --- | --- |
| Creación, gestión, búsqueda y estados de productos | [#7](https://github.com/cocontador/walo-saas/pull/7), [#13](https://github.com/cocontador/walo-saas/pull/13), [#14](https://github.com/cocontador/walo-saas/pull/14), [#15](https://github.com/cocontador/walo-saas/pull/15), [#17](https://github.com/cocontador/walo-saas/pull/17) |
| Categorías y relación con productos | [#19](https://github.com/cocontador/walo-saas/pull/19) |
| Almacenamiento y gestión de imágenes | [#21](https://github.com/cocontador/walo-saas/pull/21) |
| Onboarding y aceptación de términos | [#22](https://github.com/cocontador/walo-saas/pull/22) |
| Límites de uso y catálogo de planes | [#27](https://github.com/cocontador/walo-saas/pull/27), [#28](https://github.com/cocontador/walo-saas/pull/28) |
| Moderación de tiendas y controles de administrador | [#29](https://github.com/cocontador/walo-saas/pull/29) |
| Mejoras de interfaz del dashboard | [#30](https://github.com/cocontador/walo-saas/pull/30) |
| Recorridos guiados con Driver.js | [#38](https://github.com/cocontador/walo-saas/pull/38) |

Los enlaces identifican los pull requests abiertos desde mi cuenta e integrados por el equipo; no atribuyen la totalidad del código del proyecto a una sola persona.

## Repositorio y documentación

- [Repositorio original y documentación técnica](https://github.com/cocontador/walo-saas)
- [Guía de testing del proyecto](https://github.com/cocontador/walo-saas/blob/main/TESTING_GUIDE.md)
- [Perfil de GitHub](https://github.com/pauzunigaa)

---

Este caso de estudio documenta mi participación en el proyecto colaborativo; el código fuente y la documentación completa se mantienen en el repositorio original del equipo.
