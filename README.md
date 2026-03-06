# Documentación del Proyecto E-Commerce

Este proyecto es un **backend de comercio electrónico** desarrollado con **NestJS**, que ofrece funcionalidades como **registro de usuarios, gestión de productos y carrito de compras**.

## Descripción general

El proyecto utiliza **NestJS** para crear aplicaciones escalables y mantenibles. La estructura del código está organizada para facilitar la claridad y el mantenimiento.

## Tecnologías utilizadas

La API REST del proyecto está construida con:

* **Node.js**: entorno para ejecutar JavaScript en el servidor.
* **NestJS**: framework para desarrollar aplicaciones backend.
* **Mongoose**: ORM para interactuar con la base de datos.
* **MongoDB**: base de datos utilizada para almacenar la información.
* **JWT (JSON Web Tokens)**: sistema de autenticación y autorización segura.
* **Swagger**: herramienta para documentar la API.

## Estructura del proyecto

El código se encuentra principalmente en la carpeta **src**:

* **auth**: maneja autenticación y autorización de usuarios.
* **products**: gestiona productos y el carrito de compras.

  * **products-controller**: contiene las operaciones CRUD para productos y el carrito.

## Lógica y diseño

### Autenticación y autorización

El sistema usa **roles de usuario**:

* **user**: puede ver productos y agregarlos al carrito.
* **admin**: puede crear y actualizar productos.

### Gestión de productos

El módulo **products** implementa operaciones **CRUD** para administrar productos.
Solo los **administradores** pueden crear o modificar productos.

### Carrito de compras

Los usuarios pueden **agregar productos al carrito** antes de realizar la compra. Esta función está integrada con el módulo de productos.

## Validación y manejo de errores

* **Validación de datos** mediante decoradores y pipes de NestJS para evitar datos inválidos.
* **Manejo de errores** con mensajes claros para facilitar el uso y el diagnóstico de problemas.

## Cómo ejecutar el proyecto

1. Clonar el repositorio.
2. Ejecutar `npm install` para instalar dependencias.
3. Crear un archivo `.env.prod` con la URL de la base de datos:

```
DataBaseUrl="your_database_url_here"
```

4. Ejecutar `npm start`.
   El servidor correrá por defecto en el **puerto 7000**.

## Conclusión

Este proyecto proporciona una **base sólida para desarrollar un backend de comercio electrónico**, con autenticación por roles, gestión de productos y carrito de compras.
