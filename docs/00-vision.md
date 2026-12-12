# Visión

## Problema

Hoy los servicios de un VPS (apps, APIs, bases de datos, contenedores) se revisan entrando por SSH: ver logs, reiniciar algo, correr un comando, buscar por qué falló. Eso es lento, depende de memoria y deja sin visibilidad cuando no estás frente a la máquina. Las herramientas existentes resuelven piezas sueltas (métricas, uptime, logs, contenedores), pero ninguna junta todo con el contexto de tus proyectos.

## Qué es Atalaya

Un panel web propio que muestra el estado real de tus servicios, te avisa cuando algo falla y te permite actuar con seguridad sin abrir una terminal.

## Principios

1. **Ver primero, actuar después.** La mayoría del valor es visibilidad. Las acciones vienen en una fase posterior y siempre pasan por confirmación.
2. **Sin terminal libre.** Los comandos son acciones concretas de una lista blanca, nunca una shell abierta.
3. **Todo acción queda registrada.** Quién hizo qué, cuándo y con qué resultado.
4. **Vigilancia desde afuera.** Los checks de disponibilidad no dependen del VPS que vigilan.
5. **Un VPS hoy, varios mañana.** El modelo de datos nace preparado para más de un servidor.
6. **Mínimo privilegio.** El panel nunca recibe acceso root directo al servidor.

## Usuarios

- **Hoy:** el dueño, único usuario, con 2FA.
- **Después:** posibles colaboradores con roles de solo lectura o de operador. Fuera del MVP.

## Lo que Atalaya no es

- No es un PaaS de despliegue. No compite con Dokploy, Coolify ni CapRover.
- No reemplaza a Grafana ni Prometheus para métricas históricas avanzadas.
- No es una terminal web ni un gestor de archivos del servidor.
- No es un producto público multiusuario en su primera versión.

## Nombre y refrán

**Atalaya**: torre de vigilancia desde la que se ve todo a lo lejos. **Refrán:** "Ojo que ve, sin entrar al VPS."

Pendiente: revisar que el nombre no esté tomado en dominios, GitHub ni marcas.
