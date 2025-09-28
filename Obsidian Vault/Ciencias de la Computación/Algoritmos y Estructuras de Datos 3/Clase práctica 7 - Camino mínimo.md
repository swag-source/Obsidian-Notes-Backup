***
*Repaso hasta ahora:*
* Vimos como representar grafos y que son.
* Algoritmos de **recorrido** y obtención de **árbol generador** de un grafo AGM(G) (BFS y DFS).
* Algoritmos de **árbol generador mínimo** (Prim y Kruskal).

**Problema motivación**

**BFS**/**Dijkstra**/**Bellman-Ford**
***
Sea $G = (V,E)$ un $(di)$grafo con una función de costo para las aristas $c: E \longrightarrow \mathbb{R}$ y $v$ un vértice de $G$. Para todo $w \in V$, encontrar la mínima suma del costo de las aristas de un recorrido desde $v$ a $w$.
- Complejidad => $O(|V| + |E|)$ **sobre lista de adyacencias** (recordamos que las complejidades dependen de la estructura de datos que utilizamos).
- Con **Dijkstra** no podemos resolver así nomás => $costo \geq 0$. => 
- Con **Bellman-Ford** no podemos así nomás => **No pueden haber ciclos negativos.**
- Con **BFS** no podemos resolver así nomás => **Todas las aristas tienen que tener el mismo costo.**

**Complejidades**:
 * **BFS**: $O(|V| + |E|)$.
 * **Dijkstra:** $O(n²)$ si implementamos matriz de adyacencia, $O((V+E)log(v))$ por cola de prioridad. 
 * **Bellman-Ford:** $O(mn)$.
 
-> Camino mínimo $\nRightarrow$ Recorrido mínimo. 

### Policías
***
![[Pasted image 20240529180041.png]]

* $V = \{(v_{1}, p(v_{1})), ..., (v_{n}, p(v_{n}))\}$ conjunto de tuplas donde $p(v_{n})$ es un booleano que representa si una esquina tiene policía o no.
* $E(G)$ = E => Las calles.

Tenemos varias opciones para implementar esto:

1. Correr **BFS** desde c/policía. => voy guardando todos los vértices que estan a distancia $\leq$ 5 de cada esquina de policía. $\Theta(k(n+m))$. el $k$ ya que hacemos por cada arista un BFS. 
2. Agregar la "central de policía" conectada a todo yuta. => $O((m+k) + (n+1))$ $\equiv$ $O(m+n) \ \equiv \ \Theta(m+n).$

### Martín y los Mares
***
![[Pasted image 20240529182201.png]]

Modelemos el problema (con digrafos):
* $V$ = conjunto de islas.
* $E$ = rutas entre cada isla $v$.
* $c(e)$ = $((\sum \text{percebes}) * (1-\text{porcentaje}))$.

>[!Lema]
> Sea P el camino mínimo de A a B que pasa por $(u,v)$ y no pasa por otra arista de tortugas, entonces $W(P) = w^{+}(A,u) * c(u,v) + w^{+}(v,B)$

ent. 

Costo = $min(w^{+}(A,B), min_{(u,v)\in \text{tortuguita}} \{w^{+}(A,u) * c(u,v) + w^{+}(v,B)\})$.

### Manuel y los monstruos
***
![[Pasted image 20240529193418.png]]

**Modelado del problema:**
* Modelamos el problema a partir de un $(di)$grafo, o un recorrido *R* que empieza en el nodo $m_{1}$ y termina en $m_{n}$
* ¿Tenemos alguna cota para el máximo puntaje? Depende de si existe un ciclo en *C* de longitud positiva alcanzable por $m_{1}$ y que luego alcanza $m_{n}$. => se **demuestra**.
* Asumimos que no hay ejes salientes de $m_{n}$.

*Demostración:* $\nexists$ un ciclo en *C* de longitud positiva alcanzable desde $m_{1}$ y $m_{n}$ alcanzable desde *C* $\iff$ Hay puntaje máximo.
$\equiv$ 
$\exists$ un ciclo en *C* de longitud positiva alcanzable desde $m_{1}$ y $m_{n}$ alcanzable desde *C* $\iff$ No hay puntaje máximo.
* Para probar máximos (constructivamente) armo un grafo y probamos que hay un máximo cualquiera.

$\Leftarrow)$ Sea $M > 0$.
Sé que $\exists z \in C$ tal que $P_{m,z} = m...z$ y $P_{z,m_{n}} = z...m_{n}$ 
ent. defino $P_{k}$ un camino tal que va de: 

$P_{k} = P_{m,z} \ \cup \ P_{z,m_{n}} =  m_{1} \longrightarrow z \longrightarrow z \longrightarrow \ ... \ k \ \text{veces} \ ...\ \longrightarrow z \longrightarrow m_{n}$.      

Si vemos el costo de $P_{k}$ => $w(P_{k}) = w(P_{m, z}) + k * w(C) + w(P_{z, m_{n}}) \geq M$  

ent. despejando por $w(C)$:

$k > \frac{M-w(P_{m, z})-w(P_{z, m_{n}})}{w(c)}$ <=> $w(c) > 0$

$\Rightarrow)$ Por inducción en la cant. de ciclos.

Sea $G$ sin ciclos de longitud positiva. Si $P = m_{1} \ ... \ m_{n}$ no tiene ciclos $\implies$ $w(P) = \  \sum_{e \in P} w(e) \leq \ \sum_{e \in P} \ max\{w(v \rightarrow w), vw \in E(G)\} \  \leq (n-1) * max\{w(v \rightarrow w), vw \in \ E(G)\}.$
Sea $P = m_{1} \ ... \ m_{n}$ con $k+1$ ciclos. Sea $C \in P$ un ciclo. Sea $z \in C$ 

$\implies P = m_{1} \ ... \ z \ ... \ z \ ... \ m_{n} \ \equiv P_{m_{1}, z} + C + P_{z, m_{n}}$. 

ent. 

$w(P) = w(P_{m_{1}, z}) + w(C) + w(P_{z, m_{n}}) \ \leq \ w(P_{m_{1}, z}) + w(P_{z, m_{n}}) \ \leq \ (n-1) * ...$  









