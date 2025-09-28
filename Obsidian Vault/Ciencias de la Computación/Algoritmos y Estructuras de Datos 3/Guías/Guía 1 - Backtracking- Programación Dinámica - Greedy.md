***
Backtracking
---

**Ejercicio 5 - Palabras en Cadena**
![[Pasted image 20250903191203.png]]
Sea $C$ una cadena de letras que queremos saber si se puede subdividir de forma que obtengamos palabras. Sabemos que $palabra: [a,z] \rightarrow \mathbb{B}$ nos devuelve en tiempo lineal si $C$ es una palabra.

Ej.
Sea $C = papiol$. Observar que $palabra(papiol) = F$ pues papiol no es una palabra válida. Dentro de $papiol$ podemos encontrar $apio$ que es una palabra válida dentro del lenguaje.

Propongo la función recursiva $f_C : \mathbb{N} \times \mathbb{N} \rightarrow \mathbb{B}$ tal que $f_C(i,j) :$ existe una subcadena de $C$ entre $i,j$ tal que $C_{ij}$ que es una palabra válida.

$a.$

$$
\begin{align*}  
separar(S) &= \begin{cases}  
T & \text{if } |S| = 0 \\
\bigvee_{i = 1}^{|S|} (palabra(S[:i] \land separar([i:]))) & c.c.  
\end{cases}  
\end{align*}
$$

$$
\begin{align*}  
f_C(i,j) &= \begin{cases}  
F & \text{if } i = j \\  
T & \text{if } palabra(C_{ij}) \\
f_C(i+1,j) \lor f_C(i,j-1) & c.c.  
\end{cases}  
\end{align*}
$$
$b.$
Primero. 
Notar que en cada paso recursivo, verificamos si $palabra(C_ij)$ y recordamos que $palabra \in O(n)$. Por ende, cada llamado recursivo tendrá un costo $k$ (aún desconocido) y $O(n)$.

Segundo.
En cada paso recursivo, considerando el peor caso tomamos la rama recursiva $f_{C}(i+1,j) \lor f_{C}(i,j-1)$. ¿Cuántas veces puedo tomar $f_{C}(i+1,j)$ y $f_{C}(i,j+1)$ en peor caso?
* Si $n$ es el tamaño de la cadena y $i = j \implies False$ las ramas donde más pasos recursivos se harán son $(i+1, j) \implies i \in \{1,...,n-1\}$ (por la rama izquierda), al igual $(i, j-1) \implies j \in \{1,...,n-1\}$  (por la rama derecha).

$\implies f_C(i+1,j) \lor f_C(i,j-1) \in O(2^{n})$ peor caso

Por ende.
$Complexity = \#\text{cantidad de llamados recursivos} \cdot \text{costo de cada llamado} = O(n) \cdot O(2^{n}) = O(n 2^{n})$    

Programación Dinámica
---
***Ejercicio 5.***
***
a) Recordemos la definición de SS recursiva del ejercicio 1.

$$SS(x) = \begin{cases}
k = 0 & \text{si } n =0,\\
SS(\{0,...,C_{n-1},k\}) \ \lor \ SS(\{0,...,C_{n-1},k - C_n\}) & \text{si } n >0.
\end{cases}$$
La función nos devuelve un 


***Ejercicio 6: OptiPago***
***
Queremos resolver el ejercicio de *OptiPago* quien nos pide proponer una función $CC : (\{\text{billetes}\}, \mathbb{Z}) \rightarrow (\mathbb{Z},\mathbb{Z})$ que devuelva una tupla $(c', q)$ que sea el mínimo costo mayor o igual a c que es posible pagar con los billetes de B $c'$ con una cantidad mínima de billetes $q$.

¿Qué consideraciones deberíamos tener a la hora de proponer una función recursiva?
* Casos bordes.
* Casos base.
* Pasos recursivos.

*Casos bordes*
* Sabemos que si tenemos una deuda $C$ para pagar y nos quedamos sin billetes, entonces no tenemos disponible ninguna forma de pago (queremos evitar este caso) $\rightarrow (\infty, \infty)$. Utilizamos $\infty$ y no otra cosa ya que queremos MINIMIZAR, por ende, al tomar $min(\cdot)$ nunca tomaremos el caso.

*Caso base*
* Una vez que logramos saldar la deuda, no queremos seguir haciendo recursión, queremos frenarnos (sino, seguiríamos sumando indefinidamente). ¿Cuándo ocurre esto? Cuando $c < 0$, sin importar que $B = \phi$ o $B \neq \phi$.

*Paso recursivo*
* En cada paso, tomamos la decisión de incluir el billete $b_i$ o descartarlo. En cada caso, debemos buscar, entre ambas opciones, la tupla que devuelva el mínimo de billetes y de excedente.

Propongo la siguiente función:


$$CC(B,c) = \begin{cases}
(\infty, \infty) & \text{si } (B = \phi \ \land \ c > 0) ,\\
(0,0) & \text{si } (c < 0)\\
min{\{(b_i + (c_1)_0,\ 1 + (c_1)_1),((c2)_{0}, (c2)_{1})\}} & c.c.
\end{cases}
$$
Donde:
$C_1 = CC(B - \{b_i\}, c - b_i)$ (opción de tomar el $i$-esimo billete), 
$C_2 = CC(B - \{b_i\}, c)$ (no utilizo el billete y paso al siguiente).


Habiendo propuesto mi función recursiva, propongamos una implementación por *backtracking* y las mejoras mediante la memoización de resultados.

```Backtracking
CC(B, i, j):
    if (B = empty & j > 0):
        return (inf, inf)
    if (j <= 0):
        return (0, 0)
    else:
	    bill = B[i]
        
		# Opción 1: Utilizo billete actual
        (c1_cost, c1_count) = CC(B-{bill}, i-1, j - bill)
        opcion1 = (bill + c1_cost, 1 + c1_count)
        
        # Opción 2: No utilizo billete
        (c2_cost, c2_count) = CC(B-{bill}, i-1, j)
        opcion2 = (c2_cost, c2_count)
        
        # Devuelvo el mínimo de ámbas opciones
        return min(option1, option2)
    
```
donde $CC(B, n, k)$ es el llamado que resuelve el ejercicio.

*Complejidad:* Dado que no memoizamos información, tenemos $O(n \cdot 2^{n})$, puesto que remover un billete cuesta $O(n)$ y tenemos un total de $O(2^{n})$ llamados recursivos.

Supongamos ahora que $B$ es una variable global fija; queremos implementar el mismo ejercicio pero $CC'_B(i,j)$.

```
# B variable global
CC(i,j):
	if (i < 1 & j > 0):
        return (inf, inf)
    if (j <= 0):
        return (0, 0)
    else:
		# Opción 1: Utilizo billete actual
        (c1_cost, c1_count) = CC(i-1, j - B[i])
        opcion1 = (B[i] + c1_cost, 1 + c1_count)
        
        # Opción 2: No utilizo billete
        (c2_cost, c2_count) = CC(i-1, j)
        opcion2 = (c2_cost, c2_count)
        
        # Devuelvo el mínimo de ámbas opciones
        return min(option1, option2)	
```

*Complejidad:* Observar que, dado que $B$ es una variable global, no consideramos el problema de remover un elemento de un conjunto (tipicamente $O(n)$ en promedio). Entonces $O(2^{n})$ sería nuestra complejidad temporal.

¿Cómo sabemos cuando hay superposición de problemas?
$\text{Q. Estados} <<< \text{Q. LlamadosRecursivos}$.

$\text{Q. Estados:}$ $O(nk)$ pues $i \in \{0,...,n-1\} \implies O(n)$ y $j \in \{k - \Sigma \text{ billetes },...,k\} \implies O(k)$.
$\text{Q. LlamadosRecursivos}: \sum_{i=0}^{n-1} 2^{i} \in O(2^{n})$.

$O(nk) <<< O(2^{n}) \implies$ superposición de estados por principio de paloma.

Dado que tenemos mayor cantidad de estados que de llamados recursivos, es buena opción optar por una implementación por memoización de manera tal que $CC(i,j) = dp(i,j) \rightarrow$ podemos buscar el resultado en $O(1)$.

```DP-Implementation

// Defino una matriz de tamaño (0 <= i <= n), (0 <= j <= k)

memo[i][j] = -1 para todo (0 <= i <= n), (0 <= j <= k)

CC(i,j):
	# Verifico casos base
	if (i < 1 & j > 0):
        return (inf, inf)
    if (j <= 0):
        return (0, 0)

	# Verifico si está definido mi caso
	if (memo[i][j] != -1):
		return memo[i][j]

	# Mi caso no fue computado, lo computo.
    else:
		# Opción 1: Utilizo billete actual
        (c1_cost, c1_count) = CC(i-1, j - B[i])
        opcion1 = (B[i] + c1_cost, 1 + c1_count)
        
        # Opción 2: No utilizo billete
        (c2_cost, c2_count) = CC(i-1, j)
        opcion2 = (c2_cost, c2_count)
        
        # Devuelvo el mínimo de ámbas opciones
        memo[i][j] = min(option1, option2)

	return memo[i][j]
```

Observar que con esta nueva implementación, $CC_B(n, k)$ resuelve nuestro problema.

*Complejidad:* Dado que $i \in \{0,...,n\} \implies O(n)$ y $j \in \{0,...,k\} \implies O(k)$ entonces $O(nk)$ la complejidad de peor caso. Observar que vale para $k \neq n$. Si $k = n \implies O(n^{2})$ mediante memoización.

Pensemos ahora una solución iterativa que resuelva nuestro problema (mediante la estrategia Bottom-Up).

Pasos:
* Defino la misma matriz de memoización.
* Defino los casos bases de la matriz.
* Completo iterativamente utilizando la fórmula recursiva.

```Bottom-Up-OptiPago

dp <- matriz de tamaño (n+1) x (k+1) tal que dp[i][j] = (-1, -1)
B <- variable global

bottomUpOptiPago(i,j):
	# Llenamos nuestros casos base cuando no tenemos billetes
	para todo j ∈ {0,...,k}:
		dp[0][j] = (inf,inf)

	# Llenamos nuestros casos base cuando no hay más que cubrir
	para todo i ∈ {0,...,n}
		dp[i][0] = (0,0)

	para todo i ∈ {1,...,n}
		para todo j ∈ {1,...,k}
			si (j - B[i] > 0):
				# No utilizo el billete
			    opcion1 = dp[i-1][j]  
			         
			    # Utilizo el billete.
		        opcion2 = dp[i][j + B[i]]
        
		        # Devuelvo el mínimo de ámbas opciones
		        dp[i][j] = min(option1, option2)
	
	devuelve dp[n][k]

```

Donde $\text{bottomUpOptiPago(0,k)}$ resuelve el problema mediante una implementación bottom-up.

***Ejercicio 7 - AstroTrade***
***
Tenemos el problema de maximizar la ganancia neta de un comerciante de asteroides. Queremos proponer una función recursiva $astroVoid$ que compute este resultado.

*Variables:*
* $P:$ Lista de precios de asteroides. $p_i \in P$ precio de un asteroide en el $i$-esimo día.
* $n = |P|:$ Cantidad de días para operar.
* $c:$ cantidad de asteroides en reserva.

*Restricciones*
* Se nos pide que en el último día, AstroVoid llegue sin asteroides en reserva. ($C > j$).
* Si tenemos más asteroides que la cantidad de día restantes, no podremos venderlos todos. $(C > \text{Q. Dias restantes})$.
* AstroVoid no puede vender asteroides cuando no tiene disponible. ($C < 0$).

Propongo la siguiente función recursiva:
$\text{astroVoid}: \mathbb{N}^{2} \rightarrow \mathbb{N}$ tal que $\text{astroVoid}:$ "la máxima ganancia neta desde el $i$-esimo día con $c$ asteroides al final del día."

$$
\text{astroVoid}(i,c) = \begin{cases}
-\infty & \text{si } (c < 0 \ \lor \ c > \text{Q. diasRestantes})\\
0 & \text{si} \ (i = n+1)\\
\text{max}\{p_i + \text{astroVoid}(i+1,c-1), -p_i + \text{astroVoid}(i+1,c+1), \text{astroVoid}(i+1,c)\}& c.c.
\end{cases}
$$

donde $\text{Q. Dias Restantes} = n - i$.

Para $\text{astroVoid}_{P}(1,0)$ nuestra función resuelve el problema de computar "la máxima ganancia neta desde el $i$-esimo día con $c$ asteroides al final del día."

Observemos la cantidad de estados y de llamados recursivos para el siguiente problema y veamos si es útil un approach mediante memoización.

$\text{Q. Estados} = O(n^{2})$ pues $i \in \{1,...,n\}$ y $c \in \{1,...,n\}$.
$\text{Q. Recursivos} = O(3^{n})$ pues  $\sum_{i = 1}^{n} 3^{i} \in O(n^{3})$ 

$\text{Q. Estados} = O(n^{2}) <<< \text{Q. Recursivos} = O(3^{n})$ y por ende, se cumple la *superposición de estados*

```Astro-Void-Top-Down

dp[n+1][n+1] <- -1
P <- arreglo precios.
n <- |P|

astroVoidTopDown(i,c):
	diasRestantes = n - i
	si (c < 0 || c > diasRestantes):
		devuelve -∞
		
	# Casos base
	si (i = n+1):
		dp[i][c] = 0

	si (dp[i][c] = -1):
		# Vendo
		vendo = P[i] + astroVoidTopDown(i+1, c-1)
		# Compro
		compro = -P[i] + astroVoidTopDown(i+1, c+1)
		# No opero
		noOpero = astroVoidTopDown(i+1,c)

		dp[i][c] = max{vendo, compro, noOpero}

	devuelve dp[i][c]
```

*Complejidad temporal y espacial:* Nuevamente, dado que estamos memoizando todos los estados posibles de nuestro problema, y tenemos $O(n^{2})$ estados $\implies$ $T(n) \in O(n^{2})$. Espacialmente, dado que almacenamos una martiz de tamaño $(n \times 1)^{2} \implies O(n^{2})$ espacial.

***Ejercicio 8 - Cortes Económicos***
***
Nos piden proponer una función recursiva que resuelva el problema de calcular el *córte de costo mínimo* de una vara de longitud $\ell$ tal que $Costo(\ell) = \ell$.

A su vez, se nos da un conjunto de cortes posibles $C$ donde podemos realizar con nuestra varilla $\ell$.

*Ejemplo:* $C = \{2,4,7\}, \ell = 10$
Tenemos dos posibilidades:
* $10 \rightarrow 8 \rightarrow 6 \implies \Sigma = \ 24$.
* $10 \rightarrow 4 \rightarrow 6 \implies \Sigma = 20$
	* $min\{24,20\} = 20$

Entonces, observar que:
* En cada paso, teniendo mis cortes $c_i \in C$ mi barra de longitud $\ell$ (podemos pensarla como que $\ell = |j - i|$) la podemos dividir en dos segmentos tales que:
	* $\ell = \{0 : c_i\} \cup \{c_i : j\}$.
* Dado que queremos minimizar el costo de corte, nosotros decidimos agregar a la cuenta, únicamente aquella "rama" (o trozo de la vara) que nos asegure minimizar el costo.

Propongo la siguiente expresión recursiva:

$$
\text{Corte}_C(i,j) = \begin{cases}

0 & \text{si }  (j-i) = 0\\
(j - i) + \text{min}_{c_k \in C, i < c_k < j}\{\text{Corte}_C(i, c_k) + \text{Corte}_C(c_k,j)\}& c.c.
\end{cases}
$$
**Observar:** $\text{min}_{c_k \in C}$ nos permite "recorrer" los elementos de $C$, $i < c_k < j$  nos verifica que, el corte que utilicemos, esté contenido en el intervalo de la barra actual pero no sea ninguno de los extremos (si corto en otro caso, entonces no tendría sentido este caso).

Entonces $Corte(i,j)$ :  "costo mínimo de cortar una barra de longitud $j - i$ con el conjunto de cortes $C$".

***Complejidad**:* Observar que, por cada punto de corte $c_k \in C$, nuestra barra se divide en dos intervalos tales que $\ell = (i : c_k) \cup (c_k, j)$; a su vez, llamamos recursivamente a nuestra función en cada uno de estos sub-intervalos.
En peor caso, cuando $C = \{1, 2, ..., 9, 10\}, |C| = n \implies O(n)$ cortes posibles en total por cada llamado recursivo. Dado que se forma un árbol binario de llamados recursivos, sabemos que la **cantidad de nodos totales = cantidad de llamados recursivos** $\implies O(2^{n})$

*Algoritmo Top Down*
```Top-Down-Rod-Cut
dp[n+1][n+1] : dp[i][j] = corte(i,j) <- ∞
C <- conj. cortes

rodCutTopDown(i,j):
	# Caso base
	si (j - i <= 1)
	dp[0][0] = 0
	return dp[0][0]

	# Verifico si fue computado
	si (dp[i][j] != ∞):
		devuelvo dp[i][j]

	# No fue computado, lo computo.
	para todo k ∈ {1, ..., n}
		si(i < C[k] < j):
			corte1 = rodCutTopDown(i, c_k)
			corte2 = rodCutTopDown(c_k, j)
			dp[i][j] = (j - i) + min{corte1 + corte2}

	devuelvo dp[i][j]
```
*Complejidad:*
$\text{Rango}(i) = \{0, 1, ..., n\}$
$\text{Rango(j)} = \{0,1,...,n\}$
$\implies O(ij) \text{ estados}\in O(n^{2})$ 

Luego, en cada estado, debemos verificar si podemos utilizar efectivamente el corte $c_k \in C$ o no. $\implies O(n)$

Entonces: $O(n^{2}) \times O(n) \in O(n^{3})$.


***Ejercicio 9 - Travesía Vial***
***
