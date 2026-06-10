Práctica 6 - Gestor de Tarjeta SD con ESP32-S3
Descripción

Práctica de gestión de archivos en tarjeta SD mediante SPI con ESP32-S3, permitiendo crear, leer, escribir, borrar y listar archivos y directorios desde el monitor serie.

Objetivo

El objetivo de esta práctica es utilizar el bus SPI del ESP32-S3 para comunicarse con un módulo de tarjeta SD y realizar operaciones básicas de gestión de archivos.

El programa permite interactuar con la tarjeta SD desde el monitor serie mediante un menú de opciones, simulando un pequeño gestor de archivos.

Material utilizado
ESP32-S3
Módulo lector de tarjeta SD
Tarjeta microSD o SD
Cables Dupont
Cable USB
Visual Studio Code
PlatformIO
Framework Arduino
Conexiones
Módulo SD	ESP32-S3
CS	GPIO 10
SCK	GPIO 12
MOSI	GPIO 11
MISO	GPIO 13
VCC	3.3V
GND	GND

Es recomendable alimentar el módulo SD a 3.3V si el módulo lo permite y comprobar que la tarjeta está correctamente formateada en FAT32.

Librerías utilizadas
Arduino.h
SPI.h
SD.h
Funcionamiento

Al iniciar el programa, el ESP32-S3 inicializa el monitor serie, configura el bus SPI e intenta inicializar la tarjeta SD.

Si la tarjeta SD se inicializa correctamente, se muestra un menú por el monitor serie con diferentes opciones para gestionar archivos y directorios.

El usuario puede seleccionar una opción escribiendo el número correspondiente en el monitor serie.

Menú de opciones
Crear archivo TXT nuevo
Añadir texto a archivo existente
Leer archivo TXT
Listar archivos de la SD
Borrar archivo
Sobrescribir archivo existente
Mostrar información de la SD
Ver árbol de directorios
Crear directorio
Borrar directorio
Volver a mostrar menú
Operaciones disponibles
Crear archivo TXT

Permite crear un nuevo archivo de texto en la tarjeta SD.
El usuario introduce el nombre del archivo y después escribe el contenido línea por línea.
Para terminar la escritura debe escribir:

FIN

Añadir texto a un archivo

Permite añadir nuevas líneas de texto al final de un archivo existente.

Leer archivo TXT

Permite leer el contenido de un archivo de texto y mostrarlo por el monitor serie.

Listar archivos

Muestra los archivos y carpetas presentes en la raíz de la tarjeta SD, indicando si son directorios o mostrando el tamaño en bytes.

Borrar archivo

Permite eliminar un archivo existente de la tarjeta SD.

Sobrescribir archivo

Elimina el contenido previo de un archivo y escribe nuevo contenido desde cero.

Mostrar información de la SD

Muestra información básica de la tarjeta SD, como:

Tipo de tarjeta
Tamaño físico
Espacio total FAT
Espacio usado
Ver árbol de directorios

Muestra la estructura de carpetas y archivos de la tarjeta SD en forma de árbol.

Crear directorio

Permite crear una nueva carpeta en la tarjeta SD.

Borrar directorio

Permite borrar un directorio existente. Normalmente el directorio debe estar vacío para poder eliminarse.

Configuración de pines

CS_PIN = GPIO 10
SCK_PIN = GPIO 12
MOSI_PIN = GPIO 11
MISO_PIN = GPIO 13

Velocidad del monitor serie

SERIAL_BAUD = 115200

El monitor serie debe abrirse a 115200 baudios.

Formato de archivos

El programa trabaja principalmente con archivos .txt.

Si el usuario introduce un nombre de archivo sin extensión, el programa añade automáticamente la extensión .txt.

Ejemplo:

prueba

se convierte en:

/prueba.txt

Rutas

El programa normaliza automáticamente las rutas.

Si el usuario escribe:

archivo

el programa lo interpreta como:

/archivo.txt

Si el usuario escribe:

/carpeta/archivo

el programa lo interpreta como:

/carpeta/archivo.txt

Comandos de PlatformIO

Compilar el proyecto:

pio run

Subir el programa a la placa:

pio run --target upload

Abrir el monitor serie:

pio device monitor

Ejemplo de uso

Al abrir el monitor serie aparece el siguiente menú:

======================================
GESTOR SD - PRACTICA 6 SPI
ESP32-S3 + TARJETA SD

===== GESTOR SD - PRACTICA 6 SPI =====

Crear archivo TXT nuevo
Anadir texto a archivo existente
Leer archivo TXT
Listar archivos de la SD
Borrar archivo
Sobrescribir archivo existente
Mostrar informacion de la SD
Ver arbol de directorios
Crear directorio
Borrar directorio
Volver a mostrar menu
======================================
Selecciona una opcion:
Ejemplo de creación de archivo

Seleccionar opción:

1

Nombre/ruta del archivo:

prueba

Contenido:

Hola mundo
Esto es una prueba
FIN

El archivo creado será:

/prueba.txt

Resultado

La práctica permite comprobar la comunicación SPI entre el ESP32-S3 y un módulo de tarjeta SD. Además, demuestra cómo crear, leer, modificar y borrar archivos y directorios usando el monitor serie como interfaz de usuario.

Conclusión

Con esta práctica se ha aprendido a utilizar una tarjeta SD con ESP32-S3 mediante SPI, implementando un gestor básico de archivos capaz de realizar operaciones de lectura, escritura, listado, borrado e información de almacenamiento.
