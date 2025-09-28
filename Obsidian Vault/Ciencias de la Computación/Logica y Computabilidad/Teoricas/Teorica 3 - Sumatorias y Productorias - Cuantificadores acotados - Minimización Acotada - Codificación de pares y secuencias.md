***
El objetivo de la clase es seguir mirando funciones *PRC* y sus consecuencias.

**Sumatorias y productorias $(\text{con t} = 0)$
***
**Teorema**
Sea $C$ una clase PRC. Si $f : \mathbb{N}^{n+1} \rightarrow \mathbb{N}$ está en $C$ entonces también están las funciones

$$g(y,x_1,...,x_n) = \sum_{t=0}^{y}f(t, x_1,...,x_n)$$
$$h(y,x_1,...,x_n) = \prod_{t=0}^{y}f(t,x_1,...,x_n)$$
Esto nos quiere decir que si $f$ se construye a partir de sumatorias y productorias de otras $f$ *PRC* entonces $g \ \text{y} \ h$ son *PRC*.

*Demostración (por esquema de recursión primitiva)*
$$g(0,x_1,...,x_n) = f(0, x_1, ..., x_n)$$
$$g(y+1, x_1,..., x_n) = g(y, x_1,...,x_n) + f(y+1, x_1,...,x_n)$$

$\square$

**Sumatorias y productorias $(\text{con t} = 1)$
***
**Teorema**


**Cuantificadores acotados**
***
Recordamos que la clase pasada definimos un predicado $p : \mathbb{N}^{n+1} \rightarrow \{0, 1 \}$.

$(\forall t) \leq_{y} \ p(t, x_1,...,x_n)$ es verdadero si y solo si
* $p(0, x_1, ..., x_n)$ es verdadero **y** $...$ $p(y, x_1, ..., x_n)$ es verdadero.

$(\exists t)\leq_{y} \ p(t, x_1, ..., x_n)$ es verdadero si y solo si
* $p(0, x_1, ..., x_n)$ es verdadero **o** $...$ $p(y, x_1, ..., x_n)$ es verdadero.

Se define lo mismo para $<_{y}$ en lugar de $\leq_{y}$

**Teorema**
Sea $p : \mathbb{N}^{n+1} \rightarrow \{0, 1 \}$ un predicado perteneciente a una clase *PRC* $C$. Los siguientes predicados también están en $C$:
$$(\forall t) \leq_{y} \ p(t, x_1,...,x_n)$$
$$(\exists t)\leq_{y} \ p(t, x_1, ..., x_n)$$

*Demostración*
$(\forall t) \leq_{y} \ p(t, x_1,...,x_n)$ es equivalente a $\prod_{t = 0}^{y} p(t, x_1, ... , x_n) = 1$

o sea $p(0) \ \cdot \ p(1) \ \cdot \ ... \ \cdot \ p(y) = 1$.

y como dijimos que $p(n) \in C$.



$(\exists t)\leq_{y} \ p(t, x_1, ..., x_n)$ es equivalente a $\sum_{t=0}^{y} p(t, x_1, ..., x_n) \neq 0$
$p(0) + p(1) + ... + p(y) \neq 0$


**Ejemplos de funciones primitivas recursivas**
***
* $\frac{x}{y}$ si y solo si $y \ \text{divide a } x$. Se define como:
$$(\exists t)_{\leq x} \quad y \ \cdot \ t = x$$ 
A partir de esta definición, podriamos definir $\frac{0}{0}$.

* $\text{primo}(x)$ $\iff x \ \text{es primo}$

Es más fácil definirla a partir de la negación, viendo cuando un número no es primo. Es decir, si existe un número *t* tal que $t | x$ y  $t \in \mathbb{N}$ 

$(\exists t)_{< x} (t > 1 \land t | x) \ \equiv \ \neg primo(x)$ $\implies \ \neg ((\exists t)_{< x} (t > 1 \land t | x)) \equiv \ primo(x)$


*Ejemplo*: Sea $p: \mathbb{N}^{n+1} \rightarrow \{0,1\}$ un predicado de una clase *PRC* $C$.
$$g(y, x_1, ..., x_n) = \sum_{u = 0}^{y} \prod_{t = 0}^{u} \alpha(p(t,x_1,...,x_n))$$
¿Qué hace $g$?

Veamos primero el cómputo de la productoria.

supongamos los siguientes valores:

| $t$ | $p(t)$ | $\alpha(p(t))$ | $u$ | $y$ | $\prod_{t = 0}^{u} \alpha(p(t,x_1,...,x_n))$ | $\sum_{u = 0}^{y} \prod_{t = 0}^{u} \alpha(p(t,x_1,...,x_n))$ |
| --- | ------ | -------------- | --- | --- | -------------------------------------------- | ------------------------------------------------------------- |
| 0   | 0      | 1              | 0   | 0   | 1                                            | 0                                                             |
| 1   | 0      | 1              | 1   | 1   | 1                                            | 1                                                             |
| 2   | 0      | 1              | 2   | 2   | 1                                            | 1                                                             |
| 3   | 1      | 0              | 3   | 3   | 0                                            | 1                                                             |
| 4   | 0      | 1              | 4   | 4   | 0                                            | 1                                                             |
| 5   | 1      | 0              | 5   | 5   | 0                                            | 1                                                             |
|     |        |                |     |     |                                              |                                                               |


**Minimización acotada**
***
Notamos

$$

\text{min}_{t \leq y} \ p(t, x_1, ..., x_n) = \left\{
\begin{array}{ll}
      \text{minimo } t\leq y \ :  \ p(t, x_1,...,x_n) = 1 & (\exists t)\\
			      \\
      0 & c.c. \\
\end{array} 
\right.
$$
**Teorema**
Sea Sea $p: \mathbb{N}^{n+1} \rightarrow \{0,1\}$ un predicado de una clase *PRC* $C$. La función

$$\text{min}_{t \leq y} \quad p(t, x_1,...,x_n)$$
también está en $C$.



**Codificación de pares**
***
Definimos $\langle x, y\rangle = 2^{x}(2 \cdot y + 1)-1$ y notar que $2^{x}(2 \cdot y + 1)-1 \neq 0$ 

**Proposición**: existe una única solución para $(x,y)$ a la ecuación $\langle x, y \rangle = z$

*Demostración:*

Sea $z = 2^{x}(2 \cdot y + 1)-1 \iff z + 1 = 2^{x}(2 \cdot y + 1) \iff 2^{x}|(z+1) \ \text{y} \ y = ((z+1)/2^{x}-1))/2$
$\square$

**Observadores de pares**
***
Vamos a necesitar utilizar observadores para poder acceder a la información en los pares $\langle \cdot, \cdot \rangle$.
* $l(z) = x$
* $r(z) = y$

**Proposición**
Los observadores de pares son primitivos recursivos (sino, no podríamos armar los observadores $l$ y $r$)

*Demostración*:
Como $x,y < z+1$ tenemos que
-> $l(z) = min_{x \leq z}((\exists y)_{\leq z} \ z = \langle x,y \rangle)$  
-> $r(z) = min_{y \leq z}((\exists x)_{\leq z} \ z = \langle x,y \rangle)$

*Por ejemplo:*
-> $\langle 2,5 \rangle = 2^{2}(2 \cdot 5 + 1) - 1 = 43$
-> $l(43) = 2$
-> $r(43) = 5$


También podemos agarrar una secuencia de números y codificarla a partir de un número.

**Codificación de secuencias**
***
El *número de Gödel* de una secuencia
$$a_1,...,a_n$$
es el número
$$[a_1,...,a_n] = \prod_{i = 1}^{n}p_i^{a_i} = 2^{a_1} \cdot 3^{a_2} \cdot 5^{a_3} \cdot ... \cdot \ p_{n}^{a_n}$$
donde $p_i$ es el *i*-esimo primo.

*Ejemplo*:
* $[1,3,3,2,2]$ = $2^{1} \cdot 3^{3} \cdot 5^{3} \cdot 7^{2} \cdot 11^{2} = 40020750$