# *Migración a Microservicios*

## Antes de aplicar la migración: 

**CarFit sigue siendo principalmente un monolito Django, con una primera parte de pagos expuesta mediante Flask y enrutada por Nginx.**

| **Funcionalidad**| **Estado actual** |
|---|---|
| Inicio, registro, inicio/cierre de sesión, administración | **Django** |
| Publicación y gestión de carros y repuestos | **Django** |
| Catálogo y carrito de compras | **Django** |
| Checkout del carrito | **Django** |
| Pagos desde las páginas web, historial y factura web | **Django** |
| API de cuentas y perfiles, administración de carros y publicación de repuestos | **Django** |
| API REST de pagos original (`/api/v1/`) | **Django**, conservada como ruta anterior |
| API REST de pagos (`/api/v2/`): métodos, crear/listar pagos, detalle, confirmar y factura JSON | **Flask**, dirigida por Nginx |
| Health check del servicio de pagos | **Flask** |

**Importante:** pagos está migrado parcialmente en la capa HTTP, pero Flask todavía usa modelos, servicios y base de datos de Django. También identifica al cliente mediante `cliente_id` enviado en la petición, mientras Django usa autenticación por sesión. Por eso, aún no es un servicio Flask independiente ni se migró todo el flujo de pagos (como se esperaba al usar el Strangler Pattern). La configuración de rutas está en `nginx.conf`; la API Flask está en `payments_microservice.py`.

**Resumen:** el sistema está en una etapa híbrida inicial: Django mantiene casi todas las funcionalidades; Flask atiende la API nueva de pagos, pero depende internamente de Django.

## Estado actual, después de las migraciones

**CarFit sigue usando Django como base, pero ahora Flask atiende también las API de cuentas, administración web, publicaciones, catálogo y carrito, todas enrutadas por Nginx.**

| Funcionalidad | Estado actual |
|---|---|
| Página de inicio y páginas HTML de registro e inicio/cierre de sesión | **Django** |
| API de registro, inicio/cierre de sesión y usuario actual | **Flask** en `/api/v2/`; se conserva la API Django |
| Administración web | **Django** en `/admin/` y **Flask** en `/admin/v2/` |
| API administrativa de usuarios, grupos, vendedores, clientes y carros | **Flask** en `/api/v2/` |
| Publicación y gestión web de carros y repuestos | **Flask** en `/publicaciones/v2/`; las rutas Django siguen disponibles |
| Catálogo y carrito: consultar artículos, agregar, quitar y vaciar | **Flask** en `/compras/v2/`; las rutas Django siguen disponibles |
| Checkout del carrito | **Flask**; reutiliza servicios de pago y dirige al detalle del pago en Django |
| Pagos individuales desde páginas web, historial, detalle y factura | **Django** |
| API REST anterior de pagos (`/api/v1/`) | **Django**, conservada |
| API REST de pagos (`/api/v2/pagos`) | **Flask**, dirigida por Nginx |
| Health checks de pagos, publicaciones y compras | **Flask** |

**Importante:** Flask comparte sesiones y base de datos con Django, y reutiliza sus modelos y servicios. Las rutas Django permanecen como alternativa; la migración es gradual, no una separación completa. El stack integrado se accede por Nginx en `http://127.0.0.1:8000`.

## Diagrama de la nueva arquitectura
La arquitectura evolucionó de un monolito en Django hacia un ecosistema híbrido desplegado en una instancia **EC2 de AWS Academy** y orquestado mediante **Docker Compose**. **Nginx** actúa como API Gateway aplicando el **Strangler Fig Pattern** para enrutar las peticiones hacia los microservicios **Flask** (`payments`, `accounts`, `publications`, `shopping`) y el monolito **Django**, apoyándose en **PostgreSQL** para la persistencia y en **Redis + Celery** como Message Broker para el procesamiento asíncrono de notificaciones y reportes.
```mermaid
flowchart TD
    classDef proxy fill:#4A4A4A,color:white,stroke:#333,stroke-width:2px;
    classDef django fill:#092E20,color:white,stroke:#44b78b,stroke-width:2px;
    classDef flask fill:#FFFFFF,color:black,stroke:#000000,stroke-width:2px;
    classDef broker fill:#b91c1c,color:white,stroke:#7f1d1d,stroke-width:2px;
    classDef db fill:#336791,color:white,stroke:#fff,stroke-width:2px;
    classDef external fill:#ddd,color:black,stroke:#333,stroke-dasharray: 5 5;
    Cliente((Usuario / Aliado HTTP))
    subgraph AWS_Academy_EC2_Docker_Compose["AWS Academy EC2 - Docker Compose"]
        Nginx{"Nginx - API Gateway\nPuerto 8000:80"}:::proxy
        Django["Monolito Django :8000\nWeb Legacy, /api/v1/*, Resenas, Papeles, i18n"]:::django
        FlaskPagos["Flask Pagos :5001\n/api/v2/pagos/*"]:::flask
        FlaskCuentas["Flask Cuentas y Sistema :5002\n/api/v2/*, /admin/v2/*, /api/v2/sistema/"]:::flask
        FlaskPub["Flask Publicaciones :5003\n/publicaciones/v2/*"]:::flask
        FlaskComp["Flask Compras y Carrito :5004\n/compras/v2/*"]:::flask
        Broker["Message Broker: Redis + Celery\nNotificaciones y Reportes Asincronos"]:::broker
        DB[("Base de Datos PostgreSQL\n+ Volumen Media")]:::db
    end
    Externos["APIs de Terceros via Adapter\nPasarelas de Pago, RUNT y Equipo Aliado"]:::external
    Cliente ==>|"Peticiones HTTP"| Nginx
    Nginx ==>|"Rutas Legacy: /, /api/v1/*"| Django
    Nginx ==>|"/api/v2/pagos/*"| FlaskPagos
    Nginx ==>|"/api/v2/* y /admin/v2/*"| FlaskCuentas
    Nginx ==>|"/publicaciones/v2/*"| FlaskPub
    Nginx ==>|"/compras/v2/*"| FlaskComp
    Django & FlaskPagos & FlaskPub -.->|"Eventos Asincronos"| Broker
    Django & FlaskPagos & FlaskCuentas & FlaskPub & FlaskComp -->|"Lectura y Escritura"| DB
    Django & FlaskPagos & FlaskPub <-->|"Patron Adapter"| Externos
```

## Diagrama de secuencia de la arquitectura híbrida y asíncrona

El siguiente diagrama de secuencia muestra cómo interactúan el **API Gateway (Nginx)** en **AWS EC2**, los **Microservicios Flask**, el **Patrón Adapter** para servicios externos, la base de datos **PostgreSQL** y el **Message Broker (Redis + Celery)** para ejecutar notificaciones y reportes en segundo plano sin bloquear la respuesta al usuario:

```mermaid
sequenceDiagram
    actor V as Vendedor
    participant N as Nginx
    participant F as Flask Publicaciones
    participant DB as PostgreSQL
    participant R as Redis
    participant C as Celery Worker

    V->>N: POST /publicaciones/v2/nuevo/repuesto/
    N->>F: Reenvía la solicitud
    F->>F: Valida el formulario

    alt Formulario inválido
        F-->>N: Devuelve el formulario con errores
        N-->>V: Muestra los campos que debe corregir
    else Publicación exitosa
        F->>DB: Guarda el repuesto y el evento en la misma transacción
        DB-->>F: Confirma la transacción
        F->>R: Encola la tarea con el ID del evento

        par Respuesta al vendedor
            F-->>N: HTTP 302 a la página de confirmación
            N-->>V: Redirige al navegador
        and Notificación en segundo plano
            R-->>C: Entrega la tarea
            C->>DB: Consulta el evento y el repuesto
            C->>C: Registra el aviso en modo MOCK
            C->>DB: Marca el evento como procesado
        end
    end
```

