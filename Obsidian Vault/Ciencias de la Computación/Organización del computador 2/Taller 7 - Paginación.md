***
1. ¿Cuántos niveles de privilegio podemos definir en las estructuras de paginación?

Dentro de nuestras estructuras de paginación podemos definir dos niveles de privilegio. Por un lado, privilegio de nivel 0 => (privilegio a nivel de Kernel o Supervisor) y por otro lado tenemos privilegio de nivel 3 => (privilegio a nivel de Usuario).

2. ¿Cómo se traduce una dirección lógica en una dirección física? ¿Cómo participan la dirección lógica, el registro de control `CR3`, el directorio y la tabla de páginas?


Se tiene la direccion virtual, 32 bits. Esos se dividen en 3 partes :
    - [11:0] offset (para hallar la dire fisica dentro de la 4KB Page)
    - [21:12] indice en la tabla de paginas (Page Table)
    - [31:22] indice en el directorio de paginas (Page Directory)
1. Primero tenemos que obtener la direccion de la Page Directory, para ello vemos en CR3:
    - [2:0] ignored
    - [3] PWT (Page Write-Through): Deshabilita hacer write-back cuando el procesador modifica el page directory 
    - [4] PCD (Page Cache Disable): Deshabilita cachear entradas del page directory
    - [11:5] ignored
    - [31:12] : Número de la página fı́sica donde está el directorio actual
De esos 20 bits altos de CR3 [31:12] tenemos que movernos a la base de la Page Directory.
2. Como vamos a querer leer la entrada, necesitamos el indice. Para ello, miramos en la direccion virtual [31:22] que nos dice este valor. Para capturarlo en limpio lo copiamos y a esa copia le eliminamos los primeros 22 bits (shr 22). Sumamos con el valor de la base para offsetear correctamente y pararnos el la entrada del directorio que nos interesa.
3. Tenemos que acceder a la Page Table. Para ello necesitamos los 20 bits que nos apuntan a la base de la misma y el offset adecuado para pararnos en la entrada que buscamos.
Nos quedamos con los primeros 20 bits del valor de la entrada del directorio y el resto en 0 (basta hacerle un and con 0xFFFFF000) para acceder a la Page Table y luego miramos en la direccion virtual [21:12] que es el offset adecuado para mirar la entrada que buscamos en la Page Table. Sumamos y capturamos la entrada de la Page Table.
4. Queremos ir a la pagina de 4 Kbytes, a su base, de ahi offsetear y obtener la direccion fisica. El primer paso es quedarnos con los 20 bits del valor de la entrada de la Page Table. Para eso la idea es hacer el and con 0xFFFFF000. Y el paso final es sumarle el offset que lo tenemos en la direccion virtual [11:0].  Y finalmente capturamos la direccion fisica.



**Page Directory Entry**
![[Pasted image 20241025145807.png]]
**Page Table Entry**
![[Pasted image 20241025145819.png]]

3. ¿Cuál es el efecto de los siguientes atributos en las entradas de la tabla de página?

- `D:` El bit dirty determina si nuestra página fue escrita anteriormente.

- `A:` Determina si nuestro Page Directory Entry o Page Table Entry fue accedido previamente en algún otro proceso de traducción de dirección virtual.

- `PCD:` Cache Disable. Determina si nuestra direccíon será cacheada o no. 

- `PWT:` Page Write Through. Determina si la página soporta cache-write through 

- `U/S:` User / Supervisor determina los niveles de privilegio necesarios para poder acceder a la página en cuestión. Si U/S = 1, entonces puede ser accedida por cualquiera; caso contrario, solo accedida por un supervisor (privilegio a nivel de Kernel).

- `R/W:` Read Write flag => Representa si la página se encuentra disponible para lectura únicamente o lectura y escritura. 

- `P:` Representa si el siguiente frame se encuentra en memoria física o no. (Present bit) Si una página fue swapeada a disco, no se encuentra en memoria física (RAM) y por ende, P = 0.

4. ¿Qué sucede si los atributos U/S y R/W del directorio y de la tabla de páginas difieren? ¿Cuáles terminan siendo los atributos de una página determinada en ese caso?

5. Suponiendo que el código de la tarea ocupa dos páginas y utilizaremos una página para la pila de la tarea. ¿Cuántas páginas hace falta pedir a la unidad de manejo de memoria para el directorio, tablas de páginas y la memoria de una tarea?

=> *Código de la tarea:* 2 páginas (8 KiB)
=> Pila de la tarea: 1 página (4 KiB).
=> Page Directory: 1 página (4 KiB)
=> Page Table: 1 página (4 KiB)
=> Memoria de una tarea: 5 páginas (20 KiB)

6. ¿Qué es el buffer auxiliar de traducción (_translation lookaside buffer_ o **TLB**) y por qué es necesario purgarlo (`tlbflush`) al introducir modificaciones a nuestras estructuras de paginación (directorio, tabla de páginas)? ¿Qué atributos posee cada traducción en la TLB? Al desalojar una entrada determinada de la TLB ¿Se ve afectada la homóloga en la tabla original para algún caso?

La TLB o *translation lookaside buffer* es una cache destinada a guardar las direcciones virtuales recientemente traducidas. Recordemos que realizar el proceso de traducción de direcciones virtuales es costoso a nivel procesador (debido a la segmentación, paginación y búsqueda en memoria).
Por esta razón, se utiliza la TLB. Al acceder a la TLB, tenemos dos estados posibles (hit => la dirección se encontraba traducida, miss => no se encontró la dirección traducida en la cache).

¿Por qué es necesario purgar la **TLB** cuando se introducen modificaciones en nuestras estructuras? 
Dada que nuestra estructura de la *TLB* almacena la traducción de direcciones virtuales en direcciones físicas, al realizar modificaciones en nuestras estructuras de page tables (modificar permisos, agregar entradas), nuestra TLB no refleja el estado actual de la memoria y por ende:
* Podría devolver direcciones físicas que no mapean correctamente una dirección virtual.
* Procesos podrían acceder a regiones de memoria física que, luego de introducir cambios, no debería tener privilegios de acceso.


