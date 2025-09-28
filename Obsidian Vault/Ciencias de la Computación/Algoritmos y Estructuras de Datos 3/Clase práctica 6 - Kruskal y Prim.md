***
**Definición**
Recordemos que un camino maximin es un grafo $G$, $c : E(G) \rightarrow \mathbb{R}$ su función de costos y $v,w \in V(G)$. Decimos que $P$ es un camino $\text{maximin}$ de $v \rightarrow w$ si se cumple que $P$ maximiza $c_{min}$.
$$c_{min} = \text{min(}c(vw) | vw \in E(P))$$

En lenguaje coloquial $\implies$ MaxiMin = MAXImizar la arista de MINImo costo por la cuál pasas. $\implies$ maximizar el camino más pequeño.

Si nos imaginamos los costos cómo capacidades, entonces queremos maximizar la capacidad que nuestro camino puede trasladar. Y la capacidad de un camino esta dada por la capacidad de su arista más pequeña. 

