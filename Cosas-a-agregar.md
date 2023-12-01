# Velocidad de envío de datos. 
HuskyLens puede variar dependiendo de varios factores, como la complejidad de la escena, la cantidad de objetos a detectar, la iluminación, entre otros para detectar un objeto. A pesar de esto hace una lectura cada 10ms para percibir si aparece un objeto en la pantalla lo más rápido posible.

```
class HuskyLensCamera:
    def __init__(self, port = 0, baudrate = 9600, debug=True):
        self.checkOnceAgain=True
        self.DEBUG=debug
        self.unprocessed_data=b''
        self.baudrate = baudrate
        self.reads_per_ms = 10

        if type(port) == str:
            self.uart = eval("hub.port."+port)
        else:
            self.uart = port
        self.uart.mode(1)
        sleep_ms(300)
        self.uart.baud(baudrate)
        sleep_ms(200)
        self.lastCmdSent = ""
        self.flush()
        self.knock()
```

## Explicación 

* `self.reads_per_ms = 10` - **Puedes cambiar este valor para intentar que sea mucho más inmediato la detección, pero esto puede afectar los FPS.**

* `baudrate = 9600` - **Existen otras opciones como la de 115000 o 1000000, pero esto puede tener un par de problemas.**

### Clasificación Baudrate

* `9600` - **Resulta ser una velocidad de 9600 bits por segundo, que es la opción más lenta a comparación de las otras, de lo que investigue profesionales no recomiendan utilizarla para el reconocimiento de objetos, etc.**

* `115200` - **Velocidad de 115200 bits por segundo, es una de la más equilibradas, ya que permite un rendimiento eficiente en la detección de objetos.**

* `1000000` - **Es una de la más rápidas porque tiene una velocidad de 1000000 (1mbps), permite enviar una gran cantidad de datos a alta velocidad, pero puede tener ciertos problemas a la hora de recibir los datos.**

### Problemas con esto
Para poder cambiar los baudrates por segundo debemos configurar propiamente toda la configuración de la HuskyLens. No basta con modificar los parametros sino hay que cambiar todo el protocolo para poder hacerlo funcionar. 
            
        **Nuevo Protocolo:**






* Como detectar la distancia de un objeto para diferenciar cual está más cerca.

* ¿Cuál es el protocolo de comunicación que usa? (Protocolo de HuskyLens-Arduino)

* Ventajas y desventajas.

* Velocidad de recibimiento y envió de datos indexados.

* Ordenar la wiki del GitHub.

* Enfocar las funciones a los trabajos que haríamos en la WRO.

* Trabajar el reconocimiento de objetos mediante la tarjeta microSD, que puede incluir hasta 1000 de fotos para detectar algún objeto de forma correcta.

* Investigar sobre el consumo de energia de esta camara. Si se puede apagar las luces del frente o apagar la pantalla para ahorrar energia.

* Apartado explicando con nuestras propias palabras en que nos ayudarían en las competiciones generales de robótica.

* Comparación frente a las otras visiones artificiales como OpenCV o Yolo.
