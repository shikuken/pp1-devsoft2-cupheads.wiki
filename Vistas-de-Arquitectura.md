flowchart LR
    %% Actores externos
    U[Cliente (Web/Móvil)]
    OP[Operador Central 24/7]
    SUP[Supervisor/Auditor]
    DEV[Sensores/Dispositivos IoT]
    AUTH[Autoridades/Serv. de emergencia]
    SMS[Proveedor de SMS/Voice/Push]
    MAPS[Servicio de Mapas]
    PAY[Pasarela SMS/Telefonía]
    EXTAN[Servicios Analíticos Externos]

    %% Sistema
    SYS[(Plataforma de Monitoreo ABC)]

    %% Relaciones
    U -- App/Web --> SYS
    OP -- Consola Operador --> SYS
    SUP -- Auditoría/Reportes --> SYS
    DEV -- Telemetría/Eventos --> SYS
    SYS -- Notificaciones --> SMS
    SYS -- Alertas / Contacto --> AUTH
    SYS -- Tiles/Geocoding --> MAPS
    SYS -- Integración (opcional) --> EXTAN
    SMS -- Facturación/Carrier --> PAY
