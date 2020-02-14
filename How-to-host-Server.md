[English](#hosting-a-server--english) | [Spanish](#hosting-a-server--spanish) — Please help translate this page into your own language.
# Hosting a Server | English
####

<p align="center">
<a href="https://www.youtube.com/watch?v=POWlKc88qL0">
<img src="https://i.imgur.com/6L8QCav.png" width="300" alt="English"></a>
<br>
<a href="https://www.youtube.com/watch?v=POWlKc88qL0">English - Video tutorial</a></p>

## Method 1: Port Forwarding
1. Open your router settings page, goto step 2 if you do not know how to obtain your routers gateway IP, else, goto step 3. 

2. To get the default gateway IP of your router, open CMD (Windows) or Terminal (Linux), And type ipconfig (ifconfig on linux) 
You should see something like this: <div  align="left"><details><summary>Click to expand</summary><img src="https://i.imgur.com/BXTBAl8.png"> <div align="center">Search for something called 'Default Gateway' and enter it in your browser.</div>
</details></div> 

3. For Broke Protocol, Forward ports 5557 & 5558 on UDP, to your PC's IP, again, this can be found by doing ipconfig | findstr /i "ipv4" (win) or ip addr show | grep inet (linux), If multiple are displayed, it'll probably be the one that most resembles the Router's IP.

4. Start the server by running the Server.bat (win) or ./Start.sh from a terminal cd'd into the server directory.
_The game folder can be found at `Your steam install path\steamapps\common\BROKE PROTOCOL`, **You have to copy everything from there into another folder to host the server!**_

5. To configure server settings, change the included `'Server_info.txt'`, `'Settings.txt'` and `'Whitelist.txt'`
6. Add admins or bans using the included `'Admin_list.txt'` or `'Ban_list.txt'` files respectively
7. To stop the server, Close the console (win) and kill it using task manager or run ./Stop.sh from a terminal cd'd into the server directory.

## Method 2: UPnP Port mapping

_This method should only be used if you do not have access to the router settings page, Also, I'm not sure how this works on Linux, so if anyone with a linux box wants to try, please let me know how that goes._

1. Download UPnP Port Mapper from https://sourceforge.net/projects/upnp-portmapper/files/latest/download
2. Open the program and press Connect
3. Create a Port Mapping Preset
4. Add a description (I use 'Broke Protocol')
5. Leave Remote Host blank
6. Add a Port Range
7. Protocol of UDP, and ports 5557-5558
8. Save the preset, and select it in the preset menu
9. Add the preset by pressing 'Use'
10. Press update to ensure that the ports show up in the Port Mappings area
11. Continue with the 1st method from step 4.

***

# Hosting a Server | Spanish

<p align="center">
<a href="https://www.youtube.com/watch?v=3oDspuCLcT8">
<img src="https://i.imgur.com/HpzZdBA.png" width="300" alt="Spanish"></a>
<br>
<a href="https://www.youtube.com/watch?v=3oDspuCLcT8">EN ESPAÑOL - Video tutorial</a></p>

## Método 1: Reenvío de puertos

1. Abra la página de configuración del enrutador, vaya al paso 2 si no sabe cómo obtener su IP de puerta de enlace de enrutadores, de lo contrario, vaya al paso 3.

2. Para obtener la IP de la puerta de enlace predeterminada de su enrutador, abra CMD (Windows) o Terminal (Linux), y escriba ipconfig Debería ver algo como esto: <div  align="left"><details><summary>Haga clic para ampliar</summary><img src="https://i.imgur.com/BXTBAl8.png"> <div align="center">Busque algo llamado 'Puerta de enlace predeterminada' e ingréselo en su navegador.</div>
</details></div> 

3. Para el protocolo Broke, reenvíe los puertos 5557 y 5558 <ACTUALIZADO COMO 0.66 en UDP, a la IP de su PC, de nuevo, esto se puede encontrar haciendo ipconfig | findstr / i "ipv4" (win) o ip addr show | grep inet (linux), si se muestran múltiples, probablemente sea el que más se parezca a la IP del enrutador.

4. Inicie el servidor ejecutando Server.bat (win) o ./Start.sh desde un cd del terminal en el directorio del servidor. La carpeta del juego se puede encontrar en la ruta de instalación de `\steamapps\common\BROKE PROTOCOL`, se sugiere que el servidor esté en una carpeta diferente.

5. Para configurar los ajustes del servidor, cambie los archivos incluidos `'Server_info.txt'`, `'Settings.txt'` y `'Whitelist.txt'`.


## Method 2: UPnP Port mapping

_Este método solo debe usarse si no tiene acceso a la página de configuración del enrutador. Además, no estoy seguro de cómo funciona esto en Linux, así que si alguien con un linux box quiere probar, por favor, hágame saber cómo funciona._

1. Descargue UPnP Port Mapper desde https://sourceforge.net/projects/upnp-portmapper/files/latest/download 
2. Abra el programa y presione Conectar 
3. Crear un preajuste de mapeo de puertos 
4. Agregue una descripcion (yo uso Broke protocol) 
5. Deje el host remoto en blanco 
6. Agregar un rango de puertos
7. Protocolo de UDP y puertos 5557-5558
8. Guarde el preset y selecciónelo en el menú preestablecido
9. Agregue el preset presionando 'Usar'
10. Presione actualizar para asegurarse de que los puertos aparezcan en el área Asignaciones de puertos
11. Continúe con el primer método desde el paso 4.