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
***
**EditUserRole** : Editar el Rol de un usuario. COnfigurable la posibilidad de limitar la opción para usuarios ROLE_ADMIN.

`EditUserRole(user,NewRole)`

    user : Es el nombre del usuario al que se quiere cambiar el Rol.
    NewRole: Es el nuevo rol. Debe de estar registrado en el sistema, sólo son admitidos los roles que existan previamente.
***
**EditUserName** : Edita el nombre de un usuario. Esta opción es configurable para uso restringuido. Para poder ser usada a usuarios con rol ROLE_ADMIN.

`EditUserName(user,NewName)`

     user : Es el nombre del usuario al que se quiere cambiar el nombre.
     NewName :  Es el nuevo nombre que se le asignara.
***
**RegUser** : Registra un nuevo usuario. Opcional sólo utilizable por usuarios con ROLE_ADMIN.

`RegUser(user,password,role,iduser)`

     user : El nombre que se le asignará al usuario.
     password : Password que se le asignará.
     role : Es un parámetro opcional en caso de no ponerlo se asigna como defecto ROLE_USER
     iduser : Es un parámetro opcional en caso de no ponerlo se asigna 0. También se puede configurar para que asigne un valor tipo Autoincrement.