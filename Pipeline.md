# Pipeline y protección de la rama

[Inicio](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Home) · [Arquitectura y SLO](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Arquitectura-y-SLO) · [Seguridad](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Controles-de-seguridad) · [Despliegue](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Despliegue-y-reversion)

## Flujo de integración y publicación

El servicio parte de una arquitectura hexagonal: el dominio conserva las reglas de negocio, los casos de uso utilizan puertos y los adaptadores conectan la API y PostgreSQL. El archivo [`ci.yml`](https://github.com/MarshallGomez1103/DYAS-DevSecOps/blob/main/.github/workflows/ci.yml) verifica la construcción y los controles antes de aceptar un cambio. El archivo [`cd.yml`](https://github.com/MarshallGomez1103/DYAS-DevSecOps/blob/main/.github/workflows/cd.yml) reutiliza esa CI para publicar la imagen y, cuando está habilitado, desplegarla y verificarla.

```mermaid
flowchart LR
    PR["Rama o pull request"] --> CI["CI: pruebas, arquitectura y seguridad"]
    Main["Cambio en main o tag"] --> CI
    CI -->|"CI aprobada en main o tag"| GHCR["Imagen en GHCR: versión y SHA"]
    GHCR -->|"Si DESPLIEGUE está activo"| DEP["Firma, despliegue, humo y SLO"]
    DEP -->|"Si falla"| REV["Reversión automática"]
```

En la ejecución documentada, CI y la publicación terminaron correctamente. El despliegue y la reversión manual aparecieron omitidos: el resultado general verde no demuestra que esos jobs se hayan ejecutado.

![CI y publicación de imagen exitosas; despliegue omitido](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-DevSecOps/imagenes/pipeline-cd.png)

*Ejecución de CD sobre el cambio fusionado en `main`: [ver ejecución](https://github.com/MarshallGomez1103/DYAS-DevSecOps/actions/runs/41170120595).*

## Jobs y condiciones de fallo

| Job o etapa | Qué comprueba | Condición que detiene la etapa |
|---|---|---|
| **Build, pruebas, cobertura y arquitectura** | Compilación, ArchUnit, pruebas unitarias y de integración con PostgreSQL/Testcontainers; JaCoCo sobre el dominio. | Falla la compilación, una regla o una prueba, o la cobertura de líneas del dominio es inferior al 80 %. |
| **SAST (CodeQL)** | Analiza el código y aplica `scripts/umbral-sast.sh`. | Hay un hallazgo con severidad de seguridad igual o superior a 7,0 que no esté tratado. |
| **SCA (Trivy)** | Examina las dependencias del proyecto. | Hay una vulnerabilidad HIGH o CRITICAL con corrección disponible, según las excepciones registradas. |
| **Secretos (Gitleaks)** | Analiza los commits disponibles en el historial descargado. | Se detecta un secreto; el umbral es cero hallazgos. |
| **Imagen Docker (Trivy)** | Construye y analiza la imagen, y genera su inventario de componentes. | Se detecta una vulnerabilidad CRITICAL con corrección disponible, según las excepciones registradas. |
| **Publicación** | Construye, escanea y publica la imagen en GHCR con etiqueta de versión y SHA; firma el digest y adjunta el SBOM. | Falla una de las operaciones requeridas. |
| **Desplegar y verificar** | Verifica la firma y ejecuta Compose, la prueba de humo y k6 en el runner configurado. | Falla la verificación, el despliegue o alguno de los umbrales de la prueba de servicio. |

La prueba k6 exige `p(95)<500 ms`, `http_req_failed<1 %` y `checks>99 %`. El flujo de despliegue prevé una reversión cuando falla el despliegue o su verificación. Los detalles y decisiones están en [`docs/devops.md`](https://github.com/MarshallGomez1103/DYAS-DevSecOps/blob/main/docs/devops.md).

## Protección de `main`

El ruleset `proteger-main` se configuró para exigir un pull request, una aprobación y los cinco checks de CI; también bloquea los *force pushes*. El [PR de ajustes locales](https://github.com/MarshallGomez1103/DYAS-DevSecOps/pull/1) fue aprobado por Copilot y fusionado después de superar las comprobaciones. La revisión de Copilot fue una aprobación automatizada; no se presenta como revisión humana.

![Aprobación y comprobaciones del pull request](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-DevSecOps/imagenes/pr-aprobado.png)

La ejecución manual inicial de CI terminó con los cinco jobs en verde y publicó sus reportes: [CI inicial](https://github.com/MarshallGomez1103/DYAS-DevSecOps/actions/runs/41166198746).
