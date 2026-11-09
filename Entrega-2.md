## ¿*Migración a Microservicios**

Antes de aplicar la migración: 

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