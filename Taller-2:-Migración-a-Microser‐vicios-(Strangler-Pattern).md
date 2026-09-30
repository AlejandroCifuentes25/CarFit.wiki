Teniendo en cuenta este diagrama de clases inicial: 

<img width="838" height="679" alt="Screenshot 2026-09-30 at 6 32 32 AM" src="https://github.com/user-attachments/assets/1c641494-5a81-49c2-abc2-be59da628bc8" />

Se extrajeron los principales módulos del dominio y se hizo la siguiente matriz de priorización para saber qué servicio migrar a Flask:

<img width="1409" height="685" alt="Screenshot 2026-09-30 at 7 09 59 AM" src="https://github.com/user-attachments/assets/ac6d16e0-08fc-4dcb-8e3c-20f2ecca74c3" />
AM" src="https://github.com/user-attachments/assets/99bc5709-9f79-46a7-a2d1-bfef8f0ad3b6" />

Decisión: Migrar el módulo de pagos

Justificación: Este módulo es altamente propenso a cambios, en la medida en que depende de un tercero responsable de ellos y de los posibles cambios de dominio que se propongan para él. Adicionalmente, si se considera la ganancia de pasar este servicio a Flask, se evidencia que es más beneficioso por la carga de CPU que tiene y la disponibilidad que necesita.

Es importante mencionar que, a pesar de que hubo otro módulo con las mismas características (propenso a migración) por el avance actual del proyecto y las prioridades del mismo se decidió migrar el modulo de pagos

