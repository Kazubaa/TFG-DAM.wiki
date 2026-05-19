# Introducción 
En esta sección se destaca los elementos esenciales, que abarca elementos cruciales para el desarrollo, usabilidad y arquitectura de backend y frontend. Presentando las tecnologías utilizadas y  estructuras de datos.

## Diseño de la interfaz
Se ha hecho uso de XML, para la interfaz en la aplicación móvil.

## Backend
En el backend se ha implementado usando Spring Boot junto a MySQL alojado en Docker, que accede mediante peticiones http, para proporcionar seguridad se ha implementado un login con JWT con un token con 60 minutos de vida, con un cifrado Bcrypt asegurando que las contraseñas esten encriptadas y autorización de peticiones http permitiendo el acceso a determinados usuarios.

## Frontend
Para el desarrollo del Frontend, me he enfocado en crear una interfaz intuitiva para garantizar una experiencia fluida y accesible. Para lograrlo, he utilizado las siguientes herramientas:

**XML:** Para el diseño de la interfaz de la aplicación Android, para definir la disposición de elementos visuales e interacciones.

**Retrofit:** Para consumir la API REST