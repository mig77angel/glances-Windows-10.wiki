# Glances para Windows 10
## 1. Instalacion de Python
Glances realmente 
Primero tenemos que instalar Python en el sistema si no lo tenemos instalado ya, vamos a la pagina https://www.python.org/ y nos descargamos el instalador, voy a usar la ultima versión disponible, que en este momento es la [3.6.5](https://www.python.org/ftp/python/3.6.5/python-3.6.5.exe), realmente no se si funcionará con alguna otra versión de Python, como la 2.7, seguro que en su [documentación](https://glances.readthedocs.io/en/latest/index.html) esta todo explicado.

Despues de instalarlo hay que reiniciar el sistema.
## 2. Instalacion de Glances
Despues de tener el ordenador reiniciado nos vamos a la ruta C:\Users\<USER>\AppData\Local\Programs\Python\Python36-32, si no está en esa ruta haced una búsqueda en el disco C del archivo "python.exe", cuando lo tengais localizado hay que copiar la ruta en la que está.
Abrimos una consola, escribiendo "cmd" en la busqueda de windows te aparece como "Símbolo del sistema" y te aparece la ruta del usuario actual, escribimos "cd.." y le damos a intro, repetimos y ya estamos en la ruta "C:\", ahora escribimos "cd C:\Users\<USER>\AppData\Local\Programs\Python\Python36-32" y estaremos en la ruta donde esta "python.exe" que deberia ser: "C:\Users\<USER>\AppData\Local\Programs\Python\Python36-32", si no es exactamente igual no pasa nada, ya que cambia según que versión de Windows uses

ejecutamos

`python.exe -m pip install glances`

instalamos las librerias

`python.exe -m pip install glances[action,browser,cloud,cpuinfo,chart,docker,export,folders,gpu,ip,raid,snmp,web,wifi]`

se pueden personalizar las librerias que quieres utilizar, por ejemplo la de "docker" si no vas a utilizarla puedes quitarla.

## 3. Instalacion de psutil
Abrimos la ruta

ejecutamos

`python.exe -m pip install psutil`

ahora tenemos que hacer que cuando se inicie el sistema se inicie junto a el Glances, ya que si no tendríamos que hacerlo manualmente, hay que localizar el archivo "glances.exe", podemos hacer como antes para localizar el "python.exe" y buscar en el disco C, solo tenemos que crear un acceso directo a ese ejecutable en la carpeta de inicio de Windows

C:\ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp

ejecutamos el archivo y nos genera un servidor web con los datos que muestra en mi caso en el puerto 61209

`glances.exe`

abrimos el navegador de internet y escribimos 127.0.0.1:61209 y ya podemos ver los datos que nos muestra de nuestro sistema

entrando en la direccion del servidor http://IP:PUERTO/api/2/all vemos todos los datos que nos ofrece el servidor