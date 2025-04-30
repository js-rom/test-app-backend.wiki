Configuraremos en la aplicacion tres perfiles de entorno:

* `application.properties# application.properties`: Perfil por defecto con la configuración común a los demás perfiles. Indica que perfil será el perfil activo cuando arranque la aplicación.
* `application-dev.properties`: Perfil con la configuración a usar en modo desarrollo.
* `application-prod.properties`: Perfil con la configuración a usar cunado despleguemos a producción.

## Configuración común: application.properties

```properties
#
spring.profiles.active=dev
#
spring.output.ansi.enabled=ALWAYS
logging.level.root=WARN
logging.level.com.js_rom.test_app_backend==DEBUG
# Server web
spring.jackson.default-property-inclusion=NON_NULL
# DataSource ----------------------------------------------
spring.jpa.open-in-view=false
# Application: http://**/actuator/info --------------------
management.endpoints.web.exposure.include=health,info
#JWT  -----------------------------------------------------
jsrom.jwt.expire=36000
jsrom.jwt.issuer=com-jsrom
```

🔹 `spring.profiles.active=dev`:

Estamos indicando a spring que cuando arranque cargue el perfil application-dev.properties o application-dev.yml además del archivo base application.properties.

Inicialice únicamente los beans anotados con @Profile("dev").

Ignore los perfiles no activos (test, prod, etc.).

🔹 `spring.output.ansi.enabled=ALWAYS`

Función: Fuerza el uso de colores ANSI en la salida por consola (como verde para INFO, amarillo para WARN, rojo para ERROR, etc.).

Valores posibles:
- ALWAYS: siempre usar colores ANSI.
- NEVER: nunca usar colores ANSI.
- DETECT: usar colores solo si la terminal los soporta (valor por defecto).`

Propósito: Mejora la legibilidad del log durante el desarrollo o debugging.

🔹 `logging.level.root=WARN`

Función: Establece el nivel de logging mínimo para todos los paquetes por defecto.

Nivel WARN: solo muestra logs de nivel WARN, ERROR y FATAL.

Oculta los mensajes DEBUG e INFO del sistema en general, reduciendo el ruido en la consola.

🔹 `logging.level.es.upm.miw=DEBUG`

Función: Establece el nivel de logging específicamente para el paquete es.upm.miw (puede ser tu código de aplicación).

Nivel DEBUG: muestra mensajes detallados para facilitar el diagnóstico y seguimiento del flujo de la aplicación solo en ese paquete.

Permite ver logs detallados en tu código, sin llenarte de información irrelevante del resto de Spring o librerías externas.

🔹 `spring.jackson.default-property-inclusion=NON_NULL`:
configura cómo Jackson (la librería de serialización JSON por defecto en Spring) maneja las propiedades null al convertir objetos Java en JSON. Establece que solo se incluirán en la respuesta JSON las propiedades cuyo valor no sea null. Las propiedades con valor null se omiten.

🔹 `spring.jpa.open-in-view=false`

Función: Desactiva el patrón Open Session in View.

¿Qué es eso? Por defecto, Spring mantiene la sesión de JPA abierta durante toda la petición web, incluso mientras se genera la vista (por ejemplo, una plantilla HTML o JSON).

Al ponerlo en false:
- La sesión de Hibernate se cierra al final del servicio, antes de renderizar la respuesta.
- Evita errores como LazyInitializationException si accedes a entidades cargadas perezosamente (@OneToMany(fetch = LAZY)).
- Mejora el control de las transacciones y el rendimiento.

Recomendado: para APIs REST modernas donde quieres separar bien lógica de negocio y presentación.

🔹 `management.endpoints.web.exposure.include=health,info`

Función: Define qué endpoints de Spring Boot Actuator estarán disponibles públicamente.

En este caso, solo:
- /actuator/health: muestra el estado de la aplicación (útil para sistemas de monitoreo).
- /actuator/info: devuelve la información personalizada definida en application.properties o en el build.

Si no se configura esta propiedad, por defecto muchos endpoints estarán ocultos por seguridad.

🔹 `jsrom.jwt.expire=36000`

Función: Propiedad personalizada (con prefijo jsrom) que indica el tiempo de expiración del token JWT en segundos. Lo usaremos cuando hagamos la configuracion de la seguridad con JWT.

En este caso, los tokens expiran tras 10 horas (36000 segundos).

🔹 `jsrom.jwt.issuer=com-jsrom`

Función: Define el "issuer" o emisor del token JWT. Se trata de una cadena que identifica qué servicio generó el token.

Se incluye dentro del payload del JWT (iss claim).

Se suele usar para validar que el token proviene del backend legítimo.

## configuración de desarrollo: application-dev.properties

En nuestro entorno de desarrolo trabajaremos en el puerto 8081 y utilizaremos PostgreSQL como base de datos. Debemos de tener Postgres instalado en local y corriendo con una base de datos llamada testapp. Indicamos el usuario y contraseña de postgre de nuestro ambientewe local.

Más adelante veremos como configurar este mismo ambiene de desarrollo pero contenerizado con Docker Compose.

```properties
#
server.port=8081
# Database Postgresql external-----------------------------
spring.jpa.hibernate.ddl-auto=update
spring.datasource.driverClassName=org.postgresql.Driver
spring.datasource.url=jdbc:postgresql://localhost:5432/testapp
spring.datasource.username=postgres
spring.datasource.password=root
#JWT  -----------------------------------------------------
miw.jwt.secret=secret to test
```

🔹 `server.port=8081`
Función: Define el puerto en el que se ejecutará el servidor embebido (por defecto es 8080).

En este caso, la aplicación se ejecutará en http://localhost:8081.

🔹 `spring.jpa.hibernate.ddl-auto=update`
Función: Indica a Hibernate qué hacer con el esquema de la base de datos al iniciar la aplicación.

Valor update:
- Intenta sincronizar la base de datos con las entidades JPA automáticamente.
- Añade o modifica columnas/tablas si detecta cambios.

⚠️ Riesgo en producción: puede causar problemas si hay cambios inesperados o datos sensibles.

Otros valores posibles: none, validate, create, create-drop.

🔹 `spring.datasource.driverClassName=org.postgresql.Driver`
Función: Especifica la clase del driver JDBC que se usará para conectarse a PostgreSQL.

Este valor debe coincidir con el driver incluido en el classpath (normalmente en pom.xml si usas Maven).

🔹 `spring.datasource.url=jdbc:postgresql://localhost:5432/testapp`
Función: Define la URL de conexión JDBC para acceder a la base de datos PostgreSQL.

En este caso:
- Host: localhost
- Puerto: 5432
- Base de datos: testapp

🔹 `spring.datasource.username=postgres`
Función: Usuario con el que se autentica la conexión a la base de datos.

🔹 `spring.datasource.password=root`
Función: Contraseña del usuario de la base de datos.

🔹 `miw.jwt.secret=secret to test`
Función: Propiedad personalizada para definir la clave secreta del sistema de autenticación JWT.

Se utiliza para firmar y verificar los tokens JWT.

Nunca debe estar expuesta en código fuente ni en entornos públicos (usar application-prod.properties con secretos seguros o variables de entorno).