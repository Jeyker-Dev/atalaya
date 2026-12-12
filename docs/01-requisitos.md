# Requisitos

Prioridad: **MVP** (primera versión usable), **v1** (después del MVP), **Después** (ideas validadas, sin fecha).

## Inventario

| ID | Requisito | Prioridad |
|---|---|---|
| R-01 | Registrar servidores (VPS), con nombre, IP pública y proveedor | MVP |
| R-02 | Descubrir contenedores Docker de cada servidor y agruparlos por proyecto o stack | MVP |
| R-03 | Registrar servicios manualmente (web, API, base de datos) con su URL o puerto | MVP |
| R-04 | Vincular cada servicio con su repo y su proyecto | v1 |

## Salud y disponibilidad

| ID | Requisito | Prioridad |
|---|---|---|
| R-10 | Check HTTP externo por servicio, con código esperado y tiempo de respuesta | MVP |
| R-11 | Check de puerto TCP para bases de datos y servicios sin HTTP | MVP |
| R-12 | Estado por servicio: operativo, degradado, caído, sin datos | MVP |
| R-13 | Historial de disponibilidad (uptime en 24 h, 7 días y 30 días) | MVP |

## Métricas del servidor

| ID | Requisito | Prioridad |
|---|---|---|
| R-20 | CPU, RAM, disco y red del servidor, con gráficas | MVP |
| R-21 | Consumo por contenedor (CPU y RAM) | MVP |
| R-22 | Proyección de llenado de disco ("se llena en X días") | v1 |

## Logs

| ID | Requisito | Prioridad |
|---|---|---|
| R-30 | Ver logs de un contenedor con búsqueda y filtro por texto | MVP |
| R-31 | Logs en vivo (streaming) | v1 |
| R-32 | Filtrar errores y advertencias por servicio y rango de tiempo | v1 |
| R-33 | Endpoint donde tus apps reporten excepciones con contexto | v1 |

## Alertas

| ID | Requisito | Prioridad |
|---|---|---|
| R-40 | Alertas por Telegram cuando un servicio cae o se recupera | MVP |
| R-41 | Alertas por umbral: disco, RAM, CPU sostenida | MVP |
| R-42 | Anti-ruido: no repetir alertas y avisar solo al cambiar de estado | MVP |
| R-43 | Alertas por email y web push | v1 |

## Acciones

| ID | Requisito | Prioridad |
|---|---|---|
| R-50 | Reiniciar un contenedor, con confirmación | v1 |
| R-51 | Redesplegar un servicio (pull de imagen o compose up), con confirmación | v1 |
| R-52 | Ejecutar comandos de una lista blanca definida por el usuario | v1 |
| R-53 | Auditoría de cada acción: usuario, hora, resultado y salida | v1 |
| R-54 | Terminal libre en el servidor | Nunca |

## Respaldos

| ID | Requisito | Prioridad |
|---|---|---|
| R-60 | Registrar cada respaldo: fecha, tamaño, destino y resultado | v1 |
| R-61 | Alertar si no hay respaldo nuevo en el plazo configurado | v1 |
| R-62 | Verificación de restauración en entorno aislado | Después |

## Certificados, tareas y seguridad

| ID | Requisito | Prioridad |
|---|---|---|
| R-70 | Avisar X días antes de que venza un certificado SSL | v1 |
| R-71 | Registrar tareas programadas (cron) y alertar si no corrieron o fallaron | v1 |
| R-72 | Puertos abiertos y actualizaciones de sistema pendientes | v1 |
| R-73 | Intentos fallidos de SSH y de login en las apps, con resumen | Después |

## Deploys

| ID | Requisito | Prioridad |
|---|---|---|
| R-80 | Historial de despliegues por servicio: commit, hora y resultado | v1 |
| R-81 | Rollback a la imagen anterior, con confirmación | Después |

## Usuarios y acceso

| ID | Requisito | Prioridad |
|---|---|---|
| R-90 | Login con Fortify y 2FA (reutilizado de FunWork) | MVP |
| R-91 | Tokens de API para el companion y para agentes (reutilizado de FunWork) | MVP |
| R-92 | Roles: admin y solo lectura | Después |

## No funcionales

| ID | Requisito | Prioridad |
|---|---|---|
| NF-01 | Si el companion cae, el panel muestra el servidor como "sin datos" y no como "sano" | MVP |
| NF-02 | Los secretos (tokens, claves de Telegram) van cifrados en la base de datos | MVP |
| NF-03 | Consumo bajo en el VPS: el companion usa menos de 50 MB de RAM | MVP |
| NF-04 | Retención configurable de métricas y logs, con limpieza automática | MVP |
| NF-05 | Cada acción destructiva pide confirmación explícita | MVP |
| NF-06 | Instalación del companion en un comando | MVP |
