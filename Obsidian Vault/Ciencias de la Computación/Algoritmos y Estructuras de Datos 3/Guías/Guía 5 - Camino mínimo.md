***
**Bellman-Ford**
*Cabinas compartidas*

$a.$ Queremos modelar el problema de *Ciclo Puré* en una ciudad. Sea $c : E \rightarrow \mathbb{R}$ la función de costo que asigna un valor de cobro al recorrido entre un peaje $i \rightarrow$ peaje $j$.

¿Cuando ocurre un ciclo puré?
Sabemso que un un ciclo puré ocurre cuando un automovilista toma una secuencia de peajes $P$ y, al final del recorrido, el mismo regresa al punto de inicio con mayor dinero del cual empezó su recorrido. Formalmente, $P = v \rightarrow \cdots w \cdots \rightarrow v$ un camino entre peajes, $w(P) < 0$.
Análogamente, sabemos que $\text{hay ciclo puré} \iff \text{hay ciclo de peso negativo}$.

**Modelado:** Sea $G = (V,E)$ un grafo que representa las conexiones entre peajes tal que $V = \{\text{peajes de la ciudad}\}$ y $W = \{\text{conexiones entre peajes}\}$ con $w : E \rightarrow \mathbb{R}$ la función de costo para recorrer un peaje la definimos como $w = c_{ij} + c_j$ ($c_{i} < 0$ inverso, $c_{i} > 0$ normal).
A su vez, sabemos que $\text{hay ciclo puré} \iff \text{hay ciclo de peso negativo}$.

**Resolución:** Quiero proponer un algoritmo que determine, dado una ciudad $G$, si la misma tiene ciclo puré (análogo a hallar ciclos de peso negativo).

Sabemos que Bellman-Ford resuelve el problema de detección de ciclos negativos en un grafo $G$, propongo:

**Algoritmo**
* Construyo mi grafo $G$ $\implies O(n+m)$
* Corro Bellman-Ford($G$) $\implies O(nm)$ 
* hay ciclo puré $\iff$ Bellman-Ford($G$) = 1 (detectó ciclo puré) $\implies O(1)$

**Complejidad:** $O(n+m+nm+1) \in O(nm)$ 

$b.$ Queremos extender nuestro modelado para resolver el problema de las cabinas mixtas. Observar que en toda cabina mixta, buscamos tomar una decisión dependiendo si el conductor **pagó** o **cobró** previamente.
Nuestra estructura no contiene información sobre el estado en el cual el conductor se encontraba previo a llegar a la cabina $i$-ésima. Podemos representar esta decisión tal que:
* **Conductor pagó previamente:** 0.
* **Conductor cobró previamente:** 1.
Entonces, si partimos de un vértice $(i,0) \rightarrow (j,1)$ con $i \in V$ $j \in V'$ donde $V'$ es el conjunto de cabinas especiales, en la cabina le deberán pagar. Al igual $(i,1) \rightarrow (j,0)$, entonces el conductor deberá pagar en $j$.

**Modelado:**
Propongo que $G = (V,E)$ tal que:
* $V = \{(i, s) : i \in \{\text{cabinas}\}, s \in \{\text{pago, cobro}\}\}$.
* $E =$ $\{(i,j) : i \in V \lor V' \ \land \ j \in V \lor V'\}$
* $w : e \rightarrow \mathbb{R}$ tal que:
	* $w((i,s), (j,0)) = w((i,s), (j,1)) = c_{ij} + c_j$ si $i,j$ son cabinas regulares
	* $w((i,0), (j,1)) = c_ij$  

**Resolución:**
Al igual que el anterior ejercicio, queremos resolver el problema de encontrar ciclos de peso negativo en nuestro grafo $G$. Si corremos Bellman-Ford nuevamente sobre la estructura actualizada, queremos que nuestro algoritmo devuelva $1 \iff \text{hay ciclo puré}$.


**Complejidad:** Dado que por cada vértice $v \in V(G)$ ahora tenemos una copia $\implies |V'| = 2n \in O(n)$ y luego, para la cantidad de aristas $e \in E(G)$ tenemos en peor caso, 4 aristas nuevas adyacentes al vértice $\implies |E'| = 4m \in O(m)$. Por ende, tenemos $O(nm)$ estados posibles.







**SRD's (Sistema de diferencias restringidas)**

Ej 9)

Queremos probar que si $D(S)$ tiene un ciclo de peso negativo, entonces $S$ no tiene solución. Es decir, $\text{D(S) tiene un ciclo negativo} \implies \text{S no tiene solución}$.

$D(S)$ tiene un ciclo de peso negativo $\implies$ $S$ no tiene solución.

Sea $D$ el digrafo ponderado generado por el conjunto de inecuaciones $S$. 


$10)$
![[Pasted image 20240701130816.png]]
$a)$ Tenemos $n$ clientes en el supermercado tal que $C = \{c_1, c_2, ..., c_n\}$ y un conjunto de cajas $M = \{1, ..., n\}$ donde queremos asignar a cada persona en función de dos restricciones: su "likelyhood" y su "killhood". Estos dos parametros indican restricciones para nuestro sistema, ya que dos personas $c_i$ $c_j$ que se pelean deberán tener $K_{ij} > 0$ cajas de separación. Por otro lado, si dos clientes $c_m$ $c_k$ son amigos, queremos que $d(c_k , c_m) \leq L_{mk} = L_{km}$.
* Pedimos que la distancia de dos personas peleadas sea menor a un $K_{ij}$ (asumimos que nos lo pasan como parametro). $\implies \ c_i - c_j \leq K_{ij}$
* Pedimos que $\delta(c_k , c_m) \leq L_{mk}$, entonces $-L_{km} \leq c_{k} - c_{m} \leq L_{km} \implies c_{k} - c_{m} \leq L_{km} \ \land \ c_{k} - c_{m} \geq -L_{km}$ pero $c_{k} - c_{m} \geq -L_{km} \ \equiv \ c_m - c_k \leq L_{km}$ a partir de esto sale que
	-> $c_{k} - c_{m} \leq L_{km}$
	-> $c_{m} - c_{k} \leq L_{km}$

Ent. nos queda el siguiente sistema de restricciones.

$$Modelo=
\   \left\{
\begin{array}{ll}
	 c_{i} - c_{j} \leq K_{ij}\\
     c_{k} - c_{m} \leq L_{km} \\
     c_{m} - c_{k} \leq L_{km} \\
\end{array} 
\right.$$

**Camino mínimo en DAG's y Floyd-Warshall**
***
$13)$
![[Pasted image 20240701152409.png]]
Recordemos la propiedad fundamental de Floyd-Warshall.

Sabemos que, por definición, $d(v,w) = \text{min}_{v,w \in V(G)}\{|P(v,w)|\}$. En particular, nuestro algoritmo de *Floyd-Warshall*, busca el camino mínimo entre toda arista $(v,w)$ utilizando $k$ aristas intermedias. En particular, cuando llegamos a la iteración $k = n - 1$, al acabar, hemos probado todas las aristas intermedias y computamos el camino mínimo entre toda arista $(v,w)$.

Por otro lado, sabemos que *Floyd-Warshall* computa correctamente el valor del camino mínimo entre todo vértice $(v,w)$ por la propiedad que cumplen los caminos de **subestructura optimal**. Es decir:
* $dist(i,j) = dist(i,k) + dist(k,j) \implies$ tanto $dist(i,k)$ y $dist(k,j)$ deben ser también válidas.

¿Cómo resuelve entonces nuestro algoritmo esta verificación?
Si partimos de $k = n-1$ hasta llegar a $k = 0$ donde comprobamos efectivamente que podemos descomponer estos caminos, implica que el grafo $M$ es producto de aplicar $FW$ a algún grafo $G$.

```
res <- matriz (n x n).
verificarFW(M : grafo) -> grafo {
	para todo k = n-1 hasta 0
		para todo i = 0 hasta n-1
			para todo j = 0 hasta n - 1
				si (i == j):
					continua;
				si (M[i][j] <= M[i][k] + M[k][j]):
					devuelve "no es FW" // Encontré un camino más corto partiendo de una supuesta matriz de Floyd-Warshall
				sino:
					res[i][j] = dist[i][k] + dist[k][j]
	devuelve res;
}
```


![[Pasted image 20240701160627.png]]

Recordemos la definición de una arista $st$-eficiente.

Se dice que una arista es $st-$eficiente si: $d(s,t) = d(s,v) + c(v \rightarrow w) + d(w, t)$, es decir, $(v,w)$ pertenece a un camino mínimo entre $(s,t)$.

Dado que queremos encontrar la arista $(v \rightarrow w)$ que pertenezcan a la mayor cantidad de pares $(s,t)$, podemos verificar la propiedad de $st$ eficiencia una vez que computamos $d(u,v)$ a todo vértice y llevar cuenta, por cada arista, cuantas veces se cumple la propiedad.

**Algoritmo:**
* Defino un diccionario que lleva cuenta, para toda arista $(u,v)$, cuantas veces la misma pertenece a un camino mínimo. $O(m)$
* Corremos FW sobre $G$ para calcular $d(u,v)$ $\forall (u,v) : u \neq v \in V(G)$ $O(n^{3})$
* Iteramos sobre la matriz de distancia verificando la propiedad $st$ $O(n^{3})$
* Una vez computada la propiedad, buscamos dentro del diccionario la arista $(u,v)$ tal que $\text{max}_{u,v \in V(G)}\{\Sigma \text{ 1 si }d(u,v)\text{ st-eficiente}\}$

```
cantSTeficiente <- dicc{arista : int}
dist <- matriz(n x n)
costo <- matriz(n x n)

aristaMaxST(G : grafo) -> int {
	para toda e en G.E: // O(m)
		cantSTeficiente[e] = 0;
	
	FW(G) // APSP O(n³)

	// Checkeo st-eficiencia
	para todo s in G.V
		para todo t in G.V
			para toda arista e = (u,v) in G.E
				si dist(s,t) = dist(s,u) + c(u,v) + dist(v,t)
					cantSTeficiente[e]++;


	cantApariciones = 0;
	arista = null;	
	para todo e en G.E: // O(m)
		cantApariciones = max(cantApariciones, cantSTeficiente[e]);
		arista = e
		
	devuelve (arista, maximaST)
}
```

![[Pasted image 20250421171550.png]]$a.$ Queremos definir una función recursiva $d : V(D) \rightarrow \mathbb{Z}$ tal que $d_v(w)$ calcula la distancia de $v$ a todo vértice $w \in V(G)$.

**Observaciones:** Sabemos que $D$ es un DAG, por ende, al no tener ciclos, sabemos que mi función recursiva no se indefine para ningún $w \in V(G)$.

Entonces:
$$d_v(w) = 
\underset{z \in N_{\text{in}}(w)}{\text{min}}\{{d_v(z) + c(z \rightarrow w)\}} 
$$
Probemos el ejemplo. Sea $G=(V,E)$ el siguiente grafo.
![[Pasted image 20250425124511.png|400]]
$d_1(7) = \underset{\{4,5,6\}}{\text{min}}\{{d_1(4) + c(4 \rightarrow 7), d_1(5) + c(5 \rightarrow 7)\}, d_1(6) + c(6 \rightarrow 7)\} }$
$=\underset{\{4,5,6\}}{\text{min}}\{{d_1(4) + 3, d_1(5) + 5, d_1(6) + 10\}}$

* $d_1(4) = \underset{\{2\}}{\text{min}}\{{d_1(2) + 4\}} = 10$
* $d_1(5) = \underset{\{2,3\}}{\text{min}}\{{d_1(2) + 8, d_1(3) + 2\}} = \text{min}\{6 + 8,3 + 2\} = 5$
* $d_1(6) = \underset{\{3\}}{\text{min}}\{{d_1(3) + 9\}} = 12$
ent.

$=\underset{\{4,5,6\}}{\text{min}}\{{d_1(4) + 3, d_1(5) + 5, d_1(6) + 10\}} = \text{min}\{{10 + 3, 5 + 5, 12 + 10\}} = 10$

Este camino mínimo se alcanza mediante $P = 1 \rightarrow 3 \rightarrow 5 \rightarrow 7$.

Propongamos el siguiente algoritmo de DP Top-Down.
```Python
import math
# Lista de adyacencia que representa los vecinos de ENTRADA para cada vértice
D = [
    [],     # Vecinos de entrada del vértice 0: ninguno
    [0],    # Vecinos de entrada del vértice 1: {0}
    [0],    # Vecinos de entrada del vértice 2: {0}
    [1],    # Vecinos de entrada del vértice 3: {1}
    [1,2],  # Vecinos de entrada del vértice 4: {1,2}
    [2],    # Vecinos de entrada del vértice 5: {2}
    [3,4,5] # Vecinos de entrada del vértice 6: {3,4,5}
]

# Matriz de pesos (c)
c = [
    [-1, 6, 3, -1, -1, -1, -1],  # Pesos desde el vértice 0
    [-1, -1, -1, 4, 8, -1, -1],  # Pesos desde el vértice 1
    [-1, -1, -1, -1, 2, 9, -1],  # Pesos desde el vértice 2
    [-1, -1, -1, -1, -1, -1, 3], # Pesos desde el vértice 3
    [-1, -1, -1, -1, -1, -1, 5], # Pesos desde el vértice 4
    [-1, -1, -1, -1, -1, -1, 10], # Pesos desde el vértice 5
    [-1, -1, -1, -1, -1, -1, -1]  # Pesos desde el vértice 6
]
# Vector de distancias inicializado (infinito para todos excepto el origen)
dist = [0] + [math.inf] * 6  # [0, inf, inf, inf, inf, inf, inf]
# Vértice de origen
v = 0

def recursiveSP(w) -> int:
    if v == w:
        return 0
    if dist[w] != (math.inf):
        return dist[w]
    else:
        for z in D[w]:
            dist[w] = min(dist[w], recursiveSP(z) + c[z][w])
        return dist[w]
        

def shortestPathDAG(w) -> int:
    dist[v] = 0
    res = recursiveSP(w)
    print(res)
    return 0

vertice = 6 # vertice -> [0,...,n-1]
shortestPathDAG(vertex)
```

**Complejidad:** Para un algoritmo de camíno mínimo sobre DAG's, la complejidad de nuestro algoritmo es $O(n + m)$.
Observar que, partiendo de $w$, tenemos como máximo $n-1$ vértices vecinos a mi $w$ $\implies$ tendremos que recorrer $O(n)$ vértices vecinos en peor caso.
Luego, para cada uno de esos vértices vecinos $z$ tendremos que recorrer la arista $z \rightarrow w$ $\implies$ tendremos que recorrer todos los vértices $z \rightarrow w$ a lo sumo una vez para computar el camino mínimo en el DAG $\implies O(m)$.
Por ende $O(n + m)$ complejidad final.

