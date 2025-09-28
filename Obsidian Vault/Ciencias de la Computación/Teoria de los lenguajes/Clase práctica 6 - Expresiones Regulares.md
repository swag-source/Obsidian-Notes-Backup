***
1. Sea $\Sigma = \{0,1\}$ dar una expresión regular que defina
	1. Cadenas terminadas en $01$.
	2. Cadenas que tienen como subcadena $000$.
	3. Cadenas con $0$'s y $1$'s alternados.
	4. Cadenas complemento $1$ (no terminan en 01).
	5. Cadenas cantidad par de $0$'s.

**Solución**
1. $R_{1} = (0|1)^{*} 01$
2. $R_{2} = (0|1)^{*} \ 000 \ (0|1)^{*}$
3. $R_3 = (0|\lambda)^{*}(10)(1|\lambda)^{*}$
4. $R_4 = (0|1)^{*}(00|10|11)$ 
5. $R_{5} =$ $(1 | 01^{*}0)^{*}01^{*}$ (checkear).


**Ejercicio 2**

2. Convertir el siguiente autómata a expresión regular.
![[Pasted image 20250701121042.png|500]]
Agrego los vértices $\{S,F\}$ y las aristas $(S \rightarrow q_0, \lambda),(q_1 \rightarrow F, \lambda)$. 
Elimino $q_1$
$P : \{q_0\}, S : \{F\}$
$q0 \rightarrow F = (q_0 \rightarrow q_1) \cdot loop(q_1)^{*} \cdot (q_1 \rightarrow F) = b * b^{*} = b^{+}$

Elimino $q_0$
$P: \{S\}, S : \{F\}$
$S \rightarrow F = (S \rightarrow q_0) \cdot loop(q_0)^{*} \cdot (q_0 \rightarrow F) = \lambda * a^{*} * b^{+}$

Mi autómata termina con dos estados $S$ y $F$ y la Regex que describe al autómata es $a^{*}b^{+}$.

