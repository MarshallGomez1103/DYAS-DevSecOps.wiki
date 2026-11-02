# Arquitectura y objetivo de servicio

[Inicio](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Home) · [Pipeline](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Pipeline) · [Seguridad](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Controles-de-seguridad) · [Despliegue](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Despliegue-y-reversion)

## Reglas verificadas con ArchUnit

[`ArquitecturaTest`](https://github.com/MarshallGomez1103/DYAS-DevSecOps/blob/main/src/test/java/edu/unisabana/dyas/reservas/ArquitecturaTest.java) expresa cuatro reglas de la arquitectura hexagonal:

1. El dominio no depende de aplicación, adaptadores ni configuración.
2. El dominio no depende de frameworks como Spring, JPA o Jackson.
3. La aplicación depende del dominio, sus propios puertos y Java estándar.
4. Los adaptadores se mantienen aislados entre sí; configuración actúa como raíz de composición.

### Fallo y recuperación

En el [PR #6](https://github.com/MarshallGomez1103/DYAS-DevSecOps/pull/6) se sustituyó temporalmente una validación del dominio por `StringUtils` de Spring. El paso de arquitectura falló porque el dominio pasó a depender de un framework. La captura corresponde a una prueba negativa deliberada; el PR se cerró sin fusionar.

![ArchUnit detecta la dependencia de Spring en el dominio](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-DevSecOps/imagenes/arquitectura-fallo.png)

Al restaurar la validación anterior en un segundo commit de la rama de demostración, el job de construcción, pruebas y arquitectura pasó; después la ejecución completa terminó correctamente. [Ver ejecución de recuperación](https://github.com/MarshallGomez1103/DYAS-DevSecOps/actions/runs/41172447980).

![El job de arquitectura vuelve a pasar tras la corrección](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-DevSecOps/imagenes/arquitectura-recuperada.png)

La imagen registra el momento en que el job de arquitectura ya había pasado y otros dos seguían en ejecución; la ejecución enlazada muestra su resultado final.

## Pruebas y cobertura

La ejecución local de `mvn -B verify` con Java 21 registró 60 pruebas Surefire y 4 de integración Failsafe, sin fallos, errores ni omisiones en los reportes revisados. La ejecución de CD sobre `main` mostró **100 % de cobertura de líneas del dominio**, frente al mínimo configurado del 80 %. La cobertura indica líneas ejecutadas; no demuestra por sí sola que todas las reglas estén correctas.

## SLO con k6

El escenario de [`perf/slo.js`](https://github.com/MarshallGomez1103/DYAS-DevSecOps/blob/main/perf/slo.js) configura 20 iteraciones por segundo durante 30 segundos. Consulta reservas y, en una parte de las iteraciones, crea y cancela una reserva. El código considera `409` una respuesta esperada cuando la sala ya está ocupada.

| Indicador | Umbral | Resultado local del 28 de octubre de 2026 |
|---|---:|---:|
| Duración HTTP p95 | < 500 ms | 7,03 ms |
| Peticiones HTTP fallidas | < 1 % | 0 de 833 (0 %) |
| Comprobaciones satisfactorias | > 99 % | 833 de 833 (100 %) |
| Iteraciones completadas | Tasa configurada: 20/s por 30 s | 601; ninguna interrumpida |

![Resultado local de la prueba k6](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-DevSecOps/imagenes/slo-local.png)

Este resultado corresponde a una prueba local corta, con la aplicación y PostgreSQL en contenedores. No es una medición del job de despliegue de GitHub Actions: ese job se omitió y no hay un `reporte-slo` de despliegue remoto para esta ejecución. En la primera prueba local, k6 no podía leer el script bajo SELinux; el montaje `:ro,z` permitió la lectura. El cambio se integró mediante el [PR #1](https://github.com/MarshallGomez1103/DYAS-DevSecOps/pull/1).

En una ejecución posterior de GitHub Actions, el [segundo intento de CD con el tag `v0.0.1`](https://github.com/MarshallGomez1103/DYAS-DevSecOps/actions/runs/41238550171/attempts/2) ejecutó k6 contra el entorno desplegado: p95 de **13,03 ms**, 0 % de peticiones fallidas y 815 de 815 comprobaciones satisfactorias. La ejecución publicó el artefacto `reporte-slo`. Esta prueba corresponde a la rama de ajustes, que se cerró sin integrar en `main`.
