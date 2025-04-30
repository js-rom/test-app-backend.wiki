En Spring, los perfiles de entorno (Spring Profiles) permiten activar diferentes configuraciones según el entorno en el que se ejecuta la aplicación (por ejemplo, `dev`, `test`, `prod`). Esto es útil para separar comportamientos, beans, o propiedades específicas de cada entorno.

## 🧩 ¿Cómo funcionan?

Spring carga propiedades y configura beans solo si el perfil asociado está activo.

## ✅ Uso común: propiedades por entorno

Puedes crear distintos archivos de configuración como:
- `application.properties` (configuración común)
- `application-dev.properties` (desarrollo)
- `application-prod.properties` (producción)
- `application-test.properties` (test)

## 🧪 Activar un perfil

➤ Desde application.properties:
```properties
spring.profiles.active=dev
```
➤ Desde la línea de comandos:
```bash
java -jar app.jar --spring.profiles.active=prod
```
➤ Desde una variable de entorno:
```bash
SPRING_PROFILES_ACTIVE=dev
```

## ✅ Uso avanzado: anotar beans por perfil
Puedes registrar beans específicos para un entorno usando la anotación @Profile:
```java
@Configuration
@Profile("dev")
public class DevConfig {
    @Bean
    public DataSource devDataSource() {
        // configuración de base de datos de desarrollo
    }
}
```

```java
@Configuration
@Profile("prod")
public class ProdConfig {
    @Bean
    public DataSource prodDataSource() {
        // configuración de producción
    }
}
```

## ✅ Casos típicos de uso
Diferentes bases de datos (H2 para dev, PostgreSQL para prod)
- Activar/desactivar seguridad
- Diferentes configuraciones de logging
- Beans de prueba simulados en test (@MockBean, @Profile("test"))

## 🛠 Buenas prácticas
Usa application.properties para lo común y application-{profile}.properties para lo específico.
- No mezcles configuraciones críticas en el mismo archivo.
- Usa @Profile con moderación: mejor aislar lógica en clases de configuración.