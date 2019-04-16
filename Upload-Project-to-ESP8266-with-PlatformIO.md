First off all you have to Download
1. Download and install official GitHub's [Atom text editor](https://atom.io/), PlatformIO IDE is built on top of it,
2. Open Atom Package Manager
3. Search for official platformio-ide package
![](https://github.com/Techserv-krY/EnOcean_ESP8266_Gateway/blob/master/Pictures/platformio-ide-atom-pkg-installer.e4d67a6d.png)
4. Install PlatformIO IDE.
5. Download https://github.com/Techserv-krY/EnOcean_ESP8266_Gateway/tree/master/Gateway/GatewayWithOTAnWifiManager
6. Open Project -> Folder of GatewayWithOTAnWifiManager
7. Build Project
8. Upload Project
![](https://github.com/Techserv-krY/EnOcean_ESP8266_Gateway/blob/master/Pictures/ide-atom-process-project.png)

After the first Upload, to use OTA open platformio.ini and change 
1. [platformio]
env_default=myota
src_dir=./

2. [env:myota]
platform=espressif8266
board=esp01_1m
framework=arduino
lib_ignore = ESP32WebServer
lib_deps = ${common.lib_deps}
upload_protocol = espota
upload_port = **172.20.10.5**
; each flag in a new line
upload_flags =
--auth=**yourpassword**   <---- the password you have configured on the WebDashboard for OTA