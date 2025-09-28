***
### Administración de memoria

-> A la hora de desarrollar un microkernel, es importante entender con qué debemos empezar a trabajar para inicializar el desarrollo.
* Memoria.

*¿Dirección lógica? ¿Dirección virtual? ¿Dirección física?*

**Dirección física:** Cuando un procesador quiere acceder a memoria, lo que debe hacer es escribir en el buffer de direcciones (el carril), el valor de la dirección a la que quiere acceder.
	-> Puede ser acceso a memoria **ROM** o **RAM**.
	-> Se quiere acceder a una ubicación física del procesador.

* En nuestros programas e implementaciones, nosotros **NO MANEJAMOS** las direcciones físicas directamente.
* Utilizamos representaciones/abstracciones del valor numérico (físico) del procesador para simplificarnos la vida (ej: 0x7777ffff, rdx, rcx, representa abstractamente una porción memoria física).

**Dirección lógica:** Es la dirección de memoria *abstracta* que utiliza el programador en el código. Se utiliza en lugar de referirnos a la dirección de hardware, una etiqueta que ilustra "lo que pasa" en esa dirección.

**Dirección virtual:** Dependiendo del procesador $\text{dirección virtual} \equiv \text{dirección lógica}$.

**Memory Management Unit (MMU)**
* Todo procesador tiene una MMU (algunos dicen que si no tiene MMU no se puede instalar linux etc.)
*  En la jerga, es la que se encarga en mapear una Dirección Lógica y la Dirección Física.
* Es una herramienta fundamental en un sistema operativo para la implementacion del modelo de procesos (es decir, como se administra la ejecución de ciertas tareas).
	* Cada tarea tiene asignada una región de memoria (o más) para su código o datos.
	* Cuando el scheduler retoma la ejecución de una tarea, la MMU mapea un espacio de direccionamiento lógico a una región de memoria **FISICA** y exclusiva para dicha tarea.
	* Esa tarea (proceso) tiene su espacio de memoria físico exclusivo y se protege del resto de las taeras.
	
#### Administración de Memoria con MMU
***
Cuando pedimos memoria (por ejemplo en C, *calloc, malloc, free*) estamos requiriendo espacios de memoria para una cierta tarea. El procesador se encarga de segmentar esa memoria para devolvernos a nosotros una dirección para dicha tarea.

Existen dos formas de dividir la memoria en bloques:
	-> Paginación.
	-> Segmentación

**Segmentación**
* x86 divide la memoria en cuatro segmentos distintivos:
	-> **CS:** Code Segment
	-> **SS:** Stack Segment
	-> **DS:** Data Segment
	-> **ES:** Extra Segment

* Cada uno de estos segmentos contiene un *offset* a una tabla de descriptores. 
* Contiene un bit a una tabla global o local.

 


**Paginación**

#### Organización de la memoria

* Los procesadores IA-32 organizan la memoria como una secuencia de bytes, direccionable a través del Bus de Address.
* La memoria que se conecta *directamente* a este Bus, se la denomina **memoria física**.
* El espacio de direcciones (o conjunto de direcciones) son todas aquellas porciones de memoria física que se pueden acceder => **direcciones físicas**.

Con el procesador 80(2)86, aún un procesador de 16 bits, se introdujo un nuevo modo de trabajo dentro de la arquitectura IA-32: **Modo Protegido**.

Con la aparición de extensiones a 64 bits, los procesadores de 32 bits dejan de tener preponderancia aunque el Modo Protegido no pierde popularidad.

En algún momento, se espera que todo pase a funcionar en 64 bits (conocido como Modo Legacy).

#### Traducción de direcciones

Los procesadores, en **Modo Protegido** generan una *dirección física* en el Bus de Direcciones mediante un proceso de *traducción*.
1. Traslación de una dirección lógica -> lo traducen a una dirección lineal.
2. Paginación del espacio lineal -> lo traducen de una dirección lineal a una dirección física (podemos traducirlo directamente o no). 

**Traslación de una dirección lógica**
* El procesador debe tener la capacidad de especificar a cada proceso, donde empieza cada uno de sus segmentos y donde termina (por ende, su tamaño).
* La dirección de comienzo de un segmento es de 32 bits en modo protegido.
* Es decir, a lo  sumo puede un segmento tener el máximo valor de desplazamiento (un valor de 32 bits también en modo protegido).
* Es lógico pensar que algunos bits también sean de control.

#### Unidad de Segmentación

-> La MMU de intel, tiene una unidad de segmentación (trivial en modo real => segmento $\times$ 16 (bits) + offset). Ahora guardamos a partir de estructuras de datos que contienen ...

*¿Cómo se interpreta la información dentro de un registro de segmento?*

![[Pasted image 20240531150622.png]]

* **RPL** (2 bits): Dos bits menos significativos. Nos permite aclarar el nivel de privilegio que tiene un proceso que accede al segmento en particular.

* **Table Indicator** (1 bit): Identifica que tabla de descriptores debe buscar el segmento seleccionado.

* **Index** (13 bits): Se utiliza como índice en la tabla de descriptores. Corresponde que *index* = **n** es el n-ésimo elemento de la tabla. Como son 13 bits, puede alojar $2^{32}$ descriptores.

