# Vivero Bosque Antiguo | E-commerce

> Proyecto académico colaborativo de Duoc UC · Desarrollo web Full Stack.

![Página de inicio del vivero](../assets/projects/bosque-antiguo/inicio.jpg)

## Desafío y solución

Desarrollar una tienda web para un vivero, con una experiencia de búsqueda y compra de plantas y separación de responsabilidades entre interfaz y servicios backend.

El trabajo del equipo abarca un prototipo HTML/CSS/JavaScript, una interfaz React y servicios independientes. Mi participación se centró en el **microservicio de productos**, trabajando con Java, Spring Boot, APIs REST y persistencia en Oracle.

## Demostración del proyecto

Las siguientes capturas proceden de una grabación del proyecto ejecutado en local. Muestran una versión de la tienda más completa que el frontend actualmente disponible en la rama pública de GitHub.

| Catálogo de productos | Detalle de producto |
| --- | --- |
| ![Tarjetas de productos destacados](../assets/projects/bosque-antiguo/catalogo.jpg) | ![Detalle con precio, stock y control de cantidad](../assets/projects/bosque-antiguo/detalle.jpg) |

### Carrito de compras

La grabación muestra la selección de un producto, su incorporación al carrito y el resumen de compra.

![Carrito con producto, cantidad y total](../assets/projects/bosque-antiguo/carrito.jpg)

**[Ver demostración en video (MP4, 13 segundos)](../assets/projects/bosque-antiguo/demo.mp4)**

El fragmento muestra la navegación desde el catálogo hasta el carrito, sin audio ni datos personales. No demuestra una transacción de pago completada.

## Tecnologías y arquitectura

- **Frontend:** HTML5, CSS, JavaScript, Bootstrap, React y Vite.
- **Backend:** Java 17, Spring Boot, REST, Maven y Oracle.
- **Herramientas:** Git y GitHub.

```mermaid
flowchart LR
  F["Interfaz React"] --> A["API REST de productos"]
  A --> B["Spring Boot / Java"]
  B --> C["Oracle"]
```

## Código disponible

- [Frontend de catálogo — React](https://github.com/pauzunigaa/bosque-antiguo-react/tree/feat/bootstrap).
- [Prototipo inicial — HTML, CSS, JavaScript y Bootstrap](https://github.com/pauzunigaa/bosque-antiguo/tree/feat/adminpage).

El código publicado documenta componentes específicos del proyecto, por lo que no todas las vistas de la grabación se encuentran en esas ramas. La demostración corresponde al trabajo colaborativo, no exclusivamente a mi aporte.

[Volver al perfil profesional](https://github.com/pauzunigaa)
