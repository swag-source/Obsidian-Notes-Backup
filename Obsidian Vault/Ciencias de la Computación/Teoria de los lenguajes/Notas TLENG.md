
* $\text{STP}(e,t,x_1,...,x_n)$ : devuelve un valor booleano si el programa $e$ con entradas $x_1,...,x_n$ termina en $t$ o menos pasos
* $\text{SNAP}(e,t,x_1,...,x_n)$ : devuelve una tupla $(i, \sigma)$ donde $i$ es el número de instrucción y $\sigma$ es el estado de las variables de un programa en un tiempo $t$
	* $\forall n \geq 0, \text{ STP }(e,t,x_1,...,x_n)$ es total computable.
	* $\forall n \geq 0, \text{ SNAP }(e,t,x_1,...,x_n)$ es total computable.

**Codificación**
**De listas**
* Codificación de Gödel, donde $p_i$ representa al i-ésimo primo:
$$[a_1,...,a_n] = \Pi_{i = 1}^{n} p_i^{a_i}$$
**De programas**
* $\#(P) = [\#(l1), ..., \#(l_n)]$

*Ej de codificaciones computables:*
* Verificar si un programa $e$ tiene una instrucción en particular es computable
* Verificar si un programa $e$ termina con una cierta entrada en una cantidad de pasos acotada.
* Verificar si un programa tiene una cantidad de instrucciones $n$ (recorro la codificación de la lista y miro si tiene $n$ primos).

$\Phi_{e}^{(n)} : \mathbb{N}^{n} \rightarrow \mathbb{N}$ es la función que computa el número de programa $e$. Si $P$ es un programa de número $e$, entonces $\Psi_{P}^{n} = \Phi_{e}^{(n)}$.
**Funciones probadas computables**
![[Pasted image 20250625142658.png]]
**Funciones probadas no computables (para hacer reducciones)**
$$
f_1(x)=
\begin{cases} 
	1 & \text{si } \Phi_{x}(x)\downarrow \\
	0 & c.c.
\end{cases}
$$
$$
f_2(x,y)=
\begin{cases} 
	1 & \text{si } \Phi_{x}(y) = 0 \\
	0 & c.c.
\end{cases}
$$
$$
f_3(x,y,z)=
\begin{cases} 
	1 & \text{si } \Phi_{x}(y)\downarrow \text{ y }  \Phi_{x}(y) > z\\
	0 & c.c.
\end{cases}
$$
$$
f_4(x)=
\begin{cases} 
	1 & \text{si } \Phi_{x}(x)\downarrow \text{ y } \Phi_{x}(x) \neq x\\
	0 & c.c.
\end{cases}
$$
$$
g_1(x)=
\begin{cases} 
	1 & \text{si } \Phi_{x}(x)\uparrow \\
	0 & c.c.
\end{cases}
$$
$$
g_2(x,y,z,w)=
\begin{cases} 
	1 & \text{si } \Phi_{x}(z)\downarrow  \text{y } \Phi_{y}(w) \downarrow  \text{ y } \Phi_{x}(z) > \Phi_{y}(w)\\
	0 & c.c.
\end{cases}
$$
$$
g_3(x,y,z)=
\begin{cases} 
	z+1 & \text{si } \Phi_{x}(y)\downarrow  \text{y } \Phi_{x}(y) \neq z\\
	0 & c.c.
\end{cases}
$$
