# **Arduino-DMX-512-Tester-and-Controller**

# **LCD - 20x4**

***

Herramienta Open Hardware, para pruebas y control de iluminación de espectáculos a través del protocolo [DMX-512](http://es.wikipedia.org/wiki/Digital_Multiplex), ideal para hacer pruebas rápidas en instalaciones fijas o temporales de iluminación, sin la necesidad de instalar consolas de iluminación, interfaces o computadoras en ambientes al intemperie, hostiles o de difícil acceso.

***

## **Versión actual**

![follows](https://img.shields.io/github/followers/Arduino-DMX-512-Tester-and-Controller?style=social)


**Hardware**

![size](https://img.shields.io/github/repo-size/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Firmware)
![GitHub_downloads](https://img.shields.io/github/downloads/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware/total)

[![version](https://img.shields.io/badge/version-2.2_release-brightgreen.svg)](CHANGELOG.md)
[![license](https://img.shields.io/badge/licence-GNU_GPL_v3.0-blue)](https://github.com/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Firmware/blob/master/LICENCE.md)

![GitHub issues](https://img.shields.io/github/issues/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Firmware)

![GitHub forks](https://img.shields.io/github/forks/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware?style=social)
![GitHub stars](https://img.shields.io/github/stars/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware?style=social)

**Firmware**

![size](https://img.shields.io/github/repo-size/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Firmware)
![GitHub_downloads](https://img.shields.io/github/downloads/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Firmware/total)

[![version](https://img.shields.io/badge/version-0.8_release-brightgreen.svg)](CHANGELOG.md)
[![license](https://img.shields.io/badge/licence-OSHW%20v1.0-blue)](https://github.com/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware/blob/master/LICENCE.md)

![GitHub issues](https://img.shields.io/github/issues/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware)

![GitHub forks](https://img.shields.io/github/forks/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Firmware?style=social)
![GitHub stars](https://img.shields.io/github/stars/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Firmware?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Firmware?style=social)

***

## **Basado en:**

- [Arduino Mega 2560 Rev-3](http://www.arduino.cc/en/Main/ArduinoBoardMega2560)
- [Librería Arduino cuatro universos DMX v0.3 - Deskontrol](http://www.deskontrol.net/blog/libreria-arduino-cuatro-universos-dmx/)
- [Libreria LCD v1.2.1 - Francisco Malpartida](https://bitbucket.org/fmalpartida/new-liquidcrystal/wiki/Home)
- [Simulación en Proteus de Arduino - Microcontrolandos](http://microcontrolandos.blogspot.mx/2012/12/arduino-componentes-para-o-proteus.html)
- [Encoder](http://www.robodosis.net/2013/01/encoder-rotativo-mecanico-con-pic16f877a_2.html)

***

## **Caracteristicas**

**Firmware**
- Navegación desde encoder, intuitivo y de fácil acceso
- Inserción rápida de valores desde el teclado numérico y encoder
- Función para ubicar luminaria desde el canal seleccionado
- Arranque con universo DMX preseleccionado
- Selección de opciones de memoria al arranque
- Acceso rápido a opciones de memoria
- Función de Black Out desde el menú Memory Options
- 4 modos de control DMX:
    - Unitary
    - Matrix
    - Multiply
    - Chaser
    - Config
- Control de contraste de LCD desde desde el menu Config
- Acceso rápido desde el teclado al LCD back light

**Hardware**
- Esquemático, PCB y simulador en Proteus v8.0 SP1
- Simulación en Proteus v7.7 SP2 y v8.0 SP1
- LCD de 4x20 con backlight y contraste controlado por software
- Alimentación desde USB, baterías o fuente de alimentación externa
- Encoder para navegacion entre menu
- Teclado numérico 4x4
- Interruptor de on/off
- Salida DMX desde bornera, XLR de 3 pin y XLR de 5 pin
- Leds de estado de salida DMX
- Aclarar que para este proyecto se utilizó un Arduino Mega hecho en China
- Regulador para fuente externa, el arduino se calienta
- Bornera para salida de fuente regulada de 5V para uso general
- Led para salida de fuente regulada
- Botón de reset
- Opto acoplado a salida de dmx
- Convertidor de DC/DC para aislamiento de DMX
- SW de palanca para invertir polaridad de salida de DMX
- Jumper default eeprom
- Driver para luz led como lampara
- SW para Key Light
- SW para Ext Light
- Espaciadores para fijación
- Leyendas de conexión

***

## **Instalación de librerías DMX**

- Instalar Arduino IDE v1.0.6 (carpeta .../Software/) (Windows 10 64 bits, ok!)

- Instalar la librería del encoder:
  - Menú Sketch, Importar librería, Add Library
  - Seleccionar el archivo Encoder.zip (carpeta .../Firmware/Documentacion/Librerias/)
  - Abrir
  - Mensaje: Library added to you libraries

- Instalar la librería del LCD:
  - Menú Sketch, Importar librería, Add Library
  - Seleccionar el archivo LiquidCrystal_V1.2.1.zip (carpeta .../Firmware/Documentacion/Librerias/)
  - Abrir
  - Mensaje: Library added to you libraries

- Instalar la librería del DMX:
  - Copiar la carpeta DMX desde .../Firmware/Documentacion/Librerias/DMX/Dmx/
  - Pegarla en la carpeta de .../Arduino/libraries/ el los archivos de programa (para el caso de Windows 10 64 bits, C:\Program Files (x86)\Arduino\libraries)
  - Reiniciar Arduino IDE
  - Revisar el menú Sketch, Importar librería..., Dmx

- Cargando el Firmware:
  - Seleccionar el firmware que vamos a cargar
  - Lo abrimos desde Arduino IDE
  - Menú Herramientas, Tarjeta, Arduino Mega 2560 or Mega ADK
  - Conectar el Arduino Mega al PC
  - Verificar que Windows lo dé de alta correctamente:
    - Panel de control\Sistema y seguridad\Sistema
    - Administrador de dispositivos
    - Puertos (COM y LPT)
      - Arduino Mega 2560 (COMx)
  - En Arduino IDE seleccionamos nuestro Arduino Mega:
    - Menú Herramientas, Puerto Serial, COMx
  - Clic en el icono Cargar...
  - Salen estos errores:
    - avrdude: stk500v2_recv(): checksum error
    - avrdude: stk500v2_recv(): checksum error
    - avrdude: stk500v2_recv(): checksum error
    - avrdude: stk500v2_recv(): checksum error
    - avrdude: stk500v2_recv(): checksum error
    - avrdude: stk500v2_recv(): checksum error
    - avrdude: verification error, first mismatch at byte 0x0b60 0x50 != 0xd7
    - avrdude: verification error; content mismatch

***





![](https://bytebucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/raw/4defa7c9bac5b5197830ca771d9cdd4b03aa369b/Firmware/v1.9/LCD%20media/Memory.PNG)

* Menú para seleccionar modos de control, configuraciones y herramientas

![](https://bytebucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/raw/4defa7c9bac5b5197830ca771d9cdd4b03aa369b/Firmware/v1.9/LCD%20media/Options.PNG)

* Control DMX Unitary, permite seleccionar 8 canales específicos ademas de mostrar el valor actual

![](https://bytebucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/raw/4defa7c9bac5b5197830ca771d9cdd4b03aa369b/Firmware/v1.9/LCD%20media/Control%20Unitary.PNG)

* Control DMX Matrix, muestra una matriz de 3 x 5 con los valores de los canales mostrados, canal inicial y final seleccionable

![](https://bytebucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/raw/4defa7c9bac5b5197830ca771d9cdd4b03aa369b/Firmware/v1.9/LCD%20media/Control%20Matrix.PNG)

* Control DMX Chaser, permite secuenciar canales de forma automática, el canal inicial, canal final y tiempo son seleccionables, permite secuenciar canales manualmente desde el encoder

![](https://bytebucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/raw/4defa7c9bac5b5197830ca771d9cdd4b03aa369b/Firmware/v1.9/LCD%20media/Control%20Chaser.PNG)

* Control DMX Secuencer, permite secuenciar entre los universos guardados en la memoria EEPROM con un tiempo seleccionado

![](https://bytebucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/raw/4defa7c9bac5b5197830ca771d9cdd4b03aa369b/Firmware/v1.9/LCD%20media/Control%20Secuencer.PNG)

* Control DMX Multiply, permite llenar valores multiplicando los canales seleccionados

![](https://bytebucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/raw/4defa7c9bac5b5197830ca771d9cdd4b03aa369b/Firmware/v1.9/LCD%20media/Control%20Multiply.PNG)

* Convert, permite convertir entre números decimales y binarios que representan los sistemas con dip switch

![](https://bytebucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/raw/4defa7c9bac5b5197830ca771d9cdd4b03aa369b/Firmware/v1.9/LCD%20media/Convert.PNG)

* Memory, opciones de memoria EEPROM y RAM, accesible desde cualquier control

![](https://bytebucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/raw/4defa7c9bac5b5197830ca771d9cdd4b03aa369b/Firmware/v1.9/LCD%20media/Memory.PNG)

* 8 Bancos de memoria para almacenar, cargar y borrar los valores actuales, accesible desde el menú Memory

![](https://bytebucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/raw/4defa7c9bac5b5197830ca771d9cdd4b03aa369b/Firmware/v1.9/LCD%20media/Memory%20Bank.PNG)

* Config, permite asignar el valor del Backlight, Key Light, Contraste y Bank Init

![](https://bytebucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/raw/4defa7c9bac5b5197830ca771d9cdd4b03aa369b/Firmware/v1.9/LCD%20media/Config.PNG)

* Teclado numérico

![](https://bytebucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/raw/cdd1ea9cf83156f54df027771b8760062fbd21f9/Hardware/Documentacion/Componentes/Teclado/Teclado.JPG)

* Navegación

![](https://bytebucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/raw/4d43ea186890dffb1188fff753cafb06825671e9/Firmware/v1.9/User%20Case%20Diagram/Firm%20v19%20-%20User%20Case%20Diagram%20-%20previo.PNG)

[version en PDF](https://bitbucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/src/4d43ea186890dffb1188fff753cafb06825671e9/Firmware/v1.9/User%20Case%20Diagram/Firm%20v19%20-%20User%20Case%20Diagram.pdf)

* Compilado en [Arduino IDE v1.0.6](http://www.arduino.cc/en/Main/OldSoftwareReleases)
* Librería Arduino cuatro universos DMX v0.3 - [Deskontrol.net](http://www.deskontrol.net/blog/libreria-arduino-cuatro-universos-dmx/)
* Libreria LCD v1.2.1 - [Francisco Malpartida](https://bitbucket.org/fmalpartida/new-liquidcrystal/wiki/Home)

** Versiones de Firmware documentadas: **

- [v1.9](https://bitbucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/src/cffb0198f1962061b89a75b293555887bfbcc85e/Firmware/v1.9/?at=master)
- [v0.6](https://bitbucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/src/cffb0198f1962061b89a75b293555887bfbcc85e/Firmware/v0.6/?at=master)

***

### ** [Hardware v0.4](https://bitbucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/src/2eeeb2e56812ff3a4889d116e8094a5c8ca93d9a/Hardware/?at=master) **

- Compatible con Firmware v0.9 - v1.3
- LCD de 4x20 con backlight y contraste controlado por software
- Alimentación desde USB, baterías o fuente de alimentación externa
- Teclado de navegación
- Teclado numérico 4x4
- Potenciometro para control analogo
- Interruptor de on/off (no aplica en alimentación por USB)
- Salida DMX desde bornera, XLR de 3 pin y XLR de 5 pin
- Leds de estado de salida DMX
- Esquemático y PCB en Proteus v8.0 SP1





***

## **Licenciamiento:**

![](https://raw.githubusercontent.com/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware/master/Social/Logos/oshw.png)

[Open Source Hardware (OSHW) v1.0](https://github.com/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware/blob/master/LICENCE.md)

***

## **Autor:**

- Daniel Becerril
- Copyright (C) 2015

[![Email](https://raw.githubusercontent.com/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware/master/Social/Logos/email%2050x50.jpg)](mailto:daniel3514@gmail.com)
[![Facebook](https://raw.githubusercontent.com/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware/master/Social/Logos/Facebook%2050x50.png)](https://www.facebook.com/daniel.3514)
[![Facebook](https://raw.githubusercontent.com/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware/master/Social/Logos/Facebook%20Pages%2050x50.jpg)](https://www.facebook.com/ArduinoDMX512TesterController)
[![Twitter](https://raw.githubusercontent.com/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware/master/Social/Logos/Twitter%2050x50.png)](https://twitter.com/daniel3514)
[![Instructables](https://raw.githubusercontent.com/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware/master/Social/Logos/Instructables%2050x50.jpg)](http://www.instructables.com/id/Arduino-DMX-512-Tester-and-Controller/)
[![Hack a Day](https://raw.githubusercontent.com/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware/master/Social/Logos/hackaday%2050x50.jpg)](https://hackaday.io/project/5342-arduino-dmx-512-tester-and-controller)
[![Youtube](https://raw.githubusercontent.com/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware/master/Social/Logos/Youtube%2050x50.png)](https://www.youtube.com/watch?v=TxBHMpAWDSY)
[![Tech Inside](https://raw.githubusercontent.com/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware/master/Social/Logos/techinside%2045x45.png)](https://techinsideblog.wordpress.com/)
[![GitHub](https://raw.githubusercontent.com/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware/master/Social/Logos/github%2050x50.png)](https://github.com/Arduino-DMX-512-Tester-and-Controller)
[![Hackster](https://raw.githubusercontent.com/Arduino-DMX-512-Tester-and-Controller/Arduino-DMX-512-Tester-and-Controller-LCD-20x4-Hardware/master/Social/Logos/hackster%2050x50.png)](https://www.hackster.io/daniel3514/arduino-dmx-512-tester-controller-977c89)

***

