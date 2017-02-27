Cuarta sesión del curso [Breakers](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/wiki) de la **Fundación Orange**, impartido en el **Tecnolab** de **La Rueca Asociación**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/Logo-breakers.jpg)

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/Logo-La-Rueca.png|width=400px]]

# Introducción

En esta sesión empezamos a **diseñar en 3D**, usando el programa libre [FreeCAD](https://www.freecadweb.org/). Es un programa de diseño **muy técnico**, por lo que **requiere práctica**. Tiene muchísimas operaciones, pero sólo enseñaremos las básicas para tener una noción y poder hacer objetos sencillos. Empezaremos por la **navegación básica**, **colocación de objetos** primitivos (cubos, cilindros y esferas) y las **operaciones de fusión y vaciado**. Terminamos la sesión dejando tiempo para que practiquen y hagan un **diseño libre**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Sesion-4-foto-01.jpg)

# Contenido de la sesión

* [Actividad 1: Aprendiendo Freecad](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/wiki/Sesi%C3%B3n-4:-Dise%C3%B1o-3D-(I)#actividad-1-aprendiendo-a-usar-freecad) (1h)
* [Actividad 2: Fusionando y vaciando objetos (1h)](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/wiki/Sesi%C3%B3n-4:-Dise%C3%B1o-3D-(I)#actividad-2-fusionando-y-vaciando-objetos)
* Descanso (30min)
* [Actividad 3: Diseño libre](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/wiki/Sesi%C3%B3n-4:-Dise%C3%B1o-3D-(I)#actividad-3-proyecto-libre) (1h30min)

# Fotos

 * [Album con todas las fotos de la Sesión 4](https://photos.google.com/share/AF1QipM2PrEMJwY9tKvwFJmjs0J3wHLx319TFg-j1i4J3HhpC1y7hi6StmpEuHCPVNJCuA?key=c3NfeWFmNGNpbDhDUGtTbHR2U2dqUlNkWVE0UlZR) 

# Actividad 1: Aprendiendo a usar FreeCAD

En la [sesión 1](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/wiki/Sesi%C3%B3n-1:-Kick-off#actividad-2-bol%C3%ADgrafos-personalizados) ya tuvimos un primer contacto con Freecad, donde lo usamos para **personalizar nuestro bolígrafo**. También lo usamos en la [sesión 3](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/wiki/Sesi%C3%B3n-3:-Dise%C3%B1o-2D-(II)#actividad-2-paso-del-2d-al-3d) para **pasar de 2D al 3D**. En esta sesión empezaremos con FreeCAD **desde el principio**. Usaremos la **versión estable 0.16 (rev6707)**

## Preparativos iniciales

**Arrancamos** FreeCAD pinchando en este icono:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/Freecad-icono.jpg)

en la barra de la izquierda de la pantalla. Nos aparecerá una pantalla como la siguiente

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-01.png|width=500px]]

Es la pantalla de bienvenida. **Cerramos** la pestaña pinchando en la X de la parte inferior:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/Pestana-start-close.jpg)

Y esto es lo que veremos:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-02.png|width=500px]]

Lo primero es **crear un documento nuevo**, pinchando en este icono:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/Freecad-new-document.jpg)

Nos aparecerá una **nueva pestaña**, etiquetada como "Sin nombre":

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-03.png|width=500px]]

FreeCAD tiene todas sus herramientas divididas en **escenarios**. Empezaremos por colocar **piezas básicas**, que se encuentran en el **escenario Part**. Pinchamos el desplegable superior para seleccionarlo:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-04.png|width=500px]]

Observamos que nos aparecen **nuevos iconos** en la barra superior. 

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-05.png|width=500px]]

Antes de empezar a colocar objetos vamos a **visualizar el origen** y los **ejes de coordenadas x,y,z**. Nos vamos a la **opción Ver/Activar o desactivar cruz de los ejes**

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-06.png|width=500px]]

La seleccionamos y nos aparece la **vista superior del sistema de referencia**, donde podemos ver el **eje x**, pintado en **rojo** y en posición **horizontal**, y el **eje y**, de color **verde** y **vertical**. El tercer **eje, z**, es **azul** y en la vista actual es un punto

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-07.png|width=500px]]

## Colocando nuestro primer objeto

Vamos a poner nuestro primer objeto en 3D. Las formas básicas se encuentran accesibles en la parte superior izquierda. Son los iconos amarillos. Pinchamos en el que tiene un cilindro

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-08.png|width=500px]]

Nos aparece un círculo. Es el cilindro visto desde la parte superior

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-09.png|width=500px]]

Para verlo en **3D** le damos a este icono (vista axonométrica):

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/Freecad-icono-vista-axonometrica.jpg)

y ya podemos ver el **cilindro completo** en 3D

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-10.png|width=500px]]

## Navegando

Es muy importante que aprendamos a **navegar por el entorno 3D**, para poder ver nuestros objetos desde todas las perspectivas, desplazarnos, acercarnos y alejarnos

En los ordenadores del Tecnolab, por defecto FreeCAD está configurado para el **modo de navegación** tipo **Blender**. Asegurarse que se está en ese modo antes de continuar. Para ello pinchamos en el botón derecho y nos vamos a **Estilos de navegación/Blender**

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-13.png|width=500px]]

Primero aprenderemos a **alejarnos** del objeto. Para ello le damos hacia **abajo** en la **rueda del ratón**.

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-11.png|width=500px]]

Al ver el objeto más pequeño, podemos ver los tres ejes: x, y, z. Para **acercarnos** al objeto movemos la **rueda del ratón hacia arriba**. Vamos a practicar este movimiento: **acercarnos / alejarnos**

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-12.gif|width=500px]]

El siguiente movimiento que aprenderemos será a **rotar alrededor del objeto**, para **cambiar la perspectiva** y ver los detalles que nos interesen. Nos acercamos o alejamos del objeto hasta que el cilindro se vea como en el pantallazo (queremos que se vean los ejes x,y)

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-15.png|width=500px]]

Colocamos el cursor en la **derecha del cilindro**, como se muestra en el pantallazo, **dejamos apretado el botón central** y arrastramos el ratón hacia la **izquierda**. Vemos cómo el objeto rota hacia la izquierda

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-16.png|width=500px]]

Sin soltar el botón central, **arrastramos el ratón hacia la derecha**, para dejar el cilindro en la posición de partida

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-17.png|width=500px]]

**Practicar este movimiento de derecha a izquierda e izquierda a derecha**

**Soltamos el botón central** y colocamos el cursor en la posición indicada en el pantallazo. Dejamos apretado el **botón central** nuevamente y **arrastramos el ratón verticalmente**, de forma que vemos la tapa inferior del cilindro

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-18.png|width=500px]]

**Arrastramos el ratón hacia abajo** con el botón central **apretado** para colocar el cilindro en la posición inicial

**Repetimos** estos movimientos, horizontales y verticales para **practicar**, como se muestra en esta animación:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-19.gif|width=500px]]

El último movimiento de navegación es el **desplazamiento**. Se hace pulsando el botón central a la vez que la tecla Mayúsculas (shift). Al hacerlo el cursor se convierte en cuatro flechas

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-20.png|width=500px]]

En este modo, **arrastramos el ratón hacia la derecha**, con lo que el cilindro también se desplazará hacia la derecha, pero sin rotación

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-21.png|width=500px]]

Repetimos pero haciendo **movimientos circulares**, para **practicar**, como se muestra en esta animación

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-22.gif|width=500px]]

En ocasiones, al navegar podemos **perder la figura** (porque se haya hecho muy pequeña o porque la cámara esté apuntando hacia el otro lado). O simplemente queremos volver a la **vista original**. Como ejemplo partimos de este cilindro:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-23.png|width=500px]]

Primero le damos al icono con la lupa: "**Ajustar el contenido completo a la pantalla**"

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/Freecad-icono-zoom-ajustar.jpg)

Nuestro **mundo 3D se ajustará y centrará en la pantalla**. Ahora veremos el cilindro con su misma orientación pero en grande:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-24.png|width=500px]]

Después le damos al icono de la **vista axonométrica**:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/Freecad-icono-vista-axonometrica.jpg)

Y tendremos el cilindro en su **estado original**

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-25.png|width=500px]]

### Ejercicios de navegación

Partir del cilindro en su **estado inicial**, y conseguir verlo como se muestra estas imágenes:

* **Cilindro 1**:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-26.png|width=300px]]

* **Cilindro 2**:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-27.png|width=300px]]

* **Cilindro 3**:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-28.png|width=300px]]

## Cambiando el estilo de dibujo

Por defecto, los objetos se visualizan como sólidos. Pinchando en este icono:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/Freecad-icono-estilo-visualizacion.jpg)

se cambia el **estilo de dibujo**. Utilizaremos dos, el **sólido** (Como es) y el **modelo de alambres**. Seleccionamos este último

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-30.png|width=500px]]

Apareceran sólo las líneas del cilindro: circunferencia de la **tapa superior**, de la **tapa inferior** y la **recta generatriz**

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-31.png|width=500px]]

En esta **animación** se resume todo el proceso:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/Freecad-29.gif|width=500px]]

## Cambiando las vistas

Las piezas las podemos ver desde distintos puntos de vista. Lo podemos hacer manualmente, como ya hemos visto o bien usando **iconos prefijados** para las vistas estándares: **frontal**, **superior** y **lateral**:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/Freecad-icono-vistas.jpg)

Pinchamos en el primero, para obtener la **vista frontal**:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-32.png|width=500px]]

Luego en el de la **vista superior**:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-33.png|width=500px]]

y finalmente en el de la **vista lateral**:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-34.png|width=500px]]

En esta animación se pueden ver las **tres vistas**:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-35.gif|width=500px]]

## Seleccionando el cilindro

Los objetos que colocamos en el mundo 3D de freecad los podemos **seleccionar** de **dos** maneras distintas. Por un lado lo podemos hacer **gráficamente**, desde la **ventana 3D**. Al pasar el cursor por encima de un objeto, la superficie sobre la que estamos se pone en color **amarillo**

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-36.png|width=500px]]

Si ahora hacemos **click** con el **botón izquierdo** del ratón, la superficie pasa a color **verde** y el **objeto completo queda seleccionado** (aunque no se pongan en verde todas sus caras). Podemos ver que está seleccionado porque aparece **información** en la ventana inferior de la izquierda

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-37.png|width=500px]]

Para que el objeto quede **sin seleccionar**, pinchamos con el botón izquierdo sobre el fondo azul de la pantalla 3D, en **algún punto donde no haya objetos**

Otra forma de seleccionar el objeto es hacerlo en la **ventana de la izquierda**, donde aparece el nombre de los objetos que introducimos. Si hacemos **click** con el **botón izquiero** sobre el objeto "Cilindro", queda seleccionado:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-38.png|width=500px]]

En esta animación se **selecciona el cilindro de diferentes maneras**:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-39.gif|width=500px]]

Al utilizar esta forma de seleccionar, a veces puede ocurrir que sin querer hagamos **doble click**. En ese caso el objeto además de seleccionarse se pone en **modo edición**, apareciendo una esfera con flechas sobre él

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-40.png|width=500px]]

Si esto ocurre, no hay más que pinchar con el **botón derecho** sobre el nombre del objeto (Cilindro) y activar la opción de **Finalizar la edición**

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-41.png|width=500px]]

## Propiedades: Cambiando las dimensiones del cilindro

Todos los objetos en Freecad tiene **propiedades**, que podemos modificar. Para acceder a ellas hay que **seleccionar** primero el objeto. En la ventana inferior de la izquierda podemos ver la **información**. Hay dos pestañas, **Vista** y **Datos**. En esta imagen vemos la de la Vista:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-42.png|width=500px]]

Desde ella podemos cambiar la **información de visualización**: colores del objeto, de las líneas, estilo de visualización, etc.  Desde la pestaña de **Datos** tenemos acceso a las **dimensiones del cilindro**: Radio, altura y ángulo

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-43.png|width=500px]]

Modificamos primero la **altura**, para probar. Hacemos click en la propiedad que pone **Height** y con la rueda del ratón podemos **incrementar o decrementar la altura**. También tenemos la posibilidad de poner el valor numérico

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-44.png|width=500px]]

Para modificar el **radio** pinchamos en la **propiedad Radius**, y procedemos de la misma manera

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-45.png|width=500px]]

Por último modificamos el **ángulo** de las tapas con la **propiedad Angle**. Por defecto es un cilindro cerrado, de 360 grados. Si ponemos un ángulo menor, obtenemos un sector

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-46.png|width=500px]]

En esta **animación** se muestra todo el proceso:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-46bis.gif|width=500px]]

## Desplazando objetos

Todos los objetos tienen una **propiedad** llamada **emplazamiento** (Placement) que determina su **posición en el espacio** y su **orientación**. Para desplazar un objeto tenemos que modificarla. Para ello seleccionamos el objeto y pinchamos en propiedad **Placement**:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-47.png|width=500px]]

Ahora pinchamos en el **icono con los tres puntitos** que aparece a la derecha de **Placement**

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-48.png|width=300px]]

Se nos abre un diálogo nuevo, donde tenemos acceso a las **coordenadas x,y,z** del objeto:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-49.png|width=500px]]

Pinchamos en la que queramos cambiar, por ejemplo la **y**. Usamos la rueda del ratón para incrementarla o decrementarla. Veremos cómo el cylindro se desplaza a lo largo del eje y

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-50.png|width=500px]]

Una vez que lo tenemos en la nueva posición, es **muy importante apretar el botón de ACEPTAR**

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-51.png|width=500px]]

El diálogo se cerrará y la **nueva posición** del cilindro quedará **fijada**

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-52.png|width=500px]]

En esta **animación** se puede ver cómo se mueve en el eje x, y, z

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-53.gif|width=500px]]

## Borrando objetos

Para borrar un objeto primero **lo seleccionamos**:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-53.png|width=500px]]

A continuación le damos al botón derecho, bien en la ventana 3D o en el nombre del objeto en la izquierda:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-54.png|width=500px]]

Seleccionamos la opción de **borrar**, o bien pulsamos la tecla **Supr**. El objeto desaparece

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-55.png|width=500px]]

## Colocando más objetos

Utilizando los iconos amarillos de la parte superior, podemos colocar más objetos: **cubos**, **cilindros**, **esferas**, **conos** y **toros**

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-56bis.png|width=300px]]

Vamos a añadir primero un **cubo**:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-56.png|width=500px]]

Y a continuación un **cilindro**:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-57.png|width=500px]]

Vemos que se **superponen**, porque ambos están en el origen, pero en la parte de la izquierda podemos ver que en la lista de objetos hay 2: cubo y cilindro.  Si ahora colocamos otro cubo más:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-58.png|width=500px]]

no lo veremos en el 3D, porque está justo superpuesto con el anterior. Sin embargo, en la **ventana de la izquierda** sí aparece su nombre: **cubo001**

Para verlo tenemos que **desplazarlo**, como ya sabemos. Editamos su propiedad **Placement** y lo situamos en las coordenadas **x = 9**, **y = 13**, por ejemplo:

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-59.png|width=500px]]

Hacemos lo mismo con el **resto de objetos**: los colocamos y los deplazamos a diferentes posiciones para poderlos ver todos juntos, sin que se superpongan

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-1/freecad-60.png|width=500px]]

# Actividad 2: Fusionando y vaciando objetos

Hay muchas técnicas para diseñar en 3D. Una de ellas es conocida como **Geometría constructiva**, que se basa en utilizar **cuepos simples**, como cubos, cilindros, esferas, toros... para construir otros más complejos mediante **operaciones** de **unión** y **diferencia** (también denominadas fusiones y vaciados)

En esta actividad modelaremos en 3D un **pacman** y un **fantasma**

## Pacman

Partimos de un **documento nuevo** en Freecad, con el escenario **Part** seleccionado. Colocamos un cilindro y cambiamos sus propiedades: **radio de 20mm** y **altura de 4mm**. Será el cuerpo del pacman

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-01.jpg|witdh=500px]]

Cambiamos la propiedad **angle** para que el cilindro se abra. Ponemos por ejemplo un valor de 315 grados. Será la **boca** del pacman

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-02.jpg|width=500px]]

Para hacer el **ojo** colocamos otro **cilindro**

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-03.jpg|width=500px]]

Y lo **desplazamos** hacia la posición donde queremos que esté el ojo. En este ejemplo se ha puesto en las coordenadas **x=-4**, **y=11**, **z=-2**

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-04.jpg|width=500px]]

Asegurarse que **el cilindro atraviesa completamente la cabeza del pacman**. Es una buena práctica hacerlo

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-05.jpg|widht=500px]]

Ahora realizaremos la **operación de resta**. A la cabeza del pacman le quitamos el cilindro, generando un **vaciado* que será el ojo. **Primero seleccionamos la cabeza del paman** y luego, manteniendo la **tecla control pulsada**, el cilindro, de forma que queden los dos elementos seleccionados. **¡Es muy importante el orden!! ¡¡Primero se selecciona la cabeza del pacman y luego el cilindro!!**

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-06.jpg|width=500px]]

Pinchamos en el icono de **realizar el corte**:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/Freecad-icono-diferencia.png)

y nos aparece nuestro ojo

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-07.jpg|width=500px]]

Cambiamos el color a **amarillo** para que quede más realista

[[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-08.jpg|width=500px]]

## Fantasma: Unión y diferencia

La siguiente figura que haremos será el **fantasma**. Para crear su cuerpo utiliaremos la **operación de unión** entre un cilindro y una caja

Partimos de un documento nuevo, con los ejes de referencia colocados y el **escenario part** seleccionado

Colocamos una **caja** y cambiamos sus dimensiones a **40mm**, **40mm**, **4mm**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-09.jpg)

A continuación colocamos un **cilindro**, de **20mm** de radio y **4mm** de altura

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-10.jpg)

Lo desplazamos a la posición **x=20mm**, **y=40mm**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-11.jpg)

Seleccionamos los dos objetos:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-12.jpg)

y hacemos una **unión**, pinchando en este **icono**:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/Freecad-Icono-union.png)

Obtenemos el **cuerpo del fantasma**:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-13.jpg)

Ahora hacemos la parte inferior. **Colocamos un cubo** y cambiamos su dimensión en x (length) a 8mm:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-14.jpg)

Lo desplazamos a la posición **x = 2mm**, **y = -1mm**, **z = -1mm**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-15.jpg)

Colocamos otra caja igual que la anterior, con las mismas dimensiones, y lo movemos a **x = 15**, **y = -1**, **z = -1**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-16.jpg)

Y una tercera también igual, pero en **x = 29mm**:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-17.jpg)

Seleccionamos los 3 cubos, en la ventana de la izquierda, con la tecla Control apretada

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-18.jpg)

Y aplicamos otra **unión**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-19.jpg)

Seleccionamos ahora el cuerpo del fantasma primero, luego las 3 cajas anteriores:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-20.jpg)

y aplicamos una **diferencia**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-21.jpg)

Colocamos **2 cilindros** que usaremos para los ojos. Desplazamos uno a la posición **x = 13mm**, **y = 41mm**, **z = -2mm**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-22.jpg)

El otro en las mismas coordenadas pero cambiando x por **x = 39mm**

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-23.jpg)

Hacemos la unión de los dos cilindros

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-24.jpg)

Y por último hacemos la diferencia entre el cuerpo del fantasma y los cilindros, para vaciar los ojos:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-25.jpg)

Le damos un **color** al fantasma, por ejemplo rojo:

![](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-2/pantallazo-26.jpg)

# Actividad 3: Proyecto libre

En esta actividad se les deja que practiquen realizando un proyecto libre

| [[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-3/foto-01.jpg|width=400px]]   |  [[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Sesion-4-foto-01.jpg|width=400px]]  |
|---|----|
| [[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-3/foto-02.jpg|width=400px]]   |  [[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/sesion-4/Actividad-3/foto-03.jpg|width=400px]]  |

# Autores

![](https://github.com/TecnoLab/Objetos-3D/raw/master/wiki/LogoTecnolab.png)

* [Daniel Cañaveral](https://es.linkedin.com/in/daniel-ca%C3%B1averal-g%C3%A1lvez-38b74187) - [Tecnolab](http://tecnolab.larueca.info/) - La Rueca Asociación
* [Juan González (Obijuan)](https://github.com/Obijuan) -  [Tecnolab](http://tecnolab.larueca.info/) - La Rueca Asociación

# Licencia

![](https://github.com/TecnoLab/Objetos-3D/raw/master/wiki/attribution-share-alike-creative-commons-license.png)

[Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

# Información adicional

* [Los gif animados se han creado usando la aplicación Silentcast](http://www.atareao.es/ubuntu/como-grabar-video-en-gif-en-ubuntu/#)

