***

### Checkpoint 1

a) La convención de llamada se entiende como la forma de enviar y recibir información usando funciones de usuario. En el caso de la ABI (Interfaz Binaria de Aplicación) de System V para 64 y 32 bits, tenemos dos convenciones de llamada particulares:
=> **Para 64 bits:** Utiliza los registros de propósito general y la pila.
**=> Para 32 bits:** Solo se utiliza la pila.

b) El encargado de que se cumpla la convención de llamada en C es el compilador. En Assembler es el programador el encargado de cumplir la convención.

c) El **Stack Frame** es la región delimitada por el puntero EBP (Base Stack Pointer) y el ESP (Register Stack Pointer) en la arquitectura de 32 bits y en 64 bits los registros RBP y RSP con las mismas funcionalidades respectivamente. La misma se utiliza para organizar y gestionar el flujo de ejecución y almacenamiento de datos durante la ejecución de una función del programa.
Por otro lado, el **prólogo** es donde se reserva espacio en la pila para datos temporales, agregado de padding y mantenerla alineada a 16 bytes; el **epílogo** es donde restauramos los valores de registros no volatiles y devolvemos la pila a su estado inicial.

d) Las variables temporales se guardan en la pila en posiciones relativas al RBP para poder acceder a las mismas.

e) 


**Ejercicio encontrar llave**
***
$1)$ Realizamos una llamada a *gdb validate_key*.
$2)$ Utilizamos *info functions* para mostrar todas las funciones dentro del binario.
![[Pasted image 20240919212446.png|500]]
$3)$ Colocamos un breakpoint en *print_authentication_message* como indicaba la consigna del ejercicio.

$4)$ Realizamos un *run args* donde *args* representa una clave que utilizamos para probar la validez de nuestra clave.

$5)$ Una vez dentro de la función, hacemos un *backtrace* para ver el stack de llamadas hasta llegar a mi ejecución actual.

![[Pasted image 20240919212719.png | 500]]

$6)$ Nos fuimos metiendo dentro del frame de cada función, imprimiendo valores de registros donde pensamos que podía llegar a estar nuestra clave en función de la convención System V ABI. Por ejemplo, RDI, RSI, etc.

$7)$ Accedimos al stack frame *do_some_more_stuff()* y *do_some_stuff()* donde comenzamos a imprimir posibles ubicaciones para la contraseña.

$8)$ Notamos que en *do_some_more_stuff()* si imprimimos la posición $\text{rbp + 32}$ conseguíamos la ubicación de nuestra clave.

![[Pasted image 20240919213533.png]]

$9)$ Probamos que en definitiva sea la clave correcta.

![[Pasted image 20240919213642.png]]
$\square$