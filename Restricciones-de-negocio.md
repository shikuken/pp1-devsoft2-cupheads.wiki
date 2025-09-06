**Restricción de Negocio 1**

**Descripción de la restricción**: El sistema debe cumplir con regulaciones de protección de datos (ej. GDPR, Habeas Data).

**Usuario que expresa esta restricción**: Área Legal y Cumplimiento.

**Justificación para esta restricción**: Es obligatorio para operar en mercados regulados y evitar sanciones legales.

**Cómo considera que pueda afectar la arquitectura del sistema esta restricción**: Requiere encriptación de datos en tránsito y en reposo, gestión de consentimientos, anonimización y trazabilidad.

**Restricción de Negocio 2**

**Descripción de la restricción**: El sistema debe garantizar disponibilidad del 99.95%.

**Usuario que expresa esta restricción**: Dirección General / Clientes Corporativos.

**Justificación para esta restricción**: Los clientes requieren continuidad del servicio sin interrupciones.

**Cómo considera que pueda afectar la arquitectura del sistema esta restricción**: Exige redundancia, balanceadores de carga, recuperación ante desastres y monitoreo proactivo.

**Restricción de Tecnología 1**

**Descripción de la restricción**: El backend debe desarrollarse en Python y la base de datos en PostgreSQL.

**Usuario que expresa esta restricción**: Equipo de Desarrollo / CTO.

**Justificación para esta restricción**: Experiencia previa del equipo, licenciamiento libre y ecosistema de librerías maduro.

**Cómo considera que pueda afectar la arquitectura del sistema esta restricción:** Limita la elección de tecnologías pero facilita la mantenibilidad y reduce curva de aprendizaje.

**Restricción de Tecnología 2**

**Descripción de la restricción**: El sistema debe desplegarse en infraestructura cloud con soporte de contenedores (Docker/Kubernetes).

**Usuario que expresa esta restricción:** Área de Infraestructura.

**Justificación para esta restricción**: Garantizar escalabilidad, portabilidad y estandarización del despliegue.

**Cómo considera que pueda afectar la arquitectura del sistema esta restricción**: Implica diseñar microservicios desacoplados, gestión de orquestadores y configuración de CI/CD.





