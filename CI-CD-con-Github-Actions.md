CI/CD con GitHub Actions

El proyecto utiliza GitHub Actions para automatizar los procesos de integración continua y entrega de software.

Se ha configurado un workflow de CI que se ejecuta automáticamente en cada push y pull request, realizando las siguientes tareas:
	•	Descarga del código fuente desde el repositorio.
	•	Configuración del entorno Java.
	•	Compilación del proyecto con Maven.
	•	Ejecución de los tests automatizados.
	•	Generación del artefacto ejecutable (.jar).

Este proceso garantiza que cualquier cambio integrado en el repositorio principal compila correctamente y no rompe el sistema.

Como evidencia, se adjunta el enlace a ejecuciones exitosas del workflow en GitHub Actions, donde se observa el estado Success y la generación del artefacto.

⸻

Entrega automática (Releases)

Además del proceso de integración continua, el proyecto implementa un flujo de entrega automática mediante GitHub Actions.

Se ha configurado un workflow de Release que se activa al crear un tag con el formato vX.Y.Z.
Cuando se crea un tag:
	•	El proyecto se compila automáticamente.
	•	Se genera el archivo .jar.
	•	Se crea una Release en GitHub.
	•	El artefacto se adjunta a la Release para su descarga.

Este mecanismo permite versionar de forma clara cada entrega del sistema y disponer de binarios listos para despliegue.

⸻

Despliegue en entorno cloud (Elastic Beanstalk)

El sistema está preparado para ser desplegado en un entorno cloud utilizando AWS Elastic Beanstalk.

En el repositorio se incluye un workflow (deploy-eb.yml) que muestra cómo se automatizaría el despliegue desde GitHub Actions hacia Elastic Beanstalk:
	•	Construcción del artefacto.
	•	Empaquetado para Elastic Beanstalk.
	•	Despliegue en un entorno web server.

No obstante, debido a las limitaciones del entorno AWS Academy, donde las credenciales son temporales y se renuevan en cada sesión, no es posible mantener un despliegue automático estable desde GitHub Actions.

Por este motivo, el despliegue se realiza de forma manual, utilizando el artefacto generado en la Release, subiéndolo directamente desde la consola de Elastic Beanstalk.
Este procedimiento garantiza el correcto despliegue del sistema en la nube y es el enfoque recomendado en entornos académicos.