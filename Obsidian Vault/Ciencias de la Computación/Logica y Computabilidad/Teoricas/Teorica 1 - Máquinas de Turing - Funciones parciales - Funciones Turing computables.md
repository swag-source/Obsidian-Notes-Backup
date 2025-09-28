***
**Computabilidad:** Buscamos entender las capacidades de una computadora para poder, valga la redundancia, poder computar un determinado problema. Existen problemas que una computadora puede resolver y otros que, por la naturaleza del problema, no puede.

**Lógica:** Nos paramos bajo dos mundos de la lógica, la lógica de primer orden y la lógica proposicional. 
*Lógica de primer orden*: Lenguajes de primer orden, variables ligadas y libres, niveles de verdad, completitud de SQ, compacidad etc.
*Lógica proposicional:* Semántica, tautología, sistema axiomático *SP*, Teorema de la deducción, completitud de *SP*, etc.

**Bibliografía recomendada:**
* *Computabilidad:* => *Computability, Complexity and Languages (Davis, Sigal)*
* *Lógica proposicional:* => *Metalógica, introducción a la metateoría de la lógica clásica de primer orden (Hunter)*
* *Lógica de primer orden:* => *A mathematical introduction to logic (Enderton, Elsevier)*


**Máquinas de Turing**
***
*¿Cómo definimos un procedimiento efectivo, automático, realizable? En términos matemáticos (obvio) => introducimos un modelo de cómputo*

**Dos preguntas fundamentales:**
* *Completitud de la aritmética*
	1. Se buscaba formalizar y axiomatizar la matemática, que captura todas las verdades de la aritmética (sistema completo).
	2. Plantea una diferencia en que *teorema* $\neq$ *verdad matemática.*

$\implies$ **Gödel** probó que cual quier sistema axiomático razonable suficientemente poderoso es incompleto o inconsistente (hay verdades que no se pueden demostrar con el sistema axiomático).
$\implies$ Principio de incompletitud de Gödel.

* *Problema de la decisión (Entscheidungsproblem)*
	1. Si se logra formalizar la matemática, entonces podríamos crear una máquina que, tome como input una fórmula y decida si es teorema o no.

$\implies$ **Turing** probó que esa máquina no puede construirse, no existe procedimiento efectivo.

*Esquema de una máquina de Turing*
![[Pasted image 20240725151450.png | 500]]
Se compone de:
**Una cinta:**
* Dividida en distintas celdas
* No tiene fin (va infinitamente a izquierda y derecha)
* Guarda en cada casillero un símbolo de un alfabeto en particular (notamos $\Sigma$).
	1. $* \in \Sigma$ (caracter blanco pertenece al alfabeto) 
	2. $L,R \notin \Sigma$ 

**Una cabeza**:
* Se encarga de leer o escribir cada simbolo.
* Se mueve de izquierda a derecha o derecha a izquierda (dependiendo la operación).

**Tabla infinita de pasos (o programa):**
* Indica que hacer en cada paso.
* Una tabla finita (EN PARTICULAR) representa un estado en particular de un conjunto finito de estados $Q$ posibles.


**Tabla de instrucciones**
***
-> $\Sigma$ un alfabeto. $L,R \notin \Sigma$, $* \in \Sigma$
-> $Q$ el conjunto finito de estados posibles de la máquina de turing.
-> $A = \Sigma \cup \{L,R\}$ es el conjunto de acciones.
1. $s \in \Sigma$ se interpreta como: "escribir $s$ en la posición actual"
2. $L$ se interpreta como: "mover la cabeza una posición a la izquierda".
3. $R$ se interpreta como: "mover la cabeza una posición a la derecha".

Sea $T$ una tabla de instrucciones, decimos que $T$ es un subconjunto (finito) de $n$-uplas de
$$Q \times \Sigma \times A \times Q \in T$$
La tupla
$$(Q, S, A, Q') \in T$$
se intrpreta como: "*Si la maquina está en el estado Q leyendo en la cinta el símbolo S, entonces realizar A y transformar al estado Q'* ".

*Ejemplo*

![[Pasted image 20240725153240.png | 500]]


**Máquina de turing (definición)**
***
Una *Máquina de Turing* es, por definición, una tupla
$$(\Sigma, Q, T, q_0, q_f)$$
donde
* $\Sigma$ (finito) representa el conjunto de *símbolos* que utilizaremos en la máquina $(L, R \notin \Sigma, * \in \Sigma)$.

* $Q$ (finito) representa el conjunto de estados.
	1. Observar que un programa tiene que tener un **estado inicial** (donde arranca) $\implies q_0$
	2. Y un **estado final**, donde termina (sino no sabemos cuando termina nuestro programa) $\implies Q_f$

* $T \subseteq Q \times \Sigma \times \Sigma \cup \{L,R\} \times Q$ la tabla de instrucciones (finita, porque $\Sigma$ y $Q$ lo son).

* Cuando pueden repetirse estados de $T$, es decir que no hay restricciones, decimos que mi maquina de Turing $M$ es **no determinística**.
* Si no hay dos instrucciones en $T$ que empiezan con las mismas primeras dos coordenadas de la tupla, $M$ es **determinística**.

*Ejemplo*

![[Pasted image 20240725155222.png]]
-> Un autómata es un grafo. Cada vértice representa un estado y cada arista es una transición entre estados.
* $A = (V,E)$ tal que $V \subseteq Q, E \subseteq \Sigma.$


**Representación de números y tuplas**
***
Fijamos una base en la cual representamos nuestros números.

Sea $\Sigma = \{*, 1\}$, utilizamo este conjunto porque cada número se representa como palote (fosforos tipo truco).

$x \in \mathbb{N} = 1 ... 1 \ \text{(x+1 veces)}$
* 0 => 1
* 1 => 11
* 3 => 111

Las **tuplas** $(x_1, x_2, ..., x_n)$ se representa como:
$$*x_1 * x_2 * ... x_n *$$
* La tupla (1,2) => $*11*111*$
* La tupla (0,0,1) => $*1*1*11*$ 

Esta representación nos sirve para utilizar únicamente un símbolo y poder ocupar una sola celda para representar valores de mi conjunto de estados.

**Funciones parciales**
***
Se define una función parcial $f: \mathbb{N}^{n} \rightarrow \mathbb{N}$.

$f$ es una *función parcial* que puede indefinirse para algunos valores de entrada (puede que ninguno, o todos).

* $f(x_1,...,x_n) \downarrow$ cuando la función está definida para el valor de entrada $(x_1, ..., x_n)$. Entonces $f$ devuelve un natural
* $f(x_1, ..., x_n) \uparrow$ cuando la función se indefine para $(x_1, ..., x_n)$. No devuelve ni un número, ni infinito ni nada.

El conjunto de valores de entrada que puede tomar $f$ se nota **dominio** (ja)

$$dom(f) = \{(x_1,...,x_n) : f(x_1,...,x_n) \downarrow \}$$

y $f$ es **total** si $dom(f) = \mathbb{N}^{n}$.

**Cómputo de funciones parciales en Maquina de Turing**
***
Una función parcial $f : \mathbb{N}^{n} \rightarrow \mathbb{N}$ es **Turing computable** si existe una maquina de Turing deterministica $M = (\Sigma, Q, T, q_0, q_f)$ con $\Sigma \in \{*,1\}$ tal que, al empezar en una configuración inicial $q_0$, se cumple que:
	-> si $f(x_1, ..., x_n) \downarrow$ entonces siguiendo las intrucciones de $T$ se llega a un estado final $q_f$ de la forma
![[Pasted image 20240725174545.png]]
	-> si $f(x_1, ..., x_n) \uparrow$ entonces siguiendo las intrucciones de $T$ nunca se llegará a un estado final $q_f$. 
