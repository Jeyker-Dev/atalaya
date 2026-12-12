# Arquitectura

## Componentes

```
┌──────────────────────────┐        HTTPS (saliente desde el VPS)       ┌──────────────────────────┐
│ Panel Atalaya (Laravel)  │ <───────────────────────────────────────── │ Companion (en cada VPS)  │
│ Livewire, Flux, MySQL,   │ ──────────────────────────────────────────> │ métricas, logs, checks,  │
│ Reverb, colas, scheduler │   comandos firmados (solo acciones listadas)│ acciones de lista blanca │
└──────────────────────────┘                                              └──────────────┬───────────┘
          ▲                                                                              │
          │ checks externos (uptime)                                                     ▼
┌─────────┴──────────┐                                                 ┌──────────────────────────────┐
│ Worker de checks   │  consulta tus URLs y puertos desde fuera        │ Docker socket proxy (solo    │
│ (corre en el panel)│                                                 │ endpoints de lectura y acción│
└────────────────────┘                                                 │ permitidos)                  │
                                                                       └──────────────────────────────┘
```

### Panel (Laravel)

- Interfaz, autorización con Policies y 2FA.
- Recibe datos del companion, guarda historial, evalúa alertas y envía notificaciones.
- Lógica de negocio en Actions, igual que FunWork.
- Logs en vivo con Reverb.

### Companion

- Servicio pequeño que corre en cada VPS, con los permisos mínimos.
- **Conexión saliente:** el companion inicia la conexión hacia el panel. Así el VPS no necesita abrir puertos extra para Atalaya.
- Envía métricas, estado de contenedores y logs. Ejecuta solo acciones de una lista cerrada, firmadas por el panel.
- Lenguaje pendiente de decidir (ver abajo).

### Worker de checks externos

- Corre en el panel o en un servicio separado, nunca en el mismo VPS que vigila.
- Razón: si el VPS cae, el check desde dentro tampoco avisa.

## Acceso a Docker

Montar el socket de Docker en cualquier contenedor equivale a dar root en el servidor. Por eso:

- Ningún contenedor de Atalaya monta el socket directamente.
- Un **proxy de socket** (por ejemplo `tecnativa/docker-socket-proxy`) expone solo los endpoints necesarios, en modo solo lectura salvo las acciones aprobadas.
- El companion habla con el proxy, no con el socket.

Esto es una recomendación técnica que conviene verificar al diseñar la fase 1.

## Comunicación

- Companion → panel: HTTPS con token por servidor, cifrado en la base de datos.
- Panel → companion: solo mensajes firmados con HMAC, con marca de tiempo para evitar repeticiones.
- Lista de acciones del companion: definida en código, no configurable desde el panel. Así una cuenta comprometida no puede agregar comandos nuevos.

## Modelo de datos (borrador)

| Tabla | Contenido |
|---|---|
| `servers` | Nombre, IP, proveedor, token del companion (cifrado), último contacto |
| `services` | Nombre, tipo (web, API, DB), URL o puerto, servidor, proyecto vinculado |
| `checks` | Servicio, tipo, intervalo, código esperado, umbral |
| `check_results` | Resultado, tiempo de respuesta, fecha. Con retención |
| `metrics` | Servidor, métrica, valor, fecha. Agregadas con el tiempo |
| `log_entries` | Servidor, contenedor, nivel, texto, fecha. Con retención |
| `alerts` | Regla, estado, último cambio, canal |
| `actions` | Usuario, servidor, acción, parámetros, resultado, salida, fecha |
| `backups` | Servicio, fecha, tamaño, destino, resultado |
| `certificates` | Dominio, vencimiento |
| `scheduled_jobs` | Nombre, servidor, última ejecución, resultado |

## Decisiones pendientes

1. **Lenguaje del companion:** Go genera un binario estático, pequeño y sin dependencias en el VPS. PHP reutiliza lo que ya sabes, pero exige runtime en cada servidor. Recomendación: Go, por consumo bajo y despliegue simple. Costo: aprender un lenguaje nuevo.
2. **Acceso a Docker:** proxy de socket (recomendado) o un agente con acceso directo.
3. **Donde vive el panel:** en el mismo VPS que vigila o en otro. Recomendación: otro servidor o un servicio externo, para que siga funcionando si el VPS principal cae.
4. **Almacenamiento de métricas:** tablas propias en MySQL con agregación, o una base de series de tiempo. Recomendación: MySQL al inicio, por simplicidad.
