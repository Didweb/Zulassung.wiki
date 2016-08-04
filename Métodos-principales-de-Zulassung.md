**LoginUser** : Para loguearse en el sistema. 

  `LoginUser(name,password)`

    name : Nombre de usuario.

    password : El Password de acceso.
***
**LoginOut** :  Para salir del sistema de logeo.

  `LoginOut()`

    No precisa parámetros.
***
**CheckRoleUser** : Consultar el Rol de un usuario. Se puede utilizar en caso de estar logueado como ROLE_ADMIN. Esto es una opción configurable.

  `CheckRoleUser(user)`

     user :  Es el nombre del usuario del cual queremos saber su Rol. Devuelve el nombre de rol asignado.
***
**CheckIdUser** : Consulta el Id de un usuario. Se puede Utilizar en caso de estar logueado como ROLE_ADMIN. Es una opción configurable.

  `CheckIdUser(user)`

     user :  Es el nombre del usuario del cual queremos saber su Id. Devuelve el Id asignado.