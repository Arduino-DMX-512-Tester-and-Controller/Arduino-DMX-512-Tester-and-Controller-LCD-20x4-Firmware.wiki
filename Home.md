# **Arduino-DMX-512-Tester-and-Controller**

# **LCD 20x4**

***

Herramienta Open Hardware, para pruebas y control de iluminación de espectáculos a través del protocolo [DMX-512](http://es.wikipedia.org/wiki/Digital_Multiplex), ideal para hacer pruebas rápidas en instalaciones fijas o temporales de iluminación, sin la necesidad de instalar consolas de iluminación, interfaces o computadoras en ambientes al intemperie, hostiles o de difícil acceso.

***

![](https://bytebucket.org/daniel3514/0066-arduino-dmx-512-tester-controller/raw/4defa7c9bac5b5197830ca771d9cdd4b03aa369b/Firmware/v1.9/LCD%20media/Initial.PNG)

* Navegación desde encoder de fácil acceso e intuitivo
* Inserción rápida de valores desde el teclado numérico y encoder
* Función para ubicar luminaria desde el canal seleccionado
* Arranque con universo DMX preseleccionado
* Selección de opciones de memoria al arranque 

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
