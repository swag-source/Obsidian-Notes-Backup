**Propiedades derivadas**
* $\partial_{a}(\emptyset) = \emptyset$
* $\partial_{a}(\lambda) = \emptyset$
* $\partial_{a}(R|S) = \partial_{a}(R) | \partial_{a}(S)$
* $\partial_{a}(R^{*}) = \partial_{a}(R^{+}) = \partial_{a}(R) \cdot R^{*}$ 
* Caracter
$$\begin{equation}
\partial_{a}(b) =
\left\{
\begin{array}{lr}
	\lambda, & \text{if } a = b\\
	\emptyset, & \text{if } a \neq b
\end{array}
\right\}
\end{equation}$$
* Concatenación
$$\begin{equation}
\partial_{a}(R.S) =
\left\{
\begin{array}{lr}
	\partial_{a}(R).S & \text{if }  \lambda \notin R\\
	\partial_{a}(R).S | \partial_{a}(S) & \text{if } \lambda \in R
\end{array}
\right\}
\end{equation}$$
**Propiedades algebráicas**
* **asociatividad:** $(r*s)*t = r * (s*t) = (r*s*t)$
* **conmutatividad:** $r|s = s|r$
* **distributividad:** $r(s|t) = (rs|rt)$
* **null-potencia:** $r|\emptyset = r \lambda = r$
* **idempotencia:** $r|r = r$

Pumping
---
**Lenguajes regulares**
Planteo una $w$ que cumpla las condiciones del lenguaje y, asumiendo:
* $p > 0$ constante de pumping.
* $|xy| \leq p$
* $|y| \geq 1 \iff \beta \geq 1$
* $\forall i, xy^{i}z \in L$ (probar con $i = 0$ o $i = 2$) suele romper
Entonces rompemos el lenguaje mediante $w = xy^{i}z$. **Aclaración:** NO demos un caso particular para $\beta$, intentamos no asumir nada sobre eso. Podemos caer en el error de dar un caso especifico que rompa el lenguaje pero no es suficiente esto.

**Lenguajes no regulares**
Seleccionamos una cadena que w que cumpla las condiciones del lenguaje $L$ que es de libre contexto asumiendo:
* $p > 0$ constante de pumping
* $|xyz| \leq p$ (parte media tiene longitud limitada)
* $|xz| \geq 1$ 
* $\forall i, w = rx^{i}yz^{i}s \in L$

Analizamos las restricciones sobre la posición de $v$ y $y$:
- Debido a que $∣xyz∣\leq p$, sabemos que estas subcadenas deben estar dentro de una sección limitada de ww w.
- Como $∣xz∣\geq 1$ al menos una de estas subcadenas no es vacía.

Consideramos todas las posibles descomposiciones de $w \in rxyzs$ que cumplan las restricciones del lema de bombeo.

Elegimos un valor adecuado de $i$ (típicamente $i=0, i=2$):

Probamos que esa cadena rompe $w \notin L$. 
Conversiones
--
**Algoritmo AFND a AFD**
1. Partimos de un estado inicial $q_0$
2. Ceamos un nuevo AFD donde el estado inicial será {q0} (mis estados ahora son conjuntos)
3. Para cada estado $S$ en el autómata
	1. Para cada $a \in \Sigma$:
		1. $(S,a) = \bigcup_{q \in S} = (\delta(q, a))$
4. Los estados finales del AFD serán aquellos conjuntos que contengan al menos un estado final del AFND original (en $S$).

**Algoritmo para determinizar AFND-$\lambda$ a AFD**
5. Partimos de calcular la $CL_{\lambda}(i) \forall i \in Q$.
6. Una vez que tenemos la $CL_{\lambda}$ para todo estado, busco el estado inicial $q_0$.
	1. Calculo las transiciones para cada caracter del alfabeto sobre la $CL_{\lambda}(q_0)$. Ej: $CL_{\lambda}(q_0) = \{1,2,3\} = \delta(1,a) \cup \delta(2,a) \cup \delta(3,a) = S$
	2. Teniendo el conjunto, tomo la $CL_{\lambda}(S) = \bigcup CL_{\lambda}(s) = CL_{\lambda}(s_1) \cup CL_{\lambda}(s_2), ... , CL_{\lambda}(s_{|s|})$
	3. $(\{1,2,3\}, a) = CL_{\lambda}(s_1) \cup CL_{\lambda}(s_2), ... , CL_{\lambda}(s_{|s|})$
	4. Repito lo mismo para cada $a \in \Sigma$.
7. Tenemos un conjunto de transiciones deterministicas partiendo de un autómata finito no deterministico con transiciones lambda.

