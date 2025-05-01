# Introducción

Hasta el momento hemos visto como configurar Spring con diferentes perfiles de entorno y cómo hacer Integración contínua para cada vez que integremos código en el repositorio compartido remoto (Github) salten los procesos automáticos de calidad del software (pruebas y Sonarcloud).

A continuación veremos como contenerizar nuestra aplicación con Docker. 
1. Primero veremos como contenerizar el proyecto independiente, si contener dependencias a otros artefactos software como por ejemplo Postgres.
2. En segundo lugar, veremos con Docker Compose como orquestar varios contenedores Docker para que trabajen en conjunto.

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

# Empaquetar el proyecto.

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

🧱 ETAPA 1: Construcción del JAR con Maven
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