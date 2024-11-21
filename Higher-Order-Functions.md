By: Manuel Gómez

***

### Aplicando Funciones de Orden Superior con el método de Integración númerica de Simpson 1/3

El método de integración numérica de Simpson 1/3 es una técnica utilizada para aproximar el valor de una integral definida, especialmente cuando no es posible encontrar una solución analítica directa. Es uno de los métodos más comunes en el cálculo numérico debido a su precisión, especialmente cuando se utiliza con intervalos pequeños.

Representacion Matemática del método de Integración númerica de Simpson 1/3





```scala
def integracion(f: (Double) => Double, a: Double, b: Double): Double =
  (b - a) * (f(a) + 4 * f((a + b) / 2) + f(b)) / 6
```

***

#### Ejemplo 1
$$\large I = \int_{3}^{5} (-x^2 + 8x - 12) \ dx \approx 7.33 $$

```scala
def f1(x: Double): Double = (x * -1) * x + 8 * x - 12
```

***

#### Ejemplo 2
$$\large I = \int_{0}^{2} 3x^2 \ dx \approx 8 $$

```scala
import scala.math._

def f2(x: Double): Double = 3*math.pow(x,2)
```

***

#### Ejemplo 3
$$\large I = \int_{-1}^{1} (x + 2x^2 - x^3 + 5x^4) \ dx \approx 3.333 $$

```scala
import scala.math._


def f3(x: Double): Double = x + 2*(math.pow(x,2)) - math.pow(x,3) + 5*math.pow(x,4)
```

***

#### Ejemplo 4
$$\large I = \int_{1}^{2} \frac{2x + 1}{x^2 + x} \ dx \approx 1.09861 $$

```scala
import scala.math._

def f4(x: Double): Double = 2*x + 1 / math.pow(x,2) + x
```

***

#### Ejemplo 5
$$\large I = \int_{0}^{1} e^x \ dx \approx 1.71828 $$

```scala
import scala.math._

def f5(x: Double): Double = exp(x)
```

***

#### Ejemplo 6
$$\large I = \int_{2}^{3} \frac{1}{\sqrt{x - 1}} \ dx \approx 0.828427 $$

```scala
import scala.math._

def f6(x: Double): Double = 1 / sqrt(x - 1)
```

***

#### Ejemplo 7
$$\large I = \int_{0}^{1} \frac{1}{1 + x^2} \ dx \approx 0.785398 $$

```scala
import scala.math._

def f7(x: Double): Double = 1 / 1 + math.pow(x,2)
```

***