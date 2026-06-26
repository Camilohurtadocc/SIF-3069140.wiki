Descripción

La aplicación está diseñada siguiendo una arquitectura de tres capas, separando la presentación, la lógica de negocio y el almacenamiento de datos. Esta estructura favorece la escalabilidad, el mantenimiento y la independencia entre los diferentes componentes del sistema.

Capa de Cliente: Corresponde a las aplicaciones que interactúan con el usuario. Incluye una aplicación web desarrollada en React bajo el patrón MVC y una aplicación móvil desarrollada en Flutter utilizando el patrón MVVM. Ambas consumen los servicios del servidor mediante una API REST utilizando el protocolo HTTP.
Capa de Servidor: Implementada en Node.js, contiene la lógica de negocio del sistema. Esta capa recibe las solicitudes de los clientes, procesa la información, aplica las reglas de negocio y expone los servicios a través de una API REST.
Capa de Datos: Utiliza MySQL como sistema de gestión de base de datos relacional. Es responsable del almacenamiento persistente de la información y de garantizar la integridad y consistencia de los datos utilizados por la aplicación.

La comunicación entre las capas se realiza mediante HTTP/REST entre los clientes y el servidor, mientras que el acceso a la base de datos se efectúa mediante consultas SQL desde la capa de servidor.

![alt](url)
<img width="766" height="511" alt="image" src="https://github.com/user-attachments/assets/12372a59-5780-4e2a-a99f-dba6403c4014" />
