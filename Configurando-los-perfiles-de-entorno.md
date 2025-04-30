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

`spring.profiles.active=dev`:

Estamos indicando a spring que cuando arranque cargue el perfil application-dev.properties o application-dev.yml además del archivo base application.properties.

Inicialice únicamente los beans anotados con @Profile("dev").

Ignore los perfiles no activos (test, prod, etc.).

`spring.output.ansi.enabled=ALWAYS`

Función: Fuerza el uso de colores ANSI en la salida por consola (como verde para INFO, amarillo para WARN, rojo para ERROR, etc.).

Valores posibles:
- ALWAYS: siempre usar colores ANSI.
- NEVER: nunca usar colores ANSI.
- DETECT: usar colores solo si la terminal los soporta (valor por defecto).`

Propósito: Mejora la legibilidad del log durante el desarrollo o debugging.

`logging.level.root=WARN`

Función: Establece el nivel de logging mínimo para todos los paquetes por defecto.

Nivel WARN: solo muestra logs de nivel WARN, ERROR y FATAL.

Oculta los mensajes DEBUG e INFO del sistema en general, reduciendo el ruido en la consola.

`logging.level.es.upm.miw=DEBUG`

Función: Establece el nivel de logging específicamente para el paquete es.upm.miw (puede ser tu código de aplicación).

Nivel DEBUG: muestra mensajes detallados para facilitar el diagnóstico y seguimiento del flujo de la aplicación solo en ese paquete.

Permite ver logs detallados en tu código, sin llenarte de información irrelevante del resto de Spring o librerías externas.

`spring.jackson.default-property-inclusion=NON_NULL`:
configura cómo Jackson (la librería de serialización JSON por defecto en Spring) maneja las propiedades null al convertir objetos Java en JSON. Establece que solo se incluirán en la respuesta JSON las propiedades cuyo valor no sea null. Las propiedades con valor null se omiten.

`spring.jpa.open-in-view=false`

Función: Desactiva el patrón Open Session in View.

¿Qué es eso? Por defecto, Spring mantiene la sesión de JPA abierta durante toda la petición web, incluso mientras se genera la vista (por ejemplo, una plantilla HTML o JSON).

Al ponerlo en false:
- La sesión de Hibernate se cierra al final del servicio, antes de renderizar la respuesta.
- Evita errores como LazyInitializationException si accedes a entidades cargadas perezosamente (@OneToMany(fetch = LAZY)).
- Mejora el control de las transacciones y el rendimiento.

Recomendado: para APIs REST modernas donde quieres separar bien lógica de negocio y presentación.

`management.endpoints.web.exposure.include=health,info`

Función: Define qué endpoints de Spring Boot Actuator estarán disponibles públicamente.

En este caso, solo:
- /actuator/health: muestra el estado de la aplicación (útil para sistemas de monitoreo).
- /actuator/info: devuelve la información personalizada definida en application.properties o en el build.

Si no se configura esta propiedad, por defecto muchos endpoints estarán ocultos por seguridad.

`jsrom.jwt.expire=36000`

Función: Propiedad personalizada (con prefijo jsrom) que indica el tiempo de expiración del token JWT en segundos. Lo usaremos cuando hagamos la configuracion de la seguridad con JWT.

En este caso, los tokens expiran tras 10 horas (36000 segundos).

`jsrom.jwt.issuer=com-jsrom`

Función: Define el "issuer" o emisor del token JWT. Se trata de una cadena que identifica qué servicio generó el token.

Se incluye dentro del payload del JWT (iss claim).

Se suele usar para validar que el token proviene del backend legítimo.
