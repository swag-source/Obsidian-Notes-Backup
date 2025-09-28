***
![[Pasted image 20240904194154.png]]
***
$a)$ $V_i \leftarrow k$
```
Z_1 <- Z_1 + 1
[A]	IF K != 0 GOTO [B]

	IF Z1 != 0 GOTO [EXIT]

[B] K <- K - 1
	V_i <- V_1 + 1
	IF K != 0 GOTO [A]

[EXIT]
```

$b)$ $V_i \leftarrow V_j + k$
```
Z_1 <- 1
V_i <- V_j

[A] IF K != 0 GOTO [C]

[B] IF Z_1 != 0 GOTO [E]

[C] 
	V_i <- V_j
	V_i <- V_i + 1
	K <- K - 1

[E]
```

$c) \ \text{IF} \ V_i = 0 \ \text{ GOTO L}$
```
Z <- 1
IF V_i != 0 GOTO [L]

IF Z != 0 GOTO [EXIT]

[L] ...

[E]
```

$d)$ $\text{GOTO L}$
```
V_i <- V_i + 1
IF V_i != 0 GOTO L
```

![[Pasted image 20240904203539.png]]

*Opción 1*
$X_1 = x_1, X_2 = x_2$
```
// Utilizo mi macro de asignación para empezar con Y = X_1
Y <- X_1
Z <- X_2

// Voy a ir sumando de a 1 * Z veces a la variable <-> Y = Y + Zque resulta de expandir todas las macros en alguno de los c´
[A] IF Z = 0 GOTO [B]
		Y <- Y + 1
		Z <- Z - 1
		GOTO [A]

[B] GOTO [E]
```

*Opción 2*
$X_1 = x_1, X_2 = x_2$
```
Y <- X_1
Z_1 <- X_2

[A] IF Z_1 != 0 GOTO [B]
	GOTO [EXIT]

[B] Y <- Y + 1
	Z_1 <- Z_1 - 1
	GOTO [A]

[EXIT]
```

* Expandiendo las macros para el segundo ejercicio, tendríamos el siguiente programa. En particular, expandimos la etiqueta $\text{GOTO L}$.
```
Y <- X_1
Z_1 <- X_2
Z_2 <- 1
[A] IF Z != 0 GOTO [B]
	
	IF Z_2 != 0 GOTO [EXIT]

[B] Y <- Y + 1
	Z_1 <- Z_1 - 1
	IF Z_1 != 0 GOTO [A]

[EXIT]
```
![[Pasted image 20240906110113.png]]

$a) \ \psi_P^{(1)} : \mathbb{N} \rightarrow \mathbb{N} \equiv f(x) = k$ 

$b) \ \psi_P^{(2)} : \mathbb{N}^{2} \rightarrow \mathbb{N} \equiv \ f(x,y) = x + y$

$c) \ \psi_P^{(3)} : \mathbb{N}^{3} \rightarrow \mathbb{N} \equiv$


***
![[Pasted image 20240906112414.png]]
***

$b)$ 
Queremos probar que $*(x,y) = x \cdot y$ es una función $S$-computable. Recordar que una función es $S$-computable si es *parcial-computable* y *total*.

Probemos que es *parcial-computable:*

Sea $f(x,y) = *(x,y) = \psi_P^{2}(x,y)$ el programa que computa el producto de dos números. 

Nos queda probar que $f(x,y)$ es una función total.

Sabemos que $f : \mathbb{N} \rightarrow \mathbb{N}$ y que el producto es una función cerrada. Por ende, no se indefine para ningún valor $(x,y)$.

$\implies$ $S$-parcial computable y total $\iff$  $S$-computable.

$c)$
Sabemos que si $f : \mathbb{N}^{n} \rightarrow \mathbb{N}$ es una función primitiva recursiva, entonces la misma se encuentra contenida dentro de la clase de funciones PRC (primitivas recursivas y cerradas por composición).

Anteriormente probamos que para toda función $h \in C_s$ existe un programa $S$ que la compute. Entonces como $f \subset C_s$ ya que $\text{p.r.} \subset \text{PRC}$, entonces para toda $f$ p.r. se cumplirá que:
$$\exists \psi : \mathbb{N}^{n} \rightarrow \mathbb{N} : \quad f(x_1,...,x_n) = \psi_P^{(n)}(x_1,...,x_n)$$


***
![[Pasted image 20240906203840.png]]
![[Pasted image 20240906204050.png|600]]
***
$a)$ EN LA HOJA

$b)$

* $\text{IF} \ r(V_1,...,V_n) \ \text{GOTO L}$
```
IF r(V_1,...,V_n) != 0 GOTO L
```

* $\text{IF} \ r(V_1,...,V_n) \ \text{Then} \ P \ \text{Else} \ Q$
```
IF r(V_1,...,V_n) != 0 GOTO [P]
GOTO [Q]

[P] ...

[Q] ...
```

* $\text{While} \ r(V_1,...,V_n) \ P$
```
[A] if r(V_1, ..., V_n) != 0 GOTO [P]
GOTO [L]

[P] ...
...
GOTO [A]

[L]...
...
```

$c)$ 


***
![[Pasted image 20240906210641.png]]
***
$a)$

$b)$ Para probar que:
$$\text{función parcial computable en} \ S' \ \iff \ \text{es parcial computable en} \ S$$

$\implies)$ Probemos primero que $S'$ puede computar las básicas de $S$.

Escribamos las funciones iniciales a partir de las instrucciones de $S'$:
* $V \leftarrow V' =$ $V_i \leftarrow V_j$
* $V \leftarrow V + 1 =$ $V_i \leftarrow V_j + k$ con $k = 1$
* $\text{IF } V \neq V' \text{ GOTO L}=$ 
```
[A] IF V' != 0 GOTO [B]
	IF V != 0 GOTO [L]

[B] V <- V - 1
	V' <- V' - 1
	GOTO [A]

[L] ...
	
```

Habiendo probado que podemos escribir las mismas funciones a partir de $S'$, probamos que $S' \implies S$.

$\impliedby)$ Probemos que $S$ puede computar las funciones básicas de $S'$

* $V_i \leftarrow V_j = V \leftarrow V'$
* $V_i \leftarrow V_j + k =$
* $\text{IF } V \neq 0 \text{ GOTO L}=$ 
	$V' \leftarrow 0$
	$\text{IF } V \ \neq V' \text{ GOTO L}$ 

Como probamos que $S$ y $S'$ se pueden escribir mutuamente a partir de funciones básicas de cada lenguaje, probamos la doble implicancia.

$\square$
***
![[Pasted image 20240906211434.png]]
***
$a)$ Queremos probar que si $p : \mathbb{N}^{n+1} \rightarrow \{0,1\}$ $S$-computable, entonces $S$-parcial computable.

Recordar que una función $f$ es $S$-parcial computable si existe $\psi$, tal que: $$f(x_1,...,x_n,y) = \psi_P^{(n)}(x_1,...,x_n, y)$$ que la compute. Propongo el siguiente programa que computa $f$.

```
[A] if P(x_1,...,x_n, y) = 1 GOTO [E]
	Y <- Y + 1
	GOTO [A]

[E]
```

Otra forma sería buscando un predicado $p$ primitivo recursivo que la compute ya que sabemos: $S\text{-computable} \implies PRC$  .

$$(\exists t)p(x_1,...,x_n, t) =
\   \left\{
\begin{array}{ll}
	 1 & \text{si } p(x_1,...,x_n, t) = 1\\
     \uparrow & \text{c.c.} \\
\end{array} 
\right.
$$

$b)$
Vamos a probar por e 

***
![[Pasted image 20240910151115.png]]
***

$r(x) = \text{esOptimista}(x) = \neg ((\exists j)_{\leq i} \ l(1 + x[j]) = \#L \ \land \  l(r(1 + x[i])) = \#L + 2)$     


***
![[Pasted image 20240912155546.png]]
***
$1)$ 
$f_1(x,y)$. Sabemos que $y \in \text{Dom}(\Phi_{x}) \iff f_1(x,y) = 1$

ent. $f_1(x,y) = (\exists t)\text{STP(y,x,t)}$

Es decir, que la función devuelve 1 si el programa termina para el programa $X$ con entrada $Y,$ sino se indefine.

$2)$
$f_2(x)$. Sabemos que el dominio **no** es vacío si para alguna entrada $Y$ y algún momento $T$ el programa termina. Sino, se indefine.

$f_2(x) \iff \text{Dom}(\Phi_x) \neq \emptyset \iff (\exists y)(\exists t)\text{STP(x,y,t)}$ 

$3)$
$f_3(x,y).$

$f_3(x,y) \iff (\exists t)(\exists j)(\exists i) \ r(\text{SNAP(j, x, t)})[i] = y \land \text{STP}(j,x,t)$ 

