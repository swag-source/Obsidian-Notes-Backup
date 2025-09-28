***
![[Pasted image 20240820131529.png]]

Sabemos que tenemos un CD que soporta P minutos de música, N canciones y sabemos el tiempo de cada canción $p_i$ (asumimos que es una variable global, no la pasamos como parámetro).
El ejercicio nos pide maximizar la cantidad de minutos de música que podemos escuchar en ese CD.

* ¿Podemos definir un espacio de búsqueda? ¿Qué queremos hacer con cada solución?

-> El espacio de búsqueda lo definimos en función del tiempo de cada canción y cuanto tenemos disponible para seguir escuchando. Por cada solución que generamos, verificamos si es una solución válida o parcial.

*  Podemos considerar todos los subconjuntos, y quedarnos con el que maximice la suma de minutos de música sin exceder P ¿Cuántos hay?

 -> Hay que considerar $2^{n}$ subconjuntos, y para cada uno calcular la suma. Consideramos $2^{n}$ subconjuntos ya que en cada paso consideramos:
 * Meto el $i$-esimo tema de tiempo $p_i$ y le resto a una variable $K - p_i$ (tiempo que puedo escuchar) o no considero el $i$-esimo tema y sigo con $i+1$.

**Planteo mi siguiente función recursiva**
$$CD(i,k)=
\   \left\{
\begin{array}{ll}
      -\infty & i = n - 1 \land k < 0\\
     0 & i = n - 1 \land k \geq 0\\
     \text{max}(p_i + CD(i+1, k - p_i), CD(i+1, k)) & c.c. \\
\end{array} 
\right.$$
*Caso 1*: Si recorrimos todas nuestras canciones y acumulamos valores negativos de tiempo para escuchar, mi función debe indefinirse.

*Caso 2:* Si recorrimos todas nuestras canciones y el tiempo es positivo, entonces no sumamos nada y frenamos la recursión.

*Caso 3:* Paso recursivo donde maximizamos el tiempo entre agregar una canción al CD y no agregarla pasando al siguiente tema.

**Resolución**
* $CD$ resuelve el problema si se la llama con los siguientes parámetros $CD(0, P)$.

El tema es que, no necesariamente quiero llegar a recorrer todos mis elementos para verificar si son soluciones factibles o no, puedo aplicar **podas de optimalidad**. 

$$CD(i,k)=
\   \left\{
\begin{array}{ll}
      -\infty & k < 0\\
     sumaRestante(i) & sumaRestante(i) \leq k\\
     \text{max}(p_i + CD(i+1, k - p_i), CD(i+1, k)) & c.c. \\
\end{array} 
\right.$$

