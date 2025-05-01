## Entrega Continua (Continuous Delivery)

Entrega Continua es una práctica del desarrollo del software para liberar código en ciclos cortos. El objetivo es que las mejoras del desarrollo sean visibles para el cliente lo antes posible.

Entrega continua se puede hacer manualmente o automatizado el proceso de entrega al cliente, es este ultimo caso estamos hablando de **Despliegue Continuo (Continuous Deployment)** que resulta cuando las entregas se despliegan automáticamente

## Despliegue Continuo (Continuous Deployment)

### GitHub. Packages Repository

GitHub Packages es un servicio de alojamiento y gestión de paquetes de software que permite a los desarrolladores almacenar y compartir paquetes de manera privada o pública.
- Los paquetes se integran perfectamente con APIs de GitHub, GitHub Actions y webhooks (notificaciones automáticas entre sistemas por HTTP) para crear un flujo de trabajo DevOps completo.
- GitHub Packages soporta varios registries de paquetes comunes, como npm, RubyGems, Apache Maven, Gradle, Docker y NuGet (.NET).

El Container registry almacena imágenes de contenedor dentro de tu organización o cuenta personal y te permite asociar una imagen a un repositorio. Puedes elegir si quieres heredar permisos desde un repositorio o si quieres configurar permisos granulares independientemente de un repositorio. También puedes acceder a imágenes de contenedor públicas de forma anónima.

> Imagen. Es una plantilla inmutable que contiene lo necesario para ejecutar una aplicación (código, dependencia, configuración…). Se construyen a partir de un fichero Dockerfile de tipo texto. Imagen scratch es el origen.


### Automatización de Despliegue Continuo con Actions

Para configurar Github Actions necesitamos incorporar a la raiz del propyecto un directorio .github conteniendo a su vez un directorio workflows. En el directorio wokflows incoporaremos un archivo .yml cindicando a Actions los Jobs y steps a realizar.

a continuación algunas consideraciones de como se escribi el fichero yaml:

![image](https://github.com/user-attachments/assets/abc7f930-15c3-4337-ac13-7d796701e404)

Archivo yaml que utilizaremos para despliegue continuo disparado por la rama main

cd-docker-render.yml
```yaml
name: CD
on:
  push:
    branches:
      - master
jobs:
  cd:
    name: Build & Push GitHub Package & Deploy on Render Docker Image
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-java@v4
        with:
          distribution: zulu
          java-version: 21
      - name: Get version from pom.xml
        id: get-version
        # REPOSITORY: nombre del repositorio
        # PACKAGE_PATH: ruta de los paquetes de destino
        # VERSION: versión sacado del fichero POM
        run: |
          echo "REPOSITORY=${{ github.repository }}" >> $GITHUB_ENV
          echo "VERSION=$(mvn help:evaluate -Dexpression=project.version -q -DforceStdout)" >> $GITHUB_ENV
          echo "PACKAGE_PATH=ghcr.io/${{ github.repository }}" >> $GITHUB_ENV
      - name: Show NAMES
        run: |
          echo $REPOSITORY
          echo $VERSION
          echo $PACKAGE_PATH
      - name: Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io #GitHub Container Registry
          username: ${{ github.actor }}  # Utiliza el contexto para obtener el nombre del autor
          # 1º Creación del Token de Acceso Personal
          #    Cuenta de GitHub >> Developer settings >> Personal access tokens >> Tokens >> Generate new token
          #    write:packages & read:packages delete:packages & repo
          # 2º Configuración de Secrets en GitHub
          #    repositorio en GitHub >> settings >> secrets and variables >> actions >> new repository secret
          password: ${{ secrets.DOCKER_REGISTRY_TOKEN }}
      - name: Build and Tag and Push Docker image
        # docker build se construye la imagen de docker a partir del fichero Dockerfile
        # docker tag: se etiqueta la imagen con la versión actual y se establece que es la última
        run: |
          docker build  -t $REPOSITORY:$VERSION .
          docker tag $REPOSITORY:$VERSION $PACKAGE_PATH:$VERSION
          docker tag $REPOSITORY:$VERSION $PACKAGE_PATH:latest
      - name: Push Docker image to GitHub Container Registry
        run: |
           docker push $PACKAGE_PATH:$VERSION
           docker push $PACKAGE_PATH:latest
      - name: Deploy on Render
        # En Render, en el servicio Web, Settings >> Deploy Hook >>  copiar el token de acceso
        # En GitHub, en el repositorio, Settings >> Secrets and variables >> Actions >> definir la variable de entorno
        # DEPLOY_HOOK_TOKEN con el token
        run: |
           curl --fail -X POST "https://api.render.com/deploy/${{ secrets.DEPLOY_HOOK_TOKEN }}" || { echo "Deployment failed"; exit 1; }
           echo "Deployment succeeded"
```

### Configuración de Github

Para la ejecución del paso 5 anterior necesitamos hacer la siguiente configuracion en Github:
1. Se crea un token de acceso personal en el perfil de la cuanta de GitHub con los permisos: write:packages & read:packages delete:packages & repo.

  - Ve a tu [GitHub Personal Access Tokens](https://github.com/settings/tokens?type=beta) (preferiblemente usa la versión "Fine-grained tokens").
  - Haz clic en "Generate new token".
  - Asigna un nombre, por ejemplo: ghcr-push-token.
  - Genera el token y guárdalo. Solo se muestra una vez.

  ![image](https://github.com/user-attachments/assets/f5b6b36b-6897-417f-b0de-a69fc1b29963)

  ![image](https://github.com/user-attachments/assets/ac5352d2-f804-46fb-ab53-0d39544faa60)

2. Se crea una variable de entorno en el repositorio con el token: DOCKER_REGISTRY_TOKEN conteniendo el token generado en el paso anterior.

  - Ve al repositorio en GitHub.
  - Entra en: Settings → Secrets and variables → Actions → New repository secret.
  - Crea un secret con nombre: DOCKER_REGISTRY_TOKEN
  - Pega el token generado en el campo de valor.

  ![image](https://github.com/user-attachments/assets/10cc99e8-3276-41de-ad6d-9859863e9014)

### Configuración de Render

#### Creamos un base de datos PostgreSQL

Antes de subir el contendor con nuestro proyecto spring necesitamos crear la base de datos en render pues tendremos que indicar al contenedor de spring donde encontrar la base de datos. aunque supieramos la dirección que tendría la base de datos de antemano primero necesitamos tener corrriendo la base de datos porque JPA lo primero que hace al arrancar Spring es conectar a la base de datos y si no está levantada dará un error y se caerá el servidor.

![image](https://github.com/user-attachments/assets/708c4b21-cd5c-4f89-aad6-eb45ba3a1a62)


### Creamos un web service

[Render](https://render.com/)

Render:
- Soporta Despliegue Continuo: GitHub, GitLab & Bitbucket
- Se pueden crear distintos tipos de servicios: Web estática, Servicio Web, DataBase (PostgreSQL, MySQL, MongoDB)…
- Soporta varios lenguajes: Node.js, Python, Ruby, Go… (~~Java~~) & Docker image

1. Elegimos el tipo de proyecto:
![image](https://github.com/user-attachments/assets/46d5a6fd-58e4-487b-b463-ce8d828ec259)

2. elegimos la capa gratuita
3. configuramois el proveedro de git a github
4. le damos acceso al repositorio
5. Configuramos la variables de entorno que irá a buscar el application-prod.properties de Spring

![image](https://github.com/user-attachments/assets/f012a72c-c765-45c4-b669-8b9a7bc25ffd)

![image](https://github.com/user-attachments/assets/f10384cb-562c-41c6-a3ac-25ca381e424d)


6. desplegamos, si hemos subido a gitbub previamnte el proyecto con el dockerfile el despliegue debería de ir satisfactoriamente.
7. En Render, en la Settings del repositorio, se debe mirar el Deploy Hook y copiar el token de acceso.
8. Crear en el repositorio, en Secrets and variable, en Actions, un new repository secret con el token llamado DEPLOY_HOOK_TOKEN

### Liberar el código

‼️Ojo: Cambiar el perfil por defecto a `prod`