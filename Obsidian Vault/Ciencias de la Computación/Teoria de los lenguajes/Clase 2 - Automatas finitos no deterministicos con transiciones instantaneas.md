***

Un autómata finito no deterministico con transiciones instantaneas son autómatas con propiedades especiales. Estos autómatas permiten las **transiciones instantaneas.**

Las **transiciones instantáneas** $\lambda$ son transiciones entre vértices del autómata que permite no computar ninguna información, simplemente "saltar" entre estados posibles sin tener que leer ningún valor.

**Ejemplo transición instantanea**
![[Pasted image 20250326174055.png]]
El siguiente autómata computa las cadenas con una cantidad par de 0's y cantidad par de 1's.  Decimos para este autómata que el lenguaje $L$ tal que:

$L(M) = \{\alpha \in \Sigma^{*} : |\alpha|_{0} \text{ mod } 2 = 0 \lor |\alpha|_{1} \text{ mod } 2 = 0\}$

![[Pasted image 20250327133840.png|500]]

**Autómata Finito No Determinístico con transiciones $\lambda$**
---
Un AFND-$\lambda$ es una 5-upla $<Q, \Sigma, \delta, q_0, F>$ donde:
* $Q$ es conjunto de estados.
* $\Sigma$ alfabeto.
* $q_0$ estado inicial.
* $F$ conjunto de estados finales.
* $\delta : Q \times (\Sigma \cup \{\lambda\}) \rightarrow \mathcal{P}(Q)$.

Vamos a querer mostrar la siguiente propiedad: "para todo *AFND-$\lambda$* existe un *AFND* (sin $\lambda$) que reconoce el mismo lenguaje".

***
**Relación potencia**

Dada una relación $R \subseteq A \times A$, y dado $n$ se define la *potencia* como $R^{n} = A \times A$ como
$$ R^{n} = 
\begin{cases} 
          id(A) & \ n = 0\\
          R \ \circ \  & c.c.
\end{cases}

$$
**Ejemplo:** $R = \{(a,b), (b,c), (c,d)\}$ entonces
$R^{0} = \{(a,a), (b,b), (c,c), (d,d)$
$R^{1} = R$
$R^{2} = R \cdot R = \{(a,c), (b,d)\}$ 
$R^{3} = R^{2} \cdot R =$ $\{(a,d)\}$

Se representa de la siguiente manera:

![[Pasted image 20250327134212.png|300]]

**Clausura transitiva**
Dada una relación $R \subseteq A \times A$ se define la clasura transitiva $R^{+}$
$$R^{+} = \bigcup_{k = 1}^{\infty} R^{k}$$
*Proposición*
* $R \subseteq R^{+}$
* $R^{+}$ es transitiva
* Si $S \subseteq A \times A, R \subseteq S$ y $S$ transitiva, entonces $R^{+} \subseteq S$

**Clausura transitiva-reflexiva $R^{*}$**
$$R^{*}  = \bigcup_{i = 1}^{\infty} R^{i} = R^{+} \cup id $$

Clausura $\lambda$
---
La clausura $\lambda$ de un estado $q$, $Cl_{\lambda}(q)$, es el conjunto de estados alcanzables desde $q$, siguiendo sólo transiciones $\lambda$. 
Esta noción de clausura transitivo-reflexiva sirve para definir $Cl_{\lambda}$

**Definición (clausura $\lambda$ de un estado)** 
Dado un AFND-$\lambda$ $(Q, \Sigma, \delta, q_0, F)$.
Sea $R \subseteq Q \times Q : R = \{(q,p) : (q,p) \in \delta(q,\lambda)\}$.
Definimos $Cl_{\lambda} : Q \rightarrow \mathcal{P}(Q)$,
$$Cl_{\lambda}(q) = \{(q,p) : (q,p) \in R^{*}\}$$

**Definición (clausura $\lambda$ de un conjunto de estados P)**

$Cl_{\lambda} : \mathcal{P}(Q) \rightarrow \mathcal{P}(Q),$ 
$$Cl_{\lambda}(P) = \bigcup_{q \in P} Cl_{\lambda} (q)$$

Función de transición-sin-$\lambda$ 
---
Sea *AFND-$\lambda$* $M = <Q, \Sigma, \delta, q_0, F>$ con $\delta : Q \times (\Sigma \cup \{\lambda \}) \rightarrow \mathcal{P}(Q).$
Definimos
$\widehat{\delta} : Q \times \Sigma \rightarrow \mathcal{P}(Q)$,
$\widehat{\delta}(q,a) = Cl_{\lambda}(\ \bigcup_{p \in Cl_{\lambda}} \delta(p,a) )$ 

$\widehat{\bar{\delta}} : Q \times \Sigma^{*} \rightarrow \mathcal{P}(Q), x \in \Sigma^{*}, \alpha \in \Sigma$
$$ \widehat{\bar{\delta}} = 
\begin{cases} 
          Cl_{\lambda}(q) \\
          \widehat{\bar{\delta}}(q,xa) = (\ \bigcup_{p \in \widehat{\bar{\delta}}(q,xa)} \widehat{\bar{\delta}}(p,a) \ )
\end{cases}
$$


Lenguaje aceptado por un AFND-$\lambda$
---
Sea *AFND-$\lambda$* $M = <Q, \Sigma, \delta, q_0, F>$ 
Decimos que un lenguaje aceptado por $M$, $\mathcal{L}(M)$, es el conjunto de cadenas aceptadas por el autómata $M$.
$$\mathcal{L}(M) = \{\alpha \in \Sigma^{*} : \widehat{\bar{\delta}}(q_0, \alpha) \cap F \neq \phi \ \}$$



**Teorema:** Dado un *AFND-$\lambda$* $M = <Q, \Sigma, \delta, q_0, F>$, hay un *AFND* $M' = <Q, \Sigma, \delta', q_0, F'>$ tal que $\mathcal{L}(M) = \mathcal{L}(M')$.




**Idea principal:** Todo este proceso de pasar un automata finito no deterministico con ciertas caracteristicas a un automata finito no deterministico "solo", es que aprovechamos la propiedad de que el tiempo de "cómputo" de un AFND normal es lineal y el resto no. De alguna manera, estaríamos "linearizando" el tiempo de computo partiendo de un automata más "complejo" en algo más fácil de computar.


**Practica**
ej 1. b. $\{w : w \in \{0,1\}^{*}, |w|_{0} \ mod \ 2 = 0\}$

![[Pasted image 20250327113212.png]]

