# Controles de seguridad

[Inicio](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Home) · [Pipeline](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Pipeline) · [Arquitectura y SLO](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Arquitectura-y-SLO) · [Despliegue](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Despliegue-y-reversion)

El pipeline integra cuatro controles que examinan superficies diferentes: código propio, dependencias, historial de secretos y contenido de la imagen. Para comprobar que los umbrales detienen cambios problemáticos, se prepararon ejercicios en ramas separadas. Los pull requests de esta página se cerraron sin fusionar y sus fallos fueron intencionales.

## 1. Dependencias: SCA con Trivy

En el [PR #5](https://github.com/MarshallGomez1103/DYAS-DevSecOps/pull/5) se agregó deliberadamente `org.apache.commons:commons-text:1.9`. El análisis SCA detectó **CVE-2022-42889**, clasificada como CRITICAL y con corrección disponible en `1.10.0`; por ello falló el quality gate de dependencias.

![El control de dependencias falla en la prueba intencional](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-DevSecOps/imagenes/sca.png)

[Ver job SCA](https://github.com/MarshallGomez1103/DYAS-DevSecOps/actions/runs/41171903531/job/124452702337).

## 2. Imagen: Trivy sobre el contenedor

El mismo PR construyó la imagen con la biblioteca dentro de `app.jar`. El escaneo de imagen volvió a encontrar CVE-2022-42889 y falló por el umbral de vulnerabilidades críticas con corrección disponible. Esto comprueba el contenido empaquetado, además del análisis de dependencias del proyecto.

![El escaneo de la imagen detecta una vulnerabilidad crítica](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-DevSecOps/imagenes/imagen-vulnerable.png)

[Ver job de imagen](https://github.com/MarshallGomez1103/DYAS-DevSecOps/actions/runs/41171903531/job/124452682330).

## 3. Secretos: Gitleaks e historial

En el [PR #8](https://github.com/MarshallGomez1103/DYAS-DevSecOps/pull/8) se agregó una llave aleatoria **ficticia** para probar la detección. Gitleaks identificó el patrón `generic-api-key` y el job de secretos falló; el reporte oculta el valor.

![Gitleaks detecta la llave ficticia](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-DevSecOps/imagenes/secretos-inicial.png)

Después se eliminó la línea en otro commit. El control volvió a fallar porque el commit anterior seguía en el historial analizado. Si se tratara de una credencial real, eliminarla del archivo no la invalidaría: habría que revocarla o rotarla.

![Gitleaks sigue detectando el valor en el historial](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-DevSecOps/imagenes/secretos-historial.png)

- [Job con el primer commit](https://github.com/MarshallGomez1103/DYAS-DevSecOps/actions/runs/41171916355/job/124451490515).
- [Job después de retirar la línea](https://github.com/MarshallGomez1103/DYAS-DevSecOps/actions/runs/41172037333/job/124451860163).

Durante la demostración, el checkout de otras ejecuciones descargó también la rama que contenía la llave ficticia y Gitleaks la encontró allí. Tras cerrar el PR y retirar esa rama remota, se repitieron los jobs de secretos de los demás ejercicios y pasaron. Los commits de la demostración permanecen asociados al PR cerrado.

## 4. Código: SAST con CodeQL

En el [PR #7](https://github.com/MarshallGomez1103/DYAS-DevSecOps/pull/7) se retiró de forma temporal la excepción de H-01 en `.github/codeql/excepciones-sast.txt`. CodeQL reportó `java/spring-disabled-csrf-protection` y el quality gate falló por un hallazgo con puntuación de seguridad 8,8 sin excepción activa.

![El quality gate de SAST falla cuando se retira la excepción](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-DevSecOps/imagenes/sast.png)

[Ver job SAST](https://github.com/MarshallGomez1103/DYAS-DevSecOps/actions/runs/41171912017/job/124452691434).

En `main`, H-01 figura como **riesgo aceptado** en [`docs/seguridad.md`](https://github.com/MarshallGomez1103/DYAS-DevSecOps/blob/main/docs/seguridad.md): la API no crea sesiones y acepta JSON, pero la documentación reconoce el riesgo residual de credenciales HTTP Basic reenviadas por un navegador. La alerta permanecía abierta en Code scanning al revisar el repositorio. Que el pipeline acepte la excepción no significa que el riesgo esté corregido.

## Dependabot y alcance de las comprobaciones

Se habilitaron el gráfico de dependencias, las alertas de Dependabot, las actualizaciones de seguridad y las actualizaciones de versión. En la revisión realizada no había alertas de Dependabot abiertas; esto no demuestra ausencia de todas las vulnerabilidades.

![Alertas y actualizaciones de Dependabot activadas](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-DevSecOps/imagenes/dependabot.png)

Las ejecuciones de seguridad en GitHub publican sus reportes como artefactos. En la máquina local, los scripts originales de SCA, escaneo de imagen y secretos encontraron problemas de acceso en los montajes con SELinux; se usaron análisis aislados para el diagnóstico. Esas ejecuciones aisladas no se presentan como ejecución satisfactoria de los scripts originales en el repositorio local.
