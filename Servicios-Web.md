Servicios Web
=============

Funcionalidades
---------------

### Carga de archivos Excel

Carga los archivos Excel para enviar los datos a la base de datos. Los archvios de Excel son basados en los enviados como ejemplo por el socio formador.

POST: <dirección de host>/<versión>/xlsx/uploadXlsx

```
body: {

multi-part form:

file,\
file2

} usuario, empresa
```

* En caso de ser exitoso regresa un 201. El FrontEnd mostrará un mensaje de "Carga Exitosa"

* En caso de un error en el algoritmo regresa un 500. El FrontEnd mostrará un mensaje de "Sucedió un problema al subir los archivos. Favor de revisar de nuevo sus archivos y de volver a intentarlo".

### Descargar Balance General

Descarga los datos de la base de datos y genera los datos de la Balance General para enviarlos como objeto JSON. También puede enviar archivos PDF.

GET: <dirección de host>/<versión>/reports/generateBalanceSheet

Parámetros: Fecha Inicial, Fecha Final, usuario, empresa, pdf

* En caso de que no existan movimienientos y/o cuentas en la empresa se regresa un 204 y el FrontEnd lo redirige a subir sus archivos de excel

* En caso de ser exitoso y pdf es falso regresa un 200. El FrontEnd mostrará los datos del reporte.

* En caso de ser exitoso y pdf es verdadero regresa un 200. El FrontEnd descargará el pdf.

* En caso de un error en el algoritmo regresa un 500. El FrontEnd mostrará un mensaje de "Sucedió un problema al generar el reporte. Favor de volver a intentarlo".

### Descargar Balanza de Comprobación

Descarga los datos de la base de datos y genera los datos de la Balanza de Comprobación para enviarlos como objeto JSON. También puede enviar archivos PDF.

GET: <dirección de host>/<versión>/reports/generateTrialBalance

Parámetros: Fecha Inicial, Fecha Final, usuario, empresa, pdf

* En caso de que no existan movimienientos y/o cuentas en la empresa se regresa un 204 y el FrontEnd lo redirige a subir sus archivos de excel

* En caso de ser exitoso y pdf es falso regresa un 200. El FrontEnd mostrará los datos del reporte.

* En caso de ser exitoso y pdf es verdadero regresa un 200. El FrontEnd descargará el pdf.

* En caso de un error en el algoritmo regresa un 500. El FrontEnd mostrará un mensaje de "Sucedió un problema al generar el reporte. Favor de volver a intentarlo".

### Descargar Estado de Resultados

Descarga los datos de la base de datos y genera los datos de la Estado de Resultados para enviarlos como objeto JSON. También puede enviar archivos PDF

GET: <dirección de host>/<versión>/reports/generateIncomeStatement.

Parámetros: Fecha Inicial, Fecha Final, usuario, empresa, pdf

* En caso de que no existan movimienientos y/o cuentas en la empresa se regresa un 204 y el FrontEnd lo redirige a subir sus archivos de excel

* En caso de ser exitoso y pdf es falso regresa un 200. El FrontEnd mostrará los datos del reporte.

* En caso de ser exitoso y pdf es verdadero regresa un 200. El FrontEnd descargará el pdf.

* En caso de un error en el algoritmo regresa un 500. El FrontEnd mostrará un mensaje de "Sucedió un problema al generar el reporte. Favor de volver a intentarlo".

### Iniciar sesión

Inicia sesión del usuario ya sea en base a nombre de usuario y contraseña o base a token.

GET: <dirección de host>/<versión>/accounts/logIn

Parámetros: Nombre de usuario, contraseña

* En caso de que la autenticación sea la correcta se regresa un 200 y el token. El FrontEnd lo redirigirá al menú principal y guardará el token en memoria de sesión.

* En caso de que el usuario y/o contraseña sea incorrecta se regresa un 204. El FrontEnd mostrará un mensaje de "Usuario y contraseña incorrecta".

GET: <dirección de host>/<versión>/accounts/logInToken

Parámetros: Token

* En caso de que la autenticación sea correcta se regresa un 200. El FrontEnd lo redirige al menú principal.

* En caso de que la autenticación falle se regresa un 204. El FrontEnd lo redirige a Iniciar Sesión.

### Cerrar sesión

Cierra sesión del usuario.

GET: <dirección de host>/<versión>/accounts/logOff

Parámetros: Token

* Se elimina el token y se regresa un 200. El FrontEnd lo redirige a iniciar sesión.

### Crear usuario

Crea un usuario en base a nombre de usuario y contraseña.

POST: <dirección de host>/<versión>/accounts/register

Parámetros: Usuario, Contraseña, Empresa

* Se guardan los datos en la base de datos y se regresa un 201. El FrontEnd lo redirige al menú principal.