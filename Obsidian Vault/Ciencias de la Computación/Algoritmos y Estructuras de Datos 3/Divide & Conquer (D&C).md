***
**Algunas características de algoritmos D&C**
* Considerada una de las técnicas más intuitivas y elementales de la programación recursiva/programación.
* Entiende que cada problema puede ser dividido en subproblemas (más pequeños) del mismo tipo que el original.

**Ejemplo típico de D&C (MergeSort):**
![[Pasted image 20240408181203.png | 500]]

*Fórma general:* $F(X)$ es una función que toma una instancia de $X$.
* Si $X$ es suficientemente chico, solucionar el problema de manera ad hoc.
* Si no,
	* Dividir a $X$ en $X_{1}, X_{2}, ..., X_{k}$
	* $\forall i \leq k$, hacer $Y_{i} = F(X_{i})$.

Pero ¿Cómo calculamos la complejidad de un algoritmo de D&C?

**Resolviendo recurrencias**
***
A la hora de resolver recurrencias, estamos buscando un tiempo de ejecución para nuestro algoritmo recursivo, notamos $T(n)$. Tenemos 4 métodos para resolver tales recurrencias:
* **Método de sustitución**
* **Árbol de recursión**
* **Teorema Maestro (principal)**
* **Método Akra-Bazzi**

**Método de sustitución**
***
El metodo de sustitución consiste en plantear una solución propuesta por nosotros y, por medio de inducción, probar que dicha recursión respeta la función que planteamos.

Una vez que encontramos una expresión que satisface nuestra recurrencia, entonces comenzamos planteando cotas $O$ y $\Omega$ para luego llegar a una cota $\Theta$ (no tiene sentido intentar probar directamente $\Theta$ ya que tendríamos que estar buscando constantes especificas).

*Ej:* Supongamos que queremos determinar la complejidad para la siguiente expresión recursiva.
$$T(n) = 2\ T(\frac{n}{2}) \ + \Theta(n)$$
Fijémonos que la recurrencia tiene una pinta similar a merge-sort ya que tenemos un problema que lo partimos en 2 subproblemas de tamaño a la mitad.

El método de sustitución nos permite adivinar la complejidad y probar que $T(n)$ efectivamente cumple esa cota.

$\implies$ Propongo que $T(n) \ \in \ O(n \ log(n))$

Ent. 
$$T(n) \leq c \ n \ log(n), \ \forall n \geq n_0, \ c> 0, \ n_0 > 0$$

Si suponemos por inudcción que esta cota funciona para todo número que sea grande, a lo sumo como $n_0$ y menor que $n$. Se cumple que, si $n \geq 2n_0$, ent. $\lfloor \frac{n}{2} \rfloor \geq n_0.$ 

Sustituimos entonces:
$$T(\lfloor \frac{n}{2} \rfloor) \leq 2(c \ \lfloor \frac{n}{2} \rfloor \ log(\lfloor \frac{n}{2} \rfloor)) + \Theta(n)$$
$$T(\frac{n}{2}) \leq 2(c \ \frac{n}{2} \ log(n) - log(2)) + \Theta(n)$$
$$T(\frac{n}{2}) \leq c \ n \ log(n) - c \ n+ \Theta(n)$$
$$T(\frac{n}{2}) \leq c \ n \ log(n) $$

Como se quería probar.

**Observación:** Si bien es una técnica correcta, rara vez suele probarse que la complejidad de un algoritmo sea tal a partir del método de sustitución. Esto sucede ya que, en la mayoría de los casos, los algoritmos de *Divide and Conquer* suelen tener estructuras **similares** al igual que comportamiento.

Una buena forma de construir una intuición para las cotas $O - \Omega - \Theta$ de un algoritmo consiste en estudiar el árbol de recursión para una función $T(n)$, la cual de hacer muchos ejercicios y conocer las "formas generales", veremos una cota aproximada para nuestra recurrencia.


**Árbol de recursión**
***
En un *árbol de recursión*, cada nodo del árbol representa el costo de dicho subproblema en un conjunto de invocaciones recursivas de tal llamada.

Esta forma de encontrar la complejidad de nuestro algoritmo recursivo es útil para determinar de manera visual cuanto "pesa" por nivel nuestra llamada recursiva. Puede ser una forma de demostración formal el árbol de llamadas recursivas ya que ilustra adecuadamente lo mismo que una demostración formal.

*Ej:* Supongamos que tenemos la recursión $T(n) = 3T(\frac{n}{4}) + \ \Theta(n^{2})$ donde por cada paso recursivo tenemos 3 llamados recursivos de tamaño $\frac{n}{4}$ llamados recursivos con costo $cn^{2}$ cada uno.

Observemos el árbol de llamadas recursivas.

![[Pasted image 20240710013853.png]]
* En nuestro primer llamado, tenemos costo $cn^{2}$ y luego, para el nivel 1, tendremos 3 llamados recursivos de costo $c(\frac{n}{4})^{2}$, sumando los tres tenemos $\frac{3}{16}cn^{2}$.
* Si seguimos este esquema, empezamos a encontrar un patrón para la suma de costos por cada nivel de llamados recursivos (la altura del árbol de llamadas). 

Observamos que para altura $i$, tenemos que cada subproblema es de tamaño $\frac{n}{4^{i}}$. Dado que el tamaño va decreciendo a medida que aumentamos las llamadas, entonces $i \ \in \ \{0,1,2,...,log_{4}(n-1)\}$ con costo $c(\frac{n}{4^{i}})$.

Generalizando, tenemos que:
$$T(n) = cn^{2} + \frac{3}{16}cn^{2} + (\frac{3}{16})^{2}cn^{2} +\quad...\quad+ (\frac{3}{16})^{log_4n}cn^{2} + \Theta(n^{log_43})$$
$$T(n) = \sum_{i = 0}^{log_4n}(\frac{3}{16})^{i} \ + \ \Theta(n^{log_43}) < \sum_{i = 0}^{\infty}(\frac{3}{16})^{i} \ + \ \Theta(n^{log_43})$$
Desarrollando la suma geométrica decreciente con $r = \frac{3}{16}$ tenemos que:

$$T(n) = \frac{1}{1-(\frac{3}{16})} cn^{2} + cn^{log_43} = kcn^{2} + cn^{log_43} \in O(n^{2})$$

Por ende, el término principal $cn^{2}$ es quien domina el "costo" de mis llamadas recursivas.

El árbol de llamadas recursivas es especialmente útil para crear la *intuición* sobre la complejidad de una función recursiva ya que, visualizando más o menos, podemos encontrar "casos conocidos" donde ciertos árboles sabemos que son acotables por algún $O$ en particular.

Desarrollamos luego una fórmula para resolver recursiones del estilo $T(n) = aT(\frac{n}{b}) + f(n)$ a partir del Teorema Maestro, quien determina casi *algoritmicamente* la complejidad recursiva de este estilo de funciones.


**Teorema maestro**
***
**Sugerencia: Leer Cormen pág 102 - 105 para acompañar esto**

El Teorema Maestro es un método para calcular complejidades de funciones recursivas del estilo $$T(n) = a \ T(\frac{n}{b}) \ + \ f(n), \quad a > 0  \ , \ b > 0.$$siendo $f(n)$ la función que determina el costo de dividir un problema antes de llamar recursivamente al caso $\frac{n}{b}$, al igual que el costo de volver a unir nuestros casos divididos para resolver.

Tenemos 3 casos para el teorema maestro (parecen más complicados pero en español tiene sentido):
	**Caso 1:** $\exists \ \epsilon > 0$ tal que $f(n) = O(n^{log_b{a - \epsilon}})$, entonces $T(n) = \Theta(n^{log_ba})$
	**Caso 2:** $\exists \ k \geq 0$ tal que $f(n) = \Theta(n^{log_b{a}} \ lg^{k}(n))$, entonces $T(n) = \Theta(n^{log_b{a}} \ lg^{k+1}(n))$
	**Caso 3:** $\exists \ \epsilon > 0$ ...

Al final de cuentas, lo único que está haciendo el Teorema Maestro es comparar el costo de dividir y/o combinar las llamadas recursivas $f(n)$ con una función "pivote" para llamada *watershed function* la cual es $\Theta(n^{log_ba})$.

*Ejemplo:* $T(n) = 4T(\frac{n}{2}) + n^{1.99}$. Si tenemos que $f(n) = n^{1.99}$ y $ws(n) = n^{log_24} = n^{2}$ entonces $$f(n) \leq ws(n) \ \equiv n^{1.99} \leq n^{2} \quad \text{por} \ \epsilon = 0.01$$
vale el caso 1, teniendo que $T(n) \ \in \ O(n^{2})$. 

Si tuvieramos que hacer un paso a paso de cómo resolver por Teorema Maestro, tenemos entonces el siguiente esquema.
1. Determinamos $a$, $b$, $f(n)$ y $ws(n)$
2. Teniendo $f(n)$ y $ws(n)$, comparamos y determinamos el caso correspondiente.

*Ejs. de uso del teorema maestro*

**Caso 1**
$T(n) = 9T(\frac{n}{3}) + n$
* $a = 9, \ b = 3 \ \implies \ f(n) = n = O(n^{2 - \epsilon}) \ \forall \ \epsilon \leq 1, \ ws(s) = \Theta(n^{log_ba}) = \Theta(n^{log_39}) = \Theta(n^{2})$  

$$f(n) \leq ws(n) \ \equiv \ cn^{2-\epsilon} \leq cn^{2}, \forall \epsilon \leq 1 \implies T(n) \in \Theta(n^{2})$$

**Caso 2**
$T(n) = T(\frac{2n}{3}) + 1$
* $a = 1, \ b = \frac{3}{2} \implies ws(n) = \Theta(n^{log_{\frac{3}{2}}1}) = n^{0} = 1, \quad f(n) = 1 = \Theta(n^{log_{\frac{3}{2}}1} \ lg^{0}n) = \Theta(n^{0} lg^{0}n)$, vemos entonces que $k \geq 0$ $\implies \ T(n) \in \Theta(n^{0} log(n)) = \Theta(log(n)).$ 


**Caso 3**
$T(n) = 2T(\frac{n}{2}) + n \ lg(n)$
* $a = 2, \ b = 2 \implies ws(n) = \Theta(n^{log_22}) = \Theta(n), \quad f(n) = n \ lg(n) = \ \Theta(n^{log_22} \ lg^{1}(n))$ $\implies k \geq 0, \ T(n) \in \Theta(n \ lg^{2}(n))$   


Si bien estos casos son ilustrativos para entender de qué manera funciona el Teorema Maestro, la demostración termina aclarando muy bien cada parte de la solución a nuestro problema, explicando qué representa cada componente y de qué manera se deriva la función *watershed*.

**Fallas del Teorema Maestro**
***
Existen casos en que la función $ws(n)$ y $f(n)$ simplemente no pueden ser asintóticamente comparable, ya sea porque $f(n) \ll ws(n) \implies f(n) \ll \Theta(n^{lob_ba})$ o también $f(n) \gg ws(n) \implies f(n) \gg \Theta(n^{log_ba})$.

Si bien en muchos casos de estudio encontramos funciones que puedan ser comparables unas con las otras, en el caso de que nos topemos con un caso borde del siguiente estilo, tendremos que optar por **sustitución, akra-bazzi** u otro método para calcular $T(n)$.

*Ej:* $T(n) = 2T(\frac{n}{2}) + \frac{n}{lg(n)}$.
* $a = 2, b = 2 \implies ws(n) = \Theta(n^{log_22}) = \Theta(n), \quad f(n) = \frac{n}{lg(n)} \in o(n)$
* 


**Demostración Teorema Maestro**
***
*No voy a plasmar toda la demostración, sino los aspectos más relevantes de la misma*.

El Teorema Maestro quiere probar el siguiente lema:

![[Pasted image 20240710153700.png]]
¿Qué representa $\Theta(n^{log_{b}a})$ y $\sum_{j=0}^{\lfloor log_b n \rfloor} a^{j}f(\frac{n}{b^{j}})$?

Sabemos por la estructura de $T(n)$ que, un árbol enraizado en nivel 1 tiene costo $f(n)$ y tiene $a$ hijos de costo $f(\frac{n}{b})$, en nivel 2 tiene $a^{2}$ hijos de costo $f(\frac{n}{b²})$. Generalizando, el nivel $j$ de profundidad tiene $a^{j}$ hijos de costo $f(\frac{n}{b^{j}})$ cada uno.

Cuando llegamos al último nivel del árbol, entonces tendremos una cantidad $k$ de operaciones de costo $\Theta(1)$, especificamente ¿cuántas? $\equiv$ cuantas hojas hay en la base del árbol.

![[Pasted image 20240710154610.png]]

De alguna forma, acá estaríamos viendo que la *watershed* function determina ese umbral con mi función de costo en función de la cantidad de hojas que tengo en la base del árbol para determinar la complejidad de mi función recursiva (motivación del teorema maestro), por eso $ws(n) = \Theta(n^{log_ba}) = \text{cantidad de hojas del árbol}$.

$\implies$ si sumo todos los nodos internos + la cantidad de hojas del árbol, ent. es el costo de mi función recursiva.

Si dijimos que la altura del árbol es $\lfloor log_bn \rfloor + 1$, entonces sumar todos los nodos internos sería sumar hasta $\lfloor log_bn \rfloor$  los costos de cada nodo por la cantidad de nodos que tenemos:

$\implies$ $$\sum_{j = 0}^{\lfloor log_bn \rfloor}a^{j}f(\frac{n}{b^{j}})$$

Por último, nos queda agregar la cantidad de hojas del árbol en el último nivel, las cuales dijimos que son $\Theta(n^{log_ba})$. Por ende, llegamos a la siguiente expresión:


$$T(n) = \text{cant. nodos último nivel } + \text{ cant. nodos internos del árbol} $$
$$T(n) = \Theta(n^{log_ba}) \ + \ \sum_{j = 0}^{\lfloor log_bn \rfloor}a^{j}f(\frac{n}{b^{j}})$$
$$$$
Como queríamos probar.

El siguiente diagrama visualiza mejor de donde viene cada componente que dedujimos de forma visual.
![[Pasted image 20240710155808.png]]


