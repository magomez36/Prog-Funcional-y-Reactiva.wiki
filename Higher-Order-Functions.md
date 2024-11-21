By: Manuel Gómez

***

### Aplicando Funciones de Orden Superior con el método de Integración númerica de Simpson 1/3

El método de integración numérica de Simpson 1/3 es una técnica utilizada para aproximar el valor de una integral definida, especialmente cuando no es posible encontrar una solución analítica directa. Es uno de los métodos más comunes en el cálculo numérico debido a su precisión, especialmente cuando se utiliza con intervalos pequeños.

#### Representacion Matemática del método de Integración númerica de Simpson 1/3 ####
Dada una función 
𝑓(𝑥) que se desea integrar en un intervalo [𝑎,𝑏], el método de Simpson 1/3 requiere que el intervalo se divida en un número par de subintervalos. La fórmula es:

$$\large \int_a^b f(x)dx \approx \frac{(b - a)}{6} \left[ f(a) + 4f\left(\bar{x}\right) + f(b) \right] $$

#### Cálculo del Error ####

Cuando se habla del calculo de error nos referimos al concepto de valor esperado - valor aproximado se refiere a la diferencia entre el valor verdadero (esperado o exacto) de una cantidad y el valor que se obtiene al aproximarlo mediante un método numérico, como el método de Simpson 1/3.

$$\large \lvert \text{valorExacto} - \text{valorAproximado} \rvert $$

#### Representación del método de Integración númerica de Simpson 1/3 en scala mediante una función: ####

```scala
def integracion(f: (Double) => Double, a: Double, b: Double): Double =
  (b - a) * (f(a) + 4 * f((a + b) / 2) + f(b)) / 6
```
1. El tipo de dato que devolvera esta función sera un **Double** o un valor real por la razón de que estamos resolviendo una integral definida para encontrar el area entre dos puntos.

1. Los parámetros que recibe esta función, es una función y dos valores reales (el límite superior y el límite inferior)

#### Representación del cálculo del Error en scala mediante una función: ####

```scala
def calcError(vExacto: Double, vAproximado: Double): Double = vExacto - vAproximado
```

Esta función permite evaluar la precisión de métodos numéricos y ajustar parámetros como el tamaño del intervalo o el número de subintervalos para minimizar el error. La función unicamente recibira dos parámetros los cuales seran:

* El valor Exacto, nos referimos al resultado exacto o verdadero de una integral definida.
* El valor Aproximado, nos referimos al resultado obtenido utilizando un método numérico (en este caso, el método de Simpson 1/3).

#### Su Interpretación ####

* Si el valor aproximado es cercano al valor esperado, el error absoluto será pequeño.
* Un error absoluto o relativo significativo puede indicar que el método de aproximación no fue adecuado, tal vez debido a un intervalo grande, una función compleja, o un número insuficiente de subintervalos.

***

#### Ejemplo 1
$$\large I = \int_{3}^{5} (-x^2 + 8x - 12) \ dx \approx 7.33 $$

```scala
import scala.math._

def f1(x: Double): Double = -math.pow(x, 2) + 8 * x - 12

println(integracion(f1, 3, 5))                         // Imprime 7.333333333333333
println(calcError(7.33, integracion(f1, 3, 5)))        // Imprime -0.0033333333333329662
```

***

#### Ejemplo 2
$$\large I = \int_{0}^{2} 3x^2 \ dx \approx 8 $$

```scala
import scala.math._

def f2(x: Double): Double = 3*math.pow(x,2)

println(integracion(f2, 0, 2))                         // Imprime 8.0
println(calcError(8.0, integracion(f2, 0, 2)))         // Imprime 0.0
```

***

#### Ejemplo 3
$$\large I = \int_{-1}^{1} (x + 2x^2 - x^3 + 5x^4) \ dx \approx 3.333 $$

```scala
import scala.math._

def f3(x: Double): Double = x + 2*(math.pow(x,2)) - math.pow(x,3) + 5*math.pow(x,4)

println(integracion(f3, -1, 1))                               // Imprime 4.666666666666667
println(calcError(3.333, integracion(f3, -1, 1)))             // Imprime -1.3336666666666668
```

***

#### Ejemplo 4
$$\large I = \int_{1}^{2} \frac{2x + 1}{x^2 + x} \ dx \approx 1.09861 $$

```scala
import scala.math._

def f4(x: Double): Double = (2*x + 1 )/ (math.pow(x,2) + x)

println(integracion(f4, 1, 2))                              // Imprime 1.0999999999999999
println(calcError(1.9861, integracion(f4, 1, 2)))           // Imprime 0.8861000000000001
```

***

#### Ejemplo 5
$$\large I = \int_{0}^{1} e^x \ dx \approx 1.71828 $$

```scala
import scala.math._

def f5(x: Double): Double = exp(x)

println(integracion(f5, 0, 1))                              // Imprime 1.7188611518765928
println(calcError(1.71828, integracion(f5, 0, 1)))          // Imprime -5.811518765928003E-4
```

***

#### Ejemplo 6
$$\large I = \int_{2}^{3} \frac{1}{\sqrt{x - 1}} \ dx \approx 0.828427 $$

```scala
import scala.math._

def f6(x: Double): Double = 1 / sqrt(x - 1)

println(integracion(f6, 2, 3))                              // Imprime 0.8288488508162422
println(calcError(0.828427, integracion(f6, 2, 3)))         // Imprime -4.2185081624213083E-4
```

***

#### Ejemplo 7
$$\large I = \int_{0}^{1} \frac{1}{1 + x^2} \ dx \approx 0.785398 $$

```scala
import scala.math._

def f7(x: Double): Double = 1 / (1 + math.pow(x,2))

println(integracion(f7, 0, 1))                              // Imprime 0.7833333333333333
println(calcError(0.785398, integracion(f7, 0, 1)))         // Imprime 0.0020646666666667146
```

***