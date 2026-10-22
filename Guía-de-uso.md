# Guía de uso

## Descripción

Esta guía explica cómo ejecutar y probar la API REST del almacén de papelería en un entorno local.

## Requisitos previos

- Java 21.
- Git.
- El repositorio del proyecto descargado o clonado.
- Maven Wrapper, incluido en el proyecto.

## Obtener el proyecto

Clona el repositorio y accede a la carpeta del proyecto:

```bash
git clone https://github.com/eneadokaj/almacen-papeleria-api.git
cd almacen-papeleria-api
```

## Ejecutar la aplicación con H2

Desde la carpeta raíz del proyecto, ejecuta:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=h2
```

La aplicación arrancará localmente, normalmente en `http://localhost:8080`.

## Consultar todos los artículos

Realiza una petición GET a:

`http://localhost:8080/api/articulos`

Este endpoint devuelve el catálogo completo de artículos.

## Consultar los datos básicos de un artículo

Realiza una petición GET a la siguiente ruta, sustituyendo `{id}` por el identificador del artículo:

`http://localhost:8080/api/articulos/1/basico`

La respuesta incluye el identificador, el nombre y el stock del artículo.

Si el stock es cero, la respuesta incluye el mensaje `Agotado`.

Si el artículo no existe, la API devuelve el código HTTP `404 Not Found`.

## Ejecutar las pruebas automáticas

Para ejecutar las pruebas con el perfil H2, utiliza:

```bash
SPRING_PROFILES_ACTIVE=h2 ./mvnw verify
```

Si las pruebas finalizan correctamente, Maven mostrará el resultado `BUILD SUCCESS`.

## Detener la aplicación

Para detener la aplicación que se está ejecutando en la terminal, pulsa `Ctrl + C`.