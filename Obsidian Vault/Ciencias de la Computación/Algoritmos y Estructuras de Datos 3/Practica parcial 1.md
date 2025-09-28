***
*Ej. 1)* 
Dado un digrafo $D = (V,E)$ decimos que $G$ es un *casi* DAG si es un DAG o si existe una arista $e \in E$ tal que $G - \{e\}$, entonces $G(V, E - \{e\})$ es un DAG.

¿Cómo determinamos si $G$ es un *casi* DAG?
* $G$ es un DAG
* Remuevo una arista $e$ y $G$ se convierte en un DAG.

Recordemos la siguiente propiedad: $G$ es un DAG $\iff$ no existe ciclo en $G$. 

¿De qué manera podemos verificar si mi grafo tiene un ciclo? Podemos utilizar DFS para detección de ciclos verificando mediante back-edges si un vértice $v$ previamente descubierto es alcanzable mediante un vértice $w$ descubierto en un tiempo posterior $\implies O(n + m)$ complejidad para verificar condición **1**.

Luego, queremos verificar la segunda propiedad de *casi* DAG. Si remuevo una arista $e$ y $G$ se convierte en un DAG $\implies$ *casi* DAG. Dado que tenemos $e$ aristas en el grafo y buscamos ver el resultado en $G - \{e\}$ si es DAG, corremos el algoritmo para detercar back-edges en G y, por cada arista $e$ back-edge, la remuevo del grafo $G$ y corro ciclos. $\implies O(m(n+m))$ 


**Algoritmo**
* Corro HayCiclos(G) para verificar si mi grafo originalmente no tiene ciclos. // O(n + m)
	* Si tiene ciclos -> Paso a la siguiente verificación de *casi DAG*
	* Si no tiene ciclos -> DAG => devuelve True.
* Remuevo las aristas back-edge de $G$ y verifico si luego de su remoción hay ciclo.
	* back-edge(G) // O(n + m) devuelve arreglo con back-edges
	* Para cada arista back-edge, la remuevo y corro hayCiclos(G - {e}) // O(m(n+m)) = O(m²)

**Pseudocódigo**
```
	arr<int> visitado = [0,...,0] // O(n)
	vector<e> back-edges = [e : (u,v)] // O(m)
	
	casiDAG(G,v):

		si (!hayCiclos(G,v)): // O(n+m)
			devuelve True

		hallarBackEdges(G) // O(n + m) modifica vector de back-edges.

		para todo e in back-edges: //O(m)
			remuevo e de G // O(1)
			
			si (!hayCiclos(G,v)): //O(n + m)
				devuelve True

		devuelve False

	setup(G):
		// Verifico cada componente conexa
		para todo v en G.V:
			si !visitado[v]:
				res = casiDAG(G,v)
		si (res):
			devuelve "Es casiDAG"
		devuelve "No es casiDAG"
```

*b)* Queremos probar que $G$ *casi DAG* $\iff$ existe una arista $e \in C$ tal que $G - \{e\}$ es *DAG*


*Ej 2.*

![[Pasted image 20250427181248.png]]
Queremos proponer una función recursiva $f : \mathbb{N}^{2} \rightarrow \mathbb{N}^{2}$ que resuelva el problema de calcular la máxima cantidad de pozos de agua que Lolo pisa minimizando la cantidad de pasos para llegar hasta la ubicación de su mamá.
En particular, la sintáxis de $f$ nos dice que:
$f(i,j) : p \text{ es la máxima cantidad de pozos que puede pisar Lolo si comienza su camino en el casillero (0, 0)}$ $\text{y lo termina en el (i, j), y } l \text{ es la minima cantidad de pasos que tiene uno de los caminos}$$\text{que alcanza ese máximo.}$ 

Observaciones.
El ejercicio nos dice que Lolo puede realizar tres tipos de movimientos.
* **Abajo:** $f(i+1,j)$
* **Derecha:** $f(i, j+1)$
* **Diagonal:** $f(i+1,j+1)$
Sabemos que por fuera de nuestra matriz, Lolo no podrá recorrer estos caminos $\implies$ nuestra función deberá devolver $(\infty,-\infty)$.

A su vez, notar que el caso base de nuestra función se define cuando $i = j = N$ $\implies$ Lolo tendrá que hacer 0 pasos para llegar a $(N,N)$ y puede o no encontrar un pozo $P$ en la posición $(N,N)$
* Si hay un pozo en $(N,N) \implies (1,0)$.
* Si no hay ningún pozo en $(N,N) \implies (0,0)$.

Pasos recursivos.
* $(i,j)$ es un pozo $\implies$ aumento mi cuenta en $P$ y en $l$
* $(i,j)$ no es un pozo $\implies$ aumento mi cuenta en $l$ y no en $P$.
¿En qué orden queremos maximizar/minimizar? Observar que el ejercicio nos determina que, en primer instancia, queremos maximizar la cantidad de pozos de agua que puede pisar; una vez maximizado este valor, queremos minimizar la cantidad de pasos.

$$
f_{P}(i,j) =
\begin{cases}
	(\infty, -\infty) && \text{si } (i > N) \lor (j > N)\\ 
	(1, 0) && \text{si } (i = j = N) \land ((i,j) \in P)\\
	(0, 0) && \text{si } (i = j = N) \land ((i,j) \notin P)\\
	(1+\text{pasoRecursivo}(i,j)_0,
	1+\text{pasoRecursivo}(i,j)_1
	)&& \text{si } (i,j) \in P \\
	
	(\text{pasoRecursivo}(i,j)_0 , 1 + \text{pasoRecursivo}(i,j)_1)
	&& \text{si } (i,j) \notin P
	
\end{cases}
$$

donde $\text{pasoRecursivo} : \mathbb{N}^{2} \rightarrow \mathbb{N}^{2}$ tal que $\text{pasoRecursivo}(i,j) =\text{min}_{l}\{\text{max}_{P}\{f(i,j+1), f(i+1, j), f(i+1,j+1)\}\}$ y nuestra función $f(1,1)$ resuelve el problema de hallar la maxima cantidad de pozos $p$ desde $(1,1)$ hasta $(N,N)$ con la mínima cantidad de pasos $l$.

**Complejidad:** Como determinamos si es necesario utilizar programación dinámica para nuestro algoritmo o si utilizar una implementación por recursión directa.

Utilizamos programación dinámica $\iff$ cant.Estados $<<<$ cant.Llamados recursivos

Observar que nuestro mejor caso para la función recursiva es que Lolo decida recorrer diagonalmente el parque llegando desde $(i,j) \rightarrow (N,N)$ mediante $f(i+1,j+1)$ $\implies$ por cada posición de la diagonal tengo 3 opciones para tomar y tengo $n$ posiciones $\implies \Omega(3^{n})$ llamados recursivos en mi mejor caso.

Por otro lado, observar que $\text{rango}(i) = \text{rango}(j) = \{1,...,N\}$, como tenemos $i \times j$ estados posibles $\implies O(N^{2})$ estados totales posibles.

como $O(N^{2}) <<< \Omega(3^{N}) \implies$ superposición de estados.

Propongamos un pseudocódigo para nuestro problema que resuelva el ejercicio con complejidad $O(N^{2})$.
```Pseudocódigo
dp <- [[(indef,indef),...],...,] // O(N²)
P <- matriz de booleanos si (i,j) es pozo.

defino pasoRecursivo(i,j) = min_{l}{max_{P}{(f(i+1,j), f(i,j+1), f(i+1, j+1))}}

f(i,j):	
	// Casos base
	si i > N o j > N
		devuelve (-inf, inf)
	si P[i][j] y i = j = N
		devuelve (1, 0)
	si !P[i][j] y i = j = N
		devuelve (0,0)

	// Paso recursivo
	si dp[i][j] no está definido:
		// Posición actual es pozo.
		si P[i][j]:
			dp[i][j] = (1+pasoRecursivo(i,j)[0], 1+pasoRecursivo(i,j)[1])
		sino:
			dp[i][j] = (pasoRecursivo(i,j)[0], 1 + pasoRecursivo(i,j)[1])
			
	devuelve dp[i][j]
```
	