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

## Reversión manual desde GitHub Actions

Con el workflow de la rama de ajustes y un runner temporal se verificó la firma de la imagen `sha-cb03f94`, se desplegó y pasó la prueba de humo en [esta ejecución](https://github.com/MarshallGomez1103/DYAS-DevSecOps/actions/runs/41237237322). Después, una [segunda ejecución](https://github.com/MarshallGomez1103/DYAS-DevSecOps/actions/runs/41237389940) verificó la firma y volvió a la imagen anterior `sha-6c3c060`; la prueba de humo pasó y `/actuator/info` confirmó la versión `1.0.0+sha.6c3c060`.

Cada runner se registró para un solo trabajo y se retiró al terminar. Estas ejecuciones se hicieron desde la rama del [PR #10](https://github.com/MarshallGomez1103/DYAS-DevSecOps/pull/10); no son una prueba del despliegue automático en `main`.

## Despliegue automático con tag de prueba

En la ejecución de CD inicial, **Desplegar y verificar** y **Reversión manual** aparecieron omitidos. Más adelante se creó el tag Git `v0.0.1` sobre la rama del PR #10. El primer intento de despliegue quedó en espera de un runner y GitHub lo canceló tras 24 horas. En el [segundo intento](https://github.com/MarshallGomez1103/DYAS-DevSecOps/actions/runs/41238550171/attempts/2), el runner temporal verificó la firma de la imagen, la desplegó y completó la prueba de humo y el SLO. La versión observada fue `0.0.1+sha.04d31f6`.

La prueba k6 registró 815 comprobaciones exitosas de 815, 0 % de peticiones fallidas y una latencia p95 de 13,03 ms. La ejecución publicó el artefacto `reporte-slo`. El runner se retiró al finalizar y la activación temporal del despliegue se deshabilitó.

La configuración separa los contenedores y el volumen del despliegue de los usados en el entorno local, y limita los puertos a la máquina. En una prueba local anterior se desplegaron `reservas:v1` y `reservas:v2`, pasaron las pruebas de humo y se revirtió a `v1`. En 30 segundos, k6 registró 816 comprobaciones exitosas y p95 de 8,07 ms. El [PR #10](https://github.com/MarshallGomez1103/DYAS-DevSecOps/pull/10) se cerró sin integrar; la ejecución del tag demuestra el flujo de esa rama, no un despliegue automático en `main`.

El workflow prevé la reversión automática si falla una verificación; en esta ejecución no se activó porque las comprobaciones pasaron. La reversión manual comprobada se describe en la sección anterior.

## Estado al cierre

El [PR #10](https://github.com/MarshallGomez1103/DYAS-DevSecOps/pull/10) se cerró sin integrar porque la revisión de Copilot no proporcionó la aprobación requerida: señaló que faltaba validar interrupciones, persistencia del espacio de trabajo y compatibilidad de volúmenes. Por tanto, la ejecución exitosa del tag demuestra el flujo probado en ese commit, pero no acredita esas situaciones ni la integración del cambio en `main`.

Al terminar se retiraron los runners temporales, se desactivó la variable de despliegue y se eliminaron los contenedores locales del taller. Los volúmenes de PostgreSQL se conservaron. La aplicación no permanece desplegada localmente.
