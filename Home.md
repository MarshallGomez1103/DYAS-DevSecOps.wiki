# Taller de DevSecOps y despliegue continuo

- **Estudiante:** Elioth Gomez · [eliothgomo@unisabana.edu.co](mailto:eliothgomo@unisabana.edu.co)
- **Asignatura:** Diseño y Arquitectura de Software
- **Repositorio:** [DYAS-DevSecOps](https://github.com/MarshallGomez1103/DYAS-DevSecOps)

El taller aplica integración de seguridad y verificación arquitectónica al servicio de reservas de salas de estudio, una API con Java 21, Spring Boot, PostgreSQL y arquitectura hexagonal. El pipeline construye y prueba la aplicación, ejecuta controles de seguridad y publica una imagen de contenedor versionada.

La solución parte del material académico diseñado por el profesor César Augusto Vega Fernández y distribuido bajo la licencia [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es). Sobre esa base se configuró el fork, se protegió `main`, se habilitaron los controles y se realizaron los ejercicios de fallos intencionales y las pruebas locales documentadas en esta wiki.

## Contenido

1. [Pipeline y protección de la rama](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Pipeline)
2. [Arquitectura y objetivo de servicio](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Arquitectura-y-SLO)
3. [Controles de seguridad](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Controles-de-seguridad)
4. [Despliegue y reversión](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Despliegue-y-reversion)
5. [Reflexión técnica](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Reflexion-tecnica)

## Estado de las verificaciones

| Componente | Resultado observado |
|---|---|
| Pruebas y cobertura | `mvn verify` terminó correctamente; la ejecución de CI reportó 100 % de líneas del dominio. |
| Arquitectura | ArchUnit detectó una infracción introducida en una rama de prueba; tras restaurar el código, la ejecución pasó. |
| Seguridad | SCA, imagen, secretos y SAST detectaron los problemas introducidos en los ejercicios. Los cuatro pull requests de demostración se cerraron sin fusionar. |
| Imagen | CD publicó en GHCR una imagen con versión y SHA, firmada y con un SBOM adjunto. |
| Prueba de servicio y reversión | Se ejecutaron localmente la prueba de humo y k6; también se comprobó una reversión entre imágenes firmadas desde GitHub Actions, con humo en verde. |
| Despliegue automático | El tag de prueba `v0.0.1` activó el despliegue desde la rama de ajustes: la firma, el humo y el SLO pasaron en [GitHub Actions](https://github.com/MarshallGomez1103/DYAS-DevSecOps/actions/runs/41238550171/attempts/2). El ajuste no se integró a `main`. |

El [PR de ajustes de despliegue](https://github.com/MarshallGomez1103/DYAS-DevSecOps/pull/10) se cerró sin integrar: Copilot no emitió la aprobación exigida por la protección de `main` y señaló verificaciones adicionales pendientes. Tras las pruebas se retiró el runner y se detuvieron y eliminaron los contenedores del taller; se conservaron los volúmenes de datos.

La documentación distingue las pruebas locales de las ejecuciones de GitHub Actions y conserva los enlaces a las corridas originales. Los resultados de una ejecución describen esa corrida y no garantizan la ausencia de todos los defectos.
