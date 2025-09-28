***
Clase de hoy vamos a ver:
* **Nociones de System Programming**
* **Modo Real y Modo Protegido**
* **Pasaje a Modo Protegido**

**¿Qué es el System Programming?**
***
Podemos entender al System Programming como una abstracción para el programador en base a los recursos disponibles.

**Características del System Programming**
***
* Programado mayormente en C y ASM.
* No tenemos *runtime library (libc, printf, fopen)*. Nos estamos moviendo directamente con llamadas al sistema (Syscall).
* Dificultar a la hora de *debuggear* $\implies$ Utilizamos QEMU, pero en un sistema real es muy dificil.
* No hay formato binario definido (no hay concepto de *archivo*).

**Estamos parados arriba del microprocesador :( todo lo que nos provee un OS ahora no está**

**Nociones a ver**
***
* **Manejo de memoria:** Segmentación y Paginación
* **Manejo de interrupciones y excepciones**.
* Conmutación de tareas

**GDT: Global Descriptor Table**
***
* **Tabla** en memoria donde **cada entrada es de 8 bytes**.
* El primer descriptor de la tabla siempre es **NULL**.

Define alguno de los siguientes descriptores:
* **Descriptor de segmento de memoria** (S = 1)
* Descriptor de Task State Segment (TSS) (S = 0)
	* Guarda el estado de una tarea y sirve para intercambiar tareas.
* Descriptor de call gate (S = 0)
	* Permite transferir control entre niveles de privilagios (no usada)
* Descriptor de LDT (S = 0)

**Unidad de Segmentación**
***
Tenemos dos direcciones:
* **Dirección lógica**: Describe el segmento que estaremos eligiendo.
* **Offset**: Una vez seleccionado el segmento, se le suma la dirección efectiva (lógica) para obtener la *dirección lineal* (la que está en el procesador físicamente).


**Selector de Segmento**
***
![[Pasted image 20240531150622.png|500]]
$\implies$ (bits 1:0): Privilegio necesario para acceder a tal segmento.
$\implies$ (bit 2): Indicador del tipo de tabla que accedemos.
$\implies$ (bit 15:3): Indice de offset

**Requested Privilege Level (RPL)**
* Al principio lo vamos a determinar en 0.
* Mínimamente tenemos que tener cargado el CS (Code Segment), SS (Stack Segment), DS (Data Segment).

**Descriptor de Segmento**
***
![[Pasted image 20241009141252.png|500]]
* **G:** nos indica si el limite del segmento lo leeremos en bytes (0), sino (1), leeremos el límite en páginas de 4k $\implies$ 4kb * 1mb $\implies$ 4gb.
* **TYPE:** nos indica 

**Modo Real y Modo Protegido**
***
* **Modo real:** es el modo en que arrancan **todos** los x86, después de un power-up o reset.
* **Modo protegido:** estado nativo del procesador (queremos salir rápido del modo real)
	* Nos provee de las facilidades que el usuario necesita en 
	* Intel sigue booteando en *modo real* debido a la compatibilidad.
**Modo Real**
***
* Trabaja por defecto en 16 bits. (nuestros registros son de 16 bits)
* Podemos direccionar hasta 1MB en memoria.
* Los modos de direccionamiento son más limitados que en modo protegido.
* No hay protección de memoria.
* AX, CX y DX no son de propósito general (o sea, no podemos acceder de la siguiente manera $\text{[AX], [BX], [CX]}$)
* Tenemos Registros de Segmento (CS, DS, SS).

**Pasaje a modo protegido**
***
-> *Bootloader*
-> *Armado de la GDT*
-> *Pasaje a modo protegido*

**Bootloader**
* La CPU ejecuta código que reside en la memoria flash de la BIOS (es código que está embebido en la BIOS).
* El CPU busca siempre la primera instrucción de subida en la misma dirección de memoria (está hardcodeada).
* Los programas que empiezan deberán estar en *modo real* y luego ese código modificar el estado para pasar a modo protegido.

**Paso a paso**
0) Completamos los valores de la GDT
1) Deshabilitamos interrupciones
2) Cargamos el registro GDTR con la instrucción LGDTR a partir de la dirección base de la GDT
3) Setear el bit PE del registro CR0
	1) MOV eax, cr0
	2) OR eax, 1
	3) MOV cr0, eax
4) FAR JUMP a la siguiente instrucción
	1) JMP $\text{<selector>:<offset>}$
5) Cargo los registros de segmento (DS, ES, GS, FS y SS)

Una vez que hayamos realizado todas las configuraciones previas para pasar a **modo protegido** $\implies$ prendemos el bit 0 (PE - Protected Environment) del registro de control CR0.

![[Pasted image 20241009142748.png|500]]

*¿Por qué se rompería?*
1) *¿Cómo sabemos donde está la GDT?* $\implies$ cargando el registro *GDTR* utilizando la instrucción **LGDTR** (Load Global Descriptor Table Register).

2) *¿Qué tiene la GDT?* $\implies$ al menos un descriptor NULO, un descriptor de DATOS, un descriptor de CODIGO.

3) *¿Cuál es la próxima instrucción a ejecutar?* $\implies$ La instrucción en la dirección CS(segment):EIP(offset).

4) *¿Qué valor tiene que tener CS y cómo lo cambiamos?* $\implies$ 
```
...; Venimos en ejecución en modo real
jmp 0x08:modoprotedido 

; FAR JUMP

modoprotegido:
...; Se ejecuta en modo protegido (se codifica en 32 bits las instrucciones -> eax, edx, etc...)
```


