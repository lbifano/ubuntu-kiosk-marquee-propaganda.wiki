# Creación de un WEB kiosk para propagandas con Ubuntu Server 14.04, apache y php.

**1. Instalación del sistema operativo**

[Descargar Ubuntu Server 14.04 64 bits](http://releases.ubuntu.com/14.04/ubuntu-14.04.3-server-amd64.iso)

Durante la instalacion, cuando nos da a elegir, seleccionamos **OpenSSH** y **LAMP** para instalar.

Instalar entorno grafico y browser

`sudo apt update`

`sudo apt install --no-install-recommends xorg openbox chromium-browser unclutter`

para que el usuario pueda usar pulseaudio, debe estar en el grupo audio

`sudo usermod -a -G audio $USER`

**2. Cargar el browser al inicio**

`sudoedit /opt/kiosk.sh`

    #!/bin/bash

    xset -dpms
    xset s off
    openbox-session &
    start-pulseaudio-x11
    unclutter -idle 0.01 -root
    while true; do
      rm -rf ~/.{config,cache}/chromium-browser/
      chromium-browser --kiosk --no-first-run  'http://localhost/propaganda'
    done

Le damos permiso de ejecución

`sudo chmod +x /opt/kiosk.sh`

Ahora creamos el script para que se ejecute en startup

`sudoedit /etc/init/kiosk.conf`

    start on (filesystem and stopped udevtrigger)
    stop on runlevel [06]

    console output
    emits starting-x

    respawn

    exec sudo -u user startx /etc/X11/Xsession /opt/kiosk.sh --

user es tu usuario, el mismo que $USER

Damos permisos para poder ejecutar el entorno grafico

`sudo dpkg-reconfigure x11-common`

elegimos "cualquiera"

Luego iniciamos el servicio con `sudo start kiosk` o reiniciando.

Limpiamos el arranque configurando el GRUB

`sudoedit /etc/default/grub`

    GRUB_DEFAULT=0
    GRUB_HIDDEN_TIMEOUT=0
    GRUB_HIDDEN_TIMEOUT_QUIET=true
    GRUB_TIMEOUT=0
    GRUB_DISTRIBUTOR=`lsb_release -i -s 2> /dev/null || echo Debian`
    GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
    GRUB_CMDLINE_LINUX=""

Luego `sudoedit /etc/default/grub` y reiniciar

**3. Instalacion del slider de propaganda**

Creamos un directorio propaganda

`mkdir /var/www/html/propaganda`

Copiamos por sftp los archivos del repositorio github a el directorio creado

