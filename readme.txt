PRUEBA TÉCNICA SOFKA – EJERCICIO 2

AUTOMATIZACIÓN DE PRUEBAS API CON POSTMAN

Autor: Walter Emilio Cardona Anchundia

Descripción

Se desarrolló una colección de pruebas API utilizando Postman para validar los servicios expuestos por la plataforma Demoblaze.

Objetivo

Validar el correcto funcionamiento de los servicios de creación de usuario y autenticación mediante peticiones HTTP y validaciones automatizadas de las respuestas.

Herramientas utilizadas

* Postman
* API Demoblaze
* JavaScript (Tests de Postman)

Escenarios implementados

1. Crear usuario

   * Método: POST
   * Endpoint: /signup
   * Validación de código de respuesta HTTP.
   * Validación de creación exitosa del usuario.
   Nota: Para la validación de un usuario existente cambiamos en el body por el usuario creado inicialmente

2. Login correcto (credenciales válidas)

   * Método: POST
   * Endpoint: /login
   * Validación de código de respuesta HTTP.
   * Validación de recepción del token de autenticación.

3. Login incorrecto (credenciales y/o usuario inválidos)

   * Método: POST
   * Endpoint: /login
   * Validación de código de respuesta HTTP.
   * Validación de mensaje de error de credenciales.

Validaciones implementadas

* Verificación de código HTTP 200.
* Verificación de respuesta exitosa.
* Verificación de generación de token para usuarios autenticados.
* Verificación de mensajes para credenciales inválidas.
* Ejecución automática de pruebas mediante scripts de Postman.

Resultado esperado

Los escenarios deben ejecutarse satisfactoriamente, permitiendo la creación de usuarios y la autenticación mediante credenciales válidas, obteniendo un token de acceso como respuesta.

Archivos entregados

* Colección Postman (.json)
* README.txt
* conclusiones.txt
