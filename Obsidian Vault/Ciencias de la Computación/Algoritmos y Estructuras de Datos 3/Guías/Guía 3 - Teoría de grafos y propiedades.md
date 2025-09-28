***
**Ejercicio 1 - Equilibrio Digrafo**
---
Queremos probar por inducción en $m$ que todo digrafo cumple:
$$\sum_{v \in V(D)}d_{\text{in}}(v) = \sum_{v \in V(D)}d_{\text{out}}(v) = |E(D)| = m$$
*Caso base:* $P(1)$
$$P(1) : \sum_{v \in V(D)}d_{\text{in}}(v) = \sum_{v \in V(D)}d_{\text{out}}(v) = 1$$
Si $m = 1$ entonces $D = (\{v1,v2\}, \{(v1,v2)\})$ o $D = (\{v1,v2\}, \{(v2,v1)\})$.
$\sum_{v \in V(D)}d_{\text{in}}(v) = d_{\text{in}}(v_1) + d_{\text{in}}(v_2) = 0 + 1 = 1$
$\sum_{v \in V(D)}d_{\text{out}}(v) = d_{\text{out}}(v_1) + d_{\text{out}}(v_2) = 1 + 0 = 1$
$\implies \sum_{v \in V(D)}d_{\text{in}}(v) = \sum_{v \in V(D)}d_{\text{out}}(v) = 1$ 

*Paso inductivo:*
*H.I:* $\sum_{v \in V(D)}d_{\text{in}}(v) = \sum_{v \in V(D)}d_{\text{out}}(v) = |E(D)| = m$

Asumo que vale la hipótesis inductiva para $m$, queremos probar que $P(m) \implies P(m+1)$.

Sea $D' = (V', E')$ tal que $|E(D')| = m + 1$.

$P(m+1) : \sum_{v \in V(D')}d_{\text{in}}(v) = \sum_{v \in V(D')}d_{\text{out}}(v) = |E(D')| = m+1$ 

Sabemos que $E(D') = E(D) \cup \{e_1\}$

$|E(D')| = |E(D) \cup \{e_1\}| = |E(D)| + |\{e_1\}| \overset{\text{H.I.}}{=} \sum_{v \in V(D)}d_{\text{in}}(v) = \sum_{v \in V(D)}d_{\text{out}}(v) + 1 = m + 1$  

Ejercicio 2 - Doble Grado
---
Queremos probar, por *reductio ad absurdum* que **todo grafo no trivial tiene al menos dos vértices del mismo grado**.

Por el siguiente método, sea $P: \text{"Todo grafo no trivial tiene al menos dos vértices del mismo grado".}$ Asumamos $\neg P$ y lleguemos a un absurdo de esto.

$\neg P: \text{"Todo grafo no trivial tiene a lo sumo dos vértices del mismo grado"}$.

Sea $G = (V,E)$ un grafo no trivial. 

Ejercicio 3 - Unicidad Grafo
---
Queremos probar que en forma constructiva que: $P(n) : \{\forall n, \exists D : \text{deg}_{out}(v) \neq \text{deg}_{out}(w) \ \forall v,w \in V(D) \ \land \ v \neq w \ \}$.

Supongamos que tenemos un digrafo $D = (V,E)$ el cual buscamos que sus aristas que el grado de salida de sus aristas sean todos diferentes. Sabemos que, para un grafo de $n$ vértices, tenemos un conjunto de opciones para cada vértice $\implies \text{deg}_{out}(v) \in \{0,...,n-1\}$ y $\text{deg}_{out}(v) \neq \text{deg}_{out}(w) \ \forall v,w \in V(D)$.

Construyamos $D$.
$D = (\{v_1, v_2, ..., v_{n-1}\}, E)$. Luego, $\forall (v,w), i < j \implies (v_i, v_j) \in E(D).$ Si tenemos para elegir con $n$ vértices entre $n-1$ grados, propongo que $deg(v_i) = n-1-i$ determine el grado de salida para cada vértice.


Dado que todo vértice tiene un grado distinto, queremos probar ahora que tal configuración es única para un digrafo de $n$ vértices.

Sea $D = (V,E), D' = (V',E')$ dos digrafos con $n$ vértices cada uno, donde todos los vértices tienen grados de salida distintos.

Etiquetemos los vértices de ámbos grafos en función de su grado de salida:
* En D: $V = \{v_1,...,v_{n-1}\}$ donde $deg_{out}(v_i) = i$ 
* En D': $V' = \{v'_1,...,v'_{n-1}\}$ donde $deg_{out}(v_i') = i$ 

Defino una función $\phi : V \rightarrow V'$ tal que $\phi(v_i) = v_i'$. Observar que esta función es una biyección pues, para toda $v \in V, \ \exists ! \ v' \in V'$  tal que $\phi(v) = v'$.

Por la construcción que hemos establecido, vᵢ tiene exactamente i aristas salientes. Para que $deg_{out}(vᵢ) = i$, $v_i$ debe tener aristas dirigidas exactamente hacia los vértices {v₀, v₁, ..., vᵢ₋₁}.
- De manera similar, v'ᵢ debe tener aristas dirigidas exactamente hacia los vértices {v'₀, v'₁, ..., v'ᵢ₋₁}.
- Por lo tanto, (vᵢ, vⱼ) ∈ E si y solo si j < i
- Y (v'ᵢ, v'ⱼ) ∈ E' si y solo si j < i
- Así, (vᵢ, vⱼ) ∈ E si y solo si (φ(vᵢ), φ(vⱼ)) ∈ E'

Ciclo Compartido
---
Sean $P$ y $Q$ dos caminos en $G$ con $P \neq Q$ que unen $v \rightarrow w$. Sabemos a su vez que $v = v_0 = w_0$ y $v_p = w_q = w$. Dadas estas hipótesis, queremos probar que $G$ tiene un ciclo cuyas aristas pertenecen a $P$ o $Q$.

**Si C es un ciclo simple:**
Sabemos que $P : v_0 \rightarrow ... \rightarrow v_p$ y a su vez $v_0 = w_0, v_p = w_q = w$ 
$\implies P : v_0 = v \rightarrow \overset{\text{P}} \cdots \rightarrow v_p = w$

Luego $Q : w_0 = v_0  \rightarrow \overset{\text{Q}} \cdots \rightarrow w_q = w$

Como $G$ es un grafo y sabemos que $(u,v),(v,u)$ son caminos válidos

$C : v_0 = w_0 = v \rightarrow \overset{\text{P}} \cdots \rightarrow v_p = w_q = w \rightarrow \overset{\text{Q}} \cdots \rightarrow w_0 = v_0 = v$ observar que mediante las aristas de $P$ y $Q$ formamos un ciclo $C$ mediante las aristas que pertenecen a tales caminos. Probamos de esta manera que $G$ tiene un ciclo y sus aristas pertenecen tanto a $P$ y a $Q$.

**Si C no es un ciclo simple:**
Sabemos que si $C$ no es un ciclo simple, entonces podemos describir $P(v,w)$ tal que:

$P : v_1 \rightarrow \overset{\text{P}} \cdots \rightarrow v_i$

Unididad de grados
---
*Demostración:*
Sea $G_2 = K_2$ y $G_{n+1} = (G_n \cup K_1)^{c}, \ \forall n \geq 2$ Queremos probar que $G_n$ tiene un único par de vértices de igual grado.

$P(n) : G_n =$ "$(G_{n-1} \cup K_1)^{c}$ tiene un único par de vértices de igual grado".

Quiero probar que $P(n) \implies P(n+1)$.

*Caso base:*
$P(2): G_2 = (G_1 \cup K_1)^{c}$ tiene un único par de vértices de igual grado.

Como $V(G_1) = \{v_1\}$, $V(K_1) = \{v_2\}$, $E(G_1) = E(K_1) = \phi$. Entonces, $G_2 = (\{v_1, v_2\}, \{(v_1, v_2)\})$ observamos que $deg(v_1)$ y $deg(v_2)$ es igual y no existe otro par de vértices en $G_2$ con el mismo grado.

*Paso inductivo*
Asumimos que se cumple la hipótesis inductiva.
* H.I.: $P(k) : G_k =(G_{k-1} \cup K_1)^{c}$ tiene un único par de vértices de igual grado.

Quiero probar que:
$P(k+1) :$ "$G_{k+1} =(G_{k} \cup K_1)^{c}$ tiene un único par de vértices de igual grado."

Sea $G' = G_{k+1}$ un grafo de $k+1$ vértices. Remuevo un vértice de $G_{k+1}$ y probemos que se cumple la propiedad para el grafo resultante.

Sea $G' = G_{k+1} - \{v\} = (G_{k} \cup K_1)^{c} - \{v\}$.

Queremos ver que $(G_{k} \cup K_1)^{c} - \{v\}$ tiene un único par de vértices de igual grado.

Sabemos que $(G_k \cup K_1)^{c} - \{v\} = G_k^{c} \cup K_1 - \{v\}$ 
