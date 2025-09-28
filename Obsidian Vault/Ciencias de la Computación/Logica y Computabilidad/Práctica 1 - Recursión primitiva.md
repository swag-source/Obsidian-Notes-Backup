**Consultas**
* Hacer ejercicio 8

***
![[Pasted image 20240823151235.png]]
***
Observamos que $s(x) = x + 1$ es la función sucesora la cual probamos que $s \in C$. Por otro lado, tenemos que $n(x) = 0$ la función nula también $n \in C$,

Si componemos $s(n(x)) = n(x) + 1 = 1$. Como queremos obtener el valor $k$, podríamos pensar que realizar esta operación $s(n(x))$ *k* veces nos daría el resultado de $f$.

Sea $f = s( s \circ \ ... \ \circ n)(x) = s^{k}(x) = k$

Entonces construimos $f$ a partir de funciones iniciales y composición.
***
![[Pasted image 20240818144713.png]]
***
$1)\quad f_1(x,y) = add(x,y) = x + y$

Como no tengo definida la adición entre dos valores (a priori), tengo que construirla utilizando composición de funciones primitivas y/o esquema de recursión primitiva.

* *Idea:* $x+y \equiv x + 1 \cdot \text{(y veces)}$

**Caso base:** $add(x,0) = x$ obviamente $x + 0 = x = \pi_{1}^{1}(x)$
**Paso recursivo:** $add(x,y+1) = succ(add(x,y))$ voy a estar agregando $y$ veces el número 1 a $x.$

Solamente me falta probar que esta expresión se ajusta al esquema de recursión primitiva.

Sean $add, f, g$ funciones tales que $add : \mathbb{N}^{2} \rightarrow \mathbb{N}, \ f : \mathbb{N} \rightarrow \mathbb{N}, g : \mathbb{N}^{3} \rightarrow \mathbb{N}$. Bajo el esquema de recursión primitiva, queremos que:
$add = \rho(f,g)$, entonces tenemos que definir $f$ y $g$ tales que $add$ satisfaga la definición de recursión primitiva.

**Caso base**($f$)
Necesitamos que nuestro caso base sea 1-aria para utilizar el esquema de recursión. Entonces:

$add(x,0) = f(x) = x = \pi_{1}^{1}(x)$  y como $\pi_{1}^{1}(x) \in C$ ent. $add(x,0) \in C$

**Paso recursivo**($g$)
Queremos encontrar una función $g$ tal que. Como $g : \mathbb{N}^{3} \rightarrow \mathbb{N}$, construimos $g$ para que tome 3 parametros y devuelva 1.

$add(x,y+1) = g(x, y, add(x,y)) = g(x_1, x_2, x_3)$
$add(x,y+1) = g(x,y,add(x,y)) = succ(\pi_{3}^{3}(x,y,add(x,y))) = succ(add(x,y))$

Entonces, como ya tenemos $f$ y $g$, sabemos que

$add = \rho'(f,g) = (\pi_{1}^{1}(x), \quad succ \circ \pi_{3}^{3}(x,y,add(x,y))$

$$add=
\   \left\{
\begin{array}{ll}
     \pi_{1}^{1}(x) & caso \ base\\
     succ \ \circ \ \pi_{3}^{3}(x,y,add(x,y)) & paso \ recursivo \\
\end{array} 
\right.$$

Probamos que $add$ es una función recursiva primitiva.
$\square$

$2)$ 

$3)\quad f_3(x,y) = exp(x,y) = x^{y}$

Sea $exp : \mathbb{N}^{2} \rightarrow \mathbb{N}, f : \mathbb{N} \rightarrow \mathbb{N}, g : \mathbb{N}^{3} \rightarrow \mathbb{N}$, quiero probar que $exp$ es una función recursiva primitiva. 

Propongo la siguiente expresión recursiva y probemos que es correcta.

$$exp=
\   \left\{
\begin{array}{ll}
	 exp(x, 0) = 1 \\
     exp(x,y+1) = prod(x, exp(x,y)) & paso \ recursivo \\
\end{array} 
\right.$$
Vemos algunos ejemplos para probar si funciona bien.

$exp(2,3) = 2^{3} = 8$

* $exp(2,3) = prod(2,exp(2,2))$
* $exp(2,2) = prod(2, exp(2,1))$
* $exp(2,1) = id(2) = 2$

* $exp(2,2) = prod(2,2) = 4$
* $exp(2,3) = prod(2,4) = 8$

Funciona bien.

**Demostración**
Quiero encontrar $\text{exp} = \rho(f,g)$ tal que $exp \in C$.

**Caso base**$(f)$
Sea $f : \mathbb{N} \rightarrow \mathbb{N}$ mi función tal que $\text{exp}(x,1) = f(x)$. 
Observamos que $\text{exp}(x,1) = x = f(x) = \pi_1^{1}(x)$. Como $f(x) = \pi_i^{n} \in C$ y $exp(x,1) = f(x) \implies \text{exp}(x,1) \in C$

**Paso recursivo**$(g)$
Queremos encontrar $g : \mathbb{N}^{3} \rightarrow \mathbb{N}$ tal que $\text{exp}(x,y+1) = g(x, y, \text{exp}(x,y))$. 

$\text{exp}(x,y+1) = g(x,y,\text{exp}(x,y))$, sea $g(x,y,\text{exp}(x,y)) = prod(x, \text{exp}(x,y))$ 
donde prod es la función producto (y probamos que prod pertenecía a C).
$g(x,y,\text{exp}(x,y)) = prod(x,\text{exp}(x,y)) = prod(id(x), \pi_3^{3}(x,y,\text{exp}(x,y)) = prod \circ (id(x), \pi_3^{3}(x,y,\text{exp}(x,y)) \in C$
ya que $id(x) \in C$ y $\pi_{i}^{n}(x_1,...,x_n) \in C$ $\implies$ $g \in C$.

Finalmente, como $\text{exp} = \rho(f,g)$, $\text{exp} = \rho(\pi_1^{1}(x), prod \circ (id(x), \pi_3^{3}(x,y,\text{exp}(x,y))))$, probamos que $f, g \in C \implies \text{exp} \in C$.
x
$\square$

$4)$ *Completar*

***
![[Pasted image 20240818170452.png]]
***
$a)$ Formalmente queremos probar $P(x)$:
$$\forall f : \mathbb{N}^{n} \rightarrow \mathbb{N}, \quad f\in C_c \iff \exists k \geq 0 \ : \ f(x_1,...,x_n) = k \ \lor \ f(x_1,...,x_n) = x_i + k. $$

**Probamos la ida** $(\implies$
 $f : \mathbb{N}^{n} \rightarrow \mathbb{N}, \quad f\in C_c \implies \exists k \geq 0 \ : \ f(x_1,...,x_n) = k \ \lor \ f(x_1,...,x_n) = x_i + k.$

**Caso base**: probamos el caso base para las funciones iniciales. Quiero encontrar una forma de expresar las funciones iniciales como $f(x_1,...x_n) = k$ o $f(x_1,...,x_n) = x_i + k$

$s(x) = x + 1$
* $f(x_1,...,x_n) = succ(\pi_i^{n}(x_1,...x_n))) = x_i + 1 = x_i + k$ con $k \geq 0$.

$n(x) = 0$
* $f(x) = n(\pi_1^{1}(x)) = 0 = k$ con $k = 0$.

$\pi_i^{n}(x_1,...,x_n) = x_i$ con $k = 0$. 

**Paso inductivo:** Quiero probar que toda $f \in C_c$ puede expresarse de forma que $f(x_1,...x_n) = k$ o $f(x_1,...,x_n) = x_i + k$. 

**HI:** $f(x_1,...x_n) = k$ o $f(x_1,...,x_n) = x_i + k$ si $f \in C_c$

Sea $f(x_1,...x_n) = h(g_1(x_1, ... , x_n), ..., g_m(x_1, ... , x_n))$ tal que $f \in C_c$. 

En particular, sabemos que

$f(x_1,...,x_n) = h \circ \pi_{i}^{n}(g_1, ..., g_m)$, sabemos que elegimos un $i$ elemento de la proyección. Por Hipotesis Inductiva, sabemos que $h, g_1, ..., g_m \in C_c$, entonces $h = x + k \ \lor \ h = k$ al igual que $g_1, ..., g_m$.

$f(x_1,...,x_n) = h(g_{i}) = k \in C$
o 
$f(x_1,...,x_n) = h(g_{i}) = g_i + k \quad (2)$ 

pero como $g_i = x_i + k' \ \text{o} \ g_i = k'$

$(2)$
$g_i + k = x_i + (k' + k) = x_i + j$
ó
$g_i + k = k' + k = j$ 
$\square$

**Probamos la vuelta** $(\impliedby$ 
$\exists k \geq 0 \ : \ f(x_1,...,x_n) = k \ \lor \ f(x_1,...,x_n) = x_i + k \implies f \in C_c$ 

>[!Conclusión del ejercicio]
> Este ejercicio nos permite ver las limitaciones de la composición de funciones primitivas. Por qué no podemos definir ciertas operaciones básicas como la resta a partir de composición de funciones primitivas.
> Probamos que únicamente la composición devuelve resultados del tipo $f(x) = x + k \ \lor \ f(x) = k.$

***
![[Pasted image 20240822132211.png]]
***
Para mostrar que un predicado está en cualquier clase *PRC* recordemos que:

$$\text{una función está en cualquier clase PRC} \iff \text{f es primitiva recursiva o se obtiene por composición}$$

Probemos que los predicados se pueden obtener componiendo funciones p.r $\implies$ $\neg(x) = \alpha(x)$ 

$1)$
$$
\leq(x,y) = \left\{
\begin{array}{ll}
      1 & \text{si} \ x \leq y \\ 
      0 & c.c.
\end{array} 
\right.
= \neg(x \ \dot{-}\ y)
$$

$2)$
$$
\geq(x,y) = \left\{
\begin{array}{ll}
      1 & \text{si} \ x \geq y \\ 
      0 & c.c.
\end{array} 
\right.
= (x \ \dot{-} \ y)
$$
$3)$
$$
=(x,y) \equiv \left\{
\begin{array}{ll}
      1 & \text{si} \ x = y \\ 
      0 & c.c.
\end{array} 
\right.
= (x \leq y) \cdot(x\geq y)
$$
$4)$
$$
=(x,y) = \left\{
\begin{array}{ll}
      1 & \text{si} \ x \neq y \\ 
      0 & c.c.
\end{array} 
\right.
= \neg ((x \leq y) \cdot(x\geq y))
$$

$5)$
$$
<(x,y) = \left\{
\begin{array}{ll}
      1 & \text{si} \ x < y \\ 
      0 & c.c.
\end{array} 
\right.
= (x \leq y) \cdot (x \neq y)
$$
$6)$
$$
>(x,y) = \left\{
\begin{array}{ll}
      1 & \text{si} \ x > y \\ 
      0 & c.c.
\end{array} 
\right.
= (x \geq y) \cdot (x \neq y)
$$

***
![[Pasted image 20240826184722.png]]
***
Propongo la siguiente idea:

Sabemos que si no se cumple ningún $p_i(x_1,...,x_n)$, entonces se cumple $g$. Si $p_i(x_1,...,x_n)$ se cumple, queremos poder evaluar $f_i$.

Si buscamos una "estructura" que sea *PRC* que contenga mis $k$ predicados y pueda devolver a ellos (incluyendo al caso donde no se cumpla ningún $p_i$), entonces probamos que $h \in C$ ya que se accede a $f$ mediante composición de funciones *PRC (observador de listas)*.

Propongo la siguiente estructura para $h$.

$h(x_1,...,x_n) = \sum_{i = 1}^{k} f_i \cdot p_i(x_1,...,x_n) \ + \alpha(\sum_{i = 1}^{k} f_i \cdot p_i(x_1,...,x_n)) \cdot g(x_1,...,x_n)$ 

Observar que como el conjunto de predicados es disjunto, únicamente puede valer $p_i$ y no cualquier otro predicado. Si $p_i$ no se cumple, entonces el primer término evalúa 0 (no devolviendo $f_i$) mientras que el segundo término dado $\alpha$ evalúa 1, devolviendo $g$.
***
![[Pasted image 20240830155859.png]]
***
>[!Comentario]
> Para probar que una función pertenece a toda clase PRC, alcanza con probar que esa función es PR. Recordar que la clase PRC es aquella que por definición es cerrada por el conjunto de funciones iniciales, las funciones primitivas recursivas y su composición.
> Si nosotros probamos que mi función pertenece a la clase PR, entonces observamos que tal conjunto pertenece a toda clase PRC (ya que es un conjunto más pequeño que el conjunto PRC) y más aún, está contenido en él.

$a.$ 
Quiero encontrar una expresión *PRC* que me permita computar $par(x)$. Planteo la siguiente:
$$par(0) = 1$$
$$\text{par}(x+1) =  g(\text{par}(x), x) = \alpha(\text{par}(x)) $$

Como definí por esquema de recursión primitiva $\text{par} : \mathbb{N} \rightarrow \{0,1\}$ componiendo a partir de funciones *PRC*, entonces $\text{par} \in C_{PRC}$.

$b.$
Quiero demostrar que $f(x) : \mathbb{N} \rightarrow \mathbb{N}, \ f(x) = \lfloor \frac{x}{2} \rfloor$ está en toda clase *PRC*.

Reemplazamos $f = \text{divEntera}$. Sabemos que si $x$ es par entonces la división entera sobre 2 de $x$ será un entero. Si $x$ es impar entonces división entera sobre 2 de $x$ tendrá que ser racional, por ende, deberíamos devolver (???).

Planteo el siguiente esquema:

$$\text{divEntera2}(0) = 0$$
$\text{divEntera2}(x+1) = g(\text{divEntera2}(x), x) = \text{par}(x)\cdot \text{divEntera2}(x) + \alpha(\text{par}(x)) \ \cdot \ (1 + \text{divEntera2}(x))$   


***
![[Pasted image 20240901161343.png]]
***


***
![[Pasted image 20240901162848.png]]
***
$a)$
$\text{cantidad}_p$ es una función que devuelve la cantidad de $t$'s que cumplen el predicado $p$ y $t \in \{y, y+1, ... , z\}.$

Podemos expresarlo de la siguiente manera.

$\text{cantidad}_p(x_1,...,x_n,y,z) = \sum_{t = y}^{z} p(x_1, ..., x_n, t)$. 

Está función devuelve la cantidad de $t$'s tales que cumplen el predicado $p$ en momentos $y \leq t \leq z$.  

$b)$
Devuelve 1 si todo elemento cumple $p$, sino devuelve 0.

$\text{todos}_p(x_1,...,x_n,y,z) = (\forall t)_{\leq z} \cdot (p(x_1,...,x_n, t)   \cdot (t \geq y) = (\forall t)_{y \leq t \leq z} p(x_1,...,x_n)$     

$c)$
Devuelve 1 si existe algún t que cumple el $p$, sino devuelve 0.

$\text{alguno}_{p}(x_1,...,x_n,y,z) = \text{cantidad}(x_1,...,x_n,y,z) \geq 1$
$\equiv$
$\text{alguno}_{p}(x_1,...,x_n,y,z) = (\exists t)_{\leq z} \ \cdot \ p(x_1,...,x_n, y, z) \ \cdot \ (t \geq y) = (\exists t)_{y \leq t \leq z} \ p(x_1,...,x_n, y, z)$


$d)$
Devuelve el $t$ tal que $t$ sea mínimo valor que cumple el predicado $p(x_1,...,x_n, t)$.

$\text{mínimo}_p(x_1,...,x_n,y,z) =$  $\text{min}_{t \leq z}\{p(x_1,...,x_n,y,z) \ (t \geq y)\} = \text{min}_{y \leq t \leq z} \ p(x_1,...,x_n,y,z)$

$f)$
Devuelve $z+1$ si existe $t$ y $t'$ con $t \neq t'$ tal que $p(x_1,...,x_n,y,z)$ vale para ambos $t$'s. Si no, devuelve el elemento.

**Podemos pensarlo como**: 
Si existe $\text{alguno}_{p}(x_1,...,x_n)$  y $\text{cantidad}_p(x_1,...,x_n,y,z) > 1$ $\rightarrow$ no es el único $\implies$ devuelvo $z+1$. 

Si existe $\text{alguno}_{p}(x_1,...,x_n)$ y  $\text{cantidad}_p(x_1,...,x_n,y,z) = 1$ $\rightarrow$ es el único $\implies$ devuelvo $u$.
$$\text{único}_p(x_1,...,x_n, y, z) = \text{alguno}_p(x_1,...,x_n, y, z) \ [(z+1)  \ \cdot \ (\text{cantidad}_p(x_1,...,x_n,y,z) > 1)$$  $$+ \ u \cdot \ \text{cantidad}_p(x_1,...,x_n,y,z) = 1] \ + \ \alpha(\text{alguno}_p(x_1,...,x_n, y, z)) \ (z+1)$$
***
![[Pasted image 20240901193347.png]]
***


***
![[Pasted image 20240901222829.png]]
***
Definamos $l$ y $r$ $: \mathbb{N} \rightarrow \mathbb{N}$ a partir de funciones primitivas recursivas.

Sabemos por definición que:
$l(z) = x$, $r(z) = y$. Como $x,y < z + 1$ se cumple que:

* $l(z) = \text{min}_{x \leq z}((\exists y)_{\leq z} \ z = \langle x, y \rangle)$
* $r(z) = \text{min}_{y \leq z}((\exists x)_{\leq z} \ z = \langle x, y \rangle)$

Como definimos $l$ y $r$ a partir del mínimo acotado y sabemos que es *p.r.* entonces demostramos que la codificación de pares naturales es *p.r.* $\implies$ *PRC*
***
![[Pasted image 20240901224707.png]]
***
Cuando tenemos $k$ casos base en una función recursiva y queremos probar que la misma pertenece a toda clase *PRC*, existe un truco para reducir $k$ casos base a una sola estructura que los contenga.

$$H(0)=[0,1]$$
$$H(n) = [fib(n), fib(n+1),fib(n+2)]$$

**Caso base:** ¿Vale $fib(0), fib(1)$?
* $fib(0) = H(0)[1] = 0$
* $fib(1) = H(0)[2] = 1$

**Paso inductivo:** ¿Si $fib(n) \implies fib(n+1)$?
**H.I.:** Se cumple que $H(n) = [fib(n), fib(n+1), fib(n+2)]$ es primitiva recursiva.

$fib(n+1) = H(n+1)[1] = [fib(n+1),fib(n+2),fib(n+3)][1]$

Sabemos por definición de $fib(n+3) = fib(n+2) + fib(n+1)$, sustituyo.

$[fib(n+1), fib(n+2), fib(n+1) + fib(n+2)]$ 
= $[H(n)[2], H(n)[3], H(n)[2] + H(n)[3]] = H(n+1).$

Como escribimos $H(n+1)$ a partir de $H(n)$ (que es p.r.) y por composición de funciones p.r. (observadores de listas), probamos que $H(n+1)$ es p.r.

$\implies$ $H(n)$ es p.r.


***

***