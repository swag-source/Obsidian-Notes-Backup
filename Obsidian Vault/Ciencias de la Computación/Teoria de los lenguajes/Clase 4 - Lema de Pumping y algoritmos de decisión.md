***

Hasta el momento trabajamos únicamente con lenguajes regulares (*aquellos lengujes que existe un autómata que los compute*).

Pero ¿existen otros lenguajes que no sean regulares?

**Lema de Pumping**
---
Sea $L$ un lenguaje regular (**existe un AFD que lo computa**). Existe una *constante de pumping* $p$  para $L$ (**p = cant. estados en el AFD**) tal que, $w \in L$ con $|w| \geq p$ (**$w$ forma un ciclo** en $L$) tal que:
$$\text{(podemos descomponer mi cadena } w \text{ en tres partes diferentes)}$$
$$w = x\ y \ z,$$
$$\text{ (esta condición determina que el ciclo se encuentra entre } x \ y )$$
$$|xy| \leq p,$$
$$(\text{tenemos que leer al menos un caracter para formar un ciclo por ser deterministico entre los }p \text{ chrs.}$$
$$|y| \geq 1,$$
$$\forall i \geq 0, xy^{i}z \in L.$$
![[Pasted image 20250422130332.png|500]]
**¿Cómo sabemos que efectivamente el ciclo se encuentra antes de los** $p$ **caracteres**?

Cuando tenemos una cadena de tamaño $n$, sabemos que necesitamos $n$ transiciones entre estados para consumir cada símbolo. Agregando un estado inicial $\implies n+1$ visitados en el procesamiento total.

Por el *principio de la paloma*, si a cada estado $q$ de mis $n+1$ queremos asignarle un caracter dentro la cadena de longitud $n$ $\implies$ tengo que ordenar $n+1$ objetos en $n$ posiciones; por ende, algún objeto tendrá que repetirse en alguna posición $\implies$ existencia de un loop dentro de la cadena.

Como elegimos una constante $p$ para pumping, sabemos que necesitaremos $p+1$ estados para consumir a la cadena $\implies$ entre $x$ e $y$ debe existir una repetición de algún estado dentro de los primeros $p$ caracteres.



*Ejemplo* $L = \{a^{k}b^{k} : k \geq 0\}$ sobre $\Sigma = \{a,b\}$ no es regular.

Supongamos que $L$ es regular. Sea $n$ la constante del Lema de Pumping. Sea $z = a^{n}b^{n}$. Por lema de Pumping, hay una descomposición $z = uvw$ con $|uv| \leq n$ y $|v| \geq 1$ tal que $uv^{i}w \in L, i \geq 0$.

Usando que $|uv| \leq n$, concluimos que $v$ consiste solamente de $a$es. Más aún, como $|v| \geq 1$, contiene al menos una $a$.

Ahora bombeamos $v$ y obtenemos $uv^{2}w$.
Por **Pumping**, $uv^{2}w$ está en $L$.
Pero $uv^{2}w$ tiene mas $a$es que $b$s, entonces no está en $L$.

Llegamos a una contradicción de asumir que $L$ es regular $\implies$ $L$ no es regular.

**Definición: Configuración instantanea de un *AFD*.**
---
Sea $AFD \ M = <Q, \Sigma, \delta, q_0, F)>$. Una *configuración instantanea* es un par $(q,\alpha)$ en $Q \times \Sigma^{*}$ donde $q$ es el estado en el que está el autómata y $a$ es una cadena de entrada aún no consumida.

**Definición: Transición entre configuraciones instantaneas**
---
Llamamos transición a la siguiente relación sobre $Q \times \Sigma^{*}$:
$$(q,\alpha)\vdash(p, \beta) \text{ si } (\delta(q,a) = p \ \land \ \alpha = a \beta)$$
De lo anterior tenemos que $(q,\alpha \beta) \vdash * (p,\beta)$ si y solo si $\delta(q,\alpha) = p$ se puede pasar del estado $q$ al estado $p$ consumiendo la cadena $\alpha$.


Demostración del Lema de Pumping
---

Sea AFD $M$ tal que $\mathcal{L}(M) = L$. Sea $n$ su cantidad de estados. Sea $z$ una cadena de longitud $m \geq n$, $z = a_1 ... a_m$.

Para aceptar un $z$ usamos $m$ transiciones, por lo tanto $m + 1$ estados. (estado inicial, estado luego de consumir el segundo símbolo, etc.). Como $m+1 > n$, para aceptar $z$ el autómata pasa DOS ó más veces por un mismo estado.

