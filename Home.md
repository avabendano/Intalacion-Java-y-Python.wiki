# Instalación de Java en Windows 

    Vaya a la página de descarga del manual.
    Haga clic en Windows en línea.
    Aparecerá el cuadro de diálogo Descarga de archivos y le pedirá que ejecute o guarde el archivo descargado
        Para ejecutar el instalador, haga clic en Ejecutar.
        Para guardar el archivo y ejecutarlo más tarde, haga clic en Guardar.
        Seleccione la ubicación de la carpeta y guarde el archivo en el sistema local.
        Sugerencia: guarde el archivo en una ubicación conocida de su equipo; por ejemplo, en el escritorio.
        Haga doble clic en el archivo guardado para iniciar el proceso de instalación.

    Se iniciará el proceso de instalación. Haga clic en el botón Instalar para aceptar los términos de la licencia y continuar con la instalación. 

 Oracle colabora con empresas que ofrecen distintos productos. Es posible que el instalador le ofrezca la opción de instalar estos programas como parte de la instalación de Java. Una vez seleccionados los programas que desee, haga clic en el botón Siguiente para proseguir con el proceso de instalación.

Se abrirán varios cuadros de diálogo con información para completar las últimas etapas del proceso de instalación; haga clic en Cerrar en el último cuadro de diálogo. Con esta acción se completará el proceso de instalación de Java.

# Instalación de Java en GNU/Linux

Descarga el JDK.[1].

    Haz clic en descargas, en Java Platform (JDK).
    Acepta la licencia y continúa.

Selecciona la descarga correcta. Asegúrate que estás bajando el tar exacto para tu máquina. Por ejemplo, si tienes Linux x86 (32-bit), entonces, necesitas bajar la versión “*.tar.gz” correspondiente.

Descarga el archivo como .gz. y luego guárdalo en una carpeta.

Abre el gestor de archivos y ve a donde guardaste el archivo. No es necesario tener privilegios de administrador, pero debes poder escribir en el directorio en el que quieres instalarlo. Si la persona a cargo de la máquina o el administrador de sistema no te colabora, puedes hacer la instalación en una carpeta de usuario, o aún mejor, en una carpeta compartida de red.

Descomprime el archivo. Por ejemplo, puedes hacer esto en tu carpeta de usuario. La descomprensión creará una carpeta con un nombre similar a este: “jdk1.7.0_09”. Java está instalado ahora.

    La instalación de Java jre es independiente y puede ser copiada a otro lado sin mucho problema.
    De esta forma puedes diferentes versiones jre de modo que pueda coexistir y ser utilizadas dependiendo de la versión que algún programa dado pueda requerir.


Inicia Java. El archivo ejecutable de Java se encuentra localizado en la subcarpeta “bin” Esta forma de instalación no configura el comando java por ti y debes hacer esto de manera manual incluyendo toda la línea para que el comando pueda encontrar tu archivo. 


# Instalación de Python en Windows

Ir a Equipo y, debajo de la barra de menús, haz click en Propiedades de sistema.

Ahora ve a Configuración avanzada del sistema, a la izquierda.

Te saldrá una ventana como la de la siguiente imagen. Ve al botón Variables de entorno... y haz click sobre él.

En la siguiente ventana que te aparece, busca en la parte de abajo Path. Selecciona la línea y luego haz click en Editar... (o haz doble click en la fila de Path).

En la siguiente ventana, lo que tenemos que hacer es escribir un par de cosas en el cuadro de abajo, el que dice Valor de la variable. En este cuadro aparecen las rutas de todos los programas que tenemos instalados. Por eso, no tiene por qué aparecer lo mismo en la imagen de abajo que en tu ordenador.

Tienes que ir al final del texto de ese cuadro y pegar ";" seguido de la ruta de la carpeta en que hayas instalado Python.

Tienes que averiguar dónde instalaste Python. Para ello, cuando estés en la carpeta correcta, puedes copiar la ruta con el siguiente truco: haz click en la barra superior (donde puedes navegar hacia carpetas anteriores) sobre la parte vacía. Así seleccionarás la ruta de esa carpeta.

Ahora solo tienes que copiar y pegar ese texto al final del cuadro Valor de la variable, que vimos antes (recuerda, seguido de un punto y coma.

Y el último paso es que vuelvas a pegar, detrás de otro punto y coma, esa misma ruta que tienes copiada en el portapapeles más el texto "\Scripts", como se ve en la imagen.



# Instalación de Python en GNU/Linux

Vamos a la pagina web oficial   de Python  y descargamos un archivo con  la extensión .tar.xz


El archivo que descargue es Python-3.5.1.tar.xz , creamos una carpeta llamada python35 y ponemos el archivo .tar.xz alli y luego lo descomprimimos (ustedes tienen que saber como descomprimir)


Despues de descomprimido vamos abrir la terminal  e ingreasamos como superusuarios(root)
que es escribiendo su y luego nos pide la contraseña


 Nos desplazamos en donde esta la caperta descomprimida que esta en python35/Python-3.5.1
cd python35/Python-3.5.1

Recuerden antes de hacer estos pasos tienes que tener todos los permisos, por eso al principio entramos como super usuarios para no tener problemas.

luego escribimos:
./configure

despues que se termine el proceso escribimos:
 make

despues escribimos:
 make install

despues de hacer todo esto vamos a ver si funciona escribimos ahi mismo.
/usr/local/bin/python3.5



Bibliografia:
https://www.java.com/es/download/help/windows_manual_download.xml
http://pythonistasforever.blogspot.com/2016/01/como-instalar-python-35-en-linux.html
http://lingwars.github.io/blog/instalar-python-en-windows-7.html
http://es.wikihow.com/instalar-Java-en-Linux
