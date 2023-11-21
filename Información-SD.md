# Guardar fotos en la tarjeta micro SD
Esta cámara cuenta con un espacio para insertar una tarjeta microSD, esta nos permite que podamos guardar screenshots que contengan texto o fotos para que sea más estable a la hora de detectar cosas.

**Los 7 algoritmos disponibles soportan esta función**

  **Importante**:
  - Las tarjetas micro SSD recomendadas para que no haya ningún tipo de problema de incompatibilidad pueden ser: SanDisk, Toshiba, Samsung y Kingston.
  
  - Las imágenes se guardan en la Husky Lens con una resolución de **320*340**, Esto no se puede cambiar.

  - Debe formatear la tarjeta microSD a FAT32. Guardar fotos o screenshots demora tiempo, por lo que es recomendado usar la función de 0.5 segundos.

**La forma que debe ser insertada la tarjeta SSD es la siguiente:**

![HuskyLensSSD](https://github.com/IITADiegoCABJ/HuskyLens-Spike/assets/147212103/0e37b7be-2518-4665-827f-5c813d6e1588)


# Guardar o cargar modelos en la tarjeta microSD

## Exportar datos

Para hacer esto debe pulsar prolongadamente el "Botón de función" para acceder a la interfaz de configuración de parámetros del menú secundario en la función de clasificación. Luego marque el "Botón de función" hacia la derecha hasta la opción de "Export to SD Card" (es decir, guardar el modelo en la tarjeta microSD). Pulse brevemente el "Botón Función", marque el "Botón Función", seleccione cualquiera de 0 a 4 (equivalente a seleccionar la ubicación de guardado, lo que facilita la distinción de los diferentes modelos). Finalmente, hay que pulsar brevemente el "Botón Función" para guardar el modelo.
 
![EjemploExport](https://dfimg.dfrobot.com/nobody/wiki/f4a01b0865239d524439274520db0997.png)

**Después el modelo haya sido exportado a la tarjeta SD, en la computadora se creará una carpeta llamada "HUSKYLENS", donde originaran archivos con el sufijo .conf. Estos archivos se guardan como Backups con el nombre de cada Algoritmo, así:**

![EjemploSuffix](https://dfimg.dfrobot.com/nobody/wiki/18dcab2051deccd8b654396f4f286879.jpg)

## Importar Datos
Cuando el archivo ya existe en la tarjeta SD, podemos importarlo directamente a la Husky Lens. Por ejemplo, en la función "OBJECT CLASSIFICATION", si el modelo de este algoritmo ya está en la tarjeta SD, simplemente seleccionamos la función "Import from SD Card" en la configuración de parámetros del interfaz secundario del algoritmo, y selecciona desde 0 al 4 para cargar el modelo en la Husky Lens.

![EjemploImport](https://dfimg.dfrobot.com/nobody/wiki/22325e78d09c7b0ef9c10a1e5c2048f0.png)

**Solo podemos utilizar modelos importados con el mismo algoritmo.**