# Anexos
Aquí se encuentran los diagramas de caso de uso y de flujo que ilustra la estructura y funcionamiento de la aplicación. Lo cual permite comprender mejor cómo interactúan los usuarios con la aplicación y como se manejan los datos


## App Kotlin

### Usuario
![alt](https://github.com/iesgrancapitan-proyectos/202526DAM-mayo-Taller-motos/blob/main/Manuales/diagramas/usuario.drawio.png)


**Registro usuario:**
El usuario puede registrarse en la aplicación (al registrarse hace login automaticamente)

**Inicio de sesión:**
El usuario puede loguearse en la aplicación

**Modo invitado**
El usuario puede entrar como modo invitado con permisos limitados

**Perfil:**
El usuario tiene un perfil, puede rellenar sus datos y añadir su moto para pedir citas en taller

**Solicitud de reserva:**
El usuario puede pedir una reserva para una moto de segunda mano

**Cita en taller:**
El usuario puede pedir una cita en taller para su moto

**Visualización de promociones:**
Al loguearse muestra las promociones activas de la aplicación y descuentos en taller

### Vendedor

![alt](https://github.com/iesgrancapitan-proyectos/202526DAM-mayo-Taller-motos/blob/main/Manuales/diagramas/vendedor.drawio.png)

**Motos nuevas**
El vendedor puede subir y actualizar motos nuevas, tanto datos como imagenes/videos

**Motos Segunda Mano**
El vendedor puede subir/modificar/eliminar motos de segunda mano y aceptar/rechazar citas de usuarios

### Mecánico

![alt](https://github.com/iesgrancapitan-proyectos/202526DAM-mayo-Taller-motos/blob/main/Manuales/diagramas/mecanico.drawio.png)

**Taller**
Mecanico tiene una lista de motos en taller para aceptar/rechazar/modificar 

**Citas**
Mecanico tiene citas en la lista de taller para aceptar/rechazar/modificar


**Presupuestos**
Mecanico puede mandar presupuestos al cliente para que este acepte/rechaze


### Administrador

**Creación de usuarios**
Permite al administrador crear vendedores/mecanicos

