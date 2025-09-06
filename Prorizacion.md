# Priorización de ASR mediante Escenarios de Calidad

| **ASR** | **Atributo de Calidad** | **Escenario de Calidad** | **Prioridad** |
|---------|--------------------------|--------------------------|---------------|
| Ingesta escalable de eventos | Escalabilidad / Rendimiento | El sistema debe procesar hasta 50K señales/minuto con latencia < 2s. | 🚀 Alta |
| Motor de reglas de baja latencia | Rendimiento / Disponibilidad | Una alerta de pánico debe ser recibida y notificada en ≤ 2s. | 🚀 Alta |
| Almacenamiento híbrido (time-series + relacional) | Confiabilidad / Disponibilidad | Los eventos deben almacenarse en TSDB y consultarse sin pérdida de datos. | 🚀 Alta |
| Alta disponibilidad (99.95%) | Disponibilidad | El sistema debe seguir operativo ante la caída de un nodo o servicio. | 🚀 Alta |
| Notificaciones multicanal | Usabilidad / Confiabilidad | El sistema debe enviar notificaciones por SMS, email y push con reintentos automáticos. | ✅ Media |
| Visualización en tiempo real (mapas) | Usabilidad / Rendimiento | Los operadores deben ver actualizaciones de eventos en < 1s en el dashboard. | 🚀 Alta |
| Seguridad integral (MFA, encriptación, roles) | Seguridad | Los datos sensibles deben estar cifrados y los accesos protegidos con MFA y RBAC. | 🚀 Alta |
| Observabilidad (logs, métricas, trazas) | Mantenibilidad / Auditabilidad | Todas las acciones y fallos deben registrarse y estar disponibles para análisis. | ✅ Media |
| Analítica predictiva desacoplada | Escalabilidad / Modificabilidad | El sistema debe permitir entrenar modelos sin afectar el flujo en tiempo real. | ⚖️ Baja |
| Internacionalización / Multi-tenant | Usabilidad / Escalabilidad | El sistema debe soportar múltiples idiomas y clientes en diferentes zonas horarias. | ⚖️ Baja |
