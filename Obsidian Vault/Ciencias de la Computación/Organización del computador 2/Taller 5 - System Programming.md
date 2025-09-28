***
**Primera parte: definiendo la GDT**
1. *¿A qué nos referimos con modo real y con modo protegido en un procesador Intel? ¿Qué particularidades tiene cada modo?*

*Rta:* 
Al referirnos a modo real y modo protegido, nos referimos a dos modos de operación que puede tomar nuestro procesador intel para su ejecución.
En primer lugar **Modo Real** nos garantiza el entorno de desarrollo igual al de un procesador 8086 (es decir, un esquema flat donde tenemos a disposición toda la memoria y podemos acceder a cualquier región direccionable).
Todo codigo que se encuentra en *modo real* puede acceder a cualquier segmento de la memoria (no existe la protección de memoria).
1. Anteriormente se interpretaba al código como una sección de memoria donde se accedía directamente y se ejecutaba el código. Esto puede llevar a que se ejecute software malicioso sin ningún tipo de protección.

Por otro lado, **Modo Protegido** se entiende al entorno de desarrollo seguro de nuestro procesador Intel en el cual se provee una extensión de nuestra arquitectura real (anteriormente de 16 bits $\implies$ $2^{16}$ unidades direccionables) a 32 bits con el fin de garantizar *protección de memoria*, *mayor espacio direccionable* y otras funcionalidades que garantizan mayor seguridad al desarrollador.


2. *¿Por qué debemos hacer el pasaje de modo real a modo protegido? ¿No podríamos simplemente tener un sistema operativo en modo real? ¿Qué desventajas tendría?*

*Rta:*
Supongamos que tenemos un programa cargado en memoria que, en modo real, puede acceder a cualquier región direccionable de memoria. Si este programa fuese malicioso, tendría la capacidad de eliminar cualquier archivo importante de nuestra computadora, ya que en **modo real** no existe limitación de acceso a memoria (todo archivo tiene el mismo nivel de **privilegio**).
**Modo protegido**, por otro lado, garantiza que distintos programas únicamente puedan acceder a regiones de memoria donde tenga el privilegio correspondiente. De esta forma, garantiza que un programa $X$ (de nivel 3 en el anillo) no pueda acceder a regiones de memoria de nivel 0 (kernel) y modificar o borrar sus archivos garantizando un amplio nivel de seguridad.
A su vez, recordemos que en *modo real* nuestro procesador no puede ejecutar tareas en simultaneo, es decir, si tuvieramos que correr programas en paralelo sería muy complicada su implementación; algo que actualmente realizamos constantemente.

3. ¿Qué es la GDT? ¿Cómo es el formato de un descriptor de segmento, bit a bit? Expliquen brevemente para qué sirven los campos _Limit_, _Base_, _G_, _P_, _DPL_, *S*.

*Rta:*
La *GDT* (Global Descriptor Table) es una estructura de datos que informa al procesador los distintos segmentos de memoria que disponemos como usuarios.
Esta estructura de datos es accedida mediante un registro especial *GDTR* que apunta al principio de la estructura junto a su límite, donde la estructura se recorre mediante offsets de la dirección base. 
Nuestro primer segmento de la GDT se corresponde al segmento NULL.
Cada uno de estos segmentos que describimos (a partir de un descriptor de segmento) contiene entradas codificadas en 8 bytes (64 bits) donde se determina, para cada segmento:
* Tipo de segmento descripto (*segmento de memoria, segmento de código, segmento de datos*).
* Dirección base del segmento.
* Límite del segmento.
* Privilegios del segmento (mediante el bit de DPL)

*Limit:* Determina el límite de nuestro segmento.

*Base:* Determina los 32 bits lineales donde comienza el segmento descripto.
*G (granularity):* Determina la unidad en la que medimos el límite de segmento. Si G = 0 $\implies$ MiB, G = 1 $\implies$ unidades de 4 KB.

*P (present):* Determina si el registro está presente en memoria o no. Utilizado mayormente en el esquema de paginación de modo protegido.

*DPL (Descriptor Privilege Level):* Determina el privilegio que tiene el segmento que estamos seleccionando (0 a 3 en función del ring).

*S:* Realiza la distinción entre el tipo de segmento que estamos describiendo, es decir, si es un segmento de sistema, datos o código.


4. ¿Qué combinación de bits tendríamos que usar si queremos especificar un segmento para ejecución y lectura de código?

*Bit 8 (Accessed):* 0
*Bit 9 (Read/Write):* 1
*Bit 10 (Expansion)* 0
*Bit 11 (Data/Code)* 1

5. Descriptores de segmento
	1. Segmento para código de nivel 0 de ejecución/lectura.
	2. Segmento para código de nivel 3 de ejecución/lectura.
	3. Segmento de datos de nivel 0 de lectura/escritura.
	4. Segmento de datos de nivel 3 de lectura/escritura.

1. 
	1. Segment Limit (15:00): 0011000100000000
	2. Base Address (15:00): 0000000000000000
	3. Base (23:16): 00000000
	4. Type: 1010
	5. S: 1
	6. DPL: 00
	7. P: 1
	8. Segment Limit (20:16): 0011
	9. AVL: 0
	10. L: 0
	11. D/B: 1
	12. G: 1
	13. Base (31:24): 00000000
2. 
	1. Segment Limit (15:00): 0011000100000000
	2. Base Address (15:00): 0000000000000000
	3. Base (23:16): 00000000
	4. Type: 1010
	5. S: 1
	6. DPL: 11
	7. P: 1
	8. Segment Limit (20:16): 0011
	9. AVL: 0
	10. L: 0
	11. D/B: 1
	12. G: 1
	13. Base (31:24): 00000000
3. 	
	1. Segment Limit (15:00): 0011000100000000
	2. Base Address (15:00): 0000000000000000
	3. Base (23:16): 00000000
	4. Type: 0010
	5. S: 1
	6. DPL: 00
	7. P: 1
	8. Segment Limit (20:16): 0011
	9. AVL: 0
	10. L: 0
	11. D/B: 1
	12. G: 1
	13. Base (31:24): 00000000
4. 	
	1. Segment Limit (15:00): 0011000100000000
	2. Base Address (15:00): 0000000000000000
	3. Base (23:16): 00000000
	4. Type: 0010
	5. S: 1
	6. DPL: 11
	7. P: 1
	8. Segment Limit (20:16): 0011
	9. AVL: 0
	10. L: 0
	11. D/B: 1
	12. G: 1
	13. Base (31:24): 00000000

6. ¿Qué creen que contiene la variable `extern gdt_entry_t gdt;` y `extern gdt_descriptor_t GDT_DESC;`?

*Rta:* La variable `gdt_entry_t gdt` almacena en una estructura. Por otro lado `gdt_descriptor_t GDT_DESC` almacena en sus atributos dos campos:
* Determina la longitud del descriptor de segmento que estamos apuntando.
* Determina la dirección respecto al inicio de nuestra GDT (apuntado por GDTR + offset) necesario para acceder a determinado descriptor de segmento.

9. *Investiguen para qué puede servir la instrucción **cli** en el manual 2.*

10. *Busquen qué hace la instrucción LGDT en el Volumen 2 del manual de Intel. Expliquen con sus palabras para qué sirve esta instrucción. En el código, ¿qué estructura indica donde está almacenada la dirección desde la cual se carga la GDT y su tamaño? ¿dónde se inicializa en el código?*

*Rta:* La instrucción *LGDT* (Load Global Descriptor Table) se encarga de setear la dirección donde tendremos almacenada nuestra estructura de la GDT. La misma carga en el registro *GDTR* (Global Descriptor Table Register) el valor pasado como parámetro y lo almacena como referencia a tal estructura.

13. Investiguen en el manual de Intel _sección 2.5 Control Registers_, el registro CR0. ¿Deberíamos modificarlo para pasar a modo protegido?

*Rta:* El registro de control CR0 queremos modificarlo de tal manera que prendamos (seteamos en 1) el bit P de "Protected Mode" de la siguiente manera: 
```
mov DWORD eax, cr0
or al, 1
MOV DWORD cr0, eax
```


21. *Declaren un segmento adicional que describa el área de la pantalla en memoria que pueda ser utilizado sólo por el kernel. ¿Qué tamaño deberá tener considerando lo descrito en el párrafo anterior? Si el buffer de la pantalla comienza en `0x000B8000`, piensen cuál debería ser la base y el límite* 

*Rta:* Definimos el siguiente segmento de video en función de lo que nos pide el ejercicio. 

1. Segment Limit (15:00): 0x1FFF,
2. Base Address (15:00): GDT_BASE_LOW(VIDEO),
3. Base Address (23:16): GDT_BASE_MID(VIDEO),
4. Type = DESC_TYPE_READ_WRITE,
5. S = DESC_CODE_DATA,
7. DPL = 0,
8. P = 1,
9. Segment Limit (19:16) = GDT_LIMIT_HIGH(GDT_LIMIT_4KIB(VIDEO_SEGM_SIZE)),
10. AVL = 1,
11. L = 0,
12. DB = 1,
13. G = 1,
14. Base Address (31:24) = GDT_BASE_HIGH(VIDEO),

Observemos que para calcular el siguiente límite, realizamos el siguiente procedimiento.
50 * 80 * 2 = 8000 bytes => 8000/4096 = 2KiB (redondeado) => 2 * 4086 (1 KiB) = 8192 - 1 = 8191 = 0x1FFF teniendo en cuenta que tenemos granularidad.

22. *¿Qué creen que hace el método **screen_draw_box**? ¿Cómo hace para acceder a la pantalla? ¿Qué estructura usa para representar cada carácter de la pantalla y cuanto ocupa en memoria?*

*Rta:* 