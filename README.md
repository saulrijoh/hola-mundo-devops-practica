# Hola mundo con Docker

Aplicación web estática servida con Python, sin dependencias adicionales.

## Crear y probar la imagen

Desde esta carpeta:

```bash
docker build -t hola-mundo-devops:1.0 .
docker run --rm -p 8000:8000 hola-mundo-devops:1.0
```

Abre <http://localhost:8000>. Para detener la aplicación, pulsa `Ctrl+C` en la terminal.

## Publicar en Docker Hub

1. Crea una cuenta en <https://hub.docker.com/> e inicia sesión en Docker desde la terminal:

   ```bash
   docker login
   ```

2. Sustituye `TU_USUARIO` por tu nombre de usuario de Docker Hub y ejecuta:

   ```bash
   docker tag hola-mundo-devops:1.0 TU_USUARIO/hola-mundo-devops:1.0
   docker push TU_USUARIO/hola-mundo-devops:1.0
   ```

3. Comprueba que el repositorio es público y que aparece la etiqueta `1.0` en Docker Hub. La URL para entregar será:

   ```text
   https://hub.docker.com/r/TU_USUARIO/hola-mundo-devops
   ```

La URL solo estará disponible después de publicar la imagen.

## Automatización con GitHub Actions y Render

El flujo `.github/workflows/deploy.yml` crea una imagen para Linux AMD64 y la publica con las etiquetas `latest` y el identificador del commit. Después solicita un despliegue en Render. Se ejecuta al subir cambios a `main` o manualmente desde la pestaña Actions, seleccionando `main`.

### Configuración inicial

1. Crea un repositorio en GitHub y sube este proyecto a su rama `main`. No incluyas contraseñas ni tokens en los archivos.
2. En Docker Hub, crea un token de acceso personal con permiso de escritura para el repositorio `saulrij25/hola-mundo-devops`.
3. En GitHub, abre **Settings → Secrets and variables → Actions → New repository secret** y crea `DOCKERHUB_TOKEN` con ese token.
4. Ejecuta el flujo desde **Actions → Publicar imagen y desplegar → Run workflow**, en la rama `main`. Esta primera ejecución publicará la imagen `saulrij25/hola-mundo-devops:latest`, pero el paso de Render fallará hasta configurar el siguiente secreto.
5. En Render, crea un **Web Service** a partir de una imagen existente y selecciona `docker.io/saulrij25/hola-mundo-devops:latest`. La aplicación escucha en el puerto 8000 y en todas las interfaces; si configuras explícitamente un puerto en Render, usa `8000`.
6. En la configuración del servicio de Render, copia su **Deploy Hook**. Es una URL secreta que permite iniciar despliegues: no la publiques ni la compartas en el código. En GitHub, agrégala como secreto de repositorio `RENDER_DEPLOY_HOOK`.
7. Vuelve a ejecutar el flujo en `main`. Comprueba en Actions que ambos pasos se completaron y en Render que el despliegue terminó correctamente. La aceptación del hook no garantiza por sí sola que el despliegue haya terminado bien.

El servicio de Render debe seguir configurado para usar la etiqueta `latest`. Cada ejecución correcta de `main` actualiza esa etiqueta y solicita un nuevo despliegue. La imagen `1.0` de la práctica anterior se conserva sin cambios.
