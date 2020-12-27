This is a list of the necessary software that we are going to install.

## BalenaEtcher.

This first, because, if we are going to start from scratch we have to download and burn the ubuntu image to be able to install it. For this reason it is always very IMPORTANT to have a good tool to burn images, either on disk or on sd memories.

We add the repository:

    echo "deb https://deb.etcher.io stable etcher" | sudo tee /etc/apt/sources.list.d/balena-etcher.list

them the key

    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 379CE192D401AB61

update..

    sudo apt-get update

install

    sudo apt-get install balena-etcher-electron

## ubuntu vrs 16.04. para la base

Although there is a specific image for the robot, not for the base laptop. You could use a virtualized Ubuntu inside w10 or install ubuntu on your machine and there are several ways to virtualize. If you prefer to install the OS directly, we recommend that you download the torrent and download it like this, because personally it gives me more guarantees that it is not corrupt, which has happened to me several times and entering a loop of burning the wrong images, is tremendously exhausting. Balena does the hash check so we would be "safe" and shouldn't skip that step.

## Terminator.

ROS and Terminator go hand in hand. We are going to run many terminal windows at the same time and the basic Ubuntu terminal is not the same as Terminator.

    sudo apt install terminator

## Atom.

    sudo add-apt-repository ppa:webupd8team/atom

    sudo apt-get update

    sudo apt-get install atom

## VisualCode.

    curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg

    sudo install -o root -g root -m 644 packages.microsoft.gpg /usr/share/keyrings/

    sudo sh -c 'echo "deb [arch=amd64 signed-by=/usr/share/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/vscode stable main" > /etc/apt/sources.list.d/vscode.list'

    sudo apt-get install apt-transport-https

    sudo apt-get update

    sudo apt-get install code # or code-insiders

## Arduino.

    sudo aptitude install gcc gcc-avr avrdude avr-libc default-jre libjna-java librxtx-java

Descargamos la version que nos corresponde del IDE de arduino. Por como esta planteada la descarga de la pagina es muy posible que nos guarde la misma en la carpeta de descargas. Lo ideal es ponerla en nuestra carpeta. En mi caso termine descargando la vrs arduino-1.8.9-linux64.tar.xz

    https://www.arduino.cc/en/Main/Software

Una vez terminada la descarga movemos el archivo de descargas a nuestra carpeta y lo descomprimimos.

    tar -xJvf arduino-1.8.9-linux64.tar.xz

    mv arduino-1.8.9/ arduino

    cd arduino

    sudo ./install.sh

### teensy plugin.

    wget https://www.pjrc.com/teensy/td_147/TeensyduinoInstall.linux64

    wget https://www.pjrc.com/teensy/49-teensy.rules

    sudo cp 49-teensy.rules /etc/udev/rules.d/

    chmod +x TeensyduinoInstall.linux64

    ./TeensyduinoInstall.linux64

### Prueba.

Una vez terminado y para ver que tenemos todo OK, vamos a hacer una prueba básica haciendo que parpadee un led. Esto esta pendiente de documentar pero tengo algunas capturas de pantallas que están un poco sucias.

### Observaciones.

No fue nada sencilla la instalación. La mayoría de la información y ajuste lo saque de esta pagina. <https://baheyeldin.com/linux/how-to-install-arduino-ide-and-teensy-on-ubuntu-1604.html>

### platformIO.

Lo vamos a usar para flashear la teensy. Lo podemos hacer desde una laptop o desde la RPi; pero después si o si lo vamos a hacer desde la rpi pues de otra formar seria muy complicado. Por mi experiencia (7/11/2020) cada dos por tres me descajeta el control del potenciómetro de la dirección y tengo que volver a recalibrar. Ese proceso se hace flaseando nuevos parámetros a la teensy y es por esto que es inevitable tener la versión de la RPI, aunque la de la laptop se podría obviar. En el documento original, esto me había quedado mal redactado y debido a la continua necesidad de volver sobre mis errores me di cuenta que lo había documentado mal, principalmente por recostarme en el trabajo de Matt. Esos facilísimo siempre se pagan, así que esta parte es una guia sobre guía de rescate.

A PlatformIO lo instalamos así:

    pip install -U platformio

El archivo de configuracion esta en la RPi en el directorio

    /home/ubuntu/firmware/platformio.ini

y acá podemos ver el que [Matt tiene en el video](https://www.youtube.com/watch?v=kuduS0S3wO0&list=PL1VB67GrqH6z1e1VLwqItZaQCz_Hu5Ccb&index=6)

![alt text][logo]

[logo]: http://i.imgur.com/ZsqOdzP.png "Captura video Matt configuracion platformio.ini"

Entonces..

    $ cd /home/ubuntu/firmware/
    $ sudo nano platformio.ini

y pegamos esto..

    [env:teensy31]
    platform = teensy
    board = teensy31
    framework = arduino
    upload_port = /dev/tractorbase

y queda así..

![Configuración platformio.ini](http://i.imgur.com/rIjIWnJ.png "Configuración platformio.ini")


Para subir el programa main.cpp necesitamos que este en:

    ~/firmware/src/



y despues ejecutamos:

    ~/firmware$ pio run --target upload

pero me apareció este error

![Error pio run](http://i.imgur.com/BHpFgoD.png "Error pio run")

Despues de una busqueda en https://platformio.org/lib/search?query=header:ros.h llegue a esta solucion (creo)

    $ pio lib install "frankjoshua/Rosserial Arduino Library@^0.7.9"

![Solución error pio run 1](http://i.imgur.com/s6cV7NQ.png
 "Solución error pio run 1")

y nuevamente..


     ~/firmware$ pio run --target upload

y ahora si obtenemos este resultado....

![Salida pio run --target upload 1](http://i.imgur.com/SfjvNX4.png "Salida pio run --target upload  1")

![Salida pio run --target upload 2](http://i.imgur.com/ulqRWoy.png "Salida pio run --target upload 2")

![Salida pio run --target upload 3](http://i.imgur.com/ndkWmBE.png "Salida pio run --target upload 3")


## zerotier

    curl -s https://install.zerotier.com | sudo bash

Agregamos nuestra base a la red.

    sudo zerotier-cli join 3efa5cb78aba755f


### Realpath
Sometimes paths get dificult, so..

    sudo apt-get install realpath

### Locate

To find files

    sudo apt-get install locate

    sudo updatedb

rqt_graph pide las siguiente libreria de python

    pip install pydot

    pip install lz4

    pip install lz4


## Time

    sudo apt install ntp sntp
