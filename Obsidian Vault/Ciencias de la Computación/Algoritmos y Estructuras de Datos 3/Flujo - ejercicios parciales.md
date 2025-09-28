***

![[Pasted image 20240701173038.png]]
$a)$
Se tiene un grafo $G = (V_{clientes} \ \cup \ V_{proveedores}, E)$ que representa una red de una empresa de comunicaciones. Tenemos dos tipos de jerarquía en la red:
* Clientes
* Proveedores

Cada nodo en la red tiene un conjunto de vértices asociado a un cliente y/o proveedor de la red. Sabemos que el *ancho de banda de un proveedor* en una red es un $k \in \mathbb{N}$ tal que $k = \max(c(u,v)) \ \forall \ (u,v) \in E(G)$. Nuestra idea es encontrar un algoritmo que permita determinar el ancho de banda proveedor de un grafo $G$. Este problema es equivalente a encontrar el mayor $k$ en $G_k$. 



