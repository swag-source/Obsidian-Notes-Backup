***

Una *red de flujo* $G = (V,E)$ se define como un grafo orientado conexo que tiene, una *fuente s* y un *sumidero t*.

Asociada a toda red, tenemos una *función de capacidades* que asigna "cotas" o valores maximos a las aristas de una red $c : X \rightarrow \mathbb{R_{\geq 0}}$.  Nuestro problema se reduce en encontrar un **flujo** (cantidad de "caudal" a enviar por cada arco) entre *s* y *t* de mayor valor posible.

1. Salvo $s$ y $t$, en cada nodo la cantidad de flujo que entra al nodo debe ser igual a la cantidad de flujo que sale del nodo (deben sumar los que salen de $s$ = entran a $t$).
$$\sum_{w \in N⁻(v)} f(w \ \longrightarrow v) \ = \sum_{w \in N+(v)} f(v \ \longrightarrow w), \ \forall v \in V(D) $$
3. Por conveniencia, asumimos que para todo vértice $v \in V(G) \  \exists \ s \rightarrow v \rightarrow t$, es decir, existe camino entre $s$ y $t$. 
4. La cantidad $f(u,v)$ enviada por la arista $(u,v)\in E(G)$ debe cumplir $0 \leq f(u,v) \leq c(e)$. 

**Definición flujo:** Un *flujo* en una red $G$ es una función $f \in \mathbb{R}$, $f : V \times V \longrightarrow \mathbb{R}$ que satisface las propiedades (1) y (3) previamente explicadas. Tipicamente una red de flujos no contiene aristas dirigidas al vértice $s$.

**Problema del flujo máximo:** Dada una red con capacidades de flujo en los arcos, ¿cómo podemos enviar la máxima cantidad de flujo posible desde un origen a un sumidero determinados respetando las capacidades máximas de los arcos?

*Ejemplo (del cormen):* Se tiene una empresa productora que tiene una fabrica $s$ en Vancouver y depósitos $t$ en Winnipeg donde mantienen el stock. Cada contenedor de materia prima es enviado por una ruta de una ciudad a otra y entre cada ciudad se tiene una cantidad máxima que puede cargar cada camión de transporte $c(u,v)$. Dado que no tiene sentido producir mayor cantidad de materia prima de la que pueden enviar, entonces queremos maximizar la producción $p$ que se puede enviar por día dada la red de flujo o transporte.

![[Pasted image 20240624122320.png]]
Observamos que $(v_1, v_2) \in E(G)$ y $(v_2, v_1) \in E(G)$ lo cual por definición de una red de flujo no debería poder ocurrir. Para resolver este problema, utilizamos un vértice intermedio $v'$ para distribuir el flujo de $(v1, v2)$. Por ende, nos queda que $(v_1, v'),(v', v2)$ con mismo valor $f(u,v) = 10$.

Estas aristas que rompen la definición de una red de flujo se denominan *aristas antiparalelas.*  

**Modelando redes con aristas antiparalelas**
***
Cuando se nos presenta una red con *aristas antiparalelas*, la forma de resolver este tipo de situaciones es a partir de una extensión de mi red de flujo $G$ (que no contenga aristas antiparalelas). El caso (b) representa una solución a nuestro problema. Agregar un vértice que distribuye la misma cantidad de flujo entre los vertices $(v_1, v_2)$ antiparalelos.


**Modelando redes con varias fuentes y destinos**
***
Supongamos que nuestra fábrica del ejemplo anterior tiene varias fábricas $m \in \{s_1,s_2,...,s_m\}$ donde produce y varios destinos $n \in \{t_1, t_2, ..., t_n\}$ donde guarda el stock. Si diagramamos un ejemplo, se presenta de la siguiente manera.

![[Pasted image 20240624123309.png]]
Si quisieramos saber, por ejemplo, el flujo máximo sobre una red de varias fuentes y varios destinos, podemos pensarlo bajo la siguiente heuristica:
1. Agregamos una **superfuente** $s$ tal que la capacidad $c(s, s_i) = \infty, \ \forall i \ \in \ m$.
2. Agregamos un **superdestino** $t$ tal que la capacidad  $c(t, t_i) = \infty, \ \forall i \ \in \ n$.
3. Como ya tenemos una red con un $s$ y $t$, es equivalente a aplicar el algoritmo de fuente y destino único para encontrar flujo máximo en una red.

**Problema del corte mínimo**
***
**Definición corte:** Dada una red $G = (V,E)$, decimos que un **corte (S,T)** de la red es un subconjunto $S$ de la red tal que el destino $t$ no pertenece al subconjunto. Formalmente: $S \subseteq V / \{t\}$ tal que $s \in S$. 

De otra forma, decimos que el **corte** induce una partición de V en un subconjunto $S$ tal que $T = V - S$ con $s \in S$ y $t \in T$. Es decir, todo lo que no pertenece a S va a tener que estar en T.

**Definición flujo neto y capacidad de corte:** Si $f$ es un flujo, entonces el **flujo neto** de una red $f(S,T)$ a través del corte $(S,T)$ se define como:

$$f(S,T) = \sum_{u \in S} \sum_{v\in T} f(u,v) - \sum_{u \in S} \sum_{v\in T} f(v,u)$$
mientras que la **capacidad de un corte** es:
$$c(S,T) = \sum_{u \in S} \sum_{v\in T}c(u,v)$$

Es decir, la suma de los valores máximos que puede tomar cada "tubo" o arista de nuestra red de flujo.

Observamos dos casos para realizar cortes y sus flujos:
* En el primer caso vemos que un corte $S = \{s\}$ es válido ya que es $S \subseteq V(G)$ y $t \notin S$. Por otro lado, vemos que $|f| = 4$ ya que el flujo que sale de $s = 4 + 0 + 0$ y al no entrar ningún flujo a $s$ no restamos nada.
	* $f(S,T) = \sum_{u \in S} \sum_{v\in T} f(u,v) - \sum_{u \in S} \sum_{v\in T} f(v,u) = (4 + 0 + 0) - 0 = 4$
![[Pasted image 20240625133834.png|500]]
* Este segundo ejemplo muestra el valor del flujo cuando entra flujo a los vértices de corte (podemos pensarlo que solo nos interesan los vértices que se conectan con el exterior del corte).
![[Pasted image 20240625134555.png|500]]
* $s \longrightarrow 2 \implies 4, \ 2 \longrightarrow 3 \implies -4,\ 3 \longrightarrow 6 \implies 4, \ 6 \longrightarrow 7 \implies 0$ = $4 + 4 + 0 + (-4) = 4$ = $|f|$
* $c(S,T) = 10 \ (s) + 4 \ (3) + 0 \ (7) = 14$


*¿Pero, qué tiene que ver el problema del corte mínimo con el problema del flujo máximo?*

-> Entramos en el mundo de los **problemas duales** donde resolver un problema implica (implicitamente) resolver otro problema.
-> En el caso de corte mínimo, hallar el valor del mismo implica hallar el valor del flujo máximo para una red $G$.

**Lema:** Dada una red $G = (V,E)$ con función de capacidad $c$, un valor de flujo $f$ y un corte $S$, entonces se cumple que:
$$F \leq c(S,T).$$
Es decir, el valor de flujo de un corte siempre estará acotado por la capacidad del corte en $S.$

*Demo rapida:*
$$F = \sum_{u \in S} \sum_{v\in T} f(u,v) - \sum_{u \in S} \sum_{v\in T} f(v,u)  \leq (\sum_{u \in S} \sum_{v\in T}c(u,v) \ + \sum_{u \in S} \sum_{v\in T} 0) = c(S,T) \implies F \leq c(S,T) $$

**OBSERVACIÓN:** Si tenemos un corte C, y dijimos que $F \leq c(S,T)$, es posible que encontremos un corte $F' > c(S,T)$? Claramente esto no puede pasar, ya que, a lo sumo $F = c(S,T)$ por ende, en ese caso, estamos ante la situación en la que no existe otro flujo $F'$ tal que $F < F'$ ya que $F$ sería el maximo valor de flujo para ese corte.

![[Pasted image 20240625141514.png|500]]

**Redes residuales y caminos de aumento**
***
Una red residual, intuitivamente, podemos pensarla como un grafo $G_f$ (de una red de flujo $G$ con flujo $f$) el cual cada arista de la red admite una cantidad $c_f (u,v) = c(u,v) - f(u,v)$, es decir, puede admitir su costo total menos lo que ya está fluyendo. La noción de residual ya que nos queda un cierto "residuo" para poder saturar la capacidad de la arista.

$$c_f=
\   \left\{
\begin{array}{ll}
     c(u,v) - f(u,v) & (u,v) \in E \\
     f(u,v) & (v,u) \in E \\
     0 & cc. \\
\end{array} 
\right.$$

Como en una red residual, se cumple que si $(u,v) \in E \implies (v,u) \notin E$ entonces siempre se cumplirá una u otra.

![[Pasted image 20240625144101.png|400]]
* Si vemos la arista $(s,2) = (10,10)$ en el grafo $R(G,x)$ podemos ver que la arista está dada vuelta ya que, dada que la capacidad está saturada, únicamente podemos restar flujo de la arista y nunca agregar.
* Si vemos la arista $(s,4) = (15,10)$ como aún nos queda 5 unidades de flujo para poder pasar, entonces en $R(G,x)$ ponemos ambas flechas ya que podemos quitar flujo $(4,s)$ y agregar flujo $(s,4)$.


**Camino de aumento:** se define un camino de aumento como un camino $s \longrightarrow v \longrightarrow w \longrightarrow t$ perteneciente al grafo de la red residual.

![[Pasted image 20240625151438.png|600]]


Pero como sabemos que un camino de aumento, aún tiene capacidad para aumentar el valor del flujo que pasamos por cada arista, nos gustaría saber *cuanto* podemos aumentar cada arista.

Sea $\Delta : V \times V \longrightarrow \mathbb{R}$ una función de una red $G=(V,E)$ con capacidad $c$, un flujo factible $f$ y un camino de aumento P en $R(G,f)$, definimos:
$$\Delta(u \longrightarrow v)=
\   \left\{
\begin{array}{ll}
     c(u,v) - f(u,v) & (u,v) \in E \\
     f(u,v) & (v,u) \in E \\
     0 & cc. \\
\end{array} 
\right.$$
y

$$\Delta(P) = min_{(u,v) \in E}\{\Delta(u,v)\}$$

En castellano, estamos diciendo que, dado un camino *P* dentro de un camino de aumento, el valor $\Delta(P)$ es el valor más chiquito de la diferencia entre el costo de la arista y el flujo que está pasando.
Lo podemos pensar de alguna forma como una idea de "cuello de botella". No todas las aristas tienen la misma capacidad, pero siempre va a haber un mínimo que todas puedan pasar a la vez. Si tenemos 3 mangueras y las capacidades de cada manguera son (5,7,9), todas podrán pasar 5.


Todo esto nos lleva al siguiente teorema:

**Teorema:** Sea $f$ un flujo definido sobre una red  $G = (V,E)$. Entonces $f$ es un flujo máximo $\iff$ no existe camino de aumento en $R(G,f)$.

En otras palabras, si encontré un $f$ tal que no se pueda aumentar el valor del camino de aumento, entonces ese valor es el flujo máximo de una red de flujo y por ende es flujo máximo de la red.

*Demo (intuición)*
$(\implies$ Para la ida es sencillo, ya que si sabemos que $f$ es un flujo máximo, podríamos probar por absurdo intentando probar que existe un $f' > f$ tal que exista un camino de aumento $R(G,f')$. Como supusimos que $f$ es máximo y encontramos un flujo $f'$ más grande, entonces necesariamente $f$ es flujo máximo.

$( \impliedby$ Un poquito más complicada. La dejo al lector ja.


**Método de Ford-Fulkerson**
***
-> *Ford-Fulkerson* es considerado un método y no un algoritmo ya que engloba distintos algoritmos para otros problemas cuya complejidad depende de la implementación de cada algoritmo (ej. DFS).
-> Se basa en los tres conceptos importantes vistos anteriormente:
* Redes residuales.
* Camino de aumentado.
* Cortes.

```
Ford-Fulkerson(G: grafo, s: vertice, t: vertice)

para todo (u,v) ∈ G.e
	(u,v).f = 0             // seteamos el valor del flujo en 0.

while exista camino P desde s a t en la red residual R
	c_f(p) = min{c_f(u,v) : (u,v) ∈ P}
	para todo (u,v) ∈ P
		si (u,v) ∈ G.E
			(u,v).f = (u,v).f + c_f(p)
		else
			(v,u).f = (v,u).f + c_f(p)
endwhile

devuelve f
```
![[Pasted image 20240625162050.png]]
![[Pasted image 20240625162109.png]]

**Proposición:** Si la capacidad de los arcos de mi red de flujo es entera, entonces el valor del flujo máximo $f$ será entera. No aplica en el caso de los numeros racionales, ya que podemos tener un flujo $\in \mathbb{Q}$ (existe una salvedad que sería, multiplicar a todas las capacidades por el mcd del costo de todo vértice => lío).

Por lo que venimos viendo, según nuestra implementación, a la hora de buscar un camino de aumento nos estamos fijando si aún nos queda capacidad en una arista; si la hay, tomamos ese camino como posible y aumentamos el valor de flujo.
Con esta idea, se nos presenta el siguiente caso que rompe la idea de *Ford-Fulkerson* debido a que no estamos agarrando la mínima cantidad de aristas posibles. Sea $G$ la siguiente red de flujo:

![[Pasted image 20240625165136.png]]

Nuestro algoritmo toma el camino $s  \ \rightarrow \ u  \ \rightarrow \ v  \ \rightarrow \ t$ y dado que el cuello de botella del camino de aumento es 1, me obliga a hacer 1,000,000 para el camino $s  \ \rightarrow \ u  \ \rightarrow \ v  \ \rightarrow \ t$ + 1,000,000 para $s  \ \rightarrow \ v  \ \rightarrow \ u  \ \rightarrow \ t$ haciendo un total de 2,000,000 de ejecuciones de mi algoritmo (ineficiente).

**Implementación de Edmond-Karp**
***
La modificación de *F&F* propuesta por Edmond y Karp plantea el uso de BFS para realizar la búsqueda de camino de aumento, aprovechando la propiedad de BFS que:
 $$d(s,u) = \delta(s,u) \ \forall \ u \in V(G)$$

**Lema:** Sea $G = (V,E)$ una red de flujo con vértices source $s$ y target $t$, si ejecutamos Edmond-Karp sobre $G$, entonces para todo vértice $v \ \in \ V - \{s,t\}$, el camino mínimo $\delta_f (s,v)$ en la red residual $G_f$ es monotona creciente en cada aumento de flujo.

-> Basicamente, cada vez que corra EK, $\delta_{R_{i}} (s,v) \leq \delta_{R_{i+1}} (s,v)$ para toda $i$ iteración del algoritmo.

*Demo página 689 Introduction to Algorithms.*