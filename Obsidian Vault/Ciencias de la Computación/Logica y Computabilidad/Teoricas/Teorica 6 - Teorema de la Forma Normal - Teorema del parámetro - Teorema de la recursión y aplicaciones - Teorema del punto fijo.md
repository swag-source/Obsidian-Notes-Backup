***
**Teorema de la Forma Normal**
***
**Teorema**
Sea $f : \mathbb{N}^{n} \rightarrow \mathbb{N}$ una *función parcial computable*. Entonces *existe un predicado p.r.* $R : \mathbb{N}^{n+1} \rightarrow \mathbb{N}$ tal que
$$f(x_1,...,x_n) = l(\text{min}_{z} \ R(x_1,...,x_n, z))$$

*Demostración*
Sea *e* el número de algún programa para $f(x_1,...,x_n)$. Recordar que la configuración instantánea se representa como
$$\langle \text{número de instrucción, lista representando el estado} \rangle$$
El siguiente predicado $R(x_1,...,x_n, z)$ es el buscado:

$$\text{STP}^{(n)}(x_1,..,x_n, e, r(z)) \ \land \ r(\text{SNAP}^{(n)}(x_1,...,x_n, e, r(z)))[1] = l(z) $$
* El predicado del snap se lee: *"estado final de $e$ con entrada $x_1,...,x_n$. De ese estado final, tomo el valor de la variable $Y$ en ese estado final"*.

$\square$

**Otra caracterización de funciones computables**
***
**Teorema**
Una función es **parcial computable** si se puede obtener a partir de las funciones iniciales por un número finito de aplicaciones de:
* Composición
* Recursión primitiva
* Minimización

**Teorema**
Una función es **computable** si se puede obtener a partir de las funciones iniciales por un número finito de aplicaciones de:
* Composición
* Recursión primitiva
* Minimización propia (no se indefine nunca, es una función total)

**Eliminando variables de entrada**
***
Cuando tenemos un programa de $X_1,...,X_n$ variables distintas, existe una forma de reducir la cantidad de variables que tomamos del programa aplicandole una suerte de **transformación de programa**.

Ejemplo: Reducir una función $f(X_1, X_2) \rightarrow f(X_1)$

![[Pasted image 20240904173517.png]]

![[Pasted image 20240904173544.png]]

**Teorema del Parámetro**
***
Hay un programa $P_{x_2}$ para la función $f_{x_2}(x_1) = f(x_1, x_2)$ 

La transformación $(x_2, \#(P)) \rightarrow \#(P_{x_2})$ es p.r., es decir, existe una función $S : \mathbb{N}^{2} \rightarrow \mathbb{N}$ p.r. tal que, dado $x_2$ e $y = \#(P)$ calcula $\#(P_{x_2})$.

Basicamente la función $S(x_2,y)$ se encarga de calcular el número de programa que tiene *hardcodeada* la variable $x_2$ dentro del programa.

![[Pasted image 20240904174017.png]]
**Teorema**
Hay una función *p.r.* $S: \mathbb{N}^{2} \rightarrow \mathbb{N}$ tal que:
$$\phi_y^{(2)}(x_1,x_2) = \phi_{S(x_2,y)}^{(2)}(x_1,x_2)$$

* A nosotros únicamente nos interesa saber que existe una función *p.r* que se encarga de llevar una función de dos variables en una.
* No nos interesa pensarlo en lo implementativo o lo eficiente, simplemente como herramienta matemática para demostrar cosas.


**Programas autoreferentes**
* Cuando demostramos el Halting Problem, construimos un programa $P$ que recibe como entrada al número del mismo programa (se llama como parametro a sí mismo). 
* Podemos dar por supuesto que un programa conoce su número de programa.


**Teorema de la recursión**
***
**Teorema**
Si $g: \mathbb{N}^{n+1} \rightarrow \mathbb{N}$ es *parcial computable*, existe un $e$ tal que
$$\phi_{e}^{n}(x_1,...,x_n) = g(e, x_1,...,x_n)$$
*Demostración:*
Sea $S_{n}^{1}$ la función del Teorema del Parámetro:
$$\phi_y^{(n+1)}(x_1,...,x_n, u) = \phi_{S_n^{(1)}}^{n}(x_1,...,x_n)$$
La función $D \equiv$ $(x_1,...,x_n,v) \rightarrow g($ 

**Teorema del Punto Fijo**
***
Sea $f: \mathbb{N} \rightarrow \mathbb{N}$ es *computable*, existe un $e$ tal que $\phi_{f(e)} = \phi_e$.

*Demostración*
Consideremos la función $g : \mathbb{N}^{n+1} \rightarrow \mathbb{N}$$$g(z,x) = \phi_{f(z)}(x)$$ Aplicando el Teorema de la Recursión, existe un $e$ tal que para todo $x$. $$\phi_e(x)=g(e,x) = \phi_{f(e)}(x)$$

