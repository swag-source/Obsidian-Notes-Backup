***
**Assembly x86**
****



**Convención C y ABI**
***
¿Qué sucede cuando queremos llamar a una función de C desde ASM o a una función de ASM desde C?

* Es decir, queremos ver de qué manera interactúan ambos mundos.

Introducimos la noción de **ABI** (interfaz binaria de aplicaciones)

![[Pasted image 20240829190537.png|400]]

Una ABI define contratos sobre otros elementos que no nos interesan de momento, como por ejemplo:
* Formato de archivos objeto y ejecutables.
* Uso de bibliotecas compartidas
* Parámetros pasados al proceso
* Ubicación de GDT

Las que nos van a importar de momento son:
* Set de instrucciones
* Tamaño de los tipos de datos y su alineación.
* Forma de pasaje de parametros y recibir información del sistema (Convención de llamadas para **System Calls**)
* Enviar y recibir información al usuario (**Convención de llamada**).

**Manejo y administración del stack**
***
*Definición:* Es una **región de la memoria** que empieza en posiciones más altas y crece a posiciones de memoria más bajas.
* **rsp** contiene la menor dirección del stack.
* la pila está **alineada a 8 bytes**.
* 

**PUSH**
* Obtengo el dato del registro que estoy pusheando.
* Decrementa el **rsp** en 8 (bytes).
* Guarda el dato en la dirección apuntada por el **rsp**.

**Transferencia de control**
***
Usamos el stack para dar soporte a las *llamadas* y *retornos* de procedimientos.
* **Llamada** a función: *call etiqueta*.
	->
* Dirección de 
	* *


**Ejercitación**
***

