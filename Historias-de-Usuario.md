**Crear ubicación**

Como cliente, quiero registrar mi casa u oficina para monitorearla.

Criterios: (a) Puedo crear nombre/dirección/geo; (b) Queda visible en el panel y mapa en ≤2s; (c) Permite asociar sensores.

**Asociar sensor**

Como cliente, quiero vincular un sensor de puerta para activar reglas.

Criterios: (a) Registro con tipo/ID; (b) Estado “activo”/“offline”; (c) Telemetría se ingesta y aparece en la línea de tiempo.

**Definir regla**

Como cliente, quiero definir una regla “Puerta abierta sin presencia 22:00-06:00” para notificar a mi familia.

Criterios: (a) Editor de condición/horario/acciones; (b) Activación efectiva ≤5s; (c) Disparo envía SMS/push con plantilla.

**Botón de pánico**

Como usuario, quiero disparar pánico desde la app para solicitar ayuda inmediata.

Criterios: (a) Envía a central y contactos; (b) Incluye geo y timestamp; (c) Latencia total notificación ≤2s.

**Reporte de eventos**

Como cliente, quiero generar un reporte entre fechas para revisar incidentes.

Criterios: (a) Filtros por ubicación/tipo; (b) Se genera ≤3s; (c) Exportable CSV/PDF.

**Vista operador en tiempo real**

Como operador, quiero ver todas las ubicaciones y alertas para responder rápido.

Criterios: (a) Mapa con estados; (b) Nuevas alertas aparecen ≤1s; (c) Filtrado por sector/criticidad.

**Pérdida de comunicación**

Como operador, quiero recibir alarma cuando una ubicación pierde contacto para tomar acciones.

Criterios: (a) Detección automática; (b) Render en mapa ≤1s; (c) Registro en auditoría.

**Auditoría de acciones**

Como supervisor, quiero ver quién cambió una regla para asegurar control.

Criterios: (a) Bitácora con usuario, acción, antes/después; (b) Exportable; (c) Inmutable.

**Prevención de falsos positivos**

Como operador, quiero marcar un evento como falso para ajustar reglas.

Criterios: (a) Marcación con motivo; (b) No vuelve a notificar si está suprimido; (c) Alimenta dataset de analítica.

**Analítica predictiva**

Como supervisor, quiero recibir predicción de incidentes para actuar preventivamente.

Criterios: (a) Modelo se ejecuta automáticamente; (b) Alerta generada como evento; (c) Tiempo de inferencia ≤4s.