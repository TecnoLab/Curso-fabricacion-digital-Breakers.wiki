Quinta sesión del curso [Breakers](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/wiki) de la **Fundación Orange**, impartido en el **Tecnolab** de **La Rueca Asociación**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/Logo-breakers.jpg)

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/Logo-La-Rueca.png|width=400px]]

# Introducción
En esta segunda sesión dedicada al 3D seguiremos usando el [FreeCAD](https://www.freecadweb.org/) para practicar las **operaciones booleanas** (uniones y vaciados). Con ellas construiremos un **castillo** muy sencillo. También aprenderemos a meter **textos** en FreeCAD, lo que nos permitirá crear nuestros propios **llaveros personalizados**. Finalmente, terminaremos haciendo **diseños libres**, donde cada Breakers podrá diseñar y experimentar con lo que quiera

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Sesion5-foto-01.jpg)

# Contenido de la sesión

* [Actividad 1: Castillo](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/wiki/Sesi%C3%B3n-5:-Dise%C3%B1o-3D-(II)#actividad-1-castillo) (1h)
* [Actividad 2: Llavero personalizado con texto](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/wiki/Sesi%C3%B3n-5:-Dise%C3%B1o-3D-(II)#actividad-2-llavero-personalizado-con-texto) (1h)
* Descanso (30min)
* [Actividad 3: Diseño libre / Reto](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/wiki/Sesi%C3%B3n-5:-Dise%C3%B1o-3D-(II)#actividad-3-dise%C3%B1o-libre--reto) (1h30min)

# Fotos

 * [Album con todas las fotos de la Sesión 5](https://photos.google.com/share/AF1QipNdxt9y1ueSNUOQ4kY2EtfoBMFWUChNrQWwCJ1GgCpVTDq0I2LSkFyILBenMhyb-g?key=cnpyUHlfUTFNSzJCU3ZaNUNHZmxaZHlmVk9jZFhR) 

# Actividad 1: Castillo

Utilizando las operaciones que ya conocemos: **uniones**, **diferencias** y **traslaciones**, y alguna más que aprenderemos, diseñaremos un castillo

Comenzamos como siempre desde el escenario **Parts** y con el sistema de referencia visible

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-01.jpg)

Colocamos un **cubo**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-02.jpg)

Cambiamos las dimensiones a **x=30** (length), **y=30** (width), **z=30** (height). Esta pieza será el **cuerpo** de una de las **torres del castillo**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-03.jpg)

Colocamos otro **cubo**, que será una de las **almenas de la torre**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-04.jpg)

Lo **desplazamos** a la componente **z=50mm**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-05.jpg)

Vamos a **crear más almenas** copiando la existente. Seleccionamos el **Cubo001**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-06.jpg)

Le damos al icono de **Copiar**:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/Freecad-icono-copiar.png)

y luego al de **Pegar**:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/Freecad-icono-pegar.png)

Nos aparece una **copia de cubo**, llamada **Cubo002**, que se coloca justo encima del cubo original, por eso no se ve (aunque en la ventana de la izquierda sí se puede ver)

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-07.jpg)

Lo seleccionamos en la ventana de la izquierda y lo desplazamos a la coordenada **x=20**, para ponerlo en la **esquina frontal derecha** de la torre

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-08.jpg)

Hacemos otro "Copy" & "Paste" para obtener el **Cubo003**. Y lo desplazamos a la esquina trasera derecha

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-09.jpg)

Repetimos la operación para obtener el **Cubo004** y ponerlo en la **esquina izquierda trasera**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-10.jpg)

Seleccionamos todos los objetos: Cubo, Cubo001, Cubo002, Cubo003 y Cubo004 y los **fusionamos** (aplicando la operación de unión, como ya sabemos hacer)

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-11.jpg)

El nuevo objeto lo renombramos a **Torre**:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-12.jpg)

Ahora haremos copias de la torre, para colocar una en cada esquina del castillo. Como la torre está formada por la unión de varios objetos, hay varias maneras de crear la copia. Utilizaremos la **copia simple**, accesible desde el menú **Pieza/Crear copia Simple**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-13.jpg)

Esto nos crea un nuevo objeto, **Torre001**, que no depende de otros objetos. Al igual que con las almenas, al hacer la copia simple se crea la nueva torre **encima de la original**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-14.jpg)

La desplazamos a la coordenada **x=120mm**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-15.jpg)

Seleccionamos **las dos torres** y realizamos otra **copia simple**, para tener 4 torres en total, aunque dos de ellas están situadas sobre las originales (y no se ven)

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-16.jpg)

Las movemos a la coordenada **y=120mm**, cada una por separado:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-17.jpg)

y ya tenemos nuestras cuatro torres, una en cada esquina del castillo

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-18.jpg)

Ahora crearemos **los muros**. Colocamos un **cubo**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-19.jpg)

Lo posicionamos en la las coordenadas **x=30**, **y=10**, en una de las caras de la primera torre

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-20.jpg)

Cambiamos las **dimensiones del cubo** para convertirlo en **el muro frontal**: length=90, width=10mm, height=40mm

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-21.jpg)

Hacemos un **duplicado del muro** con **Copy & paste** (o con **copia simple**, que en este caso daría igual):

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-22.jpg)

Y lo desplazamos a la parte posterior, en **y=130mm**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-23.jpg)

Repetimos la operación para **los muros laterales**. Colocamos **un cubo**:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-25.jpg)

Lo desplazamos a la cara de la torre original:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-26.jpg)

y cambiamos las dimensiones:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-27.jpg)

**Duplicamos el muro** y lo llevamos **al otro lado**:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-28.jpg)

Nos falta por crear **el hueco de la puerta**. Colocamos un **cubo** y lo llevamos a la posición **x=65mm**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-29.jpg)

Cambiamos las **dimensiones del cubo**:  length=20, width=30, Height=25

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-30.jpg)

Seleccionamos el muro y el Cubo:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-31.jpg)

Y aplicamos la **operación de diferencia**:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-32.jpg)

Ya tenemos nuestro castillo casi listo. Si lo queremos imprmir, tenemos que **convertirlo en una única pieza**, haciendo la **fusión de todo**. Seleccionamos todas las torres y los muros:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-34.jpg)

y **fusionamos**:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-35.jpg)

**Nuestro boceto de castillo está terminado**. Y lo podemos imprimir

En este **gif animado** se puede ver todo el proceso:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-1-castillo/castillo-anim.gif)

# Actividad 2: Llavero personalizado, con texto

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/Actividad-2-foto-01.jpg)

En esta actividad aprenderemos a hacernos **un llavero personalizado**, con un **nombre**,  frase o inscripción. Haremos un **modelo muy básico**, para aprender. Luego, cada uno puede hacer un llavero más elaborado aplicando todo lo visto de 3D

## Descargando tipos de letras libres

Para crear **las inscripciones con letras en 3D**, lo primero que necesitamos es un tipo de letra. Siguiendo con la filosofía libre de nuestro curso, **usaremos una tipografía libre**, descargada de [Google fonts](https://fonts.google.com/). Al tener una licencia libre, las podemos emplear **para cualquier uso**, comercial o no. Y no nos tendremos que preocupar por **problemas de derechos de autor**.

Abrimos el navegador y nos vamos a la página [https://fonts.google.com/](https://fonts.google.com/)

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/letras-01.jpg)

Esta es la página de **tipografía libre de Google**. Hay más de **818 familias** de letras libres, que podemos usar. En este ejemplo vamos a utilizar la **Open Sans**. En la zona de la derecha, en el buscador, **escribimos open** y en la parte de la izquierda podemos ver cómo aparece la **Open Sans**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/letras-02.jpg)

Pinchamos en la esquina superior derecha del cuadro donde aparece la OpenSans, en **el símbolo del +**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/letras-03.jpg)

Aparece una ventana minimizada en el navegador, con el texto **1 Family Selected** 

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/letras-04.jpg)

Pinchamos en ella para que se **maximice**:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/letras-05.jpg)

Y luego pinchamos en el **icono de descarga** de la parte superior derecha

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/letras-06.jpg)

Se nos abrirá una ventana de diálogo. Marcamos **Guardar Archivo** y pulsamos **aceptar**. Comenzará la descarga del fichero **Open_Sans.zip**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/letras-07.jpg)

Una vez finalizada la descarga pinchamos en el **icono de las descargas** (flecha hacia abajo)

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/letras-08.jpg)

y dentro de la ventana que aparece, en el **icono de la carpeta**, para que se nos abra la carpeta que lo contiene

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/letras-09.jpg)

Buscamos el fichero descargado: **Open_Sans.zip**, y lo descomprimimos pulsando el **botón derecho** y seleccionando la opción **Extraer aquí**

Nos aparecerá una carpeta nueva: **Open_Sans**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/letras-10.jpg)

Si entramos en ella, veremos todas las **letras de la familia** Open Sans

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/letras-11.jpg)

Ya lo tenemos todo listo para usar la tipografía para crear **letras 3D en FreeCAD**

## Haciendo el llavero

Arrancamos **FreeCAD**, nos vamos al escenario **Parts** y colocamos un **cubo**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-02.png)

Le damos las dimensiones **length=50**, **width=20** y **Height=3** para convertirlo en la base de nuestro llavero

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-03.png)

Duplicamos la pieza, seleccionándola y pinchando en **Copy** y luego en **Paste**. Modificamos las dimensiones a **Length=42** y **Width=16**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-05.png)

Desplazamos la nueva pieza a **x=6**, **y=2**, **z=2**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-05_1.png)

Será la pieza que utilicemos para hacer el **vaciado interior**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-05_2.png)

Aplicamos una resta:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-06.png)

Este será nuestro llavero base. Cambiamos el nombre a "Llavero-base" para identificarlo

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-07.png)

Ponemos un **cilindro**, que lo usaremos para hacer el **taladro** del llavero

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-08.png)

Lo **desplazamos** a la posición **x=3**, **y=10**, **z=-2**  (para que atraviese el llevero por completo)

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-09.png)

Y lo restamos para hacer el **taladro**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-11.png)

Cambiamos al **escenario draft**, para colocar el texto. Nos aparecerá la **rejilla** en el plano xy

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-12.png)

Para **colocar el texto**, pinchamos primero en el icono 

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/Freecad-icono-String.png)

y seleccionamos la **posición del texto en la rejilla** haciendo click con el botón izquierdo. Podemos elegir cualquier punto, porque luego lo moveremos

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-13.png)

Nos aparecerá en la parte de la izquierda una **caja de texto**. Ahí es donde introducimos el nombre o **texto** que queremos poner en el llavero. En este ejemplo usaremos el nombre de mi hija, **ALICIA** :-)

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-14.png)

Le damos al enter. Como altura del texto introducimos **10mm**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-15.png)

Pulsamos enter de nuevo. Nos pide el espaciado entre letras (seguimiento). Lo dejamos en **0mm**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-16.png)

Pulsamos enter de nuevo. Ahora tenemos que pasarle el fichero .ttf con las fuentes que queremos usar. Ese fichero ya lo habíamos descargado en el apartado anterior. Pinchamos en el botón con los 3 puntos

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-17.png)

Se nos abre el **explorar de ficheros**. Nos vamos al directorio **Descargas/OPen_Sans** y cargamos el fichero **OpenSans-Bold.ttf**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-18.png)

Nos aparece el **texto**, aunque todavía está plano (no tiene volumen)

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-19.png)

Lo seleccionamos y lo **desplazamos** a las coordenadas **x=9**, **y=6**, **z=2**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-20.png)

Cambiamos al escenario **Part**, seleccionamos el texto y pinchamos en el icono de **extruir**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-22.png)

Marcamos la casilla de "Crear sólido" y damos una longitud de 1mm (es la que viene por defecto)

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-23.png)

Hacemos una **unión** para que el llavero, junto con las letras, sea una **única pieza**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-25.png)

Seleccionamos las **4 líneas verticales** de las esquinas, con el botón izquierdo del ratón y la tecla control. Se pondrán en verde. Pinchamos en el **icono de redondeo**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/Freecad-icono-redondeo.png)

En la zona de la izquierda nos aparece información sobre el redondeo

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-26.png)

En la parte inferior indicamos un valor de **2mm** para el **radio de redondeo** y pinchamos en aceptar

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-27.png)

Las esquinas exteriores se nos redondean. Ahora haremos lo mismo para las interiorer. Seleccionamos las **líneas verticales interiores**. Esta tarea se facilita si pasamos a la **vista del modelo de alhambres**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-28.png)

Pinchamos de nuevo en el **icono de rendodeo**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-29.png)

Seleccionamos un **radio de redondeo de 1mm** y pulsamos en aceptar

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-30.png)

¡Ya tenemos nuestro llavero listo!

Podemos cambiarle el **color**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-31.png)

y exportarlo a **STL** e **imprimirlo en 3D**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-32.jpg)

En esta **animación** se ha resumido todo el **proceso de diseño** del llavero

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-2-llavero/llavero-alicia.gif)

# Actividad 3: Diseño Libre / Reto

En este actividad se les deja **tiempo libre** para que hagan los diseños que quieran, usando todo lo aprendido hasta ahora. En paralelo se les propone **un reto** para hacer en 3D, para los que les apetezca

## Diseño libre

Estos son algunos de los **diseños libres** realizados por los Breakers. Parece que lo que más les ha gustado hasta ahora es el **calcar figuras** y **pasar del 2D al 3D**

|  ![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-3-libre-reto/foto-01.jpg) | ![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-3-libre-reto/Foto-02.jpg)  |
|----------------------|-------|
|   ![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-3-libre-reto/Foto-03.jpg)   |  ![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-3-libre-reto/Foto-04.jpg)     |

## Reto

Se propuso un **reto para hacer en 3D**, y **dos Breakers** lo aceptaron

### Descripción

Este reto lo propuso **Areeb**, trabajador en La Rueca Asociación. Navegando por internet se encontró con el diseño de [este calzador de medias y calcetines](https://www.loveoyloquiero.es/producto/calzador-de-medias-y-calcetines-sin-esfuerzo/) que permite a personas mayores con **poca movilidad** colocarse los calcetines/medias sentados en una silla. Esta es una foto del diseño:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-3-libre-reto/foto-reto-01.jpg)

En este vídeo se muestra su **funcionamiento**
    
[![Click to see the youtube video](http://img.youtube.com/vi/9GFOqlAmJUc/0.jpg)](https://www.youtube.com/watch?v=9GFOqlAmJUc)

Areeb propuso hacer un modelo similar, para poder **imprimirlo en 3D**

### Diseños

Dos de los Breakers, Mauricio y Dani, decidieron afrontar el reto, de manera independiente

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-3-libre-reto/foto-reto-02.jpg)

Aquí vemos a Dani **midiéndose el ancho del pie** con un calibre, para determinar el tamaño de su diseño

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-3-libre-reto/foto-reto-03.jpg)

Y este es su diseño final, en FreeCAD:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-3-libre-reto/foto-reto-04.jpg)

Este es el diseño realizado por Mauricio

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-5/Actividad-3-libre-reto/foto-reto-05.jpg)

# Descargas

| Fichero   | Descripción    |
|-----------|-----------------|
| [castillo.fcstd](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/Sesion-5/castillo.fcstd) | Castillo de ejemplo. Fuentes en **FreeCAD** |
| [castillo.stl](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/Sesion-5/castillo.stl)            | Castillo de ejemplo. Fichero **STL** para imprimir |
| [Alicia.fcstd](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/Sesion-5/Alicia.fcstd)  | Llavero personalizado de ejemplo. Alicia. Fuentes en **FreeCAD**   |
| [Alicia.stl](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/Sesion-5/Alicia.stl)  | Llavero personalizado de ejemplo. Alicia. Fichero **STL** para imprimir   |
| [Calzador-Dani.fcstd](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/Sesion-5/Calzador-Dani.fcstd) | Reto. Calzador de Dani. **FreeCAD** |
| [Calzador-Dani.stl](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/Sesion-5/Calzador-Dani.stl) | Reto. Calzador de dani. **STL** |
| [Calcetines-Mauricio.fcstd](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/Sesion-5/Calcetines-Mauricio.fcstd) | Reto. Calzador de Mauricio. **FreeCAD** |
| [Calcetines-Mauricio.stl](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/Sesion-5/Calcetines-Mauricio.stl ) | Reto. Calzador de Mauricio. **FreeCAD** |


# Autores

![](https://github.com/TecnoLab/Objetos-3D/raw/master/wiki/LogoTecnolab.png)

* [Daniel Cañaveral](https://es.linkedin.com/in/daniel-ca%C3%B1averal-g%C3%A1lvez-38b74187) - [Tecnolab](http://tecnolab.larueca.info/) - La Rueca Asociación
* [Juan González (Obijuan)](https://github.com/Obijuan) -  [Tecnolab](http://tecnolab.larueca.info/) - La Rueca Asociación

# Licencia

![](https://github.com/TecnoLab/Objetos-3D/raw/master/wiki/attribution-share-alike-creative-commons-license.png)

[Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

# Información adicional

* [Los gif animados se han creado con GIMP](https://www.gimp.org/)

