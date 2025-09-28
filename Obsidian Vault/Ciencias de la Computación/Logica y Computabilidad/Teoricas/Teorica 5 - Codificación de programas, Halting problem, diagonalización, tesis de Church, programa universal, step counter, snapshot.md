***
Vimos que el único tipo de dato en $S$ son los naturales y podemos simular otros tipos de datos:
* **Booleano:** 1 o 0.
* **Par de números naturales:** codificación y decodificación de partes son funciones p.r.
* **Entero:** codificado por un par
$$\langle \text{bool, número natural} \rangle$$

Nos gustaría llegar a la forma de codificar programas enteros.
Recordamos que las instrucciones de $S$ eran:
1. $V \leftarrow V + 1$
2. $V \leftarrow V - 1$
3. IF $V \neq 0$ GOTO $L'$ 
4. $V \leftarrow V$ no hace nada.

**Codificación de instrucciones en $S$**
***
Cada instrucción $I$ se codifica de la siguiente manera:
$$\#(I) = \langle a, \langle b, c \rangle\rangle$$
donde
1. Si $I$ tiene una etiqueta $L$, entonces $a = \#(L)$, si no $a = 0$. El $L$ va a ser el número de la letra en el alfabeto.
2. Si la instrucción $I$ es:
	1. $V \leftarrow V$ entonces $b = 0$
	2. $V \leftarrow V + 1$ entonces $b = 1$
	3. $V \leftarrow V - 1$ entonces $b = 2$
	4. IF $V \neq 0$ GOTO $L'$ entonces $b = \#(L) + 2$
![[Pasted image 20240830174131.png | 400]]

**Teorema de Cantor**
***
Hay más funciones $f : \mathbb{N} \rightarrow \mathbb{N}$ que números naturales.

Lo que probamos anteriormente es que si, para mi programa determinamos un número $f(x)$, entonces ese programa particularmente tendrá un solo número que lo represente.
* Es decir, es una biyección. (para todo programa, existe exactamente 1 solo número que la compute).

*El conjunto de funciones (totales)* $\mathbb{N} \rightarrow \mathbb{N}$ no es numerable.
Entonces, como el conjunto de funciones computables es numerable, entonces no toda función computable es total.

*Demostración*
Nosotros queremos probar

**El problema de la detención (Halting problem)**
***
Supongamos que tenemos $HALT(x,y) : \mathbb{N}^{2} \rightarrow {0,1}$ es verdadero si el programa con número $y, x$ no se indefine.

$$HALT(x,y) = \left\{
\begin{array}{ll}
      1 & \text{si} \ \psi^{(1)}_{P}(x) \downarrow  \ \text{termina}\\
			      \\
      0 & c.c. \\
\end{array} 
\right.$$
donde $P$ es el único programa tal que $\#(P) = y.$

**Teorema (Turing, 1936)**
HALT no es computable.

**Demostración**
Supongamos que HALT es computable.
Construimos el siguiente programa:

```
		[A] IF HALT(X,X) = 1 GOTO A
```

Supongamos que #(Q) = $e$. Entonces

$$
\psi_Q(x) = \left\{
\begin{array}{ll}
      \uparrow & \text{HALT}(x,x) = 1\\
			      \\
      0 & c.c. \\
\end{array} 
\right.
$$
Entonces
$$\text{HALT(x,e) = 1} \iff \psi_{Q}(x) \downarrow \iff \text{HALT(x,x)} \neq 1$$

$e$ está fijo pero $x$ es una variable. Llegamos a un absurdo con $x = e$.
$\square$

**Tesis de Church**
***
Hay muchos modelos de cómputo.
Está probado que tienen el mismo poder que $S$.
* C
* Java
* Haskell
* Máquinas de Turing
* ...

La *Tesis de Church*. Todos los *algoritmos* para computar en los naturales se pueden programar en $S$.

Entonces, el problema de la detención dice:
-> *No hay algoritmo para decidir la verdad o falsedad de HALT(x,y)*.

**Universalidad**
***
Definimos una función $\phi$ que, para cada $n > 0$
$\phi^{n}(x_1, ..., x_n, e) = \text{salida del programa } e \text{ con entrada } x_1,...,x_n$ = $\psi^{(n)}_{P = e}(x_1, ..., x_n)$ 
donde $\#(P) = e$.

