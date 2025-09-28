***
Recorrido en profundidad
---
Sea $T$ un árbol generador de un grafo conexo $G$ enraizado en $r$, $V : \{\text{vertices distancia par de }r\}$, $W : \{\text{vertices distancia impar de }r\}$.

$a)$ Queremos probar que si existe una arista $vw \in E(G) - E(T)$ (la arista $vw$ no pertenece al árbol de *DFS*) tal que $v,w \in V$ o $v,w \in W$, entonces existe un ciclo de longitud impar.

Sea $e = vw$ una arista tal que $e \in E(G) - E(T)$ donde $T$ es un árbol generador DFS de $G$). Dado $e \notin E(T)$ y $e \in E(G)$, sabemos que $e$ tiene que ser una back-edge en $G$.

Consideremos ahora las distancias de la raíz hacia los vértices $v, w$:
* $dist(r,v) \equiv 0 \ (mod \ 2)$
* $dist(r,w) \equiv 0 \ (mod \ 2)$

Sea $T' = T \cup \{e\}$ el grafo resultante de agregar la arista $e$ que no pertenecía al árbol de DFS, por ende formando un ciclo tras su inserción. Observar que podemos determinar un ciclo $C$ de forma que $C = r \rightarrow \cdots \rightarrow v w \rightarrow \cdots \rightarrow r$.

Como la longitud del camino $C = dist(r,v) + |vw| + dist(r,w)$ y $|vw| = 1 \implies |C| \equiv 1 \ (mod \ 2)$ como se quería probar.

$b)$ Queremos probar que para toda arista $e : e \in E(G) / E(T)$ une un vértice $V$ con un vértice 








**Implementaciones ejercicios:**

Se visualiza mejor en la página "pseudoeditor.com"
![[Pasted image 20240524200518.png]]
```
//Diseñar un algoritmo de tiempo O(n + m) que, dado un grafo conexo G con pesos en sus aristas
//y un vértice v, determine el árbol de menor peso de entre todos los árboles v-geodésicos de G.

// Implementación a partir de lista de adyacencia

def void BFS_costo_minimo(G, v, cola, visitado, distancia, costo_minimo):
    While cantidadElementos(cola) != 0: // mientras la cola tenga vértices.
        v = desencolar() // el head de la cola ;)
        visitado[v] = True // mi nodo ya fue visitado 
        for all vertice in G.adyacentes[v]  // visito todos mis adyacentes y checkeo condicion
            if not visitado[vertice]:   // si se lo visita por primera vez ->
                visitado[vertice] = True
                distancia[vertice] = distancia[v] + 1
                costo_minimo[vertice] = costo(v, vertice) // asumo que hay una funcion costo que me guarda el costo de v -> w
                cola.encolar(vertice)
            Else    // si ya fue visitado el vertice -> 
                if(distancia[vertice] > distancia[v] and costo(v, vertice) < costo_minimo[v])
                    // reemplazo esa arista de costo por la más barata.
                    costo_minimo[vertice] = costo(v, vertice)
                    
        BFS_costo_minimo(G, vertice, *cola, *visitado, *distancia, *costo_minimo)
        
    Endwhile
    

def minimo_v_geodesico(G, v):
    n = size(G) // cantidad de vértices
    cola = []   // siguiente vertice a visitar
    visitado = [False] * n  // vertice fue visitado o no
    distancia = [-1] * n    // distancia vertice a raiz V
    costo_minimo = [-inf] * n // costo minimo desde la raiz de T BFS hasta todo vértice del grafo G
    distancia[v] = 0
    costo_minimo[v] = 0
    cola.encolar(v)
    
    BFS_costo_minimo(G, v, *cola, *visitado, *distancia, *costo_minimo)
    
    return costo_minimo
```

**Ejercicio 8**
```
// G se implementa por matriz de adyacencia
def transoformar_v_en_w(G, v, k, w) -> Secuencia[vector]:
    // defino una matriz de m x n que guarda mis sumas acumuladas desde v hasta w mod k
    filas = G.rows();
    columnas = G.cols();
    
    matrizAcumulador = [[-1 for j in range(columnas)] for i in range(filas)]; // tengo matriz M x N llena de "-1"'s
    
    matrizAcumulador[v][v] = G[v][v]; // el costo de mi vertice donde estoy parado.
    
    SecuenciaCostoVertice = [];
    
    SecuenciaCostoVertice.pushback(G.costo(v, v));
    
    return BFS_find_suma(G, v, k, w, matrizAcumulador[v][v], *matrizAcumulador, *SecuenciaCostoVertice)
    

def BFS_find_suma(G, v, k, w, sumatoria, matrizAcumulador, *SecuenciaCostoVertice):
    // paso recursivo
    for vertice in G.adyacentes[v]:
        If (matrizAcumulador[v][vertice] == -1) // si no fue visitado el vértice
            // piso la posición con lo acumulado hasta el momento.
            matrizAcumulador[v][vertice] = (sumatoria + G.costo(v, vertice)) mod k
            
        If(matrizAcumulador[v][vertice] == 0):
            return SecuenciaCostoVertice
 
        BFS_find_suma(G, vertice, k, w, matrizAcumulador[v][vertice], matrizAcumulador, SecuenciaCostoVertice.pushback(G.costo(v, vertice)));
                // agrego el vertice a mi "secuencia"
            
            
```

**Ejercicio 10**
![[Pasted image 20240603121647.png]]
* Consultar sobre implementación de Prim.
```
// representamos el conjunto de conjuntos como lista de lista de enteros.
// devuelvo mi AGM como tupla (Vagm(G), Eagm(G))
int distancia(list<int> X, list<int> Y) {
    total = 0;
    for(int i = 0, i < x.size(), i++){
        total += abs(X[i] - Y[i]);
    }
    
    return total;
}

Arbol prim(matrizCosto, vertice){
	n = len(matrizCosto);
	visitados = [];
    aristas = [];

	visitados.agregar(vertice);
	while(len(visitados) < n and !vacio(aristas)){
		
	}
    
    return (visitados, aristas);
    
}


AGM_Dist_Seq(c : lista<lista<int>>, k) -> Arbol:
    // construyo una matriz que almacena el costo de conjunto a conjunto.
    // tamaño: (n x n)
    matrizCosto = [[0 for j in range(c)] for i in range(c)];
    
    // como es un grafo simetrico, poblamos el primer cuadrante únicamente y espejamos el resultado.
    for(int i = 0, i < c.len(), i++){
        for(int j = i + 1, j < c.len(), j++){
            if(matrizCosto[i][j] == 0){
                matrizCosto[i][j] = distancia(c[i], c[j]);
                matrizCosto[j][i] = matrizCosto[i][j];
            }
        }
    }
    
    Arbol T = Prim(matrizCosto, 0) // arrancamos siempre por el primer conjunto/vertice => 0 es c[0] -> X1
    
    return T // = [v, e]
    
```