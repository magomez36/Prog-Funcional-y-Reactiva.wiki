---

### ¿Qué son las funciones anónimas? ###

Las funciones anónimas, también llamadas funciones sin nombre o funciones lambda, se suele definir en el lugar donde se necesita, son funciones que no tienen un identificador asociado, se utilizan a menudo para simplificar el código y hacer que sea más legible. Estas funciones son útiles en situaciones donde se requiere una función de manera temporal. Tienen una sintaxis más corta que las funciones normales, esto las hace ideales para tareas sencillas. No es necesario asignar una función anónima a una variable; se puede usar directamente en el lugar donde se necesita.

---

### ¿Cómo se debe implementar en Scala? ###

Al implementar funciones anónimas en Scala, a tiende depender de varios contextos.

#### Definición Básica ####

```scala

val suma = (a: Int, b: Int) => a + b
println(suma(3, 4)) // Imprime 7

```

#### Usar en Colecciones ####

```scala

val numeros = List(1, 2, 3, 4)
val dobles = numeros.map(num => num * 2)
println(dobles) // Imprime List(2, 4, 6, 8)

```

#### Funciones como Parámetros ####

```scala

def aplicarOperacion(f: (Int, Int) => Int, x: Int, y: Int): Int = f(x, y)

val resultado = aplicarOperacion(suma, 5, 10)
println(resultado) // Imprime 15

```

#### Funciones que Retornan Otras Funciones ####

```scala

val multiplicador = (factor: Int) => (x: Int) => x * factor
val porTres = multiplicador(3)
println(porTres(4)) // Imprime 12

```

#### Uso en Clases y Objetos #### 

```scala

class Calculadora {
  def operar(f: (Int, Int) => Int, a: Int, b: Int): Int = f(a, b)
}

val calc = new Calculadora
println(calc.operar((x, y) => x - y, 10, 5)) // Imprime 5


```

---

### Comparación ###

**Función con nombre**

```scala

def sumOfSquares(X: Int, y: Int): Int = x*x + y*y
val sos: (Int, Int) => Int = sumOfSquares
sos(1, 2)

```

**Función sin nombre**

```scala

val sumOfSquares: (Int, Int) => Int = (x: Int, y: Int) => x * x + y * y

val resultado = sumOfSquares(1, 2)
println(resultado) // Imprime 5

```

---

### Resumen ###

Las funciones anónimas son útiles para simplificar el código y hacer que sea más legible, especialmente en operaciones que requieren funciones como argumentos.

Las funciones anónimas en Scala permiten un enfoque funcional que mejora la legibilidad y la concisión del código. Es posible usarlas en colecciones, pasarlas como argumentos a otras funciones o incluso crear funciones que devuelven otras funciones. Esta flexibilidad es uno de los puntos fuertes de Scala y su modelo de programación funcional.

---

Programación Funcional y Reactiva - Manuel Gómez