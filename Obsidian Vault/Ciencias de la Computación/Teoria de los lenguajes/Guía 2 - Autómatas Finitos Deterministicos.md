***

**Ejercicio 7.**
Queremos proponer un aútomata finito deterministico que acepte todas las cadenas sobre el conjunto de caracteres $\{a,b,c\}$ que cumplan simultaneamente:
* Cada $a$ debe estar seguida inmediatamente de una $b$.
* La cantidad de $b$'s debe ser par.
* La cadena no debe terminar en $c$.
Propongo el siguiente conjunto de estados:
* $q_0:$ No leí ningún caracter $\{a,b,c\}$
* $q_1:$ Leí una $a$ y la cantidad de $b$'s es par
* $q_2:$ Leí una $a$ y la cantidad de $b$'s es impar
* $q_3:$ Leí una $b$ y la cantidad de $b$'s es par
* $q_4:$ Leí una $b$ y la cantidad de $b$'s es impar
* $q_5:$ Leí una $c$ y la cantidad de $b$'s es par
* $q_6$ Leí una $c$ y la cantidad de $b$'s es impar
* $q_t:$ Estado trampa

|         | $a$   | $b$   | $c$   |
| ------- | ----- | ----- | ----- |
| $q_0$   | $q_1$ | $q_4$ | $q_5$ |
| $q_1$   | $q_t$ | $q_4$ | $q_5$ |
| $q_2$   | $q_t$ | $q_3$ | $q_t$ |
| * $q_3$ | $q_1$ | $q_4$ | $q_5$ |
| $q_4$   | $q_2$ | $q_3$ | $q_6$ |
| $q_5$   | $q_1$ | $q_4$ | $q_5$ |
| $q_6$   | $q_2$ | $q_3$ | $q_6$ |
| $q_t$   | $q_t$ | $q_t$ | $q_t$ |

