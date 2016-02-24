#Analizadores de código y JRebel

Imaginemos que somos miembros de un equipo de desarrollo. Nos encontramos creando cierto software y en un momento determinado nos planteamos **_analizar estáticamente el código_**. ¿A qué nos referimos con esto?, ¿qué vamos a hacer exactamente?, ¿en qué consiste esta tarea?


#####"El análisis estático del código es el proceso de evaluar el software sin ejecutarlo"

Es, por tanto, una técnica que se aplica directamente sobre el código fuente tal cual, sin transformaciones previas ni cambios de ningún tipo. La idea es que, en base a ese código fuente, podamos obtener información que nos permita mejorar la base de código manteniendo la semántica original.
El analizador estático de código, para ello, recibirá el código fuente de nuestro programa, lo procesará intentando averiguar qué es lo que queremos que haga y nos dará sugerencias con las que poder mejorar ese código.

Muchas veces encontrar errores en el software puede convertirse en una tarea un poco complicada. En los últimos años se han desarrollado técnicas efectivas para hacer código cada vez mejor estructurado y fuerte. En este tutoría nos enfocaremos en dos herramientas específicamente: FindBugs y PMD.

####Requisitos

* Netbeans IDE 8.0.2
* Pluggin EasyPMD
* FindBugs
* JRebel plugin


***

###Que es FindBugs?

**FindBugs** es una herramienta de código abierto que nos ayuda a la detección de errores en nuestros proyectos de Java. **FindBugs** se encarga de buscar instancias de código que puedan afectar la eficiencia del código, estas coincidencias son llamadas "patrones de error". **FindBugs** hace uso del análisis estático de código para examinar las instrucciones y encontrarle coincidencia con una lista de mas de 200 "patrones de error" tales como **_null pointers, ciclos infinitos, mal uso de las librerías de java, ... etc._**

####FindBugs en Netbeans

Ejecutar **FindBugs** en Netbeans es realmente sencillo. Lo que tienes que hacer es seleccionar tu proyecto, vas a la barra de menú y seleccionas **_source_** y luego **_inspect_** veras las siguiente ventana:

La instalación es muy sencilla, selecciona FindBugs en las opciones de configuración y click en **_install_** 
**> Install->Next->Aceptar los términos de la licencia-> Install->Finish** 
Luego veras una ventana como esta: 

![](https://github.com/FsTechTeam/AnalizadoresCodigo/blob/master/Captura.de.pantalla.2016-02-23.a.las.11.59.03.p.m.png?raw=true)

Una vez instalado FindBugs presionas **_Inspect_**

####Tipos de patrones de error que **FindBugs** puede encontrar:

* Malas practicas de codificación
* Correcciones
* Codificación Maliciosa
* Vulnerabilidades
* Correcciones en programación de hilos
* Eficiencia del código
* Seguridad


###Que es PMD?
**PMD** es un analizador estático de código que utiliza unos conjuntos de reglas para identificar problemas dentro del software, ya sean posibles bugs, código muerto, duplicado, etc. La importancia de esta herramienta es que podemos entregar un producto de calidad a nuestros clientes, ya que dentro de sus reglas se encuentra incluido las buenas practicas de programación con Java.

####Instalar el plugin en Netbeans
Ve a la barra de menú ->tools->plugins->available plugins ->EasyPMD->Seleccionar-> install ->Aceptar términos ->Finish-> restar IDE NOW 
![](https://github.com/FsTechTeam/AnalizadoresCodigo/blob/master/Captura.de.pantalla.2016-02-24.a.las.12.42.38.a.m.png?raw=true)

![](https://github.com/FsTechTeam/AnalizadoresCodigo/blob/master/Captura.de.pantalla.2016-02-24.a.las.12.42.43.a.m.png?raw=true)


####Configuración 
Añadimos todas las reglas y filtros por las que pasara nuestro código: 
![](https://github.com/FsTechTeam/AnalizadoresCodigo/blob/master/Captura.de.pantalla.2016-02-24.a.las.12.38.36.a.m.png?raw=true)

Una vez hecho esto seleccionamos el proyecto o archivo del proyecto que queramos analizar nos vamos a la barra de menú, seleccionamos **_Windows_** luego click en **_Action Items_**

###JRebel
**JRebel** es una herramienta de productividad que permite a los desarrolladores recargar cambios hechos en el código instantáneamente evitando así la recopilación, reinicio y la recarga del proyecto como normalmente se hace. **JRebel** permite a los desarrolladores hacer mas en la misma cantidad de tiempo y sin perder la concentración y recursos, con esta herramienta se acabaron las largas esperas de compilación.




