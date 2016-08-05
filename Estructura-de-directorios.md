## Estructura de directorios
* _file_ **\__init__.py** : Archivo de creación de módulo.
* _file_ **README.md** : Archivo de presentación del módulo.
* _file_ **zulassung.py** : Archivo principal del módulo.
* _file_ **.gitignore** : Archivo para controlar los archivos que se han de replicar en el repositorio.

* _dir_ **docs**: con información y documentación relacionada con la creación y planificación del módulo.
  * _file_ **Diagramas_zulassung.odg** : Diagramas y planteamientos del módulo, archivo editable.
  * _file_ **Diagramas_zulassung.pdf** : Diagramas y planteamiento del módulo, archivo final no editable.

* _dir_ **LEGAL** : Destinada a guardar los archivos de Licencias.
  * _file_ **LICENSE** :  Archivo de la licencia del módulo (English).
  * _file_ **LICENSE_DEUTCH** :  Archivo de la licencia del módulo (Deutch).
  * _file_ **LICENSE_SPANISH** :  Archivo de la licencia del módulo (Spanish).

* _dir_ **data** : Para almacenar los usuarios y roles (YAML). Así como gestión de BBDD de  usuarios y roles.
  * _file_ **\__init__.py** : Archivo de creación de módulo.  
  * _file_ **data_roles.yaml** : Almacén de roles en formato yaml.
  * _file_ **data_users.yaml** : Almacén de usuarios en formato yaml.
  * _file_ **server_data.py** : Gestión y acceso a los datos para formatos yaml o BBDD.

* _dir_ **config** : Directorio para almacenar la configuración del módulo.
  * _file_ **config.yaml** : Archivo donde se almacenan los datos de configuración.

* _dir_ **control** : Directorio para los archivos destinados al control de los valores de configuración.
  * _file_ **\__init__.py** : Archivo de creación de módulo. 
  * _file_ **config_control.py** : Verifica que los datos suministrados en la configuración sean los correctos.
  * _file_ **exp_control.py** : Gestión de las excepciones de la aplicación.
  * _file_ **options.yaml** : Se almacenan las posibles opciones para cada característica configurable.

* _dir_ **test** : Para los archivos de Test.
  * _file_ **\__init__.py** : Archivo de creación de módulo. 
  * _file_ **test_data_users.yaml** : Datos de usuarios para la pruebas.
  * _file_ **test_data_users_md5.yaml** : Datos de usuarios para la pruebas.
  * _file_ **test_Check_Id_Role_LoginOut_Init.py** : Test de los métodos CheckIdUser, CheckRoleUser, LoginOut y init.
  * _file_ **test_DeleteUser.py** : Test para el método DeleteUser.
  * _file_ **test_EditUserName.py** : Test para el método EditUserName.
  * _file_ **test_EditUserRole.py** : Test para el método EditUserRole.
  * _file_ **test_LoginUserr.py** : Test para el método LoginUser.
  * _file_ **test_RegUser.py** : Test para el método RegUser.
