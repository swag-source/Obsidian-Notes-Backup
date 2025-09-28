***

**Ejercicio 2**
$$f_2(x)=
\begin{cases} 
	1 & \text{si } \Phi_{x}(x)\uparrow \text{ó } \Phi_x(x) \leq 2014 \\
	0 & c.c.
\end{cases}
$$
Queremos probar que $f_2$ no es computable. Supongamos que $f_2$ es computable y lleguemos a un absurdo de esta suposición.

Sea $P$ el programa que computa $f_2$ y sea $g : \mathbb{N} \rightarrow \mathbb{N}$ una función que utiliza a $f_2$.


$$g(x)=
\begin{cases} 
	2025 & \text{si } f_2(x) = 1 \\
	\uparrow & c.c.
\end{cases}
$$

Sea $P'$ el siguiente programa que computa $g$.

```
P
WHILE (P != 0) {}
Y <- 2025
```

Observar que

$$\Psi_{P'}(x) = 2025 \iff f_2(x) = 1 \iff \Phi_{x}(x)\uparrow \text{ó } \Phi_x(x) \leq 2014$$
Luego, como
$$\Psi_{P'}(x) = 2025 \iff \Phi_{x}(x)\uparrow \text{ó } \Phi_x(x) \leq 2014$$
Tomando $e = \# P'$ con $\Psi_{P'}(x) = \Phi_{e}(x)$

$$\Phi_{e}(x) = 2025 \land \Phi_{e}(x) \downarrow \iff \Phi_{x}(x)\uparrow \text{ó } \Phi_x(x) \leq 2014$$
Si tomamos $x = e$

$$\Phi_{e}(e) = 2025 \land \Phi_{e}(x) \downarrow \iff \Phi_{e}(e)\uparrow \text{ó } \Phi_e(e) \leq 2014$$
Por condición más fuerte, vale que:
$$\Phi_{e}(e) \downarrow \iff \Phi_{e}(e)\uparrow$$
Abs!

**Ejercicio 2**
$$
f(x,y)=
\begin{cases} 
	1 & \text{si } \Phi_x(y)\uparrow | \ \Phi_x(x) \downarrow \\
	0 & c.c.
\end{cases}
$$

Queremos probar que $f$ no es computable. Supongamos que $f$ es computable.

Sea $g(x) = f(x,0)$ tal que:
$$g(x)=
\begin{cases} 
	1 & \text{si } \Phi_x(0)\uparrow | \ \Phi_x(x) \downarrow \\
	0 & \Phi_x(0)\downarrow  \land \ \Phi_x(x) \uparrow
\end{cases}$$

Con $g$ computable. Planteo una función computable (pues supusimos que $g$ computable) $g' : \mathbb{N} \rightarrow \mathbb{N}$ tal que:
$$
g'(x)=
\begin{cases} 
	1 & \text{si } g(x) = 0 \\
	\uparrow & \text{si } g(x) = 1
\end{cases}
$$
Luego, sea $P$ un programa que computa a $g$.

Sea $P'$ un programa que computa $g'$ implementado de la siguiente manera:

```
P
WHILE (Y != 0) DO {}
Y <- 1
```

A su vez, sabemos que
$$\Psi_{P'}(x) = g'(x)  \uparrow \iff g(x) = f(x,0) = 1\iff \Phi_x(0)\uparrow | \ \ \Phi_x(x) \downarrow$$
$$\Psi_{P'}(x) = g'(x) \uparrow\iff \Phi_x(0)\uparrow | \ \Phi_x(x) \downarrow$$
Sea $e = \# P'$ tal que $\Psi_{P'}(x) = \Phi_{e}(x)$

Entonces
$$\Phi_{e}(x) \uparrow \iff \Phi_x(0)\uparrow | \  \Phi_{x}(x)\downarrow$$
si evaluamos $x = e$, se cumple que

$$\Phi_{e}(e)\uparrow \iff \Phi_e(0)\uparrow | \  \Phi_{e}(e)\downarrow$$

Absurdo de suponer que $g'$ es computable, entonces $g$ no es computable. Como $g$ no es computable, entonces $f$ no es computable como se quería probar.


**Ejercicio 3**
$$
f_4(x)=
\begin{cases} 
	1 & \text{si } \Phi_x(x)\downarrow \text{ y }  \ \Phi_x(x) \neq x \\
	0 & \text{si } \Phi_x(x)\uparrow \text{ ó }  \ \Phi_x(x) =  x
\end{cases}
$$

Queremos probar que $f_4$ es una función no computable. Para ello, utilicemos un argumento por diagonalización para probarlo.

Supongamos que $f_4$ es computable y sea $P$ un programa que la compute.

Sea $g : \mathbb{N} \rightarrow \mathbb{N}$ una función computable definida de la siguiente manera:

$$g(x)=
\begin{cases} 
	x+1 & \text{si } f_4(x) = 0 \\
	\uparrow & \text{si } f_4(x) = 1
\end{cases}$$
con $P'$ un programa que computa a $g$.

**Caso 1:** $\uparrow$
$$\Psi_{P'}(x) = g(x)\uparrow \iff f_4(x) = 1 \iff \Phi_x(x)\downarrow \text{ y }  \ \Phi_x(x) \neq x$$
$$\Psi_{P'}(x)\uparrow \iff \Phi_x(x)\downarrow \text{ y }  \ \Phi_x(x) \neq x$$
Luego, por definición sabemos que $\Psi_{P'}(x) = \Phi_{e}(x)$ tomando $e = \#P'$, entonces.
$$\Phi_{e}(x)\uparrow \iff \Phi_x(x)\downarrow \text{ y }  \ \Phi_x(x) \neq x, \forall x \in \mathbb{N}$$
Tomando $x = e$
$$\Phi_{e}(e)\uparrow \iff \Phi_e(e)\downarrow \text{ y } \ \Phi_e(e) \neq e$$

* Si $\Phi_{e}(e)\uparrow$ sabemos entonces que la función no computa ningún resultado, por ende. $\Phi_{e}(e)\uparrow \iff \Phi_{e}(e) \neq e$ **abs**
* Si $\Phi_{e}(e)\uparrow \iff \Phi_{e}(e)\downarrow$ trivial. **abs**

**Caso 2:** $x+1$

$$\Psi_{P'}(x) = g(x)  = x+1 \iff f_4(x) = 0 \iff \Phi_x(x)\uparrow \text{ ó }  \ \Phi_x(x) =  x$$
...
$$\Phi_{e}(x) = x+1 \iff \Phi_x(x)\uparrow \text{ y }  \ \Phi_x(x) = x, \forall x \in \mathbb{N}$$

Tomamos $x = e$
$$\Phi_{e}(e) = e+1 \iff  \Phi_e(e)\uparrow \text{ ó }  \ \Phi_e(e) = e$$
* Si $\Phi_e(e) = e + 1 \iff \Phi_e(e) \uparrow$ **abs!**
* Si $\Phi_e(e) = e+1 \iff \Phi_e(e) = e$ **abs!**

En ambos casos, llegamos a una contradicción de asumir que podemos construir una función computable $g$ a partir de $f_4$ quien supusimos que era computable $\implies$ $f_4$ no es computable.


**Ejercicio 2**

$$
g_2(x,y,z,w)=
\begin{cases} 
	1 & \text{si } \Phi_{x}(z) \downarrow \land \ \Phi_{y}(w) \downarrow \land \ \Phi_{x}(z) > \Phi_{y}(w) \\
	0 & c.c.
\end{cases}
$$

Queremos probar que $g_2$ es una función no computable mediante el argumento de reducción.

Observar que, sea $e$ el número de programa que computa a la función identidad.

Sabemos que:

$Id: \mathbb{N} \rightarrow \mathbb{N}$ tal que $Id(x) = x$ 

Entonces
$$
g_2(x,e,z,w)=
\begin{cases} 
	1 & \text{si } \Phi_{x}(z) \downarrow \land \ \Phi_{e}(w) \downarrow \land \ \Phi_{x}(z) > \Phi_{e}(w) \\
	0 & c.c.
\end{cases}
$$
Equivale a

$$
g_2(x,e,z,w)=
\begin{cases} 
	1 & \text{si } \Phi_{x}(z) \downarrow \land \ \Phi_{x}(z) > w \\
	0 & c.c.
\end{cases}
$$
Esta función es equivalente a decir

$g_2(x,e,z,w) = f_3(x,z,w)$

Y probamos anteriormente que $f_3$ no es computable. $\implies$ $g_2$ no es computable.
***


**Ejercicio 4**









***
### Revisar!
**Ejercicio 7**
Queremos probar que existe una función $f$ que sea parcial computable y no extensible. Recordemos que:

$$H(x)=
\begin{cases} 
	1 & \text{si } halt(x,x) = 0 \\
\uparrow & \text{si } halt(x,x) = 1
\end{cases}$$
Sabemos que $H$ es una función parcial computable pues existe un programa que la computa y valores de $x$ para los cuales se define y otros en los que se indefine.

Definamos una función similar $f : \mathbb{N} \rightarrow \mathbb{N}$ del siguiente modo, asumiendo que tenemos nuestra función $g$ total computable 

$$
f(x)=
\begin{cases} 
	1 & \text{si } H(x) = 0 \\
g(x) & \text{si } H(x) = 1
\end{cases}
$$

Ya podemos ver que $f$ es una función parcial computable. Probemos ahora que $f$ no es una función extensible.

Supongamos que $f$ ES extensible y lleguemos a un absurdo de esta suposición.

Si $f$ extensible $\implies$ $\forall x \in Dom(f), g(x) = f(x)$. En particular, si $x \in Dom(f) \implies$ $\Phi_{e}(x) \downarrow$ con $e = \#P_{f}$.

Luego, por definición de $f$. 

$\forall x \in Dom(f), \ f(x) = g(x) \iff H(x) = 1 \iff halt(x,x) = 0 \iff \Phi_{x}(x) \uparrow.$

En particular

$\Phi_{e}(x) \downarrow \iff \Phi_{x}(x) \uparrow$

Como sabemos que $g$ es una función total, entonces $e \in Dom(g)$

$\Phi_e(e) \downarrow \iff \Phi_e(e) \uparrow$

ABS! Llegamos a un absurdo de suponer que $f$ es extensible.

Probamos que $f$ no es extensible.

***

**Ejercicio 9**
Queremos probar que $BB$ es una función no computable. 

Para esto, supongamos que $BB$ es computable y lleguemos a un absurdo de esta suposición.

Sea $STP : \mathbb{N}^{3} \rightarrow \mathbb{N}$ un predicado computable que devuelve si una función con número $e$ termina en $t$ o menos pasos con entrada $x$.

Luego, sea $f : \mathbb{N} \rightarrow \mathbb{N}$ que determina si un programa $e$ termina en $BB(\text{tamaño}(e))$ o menos pasos, donde $\text{tamaño} : \mathbb{N} \rightarrow \mathbb{N}$ es computable y devuelve el tamaño de un programa con número $x$.


$$
f(x)=
\begin{cases} 
	1 & \text{si } STP(x, BB(\text{tamaño}(x)), 0) \\
	0 & \text{si } c.c.
\end{cases}
$$


Por definición, $f(x) = 1 \iff STP(x, BB(\text{tamaño}(x)), 0)$, es decir, termina en $BB(n)$ o menos pasos, sino $0$.

Como $BB(n)$, por definición, es la máxima cantidad de pasos que cualquier programa de tamaño $n$ puede realizar antes de detenerse con entrada $0$, entonces cualquier programa $x$ con tamaño $n$ deberá hacerlo en $BB(n)$ o menos pasos.

Por ende:
* $f(x) = 1 \iff x \text{ haltea}$ con entrada $0$ en $BB(n)$ pasos.
* Todo programa de tamaño $n$ debe terminar en $BB(n)$ pasos.
* $f(x) = 1 \iff x \text{ haltea}$ con entrada 0
* $f(x) = 1 \iff$ halting problem es computable.

**Absurdo!** Llegamos a una conclusión que nuestra función $f$ computable $\iff$ halting problem es computable, pero probamos que el halting problem no es computable.

Este absurdo llegamos de suponer que $BB$ era computable.

***
**Ejercicio 10**
Queremos verificar si $g : \mathbb{N} \rightarrow \mathbb{N}$ es una función computable. 

Sabemos que, por definición de $g$:
$$
g(n,x)=
\begin{cases} 
	t+1 & \text{si } |x+1| = n \text{ y } \Phi_x(x)\downarrow \text{ en exactamente t pasos} \\
	0 & c.c.
\end{cases}
$$

* $g(n,x) = t+1 \iff |x+1| = n \text{ y } \Phi_x(x)\downarrow \text{ en exactamente t pasos}.$
* $g(n,x) = 0 \iff |x+1| \neq n \text{ ó } \Phi_x(x)\downarrow \text{ en más o menos de t pasos} \text{ ó } \Phi_{x}(x)\uparrow.$
 
*Intuición:* Observar que dentro de nuestro problema, tenemos que verificar si mi función $\Phi_{x}(x)\downarrow$ o no. De alguna manera, esto me hace creer que $g$ no va a ser computable, puesto que tendríamos que poder computar el halting problem.

**Demo: $g$ no es computable.**
Supongamos que $g$ es computable y lleguemos a un absurdo de esta suposición. Sea $f : \mathbb{N}^{2} \rightarrow \mathbb{N}$ una función total computable definida de la siguiente manera:

$$
f(x)=
\begin{cases} 
	1 & \text{si } g(|x+1|,x) > 0 \\
	0 & \text{si } g(|x+1|,x) = 0 
\end{cases}
$$
* $f(x) = 1 \iff g(|x+1|,x) > 0 \iff |x+1| = |x+1| \text{ y } \Phi_{x}(x)\downarrow \text{ en exactamente t pasos}.$ 
* $f(x) = 1 \iff \Phi_{x}(x)\downarrow \text{ en exactamente t pasos}$.
* $\Phi_{x}(x)\downarrow \text{ en exactamente t pasos} \equiv \Phi_{x}(x)\downarrow$
* $f(x) = 1 \iff \Phi_{x}(x) \downarrow$ 

Luego
* $f(x) = 0 \iff g(|x+1|,x) = 0 \iff |x+1| \neq |x+1|$ ó $NOT(\Phi_{x}(x)\downarrow \text{ en exactamente t pasos)}$ 
* $f(x) = 0 \iff \Phi_{x}(x) \uparrow$.

Como tenemos que:
$$
f(x)=
\begin{cases} 
	1 & \text{si } \Phi_{x}(x)\downarrow \\
	0 & \text{si } \Phi_{x}(x)\uparrow 
\end{cases} = halt(x,x)
$$

**Abs!** llegamos a que $f$ sigue la misma definición que $halt$ y $f$ era computable, pero probamos que $halt$ no es computable.

Este absurdo se llega por suponer que $g$ era computable.

***

**Ejercicio 12**
Sea $a : \mathbb{N} \rightarrow \mathbb{N}$ una función total que, para toda función $f$, existe un $e_f \in \mathbb{N}$ tal que $a(y) > f(y)$ para todo $y > e_f$.

Queremos probar que $a$ no es computable. 

Supongamos que $a$ es total y computable y existe un $e_f \in \mathbb{N}$ para el cual $a(y) > f(y)$, lleguemos a un absurdo de esta suposición.

Por hipótesis, asumimos que $a$ es computable y crece más rápido que cualquier función. Defino la siguiente función computable.

$$b(n) = a(n) + 1$$
Como $a$ crece más rápido que cualquier función computable $f$, y $b$ es total computable, entonces se cumple:
$$a(y) > b(y), \ \forall y > e_f$$

Por definición
$$a(y) > a(y) + 1, \ \forall y > e_f \iff 0 > 1$$

ABS! de suponer que $a$ es una función computable, definimos una función que crece más rápido que $a$.

***

**Ejercicio 13**
$b)$ Sea $g : \mathbb{N} \rightarrow \mathbb{N}$ una función total que cumple que existe $n_0$ y una función total computable $f$ tal que $g(n) < f(n), \ \forall n \geq n_0$, entonces $g$ es computable.

Propongo un contraejemplo para la siguiente proposición.
* $g(n) = halt(n,n)$ donde halt es una función total.
* $f(n) = 2$ la función constante (computable).

Donde:
$$
halt(x,x)=
\begin{cases} 
	1 & \text{si } \Phi_{x}(x)\downarrow \\
	0 & \text{si } \Phi_{x}(x)\uparrow
\end{cases}
$$

Por hipótesis.
* $g(n) < f(n), \ \forall n \geq n_0 \implies g$ computable.
* $halt(n,n) \in \{0,1\} \ \forall n \in \mathbb{N}$ 
* $halt(n,n) < f(n) \ \forall n \geq n_0 \implies halt$ computable. 

**Falso**. Probamos que halt no es computable.
