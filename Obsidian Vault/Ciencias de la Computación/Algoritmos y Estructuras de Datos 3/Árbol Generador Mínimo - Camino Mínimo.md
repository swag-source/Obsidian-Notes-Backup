***
*Repaso definición: Árbol generador (AG)*

-> Dado un grafo $G = (V,E)$ decimos que **AG(G)** es un subgrafo generador (**contiene el mismo conjunto de vértices**) de G que es un árbol (**no tiene ciclos**).

* Muchas veces nos interesa conectar n puntos en una red.
* *Por ejemplo:* Si queremos cablear una ciudad X con la menor cantidad de cables posibles, entonces necesitamos plantear un árbol generador de la ciudad.

**Teorema:**
1. Todo *grafo conexo*, G tiene (al menos) un árbol generador.
	=> Pueden haber más de 1 árbol generador para el grafo G.
	
2. Sea G conexo. G tiene un único árbol generador $\iff$ G es árbol (o sea, es sí mismo).

3. Sea $T = (V, E_t)$ un $AG(G)$ con $G = (V,E)$, entonces ...

-> En muchos casos, queremos poder recorrer un grafo $G$ en particular para buscar, ya sea la distancia entre un vertice $A$ a un vertice $B$, o mismo la distancia entre un vértice $A$ a todo punto del grafo que tenga la menor distancia (somos económicos).

Tenemos dos algoritmos distintivos para recorrer: **BFS** y **DFS** -> ver [[Árboles]]

*Algunas consideraciones importantes:*
* **BFS** devuelve un árbol $v-geodésico$, es decir, la distancia entre todos los vértices en T es igual a la distancia de todos los vértices en G. -> sucede ya que es un algoritmo que va por "capas" de profundidad.


### Árbol generador mínimo
***

*Motivación:* Si bien anteriormente nos interesaba encontrar un árbol generador para un grafo, muchas veces tenemos una restricción por nuestro problema que es el **costo** de recorrer cada lugar.
-> *ej:* Si tengo una ciudad y quiero iluminar la ciudad entera, utilizar un bote para ir de una cuadra a otra me cuesta más que ir por tierra. De todas maneras queremos poder conectar esos $n$ puntos.

**Definición**
1. Sea $T = (V,E)$ un árbol y $l : X \longrightarrow R$ una función que a cada arista le asigna un costo a cada vértice del árbol, ent.
$$l(T) = costo(T) = \sum_{e \in T}l(e)$$
2. Sea $G = (V,E)$un grafo, entonces el **árbol generador mínimo de G**, notamos $AGM(G)$ es el árbol generador de $G$ de menor costo.
$$l(T) \leq l(T^{'}) \ \forall T^{'}$$
=> Es decir, de todos los árboles generadores posibles, el $AGM(G) = T$ es el árbol generador cuya suma de pesos de aristas es la más chica posible.


¿Qué algoritmo podemos hacer sobre G para encontrar el $AGM(G)$ para cualquier grafo (conexo) G?

-> **ALGORITMO DE PRIM**
-> **ALGORITMO DE KRUSKAL**

### Algoritmo de Prim
***
Este algoritmo utiliza la heuristica *greedy* donde en cada iteración toma una decisión localmente óptima (en este caso, elegir la arista de menor costo a $v$) para construir una solución globalmente óptima. 

-> Se busca que dado un vértice $v$, la sucesión de caminos de menor costo => árbol generador mínimo de G. 
* En este caso funciona por el principio de optimalidad de Bellman (subestructura óptimal).

*Idea:*
* Inicializamos un conjunto de aristas $E_{t} \longleftarrow \emptyset$ y $V_t = \{v\}$.
* Mientras $V_{t} \neq V$
	* Miramos las adyacencias de $v$ y elegimos la arista con menor costo.
	* Se agrega la tupla $E_t \longleftarrow (v,w)$ y $V_{t} \longleftarrow V_{t} \cup \{w\}$
	* Repetimos el ciclo.
* Devolvemos $(V_{t}, E_{t})$ => Nuestro árbol generador mínimo de G.

Pseudocódigo:
![[Pasted image 20240529164008.png]]

Visualización del algoritmo:
![[Pasted image 20240529163918.png|500]]


### Algoritmo de Kruskal
***
*Consideraciones:* La complejidad de los algoritmos para calcular el $AGM(G)$ depende fuertemente de la estructuras de datos utilizadas en su implementación.
A su vez, para grafos con pocas aristas, ***Kruskal*** es más rápido en ejecución que Prim.

# Camino mínimo en grafos
***

**Algoritmo de Floyd**
***
El algoritmo de Floyd consiste en hallar los caminos minimos de todo vértice a todo vértice. 


*Lema:* Al finalizar la iteración $k$ del algoritmo de Floyd, $l_{ij}$ es la longitud de los caminos mínimos desde $v_i$ a $v_j$ cuyos nodos intermedios son elementos de $V_{k} = \{v_1,...,v_k\}$, si no existe un ciclo de longitud negativa con todos sus vértices en $V_k$

