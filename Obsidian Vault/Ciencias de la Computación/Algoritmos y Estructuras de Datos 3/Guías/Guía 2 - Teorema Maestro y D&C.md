*Recordar*
Si tenemos una función cuya recursión podemos escribir como:
$$T(n) = aT(n/b) + f(n)$$
con $a \geq 1$, $b>1$ constantes y $f(n)$ una función asintóticamente positiva, entonces

* Si $f(n) \in O(n^{{log}_{b}{(a) - \epsilon}})$ con $\epsilon > 0$ $\implies T(n) \in \Theta(n^{{log}_{b}{a}})$ 
* Si $f(n) \in \Theta(n^{{log}_{b}{a}}log^{k}n)$ con $k \geq 0$ $\implies T(n) \in \Theta(n^{{log}_{b}{a}}log^{k+1}n)$
* Si $f(n) \in \Omega(n^{{log}_{b}{(a) + \epsilon}})$ con $\epsilon > 0$  $\implies T(n) \in \Theta(f(n))$ 


**Ejercicio 7: Complexity Quest**
1. $T(n) = T(n-2) + 5$ 
Como $T(n) \neq T(n/b) + f(n)$, no podemos utilizar el Teorema Maestro, veamos un poco la estructura de la recursión.

$n = 10$
* $T(10) = T(8) + 5$
* $T(8) = T(6) + 5$
* $T(6) = T(4) + 5$
* $T(4) = T(2) + 5$
* $T(2) = T(0) + 5$ 
* $T(0) = 0$
$\implies$
$T(2) = 5$
$T(4) = 5 + 5 = 10$
$T(6) = 10 + 5 = 15$
$T(8) = 15 + 5 = 20$
$T(10) = 20 + 5 = 25$

Observemos el siguiente patrón
$T(n) = 5 \cdot \frac{n}{2}$ y asumo que esto vale. Lo pruebo por inducción.

**Caso base**
$T(0) = 5 \cdot 0 = 0$ check.
**Q.P.Q**
$T(n+2) = 5 \frac{n+2}{2} = 5(\frac{n}{2} + 1)$
**H.I:**
$T(n) = 5 \frac{n}{2}$

Sabemos que, por definición, por ende, $T(n+2) = T(n) + 5$. Luego, por **H.I.** $T(n) = 5 \frac{n}{2}$
$\implies T(n+2) = 5 \frac{n}{2} + 5 = 5(\frac{n}{2} + 1)$ **como se quería probar**.

2. $T(n) = T(n-1) + n$
$n = 5$
* $T(5) = T(4) + 5$
* $T(4) = T(3) + 4$
* $T(3) = T(2) + 3$
* $T(2) = T(1) + 2$
* $T(1) = T(0) + 1$
* $T(0) = 0$
$\implies$
$T(1) = 1$
$T(2) = 1 + 2 = 3$
$T(3) = T(2) + 3 = (1 + 2) + 3$
$T(4) = T(3) + 4 =  (1+2+3) + 4 = 10$
$T(5) = T(4) + 5 = (1+2+3+4) + 5 = 15$
$T(i) =$ suma geométrica.
$...T(n) = \frac{n(n-1)}{2}$ 

Lo pruebo por inducción
**Caso Base**
$T(0) = \frac{0}{2} = 0$

**H.I.**
$T(n) = \frac{n(n+1)}{2}$

**Q.P.Q**
$T(n+1) = \frac{(n+1)(n+2)}{2}$

Por definición, $T(n+1) = T(n) + (n+1)$ por H.I. vale que: 
$T(n+1) = \frac{(n+1)(n+2)}{2} + n+1$
$T(n+1) = \frac{(n^{2} + 3n +2)}{2} + n + 1$ 

* $T(n) = T(n-1) + n^{2}$
$n=6$
* $T(6) = T(5) + 6^{2}$
* $T(5) = T(4) + 5^{2}$
* $T(4) = T(3) + 4^{2}$
* $T(3) = T(2) + 3^{2}$
* ...

$\implies$
$T(6) = T(4) + 5^{2} + 6^{2} = T(3) + 4^{2} + 5^{2} + 6^{2} = T(2) + 3^{2} + 4^{2} + 5^{2} + 6^{2} ... = T(0) + \sum_{i=1}^{6}i^{2}$

Observar que $T(n) = T(0) + \sum_{i=1}^{n}i^{2} = n^{2} + (n-1)^{2} + (n-2)^{2} + ... + 0 \leq n^{2} + n^{2} + ... = n \cdot n^{2} = O(n³)$

Entonces $T(n) \in O(n^{3})$

**Probamos por inducción**
**Caso Base**
* $T(1) = \sum_{i = 1}^{1} = 1^{2} \in O(1^{3})$
**H.I.**
* $T(n) \in O(n^{3})$
**Q.P.Q**
* $T(n+1) \in O((n+1)^{3})$

$T(n+1) = \sum_{i=1}^{n+1}i^{2} = (n+1)^{2} + n^{2} + (n-1)^{2} + ... + 2^{2} + 1^{2} = T(n) + (n+1)^{2}$

Por Hipotesis Inductiva, vale que

$T(n+1) = T(n) + (n+1)^{2} \stackrel{HI}{\leq} c_{1}n^{3} + (n+1)^{2}$ 

Solo queda probar que 

$c_{1}n^{3} + (n+1)^{2} \in O((n+1)^{3})$

Ent.

$c_1 n^{3} + n^{2} + 2n + 1 \leq c(n+1)^{3} = c(n^{3} + 3n² + 3n + 1)$
$c_1 n^{3} + n^{2} + 2n + 1 \leq c n^{3} + 3cn^{2} + 3cn + c$, observar que $\forall c \geq 1$
* $c_1 n{3} \leq c n^{3}$
* $n^{2} \leq 3cn^{2}$
* $2n \leq 3cn$
* $1 \leq c$
$T(n+1) \ in O((n+1)^{3})$

Por ende, $T(n) \in O(n^{3})$ como se quería probar.

3. $T(n) = 2T(n-1)$
$n=5$
* $T(5) = 2T(4)$
* $T(4) = 2T(3)$
* $T(3) = 2T(2)$
* $T(2) = 2T(1)$
* $T(1) = 2T(0)$
* $T(0) = 1$

$\implies$
$T(5)  = 2 \cdot 2 T(3) = 2 \cdot 2 \cdot 2 T(2) = 2 \cdot 2 \cdot 2 \cdot 2 T(1) = 2 \cdot 2 \cdot 2 \cdot 2 \cdot 2 \cdot 2 = 2^{n}$

Por ende $T(n) = 2^{n} \in O(2^{n})$. Probemos la siguiente proposición.

**Caso Base**
$T(1) = 2^{1} \in O(2^{n})$ pues $2^{1} \leq 1 \cdot 2^{1}$

**Hipotesis Inductiva**
$T(n) = 2^{n} \in O(2^{n})$

**Q.p.q**
$T(n+1) = 2^{n+1} \in O(2^{n+1})$

$T(n+1) = 2^{n+1} = 2^{n} \cdot 2 \stackrel{def}{=} T(n) \cdot 2 \stackrel{HI}{\leq} c 2^{n} \cdot 2$ 

Queremos probar que $T(n+1) = T(n) \cdot 2 \in O(2^{n+1}$)

$T(n) \cdot 2 \in O(2^{n+1}) \iff T(n) \cdot 2 \leq c2^{n+1}$

Dado que $T(n) \cdot 2 \stackrel{HI}{\leq} c 2^{n} \cdot 2$ y $c2^{n+1} = c2^{n} \cdot 2$ 

$T(n) \cdot 2 \leq c2^{n+1} \implies T(n+1) = 2^{n+1} \in O(2^{n+1})$

Entonces. $T(n) = O(2^{n})$

4. $T(n) = T(\frac{n}{2}) + \sqrt n$  


**Ejercicio 8 - MaximaSubsecuencia**
Nos interesa calcular el valor máximo que puedo sumar a partir de valores contiguos de un arreglo $A$.

*Ej:* $\{3,-1,4,8,-2,2,-7,5\} \implies r = 14$  

Pues.
$\{3,-1,4,8,-2,2,-7,5\} \implies s = 12$
$\{3,-1,4,8\} \implies 14,\{-2,2,-7,5\}\implies -2$
$\{3,-1\} \implies 2 ,\{4,8\} \implies 12, \{-2,2\} \implies 0, \{-7,5\} \implies -2$
$\{3\} \implies 0, \{-1\} \implies 0, \{4\} \implies 0, ..., \{5\} \implies 0$

por ende, el máximo de todas las sumas de elementos contiguos lo encontramos en el arreglo $\{3, -1, 4, 8\}$

Propongo la siguiente función recursiva que resuelve el problema de $\text{maxSubseq(A)} = f(A)$ tal que $f : \mathbb{N}^{n} \rightarrow \mathbb{N}$ devuelve la máxima suma de valores contiguos de un arreglo de $n$ elementos.

$$
\begin{align*}  
f(A) &= \begin{cases}  
0 & \text{if } |A| = 1 \\  
max\{\sum_{i = 1}^{|A|}a_i, f(\{0 : \frac{|A|}{2}\}), f(\{\frac{|A|}{2}+1 : |A|\})\} & c.c.  
\end{cases}  
\end{align*}
$$

**Ejercicio 9 - Distancia Máxima**
El siguiente ejercicio nos pide hallar el diametro o camino más largo dentro de un árbol binario.
![[Pasted image 20250901230941.png|300]]
Observamos que si el camino $C$ pasa por la raíz del árbol, entonces $d(r) = h(\text{subarbol\_izquierdo}) + h(\text{subarbol\_derecho})$

donde

$$
\begin{align*}  
h(v) &= \begin{cases}  
0 & \text{if } v.\text{left} = v.\text{right} = \emptyset \\  
1+ max\{h(v.left),h(v.right)\} & c.c.  
\end{cases}  
\end{align*}
$$

Pero puede suceder el siguiente caso.
![[Pasted image 20250901231314.png|300]]

Donde el camino $C$ de mayor diametro es $C = 6 \rightarrow 5 \rightarrow 4 \rightarrow 3 \rightarrow 7 \rightarrow 8 \rightarrow 9 = 6$ y no pase por la raiz del árbol $T$.

