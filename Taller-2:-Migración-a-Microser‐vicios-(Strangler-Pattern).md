## Diagrama de clases
Teniendo en cuenta este diagrama de clases inicial: 

<img width="838" height="679" alt="Screenshot 2026-09-30 at 6 32 32 AM" src="https://github.com/user-attachments/assets/1c641494-5a81-49c2-abc2-be59da628bc8" />

## Matriz de decisión

Se extrajeron los principales módulos del dominio y se hizo la siguiente matriz de priorización para saber qué servicio migrar a Flask:

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/99bc5709-9f79-46a7-a2d1-bfef8f0ad3b6"
    alt="Screenshot 2026-09-30"
    width="1000"
  />
</p>

**Decisión:** Migrar el módulo de pagos

**Justificación:** Este módulo es altamente propenso a cambios, en la medida en que depende de un tercero responsable de ellos y de los posibles cambios de dominio que se propongan para él. Adicionalmente, si se considera la ganancia de pasar este servicio a Flask, se evidencia que es más beneficioso por la carga de CPU que tiene y la disponibilidad que necesita.

Es importante mencionar que, a pesar de que hubo otro módulo con las mismas características (propenso a migración) por el avance actual del proyecto y las prioridades del mismo se decidió migrar el modulo de pagos.

## Impacto esperado en el sistema

Esto transformara CarFit en un sistema mas robusto pero también mas complejo. Se obtendrá resiliencia y un manejo de excepcionalidades, por ejemplo, si algún modulo colapsa, el microservicio de Flask seguirá funcionando y procesando transacciones, así permitiendo proteger las credenciales financieras en un entorno cerrado. Por otro lado, se asumirán nuevos retos técnicos, debido a que la comunicación interna añadirá una latencia de red, el rastreo de errores exigirá revisar logs en dos aplicaciones distintas.

## Justificación separación técnica 

Con flask no tenemos la necesidad de migrar el frontend y crear una base de datos individual a la que ya se tiene en django. Esto nos conviene para tener una migración no tan compleja ayudándonos de tecnologías como Nginx y solo dejando la lógica que se tiene de un módulo con flask, ayudando a una mejora de eficiencia en el proyecto.
