Para la conexion con la API

Repo de la gema: https://github.com/raysrashmi/ruby-stackoverflow

1._Instalamos la gem stackoverflow
2._Creamos una cuenta en www.stackapps.com
3._Generamos el access_token, fue necesario ingresar los siguientes campos a la URL
-client_id=5201 
-redirect_uri=https://stackexchange.com/oauth/login_success
-scope=read_inbox
-key (En la documentacion oficial no especifica que agregemos esta variable, pero es necesaria; el valor de key es igual al campo key de la aplicacion, tambien funciona con el valor del campo client_secret)

Ejemplo:
URL: https://stackexchange.com/oauth/dialog
client_id=5201&redirect_uri=https://stackexchange.com/oauth/login_success&scope=read_inbox&key=pbmcPze9CdA2*tifG4u5aQ((

NOTA:
***Para obtener el access_token fue necesario agregar el campo key en la URL (Esta info no viene en la documentacion oficial)
