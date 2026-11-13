# INFORME INTERNET Y DNS - GRUPO 1

#### INTEGRANTES:

- Vercellone Pedro
- Baravalle Bautista
- Corallo Maximo
- Farah Ignacio
- Tisano Fabrizio.

#### Profesores Nicolás Falco y Teo Reyna.

---

### Índice:

1. [Introducción](#1-introducción)
2. [Objetivo del Informe](#2-objetivo-del-informe)
3. [Marco Teórico](#3-marco-teórico)
   - 3.1. [Internet y funcionamiento de un router](#31-internet-y-funcionamiento-de-un-router)
   - 3.2. [Bluetooth y conexión PAN](#32-bluetooth-y-conexión-pan)
   - 3.3. [DHCP, direcciones IP y puerta de enlace](#33-dhcp-direcciones-ip-y-puerta-de-enlace)
   - 3.4. [Enrutamiento IP y NAT](#34-enrutamiento-ip-y-nat)
   - 3.5. [DNS y punto de acceso WiFi](#35-dns-y-punto-de-acceso-wifi)
4. [Procedimiento](#4-procedimiento)
   - 4.1. [Revisión de la red local y del servidor DHCP](#41-revisión-de-la-red-local-y-del-servidor-dhcp)
   - 4.2. [Activación de Bluetooth y vinculación del iPhone](#42-activación-de-bluetooth-y-vinculación-del-iphone)
   - 4.3. [Conexión a Internet mediante Bluetooth](#43-conexión-a-internet-mediante-bluetooth)
   - 4.4. [Revisión y corrección de las rutas de red](#44-revisión-y-corrección-de-las-rutas-de-red)
   - 4.5. [Activación de reenvío de paquetes y NAT](#45-activación-de-reenvío-de-paquetes-y-nat)
   - 4.6. [Configuración de Windows y pruebas de Internet y DNS](#46-configuración-de-windows-y-pruebas-de-internet-y-dns)
   - 4.7. [Creación y activación del punto de acceso WiFi](#47-creación-y-activación-del-punto-de-acceso-wifi)
   - 4.8. [Problemas encontrados y estado final](#48-problemas-encontrados-y-estado-final)
5. [Comandos utilizados](#5-comandos-utilizados)
6. [Conclusión](#6-conclusión)

---

## Configuración de Internet, enrutamiento y DNS con Raspberry Pi

### Fecha: 6 de noviembre de 2026

### 1. Introducción

En este informe vamos a explicar cómo configuramos nuestra Raspberry Pi para que reciba Internet desde un celular por Bluetooth y lo comparta con las notebooks conectadas a nuestra red LAN. También trabajamos en la configuración de DNS y en la creación de una red WiFi propia, como si la Raspberry funcionara de manera parecida a un router hogareño. Para hacerlo mantuvimos la configuración del servidor DHCP de la entrega anterior, revisamos las interfaces de red y realizamos distintas pruebas para verificar la comunicación.

### 2. Objetivo del Informe

Queremos lograr que nuestra Raspberry Pi, que ya tiene la IP fija `192.168.1.1` y funciona como servidor DHCP, pueda acceder a Internet a través del Bluetooth de un iPhone. Después buscamos que una notebook conectada por Ethernet use esa conexión para navegar, resolviendo nombres de dominio mediante DNS. Finalmente, queremos crear un punto de acceso WiFi llamado `Grupo1_2026` para permitir también conexiones inalámbricas, sin perder el funcionamiento de la red local que ya teníamos.

### 3. Marco Teórico

**3.1. Internet y funcionamiento de un router**

Un router conecta redes diferentes y permite que los paquetes de datos viajen entre ellas. En nuestro trabajo utilizamos la Raspberry como equipo intermediario: una interfaz se conecta a Internet por Bluetooth y otra a los equipos de la LAN por Ethernet. También configuramos una interfaz WiFi para que funcione como punto de acceso inalámbrico.

**3.2. Bluetooth y conexión PAN**

Bluetooth es una tecnología de comunicación inalámbrica de corto alcance. En esta práctica utilizamos un iPhone que comparte sus datos móviles y una conexión de red Bluetooth de tipo PAN (*Personal Area Network*). Al establecerla, en la Raspberry apareció la interfaz `bnep0`, que recibió la IP `172.20.10.2`, mientras que el celular actuó como puerta de enlace con `172.20.10.1`.

**3.3. DHCP, direcciones IP y puerta de enlace**

DHCP permite asignar automáticamente direcciones IP y otros datos de red a los dispositivos. En la LAN de nuestro grupo conservamos el servidor `isc-dhcp-server` funcionando sobre `eth0`. La Raspberry utiliza `192.168.1.1/24` y nuestra notebook recibió `192.168.1.100`. La puerta de enlace o *gateway* indica a qué dispositivo enviar los paquetes destinados a otras redes. Si la puerta de enlace está mal configurada, un equipo puede comunicarse en su LAN pero no salir correctamente a Internet.

**3.4. Enrutamiento IP y NAT**

El enrutamiento IP permite reenviar paquetes entre distintas redes. En Linux se puede habilitar con `net.ipv4.ip_forward=1`. NAT (*Network Address Translation*) permite traducir las direcciones privadas de la LAN cuando los paquetes salen por otra interfaz. En nuestra práctica usamos una regla de `iptables` con `MASQUERADE` para que el tráfico de `192.168.1.0/24` saliera por `bnep0`.

**3.5. DNS y punto de acceso WiFi**

DNS (*Domain Name System*) permite convertir nombres de dominio, como `google.com`, en direcciones IP. Para comprobarlo utilizamos `nslookup` desde Windows. Por otra parte, un punto de acceso WiFi permite que otros dispositivos se conecten de manera inalámbrica a una red. Configuramos la interfaz `wlan0` en modo AP con NetworkManager y creamos el perfil `Grupo1_2026`. Elegimos la red `192.168.2.0/24` para separarla de Ethernet (`192.168.1.0/24`).

---

### 4. Procedimiento

**4.1. Revisión de la red local y del servidor DHCP**

- Primero nos conectamos desde Windows PowerShell a la Raspberry mediante SSH usando el usuario `grupo1-2026`. Desde Ubuntu/WSL no estábamos pudiendo utilizar SSH, por eso hicimos el procedimiento desde PowerShell.
- Revisamos las direcciones IP, los perfiles de NetworkManager, el estado de DHCP y las rutas:

```powershell
ssh grupo1-2026@192.168.1.1
```

```bash
ip -4 addr
nmcli connection show
sudo systemctl status isc-dhcp-server
ip route
```

- Comprobamos que `eth0` tenía `192.168.1.1/24`. El servidor DHCP apareció como `active (running)` y en sus registros se observaban asignaciones a la notebook `compufarah`, incluida la IP `192.168.1.100`.
- También verificamos que el servicio DHCP utilizaba `eth0`, conservando la red de la entrega anterior.

**4.2. Activación de Bluetooth y vinculación del iPhone**

- Al consultar el Bluetooth observamos que el adaptador estaba disponible, pero inicialmente aparecía desactivado o bloqueado por software. Ejecutamos:

```bash
bluetoothctl show
rfkill list
sudo rfkill unblock bluetooth
sudo systemctl start bluetooth
sudo bluetoothctl power on
```

![Desbloqueo de Bluetooth en la Raspberry](imagenes/01_desbloqueo_bluetooth.png)

*Figura 1. Comprobación del bloqueo por software de Bluetooth y ejecución de `rfkill unblock bluetooth`.*

![Servicio y adaptador Bluetooth activados](imagenes/02_encendido_bluetooth.jpeg)

*Figura 2. Inicio del servicio Bluetooth y activación del adaptador con `bluetoothctl power on`.*

- Luego ingresamos a `bluetoothctl` y habilitamos el emparejamiento y la visibilidad de la Raspberry:

```bash
bluetoothctl
agent on
default-agent
pairable on
discoverable on
```

- Desde el iPhone seleccionamos la Raspberry `Grupo1-6toC-2026`, aceptamos el emparejamiento y habilitamos la opción de compartir Internet del celular.

![Preparación de emparejamiento Bluetooth](imagenes/03_emparejamiento_bluetooth.jpeg)

*Figura 3. Registro del agente Bluetooth y activación de las opciones `pairable` y `discoverable`.*

**4.3. Conexión a Internet mediante Bluetooth**

- Consultamos las conexiones y encontramos un perfil ya creado llamado `Iphone de nacho Network`. Antes de activarlo, la conexión Bluetooth aparecía desconectada y la interfaz WiFi también estaba sin conexión:

```bash
nmcli device status
nmcli connection show
```

![Interfaces y conexiones de NetworkManager](imagenes/04_interfaces_y_perfiles.jpeg)

*Figura 4. Revisión de interfaces y perfiles de conexión, incluido `Iphone de nacho Network`.*

- Activamos la conexión de red del iPhone:

```bash
sudo nmcli connection up "Iphone de nacho Network"
```

![Conexión del iPhone activada](imagenes/05_activacion_iphone.jpeg)

*Figura 5. NetworkManager indica que la conexión del iPhone se activó correctamente.*

- Comprobamos que aparecía la interfaz `bnep0`, con la IP `172.20.10.2/28`, y que la puerta de enlace del iPhone era `172.20.10.1`. Para probar Internet directamente por Bluetooth utilizamos:

```bash
ip -4 addr
ip route
ping -I bnep0 -c 4 8.8.8.8
```

![Prueba de Internet por Bluetooth](imagenes/06_ping_bluetooth.jpeg)

*Figura 6. El ping a `8.8.8.8` mediante `bnep0` recibió los 4 paquetes, con 0 % de pérdida.*

**4.4. Revisión y corrección de las rutas de red**

- Detectamos que Ethernet tenía configurada como gateway su propia IP `192.168.1.1`. Eso hacía que la Raspberry priorizara una ruta equivocada en lugar de la salida por Bluetooth:

```bash
nmcli -f ipv4.method,ipv4.addresses,ipv4.gateway,ipv4.never-default connection show netplan-eth0
```

![Gateway configurado en el perfil Ethernet](imagenes/07_gateway_ethernet.jpeg)

*Figura 7. La conexión Ethernet muestra `192.168.1.1` tanto como dirección IP como puerta de enlace.*

- Revisamos Netplan y encontramos la directiva `gateway4: 192.168.1.1` en su archivo de configuración. Realizamos una copia de seguridad y quitamos esa línea:

```bash
sudo netplan get
sudo ls -l /etc/netplan/
sudo grep -Rn "gateway4:" /etc/netplan/ /run/netplan/ 2>/dev/null
sudo cp /etc/netplan/90-NM-75a1216a-9d1a-30cd-8aca-ace5526ec021.yaml /etc/netplan/eth0-respaldo.bak
sudo nano /etc/netplan/90-NM-75a1216a-9d1a-30cd-8aca-ace5526ec021.yaml
sudo netplan generate
sudo netplan get
```

- Durante la aplicación de los cambios con `sudo netplan try --timeout 120` perdimos temporalmente la conexión SSH. Comprobamos directamente en la Raspberry que `eth0` todavía tenía `192.168.1.1/24`, pero los equipos no se comunicaban. Recuperamos Ethernet activando nuevamente su perfil desde la terminal local:

```bash
sudo nmcli device disconnect eth0
sudo nmcli connection up netplan-eth0
```

- Al reactivar Ethernet volvió a aparecer la ruta predeterminada incorrecta. Por eso la eliminamos de la tabla activa, sin reiniciar de nuevo la interfaz:

```bash
sudo ip route del default via 192.168.1.1 dev eth0
ip route
ping -c 4 8.8.8.8
```

- Después de esto, la ruta predeterminada quedó por `172.20.10.1` mediante `bnep0` y el ping a `8.8.8.8` funcionó. La corrección de la ruta en la tabla activa fue temporal; quedó pendiente verificar su persistencia después de un reinicio.

**4.5. Activación de reenvío de paquetes y NAT**

- Para que la Raspberry pudiera enviar los paquetes de la LAN hacia Internet, primero consultamos el estado de `ip_forward`. Estaba en `0`, así que lo habilitamos:

```bash
sysctl net.ipv4.ip_forward
sudo sysctl -w net.ipv4.ip_forward=1
sysctl net.ipv4.ip_forward
```

![Habilitación del reenvío de paquetes](imagenes/08_habilitar_ip_forward.jpeg)

*Figura 8. Cambio de `net.ipv4.ip_forward` de `0` a `1` y comprobación del nuevo valor.*

- Como `iptables` no estaba disponible inicialmente como comando, revisamos su instalación mediante `apt`. Luego agregamos una regla NAT para la red Ethernet:

```bash
sudo apt update
sudo apt install iptables -y
sudo iptables --version
sudo iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o bnep0 -j MASQUERADE
```

![Regla NAT MASQUERADE](imagenes/09_regla_nat.jpeg)

*Figura 9. Incorporación de una regla `MASQUERADE` para que la red `192.168.1.0/24` salga por `bnep0`.*

- Para comprobar la configuración consultamos las reglas NAT y la cadena de reenvío. Esta última tenía la política predeterminada `ACCEPT`:

```bash
sudo iptables -t nat -L POSTROUTING -n -v
sudo iptables -L FORWARD -n -v
```

- Estas modificaciones se realizaron durante la sesión; todavía faltaba hacer persistentes tanto `ip_forward` como las reglas NAT.

**4.6. Configuración de Windows y pruebas de Internet y DNS**

- Para que la notebook utilizara la Raspberry como router, configuramos manualmente el adaptador Ethernet de Windows con los siguientes valores:

| Parámetro | Valor |
|---|---|
| Dirección IP | `192.168.1.100` |
| Máscara | `255.255.255.0` |
| Puerta de enlace | `192.168.1.1` |
| DNS preferido | `8.8.8.8` |
| DNS alternativo | `8.8.4.4` |

![Configuración IPv4 de Windows](imagenes/10_configuracion_windows.jpeg)

*Figura 10. Configuración manual de IPv4 y servidores DNS en el adaptador Ethernet de la notebook.*

- Durante las primeras pruebas teníamos conectado también el WiFi del colegio. Al ejecutar `route print -4` observamos que Windows priorizaba ese WiFi, por tener una métrica menor. Para realizar una prueba válida desconectamos temporalmente el WiFi del colegio, dejando conectado Ethernet a la Raspberry.
- Desde PowerShell realizamos estas verificaciones:

```powershell
route print -4
ping 192.168.1.1
ping 8.8.8.8
nslookup google.com
```

- El ping a la Raspberry recibió 4 de 4 respuestas. El ping a `8.8.8.8` también recibió 4 respuestas sin pérdidas. Finalmente, `nslookup google.com` resolvió el dominio utilizando `dns.google` (`8.8.8.8`) y devolvió direcciones IP. Con esto comprobamos la conexión a Internet y DNS desde la notebook **por Ethernet**, sin depender del WiFi del colegio.

**4.7. Creación y activación del punto de acceso WiFi**

- Primero comprobamos que la interfaz inalámbrica admitiera modo AP:

```bash
iw list | grep -A 12 "Supported interface modes"
```

![Modos inalámbricos soportados](imagenes/11_soporte_modo_ap.jpeg)

*Figura 11. La Raspberry admite el modo `AP`, necesario para crear un punto de acceso WiFi.*

- Creamos un perfil nuevo llamado `Grupo1_2026` con NetworkManager y configuramos la banda de 2,4 GHz:

```bash
sudo nmcli connection add type wifi ifname wlan0 con-name Grupo1_2026 ssid Grupo1_2026
sudo nmcli connection modify Grupo1_2026 802-11-wireless.mode ap 802-11-wireless.band bg
```

![Creación de la red Grupo1_2026](imagenes/12_creacion_red_wifi.jpeg)

*Figura 12. Creación correcta del perfil inalámbrico `Grupo1_2026`.*

- Establecimos la contraseña indicada para la práctica y configuramos el modo `shared`, con IP `192.168.2.1/24`, de modo que los dispositivos inalámbricos utilizaran una subred distinta de Ethernet:

```bash
sudo nmcli connection modify Grupo1_2026 wifi-sec.key-mgmt wpa-psk wifi-sec.psk "contraseña"
sudo nmcli connection modify Grupo1_2026 ipv4.method shared ipv4.addresses 192.168.2.1/24
nmcli -f 802-11-wireless.mode,802-11-wireless.ssid,ipv4.method,ipv4.addresses connection show Grupo1_2026
```

![Contraseña del punto de acceso](imagenes/13_contrasena_wifi.jpeg)

*Figura 13. Configuración de la clave WPA-PSK de la red WiFi.*

- Al intentar activar la red inicialmente apareció el error `802.1X supplicant took too long to authenticate`. Revisamos los registros y encontramos mensajes relacionados con `wpa_supplicant`, `nl80211` y la inicialización del punto de acceso. Verificamos que el sistema era Debian 13 (Trixie) y que `wpa_supplicant` era versión `2.10`.
- Ajustamos la seguridad para utilizar WPA2 con cifrado CCMP y, como prueba de compatibilidad, deshabilitamos PMF en este perfil:

```bash
cat /etc/os-release
sudo journalctl -u NetworkManager -u wpa_supplicant -n 60 --no-pager
wpa_supplicant -v
apt policy wpasupplicant
nmcli -f 802-11-wireless-security.key-mgmt,802-11-wireless-security.pmf,802-11-wireless-security.proto connection show Grupo1_2026
sudo nmcli connection modify Grupo1_2026 wifi-sec.proto rsn wifi-sec.pairwise ccmp wifi-sec.group ccmp
sudo nmcli connection modify Grupo1_2026 wifi-sec.pmf disable
sudo nmcli connection up Grupo1_2026
nmcli device status
```

- Después de estos cambios, NetworkManager indicó que el perfil se activó correctamente y que `wlan0` estaba conectada a `Grupo1_2026`.

![WiFi activado en la Raspberry](imagenes/14_wifi_activado.jpeg)

*Figura 14. Activación correcta de `Grupo1_2026` y comprobación de que `wlan0` aparece conectada.*

- Desde Windows buscamos la red `Grupo1_2026`, que aparecía como red segura. Al seleccionarla, Windows solicitó las credenciales de acceso y ofreció la opción de conectarse mediante contraseña.

![Selección de la red WiFi Grupo1_2026 en Windows](imagenes/15_conexion_wifi_grupo1.jpeg)

*Figura 15. La notebook detecta la red WiFi `Grupo1_2026` y muestra la pantalla de autenticación.*

- Después de ingresar la contraseña, Windows mostró el estado **«Conectada, segura»**, lo que confirma que la notebook logró asociarse al punto de acceso de la Raspberry.

![Notebook conectada a la red WiFi Grupo1_2026](imagenes/16_wifi_grupo1_conectada.jpeg)

*Figura 16. Windows muestra la conexión segura establecida con el punto de acceso `Grupo1_2026`.*

- Esta comprobación confirma la conexión inalámbrica entre la notebook y la Raspberry, pero las capturas no permiten asegurar que Internet y DNS funcionaran a través de esa red WiFi. Esas pruebas quedaron pendientes.
- Deshabilitar PMF sirvió como prueba de compatibilidad, pero reduce algunas protecciones WiFi, por lo que conviene revisar una solución que permita volver a habilitarlo cuando sea posible.

**4.8. Problemas encontrados y estado final**

- **Pérdida de SSH al aplicar Netplan:** la sesión se cortó y temporalmente no hubo comunicación con la Raspberry. Recuperamos el acceso desde la consola local reactivando el perfil `netplan-eth0`.
- **Gateway incorrecto en Ethernet:** la IP `192.168.1.1` figuraba como gateway de la misma interfaz. Quitamos la ruta predeterminada incorrecta de la tabla activa y verificamos que la salida hacia Internet fuera por el iPhone.
- **WiFi del colegio en la notebook:** interfería con la prueba porque Windows lo elegía como salida principal. Lo desconectamos temporalmente para comprobar que Ethernet realmente utilizara la Raspberry.
- **Error de activación del punto de acceso:** el primer intento falló por un problema de inicialización del WiFi en modo AP. Tras ajustar los parámetros de seguridad WPA2, `wlan0` quedó conectada.
- **Estado comprobado:** Internet por Bluetooth en la Raspberry; Internet y DNS desde Windows por Ethernet; punto de acceso WiFi creado, activado y conexión segura establecida desde Windows.
- **Pendiente:** comprobar navegación y DNS de un equipo conectado exclusivamente a `Grupo1_2026`, y dejar persistentes las rutas, el reenvío de paquetes y NAT para después de un reinicio.

---

### 5. Comandos utilizados

**1. Consulta del estado de red y DHCP**

```bash
ip -4 addr
nmcli connection show
nmcli device status
sudo systemctl status isc-dhcp-server
ip route
```

- `ip -4 addr`: muestra las direcciones IPv4 de las interfaces.
- `nmcli`: consulta y administra las conexiones de NetworkManager.
- `systemctl status`: muestra si el servidor DHCP está activo.
- `ip route`: muestra la tabla de rutas, incluida la salida predeterminada.

**2. Habilitación y emparejamiento Bluetooth**

```bash
rfkill list
sudo rfkill unblock bluetooth
sudo systemctl start bluetooth
sudo bluetoothctl power on
bluetoothctl
agent on
default-agent
pairable on
discoverable on
```

- `rfkill`: consulta y quita bloqueos por software de los dispositivos inalámbricos.
- `bluetoothctl`: administra el adaptador y el emparejamiento Bluetooth.
- `agent`, `pairable` y `discoverable`: habilitan la vinculación con el celular.

**3. Conexión del iPhone y prueba de Internet**

```bash
sudo nmcli connection up "Iphone de nacho Network"
ip -4 addr
ip route
ping -I bnep0 -c 4 8.8.8.8
```

- `connection up`: activa el perfil de red Bluetooth guardado.
- `bnep0`: interfaz de red creada para la conexión Bluetooth.
- `ping -I`: obliga a realizar la prueba a través de una interfaz concreta.

**4. Corrección y recuperación de las rutas**

```bash
sudo netplan get
sudo netplan generate
sudo nmcli connection up netplan-eth0
sudo ip route del default via 192.168.1.1 dev eth0
ip route
```

- `netplan get`: muestra la configuración declarada de la red.
- `netplan generate`: genera la configuración sin aplicarla a las interfaces.
- `nmcli connection up`: vuelve a activar la conexión Ethernet.
- `ip route del`: elimina una ruta de la tabla activa; en este caso se utilizó para quitar la salida incorrecta.

**5. Reenvío de paquetes y configuración NAT**

```bash
sysctl net.ipv4.ip_forward
sudo sysctl -w net.ipv4.ip_forward=1
sudo apt update
sudo apt install iptables -y
sudo iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o bnep0 -j MASQUERADE
sudo iptables -t nat -L POSTROUTING -n -v
sudo iptables -L FORWARD -n -v
```

- `sysctl`: consulta y modifica parámetros del kernel Linux.
- `ip_forward=1`: permite reenviar paquetes entre redes.
- `iptables`: configura reglas de filtrado y NAT.
- `POSTROUTING` y `MASQUERADE`: traducen las direcciones de los paquetes antes de salir por Bluetooth.
- `FORWARD`: cadena que controla el tráfico reenviado.

**6. Pruebas desde Windows**

```powershell
ipconfig
route print -4
ping 192.168.1.1
ping 8.8.8.8
nslookup google.com
```

- `ipconfig`: muestra las IP y los datos de red de Windows.
- `route print -4`: permite comprobar qué conexión prioriza Windows.
- `ping`: verifica conectividad con la Raspberry y con Internet.
- `nslookup`: comprueba la resolución de nombres mediante DNS.

**7. Creación de la red WiFi**

```bash
iw list | grep -A 12 "Supported interface modes"
sudo nmcli connection add type wifi ifname wlan0 con-name Grupo1_2026 ssid Grupo1_2026
sudo nmcli connection modify Grupo1_2026 802-11-wireless.mode ap 802-11-wireless.band bg
sudo nmcli connection modify Grupo1_2026 wifi-sec.key-mgmt wpa-psk wifi-sec.psk "contraseña"
sudo nmcli connection modify Grupo1_2026 ipv4.method shared ipv4.addresses 192.168.2.1/24
sudo nmcli connection up Grupo1_2026
nmcli device status
```

- `iw list`: muestra los modos compatibles del adaptador, incluido `AP`.
- `connection add`: crea el perfil de conexión WiFi.
- `mode ap`: establece el modo punto de acceso.
- `ipv4.method shared`: configura el uso compartido de la red y el servicio de direcciones para los clientes WiFi.

**8. Diagnóstico y ajuste del punto de acceso**

```bash
sudo journalctl -u NetworkManager -u wpa_supplicant -n 60 --no-pager
wpa_supplicant -v
apt policy wpasupplicant
sudo nmcli connection modify Grupo1_2026 wifi-sec.proto rsn wifi-sec.pairwise ccmp wifi-sec.group ccmp
sudo nmcli connection modify Grupo1_2026 wifi-sec.pmf disable
sudo nmcli connection up Grupo1_2026
```

- `journalctl`: consulta los registros de NetworkManager y `wpa_supplicant`.
- `wpa_supplicant -v`: muestra la versión instalada.
- `apt policy`: informa la versión del paquete disponible y la instalada.
- `rsn` y `ccmp`: especifican WPA2 con cifrado CCMP.
- `pmf disable`: desactiva la protección de tramas de administración para una prueba de compatibilidad, con una reducción de seguridad.

---

### 6. Conclusión

En este trabajo práctico logramos que nuestra Raspberry Pi recibiera Internet por Bluetooth desde un iPhone y lo compartiera con una notebook conectada por Ethernet. Para hacerlo comprobamos que el servidor DHCP siguiera activo, revisamos las puertas de enlace, habilitamos el reenvío de paquetes y configuramos NAT. Las pruebas realizadas desde Windows, con el WiFi del colegio desconectado, confirmaron que podíamos acceder a Internet y resolver nombres de dominio con DNS.

También creamos el punto de acceso WiFi `Grupo1_2026`. Tuvimos un problema al activarlo porque `wpa_supplicant` no podía inicializar correctamente la interfaz, pero después de revisar los registros y ajustar la configuración WPA2 logramos que la red quedara activa. Finalmente, desde Windows encontramos la red, ingresamos la contraseña y confirmamos el estado «Conectada, segura». Esto demuestra que logramos establecer una conexión inalámbrica con la Raspberry, aunque quedó pendiente comprobar la navegación y la resolución DNS a través de WiFi, además de hacer permanentes los cambios de enrutamiento y NAT. Esta entrega nos permitió entender mejor cómo funciona una Raspberry como router y cómo diagnosticar problemas de conectividad entre distintas interfaces de red.
