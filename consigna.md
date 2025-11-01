- Materia: **Practicas Profesionalizantes I** 
- Profesor: **Federico Beron**
- Alumno: **Franco Torrico**

# Script Variables de entorno

- Crear variables temporales:
En Linux crear una variable APP_MODE=development y mostrarla con echo.
En Windows (PowerShell) hacer lo mismo con $env:APP_MODE = “development”.
Verificar que la variable se pierda al cerrar la terminal.


- Persistir una variable:
Configurar una variable DB_USER para que quede disponible cada vez que se abra la terminal (editar .bashrc o el perfil de PowerShell).
Comprobar que funciona abriendo una nueva terminal.


- Usar variables en scripts:
Crear un script llamado run_app.sh (o .ps1) que imprima un mensaje con el valor de APP_MODE y DB_USER.
Si alguna variable no existe, mostrar un mensaje de advertencia.


- Leer variables desde un archivo .env:
Crear un archivo .env con tres variables (PORT, HOST, LOG_LEVEL).
Escribir un pequeño script que las cargue y las imprima.
En bash se puede usar “source .env” y en PowerShell “Get-Content”.


- Simular un entorno de producción:
Cambiar las variables del .env para representar un entorno de producción.
Mostrar cómo el mismo script se comporta distinto según el entorno (development o production).