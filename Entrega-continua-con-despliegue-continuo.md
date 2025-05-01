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