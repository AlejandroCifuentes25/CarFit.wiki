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
