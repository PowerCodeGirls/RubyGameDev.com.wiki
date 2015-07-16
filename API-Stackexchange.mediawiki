###Conexion con la API

Repo de la gema: https://github.com/raysrashmi/ruby-stackoverflow

-Instalamos la gem stackoverflow

-Creamos una cuenta en www.stackapps.com

-Autentificamos la aplicacion para obtener el access_token que nos pide la gema.
https://api.stackexchange.com/docs/authentication

-Para autentificarse fue necesario ingresar una variable extra: key.
Estas fueron las variables que ingresamos en nuestra URL.

-client_id=5201 
-redirect_uri=https://stackexchange.com/oauth/login_success
-scope=read_inbox
-key (En la documentacion no especifica que agregemos esta variable, pero es necesaria; el valor de key es igual al campo key de la aplicacion, tambien funciona con el valor del campo client_secret)

Ejemplo:
URL: https://stackexchange.com/oauth/dialog
client_id=5201&redirect_uri=https://stackexchange.com/oauth/login_success&scope=read_inbox&key=pbmcPze9CdA2*tifG4u5aQ((

Al enviar la URL anterior, se obtiene en la misma URL las variable access_token y expires.

###NOTA:
***Para obtener el access_token fue necesario agregar el campo key en la URL (Esta info no viene en la documentacion oficial)

Una vez instalada la gema y haber obtenido el access_token. Corremos el siguiente comando en la terminal.

$ rails generate ruby_stackoverflow --client_key=<key> --access_token=<access token>