***
Definición Autómata de Pila
---
Un autómata de pila está definido como $M = <Q,\Sigma, \Gamma, \delta, q_0, Z_0, F>$ donde:
* $Q$ conjunto de estados iniciales
* $\Sigma$ abecedario.
* $\Gamma$ el alfabeto de la pila.
* $\delta$ función de transición
* $q_0$ estado inicial
* $Z_0 \in \Gamma$ la configuración inicial de la pila.
* $F$ conjunto de estados finales.

Mi función de transición $\delta(q,a,Z)$ podemos entenderla de la siguiente manera: Si el estado del autómata es $q$, la cabeza del lector está leyendo el símbolo $a$ y en el tope de la pila nos encontramos con el símbolo $Z$.

Se elimina el símbolo $Z$ de la pila del autómata.

* Cada vez que leemos de la pila, ese símbolo leido se "desapila".

*Ej:* Autómata de pila que acepta $L = \{a^{n}b^{n} : n \geq 1\}:$
$M = <Q, \Sigma, \Gamma, \delta, q_0, Z_0, F>$ donde $Q = \{q_0, q_1, q_2, q_3\}, \Sigma = \{a,b\}, \Gamma = \{Z_0, 1\}, F = \{q_3\}$

![[Pasted image 20250430174232.png|600]]
$\implies w = aaabbb$.
* $(q_0, a, Z_0) \rightarrow (q1, a, 1) \rightarrow (q1, a, 1)$ $\implies \{Z_0\} \rightarrow \{1,Z_0\} \rightarrow \{1,1,1,Z_0\}$.
* $(q1,b,1) \rightarrow (q2, b, 1) \rightarrow (q2,b,1) \rightarrow (\lambda, Z_0, Z_0) \implies \{1,1,1,Z_0\} \rightarrow \{1,1,Z_0\} \rightarrow \{1,Z_0\} \rightarrow \{Z_0\}$.

Determinismo de un autómata
---
Decimos que un autómata de pila $M = <Q, \Sigma, \Gamma, \delta, q_0, Z_0, F>$ se dice detérministico si, $\forall q \in Q, \forall a \in \Sigma, \forall A \in \Gamma$.
* $\# \delta(q,a,A) \leq 1$
* $\#\delta(q, \lambda, A) \leq 1$ 
* $\#\delta(q,\lambda, A) = 1$ entonces $\#\delta(q,a, A) = 0$

**Teorema**
No es cierto que para cada autómata de pila no determinístico, existe otro determinístico que acepta el mismo lenguaje.
Es decir, hay lenguajes libres de contexto que no son aceptados por ningún autómata de pila determinístico.

Bueno, entonces.


Definición (Configuración de un autómata de pila)
---
Sea un autómata de pila $M = <Q, \Sigma, \Gamma, \delta, q_0, Z_0, F>$. Definimos **configuración de un autómata de pila** de la siguiente manera:
* Es una tripla $Q \times \Sigma^{\ast} \times \Gamma^{\ast}$ donde $(q, \alpha, Z_0)$ es el estado actual, $\alpha \in \Sigma^{*}$ es parte de la cadena que falta consumir, $Z_0$ es el contenido en el tope de la pila (que al leer desapilamos).

Definición (Cambio de configuración)
---
Para todo $a \in \Sigma$, $\alpha \in \Sigma^{*}$, $t \in \Gamma, \tau, \pi \in \Gamma^{*}, q,r \in Q$
* Si $(r,\tau) \in \delta(q,a,t)$ entonces $(q, a \alpha, t \pi) \vdash (r,\alpha,\tau \pi)$.
* Si $(r,\tau) \in \delta(q,\lambda,t)$ entonces $(q,\alpha,t \pi) \vdash (r,\alpha, \tau \pi)$.

Gramáticas de Chomsky
--- 
Una gramática la definimos como una 4-upla $G = <V_N, V_T, P, S>$ donde:
* $V_N$ es un conjunto de simbolos llamados no-terminales (también, variables o categorias sintácticas).
* $V_T$ es un conjuno de simbolos terminales (tal como lo era $\Sigma$ en los ejemplos anteriores)
* $P$ es el conjunto de "producciones", que es un conjunto finito de:
$$(V_N \ \cup \ V_F)^{\ast} V_N (V_N \ \cup \ V_T)^{\ast}\times(V_N \ \cup \ V_F)^{\ast},$$
estas producctiones son entonces pares ordenados $(\alpha, \beta)$, que se notan $\alpha \rightarrow \beta$.
* $S \in V_N$ es el simbolo distinguido de $V_N$.

**Observación:** A diferencia de los autómatas, que partimos de una cadena $\alpha$ y consumimos la misma hasta llegar a $\alpha = \lambda$, las gramáticas **son generativas** $\implies$ la gramática construye cadenas, no consume.

*Ejemplo para clarificar:*
$G = <V_N, V_T, P, S>$ donde:
* $V_N = \{S,A,B\}$
* $V_T = \{a,b\}$
* $S$ simbolo inicial
* $P$ el conjunto de producciones
	* $S \rightarrow aSa$
	* $S \rightarrow bSb$
	* $S \rightarrow A$
	* $S \rightarrow B$
	* $S \rightarrow \lambda$
	* $A \rightarrow a$
	* $B \rightarrow b$
La siguiente gramática, genera cadenas palindromos, es decir, aquellas simétricas sobre el centro.
Para generar $abba$:
$S \rightarrow aSa$
$aSa \rightarrow abSba$
$abSba \rightarrow ab \lambda ba = abba$


Gramáticas Libres de Contexto
---






Jerarquía de Chomsky
---





**OBSERVACIÓN:** Las gramáticas son **GENERADORAS** de lenguaje, los autómatas **ACEPTAN** lenguajes.


Lema ("Pumping" para lenguajes libres de contexto)
---
Para todo lenguaje $L$ libre de contexto, existe $n > 0$ tal que, para toda cadena $\alpha \in L$ con $|a| \geq n$,
* Existe una descomposición de $w$ en cadenas $r,x,y,z,s$, es decir $w = rxyzs$.
* $|xyz| \leq n$
* $|xz| \geq 1$
* $\forall i \geq 0,$ la cadena $rx^{i}yz^{i}s$ pertenece a $L$.
