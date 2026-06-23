# Arquitectura General

## Estilo Arquitectónico

El sistema implementa una arquitectura de tres capas bajo el patrón Cliente-Servidor.

### Capa de Presentación

Responsable de la interacción con el usuario.

Funciones:

* Inicio de sesión
* Gestión de usuarios
* Gestión de clientes
* Gestión de productos
* Gestión de categorías
* Gestión de ventas
* Reportes

### Capa de Lógica de Negocio

Implementa las reglas de negocio.

Funciones:

* Validación de usuarios
* Gestión de inventario
* Control de ventas
* Validación de stock
* Generación de reportes

### Capa de Datos

Responsable del almacenamiento persistente.

Entidades principales:

* Usuarios
* Clientes
* Categorías
* Productos
* Inventario
* Ventas
