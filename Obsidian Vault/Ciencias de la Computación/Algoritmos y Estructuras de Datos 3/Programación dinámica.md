***

Programación dinámica es una técnica algoritmica la cual consiste en resolver problemas a partir de la combinación de subproblemas (cuya solución ya conocemos) de menor tamaño.

Un concepto clave a la hora de identificar un problema *válido* para programación dinámica es la **superposición de estados**, esto significa que un problema comparte subproblemas con otros.

Esta técnica nos obliga a utilizar **estructuras de memoización** para "guardar" o tener "precomputada" información que podríamos llegar a utilizar para resolver un problema más grande en siguientes instancias de la solución.

Típicamente utilizamos esta metodología en problemas de:
-> *optimización algoritmica* (maximizar o minimizar valores)
-> *algoritmos de camino mínimo* (comparten la propiedad de **subestructura optimal**)

Para desarrollar un algoritmo de programación dinámica, se siguen los siguientes pasos:
* Caracterizamos la estructura para una solución óptima (es decir, de que forma presentamos nuestra solución óptima) -> vector, matriz, lista enlazada etc.
* Definir recursivamente el valor de nuestra solución óptima.
* Computar el valor de nuestra solución óptima, generalmente a partir de *bottom-up*.
* Construir *la solución óptima* para nuestro problema.

**Recordemos:** Para un problema $P$ existe un conjunto de soluciones optimas $O$ para nuestro problema, por ende, al encontrar una solución, decimos que tenemos *una solución óptima* en vez de *la solución óptima*.

**Problema de la vara metálica**
***
Una empresa productora de varas metálicas quiere resolver el problema del corte de una vara metálica para maximizar la ganancia que genera.

La empresa sabe que, dada una vara $r$ la misma puede ser cortada en $i = 1, 2, ...$ centimetros con costo $p_i$ para una vara de largo $i$ centímetros de largo. Veamos la siguiente tabla de costos:

![[Pasted image 20240704115936.png|500]]

Supongamos que tenemos una vara $r$ de 4 centimetros. Definimos que el costo de corte total sea $n = i_1 + i_2 + ... + i_k$ con $1 \leq k \leq n$.
Por ejemplo:
* $p_2 + p_2 = 5 + 5 = 10 \ \text{(solución optima)}$
* $p_1 + p_3 = 8 + 1 = 9$
* $p_4 = 9$

En este caso, observamos que la forma de maximizar la ganancia para la empresa consiste en cortar la vara $r$ en dos varas de 2 centimetros cada una. Por ende, decimos que $r_4 = p_2 + p_2$ es una solución óptima. En particular, se presenta la solución óptima de la forma:
$$r_n = p_{i_1} + p_{i_2} + ... + p_{i_k} \quad \forall i \in \text{length(i)}$$

Si queremos buscar alguna solución más naive al problema, podemos pensar una suerte de *algoritmo* para hallar el óptimo. Si tenemos una vara de largo $n$ y empezamos a ver todos los cortes posibles, de todos ellos tomamos el máximo, entonces encontramos una solución óptima

$$r_n = \max\{p_n, r_1 + r_{n-1}, r_2 + r_{n - 2} + ... + r_{n-1} + r_1\}$$

* $p_n$: es el costo de la barra sin cortas.
* $r_1 + r_{n-1}$: agarro la barra y la corto en la primera posición. Tengo que sumar el costo de cortar en 1 + el costo de cortar el largo de la barra $n$ menos 1.

En general:

$$r_n = \max\{p_i, r_{n-i} \ : \ 1 \leq i \leq n\}$$

Si quisieramos implementar esta función, seguiríamos el siguiente esquema:

```
cortarVara(precios, largo):
si largo == 0:
	devuelve 0:
sino
	q = -inf
	for i = 1 hasta n:
		q = max{q, p[i] - cortarVara(precios, largo - i)}
devuelve q
```

Este approach es sencillo de implementar pero computacionalmente ineficiente, ya que si observamos en detalle el árbol de llamadas recursivas, notemos que cada vez que nos paramos en $i$, estamos haciendo $j = 0, 1, ..., n - 1$ en cada paso recursivo.

**Ej:** cortarVara(precios, 4) -> cortarVara(precios, 3), cortarVara(precios, 2), cortarVara(precios, 1), cortarVara(precios, 0).

cortarVara(precios, 3) -> cortarVara(precios, 2) ... cortarVara(precios, 0)

*y sigue...*

El siguiente *arbol de llamada recursivas ejemplifica* lo mencionado arriba

![[Pasted image 20240704123259.png|500]]

=> *Complejidad de nuestro algoritmo* 
$$T(n)=
\   \left\{
\begin{array}{ll}
     T(0) = 1\\
     \sum_{j =0}^{n-1} T(j)
     
\end{array} 
\right. \implies T(n) \in O(2^n)$$

**Observación:** Si bien para valores $n$ pequeños este approach es bueno, nosotros trabajamos con valores de $n$ gigantes y es cómputo excesivo, ya que hay valores que precalculamos y los estaríamos volviendo a calcular.


**Estructura de memoización para optimizar algoritmo**
***
Una estructura de memoización nos permite "guardar" o "recordar" los resultados que nosotros ya calculamos para evitar el problema de recalcular valores de manera innecesaria.

El beneficio para muchos problemas es un *trade-off* entre memoria por tiempo, la cual en la mayoría de los casos conviene. Esta herramienta nos permite reducir la complejidad de un algoritmo exponencial en polinomial, por ejemplo, *rod-cutting* lo lleva de $O(2^n)$ a $\Theta(n^{2})$ memoizando.

Tenemos dos approaches diferentes para estos problemas:
* Top-Down
* Bottom-Up

**Top-Down**: Esta filosofía consiste en realizar los llamados recursivos como inicialmente habíamos planteado, con la excepción de que los valores sean guardados en una estructura en particular. Como la información la tenemos precomputada, entonces acceder nos cuesta $O(1)$. 

```
Top-Down
-------

cortarVara(p, n):
	r <- arreglo tamaño n
	
	desde i = 0 hasta n-1
	
		r[i] <- -inf
		
	devolver cortarVaraAux(p, n, r)

// r = [-∞, -∞, ..., -∞]

cortarVaraAux(p, n, r):
	si r[n] ≥ 0       // ya tiene un valor guardado
	
		devolver r[n]
	
	si r[n] == 0
	
		q = 0
	
	sino:
	
		q = -∞
		desde i = 0 hasta n - 1   // recuerdo 
		q = max{q, p[i] + cortarVaraAux(p, n - 1, r)}
		
	r[n] = q
	
	devolver q	
```

**Bottom-up:** Cuando tenemos una noción de tamaño para nuestro problema, generalmente se utiliza esta forma para resolver un ejercicio de programación dinámica. Esto se debe a que al construir una solución óptima, necesitamos saber "cuando parar". Consiste en resolver problemas más pequeños construyendo soluciones a los mismos de las cuales problemas más grandes dependerán.

```
cortarVara(p, n):
	r <- arreglo tamaño n
	
	r[0] = 0   // cortar una vara de tamaño 0 cuesta 0.
	
	desde j = 0 hasta n - 1   // j es la vara r_j de tamaño creciente

		q = -∞
		desde i = 0 hasta j   // i es la primera posición de corte
		
			q = max{q, p[i] + cortarVara(p, r[j - i])}
			
		r[j] = q   // guardamos la solucion para una vara de tamaño j.
		
	devolver r[n]
```



