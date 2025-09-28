***
*Teoría para esta guía:* [[Flujo en redes]]

$\text{Ej. 1}$
![[Pasted image 20240626103809.png]]

$a)$ **Verdadero** 
Sea $c(u,v)$ la capacidad de una arista $(u,v) \ \in \ E(G), \ u \in S, \ v \in V - S$ en una red de flujo $G$. Queremos ver que:
$$\sum_{(u,v) \in E(G)} c(u,v) \ \equiv \ 0 \ (mod \ 2)$$
Sabemos que si la capacidad de cada arista de $G$ es par, entonces: $c(u,v) = 2k_{uv}$, entonces:$$\sum_{(u,v) \in E(G)} c(u,v) \ \equiv \ \sum_{(u,v) \in E(G)} 2k_{uv} \ \equiv \ 2 \cdot\sum_{(u,v) \in E(G)} k_{uv}\  \equiv \ 0 \ (mod \ 2)$$
$b)$

$c)$ **Falso**

Sea $c(u,v)$ la capacidad de una arista $(u,v) \ \in \ E(G), \ u \in S, \ v \in V - S$ en una red de flujo $G$. Queremos ver que:
$$\sum_{(u,v) \in E(G)} c(u,v) \ \equiv \ 1 \ (mod \ 2)$$
Sabemos que si la capacidad de cada arista de $G$ es impar, entonces $c(u,v) = 2k_{uv} + 1$, por ende:
$$\sum_{(u,v) \in E(G)} c(u,v) \ \equiv \ \sum_{(u,v) \in E(G)} 2k_{uv}+1 \ \equiv 2 \cdot\sum_{(u,v) \in E(G)}k_{uv}+\sum_{(u,v) \in E(G)}1 \ \equiv 0 \ +\sum_{(u,v) \in E(G)}1$$
Dado que $\sum_{(u,v) \in E(G)}1 = |E|$, entonces.
$$\sum_{(u,v) \in E(G)}1 = |E|  \equiv 1 \ (mod \ 2) \iff |E| \ es \ impar$$


$2)$ El siguiente grafo $G$ representa un caso típico de una ejecución en $O(Fm)$ del algoritmo de *Ford-Fulkerson*. Observamos que en la primera iteración, si elegimos un camino por un algoritmo de DFS, entonces un camino de aumento posible es $s \rightarrow 2 \rightarrow 3 \rightarrow t$, dado que el cuello de botella es $min\{1000000,1\} = 1$, reducimos todos los valores del camino $P$ en 1. 
Observamos que para encontrar el máximo flujo en esta red, tendremos que realizar estas restas $2000000$ de veces incluyendo el camino $s \rightarrow 3 \rightarrow 2 \rightarrow t$. En particular, este ejemplo vale para toda arista $F$ (donde está $1000000$), pero siempre que la arista $2 \rightarrow 3$ valga 1.
![[Pasted image 20240626112800.png|500]]

$3)$ 
![[Pasted image 20240626115412.png]]
$a)$ Dada una implementación de *Edmonds-Karp* a partir de BFS, sabemos que el algoritmo no tiene una cota de complejidad que depende del flujo y capacidades de las aristas de $G$, sino de $|V|$ y $|E|$ de $G$.
Como sabemos que la cantidad de iteraciones de *Edmonds-Karp* está acotada por $O(VE)$ y BFS acotado por $O(E)$ cuando $E > V$, entonces BFS lo hacemos a lo sumo $O(VE)$ veces, implica que $O(V \cdot E \cdot E)$ $\in \ O(VE^{2}).$


$4)$
![[Pasted image 20240626142119.png]]
Queremos proponer un algoritmo que, dada una red $G$ y un valor de flujo máximo $F$, encontremos un corte de capacidad mínima para $G$.

Recordamos que el problema de hallar el valor de flujo máximo es un problema dual, ya que: $\text{hallar flujo máximo} \ \equiv \ \text{hallar corte de capacidad mínima}.$ Con esta lógica, podemos proponer un algoritmo que encuentre un valor de corte de capacidad mínima y compararlo con nuestro valor $F$. Si $F = c(S,T)$, por el Teorema de max-flow min-cut, entonces encontramos efectivamente corte de capacidad mínima para $G$.

Ent. Sea $F$ el valor de flujo máximo, sabemos que la cantidad de iteraciones en el peor caso para nuestro algoritmo está acotada por $O(F)$ (asumiendo que en cada iteración el valor de una arista crítica perteneciente al camino de aumento se modifique en 1 unidad). 

Luego, con BFS implementamos *F&F* para hallar cortes de capacidad mínima sobre una red $G$, sabiendo que $m > n-1$ entonces la complejidad de acotar $O(n + m)$ nos queda $O(m)$.

Finalmente, tenemos que $O(m)$ es la complejidad lineal de peor caso para nuestra implementación o $O(n + m)$ sin restricciones sobre m.

```
AlgoritmoLineal(G : red de flujo, f : flujo máximo):
	S <- {s}
	
	T = V - S
	
	redResidual(G,F); // O(m) construir mi red residual.
	
	corro BFS sobre mi red residual
```

$5)$ 
![[Pasted image 20240701120622.png]]

