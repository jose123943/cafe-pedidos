# Entrega Moodle · Café La Montaña

## Estado del sprint

R4, R5, R6 y las pruebas de QA quedaron en `main`. El CD final pasó 34 pruebas y Render verificó el commit `53b0d92`, que coincide con la etiqueta `v1.1.0`. [Pruebas del CD final](https://github.com/jose123943/cafe-pedidos/actions/runs/46172646206/job/141064276804) · [Commit publicado](https://cafe-pedidos-ltpz.onrender.com/info)

Los Issues #2, #3, #4 y #6 quedaron cerrados con sus PR revisados e integrados. [R4 · PR #11](https://github.com/jose123943/cafe-pedidos/pull/11) · [R5 · PR #10](https://github.com/jose123943/cafe-pedidos/pull/10) · [R6 · PR #5](https://github.com/jose123943/cafe-pedidos/pull/5) · [QA · PR #7](https://github.com/jose123943/cafe-pedidos/pull/7)

## Integrantes

| Nombre | Rol | Historia o responsabilidad |
| --- | --- | --- |
| Jose David Perea | Integrador / DevOps | R6, GitHub, CI/CD y Render |
| Luis Alejandro Ariza | Desarrollador 1 | R4 |
| Endy Josue Parody | Desarrollador 2 | R5 |
| Alex Cardona Ocampo | QA/PO | Issues, pruebas de integración y demo |

## Enlaces

- **Repositorio público de GitHub** · [jose123943/cafe-pedidos](https://github.com/jose123943/cafe-pedidos)
- **Swagger de la API** · [Abrir `/docs` en Render](https://cafe-pedidos-ltpz.onrender.com/docs)
- **Etiqueta de la versión entregada** · [v1.1.0](https://github.com/jose123943/cafe-pedidos/tree/v1.1.0)

## Capturas de GitHub Actions

### Último despliegue CD exitoso

El CD final desplegó R4, R5, R6 y QA en Render. La prueba de humo comprobó `53b0d92` y el estado `UP`. [Resumen de CD](https://github.com/jose123943/cafe-pedidos/actions/runs/46172646206) · [Prueba de humo](https://github.com/jose123943/cafe-pedidos/actions/runs/46172646206/job/141064370263)

![Captura de GitHub Actions con el CD del sprint completo en verde](docs/evidencias/cd-final-verde.png)

En la API publicada se comprobó el precio del día en Bogotá, el cupón `CAFE10` y el límite por producto. El café de la casa costó 32.000 COP el día de la verificación y la prueba con fecha fija del martes confirmó 16.000 COP. El cupón dejó un pedido de 50.000 COP en 35.000 COP y otro de 9.500 COP en cero. Un pedido de diez tintos y un pandebono totalizó 33.500 COP. Once tintos y el cupón inválido devolvieron HTTP 400. [Swagger](https://cafe-pedidos-ltpz.onrender.com/docs)

### PR bloqueado por pruebas fallidas

En el PR de R6, el check obligatorio `Pruebas` quedó en rojo con 2 fallos y 15 pruebas correctas en el commit `de4268d`. Los dos casos comprobaron el rechazo de once unidades de un producto. [PR de R6](https://github.com/jose123943/cafe-pedidos/pull/5) · [Pruebas en rojo](https://github.com/jose123943/cafe-pedidos/actions/runs/46043974732/job/140658477247)

![Captura del PR #5 con el check Pruebas en rojo](docs/evidencias/pr-5-r6-en-rojo.png)

La captura muestra la pestaña Checks del PR #5 en `de4268d`. GitHub registró el estado `blocked` para ese commit. La captura complementaria de la ejecución de Actions está en `reportes/evidencias/ci-r6-rojo.png` en la copia local.

## Retrospectiva

1. **¿En qué momento una prueba evitó que avanzara un error?** GitHub bloqueó el PR de R6 cuando dos pruebas mostraron que todavía se aceptaban 11 tintos, tanto en una línea como repartidos en dos. El mismo PR pasó las 17 pruebas después de incorporar la validación. [PR de R6](https://github.com/jose123943/cafe-pedidos/pull/5)
2. **¿Dónde apareció el conflicto y cómo se resolvió?** Al actualizar R6 con `main` después de integrar R4 y R5, Git marcó `app/calculadora.py`. Se conservaron la fecha única de Bogotá, el cupón y el límite acumulado por producto. Pasaron 26 pruebas tras resolver el conflicto. [Commit de resolución](https://github.com/jose123943/cafe-pedidos/commit/2220db894622db47312d20ec8cfd22d1f7e304e6) · [CI de R6](https://github.com/jose123943/cafe-pedidos/actions/runs/46169876946/job/141055661577)
3. **¿Cuánto tardó un cambio desde el merge hasta producción?** Pasaron 54 segundos desde que se integró R5 hasta que la prueba de humo confirmó el commit `c5a3327` en Render. [PR de R5](https://github.com/jose123943/cafe-pedidos/pull/10) · [CD de R5](https://github.com/jose123943/cafe-pedidos/actions/runs/46169557746)
4. **¿Qué comentó un revisor que mejoró el código de otra persona?** En el PR de QA abierto por Alex, José registró una revisión técnica con Codex para verificar que el límite de R6 se aplica por producto. Se amplió la prueba para comprobar que un pedido de diez tintos y un pandebono devuelve HTTP 200 y un total de 33.500 COP. [Revisión de QA](https://github.com/jose123943/cafe-pedidos/pull/7#pullrequestreview-6099133455) · [Commit del ajuste](https://github.com/jose123943/cafe-pedidos/commit/cd47e2fea622bed5dfd50b5d3b162c01aa509c45)
5. **Si repitieran el sprint, ¿qué cambiarían en el orden de integración?** La propuesta para acordar con el equipo es integrar primero R4 y R5, y actualizar R6 después de ambos merges para revisar juntas sus diferencias. R4 y R5 se combinaron sin conflicto en el ensayo de ramas. Las dos combinaciones que incluían R6 marcaron `app/calculadora.py`. [Comparación en la auditoría](AUDITORIA_FINAL.md#ensayo-con-las-ramas-publicadas)
