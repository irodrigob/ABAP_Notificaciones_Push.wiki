# Introducción

El objetivo de este componente es simplificar el envio de notificaciones push desde ABAP a dispositivos móviles.

El proveedor configurado, en la versión inicial del componente, es el mobile services del Cloud de SAP. Aunque esta implementado parcialmente el proveedor pushwoosh (modelo de datos y algún método de clases). 

# Prerequisitos

En caso de usar el proveedor de push del mobile services del cloud de SAP hay que tener instalado el [paquete](https://github.com/irodrigob/ABAP_Encrypt) para poder cifrar/descifrar el password del usuario de conexión.

# Configuración

Se ha creado el menú ámbito _ZCA_PUSH_ el cual tendremos las distintas opciones de configuración de la aplicación:

![Menu ambito](https://github.com/irodrigob/ABAP_Notificaciones_Push/blob/main/docs/menu_ambito.png)

## Proveedor

Dentro de la carpeta _Providers_ es donde se configuran los proveedor que queremos usar:

En la primera:

![proveedor](https://github.com/irodrigob/ABAP_Notificaciones_Push/blob/main/docs/conf_providers.png)

Se configura el proveedor y clase que lo gestiona.

En la segunda:

![Configuración proveedor](https://github.com/irodrigob/ABAP_Notificaciones_Push/blob/main/docs/conf_providers_conf.png)

Se configura aspectos técnicos de la conexión. Los campos son:

* Provider -> Nombre del proveedor del servicio.
* Param key y p -> Se puede usar para el proveedor _Pushwoosh_ para indicar los datos de conexión.
* Service path -> URL del servicio para poder hacer el envio del push. Este campo se usa para el SAP Mobile service y el nombre del servicio depende de la aplicación, ya que en SAP no hay una URL general sino que se hace a través de la aplicación. Por ello habrá que tener un proveedor por cada tipo de aplicación.
* Connection user -> Usuario de conexión para la url indicada en _Service path_.
* Connection password -> Pass de conexión para la URL indicada en _Service path_. El password que se informa debe estar cifrado mediante la transacción _ZCA_R_ENCRYP_STRING_ que se puede encontrar en el siguiente [paquete](https://github.com/irodrigob/ABAP_Encrypt)

## Relación entre aplicación y proveedor

Dentro de las carpeta de _Customizing_ tenemos las transacciones que nos permiten relacionar el proveedor con la aplicación:

![Transacciones relacionar proveedor<->aplicación](https://github.com/irodrigob/ABAP_Notificaciones_Push/blob/main/docs/menu_relacion_proveedor_appl.png)

En la primera:

![Configuración aplicación](https://github.com/irodrigob/ABAP_Notificaciones_Push/blob/main/docs/conf_aplicacion.png)

Se indica la aplicación.

En la segunda:

![Aplicacion con proveedor](https://github.com/irodrigob/ABAP_Notificaciones_Push/blob/main/docs/conf_aplicacion_proveedor.png)

Es donde se relaciona el proveedor con la aplicación, además de configuración adicional. En este caso se le indica el identificador de la aplicación dentro del mobile services.

# Clases

El diagrama de clases es el siguiente:

![Diagrama de clases](https://github.com/irodrigob/ABAP_Notificaciones_Push/blob/main/docs/uml_notificaciones_push.png)

La clases principales son:

* ZCL_PUSH_MAIN: Es la clase que se tiene que llamar para el envio de la notificación push. Sus métodos principales son:
    *  SEND_PUSH encargado de realizar la notificación push. Los parámetros son:
       * IT_USERS: Usuarios a los que se le envia la notificación.
       * IT_NOTIFICATION: Notificaciones que se le quiere enviar. Los campos principales son:
           * MESSAGE: Mensaje 
           * BADGE: Valor numerico que le aparece en el icono de aplicación. Que puede ser el numero de documentos pendientes de aprobar, o lo que sea.
           * SOUND: Sonido que mostrará. Esto depende mucho del tipo de dispositivo y el proveedor que se use. En mobile services hay que poner el valor _DEFAULT_ para que reproduzca el sonido que tenga por defecto el usuario en su dispositivo móvil.
    * REGISTER y GET_REGISTER_DATA: Son métodos que se comenzaron a implementar ya que inicialmente se iba a utilizar pushwoosh. Son métodos que están implementados y funcionan pero no se llaman desde ningún sitio.

# Funcionamiento

Dentro del menú de ámbito en la carpeta _Utilities_ tenemos la transacción _ZPUSH_R_SEND_PUSH_ que nos permite testear el envio de notificaciones push. Es una manera de verificar la configuración y ver como funciona todo el proceso.
