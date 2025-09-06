<html>
<body>
<!--StartFragment-->
Requerimiento No Funcional (RNF) | Atributo de Calidad Derivado | Especificación / Escenario
-- | -- | --
El sistema debe procesar hasta 50K señales/minuto sin degradar el servicio. | Escalabilidad / Rendimiento | Arquitectura event-driven con capacidad de escalar horizontalmente en clúster. Ejemplo: pasar de 10K a 50K eventos/minuto manteniendo latencia < 2 segundos.
Disponibilidad mínima del servicio del 99.95%. | Disponibilidad / Confiabilidad | Implementar redundancia, balanceadores de carga y failover automático. Ejemplo: ante la caída de un nodo, el sistema debe seguir procesando eventos sin pérdida.
Protección de la información sensible (datos personales, geolocalización). | Seguridad | Encriptación de datos en tránsito (TLS 1.3) y en reposo (AES-256). Control de accesos con MFA y roles granulares.
El sistema debe ser portable a diferentes nubes y entornos (cloud / on-premise). | Portabilidad | Uso de Docker/Kubernetes y despliegue automatizado con CI/CD. Ejemplo: migrar de AWS a Azure sin cambiar el código base.
Debe permitir la incorporación de nuevas reglas de negocio sin afectar la operación. | Mantenibilidad / Modificabilidad | Arquitectura basada en microservicios con configuración dinámica de reglas. Ejemplo: agregar una regla de notificación sin reiniciar el sistema.
Integración con APIs externas y dispositivos heterogéneos. | Interoperabilidad | Exposición de APIs REST/GraphQL y soporte de protocolos IoT estándar. Ejemplo: integrar sensores de diferentes fabricantes en un mismo panel.
Panel de control intuitivo para operadores y clientes. | Usabilidad | Dashboards con métricas claras, mapas en tiempo real y reportes descargables. Ejemplo: un operador nuevo entiende un incidente en < 5 minutos.
Cumplimiento de normas regulatorias (GDPR, Habeas Data). | Auditabilidad / Seguridad | Registro de accesos y trazabilidad de eventos. Ejemplo: cada acción de usuario queda documentada en logs inmutables.
Tiempo de respuesta a eventos críticos ≤ 2 segundos. | Rendimiento / Latencia | Optimización del motor de reglas y uso de colas de mensajes en memoria. Ejemplo: alerta de pánico recibida por operador en menos de 2 segundos.
Capacidad de crecer en número de clientes nacionales e internacionales. | Escalabilidad / Internacionalización | Multi-tenant y soporte de múltiples idiomas/zonas horarias. Ejemplo: panel configurable en español e inglés según cliente.

<!--EndFragment-->
</body>
</html>