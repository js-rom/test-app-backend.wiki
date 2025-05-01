# Introducción

Hasta el momento hemos visto como configurar Spring con diferentes perfiles de entorno y cómo hacer Integración contínua para cada vez que integremos código en el repositorio compartido remoto (Github) salten los procesos automáticos de calidad del software (pruebas y Sonarcloud).

A continuación veremos como contenerizar nuestra aplicación con Docker. 
1. Primero veremos como crear una imagen de nuestor proyecto spring.
2. En segundo lugar, veremos como crear contenedores a partir de la imagen de spring que hemos definido y de una imagen precontruida con postgre. Utilizando Docker Compose orquestaremos ambos contenedores Docker para que trabajen en conjunto.

# Conceptos básicos Docker

## Dockerfile

Un Dockerfile es un archivo de texto que contiene un conjunto de instrucciones paso a paso para construir una imagen Docker personalizada.

> Es básicamente una receta para crear el entorno donde se ejecutará tu aplicación: sistema operativo, dependencias, código fuente, configuración… todo.

## Imagen 

Es una plantilla inmutable que contiene lo necesario para ejecutar una aplicación (código, dependencia, configuración…). Se construyen a partir de un fichero Dockerfile de tipo texto.
Imagen scratch. Es el origen

## Contenedor

Unidad de software empaquetado para su ejecución de una imagen. Puede contener variables de entorno. Se puede limitar el uso de memoria y CPU.

## Red 

Docker pude crear redes para que los contenedores se puedan comunicar entre si.

## Volumen 

Son almacenamientos persistentes de datos y sobreviven al ciclo de vida de los contenedores.

## Docker compose 

Es una herramienta para definir y ejecutar múltiples contenedores, se define mediante el archivo docker-compose.yml.

## Kubernetes 

Es una herramienta para para administrar los contenedores en producción.

# Empaquetar el proyecto en una imagen.

Crearemos un archivo Dockerfile en la raiz del proyecto con las instrucciones para construir nuestyro proyecto paso a paso.

🎯 Empaquetar el proyecto puede ser de utilidad para:
- Construir una imagen Docker propia para tu aplicación.
- Empaquetar todo lo necesario para que tu app se ejecute igual en cualquier entorno.
- Automatizar la creación de entornos listos para producción o pruebas.

dockerfile
```dockerfile
# Entorno de producción
# ==ETAPA 1: Construcción del JAR con Maven==
    # Imagen combinada: maven + jdk21 de eclipse
FROM maven:3.9.9-eclipse-temurin-21 AS build
   # Directorio de trabajo dentro del contenedor
WORKDIR /app
   # Solo se copia el pom.xml al directorio de trabajo
COPY pom.xml ./
   # Baja las dependencias sin conexión y en modo Batch (sin asistencia)
RUN mvn dependency:go-offline -B
   # Solo copia los fuentes java, NO los test
COPY src ./src
   # Limpia y empaqueta (se crea el *.jar)
RUN mvn clean package -DskipTests

# ==ETAPA 2: Configuración de la app Java ==
   # Contenedor solo con JRE, para hacerlo mas pequeño
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
   # Copia el archivo *jar generado en el contenedor de construcción
COPY --from=build /app/target/*.jar app.jar
   # Este contenedor escucha el puerto indicado
EXPOSE 10000 5432
   # Define un comando para cuando se inicialice el contenedor en el host: java -jar app.jar
CMD ["java", "-jar", "app.jar"]
```

### 🧱 ETAPA 1: Construcción del JAR con Maven
Esta parte compila la aplicación y genera el archivo .jar.

```dockerfile
FROM maven:3.9.9-eclipse-temurin-21 AS build
```
Usa una imagen base con Maven y Java 21 (JDK completo).

Se nombra esta etapa como build, para poder referenciarla después.

```dockerfile
WORKDIR /app
```
Define el directorio de trabajo dentro del contenedor como /app.

```dockerfile
COPY pom.xml ./
```
Copia solo el pom.xml (archivo de configuración Maven) al contenedor.

Esto permite instalar dependencias sin copiar todavía el código fuente.

```dockerfile
RUN mvn dependency:go-offline -B
```
Descarga todas las dependencias necesarias de Maven en modo offline y batch (sin interacción).

Esto permite aprovechar el cache de Docker: si no cambia el pom.xml, no vuelve a descargar dependencias.

```dockerfile
COPY src ./src
```
Ahora sí copia el código fuente de la aplicación al contenedor.

Solo la carpeta src, sin incluir otros archivos como .git, README.md, etc.

```dockerfile
RUN mvn clean package -DskipTests
```
Compila y empaqueta la aplicación, generando el .jar en target/.

La opción -DskipTests hace que no se ejecuten los tests durante la construcción.

### 🛠️ ETAPA 2: Configuración del entorno de ejecución
Aquí se crea un contenedor más ligero para ejecutar la aplicación.

```dockerfile
FROM eclipse-temurin:21-jre-alpine
```
Imagen base más ligera solo con JRE (Java Runtime Environment), sin herramientas de desarrollo.

Usar Alpine la hace muy compacta (~80 MB).

```dockerfile
WORKDIR /app
```
Define nuevamente el directorio de trabajo, esta vez en el entorno de ejecución.

```dockerfile
COPY --from=build /app/target/*.jar app.jar
```
Copia el .jar generado en la etapa anterior (desde build) al contenedor final.

Renombra como app.jar.

```dockerfile
EXPOSE 10000 5432
```
Informa que la aplicación expone los puertos 10000 y 5432.

Esto es informativo; debes mapearlos al ejecutar (-p 10000:10000).

```dockerfile
CMD ["java", "-jar", "app.jar"]
```
Define el comando por defecto al arrancar el contenedor: ejecuta el JAR con Java.

# Levantando el proyecto en desarrollo con Docker Compose

Docker Compose es una herramienta que te permite definir y ejecutar múltiples contenedores Docker de forma conjunta, usando un archivo de configuración llamado docker-compose.yml.

Es un orquestador local de contenedores, pensado para definir servicios que se comunican entre sí (como una app backend, una base de datos, un sistema de colas, etc.) en un solo archivo y levantarlos todos con un solo comando.

se utiliza para:
- Desarrollo local consistente: simular entornos reales sin instalar nada fuera de Docker.
- Pruebas automáticas: levantar entornos completos para testeo.
- Prototipado rápido: montar servicios interdependientes en segundos.
- Compartir entornos fácilmente: el archivo docker-compose.yml se puede versionar.

añadiremos el sioguiente archivo yaml a la raiz del proyecto y poderemos levantar el conjunto de la aplicación con  todos sus atrtefactos ( app spring + postgre) conjuntamente desde consola utilizadndo los comandos de Docker aunque recomiendo utilizar Docker Desktop que proporciona una interfaz gráfica para gestionar todo esto.

docker-compose.yml
```yaml
services:                               # Define los servicios: son contenedores
  database:
    # Se basa en la imagen de postgres:15.10
    image: postgres:15.10
    container_name: postgres-db
    # Siempre reinicia contenedor si falla: el host, el propio contenedor o si se para manualmente
    # restart: unless-stopped           # Se reinicia si no se para manualmente
    # restart: on-failure[:max-retries] # Solo si el contenedor ha fallado, opcionalmente con un número de intentos
    restart: always
    environment:                        # Variables de entorno para configurar PostgreSQL
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: tpv
    ports:                              # Mapea el puerto 5432 del contenedor al puerto 5432 de la máquina host
      - "5432:5432"
    # Monta un volumen (pgdata) en la ruta indicada del contenedor, pero estan conectados con la ruta real del anfitrion
    # Los datos se almacenan en el sistema de archivos del anfitrión en una ruta gestionada por Docker
    # No se pierde si reinica el contenedor
    volumes:
      - pgdata:/var/lib/postgresql/data
    labels:                             # Ayuda en la organización y gestión de contenedores
      - "com.js-rom.test-app-backend=database"
  app:
    build: .                            # Construye el contenedor a partir del Dockerfile en el directorio actual
    container_name: user-api
    restart: always
    depends_on:                         # Este servicio depende del servicio database y debe arrancar después
      - database
    ports:
      - "8081:8081"
    environment:                        # Variables de entorno de Spring para configurar la conexión a la base de datos:
      SPRING_DATASOURCE_URL: jdbc:postgresql://database:5432/tpv
      SPRING_DATASOURCE_USERNAME: postgres
      SPRING_DATASOURCE_PASSWORD: postgres
      # none: no hace nada con el esquema
      # validate: valida si realizar cambios
      # update: añade las nuevas columnas y tablas, pero no quita lo obsoleto
      # create: elimina el esquema existente antes de crearlo nuevamente
      # create-drop: parecido al anterior, pero lo elimina al detener
      SPRING_JPA_HIBERNATE_DDL_AUTO: update
    labels:
      - "com.js-rom.test-app-backend=app"
volumes:
  pgdata:
    name: "postgres-data"                # Nombre amigable para el volumen

# ========================== COMANDOS =================================================================
# Comando de construcción de imágenes y ejecución de contenedores definidos
# --build: forzar la reconstrucción de las imágenes de Docker antes de crear y ejecutar los contenedores
# -d (Detached Mode): Ejecuta los contenedores en segundo plano, liberando la terminal para otros comandos
# >>> docker compose up --build -d

# logs: Muestra los logs de los contenedores.
# -f (Follow): Sigue los logs en tiempo real
# >>> docker logs [-f] user-api

# Detiene la ejecución sin eliminarlos
# >>> docker compose stop

# Detiene y elimina los contenedores, redes, volúmenes
# >>> docker compose down

# Me conecto a la consola del contenedor, exit para salir
#> docker exec -it postgres-db bash

# Arranca la consola sobre Postgres, \q para salir
#> psql -U postgres

# Las dos anteriores conjuntamente, \q para salir
#> docker exec -it postgres-db psql -U postgres

```

## 🔧 Comandos principales

|Comando|Qué hace|
|-------|--------|
|docker-compose up |	Levanta todos los servicios|
|docker-compose down |	Los apaga y elimina los contenedores|
|docker-compose build |	Construye las imágenes definidas|
|docker-compose logs |	Muestra logs de todos los servicios|

## 📌 Conceptos clave

|Concepto	| Explicación |
|-----------|-------------|
|services |	Cada contenedor que se va a levantar|
|build |	Carpeta con Dockerfile para construir una imagen|
|image |	Imagen preexistente en Docker Hub (ej. postgres)|
|depends_on |	Define el orden de arranque (pero no espera a que esté listo el servicio)|
|volumes |	Para persistencia de datos entre reinicios|
|networks |	Los servicios se comunican entre sí por nombre (ej. db:5432)|

## 🧠 ¿Por qué es útil?

- Podés levantar un entorno completo (Spring Boot + DB + admin UI + Redis, etc.) sin instalar nada en tu máquina.
- Podés usarlo para testear localmente con la misma configuración que en producción.
- Aprendés una skill clave para trabajar en equipos modernos y entornos DevOps.