# Concepto de Zulassung

_Zulassung_ es un módulo para gestionar registro de usuarios y su login.

### Qué hace _Zulassung_ ?

Proporciona métodos para registrar, modificar, eliminar y añadir usuarios. También permite a los usuarios registrarse al sistema. 

La idea es incorporar el módulo en cualquier aplicación Python y tener disponible las herramientas para poder logear y gestionar usuarios.

***





### Qué devuelve _Zulassung_ ? 

Devuelve True / False para comprobar el logeo. Se puede acceder a los datos del logueado. Un usuario ROLE_ADMIN puede eliminar y modificar usuarios o no, depende de la configuración.

***

### Dónde almacena los usuarios?

Se puede elegir entre almacenarlos en una archivo de texto en formato _YAML_ o en base de datos (_MYSQL_ o _PostgreSQL). Esto es configurable.


