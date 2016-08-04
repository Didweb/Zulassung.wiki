## Configuración

Los archivos de configuración se encuentran en `config/config.yaml`.

     data_users: YAML   
     data_roles: YAML    

     reg_users: NONE   

     iduser: AUTO   

     pw_encrypt: NONE   
     pw_min: 3          
     pw_type: SIMPLE     

Estos son los parámetros de configuración. En el archivo están comentadas las opciones y una pequeña descripción.

**data_user** : Determina el origen de los datos de los usuarios.
_Opciones_ :

     YAML : Los datos se encuentran en `data/data_users.yaml`. 
     PSQL : Los datos se almacenan en una base de datos PostgreSQL
     MYSQL : Los datos se almacenan en una base de datos MySQL
***
**data_roles** : Determina el origen de los datos de los Roles.
_Opciones_ :

     YAML : Los datos se encuentran en `data/data_roles.yaml`. 
     PSQL : Los datos se almacenan en una base de datos PostgreSQL
     MYSQL : Los datos se almacenan en una base de datos MySQL
***
**reg_users** : Establece los permisos para modificar, eliminar y registrar usuarios y roles.
_Opciones_ :

     ROLE_ADMIN : Solamente los usuarios con rol ROLE_ADMIN, pueden modificar, agregar y eliminar, tanto usuarios como roles. El resto de roles no pueden crear usuarios. O bien los datos del usuario registrado. Solo ROLE_ADMIN puede modificar los otros usuarios.
     NONE : No existe restricción y todos se pueden modificar los datos.
     VISIT_REG : Con esta opción se mantiene la restricción de ROLE_ADMIN, pero cualquier usuario no registrado se puede registrar y crear un usuario. Se asigna por defecto el ROLE_USER, solamente un ROLE_ADMIN puede cambiar el rol de un usuario. 