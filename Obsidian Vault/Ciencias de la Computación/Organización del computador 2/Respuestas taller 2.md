***
$1)\ \text{¿Qué entienden por convencion de llamada? ¿Cómo está definida en la ABI de System V para 64 y 32 bits?}$ 
>[!Respuesta]
>La convención de llamada se define como un acuerdo entre partes a la hora de realizar tanto llamados a funciones implementadas tanto en C como en ASM como a la hora de recibir la información pasada por el usuario.
>La ABI de System V para 64 y 32 bits define el pasaje de parámetros a partir del uso de registros particulares. Dada una función, la ABI define:
> -> Los parámetros enteros se pasaran de izquierda a derecha a partir de los registros RDI, RSI, RDX, RCX, R8, R9.
> -> Si no tuvieramos más registros, los mismos se pasan de derecha a izquierda por medio de la pila pusheandolos.
> -> Los parámetros de tipo punto flotante se reciben utilizando registros especiales XMM de 16 bytes, es decir, XMM0 ... XMM7 respectivamente.

$2) \ \text{¿Quién toma la responsabilidad de asegurar que se cumple la convención de llamada en `C`?}$ $\text{¿Quién toma la responsabilidad de asegurar que se cumple la convención de llamada en `ASM`?}$
>[!Respuesta]
>La convención de llamada se define como un acuerdo entre partes a la hora de realizar tanto llamados a funciones implementadas tanto en C como en ASM como a la hora de recibir la información pasada por el usuario.
>Existen múltiples convenciones para definir este intercambio, en particular utilizamos la ABI de System V para 64 y 32 bits. La misma define 
> 

$3) \ \text{¿Qué es un stack frame? ¿A qué se le suele decir **prólogo y epílogo**?}$
>[!Respuesta]
>La región del stack o stack frame es una porción de la memoria determinada a partir de la dirección contenida por los registros RBP (Base pointer), RSP (Stack pointer). El registro RBP guarda la ubicación de la base de la pila y el RSP el tope de la pila. Recordar que el RSP aumenta a porciones de la memoria más baja, poniendo siempre valores a partir del tope de la pila.
>El prólogo y el epílogo son dos porciones de nuestro código asignadas a realizar dos operaciones fundamentales en el mantenimiento de la pila; preparación del stack frame a partir del push del RBP de la función invocadora y alineación de la pila, limpieza del stack frame a partir de pops respectivos hechos en el epilogo para devolver la pila en el estado inicial.

$4) \ \text{¿Cuál es el mecanismo utilizado para almacenar **variables temporales**?}$
>[!Respuesta]
>La convención ABI define como variable temporal a aquellos valores guardados en determinados registros tales que una función no puede garantizar que se preserve, tras su ejecución, el valor de tales registros como ingresaron a la función. Estos registros son:
>-> RAX.
>-> RDI, RSI, ..., R9, R10, R11.
>Como estos registros son **caller-saved**, la función que llama (llamadora) es responsable de guardar el contenido de estos registros si se quiere conservar sus valores para después de la llamada.


$5) \text{¿A cuántos bytes es necesario alinear la pila si utilizamos funciones de `libc`?}$ $\text{¿Si la pila está alienada a 16 bytes al realizarse una llamada función, cuál va a ser su alineamiento}$ $\text{al ejecutar la primera instrucción de la función llamada?}$
