#Mejoras
En esta página se detallan las mejoras propuestas para la práctica.

### Mejora 1: Iniciales del usuario clase User

Se propone un cambio en la clase User para que el método initials devuelva las iniciales del nombre y primer apellido del usuario en vez de la inicial del nombre como ocurre actualmente.

Ejemplos:

`name: Jose Juan`
`familyName: Toscano`
`resultado: J. T.`

`name: Daniel`
`familyName: Merillas Prieto`
`resultado: D. M.`

### Mejora 2: Distancia entre dos puntos de la clase Point

Se propone un cambio en la clase Point para poder calcular la distancia entre nuestro punto y otro punto en el mismo plano, siendo la cabecera de la función: `public double distance(Point p)`. La distancia entre los dos puntos se calculará siguiendo la fórmula: ![Distancia](http://www.profesorenlinea.cl/imagengeometria/Distancia_entre_dos_puntos_image001.gif)

Ejemplo:

`punto 1 = (1,2)`
`punto 2 = (3,4)`
`resultado: 2.8284`

### Mejora 3: Eliminar elementos de la colección de la clase DecimaCollection

Se propone un cambio en la clase DecimalCollection para añadir un método que permita eliminar un elemento de la colección en un índice específico, siendo la cabecera de la función: `public void remove(int index)`

Ejemplo:

`colección = (1.15,2.22,3.45)`
`remove(1)`
`resultado: (1.15,3.45)`


### Mejora 4: Añadir el método es isProper a la clase Fraction

Se propone un cambio en la clase Fraction para poder saber si la fracción es propia. Una fracción es propia si el numerador es menor que el denominador.

La cabecera de la función será la siguiente: `public boolean isProper()`.

Ejemplos:

`numerador:5`
`denominador: 4`
`resultado: false`

`numerador:2`
`denominador: 5`
`resultado: true`

### Mejora 5: Sumar fracciones de la clase Fraction

Se propone un cambio en la clase Fraction para poder sumar un objeto Fraction a otro sobre sí mismo. La suma se realizará sin simplificación de numerador y denominador.

La cabecera de la función será la siguiente: `public void sum(Fraction fraction)`.

Ejemplos:

`num1:2, den1: 5`
`num2:3, den2: 2`
`resultado: num: 19, den:10`

`num1:1, den1: 3`
`num2:2, den2: 6`
`resultado: num: 12, den:18`

### Mejora 6: Crear función isUnitaria para la clase Fraction

Se propone un cambio en la clase Fraction para poder obtener si una fracción es unitaria o no. Una fracción es unitaria si su numerador es igual a 1.

La cabecera de la función será la siguiente: `public void isUnit()`.

Ejemplos:

`num1:1, den1: 5`
`resultado: true`

`num1:2, den1: 2`
`resultado: false`

