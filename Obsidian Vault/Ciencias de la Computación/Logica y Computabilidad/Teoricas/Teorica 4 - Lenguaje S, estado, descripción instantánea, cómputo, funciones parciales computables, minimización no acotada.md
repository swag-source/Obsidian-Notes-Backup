***
Vamos a buscar forrmalizar la noción de comptuabilidad, a partir de un lenguaje más similar a un lenguaje de programación (*Lenguaje de Programación S*).

**Lenguaje de Programación S**
***
-> Es un lenguaje de programación declarativo. (Se lee secuencialmente y alteran el estado de ejecución de un programa).

-> Variables de entrada $X_1, X_2 , ... , X_n$
-> Variables de salida $Y$
-> Variables temporales: $Z_1, Z_2, ... , Z_n$

Tenemos ciertas instrucciones primitivas
**Incrementar**: $V \leftarrow V + 1$ 
**Decrementar**: $V \leftarrow V - 1$
**Condicional**: $\text{IF } V \neq 0 \text{ GOTO } A$ 
* Condicional muy primitivo
* Si $V$ es distinto de 0, se ejecuta la etiqueta $A$
* Si no, la siguiente instrucción.
**Set 0**: $V \leftarrow 0$

*Ejemplo 1)* Imaginemos que cargamos el programa con $X = 3$

![[Pasted image 20240828172738.png]]
Veamos la ejecución del programa

| $X$ | $Y$ |
|:---:|:---:|
|  3  |  0  |
|  2  |  1  |
|  1  |  2  |
|  0  |  3  |

Formalmente este programa $P$ computa:
$$
f(x) = \left\{
\begin{array}{ll}
      x & \text{si} \ x > 0\\
			      \\
      1 & c.c. \\
\end{array} 
\right.
$$
*Ejemplo 2)* *Función identidad*

$f: \mathbb{N} \rightarrow \mathbb{N}, f(x) = x$

![[Pasted image 20240828173859.png|300]]

* Observar que también podemos simplificar algunas lineas *(las que están marcadas en rojo)* ya que observamos que:
	* Pedimos incrementar el valor de $Z \leftarrow Z + 1$ y después preguntar si $Z \neq 0$ (evalúa siempre True).
* Introducimos la instrucción de: *GOTO A*. (salto incondicional).

**Asignación de variables**
***
$Y \leftarrow 0$


$Y \leftarrow X$
![[Pasted image 20240828175509.png|200]]
$V \leftarrow V'$
**Suma de dos variables**
***
$Y \leftarrow X_1 + X_2$
![[Pasted image 20240828180631.png|200]]

**Estados de un programa**
***
Es necesario entender que una ejecución de un programa puede no tener fin (se ejecuta infinitamente) sea para algunas entradas o para toda entrada.

Un **estado** de un programa $P$ es una lista de ecuaciones de la forma $V = m$ tal que:
* hay una ecuación para cada variable que usa $P$.
* no hay dos ecuaciones para la misma variable.

Informalmente, un **estado** es una instancia del posible conjunto de valores que puede tomar (durante o al final de la ejecución) mi programa $P$.

Cuando un programa se encuentra en un estado *indefinido* lo notamos de la siguiente manera:

$$
f(x) = \left\{
\begin{array}{ll}
      0 & \text{si} \ x \neq 0\\
			      \\
      \uparrow & c.c. \\
\end{array} 
\right.
$$
La siguiente función computa el valor de $f$.

**Descripción instantanea**
***
Supongamos que el programa $P$ tiene longitud $n$.
Para un estado $\sigma$ de $P$ y un $i \in \{1,...,n+1\}$ 
	-> el par $(i, \sigma)$ es una **descripción instantánea** de $P$
	-> ($i$, $\sigma$) se llama **terminal** si $i = n + 1$

Informalmente, tenemos una tupla que me dice el tiempo de ejecución $i$, $\sigma$ mi programa.

Para un $P = (i, \sigma)$ **no terminal** (no terminal porque ESTA instrucción no termina el programa), podemos definir su **sucesor** $(j, \tau) = (i+1, \sigma)$ como:
1. si la $i$-ésima instrucción de *P* es $V \leftarrow V + 1$.
	* $j = i + 1$
	* $\tau$ es $\sigma$
2. si la $i$-esima instrucción de $P$ es $V \leftarrow V - 1$.
	 * $j = i + 1$
	 * $\tau$ es $\sigma$
3. si la $i$-ésima instrucción de $P$ es $\text{IF V} \neq \text{GOTO L}$
	* $\tau$ es idéntico a $\sigma$


**Cómputos**
***
Un **cómputo** de un programa *P* a partir de una descripción instantánea $d_1$ es una lista
$$d_1,...,d_k$$
de descripciones instantáneas de $P$ tal que:
* $d_{i+1}$ es un sucesor de $d_i$ para $i \in \{1,2,...,k-1\}$.
* $d_k$ es terminal.

-> Podemos decir que cualquier programa (con un cierto **estado inicial**) que no termina, se cuelga, o no devuelve un resultado **no es computable**.

**Estados y descripciones iniciales**
***

Sea $P$ un programa y sean $r_1,...,r_m$ números dados,
-> el **estado inicial** de $P$ para $r_1, ... , r_m$ es el estado $\sigma_1$ que tiene
$$
X_1 = r_1 \quad , \quad X_2 = r_2 , \quad , ..., \quad X_m = r_m \quad , \quad Y = 0
$$
junto con

$$V = 0$$

-> la **descripción inicial** de $P$ para $r_1, ... , r_m$ es

$$(1, \sigma_1)$$

**Minimización no acotada**
***
Definimos como minimización no acotada a la función que devuelve el mínimo de todas las f (sin tener una cota superior) que cumple el predicado.

$$
min_{t} = \left\{
\begin{array}{ll}
      \text{minimo t tal que} \ p(t, x_1,...,x_n) = 1 & \text{si} \ \exists t\\
			      \\
      \uparrow & c.c. \\
\end{array} 
\right.
$$

**Teorema**
Si $p : \mathbb{N}^{n+1} \rightarrow \{0,1\}$ es un predicado computable, entonces
$$min_{t} \ p(t, x_1,...,x_n)$$
es *parcial computable*.

**Clausura por composición**
***
**Teorema**
Si $h$ se obtiene a partir de las funciones (parciales) computables $f, g_1, ..., g_k$ por composición $\implies$ $h$ es (parcial) computable.

**Clausura por recursión primitiva**
***
**Teorema**
Si $h$ se obtiene a partir de $g$ por recursión primitiva y $g$ es computable $\implies$ h *es computable*.





