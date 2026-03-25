# Comandos Básicos

- En la clase de hoy vamos a ejecutar diferentes comandos de git

## Git Clone

El comando `git clone` se utiliza para crear una copia local de un repositorio que se encuentra en un servidor remoto (como GitHub o GitLab).

A diferencia de una descarga común, este comando descarga **todo el historial de versiones** y configura la conexión con el servidor de origen.

![Git Clone](img/git-clone.png)

### Línea de comando

Para clonar un repositorio en tu computadora, ejecuta:

```bash
git clone [https://github.com/usuario/nombre-del-proyecto.git](https://github.com/usuario/nombre-del-proyecto.git)

```
# Ejercicio
- haz lo anterior con lo siguiente (colocando una captura de pantalla en cada comando):

- git init
Inicializa un repositorio Git en tu carpeta actual.
- git add .
Agrega todos los archivos y cambios actuales al área de preparación (staging area).
- git commit
Guarda los cambios agregados en el historial del repositorio.
- git branch gh-pages
Crea una nueva rama llamada gh-pages.
- git checkout gh-pages
Cambia a la rama gh-pages.
- git remote add origin https://github.com....
Conecta tu repositorio local con uno remoto (por ejemplo, en GitHub).
- git push origin
Envía tus cambios al repositorio remoto.
