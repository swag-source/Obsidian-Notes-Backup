**Funciones iniciales**
***
Si partimos de una base de funciones muy simples, donde nadie duda de que "funcionan", podemos mezclarlas generando nuevas funciones efectivas.
* Empezamos por funciones muy simples.
* Mezclamos de alguna manera dos funciones simples y obtenemos otra (más compleja) calculable.

**Definición**
Tenemos tres funciones *iniciales*: **sucesor, nula, proyección**.
* $s(x) = x + 1$ (sucesor)
* $n(x) = 0$ (nula)
* $\pi_{i}^{n}(x_1,...,x_n) = x_i \quad \forall i \in \{1,...,n\}$. (proyección)

**Composición y recursión primitiva**
***
Componer una función se define de la siguiente manera.

Sea $f : \mathbb{N}^{k} \rightarrow \mathbb{N}$ y $g_1,...,g_k : \mathbb{N}^{n} \rightarrow \mathbb{N}. \ h : \mathbb{N}^{n} \rightarrow \mathbb{N}$ se obtiene a partir de $f$ y $g_1,...,g_k$ por **composición** si

$$h(x_1,...,x_n) = f(g_1(x_1,...,x_n), ..., g_k(x_1,...,x_n))$$

Por otro lado, también podemos definir un **esquema de recursión primitiva**, es decir:

Sea $h: \mathbb{N}^{n+1} \rightarrow \mathbb{N}$ se obtiene a partir de $g : \mathbb{N}^{n+2} \rightarrow \mathbb{N}$ y $f : \mathbb{N}^{n} \rightarrow \mathbb{N}$ por **recursión primitiva** si

$$h(x_1, ..., x_n, 0) = f(x_1, ..., x_n) \quad (1)$$
$$h(x_1,...,x_n, t+1) = g(h(x_1,...,x_n,t), x_1,...x_n,t) \quad (2)$$
Para no volvernos tan locos, esto es equivalente a pensar en un **CASO BASE** (1) y un **CASO RECURSIVO** (2).

**Clase PRC**
***
Se dice que una clase $C$ de funciones totales es *PRC (primitive recursive closed)* si
1. Las funciones iniciales están en $C$.
2. Si una función $f$ se obtiene a partir de otras que pertenecen a $C$ por medio de composición o recursión primitiva, entonces $f \in C$.

Podemos ver que la clase de funciones totales *Turing computables* (o las funciones implementadas en algún lenguaje) son una clase *PRC*. Tendríamos que probar que:
* La función $s(x) = x+1 ,n(x) = 0$, $\pi_{i}^{n}(x_1,...,x_n) = x_i$ son T.C.
* Si compongo alguna de estas funciones, entonces son T.C.
* Si hago recursión primitiva sobre alguna de estas funciones son T.C.

**Funciones primitivas recursivas**
***
Una función es **primitiva recursiva** si se puede obtener $f$ a partir de un conjunto de funciones iniciales en un número finito de **composiciones** y **recursión primitiva**.

**Teorema**
Una función es *primitiva recursiva* $\iff$ pertenece a toda clase *PRC*.

Es decir, si queremos obtener $f$ a partir de $f_1, f_2, ..., f_n = f$ entonces $\forall i \in \{1,...,n\} \ f_i$ tiene que ser:
* Una función inicial y obtenida por composición o recursión primitiva.


**¿Funciones totales Turing computables $\iff$ funciones primitivas recursivas?**

Si nosotros tomamos la clase de p.r. es la clase PRC más chica. Si yo tomo distintas clases PRC y de ellas busco la intersección, entonces la misma será la clase PRC más chica posible (que contiene a todas las clases PRC).

![[Pasted image 20240816115252.png]]
*Ej: Siendo A, B, C clases PRC distintas entre sí.*


**Corolario**
Toda función p.r. es *total* y *Turing computable*.

*Demo:* Sabemos que la clase de funciones totales Turing computables es PRC. Por el teorema anterior, si $f$ es p.r. entonces $f$ pertenece a la clase de funciones *Turing computables*. $\square$  

**Predicado primitivo recursivo**
***
Los **predicados** son simplemente funciones que toman valores $\{1,0\}$
* 1 devuelve **True**
* 0 devuelve **False**

Los **predicados primitivo recursivo** son aquellos representados por funciones primitivas recursivas en $\{1, 0\}$, por ejemplo:
$$x \leq y$$ es p.r. porque se puede definir como:
$$\alpha(x-y)$$
ya que
$$x \leq y \implies x - y = 0 \implies \alpha(x \leq y) = \alpha(0) = 1 $$$$x > y \implies x - y > 0 \implies \alpha(k) , k > 0 = 0$$

**Operadores lógicos**
***
**Teorema**
Sea $C$ una clase *PRC*. Si *p* y *q* son predicados de $C$, entonces $\neg p$, $p \lor q$, $p \land q$ están en $C$.

*Demo*
* $\neg p = \alpha(p)$
* $p \land q = p \cdot q$
* $p \lor q = \neg(\neg p \land \neg q)$ 
$\square$

**Definición de función partida**
***
Sea $C$ una clase *PRC*. Sean $h,g : \mathbb{N}^{n} \rightarrow \mathbb{N}$ funciones en $C$ y sea $p : \mathbb{N}^{n} \rightarrow \{1,0\}$ un predicado en $C$. La función

![[Pasted image 20240816122733.png]]
está en *C*

*Demo.*
$f(x_1,...,x_n) = g(x_1,...,x_n) \cdot p(x_1,...,x_n) + h(x_1, ..., x_n) \cdot \alpha(p(x_1,...,x_n))$
entonces, si mi expresión evalúa True, $\alpha(p(x_1,...,x_n)) = 0$

$f(x_1,...,x_n) = g(x_1,...,x_n) \cdot p(x_1,...,x_n)$

si evalúa False, $p(x_1,...,x_n) = 0$

$f(x_1,...,x_n) = h(x_1, ..., x_n) \cdot \alpha(p(x_1,...,x_n))$

$\square$

*Observación:* al final del día, la idea es poder **TRADUCIR** una expresión que nosotros queremos ver si es **p.r** o si pertenece a **PRC** a una forma que utilice funciones **p.r.** que ya conocemos.


**Pequeña conclusión**
***
Al final del día, observamos que el esquema de recursión es
$$h(x_1, ..., x_n, 0) = f(x_1, ..., x_n)$$
$$h(x_1,...,x_n, t+1) = g(h(x_1,...,x_n,t), x_1,...x_n,t)$$
* Nos queda responder la pregunta si **p.r. = Turing computable totales**
* Del ejemplo de Fibonacci, aunque la definición de $F(n)$ no se adapta al esquema que definimos, está claro que la misma se puede escribir como un conjunto de funciones **p.r.**
* Entonces nos quedaría ver que hay otro esquema para mostrar que una función es **p.r.**