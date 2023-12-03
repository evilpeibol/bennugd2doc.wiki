# ![BENNUGD2](imagenes/logos/bennu_logo.png)

## Entorno de desarrollo

El entorno de desarrollo de BennuGD2 lo forman diversos programas, conformando un ecosistema minimalista, lejos de programas con menús recargados de opciones, que pueden abrumar a un programador que se inicia. Los principales programas que lo conforman son: Un editor de código, un generador de fuentes tipográficas, un conversor de imágenes para el formato MAP -usado por el antiguo Div Games Studio, un empaquetador de imágenes para el formato FPG, un compilador del lenguaje, documentación de ayuda, y diversos códigos de ejemplo con los que iniciarse en este lenguaje.

Es posible obtener extensiones creadas por la comunidad de BennuGD2, que amplían las capacidades del lenguaje o que el usuario desarrolle las suyas propias, mediante el uso de un SDK.

## Tools en la página oficial

Con editores de varios tipos, resaltado de sintaxis para editores de código, etc.

* [https://www.bennugd.org/es/tools/](https://www.bennugd.org/es/tools/)

## Compiladores

### ![icono](imagenes/iconos/32/bennu.png) Compiladores: Versiones oficiales (beta)

* ![icono](imagenes/iconos/16/bennu.png) Oficial, SPlinterGU (Windows: 2023-11-23)
  * [bgd2-x86_64-w64-mingw32-2023-11-23.rar](https://cdn.discordapp.com/attachments/859701481996812288/1177312203326640190/bgd2-x86_64-w64-mingw32-2023-11-23.rar?ex=657b46ee&is=6568d1ee&hm=09641d162e6c3f253ce00893326457bcfc2e54049b24c6efa7c10245d32c2b72&)
  * Enlace del mensaje en [Discord](https://discord.com/channels/319584445084467200/859701481996812288/1177312204509433856)
* ![icono](imagenes/iconos/16/bennu.png) Oficial, SPlinterGU (Linux: aarch64, 2023-11-23)
  * [bgd2-aarch64-none-elf-2023-11-23.tgz](https://cdn.discordapp.com/attachments/859701481996812288/1177312203649581086/bgd2-aarch64-none-elf-2023-11-23.tgz?ex=657b46ee&is=6568d1ee&hm=5b532fb32d8c0a5d869908c155c2769328e0ce1dc4d43b723a16274ea042739b&)
  * Enlace del mensaje en [Discord](https://discord.com/channels/319584445084467200/859701481996812288/1177312204509433856)
* ![icono](imagenes/iconos/16/bennu.png) Oficial, SPlinterGU (Linux: 2023-11-23)
  * [bgd2-linux-gnu-2023-11-23.tgz](https://cdn.discordapp.com/attachments/859701481996812288/1177312204001906698/bgd2-linux-gnu-2023-11-23.tgz?ex=657b46ee&is=6568d1ee&hm=e3fa6213b7d4bb82db4966a6917b11e9a5dcf4b2ee13e422fe0038babd674828&)
  * Enlace del mensaje en [Discord](https://discord.com/channels/319584445084467200/859701481996812288/1177312204509433856)
* ![icono](imagenes/iconos/16/bennu.png) Oficial, SPlinterGU (Linux: i386 23-11-17)
  * [bgd2-i386-linux-gnu-2023-11-17.tgz](https://cdn.discordapp.com/attachments/859701481996812288/1175177807828090910/bgd2-i386-linux-gnu-2023-11-17.tgz?ex=657cbd9f&is=656a489f&hm=87e72f09f72e48a8fa7e16bb8bf0cbf9a6faa88b47e9db5a30bf416a4dc2602e&)
  * Enlace del mensaje en [Discord](https://discord.com/channels/319584445084467200/859701481996812288/1175177809119936563)

### ![icono](imagenes/iconos/32/bennu_nooficial.png) Compiladores: Versiones no oficiales

* ![icono](imagenes/iconos/16/bennu_nooficial.png) No Oficial, Rufidj (2023-11-23)
  * [bgd2-x86_64-w64-mingw32-2023-11-23.rar](https://cdn.discordapp.com/attachments/859701481996812288/1180469627583725628/bgd2-x86_64-w64-mingw32-2023-11-23.rar?ex=657d8903&is=656b1403&hm=70ae19aeb1580c46028ce4f52ffbd0ac8e6261ef7e6fdb891ba98eec9b116b20&)
  * Enlace del mensaje en [Discord](https://discord.com/channels/319584445084467200/859701481996812288/1180469627910885427)
* ![icono](imagenes/iconos/16/bennu_nooficial.png) No Oficial, Rufidj (02-12-23)
  * [BennuGD2_02-12-23.zip](https://cdn.discordapp.com/attachments/859701481996812288/1180469627583725628/bgd2-x86_64-w64-mingw32-2023-11-23.rar?ex=657d8903&is=656b1403&hm=70ae19aeb1580c46028ce4f52ffbd0ac8e6261ef7e6fdb891ba98eec9b116b20&)
  * Enlace del mensaje en [Discord](https://discord.com/channels/319584445084467200/859701481996812288/1180600120593625108)

### Compiladores: Moddesc

Viene adjunto en el paquete de descarga del compilador.

Utilidad para inspeccionar modulos o dll y obtener las descripciones de cada función, constante, etc...; tanto de Bennu como de Fenix. Soporta librerias Windows, Linux, etc. Debe ser ejecutado en la misma plataforma de las dlls.

## IDE

No existe un ide oficial para BennuGD2.

### IDE en Windows ![Icono](imagenes/iconos/16/windows-flaticon.png)

Puede usar la versión de Notepad++ (adaptado a BennuGD1) que viene con el paquete [setup Bennupack 2.9](https://sourceforge.net/projects/coldev/files/bennupack/setup%20Bennupack%202.9.rar/download), subido el 2017-09-20. El pack comprimido ocupa 21.5 MB.

Si desea que compilen correctamente sus juegos creados para BennuGD2, deberá modificar la carpeta **bin**, eliminando todos los archivos, excepto los **.bat**, e introducir en su interior el contenido del compilador descargado en las siguientes secciones de este documento.

**Nota:** Bennupack 2.9 será citado en numerosas ocasiones en este documento, con una sola descarga del mismo será suficiente.

## FNT

No existe un editor oficial de fuentes FNT para BennuGD2.

![Para Windows:](imagenes/iconos/16/windows-flaticon.png) Ver la sección FPG que viene a continuación, y buscar FPG Editor v4.0.2, este editor FPG es capaz de editar fuentes FNT.

## FPG

### FPG: Versiones no oficiales

* **FPG Editor v4.0.2**
  * Creado por: DCelso
  * SO: Windows ![Icono](imagenes/iconos/16/windows-flaticon.png)
  * Basado en el código fuente de la versión programada en delphi por CodeMaster [cdmstrinside@hotmail.com]([cdmstrinside@hotmail.com])
  * Se encuentra en el interior del paquete [setup Bennupack 2.9](https://sourceforge.net/projects/coldev/files/bennupack/setup%20Bennupack%202.9.rar/download), subido el 2017-09-20. El pack comprimido ocupa 21.5 MB, pero FPG editor descomprimido ocupa 5,45 MB aproximadamente. Este pack está diseñado para versiones anteriores de BennuGD, pero FPG editor sigue siendo compatible con BennuGD2.

* **Smart FPG editor**
  * Creado por: Dacucar
  * SO: Windows ![Icono](imagenes/iconos/16/windows-flaticon.png)
  * **Nota:** Ciertos antivirus lo catalógan como peligroso, úselo bajo su responsabilidad.
    * CrowdStrike Falcon: Win/grayware_confidence_60% (D)
    * SecureAge: Malicious
  * [Código fuente](https://bitbucket.org/dacucar/smart-fpg-editor/src/master/)
  * [Instaladores](https://bitbucket.org/dacucar/smart-fpg-editor/downloads/)

* **Pill-it**
  * Creado por: [Davi To](https://tinb.forumcommunity.net/?act=Profile&MID=11473466)
  * SO: Windows ![Icono](imagenes/iconos/16/windows-flaticon.png)
  * Recopilador de imagenes ~ Crear fpg o "Pill"+ visor de fpg,  creado en BennuGD.
  * Web: [https://tinb.forumcommunity.net/?t=61731158](https://tinb.forumcommunity.net/?t=61731158)
  * [Pill-it](https://www.mediafire.com/file/9do9n6zcamkjx5k/Pill-it.rar/file)
  * Información del autor:
    * Para empezar necesitamos crear un fpg, en el bennupack hay varios editores a usar (enlaces) de los que recomienda usar para añadir imágenes, visualizarlas, cambiarlas al número deseado y hasta visualizarlas.
    * "Pill it" es básicamente un script que recopila las imágenes que están dentro de una carpeta y las guarda bajo la numeración con la que están nombradas dentro del fpg, a la vez que guarda ese fpg con un numero correlativo al que exista, para no sobre-escribir.
    * La única ventaja que hay con este programa es que metes las imágenes en un pis pas, los contras son bastantes comparado con los editores de fpg ya existentes, lo que se propone aquí es la agilidad a la hora de hacer el fpg.
    * Si las imágenes no están numeradas no se guardarán.
    * Para visualizar los archivos fpg, aparte de poder usar los citados editores anteriormente, contamos con el "Pill view" en el que mostrará todos los archivos en filas de 10 imágenes reescaladas a 100x100px manteniendo la proporción, donde con la rueda del ratón moverá por scroll las imágenes en grupos de 100. Lamentablemente no se visualizan los números de cada imagen (intentar que si se pueda) porque solo es eso, un visualizador rápido para salir del paso.
    * En el archivo descargable nos encontaremos el programa: pillit.ex que ha de copiarse en cualquier carpeta.
    * En el programa podemos advertir en la parte superior la leyenda de las imagenes que se van visualizando y en la inferior vemos en un lado el número de FPG con el que se guardarán y en la parte derecha una cuenta atras para salir automaticamente si no le damos a guardar.
    * Para guardar solo tenemos que pulsar boton izquierdo del ratón. (Instrucciones en el "Leeme.txt").
    * Si en esa carpeta hay imagenes SOLAMENTE enumeradas y un cantidad INFERIOR a 1000 imagenes, se añadiran al archivo FPG final resultante.
    * La nomenclatura del FPG tendrá relación con los que haya y para no sobrescribir se numerará por el siguiente.
    * Con el FPG resultante debemos de colocarlo en la carpeta adecuada para ejecutar el programa adecuado

## Herramientas de desarrollo

Hay disponibles diferenes herramientas de desarrollo en el foro de BennuGD

* [Foro de BennuGD](https://forum.bennugd.org/index.php/board,25.0.html?PHPSESSID=0b47edf2438bfdb6e51f26a3ec363b5f)

## Versiones anteriores

Con ejemplos, herramientas, packs, entornos de desarrollo, ides, compiladores, fpg editors, map editors, ...
Algunas de las herramientas que puede encontrar pueden serle de ayuda en la nueva versión de BennuGD2, como pueden ser editores fpg, editores map, etc.

Todas las decargas en [https://sourceforge.net/projects/coldev/files/bennupack/](https://sourceforge.net/projects/coldev/files/bennupack/)

Algunas de las descargas que puede encontrar dentro de la página anteriormente citada:

* ![Icono](imagenes/iconos/16/windows-flaticon.png) [Bennupack 2.9 (2017-09-20) - 21.5 MB](https://sourceforge.net/projects/coldev/files/bennupack/setup%20Bennupack%202.9.rar/download)
* [Basic Examples (2016-03-15) - 975.6 kB](https://sourceforge.net/projects/coldev/files/bennupack/Basic%20Examples%20R2.1.rar/download)
* [Medium Examples (2016-03-15) - 8.3 MB](https://sourceforge.net/projects/coldev/files/bennupack/Medium%20Examples%20R2.1.rar/download)
* Advanced examples R2.1 (2016-03-15)
  * [Advanced Examples: part1 - 96.5 MB](https://sourceforge.net/projects/coldev/files/bennupack/Advance%20Examples%20R2.1.part1.rar/download)
  * [Advanced Examples: part2 - 96.5 MB](https://sourceforge.net/projects/coldev/files/bennupack/Advance%20Examples%20R2.1.part2.rar/download)
  * [Advanced Examples: part3 - 96.5 MB](https://sourceforge.net/projects/coldev/files/bennupack/Advance%20Examples%20R2.1.part3.rar/download)
  * [Advanced Examples: part4 - 23.8 MB](https://sourceforge.net/projects/coldev/files/bennupack/Advance%20Examples%20R2.1.part4.rar/download)
* SDK para creación de DLL
  * SDK: [Bennu SDK VC14_2015 create DLLs.rar (2017-08-04) - 9.7 MB](https://sourceforge.net/projects/coldev/files/bennupack/Archive/Bennu%20SDK%20VC14_2015%20create%20DLLs.rar/download)
  * Ejemplos: [DLL Examples R2.1.rar (2016-03-15) - 74.1 MB](https://sourceforge.net/projects/coldev/files/bennupack/DLL%20Examples%20R2.1.rar/download)
