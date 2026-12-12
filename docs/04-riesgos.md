# Riesgos y decisiones pendientes

## Riesgos

| ID | Riesgo | Impacto | Mitigación |
|---|---|---|---|
| K-01 | Acceso al socket de Docker da root en el servidor | Crítico | Proxy de socket con endpoints mínimos; el panel nunca lo monta |
| K-02 | Panel hackeado y usado para ejecutar acciones | Alto | 2FA, auditoría, confirmación, lista blanca fija en el companion |
| K-03 | Token del companion robado | Alto | Token por servidor, rotable, cifrado, con alcance limitado |
| K-04 | El panel vive en el VPS que vigila y cae con él | Alto | Checks externos y panel en otro servidor |
| K-05 | Ruido de alertas que termina ignorándose | Medio | Anti-ruido por cambio de estado, umbrales con histeresis |
| K-06 | Logs y métricas llenan el disco del VPS | Medio | Retención y limpieza automática (NF-04) |
| K-07 | Companion desactualizado frente al panel | Medio | Versión en el handshake y aviso en el panel |
| K-08 | Alcance crece antes del MVP | Alto | Fases cerradas; cada idea nueva va al backlog, no a la fase actual |
| K-09 | Dependencia de Telegram para alertas | Bajo | Canal de respaldo por email (fase 3) |
| K-10 | Competir con herramientas maduras sin valor propio | Medio | Enfocarse en lo que nadie junta: contexto de proyecto, acciones auditadas y checks externos |

## Decisiones pendientes

1. Lenguaje del companion: Go (recomendado) o PHP.
2. Acceso a Docker: proxy de socket (recomendado) o agente directo.
3. Ubicación del panel: fuera del VPS vigilado (recomendado).
4. Almacenamiento de métricas: MySQL al inicio (recomendado).
5. Nombre de dominio y revisión de marca para "Atalaya".
6. Si Atalaya se registra como proyecto en Keystone, con sus áreas Backend, Frontend y Database.

## Preguntas abiertas para ti

- ¿Cuántos VPS planeas vigilar en el primer año?
- ¿Tus apps reportan errores hoy, o solo los revisas en logs?
- ¿Qué respaldos tienes ahora y cómo sabes que funcionan?
