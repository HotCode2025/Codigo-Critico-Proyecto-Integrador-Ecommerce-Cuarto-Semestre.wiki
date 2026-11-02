# Marco Scrum

El equipo trabaja con un marco Scrum simplificado: un backlog de issues, tres sprints cortos y un tablero en GitHub. El detalle completo está en [`docs/organizacion-scrum.md`](https://github.com/HotCode2025/Codigo-Critico-Proyecto-Integrador-Ecommerce-Cuarto-Semestre/blob/main/docs/organizacion-scrum.md).

## Roles

| Rol | Quién |
|---|---|
| Product Owner | Mazara Ariel |
| Scrum Master | Mazara Ariel |
| Equipo de desarrollo | Los 6 integrantes |

## Sprints

| Sprint | Fechas | Objetivo |
|---|---|---|
| Sprint 1 — Cimientos | 22/10 al 26/10 | Repositorio, base de datos, usuarios y catálogo en `main` |
| Sprint 2 — Venta y gestión | 27/10 al 02/11 (extendido desde el 30/10) | Carrito y checkout, admin de productos, pedidos y envíos; infraestructura de deploy |
| Sprint 3 — Cierre | 03/11 al 04/11 | QA completo, verificación del deploy, credenciales, ensayo y mejoras que surgieron del QA |
| Presentación | 05/11 | Defensa con demo |

## Tablero

Las tarjetas se mueven por estas columnas: `Backlog` → `Sprint` → `En curso` → `En revisión` (Pull Request abierto) → `Hecho`.

## Eventos

Reunión diaria, planificación del sprint, revisión del sprint (cada uno muestra su módulo funcionando) y retrospectiva. Cada sprint cerrado tiene su revisión y retrospectiva escrita en la carpeta `docs/`.

## Issues

Cada issue lleva un código en el título (`[ALT-16] API del carrito persistente`), etiquetas de módulo, de capa y de estimación (`puntos:2`, `puntos:3`, `puntos:5` o `puntos:8`) y pertenece al milestone de su sprint. Los Pull Requests cierran su issue con `Closes #n`.
