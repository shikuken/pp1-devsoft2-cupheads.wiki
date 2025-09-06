**Requerimientos Funcionales (RF)**

**Gestión de ubicaciones:** CRUD de ubicaciones (casa, oficina, etc.) por usuario.

**Gestión de dispositivos/sensores:** alta, baja, asociación a ubicaciones y tipificación (apertura, temperatura, humo/gas, CO₂, signos vitales, etc.).

**Reglas de monitoreo:** creación/edición/activación de reglas por evento (p. ej., “puerta abierta sin presencia”) y acciones (SMS, push, llamada automática, alarma a autoridades).

**Botón de pánico:** disparo físico o desde app con captura de ubicación y confirmación visual.

**Notificaciones:** envío multi-canal (SMS, e-mail, push, llamada automatizada) con plantillas y prioridades.

**Panel de monitoreo (central):** vista en tiempo real del estado de ubicaciones, eventos, mapa y salud de la plataforma para operadores.

**Mapas y geovisualización:** mostrar posición de ubicaciones, pérdida de comunicación (SLA 1s para alerta en mapa), filtrado por sectores.

**Reportes:** generación por rango de fechas ≤3s; exportables (PDF/CSV).

**Consulta histórica:** últimos 24h de eventos y reglas ejecutadas, latencia de visualización ≤2s.

**Autenticación/Autorización:** inicio de sesión ≤3s; perfiles (cliente, operador, supervisor), MFA opcional.

**Auditoria:** traza de acciones de operadores y del sistema (quién, qué, cuándo, dónde).

**Gestión de falsos positivos:** flujos para verificación, supresión temporal, y aprendizaje/etiquetado.

**Analítica y modelos predictivos:** ejecución automática de modelos; procesamiento de un evento analítico ≤4s.

**Administración:** catálogo de países/monedas/normativa, parametrizaciones, SLA, plantillas de mensajes.

**APIs:** ingestión de señales (10k/min nominal, picos 50k/min), webhooks salientes, SDK para dispositivos.