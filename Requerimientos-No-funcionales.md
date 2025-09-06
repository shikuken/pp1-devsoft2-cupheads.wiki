**Requerimientos No Funcionales (RNF):**

Procesamiento de señal en central ≤2s desde recepción.

Activación efectiva de una nueva regla ≤5s.

Ingesta nominal 10.000 señales/min; picos 50.000/min.

Visualización de eventos 24h y mapa ≤2s; alerta por pérdida de comunicación al mapa ≤1s.

Reporte ≤3s; login ≤3s.

Plataforma 7x24x365.

Disponibilidad de la central de alarmas ≥99,95%.

Alta disponibilidad para servicios críticos (ingesta, reglas, notificaciones, analítica).

Confidencialidad absoluta de datos de clientes y reglas.

Integridad total de datos; cifrado en tránsito y reposo; gestión de llaves.

Control de acceso RBAC/ABAC; MFA para operadores; anti-suplantación.

Escalado horizontal de ingesta, motor de reglas y notificaciones para sostener 50k señales/min.

Soporte a 20 operadores simultáneos (típico) y hasta 100.

Cambios por tecnología/sensores ≤20 horas-hombre.

Incorporar nuevo país (moneda, normativas) ≤40 horas-hombre.

Observabilidad: métricas, trazas distribuidas, logs centralizados.

Backend en Python; herramienta de desarrollo VS Code; BD PostgreSQL.

Despliegue y operación automatizados (CI/CD).

Adecuación a normativas de protección de datos (p. ej., GDPR/LGPD/ley local), retención y trazabilidad.