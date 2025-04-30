Vamos a crear una anotación personalizada que usaremos en nuestras clases de test que sepa leer de manera predeterminada al archivo de propiedades de test `test.properties`

Crearemos la anotacion personalizada @TestConfig mediande una clase de configuración TestConfig.java que estará localizada en la raiz del directorio donde incorporaremos todos nuestros test:

src\test\java\com\js_rom\test_app_backend\TestConfig.java

Creacion de una anotación personalizada @TestConfig:

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)

@ExtendWith(SpringExtension.class)
@SpringBootTest
@TestPropertySource(locations = "classpath:test.properties")
public @interface TestConfig {
}
```

A continuación usamos esta anotación personalizada sobre un test de ejemplo sustituyendo la anotación por defecto para los test @SpringBootTest:

```java

// @SpringBootTest
@TestConfig
class TestAppBackendApplicationTests {

	@Test
	void contextLoads() {
		assertTrue(true);
	}

}

```