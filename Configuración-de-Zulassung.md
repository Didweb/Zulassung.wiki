## Configuración

Los archivos de configuración se encuentran en `config/config.yaml`.
```yaml
data_users: YAML   
data_roles: YAML    

reg_users: NONE   

iduser: AUTO   

pw_encrypt: NONE   
pw_min: 3          
pw_type: SIMPLE     
```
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

     ROLE_ADMIN : Es el modo más restringuido. Con este solo el Admin puede crear usuarios.
     NONE : No existe restricción y todos se pueden modificar los datos.
     VISIT_REG : Esta opción tiene las restricciones de ROLE_ADMIN pero está permitido que cualquier usuario pueda registrarse.

### Configuración con `reg_users: ROLE_ADMIN`

Situaciones | *user*:ROLE_ADMIN | *user*:Otro
---|:---:|:---:
LoginUser     | OK     | OK
CheckRoleUser | OK     | -
CheckIdUser   | OK     | -
DeleteUser    | OK NoP | P
EditUserRole  | OK NoP | -
EditUserName  | OK     | -
RegUser       | OK     | -


### Configuración con `reg_users: VISIT_REG`

Situaciones | *user*:ROLE_ADMIN | *user*:Otro
---|:---:|:---:
LoginUser     | OK     | OK
CheckRoleUser | OK     | -
CheckIdUser   | OK     | -
DeleteUser    | OK NoP | P
EditUserRole  | OK NoP | -
EditUserName  | OK     | -
RegUser       | OK     | OK


### Configuración con `reg_users: NONE`

Situaciones | *user*:ROLE_ADMIN | *user*:Otro
---|:---:|:---:
LoginUser     | OK     | OK
CheckRoleUser | OK     | OK
CheckIdUser   | OK     | OK
DeleteUser    | OK NoP | OK
EditUserRole  | OK NoP | OK
EditUserName  | OK     | OK
RegUser       | OK     | OK

OK = Tiene permisos.

OK NoP : Permisos No en su propio usuario.

\- : Sin permisos.

P : Solo en su propio usuario.


La opción más razonable es **VISIT_REG**, debido a que mantiene restricciones de seguridad lógicas y deja registrar nuevos usuarios. **ROLE_ADMIN** es el máximo de restrictiva y **NONE** es lo menos restrictiva posible.


***
**iduser** : Establece como anotar los ids de usuario.

_Opciones_ :

     AUTO : Se crean de forma Autoincrement en el propio módulo.
     NONE : No se asigna ningún número queda como defecto el valor 0 para todos.
     IN_BBDD : Es la base de datos la encargada de gestionar la numeración de los ids.
***
**pw_encrypt** : Configura la forma de encriptar el password.

_Opciones_ :

     NONE : La almacena sin encriptar.
     MD5 : Encriptación mediante hash MD5.
***
**pw_min** : El mínimo de caracteres permitidos en el password.

_Opciones_ :

     Se ha de colocar un número entero.
***
**pw_type** : Configura la forma de encriptar el password.

_Opciones_ :

     SIMPLE : No ejerce ningún control sobre el tipo de caracteres.
     ALFA_NUM : Obligatorios letras y números.
     ALFA_NUM_SYMBOL: Obligatorios letras, números y caracteres especiales _!&$#@? .
     CAPS_ALFA_NUM_SYMBOL: Obligatorios letras, números, caracteres especiales _!&$#@? y alguna mayúscula.
