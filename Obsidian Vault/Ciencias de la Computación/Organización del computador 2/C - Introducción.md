
**Características de C**
***
* C es de bajo nivel, ideal para *system programming*.
* Importante para trabajar directamente con memoria. (Es **pequeño** en comparación a otros lenguajes de programación).
* C asume que el programador sabe lo que está haciendo (Ej. manejo de memoria y acceso a direcciones de memoria erroneas).

**Puntos fuertes**
***
* **Eficiente**. C fue pensado para reemplazar assembly.
* Utilizado en sistemas operativos, compiladores, intérpretes, etc.
* Utilizado para sistemas embebidos o de bajos recursos.
* Manipulación directa de memoria.

**Puntos débiles**
***
* Los programas en C son más **propensos a errores**
* Dificiles de mantener.
* Dificiles de entender.

```
Compilar
$ gcc -c hola.c -o hola (creamos el archivo objeto y gcc se da cuenta que queremos un binario, entonces devuelve un binario "hola.bin")

Ejecutar
$ ./hola
Hello, World!
```

