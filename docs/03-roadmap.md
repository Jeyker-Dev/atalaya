# Roadmap

Las estimaciones son supuestos de planificación, no datos medidos. Asumen trabajo part-time y pueden cambiar tras la fase 0.

## Fase 0: cimientos (1 semana)

- Repositorio, proyecto Laravel base y entorno Docker Compose.
- Login y 2FA reutilizados de FunWork.
- Companion "hola mundo" que se conecta al panel con token firmado.
- Decisión sobre el lenguaje del companion (ver `02-arquitectura.md`).

**Salida:** un servidor aparece en el panel como "conectado".

## Fase 1: vigilancia MVP (2 a 3 semanas)

- Inventario de servidores, contenedores y servicios (R-01 a R-03).
- Checks HTTP y TCP externos, con historial (R-10 a R-13).
- Métricas del servidor y de contenedores (R-20, R-21).
- Alertas por Telegram con anti-ruido (R-40 a R-42).
- Estado "sin datos" cuando el companion no responde (NF-01).

**Salida:** sabes si algo cayó y por qué, sin entrar al VPS.

## Fase 2: logs y acciones (2 semanas)

- Logs por contenedor con búsqueda (R-30).
- Reinicio y redespliegue con confirmación (R-50, R-51).
- Auditoría de cada acción (R-53).

**Salida:** ves el error y lo corriges desde el panel.

## Fase 3: operación completa (2 a 3 semanas)

- Respaldos, certificados, tareas programadas, puertos y actualizaciones (R-60, R-61, R-70 a R-72).
- Logs en vivo con Reverb (R-31) y reporte de excepciones de tus apps (R-33).
- Historial de despliegues (R-80).
- Lista blanca de comandos (R-52).

**Salida:** un solo lugar para todo lo que hoy revisas a mano.

## Fase 4: después

- Varios VPS con vistas consolidadas.
- Roles de solo lectura (R-92).
- Verificación de restauración de respaldos (R-62), rollback (R-81) y revisión de intentos de acceso (R-73).

## Resumen

| Fase | Estimación | Acumulado |
|---|---|---|
| 0 | 1 semana | 1 semana |
| 1 | 2 a 3 semanas | 3 a 4 semanas |
| 2 | 2 semanas | 5 a 6 semanas |
| 3 | 2 a 3 semanas | 7 a 9 semanas |

El MVP útil es la fase 1. Ya reemplaza la mayor parte de las veces que entras por SSH a revisar si algo está caído.
