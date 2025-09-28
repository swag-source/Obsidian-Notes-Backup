***
En esta clase se repasaran conceptos como
1. Repaso de interrupciones.
2. Estructura de la IDT (Interrupt Descriptor Table).
3. Interrupción de teclado y clock.
4. Syscalls con interrupciones de software.

*¿Qué son las interrupciones y para qué las usamos?*
* Permite a un agente externo o interno solicitar la interrupción de la ejecución actual para atender un pedido.
	* Polling (verifica constantemente si hay una interrupción).
	* Interrupción (se verifica a partir de un flag).
* La parte solicitante puede pedir al procesador como un recurso al cual quiere tener acceso. 

Cada interrupción es definida a partir de una **identidad numérica para cada interrupción**, utilizando una tabla de descriptores que decide:
* Donde se encuentra la rutina que atiende a esa interrupción (dirección de memoria).
* En qué segmento y nivel de privilegio se atiende la interrupción.
* Qué tipo de interrupción se trata.

*Ej:* Teclado escribiendo es considerado una interrupción.

**Tipos de interrupciones**
* **Excepciones:** serán generadas por el procesador cuando se cumplan condiciones.
	* **Fault:** Condiciones que se pueden dar 
	* **Traps:**
	* **Aborts:** 
* **Interrupciones:**
	* **Externas**, su origen se da en un dispositivo externo, por ejemplo, **reloj y el teclado.**
	* **Internas**, se llama a la interrupción mediante la instrucción *INT* por parte de un proceso.

**Vamos a poder definir nuestras interrupciones en el rango 32 a 255.**

*¿Cómo se implementa el mecanismo asociado a cada tipo de interrupción?*
* Escribimos la rutina de atención a cada excepción/interrupción. Utilizamos **IRET** en lugar de *RET* para volver de tal rutina.
* Definimos la IDT y la cargamos mediante la IDTR.

**Estado de la pila**
Se pushea a la pila previo a atender una interrupción
=> El registro EFLAGS.
=> El registro CS.
=> El EIP (instruction pointer).
=> Puede pushearse un error code.
***
**Estructura de la IDT**
Al igual que en segmentación, el procesador se encargará de designar un mecanismo de atención para la interrupción mediante una tabla IDT (apuntada por IDTR).

Tenemos 3 tipos de descriptores:
* **Compuertas de tarea:** se verá en tareas.
* **Compuertas de interrupción:** interrupt gate. Desactiva el flag de interrupción para que *"no te caiga"* una interrupción en el medio.
* **Compuertas de trampa:** trap gate.  

**Compuertas de la IDT**
![[Pasted image 20241017130754.png]]
* **Offset:** determina la dirección de memoria donde comienza la rutina de atención de interrupción.
* **Segment selector:** Indica que selector debe utilizarse para atender la interrupción.
* **P, DPL:** Present (indica si se encuentra en memoria), DPL indica nivel de privilegio.
* **Bits 8 a 12:**
	* Bit 8/9/10/12: Indican el tipo específico de la compuerta de interrupción.
	* *Bit 11:* Indica si la compuerta es de 32 o 16 bits.

En el siguiente taller vamos a atender dos tipos de interrupciones externas: **teclado y reloj**.
***
**Controlador de interrupciones**
Las interrupciones externas son atendidas por un **PIC** (programmable interrupt controller).

Es externo al procesador pero es necesaria entender su funcionamiento para ver su relación junto al procesador. Es decir, su conexión con el exterior y el interior.

*Instrucción "in":* nos deja escribir en el puerto 20h 21h del PIC1.
*Instrucción "out":* nos deja escribir en el puerto A0h A1h del PIC2.

**Rutina de remapeo**
* Recordemos que tenemos que cambiar en la rutina de remapeo la instrucción 
```
mov al, 8 // cambiamos por mov al, 32 -> 32 <= n <= 255 la interrupcion.
out 21h, al
```

***
**Interrupción de reloj (IMPORTANTE)** 

**Programmable Interval Times (PIT) "El clock"**
*¿Qué es la interrupción de reloj?*

-> Vamos a contar con un componente externo al procesdor que genera una interrupción a intervalos regulares.

-> Fundamental a la hora de implementar el manejo de tareas (como lo vimos en Orga 1). Utilizaremos esta interrupción para conmutar entre la tarea actual y la siguiente **(Scheduling)**.

**Consulta:** Cuando yo estoy trabajando con múltiples interrupciones en simultaneo, el procesador está atendiendo individualmente cada una de las interrupciones y "nos hace parecer" a nosotros que están pasando en simultaneo? Por ejemplo, tipeo y muevo el mouse a la vez e imprimo ocurren en simultaneo, pero a nivel procesador cada evento ocurre individualmente?

*Rta:* Nosotros proponemos intervalos determinados donde el procesador pide pausar ciertas tareas para atender interrupciones. De alguna manera, nosotros por cada vez que el procesador permite atender una tarea, "enchufamos" ahí la interrupción que queremos atender. 


**PIT 8253/8254**
* Propone 3 contadores independientes.
* El CWR (control word register) permite programar el tiempo de cada uno de esos contadores independientemente.
* Su tarea es **generar interrupciones** regulares de tiempo (temporizador).
***
**Keyboard controller**
El teclado es leido mediante el puerto **0x60**.
```
in al, 0x60 <- leemos un scan code
```

El **Scan code** es único para cada tecla:

* Scancode = 0xxxxxxx - **make:** Se está presionando una tecla.
* Scancode = 1xxxxxxx - **break:** Se está soltando una tecla.
* Los xxxxxxx identifican la letra que estamos indicando.
***
**Rutina de interrupciones**
Una vez que se activaron las interrupciones, comenzaran a llegar las interrupciones de reloj (**32**) y del teclado (**33**).

**Código para atender una interrupción externa**
```
_isrXX:
	pushad
	...
	si fuese de teclado, leeríamos el scancode por ejemplo.
	...
	call pic_finish1
	...
	popad
	iret
```

Una vez que atendimos una interrupción generada por el PIC, debemos informarle que ya atendimos esa interrupción. Tenemos la rutina **pic_finish1**.
***
**Repaso de syscalls**
+ Una llamada al sistema o *syscall*, es una forma que tiene el sistema operativo de exponer, mediante una API, las funcionalidades para el usuario.
+ Puede encapsular funcionalidades para manejo de procesos, filesystem, I/O, etc.
+ Este taller utiliza **interrupciones de software**, asociando varias syscalls a una interrupcion en particular. Ej. acceso a una syscall **76**:
```
int 0x4c <- 0x4c = 01001100
```
