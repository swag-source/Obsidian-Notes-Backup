***
**Respuestas taller**
*Jerga*
* Contexto = "Espacio de direcciones virtuales de un proceso, registros, información del mismo".

**Primera parte**
***
**1.** Si queremos definir un sistema que utilice sólo dos tareas, ¿Qué nuevas estructuras, cantidad de nuevas entradas en las estructuras ya definidas, y registros tenemos que configurar?¿Qué formato tienen? ¿Dónde se encuentran almacenadas?

*En la estructura de la GDT, teníamos definido entradas para segmento de código, datos, nulo. Dado que queremos definir un sistema que utilice sólo dos tareas, debemos definir 2 entradas nuevas para tarea (es decir, una TSS - Task Segment Selector para cada tarea nueva) donde se almacenará el estado y datos de cada tarea ejecutada actualmente.*


**2.** ¿A qué llamamos cambio de contexto? ¿Cuándo se produce? ¿Qué efecto tiene sobre los registros del procesador? Expliquen en sus palabras que almacena el registro **TR** y cómo obtiene la información necesaria para ejecutar una tarea después de un cambio de contexto.

*A la hora de realizar un intercambio entre dos tareas, es importante entender que ambas tareas son "dos mundos distintos" y por ende su contexto es diferente (valores de registros, etc.). Cuando el procesador se encarga de realizar un intercambio de tareas, ocurre un cambio de contexto, es decir, modifica y guarda los valores de registros en un segmento determinado para atender la siguiente tarea junto a su contexto (sin perder información de la tarea anterior). Cada tarea contiene, entre sus registros al **TR (Task Register)** quien se encarga de almacenar el selector de segmento para la tarea en ejecución, en particular el Segmento de Tarea actual (TSS de la tarea).*

*La forma en la que se obtiene la información necesaria para ejecutar una tarea luego de un cambio de contexto es mediante el EIP de la tarea que comencemos a ejecutar. Esta tarea, la cual contiene información de contexto en su TSS, contiene el EIP (Instruction Pointer) de la siguiente tarea que deberá ejecutar luego de ser cargada en CPU.* 

**3.** Al momento de realizar un cambio de contexto el procesador va almacenar el estado actual de acuerdo al selector indicado en el registro **TR** y ha de restaurar aquel almacenado en la TSS cuyo selector se asigna en el _jmp_ far. ¿Qué consideraciones deberíamos tener para poder realizar el primer cambio de contexto? ¿Y cuáles cuando no tenemos tareas que ejecutar o se encuentran todas suspendidas?



**4.** ¿Qué hace el scheduler de un Sistema Operativo? ¿A qué nos referimos con que usa una política?

*El scheduler de un Sistema Operativo es una tarea encargada en la administración de ejecución de tareas del CPU. Dado que constantemente nuestro CPU se encuentra ejecutando una tarea (sea Idle o proceso genérico), el scheduler debe aplicar una política de atención de tareas, tanto para la prioridad de la tarea que atenderá luego, como la información necesaria para realizar el cambio de contexto entre tareas.*

**5.** En un sistema de una única CPU, ¿cómo se hace para que los programas parezcan ejecutarse en simultáneo?

*El CPU a la hora de ejecutar múltiples tareas y simular simultaneidad, es necesario entender la forma en la que estos programas son atendidos. Cada vez que recibimos una interrupción de reloj (tick de reloj), nuestro scheduler realiza un intercambio de tarea a la siguiente tarea que deba atender, determinada por la política de cambio de tareas de nuestro scheduler. Dado que un procesador regular trabaja a una frecuencia de 2.5 GHz (2.5 billones de ciclos por segundo), y por cada interrupción atendemos una tarea distinta, dada esta frecuencia es imperceptible el cambio entre tareas al tiempo humano y por esta razón los programas parecen ejecutarse en simultáneo.*


**Segunda parte**
***
**11.a.**  *Tenemos nuestra siguiente rutina de atención de reloj, la cual se encarga de atender, por cada tick de reloj (en nuestro caso sería la interrupción que nos llega), la siguiente tarea determinada por el scheduler. Recordemos que nuestro scheduler tiene una política Round Robin => Atiende secuencialmente la tarea siguiente.*

```
global _isr32
  
_isr32:
  pushad // Pushea los registros de propósito general EAX, ECX, EDX, EBX, ESP (valor original), EBP, ESI y EDI. 
  call pic_finish1 // Avisa que hemos atendido la interrupción
  
  call sched_next_task // Consulta al scheduler cual es la siguiente tarea que deberá atender.
  
  str cx // Guarda en memoria el valor de la tarea actual (leyendo del TR).
  cmp ax, cx // Se pregunta: ¿es la siguiente tarea la misma que la actual?
  je .fin // Si es la misma: no atiendo la siguiente tarea (pues es la actual).

  // Caso en que no es la misma tarea la que el scheduler tiene a continuación.
  
  mov word [sched_task_selector], ax (1)
  jmp far [sched_task_offset]
  
  .fin:
  popad
  iret
```

(1) *Movemos el selector de segmento al lugar que ocupa sched_task_selector en memoria, luego hacemos el jmp far sched_task_offset. Esto se debe a que el cambio de tarea exige la lectura de 48 bits : 16 son del selector de segmento de la tarea proxima a ejecutarse, y los otros 32 son el offset en la tss. El tema es que el offset poco importa, eso es porque al cambiar de contexto, se cargan los registros con los valores de la nueva tarea (con su respectivo EIP) por ello, la tarea continuara en donde apunte su EIP. Es importante notar que va a leer los 48 bits que por endianess estan acomodados de forma extraña en memoria, pero funciona asi.*

**11.c.** ¿A dónde regresa la ejecución (**EIP**) de una tarea cuando vuelve a ser puesta en ejecución?

*Cuando ejecutamos una tarea1 (por ejemplo), recibimos una interrupción de reloj y atendemos la interrupción de reloj, nuestra rutina pasa a la siguiente tarea a partir del far jmp que determina el sched_task_offset. Al ejecutar esta instrucción, observemos que el EIP se encuentra posicionado sobre la etiqueta .fin*

*Al realizar este cambio de tareas, el EIP de la tarea1 quedó fijo en la etiqueta fin y una vez que se retome el contexto de ejecución de esa tarea1 (tras haber atendido las otras tareas), retomará su ejecución a partir de tal etiqueta, la cual es apuntada por el EIP de la tarea que dejamos pendiente.*


**12.a.** En los archivos **sched.c** y **sched.h** se encuentran definidos los métodos necesarios para el Scheduler. Expliquen cómo funciona el mismo, es decir, cómo decide cuál es la próxima tarea a ejecutar. Pueden encontrarlo en la función _**sched_next_task**_.

*Previo a entender cómo nuestro scheduler decide la siguiente tarea a ejecutar, es necesario ver la estructura del mismo.*

*Nuestro scheduler contiene 2 campos de estructura:*
* Selector de la tarea.
* Estado de la tarea (Si es ejecutable, si está pausada o si es un slot free).

*Cuando recibimos una interrupción de reloj en nuestra ejecución, la rutina de atención de reloj realiza un llamado a la función **sched_next_task** la cual consulta a nuestro scheduler cual es la siguiente tarea a ejecutar.*

*Para esto, recorre desde la siguiente tarea (i+1) hasta la última tarea verificando cual es efectivamente la siguiente tarea que se puede ejecutar. Luego, determino mi valor de "current_task" en el indice de la siguiente tarea ejecutable. Una vez que verificamos si la siguiente tarea es ejecutable, si efectivamente lo es, pisamos el valor de la tarea actual por el índice de la tarea actual y devolvemos el selector de la tarea correspondiente.*

**Tercera parte**
***
**14.a.** ¿Qué está haciendo la función _**tss_gdt_entry_for_task**_?

*La función "tss_gdt_entry_for_task" se encarga en definir adecuadamente el descriptor de segmento correspondiente en la GDT para la tarea particular que estemos creando. Para ello, previamente tuvimos que haber definido correctamente la TSS para esa tarea en particular, mediante "tss_create_user_task" quien crea una tarea a nivel de usuario. También fue necesario previamente determinar a mi scheduler que la tarea en cuestión pueda ser atendida durante el ciclo round robin en nuestra rutina de atención de reloj.*


**14.b.** ¿Por qué motivo se realiza el desplazamiento a izquierda de **gdt_id** al pasarlo como parámetro de _**sched_add_task**_?

Al principio vimos que sched_add_task necesita el selector de segmento de la tss. Si miramos la estructura de este, son 16 bits, pero el indice de la GDT solamente son 13, por ello nos movemos 3 a la derecha. 

**Cuarta parte**
***
**18.** Analicen el _Makefile_ provisto. ¿Por qué se definen 2 "tipos" de tareas? ¿Como harían para ejecutar una tarea distinta?

**19.** Mirando la tarea _Pong_, ¿En que posición de memoria escribe esta tarea el puntaje que queremos imprimir? ¿Cómo funciona el mecanismo propuesto para compartir datos entre tareas?

*Nuestra función update_share_record_score nos dice la ubicación en memoria del puntaje donde querremos acceder para devolverselo al usuario. El mecanismo propuesto para compartir datos entre tareas es el siguiente:*
- *Cuando un proceso requiere una página que no está en memoria física (page fault).*
- *El sistema operativo localiza la página en el almacenamiento secundario.*
- *Carga la página en un frame de memoria física.*
- *Actualiza la tabla de páginas.*
- *Reinicia la instrucción que causó el fallo.*
- *Múltiples procesos pueden mapear las mismas páginas físicas.*
- *Las páginas se marcan como compartidas en las tablas de páginas.*

```
void update_shared_record_score(pong* pong) {
...
uint32_t* current_task_record = (uint32_t*) (SHARED_SCORE_BASE_VADDR + ((uint32_t) task_id * sizeof(uint32_t)*2));
...
}
```
