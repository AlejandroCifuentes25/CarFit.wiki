## **Módulo:** venta de vehículo o repuesto

**Problema:** Facilita y centraliza la compra y venta de repuestos y carros en solo lugar de manera fácil y que se acomode las necesidades.

**Solución arquitectónica:**

**Service Layer:** Se creo PublicacionArticuloService para orquestar el flujo

**Factory:** El servicio necesita un validador documental y un notificador, pero no debe saber cuáles. Las Factories son el único punto del sistema que conoce las clases concretas, y eligen según variables de entorno.

**Builder:** CarroBuilder construye el objeto paso a paso con Fluent Interface (cada método devuelve self) y garantiza que build() solo devuelve instancias válidas.

# Decisiones de diseño

| Decisión | Justificación |
| :--- | :--- |
| `build()` no llama a `.save()` | El dominio no debe conocer la persistencia. Devuelve un objeto en memoria y el Service decide cuándo y dentro de qué transacción guardarlo. Además permite probar las reglas sin base de datos (`SimpleTestCase`). |
| Se acumulan todos los errores | Un `raise` en la primera falla obliga al vendedor a corregir de a un campo por intento. `ArticuloInvalidoError` lleva la lista completa. |
| Normaliza entradas (`.upper()`, `.strip()`) | `"abc123"` y `"ABC123"` son la misma placa. Normalizar en el Builder evita duplicados en la base de datos. |
| Las reglas viven aquí y no en el Form | Un `ModelForm` solo protege el flujo web. Estas reglas también aplican si el artículo se crea desde un comando o una API. El formulario valida formato; el Builder valida negocio. |