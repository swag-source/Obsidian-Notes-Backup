***

![[Pasted image 20250623114705.png]]

**Instrucciones básicas:**
* $V++$
* $V--$
* $\text{While } V \neq 0 \text{ do}$
* $\text{Pass}$
```Macros
V = 0
	While V != 0 do:
		V--

V = V + k
	While k != 0 do:
		V++
		k--

V = k
	V = 0
	While k != 0 do:
		V++
		k--

V1 = V2
	V1 = 0
	While V2 != 0 do:
		V1++
		V2--

V1 = V1 + V2
	Z1 = V2
	While V1 != 0 do:
		Z1++
		V1--
	V1 = Z1

IF 

LOOP
	Z1 = 1
	While Z1 != 0 do:
		Pass

V = ψ(x1,...,xn)
	Z2 = 1
	While Z2 != 0 do:
		Z2 = NOT(STP(x1,z1,x2,...,xn+1))
		Z2++
	Y = r(SNAP(x1,z1,...))[0]
```

**Ejercicio 3:**
![[Pasted image 20250623120019.png]]

```
While p(x1,...,xn) do P
	
```