
$1)$ **Diagrama representativo de estructura**
***
![[Pasted image 20240902221819.png]]

$2)$ **Respuestas preguntas**
***
*Si dentro de una función cualquiera, creamos una lista haciendo* 
*`lista_t* mi_lista = nueva_lista()`, y luego otra haciendo `lista_t mi_otra_lista;` ¿en que segmentos de memoria se alojan las siguientes variables?*

>[!Respuesta]
>$a.$`mi_lista`: La siguiente lista se aloja en la **región del heap** en memoria otorgado a la función en cuestión, ya que $\text{nueva\_lista}$ deberá pedir memoria al OS y por ello será alocada de manera dinámica.
>$b.$ `mi_otra_lista`: Dado que $\text{mi\_otra\_lista}$ es una variable declarada de tipo $\text{lista\_t}$ sin inicializar, la misma se encuentra en la **región del stack** de la función.
>$c.$ `mi_otra_lista.head`: Dado que $\text{mi\_otra\_lista}$ reside en el stack y $\text{mi\_otra\_lista.head}$ es simplemente un puntero (no necesitamos pedir memoria para alocar tal puntero), reside al igual en la **región del stack**
>$d.$ `mi_lista->head`:   Al igual que la estructura, el atributo head de $\text{mi\_lista}$ se encuentra en la **región del heap**.


*¿Y si a la lista `mi_otra_lista` la creamos fuera de cualquier función?*

>[!Respuesta]
>Dependiendo del sector de mi función donde definamos $\text{mi\_otra\_lista}$ será la región donde se guardará en memoria.
>Si la variable la definimos de manera global en nuestro programa, entonces la misma se encontrará en el **data segment** en el caso de que fuese inicializada.
>Si la variable fuese únicamente declarada, entonces la misma se ubicará en el **bss segment**.

**Para cerrar**
***
*¿Por qué cuándo declaramos un string en C no hace falta especificar su tamaño de antemano?*

>[!Respuesta]
> Es importante entender la forma en la que el compilador interpreta la declaración de un string en C.
> Cuando un programador declara un string, por ejemplo, `char[] res = "hola"` el compilador interpreta esta directiva de la siguiente manera "pedir memoria para un string de *len(res)* caracteres y 1 más para el terminador de string". Esta longitud la calcula a partir de un contador automático que utiliza el compilador.
> De esta manera nos aseguramos de no tener que definir a priori el tamaño de un string cada vez que deseamos declararlo.

*Supongamos que ahora nos interesa implementar una función para retornar ambas listas de vocales y consonantes. El lenguaje `C` no nos provee ninguna forma sintáctica de retornar más de un dato de una función. Explorar distintas formas que se podría resolver este problema (al menos dos formas distintas, y que funcionen).*

>[!Respuesta]
> Existen distintas maneras de encarar nuestra solución: **a partir de Structs y otra a partir de punteros.**
> $1)$ Si utilizamos Structs, podríamos definir una estructura (llamemosla foo) que contenga como atributos un campo destinado a las vocales y otro campo a las consonantes. Sabemos que C permite devolver correctamente Structs y por ello podríamos devolverla con la información que necesitemos "empaquetada".
> $2)$ Otra idea sería acceder directamente a memoria de los valores que quisieramos modificar a partir de punteros pasados como parámetro a una función (podríamos hacer una función de tipo *void*). Teniendo la dirección entonces nuestra función se encargaría de retornar los valores de memoria modificados con las vocales y consonantes respectivamente. Podría argumentarse de que modificar regiones de memoria no sería, propiamente, retornar ningún valor en concreto, pero en términos prácticos es un approach que se puede utilizar para nuestra necesidad.





