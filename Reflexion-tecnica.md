# Reflexión técnica

[Inicio](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Home) · [Pipeline](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Pipeline) · [Arquitectura y SLO](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Arquitectura-y-SLO) · [Seguridad](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Controles-de-seguridad) · [Despliegue](https://github.com/MarshallGomez1103/DYAS-DevSecOps/wiki/Despliegue-y-reversion)

## Aprendizajes del taller

En este taller aprendí a utilizar GitHub Actions para automatizar la construcción de la aplicación, las pruebas, la medición de cobertura y la verificación de arquitectura. Comprendí que los trabajos se ejecutan en runners y que los controles de CI permiten revisar los cambios antes de integrarlos. El dominio alcanzó un 100 % de cobertura de líneas en la ejecución observada, aunque la cobertura por sí sola no garantiza que todos los casos estén bien comprobados.

También entendí que CodeQL, Trivy y Gitleaks revisan riesgos diferentes y que una regla de arquitectura puede comprobarse automáticamente. En el ejercicio con ArchUnit, el control falló cuando el dominio pasó a depender de Spring y volvió a pasar después de restaurar la implementación. Al proteger `main`, observé cómo un pull request, las comprobaciones y una aprobación ayudan a controlar los cambios; la revisión de Copilot fue útil en este proceso.

La CI y la publicación de la imagen en GHCR funcionaron. Además de las pruebas locales, se verificaron firmas y una reversión manual desde GitHub Actions con prueba de humo. Un reintento del despliegue automático para un tag de prueba también completó el humo y el SLO; se ejecutó con la configuración de una rama de ajustes que no se integró en `main`.

## Qué detecta cada análisis

SAST analiza el código de la aplicación sin depender de una ejecución del flujo: en este taller, CodeQL señaló que la protección CSRF está desactivada. SCA examina componentes de terceros: Trivy detectó la versión vulnerable de `commons-text` añadida para la prueba. El análisis de imagen revisa lo que quedó empaquetado en el contenedor, incluidos el sistema base y las bibliotecas; en el mismo ejercicio encontró `commons-text` dentro de `app.jar`.

Los tres controles se complementan: conocer la versión de una dependencia no demuestra que el código propio carezca de fallos, y revisar el código fuente no sustituye el análisis del contenido final de la imagen.

## Por qué revisar el historial

Gitleaks busca valores en los commits alcanzables del historial descargado. En el ejercicio, borrar la llave ficticia del archivo no borró el commit donde se había introducido y el control siguió fallando. Con una credencial real sería necesario invalidarla o rotarla; retirar el texto del último archivo no elimina su capacidad de uso.

## Diferencia entre umbrales

El control de dependencias detiene la CI por vulnerabilidades HIGH o CRITICAL con corrección disponible, mientras que el control de imagen se configura para CRITICAL con corrección disponible. La imagen también contiene paquetes del sistema base, cuya actualización puede depender de que el proveedor publique una nueva versión. Un umbral menos estricto permite continuar ante ciertos hallazgos, pero deja riesgos que deben revisarse en el reporte completo y gestionarse según el contexto de uso.

En mi proyecto preferiría detener la publicación si la imagen tiene una vulnerabilidad alta para la que ya existe una solución. Si la vulnerabilidad es conocida, podría aprovecharse contra una aplicación en uso; por eso considero más seguro corregirla y verificar de nuevo antes de publicar. Esta es una decisión que aplicaría en mi proyecto: el umbral de imagen de este taller se mantuvo en CRITICAL con corrección disponible.

## Riesgo del runner

Me preocupa que, después de entregar la actividad, pueda olvidar desactivar el runner o revisar la configuración del repositorio y que alguien llegue a ejecutar código malicioso en mi computador. Inicialmente decidí no instalarlo; después opté por usar runners temporales, cada uno limitado a un trabajo y retirado al terminar. Una máquina virtual aislada habría sido una alternativa, pero no se preparó ni se utilizó en este taller. El acceso del runner a Docker sigue suponiendo privilegios amplios sobre el equipo, por lo que el riesgo no desaparece.

Al cerrar el taller retiré los runners y los contenedores locales. La revisión de Copilot dejó pendiente la aprobación del ajuste de despliegue y señaló escenarios adicionales que no se verificaron; por eso no se integró ese cambio en `main`.

## Entrega continua y despliegue continuo

El flujo configurado busca desplegar automáticamente cuando el cambio supera las etapas anteriores y `DESPLIEGUE` está activo. Para convertirlo en entrega continua con aprobación manual, se puede exigir una revisión en el environment antes del job de despliegue: la imagen queda preparada y una persona decide si autoriza su paso al entorno. Esta opción es parte de la configuración posible; no se ejecutó en la evidencia presentada.

## Firma frente a escaneo

El escaneo busca vulnerabilidades conocidas en los componentes de una imagen. La verificación de firma comprueba la identidad configurada del workflow que firmó el digest; puede detectar una imagen sustituida o publicada por otra identidad aunque su contenido no muestre vulnerabilidades conocidas en el escaneo. Una firma válida tampoco garantiza que la imagen esté libre de vulnerabilidades o errores.
