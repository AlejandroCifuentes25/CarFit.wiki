## **Módulo:** venta de vehículo o repuesto

**Problema:** Facilita y centraliza la compra y venta de repuestos y carros en solo lugar de manera fácil y que se acomode las necesidades.

**Solución arquitectónica:**

**Service Layer:** Se creo PublicacionArticuloService para orquestar el flujo

**Factory:** El servicio necesita un validador documental y un notificador, pero no debe saber cuáles. Las Factories son el único punto del sistema que conoce las clases concretas, y eligen según variables de entorno.

**Builder:** CarroBuilder construye el objeto paso a paso con Fluent Interface (cada método devuelve self) y garantiza que build() solo devuelve instancias válidas.