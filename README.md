# Atalaya

> Ojo que ve, sin entrar al VPS.

Atalaya es un panel propio para vigilar y operar los servicios de uno o varios VPS: aplicaciones web, APIs, bases de datos, contenedores Docker, logs, métricas, respaldos, certificados y tareas programadas, desde un solo lugar y sin entrar por SSH.

## Estado

Fase de discovery. Todavía no hay código. Estos documentos son la base para decidir qué construir primero.

## Stack previsto

- **Panel:** Laravel 13, Livewire v4, Flux, Tailwind, MySQL, Reverb (logs en vivo), colas y scheduler.
- **Companion:** agente ligero en cada VPS que habla con el panel. Lenguaje pendiente (ver `docs/02-arquitectura.md`).
- **Infra:** Docker Compose, Caddy como proxy TLS.

## Documentos

| Archivo | Contenido |
|---|---|
| [docs/00-vision.md](docs/00-vision.md) | Problema, usuarios, principios y lo que no es |
| [docs/01-requisitos.md](docs/01-requisitos.md) | Requisitos priorizados: MVP, v1 y después |
| [docs/02-arquitectura.md](docs/02-arquitectura.md) | Componentes, comunicación y modelo de seguridad |
| [docs/03-roadmap.md](docs/03-roadmap.md) | Fases, entregables y estimaciones |
| [docs/04-riesgos.md](docs/04-riesgos.md) | Riesgos y decisiones pendientes |
