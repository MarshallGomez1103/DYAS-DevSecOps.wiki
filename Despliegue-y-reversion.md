# Despliegue y reversión

[Inicio](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Home) · [Pipeline](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Pipeline) · [Arquitectura y SLO](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Arquitectura-y-SLO) · [Seguridad](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Controles-de-seguridad)

## Imagen publicada

Después del [PR #1](https://github.com/MarshallGomez1103/DYAS-DevSecOps/pull/1), CD ejecutó los controles y publicó la imagen `ghcr.io/marshallgomez1103/dyas-devsecops` con las etiquetas `1.0.0` y `sha-6c3c060`. El resumen de la ejecución informó el digest publicado, la firma y el SBOM adjunto.

![Resumen de cobertura, publicación, firma y SBOM](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-DevSecOps/imagenes/imagen-ghcr.png)

[Ver ejecución de CD](https://github.com/MarshallGomez1103/DYAS-DevSecOps/actions/runs/41170120595). La etiqueta `1.0.0` de la **imagen** no demuestra la creación ni el despliegue de un tag Git `vX.Y.Z`.

## Verificación local de dos versiones

Se construyeron las imágenes locales `reservas:v1` y `reservas:v2`, con las versiones `1.0.0-v1` y `1.0.0-v2`. La prueba de humo verificó el estado del servicio, la versión, la respuesta `401` sin credenciales y el flujo de crear, consultar y cancelar una reserva.

![Prueba de humo local de la versión v2](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-DevSecOps/imagenes/humo-v2.png)

También se ejecutó una prueba negativa solicitando una versión incorrecta: el script falló al comparar la versión esperada con la respuesta de la aplicación. Esa prueba demuestra la comprobación de versión del script, no un fallo real de la versión desplegada.

## Reversión local

Después de desplegar `v2`, se ejecutó `scripts/rollback.sh` y se volvió a `reservas:v1`. La aplicación y PostgreSQL quedaron saludables; la prueba de humo mostró la versión `1.0.0-v1` y completó el flujo de reserva.

![Reversión local a v1 y prueba de humo superada](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-DevSecOps/imagenes/reversion-local.png)

La imagen es un recorte de la salida de terminal que conserva el resultado y omite la ruta local del directorio de estado. Esta evidencia corresponde a una reversión **local**, no a la reversión manual o automática desde GitHub Actions.

## Límite del despliegue automático

En la ejecución de CD documentada, **Desplegar y verificar** y **Reversión manual** aparecieron omitidos. Posteriormente se configuró el environment `produccion` y se registró un runner temporal para un solo trabajo; permanece apagado. En consecuencia, aún no hay evidencia de despliegue automático, prueba de humo o SLO ejecutados en ese job, ni de un tag Git de versión desplegado.

Se preparó una configuración para separar los contenedores y el volumen del despliegue de los usados en el entorno local, y limitar los puertos a la máquina. En una prueba local de esta configuración se desplegaron `reservas:v1` y `reservas:v2`, pasaron las pruebas de humo y se revirtió a `v1`. En 30 segundos, k6 registró 816 comprobaciones exitosas y p95 de 8,07 ms. El cambio está pendiente de integración en el [PR #10](https://github.com/MarshallGomez1103/DYAS-DevSecOps/pull/10); esta prueba no equivale a una ejecución desde GitHub.

El workflow prevé comprobar la firma antes de desplegar y revertir si falla la verificación. Esos pasos están definidos en el repositorio, pero su ejecución en el runner es independiente de la publicación exitosa en GHCR y no quedó demostrada en esta corrida.
