# Análisis

## Definiciones

### Dada una función $f(x, y)$ cuyo dominio es continuo en un subdominio $D \subset \mathbb{R}^2$, sus derivadas parciales segundas existen y son continuas. Determinar la matriz Hessiana y definir cómo se relaciona con los extremos de la función. (2026-04)

1. Sea $f : D \subset \mathbb{R}^2 \to \mathbb{R}$ una función $f(x, y)$ tal que $f$ es continua en todo $D$.
2. Sus derivadas parciales segundas existen y son continuas.
3. La matriz Hessiana es una matriz cuadrada $n \times n$, donde $n$ es igual a la dimensión del dominio que se esté usando, que contiene todas las derivadas parciales segundas de la función.
4. Para $f$, la matriz tiene la forma: $\begin{pmatrix} f_{xx} & f_{xy} \\ f_{yx} & f_{yy} \end{pmatrix}$
   1. $f_{xx}$ es la derivada parcial segunda con respecto a la variable $x$
   2. $f_{xy}$ es la derivada parcial segunda respecto a $x$ y luego respecto a $y$
   3. $f_{yx}$ es la derivada parcial segunda respecto a $y$ y luego respecto a $x$
   4. $f_{yy}$ es la derivada parcial segunda con respecto a la variable $y$
5. La matriz se relaciona con los puntos extremos de la función de la siguiente manera:
   1. Sea $P = (x_0, y_0)$ un punto interior de $D$ tal que $\nabla f(P) = (0, 0)$ (punto crítico)
   2. Sea $H = f_{xx}(P) \cdot f_{yy}(P) - (f_{xy}(P))^2$
   3. Si $H > 0$ y $f_{xx}(P) > 0$, $f$ tiene un mínimo local en $P$.
   4. Si $H > 0$ y $f_{xx}(P) < 0$, $f$ tiene un máximo local en $P$.
   5. Si $H < 0$ $f$ no tiene ni un mínimo local ni un máximo local en $P$. Se lo llama punto silla.
   6. Si $H = 0$ el criterio no decide.

### Explicar el concepto de diferenciabilidad. Dar ejemplos. (2026-03)

1. Sea $f : \mathbb{R}^2 \to \mathbb{R}$ una función de dos variables $f(x, y).$
2. $f$ se dice **diferenciable** en un punto $(x_0, y_0)$ si al acercarnos arbitrariamente a $(x_0, y_0)$, la gráfica de $f$ se aproxima cada vez mejor a un plano llamado plano tangente.
3. Formalmente, $f$ es diferenciable en un punto $(x_0, y_0)$ si se cumple el límite:
   1. $\lim_{(x, y) \to (x_0, y_0)} \frac{f(x, y) - [f(x_0, y_0) + f_x(x_0, y_0) (x - x_0) + f_y(x_0, y_0) (y - y_0)]}{\sqrt{(x - x_0)^2 + (y - y_0)^2}} = 0$
   2. Donde $f_x$ es la derivada parcial de la función respecto a la variable $x$ y $f_y$ es la derivada parcial respecto a $y$.
4. Teorema: Si las derivadas parciales de una función existen y son continuas en un entorno de un punto, entonces la función es diferenciable en ese punto.
5. Ejemplo de función diferenciable en un punto:
   1. $f(x, y) = x^2 + y^2$
   2. Es continua en todo su dominio.
   3. Sus derivadas parciales existen: $f_x = 2x$, $f_y = 2y$
   4. Ambas derivadas parciales son continuas en todo su dominio.
   5. Por lo tanto $f$ es diferenciable en todo punto, por ejemplo $(0, 0)$.
6. Ejemplo de función no diferenciable en un punto:
   1. $f(x, y) = \sqrt{x^2 + y^2}$
   2. Es continua en todo su dominio.
   3. Sus derivadas parciales son: $f_x = \frac{x}{\sqrt{x^2 + y^2}}$, $f_y = \frac{y}{\sqrt{x^2 + y^2}}$
   4. Analizar las derivadas parciales en el origen:
      1. $f_x(0, 0) = lim_{h \to 0} \frac{f(h, 0) - f(0, 0)}{h}$
      2. $f_x(0, 0) = lim_{h \to 0} \frac{\sqrt{h^2}}{h}$
      3. $f_x(0, 0) = lim_{h \to 0} \frac{|h|}{h}$
      4. El límite no existe porque su valor cambia según nos aproximamos por izquierda o por derecha.
      5. Por lo tanto una de las derivadas parciales de $f$ no existe en el punto y por ende la función no es diferenciable en dicho punto.

### Marcar la/s opción/es correcta/s. Una función real $f(x, y)$ es continua en un punto $(x_0, y_0)$ solo si: (2023-05)

#### $\exists \lim_{(x,y) \to (x_0, y_0)} f(x,y)$

**Incorrecta**. Es condición necesaria pero no suficiente.

#### $\exists f(x_0, y_0)$

**Incorrecta**. Es condición necesaria pero no suficiente.

#### Se verifica que $\lim_{(x,y) \to (x_0, y_0)} f(x,y) = f(x_0, y_0)$

**Incorrecta**. Es condición necesaria pero no suficiente.

#### Se verifican simultáneamente la primera y la segunda

**Incorrecta**. Son condiciones necesarias pero no suficientes.

#### Se verifican simultáneamente la primera y la tercera

**Incorrecta**. Son condiciones necesarias pero no suficientes.

#### Se verifican simultáneamente las tres

Correcto. Las tres condiciones se deben cumplir para que la función dada sea continua en el punto dado.

#### Ninguna de las anteriores es correcta

**Incorrecta**. La anterior sí es correcta.

### Marcar las afirmaciones correctas acerca de una función real $f(x, y)$ diferenciable en un entorno a $(x_0, y_0)$: (2023-05)

#### Es suficiente con que sus derivadas parciales existan

**Incorrecta**. No alcanza con que las derivadas parciales existan, también deben ser continuas en un entorno del punto.

#### $f$ es necesariamente continua

**Correcta**. La función debe si o si ser continua en el punto para que sea diferenciable en ese punto. Sin embargo, que sea continua no es condición suficiente por sí sola.

#### Podremos encontrar el plano tangente en $(x_0, y_0)$

**Correcta**. Si la función es diferenciable en el punto, entonces se puede encontrar el plano tangente en ese punto.

#### Su gradiente es igual a cero

**Incorrecta**. Que la función sea diferenciable en el punto no implica que su gradiente sea igual a cero en ese punto.

#### Es suficiente con que sus derivadas parciales sean continuas

**Correcta**. Si las derivadas parciales existen y son todas continuas en un entorno del punto, entonces la función es diferenciable en ese punto.

### Marcar las afirmaciones correctas acerca de la función real $f(x, y) = \sqrt{x^2 + y^2}$: (2023-05)

#### Es continua en todo $\mathbb{R}^2$

**Correcta**. $\sqrt{x}$ está bien definida $\forall x \geq 0$ y como $\forall x \in \mathbb{R, x^2 \geq 0}$ y también $\forall y \in \mathbb{R, y^2 \geq 0}$, se cumple que $x^2 + y^2$ es siempre mayor o igual a cero.

#### Es diferenciable en todo $\mathbb{R}^2$

**Incorrecta**. Las derivadas parciales de la función no existen en $(0, 0)$ y por ende la función no es diferenciable en ese punto.

#### Es diferenciable en todo $\mathbb{R}^2 - \lbrace (0, 0) \rbrace$

**Correcta**. El punto $(0, 0)$ es el único donde las derivadas parciales no existen, por ende es el único donde la función no es diferenciable.

#### Es derivable en todo $\mathbb{R}^2$

**Incorrecta**. Derivable es lo mismo que diferenciable.

#### No es derivable en $(0, 0)$

**Correcta**. No es diferenciable/derivable en $(0, 0)$.

## Misceláneo

### Hallar el volumen del sólido acotado por arriba por el cilindro parabólico $z = x^2$ y por debajo por la región del plano $xy$ encerrada por las curvas $y = 4 - x^2$ y $y = x^2$ (2024-03)

$\dots$

### Hallar el volumen del sólido acotado por arriba por el cilindro parabólico $z = x^2$ y por debajo por la región del plano $xy$ encerrada por la parábola $y = 2 - x^2$ y la recta $y = x$ (2016-04)

$\dots$

### Calcular la derivada direccional de la siguiente función en el punto y dirección del vector: $f(x, y) = 3x^3 + xy$; $p = (2, 4)$; $\vec{v} = (-3, 5)$ (2015-09)

1. La derivada direccional de $f$ en $p$ en la dirección de $\vec{v}$ se define como: $Df(p) = \nabla f(p) \cdot \vec{v}$
2. $f(x, y) = 3x^3 + xy$
3. $p = (2, 4)$
4. $\vec{v} = (-3, 5)$
5. $\nabla f(x, y) = (f_x, f_y)$
6. $f_x = 9x^2 + y$
7. $f_y = x$
8. $\nabla f(x, y) = (9x^2 + y, x)$
9. $\nabla f(2, 4) = (9(2)^2 + 4, 2) = (36 + 4, 2) = (40, 2)$
10. $Df(p) = \nabla f(p) \cdot \vec{v} = (40, 2) \cdot (-3, 5) = 40(-3) + 2(5) = -120 + 10 = -110$

## Límites

### Estudiar la existencia de los siguientes límites: (2016-04)

#### $\lim_{(x,y) \to (0, 0)} \frac{x^2 y}{x^2 + y^2}$

1. $\lim_{(x,y) \to (0, 0)} \frac{x^2 y}{x^2 + y^2}$
2. Sabemos, por coordenadas polares:
   1. $x = r \cos \theta$
   2. $y = r \sin \theta$
3. Reemplazando: $\lim_{r \to 0^+} \frac{(r \cos \theta)^2 r \sin \theta}{(r \cos \theta)^2 + (r \sin \theta)^2}$
4. Expandiendo: $\lim_{r \to 0^+} \frac{(r^2 \cos^2 \theta) (r \sin \theta)}{r^2 \cos^2 \theta + r^2 \sin^2 \theta}$
5. Factorizando: $\lim_{r \to 0^+} \frac{(r^2 \cos^2 \theta) (r \sin \theta)}{r^2 (\cos^2 \theta + \sin^2 \theta)}$
6. Por propiedad: $\lim_{r \to 0^+} \frac{(r^2 \cos^2 \theta) (r \sin \theta)}{r^2 (1)}$
7. Asociatividad del producto: $\lim_{r \to 0^+} \frac{r^2 (\cos^2 \theta r \sin \theta)}{r^2}$
8. Simplificando: $\lim_{r \to 0^+} \cos^2 \theta r \sin \theta = 0$

El límite existe y es cero.

#### $\lim_{(x,y) \to (0, 0)} \frac{x^2 - y^2}{x^2 + y^2}$

Analizando límites por caminos:

- $y = 0$, con $x \neq 0$: $\frac{x^2}{x^2} = 1$
- $x = 0$, con $y \neq 0$: $\frac{-y^2}{y^2} = -1$

Como por la dirección $y = 0$ el límite vale $1$ y por $x = 0$ el límite vale $-1$, se concluye que el límite no existe.

### Estudiar la existencia de los siguientes límites: (2015-09)

#### $\lim_{(x,y) \to (0, 0)} \frac{x^2 \sin(x + y)}{x^2 + y^2}$

1. $\lim_{(x,y) \to (0, 0)} \frac{x^2 \sin(x + y)}{x^2 + y^2}$
2. Sabemos, por coordenadas polares:
   1. $x = r \cos \theta$
   2. $y = r \sin \theta$
3. Reemplazando: $\lim_{r \to 0^+} \frac{(r \cos \theta)^2 \sin ((r \cos \theta) + (r \sin \theta))}{(r \cos \theta)^2 + (r \sin \theta)^2}$
4. Expandiendo: $\lim_{r \to 0^+} \frac{(r^2 \cos^2 \theta) \sin ((r \cos \theta) + (r \sin \theta))}{(r^2 \cos^2 \theta) + (r^2 \sin^2 \theta)}$
5. Factorizando: $\lim_{r \to 0^+} \frac{(r^2 \cos^2 \theta) \sin ((r \cos \theta) + (r \sin \theta))}{r^2 (\cos^2 \theta + \sin^2 \theta)}$
6. Por propiedad: $\lim_{r \to 0^+} \frac{(r^2 \cos^2 \theta) \sin ((r \cos \theta) + (r \sin \theta))}{r^2 (1)}$
7. Asociatividad del producto: $\lim_{r \to 0^+} \frac{r^2 (\cos^2 \theta) \sin ((r \cos \theta) + (r \sin \theta))}{r^2}$
8. Simplificando: $\lim_{r \to 0^+} (\cos^2 \theta) \sin ((r \cos \theta) + (r \sin \theta))$
9. Reemplazando: $\lim_{r \to 0^+} (\cos^2 \theta) \sin ((0 \cos \theta) + (0 \sin \theta))$
10. $\lim_{r \to 0^+} (\cos^2 \theta) \sin (0)$
11. $\lim_{r \to 0^+} (\cos^2 \theta) 0 = 0$

El límite existe y es cero.

#### $\lim_{(x,y) \to (0, 0)} \frac{y^2}{x^2 + y^2}$

Analizando límites por caminos:

- $y = 0$, con $x \neq 0$: $\frac{0}{x^2} = 0$
- $x = 0$, con $y \neq 0$: $\frac{y^2}{y^2} = 1$

Como por la dirección $y = 0$ el límite vale $0$ y por $x = 0$ el límite vale $1$, se concluye que el límite no existe.

#### $\lim_{(x,y) \to (0, 0)} \frac{x^2 y^2}{x^2 + y^2}$

1. $\lim_{(x,y) \to (0, 0)} \frac{x^2 y^2}{x^2 + y^2}$
2. Sabemos, por coordenadas polares:
   1. $x = r \cos \theta$
   2. $y = r \sin \theta$
3. Reemplazando: $\lim_{r \to 0^+} \frac{(r \cos \theta)^2 (r \sin \theta)^2}{(r \cos \theta)^2 + (r \sin \theta)^2}$
4. Expandiendo: $\lim_{r \to 0^+} \frac{(r^2 \cos^2 \theta) (r^2 \sin^2 \theta)}{r^2 \cos^2 \theta + r^2 \sin^2 \theta}$
5. Factorizando: $\lim_{r \to 0^+} \frac{(r^2 \cos^2 \theta) (r^2 \sin^2 \theta)}{r^2 (\cos^2 \theta + \sin^2 \theta)}$
6. Por propiedad: $\lim_{r \to 0^+} \frac{(r^2 \cos^2 \theta) (r^2 \sin^2 \theta)}{r^2 (1)}$
7. Asociatividad del producto: $\lim_{r \to 0^+} \frac{r^2 (r^2 \cos^2 \theta \sin^2 \theta)}{r^2}$
8. Simplificando: $\lim_{r \to 0^+} (r^2 \cos^2 \theta \sin^2 \theta) = 0$

El límite existe y es cero.

## Continuidad

### Determinar el dominio de continuidad: $f(x, y) = \begin{cases} \frac{9}{\sqrt{x^2 + y^2}} & \text{si } (x, y) \neq (0, 0) \\ 0 & \text{si } (x, y) = (0, 0) \end{cases}$ (2016-04)

1. El dominio de continuidad de una función es el conjunto de puntos donde la función es continua.
2. Para que una función de dos variables sea continua en un punto se deben cumplir tres condiciones:
   1. $f(x, y)$ está definida.
   2. $\lim_{(x, y) \to (x_0, y_0)} f(x, y)$ existe.
   3. $\lim_{(x, y) \to (x_0, y_0)} f(x, y) = f(x_0, y_0)$
3. Cuando $(x, y) \neq (0, 0)$ la función se comporta bien porque tenemos un cociente de funciones continuas y además el denominador no se anula, por lo que la función es continua.
4. Lo importante es ver qué ocurre en el origen.
5. **Condición 1**: $f(0, 0) = 0$ está definida. ✅
6. **Condición 2**:
   1. $\lim_{(x, y) \to (0, 0)} \frac{9}{\sqrt{x^2 + y^2}}$
   2. $\lim_{r \to 0^+} \frac{9}{\sqrt{(r \cos \theta)^2 + (r \sin \theta)^2}}$
   3. $\lim_{r \to 0^+} \frac{9}{\sqrt{r^2 \cos^2 \theta + r^2 \sin^2 \theta}}$
   4. $\lim_{r \to 0^+} \frac{9}{\sqrt{r^2 (\cos^2 \theta + \sin^2 \theta)}}$
   5. $\lim_{r \to 0^+} \frac{9}{\sqrt{r^2 (1)}}$
   6. $\lim_{r \to 0^+} \frac{9}{\sqrt{r^2}}$
   7. $\lim_{r \to 0^+} \frac{9}{r} = +\infty$
   8. La función tiende a infinito positivo siempre, independientemente del valor de $\theta$.
   9. Como $+\infty$ no es un número, el límite no existe.
7. Como la segunda condición no se cumple, la tercera tampoco se cumplirá.
8. Por lo tanto la función no es continua en el origen.
9. El dominio de continuidad de la función es: $\mathbb{R}^2 - \lbrace (0, 0) \rbrace$

### Determinar el dominio de continuidad: $f(x, y) = \begin{cases} \frac{x^2}{\sqrt{x^2 + y^2}} & \text{si } (x, y) \neq (0, 0) \\ 0 & \text{si } (x, y) = (0, 0) \end{cases}$ (2015-09)

1. El dominio de continuidad de una función es el conjunto de puntos donde la función es continua.
2. Para que una función de dos variables sea continua en un punto se deben cumplir tres condiciones:
   1. $f(x, y)$ está definida.
   2. $\lim_{(x, y) \to (x_0, y_0)} f(x, y)$ existe.
   3. $\lim_{(x, y) \to (x_0, y_0)} f(x, y) = f(x_0, y_0)$
3. Cuando $(x, y) \neq (0, 0)$ la función se comporta bien porque tenemos un cociente de funciones continuas y además el denominador no se anula, por lo que la función es continua.
4. Lo importante es ver qué ocurre en el origen.
5. **Condición 1**: $f(0, 0) = 0$ está definida. ✅
6. **Condición 2**:
   1. $\lim_{(x, y) \to (0, 0)} \frac{x^2}{\sqrt{x^2 + y^2}}$
   2. $\lim_{r \to 0^+} \frac{(r \cos \theta)^2}{\sqrt{(r \cos \theta)^2 + (r \sin \theta)^2}}$
   3. $\lim_{r \to 0^+} \frac{r^2 \cos^2 \theta}{\sqrt{(r^2 \cos^2 \theta) + (r^2 \sin^2 \theta)}}$
   4. $\lim_{r \to 0^+} \frac{r^2 \cos^2 \theta}{\sqrt{r^2 (\cos^2 \theta + \sin^2 \theta)}}$
   5. $\lim_{r \to 0^+} \frac{r^2 \cos^2 \theta}{\sqrt{r^2 (1)}}$
   6. $\lim_{r \to 0^+} \frac{r^2 \cos^2 \theta}{\sqrt{r^2}}$
   7. $\lim_{r \to 0^+} \frac{r^2 \cos^2 \theta}{r}$
   8. $\lim_{r \to 0^+} r \cos^2 \theta = 0$
   9. El límite existe y vale cero independientemente del valor de $\theta$. ✅
7. **Condición 3**:
   1. $\lim_{(x, y) \to (0, 0)} f(x, y) = f(0, 0)$
   2. $0 = 0$
   3. Como el límite existe y es exactamente igual al valor de la función en el punto, la tercera condición se cumple. ✅
8. Por lo tanto el dominio de continuidad de la función es todo $\mathbb{R}^2$.

## Análisis de diferenciabilidad

### Analizar la diferenciabilidad de: $f(x, y) = \begin{cases} \frac{x^2 y}{\sqrt{x^2 + y^2}} & \text{si } (x, y) \neq (0, 0) \\ 0 & \text{si } (x, y) = (0, 0) \end{cases}$ (2016-04)

1. Analizar la diferenciabilidad con $(x, y) \neq (0, 0)$:
   1. La función es un cociente de funciones.
   2. El numerador $x^2 y$ es diferenciable en todo $\mathbb{R}^2$ por ser un polinomio común.
   3. El denominador $\sqrt{x^2 + y^2}$ es una composición de funciones entre el polinomio $x^2 + y^2$ y la función raíz cuadrada.
      1. El polinomio es diferenciable en todo $\mathbb{R}^2$.
      2. La raíz cuadrada es diferenciable en $(0, \infty)$.
      3. Como $x^2 + y^2 > 0$ para todo $(x, y) \neq (0, 0)$, el denominador es diferenciable en todo $\mathbb{R}^2 - \lbrace (0, 0) \rbrace$.
      4. Además el denominador no se anula en $\mathbb{R}^2 - \lbrace (0, 0) \rbrace$.
   4. Por teorema se sabe que todo cociente de funciones diferenciables donde el denominador no se anula es diferenciable. Como el denominador no se anula en $\mathbb{R}^2 - \lbrace (0, 0) \rbrace$, el teorema aplica.
   5. Por lo tanto la función es diferenciable en todo $\mathbb{R}^2 - \lbrace (0, 0) \rbrace$. ✅
2. Analizar la diferenciabilidad con $(x, y) = (0, 0)$:
   1. $\lim_{(x, y) \to (0, 0)} f(x, y)$ debe ser igual a $f(0, 0)$.
   2. $f(0, 0) = 0$
   3. $\lim_{(x, y) \to (0, 0)} \frac{x^2 y}{\sqrt{x^2 + y^2}}$
   4. $\lim_{r \to 0^+} \frac{(r \cos \theta)^2 (r \sin \theta)}{\sqrt{(r \cos \theta)^2 + (r \sin \theta)^2}}$
   5. $\lim_{r \to 0^+} \frac{r^2 \cos^2 \theta (r \sin \theta)}{\sqrt{r^2 (\cos^2 \theta + \sin^2 \theta)}}$
   6. $\lim_{r \to 0^+} \frac{r^2 \cos^2 \theta (r \sin \theta)}{\sqrt{r^2 (1)}}$
   7. $\lim_{r \to 0^+} \frac{r^2 \cos^2 \theta (r \sin \theta)}{r}$
   8. $\lim_{r \to 0^+} r^2 \cos^2 \theta \sin \theta = 0$
   9. Como el límite existe y es igual al valor de la función en el punto, la función es continua en el origen. ✅
3. Para ver si es diferenciable en el origen, se debe cumplir el límite: $\lim_{(x, y) \to (0, 0)} \frac{f(x, y) - [f(0, 0) + f_x(0, 0) (x - 0) + f_y(0, 0) (y - 0)]}{\sqrt{(x - 0)^2 + (y - 0)^2}} = 0$
4. Simplificando el límite: $\lim_{(x, y) \to (0, 0)} \frac{f(x, y) - [f_x(0, 0) x + f_y(0, 0) y]}{\sqrt{x^2 + y^2}} = 0$
5. Obteniendo la derivada parcial respecto de $x$ por definición:
   1. $f_x(0, 0) = \lim_{h \to 0} \frac{f(0 + h, 0) - f(0, 0)}{h}$
   2. $f_x(0, 0) = \lim_{h \to 0} \frac{f(h, 0) - 0}{h}$
   3. $f_x(0, 0) = \lim_{h \to 0} \frac{f(h, 0)}{h}$
   4. $f_x(0, 0) = \lim_{h \to 0} \frac{\frac{h^2 \cdot 0}{\sqrt{h^2 + 0}}}{h}$
   5. $f_x(0, 0) = \lim_{h \to 0} \frac{0}{h} = 0$
6. Obteniendo la derivada parcial respecto de $y$ por definición:
   1. $f_y(0, 0) = \lim_{h \to 0} \frac{f(0, 0 + h) - f(0, 0)}{h}$
   2. $f_y(0, 0) = \lim_{h \to 0} \frac{f(0, h) - 0}{h}$
   3. $f_y(0, 0) = \lim_{h \to 0} \frac{f(0, h)}{h}$
   4. $f_y(0, 0) = \lim_{h \to 0} \frac{\frac{0^2 \cdot h}{\sqrt{0^2 + h^2}}}{h}$
   5. $f_y(0, 0) = \lim_{h \to 0} \frac{0}{h} = 0$
7. Resolviendo el límite de diferenciabilidad:
   1. $\lim_{(x, y) \to (0, 0)} \frac{f(x, y) - [0 \cdot x + 0 \cdot y]}{\sqrt{x^2 + y^2}}$
   2. $\lim_{(x, y) \to (0, 0)} \frac{f(x, y)}{\sqrt{x^2 + y^2}}$
   3. $\lim_{(x, y) \to (0, 0)} \frac{\frac{x^2 y}{\sqrt{x^2 + y^2}}}{\sqrt{x^2 + y^2}}$
   4. $\lim_{(x, y) \to (0, 0)} \frac{x^2 y}{\sqrt{x^2 + y^2}} \cdot \frac{1}{\sqrt{x^2 + y^2}}$
   5. $\lim_{(x, y) \to (0, 0)} \frac{x^2 y}{\sqrt{x^2 + y^2} \cdot \sqrt{x^2 + y^2}}$
   6. $\lim_{(x, y) \to (0, 0)} \frac{x^2 y}{(\sqrt{x^2 + y^2})^2}$
   7. $\lim_{(x, y) \to (0, 0)} \frac{x^2 y}{x^2 + y^2}$
   8. $\lim_{r \to 0^+} \frac{(r \cos \theta)^2 (r \sin \theta)}{(r \cos \theta)^2 + (r \sin \theta)^2}$
   9. $\lim_{r \to 0^+} \frac{r^2 \cos^2 \theta (r \sin \theta)}{r^2 (\cos^2 \theta + \sin^2 \theta)}$
   10. $\lim_{r \to 0^+} \frac{r^2 \cos^2 \theta (r \sin \theta)}{r^2 (1)}$
   11. $\lim_{r \to 0^+} r \cos^2 \theta \sin \theta = 0$
8. Como el límite de diferenciabilidad existe y es igual a cero, la función es diferenciable en el origen. ✅
9. Como ya se había visto que la función es diferenciable en todo punto distinto del origen y ahora hallamos que también es diferenciable en el origen, se concluye que la función es diferenciable en todo $\mathbb{R}^2$.

### Analizar la diferenciabilidad de: $f(x, y) = \begin{cases} \frac{x y}{\sqrt{x^2 + y^2}} & \text{si } (x, y) \neq (0, 0) \\ 0 & \text{si } (x, y) = (0, 0) \end{cases}$ (2026-11)

1. Analizar la diferenciabilidad con $(x, y) \neq (0, 0)$:
   1. La función es un cociente de funciones.
   2. El numerador es un polinomio que es diferenciable en todo $\mathbb{R}^2$
   3. El denominador es una función compuesta por un polinomio y la función raíz cuadrada. El polinomio es diferenciable en todo $\mathbb{R}^2$. La raíz no está definida cuando su entrada es negativa, pero el polinomio nunca es negativo.
   4. Como $(x, y) \neq (0, 0)$, el denominador nunca es cero y por lo tanto $f$ está definida en todo $\mathbb{R}^2$ y es diferenciable en todo $\mathbb{R}^2$.
   5. Por teorema, todo cociente de funciones diferenciables donde el denominador no es nulo resulta en una función diferenciable, por lo cual $f$ es diferenciable en todo $\mathbb{R}^2$.

### Analizar la diferenciabilidad de:

#### $f(x, y) = e^y (x^2 + y^2)$ (2015-09)

$\dots$

#### $f(x, y) = \begin{cases} \frac{xy}{\sqrt{x^2 + xy + y^2}} & \text{si } (x, y) \neq (0, 0) \\ 0 & \text{si } (x, y) = (0, 0) \end{cases}$ (2015-09)

$\dots$

# Teoría de números

## Números enteros

### Sean $a, b \in \mathbb{Z}$ y sea $p$ un número primo. Demostrar que si $p \mid ab$ entonces $p \mid a$ o $p \mid b$. Mostrar que esto NO se cumple si $p$ no es primo. (2026-03)

1. Se quiere probar que $p \mid ab \Rightarrow (p \mid a) \lor (p \mid b)$ con $a, b \in \mathbb{Z}$ y $p$ primo.
2. Por hipótesis, asumimos que $p \mid ab$ es verdadero.
3. Lo anterior implica que existe $k \in \mathbb{Z}$ tal que $a b = k p$
4. Como $p$ es primo, $p > 1$ y además sus únicos divisores son $1$, $-1$, $p$ y $-p$.
5. Sea $d = MCD(a, p)$
6. Por definición de $MCD$, lo anterior implica $d \mid p$ y además $d > 0$
7. Como $d > 0$ y $p > 1$, necesariamente $d = p$ o $d = 1$
   1. Caso 1, $d = p$:
      1. Como $d \mid a$ (por definición), y $d = p$, entonces $p \mid a$
   2. Caso 2, $d = 1$:
      1. Por la identidad de Bezout, si $MCD(x, y) = 1$, entonces existen $c_1, c_2 \in \mathbb{Z}$ tal que $c_1 x + c_2 y = 1$
      2. Por la identidad de Bezout: $c_1 a + c_2 p = 1$.
      3. Multiplicando por $b$ de ambos lados: $b c_1 a + b c_2 p = b$
      4. Por asociatividad y conmutatividad del producto de enteros: $c_1 (a b) + c_2 (b p) = b$
      5. Sabemos que $ab = kp$ por el paso 3.
      6. Reemplazando: $c_1 k p + c_2 b p = b$
      7. Factorizando: $(c_1 k + c_2 b)p = b$
      8. Sea $m = (c_1 k + c_2 b)$, como la suma y el producto son cerrados en los enteros, $m \in \mathbb{Z}$
      9. Reemplazando: $m p = b$
      10. Por definición de divisibilidad: $p \mid b$
8. En definitiva, sea cual sea el caso, siempre ocurre que o bien $p \mid a$ o $p \mid b$.
9. Mostrar que esto no se cumple si $p$ no es primo:
   1. Se debe dar un contraejemplo concreto.
   2. Sea $p = 8$ tal que $8$ no es un número primo.
   3. Sean $a = 4$ y $b = 2$.
   4. Se cumple que $p \mid ab$ porque:
      1. $8 \mid 4 \cdot 2$
      2. $8 \mid 8$
      3. Existe $k \in \mathbb{Z}$ tal que $8 = 8k$, con $k = 1$.
   5. No se cumple $p \mid a$ porque:
      1. $a = k_1 p$
      2. $4 = 8 k_1$
      3. No existe $k_1 \in \mathbb{Z}$ tal que $8 k_1 = 4$
      4. Por lo tanto $8 \nmid 4$
   6. No se cumple $p \mid b$ porque:
      1. $b = k_2 p$
      2. $2 = 8 k_2$
      3. No existe $k_2 \in \mathbb{Z}$ tal que $8 k_2 = 2$
      4. Por lo tanto $8 \nmid 2$
   7. Por lo tanto la afirmación no vale si $p$ no es primo.

### Marcar las afirmaciones correctas: (2023-05)

#### Dos enteros se dicen coprimos si su $MCD$ es $1$

**Correcto**.

#### Dados $a, b \in \mathbb{Z}$ con $b \neq 0$, existen y son únicos $c$ y $r$ tales que $a = bc + r$ con $0 \leq r \leq b$

**Incorrecto**. $r$ debe ser menor estricto que $|b|$. Con $r \leq b$ el resto no es único.

#### Un número es primo si sólo tiene dos divisores

**Incorrecto**. Un número es primo si y solo si es distinto de $0$, $1$ y $-1$ y además sus divisores son $1$, $-1$, sí mismo, y su opuesto. Es decir que son cuatro divisores siempre, no dos.

#### Si $a \in \mathbb{Z}$ y $p$ es primo entonces $(a, p) = p$

**Incorrecto**. Sea $a = 1$ y $p = 2$. $(1, 2) = 1 \neq 2$

#### Todo número entero se puede descomponer en un producto finito de números primos

**Incorrecto**. $0$, $1$ y $-1$ no pueden ser descompuestos en producto finito de primos. Todos los demás enteros sí.

#### Todas son correctas

**Incorrecto**.

#### Ninguna es correcta

**Incorrecto**.

## Números racionales

### Probar cerradura de la suma y el producto en los numeros racionales. (2026-12)

## Números complejos

### Qué es la unidad imaginaria $i$? (2026-11)

- La unidad imaginaria $i$ se define como un número que cumple $i^2 = -1$.
- Se usa para definir a los números complejos, donde $z = a + bi \in \mathbb{C}$ con $a, b \in \mathbb{R}$ e $i$ la unidad imaginaria.
- $a$ es la parte **real** de $z$ y se denota $Re(z)$.
- $b$ es la parte **imaginaria** de $z$ y se denota $Im(z)$.
- La unidad imaginaria surge principalmente para poder resolver ecuaciones sin solución en $\mathbb{R}$ como por ejemplo $x^2 = -1$.
- Las primeras potencias de $i$ son:
  - $i^0 = 1$
  - $i^1 = i$
  - $i^2 = -1$
  - $i^3 = -i$
  - $i^4 = 1$
  - $i^n$ equivale a $i^k$ donde $k \in \lbrace 0, 1, 2, 3 \rbrace$ es el resto de dividir $n$ por $4$.

### Definir a los números complejos y ordenarlos. (2026-03)

Un número complejo se define como $z = a + bi$ donde $a, b \in \mathbb{R}$ y $i$ es un número llamado unidad imaginaria definido por la propiedad $i^2 = -1$. Entonces, el conjunto de los números complejos se define como $\mathbb{C} = \lbrace a + bi \mid a, b \in \mathbb{R}; i^2 = -1 \rbrace$

No es posible ordenar a los números complejos.

### Dar las potencias de $i$ (2025-10)

- $i^0 = 1$
- $i^1 = i$
- $i^2 = -1$
- $i^3 = -i$
- $i^m = i^r$ donde $r$ es el resto de $m$ dividido $4$.
- Ejemplo:
  - $i^{25}$
  - $25 \mod 4 = 1$
  - $i^{25} = i^1 = i$

### Dado $z = -1 + 1i$ (2016-04)

#### Hallar la parte real e imaginaria de $z^4$

1. $z^n = |z|^n e^{in \theta}$
2. $|z| = \sqrt{(-1)^2 + 1^2} = \sqrt{2}$
3. $\theta = \arctan(\frac{b}{a}) = \arctan(\frac{1}{-1}) = \arctan(-1) = -45 \circ = - \frac{1}{4} \pi$
4. Como $z$ tiene parte real negativa y parte imaginaria positiva, se encuentra en el segundo cuadrante (el de la esquina superior izquierda).
5. Como $\arctan$ solo da ángulos del primer y cuarto cuadrante, hay que corregir el ángulo.
6. Recordar que si un número complejo $z$ se encuentra en el segundo o tercer cuadrante, se le debe sumar $\pi$ al argumento obtenido para corregirlo.
7. $\theta = - \frac{1}{4} \pi + \pi = \frac{3}{4} \pi$
8. $z^4 = |z|^4 e^{i (4 \theta)} = (\sqrt{2})^4 e^{i (4 \cdot \frac{3}{4} \pi)} = (\sqrt{2})^4 e^{i 3 \pi} = (2^{\frac{1}{2}})^4 e^{i 3 \pi} = 2^{\frac{4}{2}} e^{i 3 \pi} = 4 e^{i 3 \pi}$
9. Usamos la identidad de Euler: $e^{i \theta} = \cos{\theta} + i \sin{\theta}$
10. $4e^{i 3 \pi} = 4(\cos{3\pi} + i \sin{3\pi}) = 4(-1 + i (0)) = 4(-1 + 0i) = -4 + 0i$
11. Por lo tanto, las partes real e imaginaria de $z^4$ son:
    1. $Re(z^4) = -4$
    2. $Im(z^4) = 0$

#### Hallar las raíces terceras de $z$

1. $n = 3$
2. $|z| = \sqrt{(-1)^2 + 1^2} = \sqrt{2}$
3. $\theta = \arctan(\frac{b}{a}) = \arctan(\frac{1}{-1}) = \arctan(-1) = -45 \circ = - \frac{1}{4} \pi$
4. Como $z$ tiene parte real negativa y parte imaginaria positiva, se encuentra en el segundo cuadrante (el de la esquina superior izquierda).
5. Como $\arctan$ solo da ángulos del primer y cuarto cuadrante, hay que corregir el ángulo.
6. Recordar que si un número complejo $z$ se encuentra en el segundo o tercer cuadrante, se le debe sumar $\pi$ al argumento obtenido para corregirlo.
7. $\theta = - \frac{1}{4} \pi + \pi = \frac{3}{4} \pi$
8. $w_k = \sqrt[n]{|z|} e^{i(\frac{\theta + 2k \pi}{n})}$
9. $w_k = \sqrt[3]{\sqrt{2}} e^{i(\frac{\frac{3}{4} \pi + 2k \pi}{3})} = \sqrt[6]{2} e^{i(\frac{\frac{3}{4} \pi + 2k \pi}{3})}$
10. $w_0 = \sqrt[6]{2} e^{i(\frac{\frac{3}{4} \pi}{3})} = \sqrt[6]{2} e^{i(\frac{3}{12} \pi)} = \sqrt[6]{2} e^{i(\frac{\pi}{4})}$
11. $w_1 = \sqrt[6]{2} e^{i(\frac{\frac{3}{4} \pi + 2 \pi}{3})} = \sqrt[6]{2} e^{i(\frac{\frac{11}{4} \pi}{3})} = \sqrt[6]{2} e^{i(\frac{11}{12} \pi)}$
12. $w_2 = \sqrt[6]{2} e^{i(\frac{\frac{3}{4} \pi + 4 \pi}{3})} = \sqrt[6]{2} e^{i(\frac{\frac{19}{4} \pi}{3})} = \sqrt[6]{2} e^{i(\frac{19}{12} \pi)}$
13. Por lo tanto, las raíces terceras de $z$ son:
    1. $w_0 = \sqrt[6]{2} e^{i(\frac{\pi}{4})}$
    2. $w_1 = \sqrt[6]{2} e^{i(\frac{11}{12} \pi)}$
    3. $w_2 = \sqrt[6]{2} e^{i(\frac{19}{12} \pi)}$

### Hallar la parte real e imaginaria de $\frac{7 + 4i}{-5 + 2i}$ (2016-04)

1. $\frac{z_1}{z_2} = z_1 \cdot z_2^{-1}$
2. $z^{-1} = \frac{\overline{z}}{z \cdot \overline{z}}$
3. $\frac{7 + 4i}{-5 + 2i} = (7 + 4i) \cdot \frac{-5 -2i}{(-5 + 2i)(-5 -2i)} = \frac{(7 + 4i)(-5 -2i)}{(-5 + 2i)(-5 -2i)} = \frac{-35 -14i -20i - 8i^2}{25 + 10i - 10i -4i^2} = \frac{-35 -34i -8i^2}{25 -4i^2} = \frac{-35 -34i -8 (-1)}{25 -4(-1)} = \frac{-27 - 34i}{29}$
4. $Re(\frac{7 + 4i}{-5 + 2i}) = \frac{-27}{29}$
5. $Im(\frac{7 + 4i}{-5 + 2i}) = \frac{-34}{29}$

### Dado $z = 3 + 3i$ (2015-09)

#### Hallar la parte real e imaginaria de $z^5$

1. $z^n = |z|^n e^{in \theta}$
2. $|z| = \sqrt{3^2 + 3^2} = \sqrt{18}$
3. $\theta = \arctan(\frac{b}{a}) = \arctan(\frac{3}{3}) = \arctan(1) = 45 \circ = \frac{1}{4} \pi$
4. Como $z$ tiene parte real positiva y parte imaginaria positiva, se encuentra en el primer cuadrante (el de la esquina superior derecha).
5. Como $\arctan$ solo da ángulos del primer y cuarto cuadrante, no hace falta corregir el ángulo sumándole $\pi$.
6. $z^5 = |z|^5 e^{i (5 \theta)} = (\sqrt{18})^5 e^{i (\frac{5}{4} \pi)} = (\sqrt{3^2 \cdot 2})^5 e^{i (\frac{5}{4} \pi)} = (3 \sqrt{2})^5 e^{i (\frac{5}{4} \pi)} = 3^5 (\sqrt{2})^5 e^{i (\frac{5}{4} \pi)} = 243 (\sqrt{2} \sqrt{2} \sqrt{2} \sqrt{2} \sqrt{2}) e^{i (\frac{5}{4} \pi)} = 243 (\sqrt{2 \cdot 2 \cdot 2 \cdot 2 \cdot 2}) e^{i (\frac{5}{4} \pi)} = 243 \sqrt{32} e^{i (\frac{5}{4} \pi)}$
7. Usamos la identidad de Euler: $e^{i \theta} = \cos{\theta} + i \sin{\theta}$
8. $243 \sqrt{32} e^{i (\frac{5}{4} \pi)} = 243 \sqrt{32}(\cos{\frac{5}{4}\pi} + i \sin{\frac{5}{4} \pi})$
9. Como $\frac{5}{4} \pi = \pi + \frac{1}{4} \pi$ y $\pi$ equivale a $180 \circ$, $\frac{5}{4} \pi$ equivale a $225 \circ$, que cae en el tercer cuadrante, donde coseno y seno son negativos.
10. $\cos \frac{5}{4} \pi = - cos \frac{1}{4} \pi = - \frac{\sqrt{2}}{2}$
11. $\sin \frac{5}{4} \pi = - sin \frac{1}{4} \pi = - \frac{\sqrt{2}}{2}$
12. $243 \sqrt{32}(- \frac{\sqrt{2}}{2} - i \frac{\sqrt{2}}{2})$
    1. $- \frac{243 \sqrt{32} \sqrt{2}}{2} = - \frac{243 (8)}{2} = - 972$
    2. $- i \frac{243 \sqrt{32} \sqrt{2}}{2} = - i \frac{243 (8)}{2} = - 972i$
13. Por lo tanto, las partes real e imaginaria de $z^5$ son:
    1. $Re(z^5) = -972$
    2. $Im(z^5) = -972$

#### Hallar las raíces quintas de $z$

1. $n = 5$
2. $z = 3 + 3i$
3. $|z| = \sqrt{3^2 + 3^2} = \sqrt{18}$
4. $\theta = \arctan(\frac{b}{a}) = \arctan(\frac{3}{3}) = 45^\circ = \frac{1}{4} \pi$
5. Como $z$ tiene parte real positiva y parte imaginaria positiva, se encuentra en el primer cuadrante (esquina superior derecha). Por lo tanto no es necesario corregir el ángulo sumandole $\pi$.
6. $w_k = \sqrt[n]{|z|} \cdot e^{i (\frac{\theta + 2k \pi}{n})}$
7. $w_k = \sqrt[5]{\sqrt{18}} \cdot e^{i (\frac{\frac{1}{4} \pi + 2k \pi}{5})}$
8. $w_k = \sqrt[10]{18} \cdot e^{i (\frac{\frac{1}{4} \pi + 2k \pi}{5})}$
9. $w_0 = \sqrt[10]{18} \cdot e^{i (\frac{\frac{1}{4} \pi}{5})} = \sqrt[10]{18} \cdot e^{i (\frac{1}{20} \pi)}$
10. $w_1 = \sqrt[10]{18} \cdot e^{i (\frac{\frac{1}{4} \pi + 2 \pi}{5})} = \sqrt[10]{18} \cdot e^{i (\frac{\frac{9}{4} \pi}{5})} = \sqrt[10]{18} \cdot e^{i (\frac{9}{20} \pi)}$
11. $w_2 = \sqrt[10]{18} \cdot e^{i (\frac{\frac{1}{4} \pi + 4 \pi}{5})} = \sqrt[10]{18} \cdot e^{i (\frac{17}{20} \pi)}$
12. $w_3 = \sqrt[10]{18} \cdot e^{i (\frac{\frac{1}{4} \pi + 6 \pi}{5})} = \sqrt[10]{18} \cdot e^{i (\frac{25}{20} \pi)} = \sqrt[10]{18} \cdot e^{i (\frac{5}{4} \pi)}$
13. $w_4 = \sqrt[10]{18} \cdot e^{i (\frac{\frac{1}{4} \pi + 8 \pi}{5})} = \sqrt[10]{18} \cdot e^{i (\frac{33}{20} \pi)}$
14. Por lo tanto, las raíces quintas de $z$ son:
    1. $w_0 = \sqrt[10]{18} \cdot e^{i (\frac{1}{20} \pi)}$
    2. $w_1 = \sqrt[10]{18} \cdot e^{i (\frac{9}{20} \pi)}$
    3. $w_2 = \sqrt[10]{18} \cdot e^{i (\frac{17}{20} \pi)}$
    4. $w_3 = \sqrt[10]{18} \cdot e^{i (\frac{5}{4} \pi)}$
    5. $w_4 = \sqrt[10]{18} \cdot e^{i (\frac{33}{20} \pi)}$

### Hallar la parte real e imaginaria de $\frac{3 - 4i}{5 + 7i}$ (2015-09)

1. $z = \frac{3 - 4i}{5 + 7i}$
2. $\frac{3 - 4i}{5 + 7i} \cdot \frac{5 - 7i}{5 - 7i}$
3. $\frac{(3 - 4i)(5 - 7i)}{(5 + 7i)(5 - 7i)}$
4. $\frac{(3 - 4i)(5 - 7i)}{25 - 35i + 35i - 49i^2}$
5. $\frac{(3 - 4i)(5 - 7i)}{25 - 49 (-1)}$
6. $\frac{(3 - 4i)(5 - 7i)}{25 + 49}$
7. $\frac{15 - 21i - 20i + 28i^2}{74}$
8. $\frac{15 - 41i + 28 (-1)}{74}$
9. $\frac{15 - 41i - 28}{74}$
10. $\frac{-13 - 41i}{74}$
11. $Re(z) = \frac{-13}{74}$
12. $Im(z) = \frac{-41}{74}$

### Si $z = \frac{1}{4} + ki$, para qué valores de $k$ vale $|z| = \frac{\sqrt{10}}{4}$ (2015-09)

1. $z = \frac{1}{4} + ki$
2. Para qué valores de $k$ vale que $|z| = \frac{\sqrt{10}}{4}$?
3. $|z| = \sqrt{a^2 + b^2} = \sqrt{(\frac{1}{4})^2 + k^2} = \sqrt{\frac{1}{16} + k^2}$
4. $\sqrt{\frac{1}{16} + k^2} = \frac{\sqrt{10}}{4}$
5. $(\sqrt{\frac{1}{16} + k^2})^2 = (\frac{\sqrt{10}}{4})^2$
6. $\frac{1}{16} + k^2 = \frac{(\sqrt{10})^2}{4^2}$
7. $\frac{1}{16} + k^2 = \frac{10}{16}$
8. $k^2 = \frac{10}{16} - \frac{1}{16}$
9. $k^2 = \frac{9}{16}$
10. $k = \pm \sqrt{\frac{9}{16}}$
11. $k = \pm \frac{\sqrt{9}}{\sqrt{16}}$
12. $k = \pm \frac{3}{4}$
13. Verificando con $k = \frac{3}{4}$:
    1. $z = \frac{1}{4} + \frac{3}{4}i$
    2. $|z| = \sqrt{(\frac{1}{4})^2 + (\frac{3}{4})^2}$
    3. $|z| = \sqrt{\frac{1}{16} + \frac{9}{16}}$
    4. $|z| = \sqrt{\frac{10}{16}}$
    5. $|z| = \frac{\sqrt{10}}{\sqrt{16}}$
    6. $|z| = \frac{\sqrt{10}}{4}$
14. Se puede verificar de forma análoga para $k = - \frac{3}{4}$ porque al tomar su cuadrado el signo se vuelve positivo.

### Verdadero o falso (justificar en el primer caso, dar contraejemplo en el segundo caso) (2024-03)

#### La suma de dos irracionales es un número irracional

1. Sea $a, b \in \mathbb{I}$.
2. Se cumple siempre que $a + b \in \mathbb{I}$?
3. Sea $a = \sqrt{2}$ y $b = -\sqrt{2}$.
4. $a + b = \sqrt{2} + (-\sqrt{2}) = 0$
5. Como $0 \notin \mathbb{I}$ la afirmación es **falsa**. No siempre la suma de dos irracionales da como resultado un número irracional.

#### El producto de dos números racionales es un número racional

1. Sea $\frac{a}{b}, \frac{c}{d} \in \mathbb{Q}$.
2. Por definición, $a, b, c, d \in \mathbb{Z}$ y además $b, d \neq 0$.
3. Se cumple siempre que $\frac{a}{b} \cdot \frac{c}{d} \in \mathbb{Q}$?
4. Por definición del producto de racionales: $\frac{a}{b} \cdot \frac{c}{d} = \frac{ac}{bd}$
5. Como $a, b, c, d \in \mathbb{Z}$, $b, d \neq 0$ y además la multiplicación es cerrada en $\mathbb{Z}$, se tiene que $ac \in \mathbb{Z}$ y $bd \in \mathbb{Z}$ con $bd \neq 0$.
6. Podemos decir que $ac = x$ y $bd = y$ donde $x, y \in \mathbb{Z}$ y $y \neq 0$.
7. Tenemos como resultado $\frac{x}{y}$ que es un número racional, por definición.
8. La afirmación es **verdadera**.

#### El producto de dos números irracionales es un número irracional

1. Sea $a, b \in \mathbb{I}$.
2. Se cumple siempre que $a \cdot b \in \mathbb{I}$?
3. Sea $a = \sqrt{2}$ y $b = \sqrt{2}$
4. $a \cdot b = \sqrt{2} \cdot \sqrt{2} = (\sqrt{2})^2 = 2 \notin \mathbb{I}$
5. Por lo tanto la afirmación es **falsa**.

#### $(-i)^{59} = -i$

1. $(-i)^{59}$
2. Se sabe que $i^m = i^r$ donde $r = m \mod 4$
3. $59 = 4m + r$
4. $59 = 4 \cdot 14 + r$
5. $59 = 56 + r$
6. $r = 3$
7. $(-i)^{59} = (-i)^3 = ((-1)(i))^3= (-1)^3 i^3 = (-1)(-i) = i$
8. Como $(-i)^{59} = i \neq -i$, la afirmación es **falsa**.

#### $Im(z) = \frac{z - \overline{z}}{2i}$

1. Sea $z = a + bi$ con $a, b \in \mathbb{R}$
2. Por definición, $Im(z) = b$ y $\overline{z} = a - bi$
3. $\frac{(a + bi) - (a - bi)}{2i} = \frac{a + bi - a + bi}{2i} = \frac{2bi}{2i} = b$
4. Como $\frac{z - \overline{z}}{2i} = b = Im(z)$ para todo $z \in \mathbb{C}$, la afirmación es **verdadera**.

#### $arg(5 - 5i) = \frac{\pi}{4}$

1. Sea $z \in \mathbb{C}$ tal que $z = a + bi $
2. Por definición, $arg(z) = arctan(\frac{b}{a})$
3. Tenemos $arg(5 - 5i) = arctan(\frac{-5}{5}) = arctan(-1) = -\frac{\pi}{4}$
4. Como $-\frac{\pi}{4} \neq \frac{\pi}{4}$, la afirmación es **falsa**.

#### Las raíces cuartas de $16$ son $2$ y $-2$

1. Contraejemplo: $2i$
2. $(2i)^4 = 2^4 \cdot i^4 = 16 \cdot 1 = 16$
3. Como $2i$ es una raíz cuarta de $16$ pero no figura en la lista, la afirmación es **falsa**.

---

# Relaciones entre conjuntos

## Relaciones de orden

### Demostrar que la relación "$x$ divide a $y$" es una relación de orden en el conjunto de los números naturales. (2024-03)

1. Para probar que la relación "$x$ divide a $y$" es una relación de orden en $\mathbb{N}$ se debe probar que es reflexiva, antisimétrica y transitiva.
2. **Reflexiva**:
   1. Se debe probar que $\forall a \in \mathbb{N}, aRa$
   2. Sea $a \in \mathbb{N}$.
   3. $a \mid a$ porque existe $k \in \mathbb{N}$ tal que $a = k \cdot a$, y ese $k$ es $1$.
   4. Como sea cual sea $a$, se cumple que $a \mid a$, todo número natural está relacionado consigo mismo y la relación es reflexiva.
3. **Antisimétrica**:
   1. Se debe probar que $\forall a, b \in \mathbb{N}, aRb \land bRa \Rightarrow a = b$.
   2. Sean $a, b \in \mathbb{N}$ tal que $a \mid b$ y $b \mid a$
   3. Como $a \mid b$, existe $k_1 \in \mathbb{N}$ tal que $b = k_1 \cdot a$
   4. Como $b \mid a$, existe $k_2 \in \mathbb{N}$ tal que $a = k_2 \cdot b$
   5. Reemplazando en la segunda ecuación: $a = k_2 \cdot (k_1 \cdot a)$
   6. Por asociatividad: $a = (k_2 \cdot k_1) \cdot a$
   7. Dividiendo por $a$ de ambos lados (se puede hacer ya que $a \neq 0$): $1 = k_2 \cdot k_1$
   8. Como $k_1$ y $k_2$ son naturales, la única forma de que dos naturales multiplicados entre sí den como resultado $1$ es que ambos sean $1$.
   9. Reemplazando en las ecuaciones originales:
      1. $b = 1 \cdot a \Rightarrow b = a$
      2. $a = 1 \cdot b \Rightarrow a = b$
   10. Como sean cuales sean $a$ y $b$ se cumple que si $a \mid b$ y $b \mid a$ entonces $a = b$, la relación es antisimétrica.
4. **Transitiva**:
   1. Se debe probar que $\forall a, b, c \in \mathbb{N}, aRb \land bRc \Rightarrow aRc$.
   2. Sean $a, b, c \in \mathbb{N}$ tal que $a \mid b$ y $b \mid c$
   3. Como $a \mid b$, existe $k_1 \in \mathbb{N}$ tal que $b = k_1 \cdot a$
   4. Como $b \mid c$, existe $k_2 \in \mathbb{N}$ tal que $c = k_2 \cdot b$
   5. Reemplazando en la segunda ecuación: $c = k_2 \cdot (k_1 \cdot a)$
   6. Por asociatividad: $c = (k_2 \cdot k_1) \cdot a$
   7. Como el producto de naturales es cerrado, podemos decir que $k_2 \cdot k_1 = k \in \mathbb{N}$
   8. Reemplazando: $c = k \cdot a$
   9. Por definición de divisibilidad: $a \mid c$
   10. Como sean cuales sean $a$, $b$ y $c$ se cumple que si $a \mid b$ y $b \mid c$ entonces $a \mid c$, la relación es transitiva.
5. Por lo tanto queda probado que la relación dada es una relación de orden.

### Qué es una relación de orden? (2026-11)

Una relación de orden es una relación binaria que es **reflexiva**, **antisimétrica** y **transitiva**. Si todo par de elementos es comparable entre sí, el orden se dice total. En caso contrario se dice parcial.
Formalmente, dado un conjunto, un elemento $a$ es comparable con otro elemento $b$ si $aRb$ o $bRa$.

## Relaciones de equivalencia

### Mostrar que la relación $R$ en el conjunto de los números complejos $\mathbb{C}$ definida por: $z_i R z_j$ si y solo si $|z_i| = |z_j|$ es una relación de equivalencia (2023-05)

1. Para probar que la relación $z_i R z_j$ si y solo si $|z_i| = |z_j|$ es una relación de equivalencia en $\mathbb{C}$ se debe probar que es reflexiva, simétrica y transitiva.
2. **Reflexiva**:
   1. Se debe probar que $\forall z \in \mathbb{C}, zRz$
   2. Sea $z = a + bi \in \mathbb{C}$
   3. Se debe probar que $|z| = |z|$
   4. Como $|z| = \sqrt{a^2 + b^2}$ con $a, b \in \mathbb{R}$ entonces $|z| \in \mathbb{R}$ y por lo tanto $|z| = |z|$ se cumple por **reflexividad** de la igualdad en $\mathbb{R}$.
   5. Por lo tanto la relación es reflexiva.
3. **Simétrica**:
   1. Se debe probar que $\forall z_1, z_2 \in \mathbb{C}, z_1 R z_2 \Rightarrow z_2 R z_1$
   2. Sean $z_1 \in \mathbb{C}$ y $z_2 \in \mathbb{C}$
   3. Se debe probar que $|z_1| = |z_2| \Rightarrow |z_2| = |z_1|$
   4. Como $|z_1| \in \mathbb{R}$ y $|z_2| \in \mathbb{R}$, si asumimos $|z_1| = |z_2|$ como hipótesis, $|z_2| = |z_1|$ se cumple por **simetría** de la igualdad en $\mathbb{R}$.
   5. Por lo tanto la relación es simétrica.
4. **Transitiva**:
   1. Se debe probar que $\forall z_1, z_2, z_3 \in \mathbb{C}, z_1 R z_2 \land z_2 R z_3 \Rightarrow z_1 R z_3$
   2. Sean $z_1 \in \mathbb{C}$, $z_2 \in \mathbb{C}$ y $z_3 \in \mathbb{C}$
   3. Se debe probar que $|z_1| = |z_2| \land |z_2| = |z_3| \Rightarrow |z_1| = |z_3|$
   4. Como $|z_1| \in \mathbb{R}$, $|z_2| \in \mathbb{R}$ y $|z_3| \in \mathbb{R}$, si asumimos $|z_1| = |z_2|$ y también $|z_2| = |z_3|$ como hipótesis, $|z_1| = |z_3|$ se cumple por **transitividad** de la igualdad en $\mathbb{R}$.
   5. Por lo tanto la relación es transitiva.
5. Por lo tanto queda probado que la relación dada es de equivalencia.

---

# Estructuras algebraicas

## Grupos

### Demostrar que todo grupo cíclico es conmutativo (2024-03)

1. Sea $(G, \ast)$ un grupo cíclico.
2. Por definición: existe un elemento $a \in G$ tal que para todo elemento $b \in G$ existe $k \in \mathbb{Z}$ tal que $b = a^k$. $a$ se denomina elemento generador y se denota $G = \langle a \rangle$
3. Sean $x, y \in G$.
4. Por definición de elemento generador, se sabe que $x = a^{k_1}$ y que $y = a^{k_2}$ con $k_1, k_2 \in \mathbb{Z}$
5. $x \ast y = a^{k_1} \ast a^{k_2} = a^{k_1 + k_2}$ (por ley de exponentes)
6. $y \ast x = a^{k_2} \ast a^{k_1} = a^{k_2 + k_1}$ (por ley de exponentes)
7. Como la suma de enteros es conmutativa, se tiene que $k_1 + k_2 = k_2 + k_1$ y por lo tanto $a^{k_1 + k_2} = a^{k_2 + k_1}$
8. De 5, 6 y 7 se deduce $x \ast y = y \ast x$ y por lo tanto $G$ es conmutativo.
9. Así, queda probado que todo grupo cíclico es conmutativo.

### Dados dos grupos $(G, \ast)$ y $(F, \diamond)$, se define la operación sobre $G \times F$ como: $(x, y) \cdot (z, t) = (x \ast z, y \diamond t)$. Demostrar que $(G \times F, \cdot)$ es un grupo (grupo producto). (2026-11)

1. Para demostrar que un conjunto acompañado de una operación es un grupo se debe probar que la operación es cerrada, que la operación es asociativa, que existe elemento neutro $e$ para dicha operación, y que todo elemento del conjunto tiene inverso respecto a la operación.
2. Por definición de producto cartesiano: $G \times F = \lbrace (a, b) \mid a \in G \land b \in F \rbrace$
3. Se tiene que para cualquier par $(x, y), (z, t) \in G \times F$ se cumple $(x, y) \cdot (z, t) = (x \ast z, y \diamond t)$
4. **Cerradura**:
   1. Sean $(x, y) \in G \times F$ y $(z, t) \in G \times F$.
   2. Como $G$ es un grupo, $\ast$ es cerrada y por lo tanto $x \ast z \in G$
   3. Como $F$ es un grupo, $\diamond$ es cerrada y por lo tanto $y \diamond t \in F$
   4. Por lo tanto $(x \ast z, y \diamond t) \in G \times F$
5. **Asociativa**:
   1. Sean $(a, b) \in G \times F$, $(c, d) \in G \times F$ y $(e, f) \in G \times F$.
   2. $((a, b) \cdot (c, d)) \cdot (e, f) = (a \ast c, b \diamond d) \cdot (e, f)$ (Por definición de $\cdot$)
   3. $(a \ast c, b \diamond d) \cdot (e, f) = ((a \ast c) \ast e, (b \diamond d) \diamond f)$ (Por definición de $\cdot$)
   4. $((a \ast c) \ast e, (b \diamond d) \diamond f) = (a \ast (c \ast e), b \diamond (d \diamond f))$ (Por asociatividad de $\ast$ y $\diamond$)
   5. $(a \ast (c \ast e), b \diamond (d \diamond f)) = (a, b) \cdot (c \ast e, d \diamond f)$ (Por definición de $\cdot$)
   6. $(a, b) \cdot (c \ast e, d \diamond f) = (a, b) \cdot ((c, d) \cdot (e, f))$ (Por definición de $\cdot$)
   7. Por lo tanto $\cdot$ es asociativa.
6. **Elemento neutro**:
   1. Sea $(a, b) \in G \times F$ y sean $e_G$ y $e_F$ los elementos neutros de $G$ y $F$ respectivamente.
   2. $(a, b) \cdot (e_G, e_F) = (a \ast e_G, b \diamond e_F) = (a, b)$ (Por definición de neutro)
   3. $(e_G, e_F) \cdot  (a, b) = (e_G \ast a, e_F \diamond b) = (a, b)$ (Por definición de neutro)
   4. Por lo tanto existe elemento neutro $(e_G, e_F)$ en $G \times F$ ya que $e_G \in G$ y $e_F \in F$.
7. **Elemento inverso**:
   1. Como $G$ y $F$ son grupos, para todo $g \in G$ y para todo $f \in F$, existen los elementos inversos $g^{-1}$ y $f^{-1}$.
   2. Sea $(a, b) \in G \times F$.
   3. $(a, b) \cdot (a^{-1}, b^{-1}) = (a \ast a^{-1}, b \diamond b^{-1}) = (e_G, e_F)$ (Por definición de inverso)
   4. $(a^{-1}, b^{-1}) \cdot (a, b) = (a^{-1} \ast a, b^{-1} \diamond b) = (e_G, e_F)$ (Por definición de inverso)
   5. Por lo tanto existe elemento inverso $(a^{-1}, b^{-1})$ en $G \times F$.
8. Por lo tanto queda probado que $G \times F$ es un grupo.

## Subgrupos

### Demostrar que las matrices simétricas $2 \times 2$ son un subgrupo de las matrices $2 \times 2$ respecto a la suma. (2026-04)

1. Sea $G_1 = (\mathbb{R}_S^{2 \times 2}, +)$ un grupo conformado por:
   1. Las matrices $2 \times 2$ simétricas, es decir que cada matriz del conjunto es igual a su matriz transpuesta.
   2. La operación de suma de matrices típica.
2. Sea $G_2 = (\mathbb{R}^{2 \times 2}, +)$ un grupo conformado por:
   1. Las matrices $2 \times 2$.
   2. La operación de suma de matrices típica.
3. Se quiere probar que $G_1$ es un subgrupo de $G_2$. Para esto se debe verificar:
   1. $G_1 \subseteq G_2$
      1. Sea $m = \begin{pmatrix} a & b \\ b & c \end{pmatrix} \in G_1$ con $a, b, c \in \mathbb{R}$. Como $m$ es $2 \times 2$ y además todos sus elementos son reales, $m \in G_2$
   2. $e \in G_1$ (con $e$ el neutro de $G_2$)
      1. El elemento neutro de $G_2$ para la suma es: $\begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}$
      2. Como existen $a, b, c \in \mathbb{R}$ tales que $a = b = c = 0$, se puede construir la matriz $\begin{pmatrix} a & b \\ b & c \end{pmatrix} = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix} \in G_1$
   3. $\forall a, b \in G_1, a + b \in G_1$
      1. Sea $m_1 = \begin{pmatrix} a_1 & b_1 \\ b_1 & c_1 \end{pmatrix} \in G_1$.
      2. Sea $m_2 = \begin{pmatrix} a_2 & b_2 \\ b_2 & c_2 \end{pmatrix} \in G_1$.
      3. $m_1 + m_2 = \begin{pmatrix} a_1 & b_1 \\ b_1 & c_1 \end{pmatrix} + \begin{pmatrix} a_2 & b_2 \\ b_2 & c_2 \end{pmatrix} = \begin{pmatrix} a_1 + a_2 & b_1 + b_2 \\ b_1 + b_2 & c_1 + c_2 \end{pmatrix}$
      4. Sean $a_3 = a_1 + a_2$, $b_3 = b_1 + b_2$, $c_3 = c_1 + c_2$.
      5. Como la suma es cerrada en los reales, $a_3, b_3, c_3 \in \mathbb{R}$ y por lo tanto $\begin{pmatrix} a_1 + a_2 & b_1 + b_2 \\ b_1 + b_2 & c_1 + c_2 \end{pmatrix} = \begin{pmatrix} a_3 & b_3 \\ b_3 & c_3 \end{pmatrix} \in G_1$
   4. $\forall a \in G_1, a^{-1} \in G_1$
      1. Sea $m = \begin{pmatrix} a & b \\ b & c \end{pmatrix} \in G_1$.
      2. Sea $m^{-1} = \begin{pmatrix} -a & -b \\ -b & -c \end{pmatrix}$
      3. Como $-a, -b, -c \in \mathbb{R}$, $m^{-1} \in G_1$
      4. Además: $m + m^{-1} = \begin{pmatrix} a & b \\ b & c \end{pmatrix} + \begin{pmatrix} -a & -b \\ -b & -c \end{pmatrix} = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix} = e \in G_1$.
4. Por lo tanto queda probado que el grupo de las matrices simétricas $2 \times 2$ con la suma es un subgrupo de las matrices $2 \times 2$ con la suma.

### Probar que $A_1 = \lbrace \overline{0}, \overline{4}, \overline{8} \rbrace$ y $A_2 = \lbrace \overline{0}, \overline{3}, \overline{6}, \overline{9} \rbrace$ son subgrupos de $Z_{12}$. Mostrar que cada elemento de $Z_{12}$ se puede expresar como suma de elementos de $A_1$ y $A_2$. (2026-12)

---

# Aritmética modular

## Congruencias

### Demostrar que un entero $a$ es congruente $\mod m$ con el resto de su división por $m$ (2026-04)

1. Recordando definiciones, con $a, b, c \in \mathbb{Z}$:
   1. $a \equiv_m b \Leftrightarrow m \mid (a - b)$
   2. $a \mid b \Leftrightarrow b = a \cdot c$
2. Sean $a, m, r, q \in \mathbb{Z}$
3. Se quiere probar $a \equiv_m r$
4. Sabemos que dado cualquier entero $a$ se cumple que: $a = mq + r$ con $0 \leq r < |m|$
5. Reescribiendo la expresión: $a - r = mq$
6. Como $q \in \mathbb{Z}$ y $a - r = mq$, por definición de divisibilidad: $m \mid (a - r)$
7. Por definición de congruencia: $a \equiv_m r$

### Demostrar que dos números son congruentes modulo $m$ sí y solo si sus restos en la división por $m$ son iguales. (2025-10)

1. Recordando definiciones, con $a, b, c \in \mathbb{Z}$:
   1. $a \equiv_m b \Leftrightarrow m \mid (a - b)$
   2. $a \mid b \Leftrightarrow b = a \cdot c$
2. Sean $a, b, m, r, q \in \mathbb{Z}$
3. Se quiere probar $a \equiv_m b \Leftrightarrow r_1 = r_2$ donde $r_1, r_2$ son los restos de $a$ y $b$ respectivamente en la división por $m$.
4. Como tenemos un bicondicional, debemos probar ambas direcciones:
   1. $a \equiv_m b \Rightarrow r_1 = r_2$:
      1. Sea $a \equiv_m b$
      2. Por definición de congruencia: $m \mid (a - b)$
      3. Por definición de divisibilidad: $(a - b) = mc$
      4. $a = mq + r_1$ con $0 \leq r_1 < |m|$
      5. $b = mn + r_2$ con $0 \leq r_2 < |m|$
      6. Sustituyendo: $(mq + r_1) - (mn + r_2) = mc$
      7. $mq + r_1 - mn - r_2 = mc$
      8. $r_1 - r_2 = mc - mq + mn$
      9. $r_1 - r_2 = m(c - q + n)$
      10. Llamemos $k$ al entero $c - q + n$
      11. $r_1 - r_2 = mk$
      12. Por definición de divisibilidad: $m \mid (r_1 - r_2)$
      13. Sabemos que $0 \leq r_1 < |m|$ y $0 \leq r_2 < |m|$
      14. Como ambos restos están entre $0$ y $|m| - 1$, necesariamente se cumple que $-|m| < r_1 - r_2 < |m|$
      15. Sustituyendo: $-|m| < mk < |m|$
      16. Como $m \neq 0$ y $k \in \mathbb{Z}$, $k$ debe ser necesariamente $0$. Si $k > 0$, seria imposible que $mk < |m|$. Si $k < 0$, seria imposible que $-|m| < mk$.
      17. Como $k = 0$, reemplazamos: $r_1 - r_2 = m(0) \Rightarrow r_1 - r_2 = 0 \Rightarrow r_1 = r_2$
   2. $r_1 = r_2 \Rightarrow a \equiv_m b$:
      1. $a = mq + r_1$ con $0 \leq r_1 < |m|$
      2. $b = mn + r_2$ con $0 \leq r_2 < |m|$
      3. Asumimos por hipótesis $r_1 = r_2 = r$
      4. $r = a - mq$ y además $r = b - mn$
      5. Reemplazando: $a - mq = b - mn$
      6. Trabajando la expresión: $a - b = mq - mn \Rightarrow a - b = m(q - n)$
      7. Sea $c = q - n$. Como la resta es cerrada en los enteros, se cumple $c \in \mathbb{Z}$
      8. $a - b = mc$
      9. Como $c \in \mathbb{Z}$, por definición de divisibilidad: $m \mid (a - b)$
      10. Por definición de congruencia: $a \equiv_m b$
5. Así, queda probado que $a \equiv_m b \Leftrightarrow r_1 = r_2$ donde $r_1, r_2$ son los restos de $a$ y $b$ respectivamente en la división por $m$.

### Qué es una congruencia? (2026-11)

Dados $m$, $a$ y $b$ enteros con $m \neq 0$, se dice que $a$ es **congruente** con $b$ módulo $m$ si $m$ divide a $a - b$, o, equivalentemente, si el resto de la división de $a$ por $m$ es igual al resto de la división de $b$ por $m$. Que $a$ sea congruente con $b$ módulo $m$ se denota $a \equiv_m b$.

Formalmente, la relación de congruencia se define como: $\equiv_m = \lbrace (a, b) \in \mathbb{Z} \times \mathbb{Z} : m \mid (a - b) \rbrace$

Una congruencia es una relación de equivalencia: reflexiva, simétrica y transitiva.

## Clase de los enteros módulo $m$

### Construir las tablas para la suma y producto en $Z_6$ y decidir si existen elementos que no tengan opuesto y/o inverso (en caso de existir mencionar cuales son y justificar) (2023-05)

1. $Z_6$ representa al conjunto de todos los números enteros módulo $6$, es decir, el conjunto de todos los restos posibles en la división de un número entero por $6$. Por lo tanto, $Z_6 = \lbrace \overline{0}, \overline{1}, \overline{2}, \overline{3}, \overline{4}, \overline{5} \rbrace$.
2. Tabla para la suma en $Z_6$:

   | $+$            | $\overline{0}$ | $\overline{1}$ | $\overline{2}$ | $\overline{3}$ | $\overline{4}$ | $\overline{5}$ |
   | -------------- | -------------- | -------------- | -------------- | -------------- | -------------- | -------------- |
   | $\overline{0}$ | $\overline{0}$ | $\overline{1}$ | $\overline{2}$ | $\overline{3}$ | $\overline{4}$ | $\overline{5}$ |
   | $\overline{1}$ | $\overline{1}$ | $\overline{2}$ | $\overline{3}$ | $\overline{4}$ | $\overline{5}$ | $\overline{0}$ |
   | $\overline{2}$ | $\overline{2}$ | $\overline{3}$ | $\overline{4}$ | $\overline{5}$ | $\overline{0}$ | $\overline{1}$ |
   | $\overline{3}$ | $\overline{3}$ | $\overline{4}$ | $\overline{5}$ | $\overline{0}$ | $\overline{1}$ | $\overline{2}$ |
   | $\overline{4}$ | $\overline{4}$ | $\overline{5}$ | $\overline{0}$ | $\overline{1}$ | $\overline{2}$ | $\overline{3}$ |
   | $\overline{5}$ | $\overline{5}$ | $\overline{0}$ | $\overline{1}$ | $\overline{2}$ | $\overline{3}$ | $\overline{4}$ |
   1. El elemento **opuesto** es tal que $a + (-a) = e$ siendo $e$ el elemento neutro tal que $a + e = e + a = a$
   2. Sabemos que $e = \overline{0}$.
   3. Todos los elementos tienen opuesto porque para cada $\overline{x}$ en $Z_6$, todos tienen a otro elemento (o a sí mismo) tal que al sumarse entre sí se tiene como resultado el elemento neutro $e = \overline{0}$.
   4. El opuesto de $\overline{0}$ es $\overline{0}$
   5. El opuesto de $\overline{1}$ es $\overline{5}$
   6. El opuesto de $\overline{2}$ es $\overline{4}$
   7. El opuesto de $\overline{3}$ es $\overline{3}$
   8. El opuesto de $\overline{4}$ es $\overline{2}$
   9. El opuesto de $\overline{5}$ es $\overline{1}$

3. Tabla para el producto en $Z_6$:

   | $\cdot$        | $\overline{0}$ | $\overline{1}$ | $\overline{2}$ | $\overline{3}$ | $\overline{4}$ | $\overline{5}$ |
   | -------------- | -------------- | -------------- | -------------- | -------------- | -------------- | -------------- |
   | $\overline{0}$ | $\overline{0}$ | $\overline{0}$ | $\overline{0}$ | $\overline{0}$ | $\overline{0}$ | $\overline{0}$ |
   | $\overline{1}$ | $\overline{0}$ | $\overline{1}$ | $\overline{2}$ | $\overline{3}$ | $\overline{4}$ | $\overline{5}$ |
   | $\overline{2}$ | $\overline{0}$ | $\overline{2}$ | $\overline{4}$ | $\overline{0}$ | $\overline{2}$ | $\overline{4}$ |
   | $\overline{3}$ | $\overline{0}$ | $\overline{3}$ | $\overline{0}$ | $\overline{3}$ | $\overline{0}$ | $\overline{3}$ |
   | $\overline{4}$ | $\overline{0}$ | $\overline{4}$ | $\overline{2}$ | $\overline{0}$ | $\overline{4}$ | $\overline{2}$ |
   | $\overline{5}$ | $\overline{0}$ | $\overline{5}$ | $\overline{4}$ | $\overline{3}$ | $\overline{2}$ | $\overline{1}$ |
   1. El elemento **inverso** es tal que $a \cdot a^{-1} = a^{-1} \cdot a = e$ siendo $e$ el elemento neutro tal que $a \cdot e = e \cdot a = a$
   2. Sabemos que $e = \overline{1}$.
   3. No todos los elementos tienen inverso:
   4. $\overline{0}$ no tiene inverso porque nunca ocurre que $\overline{0} \cdot \overline{x} = e = \overline{1}$
   5. $\overline{1}$ sí tiene inverso, sí mismo, porque $\overline{1} \cdot \overline{1} = e = \overline{1}$
   6. $\overline{2}$ no tiene inverso porque nunca ocurre que $\overline{2} \cdot \overline{x} = e = \overline{1}$
   7. $\overline{3}$ no tiene inverso porque nunca ocurre que $\overline{3} \cdot \overline{x} = e = \overline{1}$
   8. $\overline{4}$ no tiene inverso porque nunca ocurre que $\overline{4} \cdot \overline{x} = e = \overline{1}$
   9. $\overline{5}$ sí tiene inverso, sí mismo, porque $\overline{5} \cdot \overline{5} = e = \overline{1}$

En conclusión:

1. Todos los elementos de $Z_6$ tienen opuesto.
2. $\overline{1}$ y $\overline{5}$ tienen inverso.
3. $\overline{0}$, $\overline{2}$, $\overline{3}$, $\overline{4}$ no tienen inverso.

---

# Morfismos

## Propiedades

### Sea $(G_1, \ast)$ un grupo y $(G_2, \circ)$ otro grupo. Sea $f: G_1 \to G_2$ un morfismo. Probar: (2025-12)

#### $f(e_1) = e_2$, donde $e_1$ es el elemento neutro de $G_1$ y $e_2$ es el elemento neutro de $G_2$

1. Sea $f : G_1 \to G_2$ un morfismo.
2. Por definición, $\forall a, b \in G_1, f(a \ast b) = f(a) \circ f(b)$
3. Sea $e_1$ el elemento neutro de $G_1$.
4. Por definición de morfismo: $f(e_1 \ast e_1) = f(e_1) \circ f(e_1)$
5. Por definición, $\forall a \in G_1, a \ast e_1 = e_1 \ast a = a$.
6. Reemplazando: $f(e_1) = f(e_1) \circ f(e_1)$
7. Como $G_2$ es un grupo, todos sus elementos tienen inverso. En particular, $f(e_1) \in G_2$ tiene inverso $f(e_1)^{-1}$.
8. Agregamos este inverso de ambos lados de la igualdad: $f(e_1)^{-1} \circ f(e_1) = f(e_1)^{-1} \circ (f(e_1) \circ f(e_1))$
9. Por asociatividad del operador $\circ$ de $G_2$: $f(e_1)^{-1} \circ f(e_1) = (f(e_1)^{-1} \circ f(e_1)) \circ f(e_1)$
10. Como para todo elemento $a \in G_2$ se cumple que $a \circ a^{-1} = a^{-1} \circ a = e_2$, podemos simplificar la expresión: $e_2 = e_2 \circ f(e_1)$
11. Por definición de elemento neutro: $e_2 = f(e_1)$
12. Reordenando la igualdad: $f(e_1) = e_2$

#### $f(a^{-1}) = f(a)^{-1}$

1. Sea $f : G_1 \to G_2$ un morfismo.
2. Por definición, $\forall a, b \in G_1, f(a \ast b) = f(a) \circ f(b)$
3. Sea $a \in G_1$ y sea $a^{-1}$ el inverso de $a$ tal que $a \ast a^{-1} = a^{-1} \ast a = e_1$
4. Por definición de morfismo: $f(a \ast a^{-1}) = f(a) \circ f(a^{-1})$
5. Por definición de elemento inverso: $f(e_1) = f(a) \circ f(a^{-1})$
6. Por lo probado en el ejercicio anterior: $e_2 = f(a) \circ f(a^{-1})$
7. Agregamos $f(a)^{-1}$ de ambos lados de la igualdad: $f(a)^{-1} \circ e_2 = f(a)^{-1} \circ (f(a) \circ f(a^{-1}))$
8. Por definición de elemento neutro simplificamos: $f(a)^{-1} = f(a)^{-1} \circ (f(a) \circ f(a^{-1}))$
9. Por asociatividad reordenamos: $f(a)^{-1} = (f(a)^{-1} \circ f(a)) \circ f(a^{-1})$
10. Por definición de elemento inverso simplificamos: $f(a)^{-1} = e_2 \circ f(a^{-1})$
11. Por definición de elemento neutro simplificamos: $f(a)^{-1} = f(a^{-1})$
12. Reordenando la igualdad: $f(a^{-1}) = f(a)^{-1}$

---

# Álgebra lineal

## Espacios Vectoriales

### Demostrar que si $S = \lbrace v_1, v_2, \ldots, v_n \rbrace$ son vectores del espacio vectorial $V$, entonces el conjunto de todas las combinaciones lineales de $v_1, v_2, \ldots, v_n$ denotado $gen(S) = \langle v_1, v_2, \ldots, v_n \rangle$ es un subespacio de $V$ (2026-04)

1. Sea $V$ un espacio vectorial tal que posee el conjunto de vectores $S = \lbrace v_1, v_2, \ldots, v_n \rbrace$.
2. Sea $gen(S) = \langle v_1, v_2, \ldots, v_n \rangle$ el conjunto de todas las combinaciones lineales de $v_1, v_2, \ldots, v_n$.
3. Queremos probar que $gen(S)$ es un subespacio de $V$, para lo cual debemos probar cuatro cosas:
   1. $gen(S) \neq \emptyset$
      1. Existe la combinación lineal $0 v_1 + \ldots + 0 v_n$ tal que el resultado es $0_V$.
      2. Como $0_V \in gen(S) \Rightarrow gen(S) \neq \emptyset$
   2. $gen(S) \subseteq V$
      1. Como todo elemento de $gen(S)$ tiene la forma $c_1 v_1 + \ldots + c_n v_n$ y tanto el producto por escalar como la suma son cerrados en $V$, ocurre que $c_1 v_1 + \ldots + c_n v_n = w \in V$
      2. Por lo tanto todo elemento de $gen(S)$ está en $V$ y por ende $gen(S) \subseteq V$.
   3. $\forall u, v \in gen(S), u + v \in gen(S)$
      1. Sean $u, v \in gen(S)$
      2. Por definición de $gen(S)$: $u = a_1 v_1 + \ldots + a_n v_n$
      3. Por definición de $gen(S)$: $v = b_1 v_1 + \ldots + b_n v_n$
      4. $u + v = (a_1 v_1 + \ldots + a_n v_n) + (b_1 v_1 + \ldots + b_n v_n) = (a_1 v_1 + b_1 v_1 + \ldots + a_n v_n + b_n v_n)$
      5. Por asociatividad de la suma: $((a_1 v_1 + b_1 v_1) + \ldots + (a_n v_n + b_n v_n))$
      6. Por distributiva respecto de la suma de escalares: $(v_1(a_1 + b_1) + \ldots + v_n(a_n + b_n))$
      7. Reordenando: $((a_1 + b_1)v_1 + \ldots + (a_n + b_n)v_n)$
      8. Como la suma de escalares $a_i + b_i$ es otro escalar real, ocurre que $c_i = a_i + b_i \in \mathbb{R}$ y la expresión es una combinación lineal: $(c_1 v_1 + \ldots + c_n v_n)$
      9. La combinación lineal hallada pertenece a $gen(S)$ por definición.
   4. $\forall v \in gen(S), \forall \alpha \in \mathbb{R}, \alpha v \in gen(S)$
      1. Sea $v \in gen(S)$ y sea $\alpha \in \mathbb{R}$.
      2. Por definición de $gen(S)$: $v = a_1 v_1 + \ldots + a_n v_n$
      3. $\alpha v = \alpha (a_1 v_1 + \ldots + a_n v_n)$
      4. Por distributiva del producto por escalar: $(\alpha (a_1 v_1) + \ldots + \alpha (a_n v_n))$
      5. Por asociatividad: $((\alpha a_1) v_1 + \ldots + (\alpha a_n) v_n)$
      6. Como el producto de dos escalares reales es otro escalar real, ocurre que $c_i = \alpha a_i \in \mathbb{R}$ y se puede reescribir la expresión: $(c_1 v_1 + \ldots + c_n v_n)$
      7. La expresión es una combinación lineal y por lo tanto pertenece a $gen(S)$.
4. Así, queda probado que $gen(S)$ es un subespacio de $V$.

### Dados los siguientes conjuntos, definir si son subespacios vectoriales. Si lo son, dar base de los mismos. (2025-10)

Dado un espacio vectorial $V$, un conjunto $S$ es un subespacio de $V$ si:

1. $S \neq \emptyset$
2. $S \subseteq V$
3. $S$ es un espacio vectorial. Como $S \subseteq V$, seis de las ocho propiedades se "heredan" de $V$, y basta con verificar solo dos:
   1. $\forall u, v \in S, u + v \in S$
   2. $\forall v \in S, \forall \alpha \in K, \alpha v \in S$

#### $S = \lbrace (x, y, z) \mid x \leq z \rbrace$

1. Se cumple $S \neq \emptyset$ porque por ejemplo $u = (0, 0, 3) \in S$ ya que $0 \leq 3$
2. Claramente $S \subseteq \mathbb{R}^3$
3. Se cumple $\forall u, v \in S, u + v \in S$?
   1. Sean $u = (a, b, c) \in S$ y $v = (d, e, f) \in S$
   2. Como $u \in S$, se sabe que $a \leq c$
   3. Como $v \in S$, se sabe que $d \leq f$
   4. Sumando $d$ de ambos lados a la primer desigualdad obtenida: $a + d \leq c + d$
   5. Sumando $c$ de ambos lados a la segunda desigualdad obtenida: $c + d \leq c + f$
   6. Por transitividad de $\leq$ en $\mathbb{R}$: $a + d \leq c + f$
   7. $u + v = (a, b, c) + (d, e, f) = (a + d, b + e, c + f)$
   8. Como se sabe que $a + d \leq c + f$, por definición $u + v \in S$
4. Se cumple $\forall v \in S, \forall \alpha \in \mathbb{R}, \alpha v \in S$?
   1. Sea $\alpha = -1$ y sea $u = (0, 0, 1)$
   2. $u \in S$ porque $0 \leq 1$ se cumple.
   3. $\alpha u = -1(0, 0, 1) = (0, 0, -1)$
   4. Sin embargo, como $0 \nleq -1$, $\alpha u \notin S$
5. Como el producto por escalar no es cerrado en $S$, éste no es un subespacio vectorial de $\mathbb{R}^3$.

#### $S = \lbrace (x, y) \mid x + y = 1 \rbrace$

1. Se cumple $S \neq \emptyset$ porque por ejemplo $u = (1, 0) \in S$ ya que $1 + 0 = 1$
2. Claramente $S \subseteq \mathbb{R}^2$
3. Se cumple $\forall u, v \in S, u + v \in S$?
   1. Sea $u = (0, 1)$ y $v = (1, 0)$
   2. $u \in S$ porque $0 + 1 = 1$ y $v \in S$ porque $1 + 0 = 1$
   3. $u + v = (0, 1) + (1, 0) = (1, 1)$
   4. Se tiene que $x = 1, y = 1$, pero $x + y = 2 \neq 1$
   5. Por lo tanto $u + v \notin S$ y la suma no es cerrada en $S$.
4. Como $S$ no cumple la condición de clausura de la suma, se sigue que $S$ no es un espacio vectorial, y por lo tanto no puede ser un subespacio vectorial.

### Decidir si los siguientes conjuntos son subespacios. En caso afirmativo hallar una base. Justificar: (2016-04)

Dado un espacio vectorial $V$, un conjunto $S$ es un subespacio de $V$ si:

1. $S \neq \emptyset$
2. $S \subseteq V$
3. $S$ es un espacio vectorial. Como $S \subseteq V$, seis de las ocho propiedades se "heredan" de $V$, y basta con verificar solo dos:
   1. $\forall u, v \in S, u + v \in S$
   2. $\forall v \in S, \forall \alpha \in K, \alpha v \in S$

#### $S = \lbrace (x, y, z) \in \mathbb{R}^3 \mid z = x + y \rbrace$

1. $S \neq \emptyset$ porque $(0, 0, 0) \in S$ ya que $0 = 0 + 0$ se cumple.
2. $S \subseteq \mathbb{R}^3$ porque $S$ contiene ternas de números reales.
3. Clausura de la suma:
   1. Sea $(x_1, y_1, z_1) \in S$ y $(x_2, y_2, z_2) \in S$
   2. $(x_1, y_1, z_1) + (x_2, y_2, z_2) = (x_1 + x_2, y_1 + y_2, z_1 + z_2)$
   3. Como $z = x + y$: $z_1 = x_1 + y_1$ y $z_2 = x_2 + y_2$
   4. Sustituyendo: $(x_1 + x_2, y_1 + y_2, (x_1 + y_1) + (x_2 + y_2))$
   5. Por propiedad asociativa y conmutativa de la suma: $(x_1 + x_2, y_1 + y_2, (x_1 + x_2) + (y_1 + y_2)) \in S$ porque la tercera componente es igual a la primera más la segunda.
   6. La propiedad se satisface.
4. Clausura del producto por escalar:
   1. Sea $v = (x, y, z) \in S$ y sea $\alpha \in \mathbb{R}$
   2. $\alpha v = \alpha (x, y, z) = (\alpha x, \alpha y, \alpha z)$
   3. Como $z = x + y$: $(\alpha x, \alpha y, \alpha (x + y))$
   4. Por propiedad distributiva del producto por escalar: $(\alpha x, \alpha y, \alpha x + \alpha y)$
   5. Como el producto en los reales es cerrado, podemos decir que:
      1. $\alpha x = a \in \mathbb{R}$
      2. $\alpha y = b \in \mathbb{R}$
   6. Sustituyendo: $(a, b, a + b) \in S$ porque la tercera componente es igual a la primera más la segunda.
   7. La propiedad se satisface.
5. Por lo tanto queda probado que $S$ es un subespacio de $V$.

#### $S = \lbrace (4, y) \mid y \in \mathbb{R} \rbrace$

1. $S \neq \emptyset$ porque $(4, 0) \in S$ ya que $0 \in \mathbb{R}$
2. $S \subseteq \mathbb{R}^2$ porque todos los elementos de $S$ son pares ordenados de números reales.
3. La clausura del producto por escalar no se cumple:
   1. Sea $v = (4, 0) \in S$ y sea $\alpha = 0$
   2. $\alpha v = 0 (4, 0) = (0, 0) \notin S$ porque la primera coordenada debe ser $4$ para que el vector pertenezca a $S$.
4. Por lo tanto $S$ no es un subespacio de $\mathbb{R}^2$.

### Decidir si los siguientes conjuntos son subespacios. Justificar: (2015-09)

Dado un espacio vectorial $V$, un conjunto $S$ es un subespacio de $V$ si:

1. $S \neq \emptyset$
2. $S \subseteq V$
3. $S$ es un espacio vectorial. Como $S \subseteq V$, seis de las ocho propiedades se "heredan" de $V$, y basta con verificar solo dos:
   1. $\forall u, v \in S, u + v \in S$
   2. $\forall v \in S, \forall \alpha \in K, \alpha v \in S$

#### $S = \lbrace \begin{bmatrix} a & b \\ a & c \end{bmatrix} \mid a, b, c \in \mathbb{R} \rbrace$

1. $S \neq \emptyset$ porque $v = \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix} \in S$ ya que $0 \in \mathbb{R}$.
2. $S \subseteq \mathbb{R}^{2 \times 2}$ porque los elementos de $S$ son matrices $2 \times 2$ y $a, b, c \in \mathbb{R}$
3. Clausura de la suma:
   1. Sea $u = \begin{bmatrix} a_1 & b_1 \\ a_1 & c_1 \end{bmatrix} \in S$ y $v = \begin{bmatrix} a_2 & b_2 \\ a_2 & c_2 \end{bmatrix} \in S$
   2. $u + v = \begin{bmatrix} a_1 & b_1 \\ a_1 & c_1 \end{bmatrix} + \begin{bmatrix} a_2 & b_2 \\ a_2 & c_2 \end{bmatrix} = \begin{bmatrix} a_1 + a_2 & b_1 + b_2 \\ a_1 +a_2 & c_1 + c_2 \end{bmatrix}$
   3. Como la suma de números reales es cerrada, podemos decir que:
      1. $a_1 + a_2 = a \in \mathbb{R}$
      2. $b_1 + b_2 = b \in \mathbb{R}$
      3. $c_1 + c_2 = c \in \mathbb{R}$
   4. Sustituyendo: $u + v = \begin{bmatrix} a & b \\ a & c \end{bmatrix} \in S$
   5. La propiedad se satisface.
4. Clausura del producto por escalar:
   1. Sea $v = \begin{bmatrix} a & b \\ a & c \end{bmatrix} \in S$ y sea $\alpha \in \mathbb{R}$
   2. $\alpha v = \alpha \begin{bmatrix} a & b \\ a & c \end{bmatrix} = \begin{bmatrix} \alpha a & \alpha b \\ \alpha a & \alpha c \end{bmatrix}$
   3. Como el producto de números reales es cerrado, podemos decir que:
      1. $\alpha a = x \in \mathbb{R}$
      2. $\alpha b = y \in \mathbb{R}$
      3. $\alpha c = z \in \mathbb{R}$
   4. Sustituyendo: $\alpha v = \begin{bmatrix} x & y \\ x & z \end{bmatrix} \in S$
   5. La propiedad se satisface.
5. Por lo tanto queda probado que $S$ es un subespacio de $V$.

#### $S = \lbrace (1, y) \mid y \in \mathbb{R} \rbrace$

1. $S \neq \emptyset$ porque $v = (1, 0) \in S$ ya que $0 \in \mathbb{R}$.
2. $S \subseteq \mathbb{R}^2$ porque todos los elementos de $S$ son pares ordenados de números reales.
3. La clausura del producto por escalar no se cumple:
   1. Sea $v = (1, 0) \in S$ y sea $\alpha = 0$
   2. $\alpha v = 0 (1, 0) = (0, 0) \notin S$ porque la primera coordenada debe ser $1$ para que el vector pertenezca a $S$.
4. Por lo tanto $S$ no es un subespacio de $\mathbb{R}^2$.

### Definir base (2025-10)

Dado un espacio vectorial $V$, una base de $V$ es un conjunto de vectores $S = \lbrace v_1, v_2, \ldots, v_n \rbrace$ tal que dichos vectores:

1. Son linealmente independientes, es decir que ninguno puede ser escrito como combinación lineal de uno o más de los otros, o equivalentemente $c_1 v_1 + c_2 v_2 + \ldots + c_n v_n = 0$ solo si todos los coeficientes $c_i$ son nulos.
2. Generan todo el espacio vectorial, es decir $gen(S) = V$, donde $gen(S)$ es el conjunto de todas las combinaciones lineales posibles de vectores de $S$.

### Sea $S = \lbrace (a, b, c), (d, e, f), (g, h, i), (j, k, l) \rbrace$. Son los vectores linealmente independientes? Generan $\mathbb{R}^3$? Es una base de $\mathbb{R}^3$? (2026-12)

1. $Dim(\mathbb{R}^3) = 3$
2. Por teorema se sabe que todo conjunto de $m$ vectores de $\mathbb{R}^n$ es L.D si $m > n$.
3. Tenemos $m = 4$, por lo tanto $S$ es L.D.
4. Como $S$ es L.D, puede o no generar $\mathbb{R}^3$ según quienes sean los escalares de los vectores.
5. Como toda base debe generar todo el espacio y además ser L.I, $S$ no es una base, ya que no es L.I.

### Analizar si el siguiente conjunto es base de $\mathbb{R}^3$: $\lbrace (0, 2, -1); (1, 1, 1); (1, 3, 0) \rbrace$ (2015-09)

1. Para que un conjunto sea base de un espacio vectorial, sus elementos deben ser linealmente independientes y además el conjunto debe generar a todos los vectores posibles de dicho espacio.
2. Viendo el conjunto dado, se puede ver fácilmente que el tercer vector es el resultado de sumar el primero con el segundo: $(0, 2, -1) + (1, 1, 1) = (1, 3, 0)$. Construimos un contraejemplo para probar que los vectores no son linealmente independientes:
   1. Sea $c_1 = 1, c_2 = 1, c_3 = -1$
   2. $c_1(0, 2, -1) + c_2(1, 1, 1) + c_3(1, 3, 0)$
   3. $1(0, 2, -1) + 1(1, 1, 1) + (-1)(1, 3, 0)$
   4. $(0, 2, -1) + (1, 1, 1) + (-1, -3, 0)$
   5. $(0 + 1 - 1, 2 + 1 - 3, -1 + 1 + 0) = (0, 0, 0)$
3. Como se ha encontrado una combinación lineal que da como resultado el vector nulo siendo que no todos los escalares son nulos, los vectores no son linealmente independientes.
4. Como el conjunto presenta vectores linealmente dependientes, no se cumple una de las dos condiciones obligatorias de la definición de base y por ende el conjunto no puede ser una base de $\mathbb{R}^3$.

### Analizar si el siguiente conjunto es base de $\mathbb{R}^3$: $\lbrace (0, 1, -1); (1, -1, 1); (-1, 1, 0) \rbrace$ (2016-04)

1. Para que un conjunto sea base de un espacio vectorial, sus elementos deben ser linealmente independientes y además el conjunto debe generar a todos los vectores posibles de dicho espacio.
2. Probando independencia lineal:
   1. Para que un conjunto de vectores sea linealmente independiente debe ocurrir que la única forma de que la suma de los vectores multiplicados por escalares de como resultado $0$ sea que todos los escalares sean $0$.
   2. $c_1(0, 1, -1) + c_2(1, -1, 1) + c_3(-1, 1, 0) = 0$
   3. $(0, c_1, -c_1) + (c_2, -c_2, c_2) + (-c_3, c_3, 0) = 0$
   4. $(c_2 - c_3, c_1 - c_2 + c_3, -c_1 + c_2) = 0$
   5. $\begin{cases} c_2 - c_3 & = 0 \\ c_1 - c_2 + c_3 & = 0 \\ -c_1 + c_2 & = 0 \end{cases}$
   6. $-c_1 + c_2 = 0 \Rightarrow c_1 = c_2$
   7. $c_1 - c_2 + c_3 = 0 \Rightarrow c_2 - c_2 + c_3 = 0 \Rightarrow c_3 = 0$
   8. $c_2 - c_3 = 0 \Rightarrow c_2 - 0 = 0 \Rightarrow c_2 = 0$
   9. Finalmente, como sabemos que $c_2 = c_1$ y $c_2 = 0$, $c_1 = 0$
   10. Como todos los escalares son $0$, los vectores son linealmente independientes.
3. Probando que los vectores generan a todo el espacio vectorial $\mathbb{R}^3$:
   1. Sea $(x, y, z) \in \mathbb{R}^3$.
   2. $(x, y, z) = (c_2 - c_3, c_1 - c_2 + c_3, -c_1 + c_2)$
   3. $\begin{cases} x = c_2 - c_3 \\ y = c_1 - c_2 + c_3 \\ z = -c_1 + c_2 \end{cases}$
   4. Sumar las tres ecuaciones: $x + y + z = (c_2 - c_3) + (c_1 - c_2 + c_3) + (-c_1 + c_2) = c_2$
   5. Sustituyendo:
      1. $c_2 = x + y + z$
      2. $c_1 = c_2 - z \Rightarrow c_1 = x + y + z - z \Rightarrow c_1 = x + y$
      3. $c_3 = c_2 - x \Rightarrow c_3 = x + y + z - x \Rightarrow c_3 = y + z$
   6. Verificar en la segunda ecuación:
      1. $c_1 - c_2 + c_3 \Rightarrow (x + y) - (x + y + z) + (y + z) = y$
   7. Finalmente se tiene:
      1. $c_1 = x + y$
      2. $c_2 = x + y + z$
      3. $c_3 = y + z$
   8. Como existen escalares $c_1, c_2, c_3$ tales que cualquier vector de $\mathbb{R}^3$ puede ser generado a partir de una combinación lineal de los vectores del conjunto dado, éste conjunto genera todo $\mathbb{R}^3$.
4. Como ambas condiciones se cumplen, el conjunto dado es efectivamente una base de $\mathbb{R}^3$.

## Transformaciones Lineales

### Probar que una transformación lineal inyectiva mantiene la independencia lineal. (2025-12)

1. Recordatorio: Una función $f$ se considera inyectiva si $f(a) = f(b) \Rightarrow a = b \quad \forall a, b \in D(f)$. Es decir, no puede ocurrir que dos elementos distintos del dominio tengan la misma imagen en el codominio.
2. Sea $L : V \to W$ una transformación lineal inyectiva entre un espacio vectorial $V$ y otro espacio vectorial $W$. Si $\lbrace v_1, v_2, \ldots, v_n \rbrace$ es linealmente independiente en $V$, entonces $\lbrace L(v_1), L(v_2), \ldots, L(v_n) \rbrace$ es linealmente independiente en $W$.
3. Como $L$ es una TL, se cumple:
   1. $\forall u, v \in V, L(u + v) = L(u) + L(v)$
   2. $\forall v \in V, \forall \alpha \in \mathbb{R}, L(\alpha v) = \alpha (L(v))$
   3. Además, como es inyectiva, se cumple que $L(u) = L(v) \Rightarrow u = v$
4. Definición de independencia lineal: un conjunto de vectores $v_1, v_2, \ldots, v_n$ es linealmente independiente si la única forma de que $c_1 v_1 + c_2 v_2 + \ldots + c_n v_n = 0$ es que todos los coeficientes sean nulos, donde $0$ es el vector nulo del espacio que se esté usando.
5. Sean $c_1, c_2, \ldots, c_n \in \mathbb{R}$ tales que $c_1 L(v_1) + c_2 L(v_2) + \ldots + c_n L(v_n) = 0_W$
6. Por 4.2 se tiene: $L(c_1 v_1) + L(c_2 v_2) + \ldots + L(c_n v_n) = 0_W$
7. Por 4.1 se tiene: $L(c_1 v_1 + c_2 v_2 + \ldots + c_n v_n) = 0_W$
8. Se puede ver que $L(0_V) = L(0 \cdot 0_V) = 0 \cdot L(0_V) = 0_W$
9. Reemplazando: $L(c_1 v_1 + c_2 v_2 + \ldots + c_n v_n) = L(0_V)$
10. Como $L$ es inyectiva, $L(u) = L(v)$ implica $u = v$, por lo tanto tenemos que $c_1 v_1 + c_2 v_2 + \ldots + c_n v_n = 0_V$
11. Por 3. sabemos que $\lbrace v_1, v_2, \ldots, v_n \rbrace$ son linealmente independientes y por lo tanto la única manera de que $c_1 v_1 + c_2 v_2 + \ldots + c_n v_n = 0_V$ se cumpla es que $c_1 = c_2 = \ldots = c_n = 0$
12. La única combinación lineal de $L(v_1), L(v_2), \ldots, L(v_n)$ que da como resultado $0_W$ es la trivial, y por lo tanto $L(v_1), L(v_2), \ldots, L(v_n)$ son linealmente independientes en $W$.

### Demostrar que la composición de transformaciones lineales es una transformación lineal. (2026-03)

1. Sea $L : V \to W$ una transformación lineal entre un espacio vectorial $V$ y otro espacio vectorial $W$.
2. Sea $G : W \to Y$ una transformación lineal entre el espacio vectorial $W$ y otro espacio vectorial $Y$.
3. Se quiere demostrar que la composición de transformaciones lineales $G \circ L : V \to Y$ es una transformación lineal.
4. Recordando la definición: Para que una función $L : V \to W$ sea una transformación lineal debe cumplir dos condiciones:
   1. Para todo par de vectores $u, v \in V$ se debe cumplir $L(u + v) = L(u) + L(v)$
   2. Para todo vector $v \in V$ se debe cumplir $L(\alpha v) = \alpha (L(v))$ con $\alpha$ un escalar real
5. Como $L$ es una TL se cumple:
   1. $\forall u, v \in V, L(u + v) = L(u) + L(v)$
   2. $\forall v \in V, \forall \alpha \in \mathbb{R}, L(\alpha v) = \alpha (L(v))$
6. Como $G$ es una TL se cumple:
   1. $\forall w, z \in W, G(w + z) = G(w) + G(z)$
   2. $\forall w \in W, \forall \alpha \in \mathbb{R}, G(\alpha w) = \alpha (G(w))$
7. Probar que $G \circ L$ es una TL:
   1. Probar que $(G \circ L)(u + v) = (G \circ L)(u) + (G \circ L)(v) \quad \forall u, v \in V$
      1. Sean $u, v \in V$
      2. Por definición de composición: $(G \circ L)(u + v) = G(L(u + v))$
      3. Por 5.1: $G(L(u + v)) = G(L(u) + L(v))$
      4. Por 6.1: $G(L(u) + L(v)) = G(L(u)) + G(L(v))$
      5. Reescribiendo la expresión $G(L(u)) + G(L(v)) = (G \circ L)(u) + (G \circ L)(v)$
   2. Probar que $(G \circ L)(\alpha v) = \alpha (G \circ L)(v) \quad \forall v \in V,  \forall \alpha \in \mathbb{R}$
      1. Sean $v \in V$ y $\alpha \in \mathbb{R}$
      2. Por definición de composición:$(G \circ L)(\alpha v) = G(L(\alpha v))$
      3. Por 5.2: $G(L(\alpha v)) = G(\alpha L(v))$
      4. Por 6.2: $G(\alpha L(v)) = \alpha G (L(v))$
      5. Reescribiendo la expresión $\alpha G (L(v)) = \alpha (G \circ L)(v)$
   3. Como $G \circ L : V \to Y$ cumple las dos propiedades fundamentales de las transformaciones lineales, la composición de transformaciones lineales es una transformación lineal.

### Demostrar que dada cualquier transformación lineal $L : V \to W$ (con $V, W$ espacios vectoriales) el núcleo $L$ forma un subespacio de $V$ (2024-03)

1. Sea $L : V \to W$ una transformación lineal de un espacio vectorial $V$ a otro espacio vectorial $W$.
2. Por definición, el núcleo de $L$ se define como $Nu(L) = \lbrace v \in V \mid L(v) = 0_W \rbrace$ donde $0_W$ es el vector nulo de $W$.
3. Para que $Nu(L)$ sea un subespacio vectorial de $V$ se debe cumplir:
   1. $Nu(L) \neq \emptyset$
   2. $Nu(L) \subset V$
   3. $\forall u, v \in Nu(L), u + v \in Nu(L)$
   4. $\forall v \in Nu(L), \forall \alpha \in \mathbb{R}, \alpha v \in Nu(L)$
4. Probando que $Nu(L)$ es un subespacio vectorial de $V$:
   1. $Nu(L) \neq \emptyset$:
      1. Necesitamos encontrar un vector $v \in V$ que cumpla $L(v) = 0_W$
      2. Sea $v \in V$.
      3. Por propiedad del producto por escalar de las transformaciones lineales: $L(\alpha v) = \alpha L(v)$
      4. Con $\alpha = 0$, se tiene $L(0v) = 0 L(v)$
      5. Sabemos que $0v = 0_V$ porque estamos multiplicando un vector arbitrario de $V$ por el escalar $0$.
      6. Sabemos que $0 L(v) = 0_W$ porque estamos multiplicando un vector arbitrario de $W$ por el escalar $0$.
      7. Por lo tanto, reemplazando: $L(0_V) = 0_W$ y por consiguiente hemos encontrado un vector $v = 0_V$ tal que $0_V \in Nu(L)$ lo cual implica $Nu(L) \neq \emptyset$.
   2. $Nu(L) \subset V$:
      1. Se cumple trivialmente ya que $Nu(L)$ está justamente formado por vectores que provienen de $V$.
   3. $\forall u, v \in Nu(L), u + v \in Nu(L)$:
      1. Sean $u, v \in Nu(L)$.
      2. Se sabe que $L(u) = 0_W$.
      3. Se sabe que $L(v) = 0_W$.
      4. Por propiedad de la suma de las transformaciones lineales: $L(u + v) = L(u) + L(v)$
      5. Reemplazando: $L(u) + L(v) = 0_W + 0_W = 0_W$
      6. Por lo tanto $u + v \in Nu(L)$
   4. $\forall v \in Nu(L), \forall \alpha \in \mathbb{R}, \alpha v \in Nu(L)$:
      1. Sea $v \in Nu(L)$ y $\alpha \in \mathbb{R}$.
      2. Se sabe que $L(v) = 0_W$
      3. Por propiedad del producto por escalar de las transformaciones lineales: $L(\alpha v) = \alpha L(v)$
      4. Reemplazando: $\alpha L(v) = \alpha 0_W = 0_W$
      5. Por lo tanto $\alpha v \in Nu(L)$
   5. Por lo tanto queda probado que $Nu(L)$ es un subespacio vectorial de $V$.

### Hallar $L(x, y)$ en $\mathbb{R}^2$ sabiendo que $L(1, 1) = (4, -1)$ y $L(-1, 0) = (3, 2)$. Justificar los pasos que realice (2023-05)

1. Tenemos que encontrar $L((x, y))$
2. Chequear que los vectores $(1, 1)$ y $(-1, 0)$ son linealmente independientes:
   1. Existe $c \in \mathbb{R}$ tal que $c(1, 1) = (-1, 0)$?
   2. Es imposible que exista porque para que la primer componente del vector de la derecha sea $-1$, $c$ debe ser $-1$. Pero si $c$ es $-1$, la segunda componente del vector de la derecha es $-1$ y no $0$. Además ninguno de los dos vectores es nulo.
   3. Como no es posible expresar un vector como combinación lineal del otro, los vectores son linealmente independientes.
3. Por teorema se sabe que si $dim(V) = n$ y tenemos $n$ vectores linealmente independientes, entonces los vectores forman una base. Como tenemos $2$ vectores y esto matchea con la dimensión de $\mathbb{R}^2$ que es $2$, estos vectores son una base.
4. Como los vectores forman una base, generan todo el espacio vectorial $\mathbb{R}^2$ y se tiene que $(x, y) = c_1(1, 1) + c_2(-1, 0)$
5. $(x, y) = c_1(1, 1) + c_2(-1, 0) = (c_1, c_1) + (-c_2, 0) = (c_1 - c_2, c_1)$
6. $\begin{cases} x = c_1 - c_2 \\ y = c_1 \end{cases}$
7. $c_1 = y$
8. $c_2 = c_1 - x \Rightarrow c_2 = y - x$
9. Por propiedad de la suma de la transformación lineal: $L(y(1, 1) + (y - x)(-1, 0)) = L(y(1, 1)) + L((y - x)(-1, 0))$
10. Por propiedad del producto por escalar de la transformación lineal: $y L(1, 1) + (y - x) L(-1, 0)$
11. Reemplazando: $y (4, -1) + (y - x)(3, 2)$
12. Distribuyendo: $(4y, -y) + (3y - 3x, 2y -2x)$
13. Sumando: $(4y, -y) + (3y - 3x, 2y -2x) = (7y - 3x, y - 2x)$
14. Por lo tanto la transformación lineal $L$ está definida como $L(x, y) = (7y - 3x, y - 2x)$.

### Analizar si las siguientes aplicaciones entre espacios vectoriales son transformaciones lineales. En caso afirmativo hallar Núcleo e Imagen. (2016-04)

#### $L : \mathbb{R}^2 \to \mathbb{R}^2$ definida por $L(x, y) = (x - 2, y + 3x)$

1. Para que una función $L : V \to W$ sea una transformación lineal debe cumplir dos condiciones:
   1. Para todo par de vectores $u, v \in V$ se debe cumplir $L(u + v) = L(u) + L(v)$
   2. Para todo vector $v \in V$ se debe cumplir $L(\alpha v) = \alpha (L(v))$ con $\alpha$ un escalar real
2. Sean $u = (0, 0)$ y $v = (0, 0)$ ambos el vector nulo de $\mathbb{R}^2$.
3. $L((0, 0) + (0, 0)) = L(0, 0) = (0 - 2, 0 + 3(0)) = (-2, 0)$
4. $L(0, 0) + L(0, 0) = (-2, 0) + (-2, 0) = (-4, 0)$
5. Como se ha encontrado un contraejemplo tal que $u, v \in V$ pero $L(u + v) \neq L(u) + L(v)$, la función $L$ no es una transformación lineal.

#### $L : \mathbb{R}^3 \to \mathbb{R}^3$ definida por $L(x, y, z) = (x, y + x, z)$

1. Para que una función $L : V \to W$ sea una transformación lineal debe cumplir dos condiciones:
   1. Para todo par de vectores $u, v \in V$ se debe cumplir $L(u + v) = L(u) + L(v)$
   2. Para todo vector $v \in V$ se debe cumplir $L(\alpha v) = \alpha (L(v))$ con $\alpha$ un escalar real
2. Probando la primer condición:
   1. Sean $u = (x_1, y_1, z_1)$ y $v = (x_2, y_2, z_2)$
   2. $L(u + v) = L((x_1, y_1, z_1) + (x_2, y_2, z_2)) = L((x_1 + x_2, y_1 + y_2, z_1 + z_2)) = (x_1 + x_2, y_1 + y_2 + x_1 + x_2, z_1 + z_2)$
   3. $L(u) + L(v) = L(x_1, y_1, z_1) + L(x_2, y_2, z_2) = (x_1, y_1 + x_1, z_1) + (x_2, y_2 + x_2, z_2) = (x_1 + x_2, y_1 + x_1 + y_2 + x_2, z_1 + z_2)$
   4. Se verifica que $L(u + v) = L(u) + L(v)$
3. Probando la segunda condición:
   1. Sea $v = (x, y, z)$
   2. $L(\alpha v) = L(\alpha (x, y, z)) = L(\alpha x, \alpha y, \alpha z) = (\alpha x, \alpha y + \alpha x, \alpha z)$
   3. $\alpha (L(v)) = \alpha (L(x, y, z)) = \alpha (x, y + x, z) = (\alpha x, \alpha y + \alpha x, \alpha z)$
   4. Se verifica que $L(\alpha v) = \alpha (L(v))$
4. Por lo tanto queda probado que $L$ es una transformación lineal.
5. Hallar Núcleo:
   1. Por definición $Nu(L) = \lbrace v \in V \mid L(v) = 0_w \rbrace$ donde $0_w$ es el vector nulo del codominio
   2. $Nu(L) = \lbrace v \in V \mid L(v) = (0, 0, 0) \rbrace$
   3. $Nu(L) = \lbrace (x, y, z) \in \mathbb{R}^3 \mid L((x, y, z)) = (0, 0, 0) \rbrace$
   4. $(x, y + x, z) = (0, 0, 0)$
   5. Claramente tanto $x$ como $z$ deben ser $0$ obligatoriamente.
   6. Solo nos queda la segunda componente: $y + x = 0$
   7. Reemplazando $x$: $y + 0 = 0 \Rightarrow y = 0$
   8. Por lo tanto $Nu(L) = \lbrace (0, 0, 0) \rbrace$
6. Hallar Imagen:
   1. Por definición $Im(L) = \lbrace w \in W \mid \exists v \in V, L(v) = w \rbrace$
   2. $Im(L) = \lbrace (a, b, c) \in \mathbb{R}^3 \mid \exists (x, y, z) \in \mathbb{R}^3, L(x, y, z) = (a, b, c) \rbrace$
   3. $L(x, y, z) = (x, y + x, z)$
   4. $(x, y + x, z) = (a, b, c)$
   5. $\begin{cases} x & = a \\ y + x & = b \\ z & = c \end{cases}$
   6. Reemplazando en la segunda ecuación: $y + x = b \Rightarrow y + a = b \Rightarrow y = b - a$
   7. Por lo tanto tenemos: $x = a, y = b - a, z = c$
   8. Entonces, para cualquier $(a, b, c) \in \mathbb{R}^3$ el vector $(x, y, z) = (a, b - a, c)$ cumple que $L(x, y, z) = (a, b, c)$
   9. Por lo tanto $Im(L) = \mathbb{R}^3$

### Analizar si las siguientes aplicaciones entre espacios vectoriales son transformaciones lineales. En caso afirmativo hallar Núcleo e Imagen. (2015-09)

#### $L : \mathbb{R}^3 \to \mathbb{R}^3$ definida por $L(x, y, z) = (x - 2, y + 3x, z + 1)$

1. Para que una función $L : V \to W$ sea una transformación lineal debe cumplir dos condiciones:
   1. Para todo par de vectores $u, v \in V$ se debe cumplir $L(u + v) = L(u) + L(v)$
   2. Para todo vector $v \in V$ se debe cumplir $L(\alpha v) = \alpha (L(v))$ con $\alpha$ un escalar real
2. Sea $v = (0, 0, 0)$ (el vector nulo de $\mathbb{R}^3$) y sea $\alpha = 0$
3. $L(\alpha v) = L(0 (0, 0, 0)) = L(0, 0, 0) = (0 - 2, 0 + 3(0), 0 + 1) = (-2, 0, 1)$
4. $\alpha (L(v)) = 0 (L(0, 0, 0)) = 0 (-2, 0, 1) = (0, 0, 0)$
5. Como se ha encontrado un contraejemplo tal que $v \in V$ pero $L(\alpha v) \neq \alpha (L(v))$, la función $L$ no es una transformación lineal.

#### $L : \mathbb{R}^{2 \times 2} \to \mathbb{R}^{2 \times 2}$ definida por $L(\begin{bmatrix} x & y \\ z & w \end{bmatrix}) = \begin{bmatrix} z & -x \\ y & -w \end{bmatrix}$

1. Para que una función $L : V \to W$ sea una transformación lineal debe cumplir dos condiciones:
   1. Para todo par de vectores $u, v \in V$ se debe cumplir $L(u + v) = L(u) + L(v)$
   2. Para todo vector $v \in V$ se debe cumplir $L(\alpha v) = \alpha (L(v))$ con $\alpha$ un escalar real
2. Probando la primer condición:
   1. Sean $u = \begin{bmatrix} x_1 & y_1 \\ z_1 & w_1 \end{bmatrix}$ y $v = \begin{bmatrix} x_2 & y_2 \\ z_2 & w_2 \end{bmatrix}$
   2. $L(u + v) = L(\begin{bmatrix} x_1 & y_1 \\ z_1 & w_1 \end{bmatrix} + \begin{bmatrix} x_2 & y_2 \\ z_2 & w_2 \end{bmatrix}) = L(\begin{bmatrix} x_1 + x_2 & y_1 + y_2 \\ z_1 + z_2 & w_1 + w_2 \end{bmatrix}) = \begin{bmatrix} z_1 + z_2 & -x_1 - x_2 \\ y_1 + y_2 & - w_1 - w_2 \end{bmatrix}$
   3. $L(u) + L(v) = L(\begin{bmatrix} x_1 & y_1 \\ z_1 & w_1 \end{bmatrix}) + L(\begin{bmatrix} x_2 & y_2 \\ z_2 & w_2 \end{bmatrix}) = \begin{bmatrix} z_1 & -x_1 \\ y_1 & -w_1 \end{bmatrix} + \begin{bmatrix} z_2 & -x_2 \\ y_2 & -w_2 \end{bmatrix} = \begin{bmatrix} z_1 + z_2 & - x_1 - x_2 \\ y_1 + y_2 & - w_1 - w_2 \end{bmatrix}$
   4. Se verifica que $L(u + v) = L(u) + L(v)$
3. Probando la segunda condición:
   1. Sean $v = \begin{bmatrix} x & y \\ z & w \end{bmatrix}$ y $\alpha \in \mathbb{R}$
   2. $L(\alpha v) = L(\alpha \begin{bmatrix} x & y \\ z & w \end{bmatrix}) = L(\begin{bmatrix} \alpha x & \alpha y \\ \alpha z & \alpha w \end{bmatrix}) = \begin{bmatrix} \alpha z & - \alpha x \\ \alpha y & - \alpha w \end{bmatrix}$
   3. $\alpha (L(v)) = \alpha (L(\begin{bmatrix} x & y \\ z & w \end{bmatrix})) = \alpha (\begin{bmatrix} z & -x \\ y & -w \end{bmatrix}) = \begin{bmatrix} \alpha z & - \alpha x \\ \alpha y & - \alpha w \end{bmatrix}$
   4. Se verifica que $L(\alpha v) = \alpha (L(v))$
4. Por lo tanto queda probado que $L$ es una transformación lineal.
5. Hallar Núcleo:
   1. Por definición $Nu(L) = \lbrace v \in V \mid L(v) = 0_w \rbrace$ donde $0_w$ es el vector nulo del codominio
   2. $Nu(L) = \lbrace v \in V \mid L(v) = \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix}\rbrace$
   3. $Nu(L) = \lbrace \begin{bmatrix} x & y \\ z & w \end{bmatrix} \in \mathbb{R}^{2 \times 2} \mid L(\begin{bmatrix} x & y \\ z & w \end{bmatrix}) = \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix} \rbrace$
   4. $\begin{bmatrix} z & -x \\ y & -w \end{bmatrix} = \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix}$
   5. Tanto $z$ como $y$ deben ser $0$ obligatoriamente.
   6. Nos queda $-x = 0$ y $-w = 0$. La única forma de que esto ocurra es que también $x$ y $w$ sean $0$.
   7. Por lo tanto $Nu(L) = \lbrace \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix}\rbrace$
6. Hallar Imagen:
   1. Por definición $Im(L) = \lbrace w \in W \mid \exists v \in V, L(v) = w \rbrace$
   2. $Im(L) = \lbrace \begin{bmatrix} x_2 & y_2 \\ z_2 & w_2 \end{bmatrix} \in W \mid \exists \begin{bmatrix} x_1 & y_1 \\ z_1 & w_1 \end{bmatrix} \in V, L(\begin{bmatrix} x_1 & y_1 \\ z_1 & w_1 \end{bmatrix}) = \begin{bmatrix} x_2 & y_2 \\ z_2 & w_2 \end{bmatrix} \rbrace$
   3. $L(\begin{bmatrix} x_1 & y_1 \\ z_1 & w_1 \end{bmatrix}) = \begin{bmatrix} z_1 & -x_1 \\ y_1 & -w_1 \end{bmatrix}$
   4. $\begin{bmatrix} z_1 & -x_1 \\ y_1 & -w_1 \end{bmatrix} = \begin{bmatrix} x_2 & y_2 \\ z_2 & w_2 \end{bmatrix}$
   5. $\begin{cases} z_1 & = x_2 \\ -x_1 & = y_2 \\ y_1 & = z_2 \\ -w_1 & = w_2 \end{cases}$
   6. Por lo tanto tenemos:
      1. $x_1 = -y_2$
      2. $y_1 = z_2$
      3. $z_1 = x_2$
      4. $w_1 = -w_2$
   7. Dado cualquier $\begin{bmatrix} x_2 & y_2 \\ z_2 & w_2 \end{bmatrix} \in W$, tomando $v = \begin{bmatrix} -y_2 & z_2 \\ x_2 & -w_2 \end{bmatrix} \in V$ se tiene $L(v) = \begin{bmatrix} x_2 & y_2 \\ z_2 & w_2 \end{bmatrix}$
   8. Por lo tanto $Im(L) = \mathbb{R}^{2 \times 2}$

### 5. Sea $L : V \to V$ una transformación lineal y sea $B = \lbrace b_1, b_2, ..., b_n \rbrace$ una base de $V$. Probar que: (2026-12)

#### a. si $L(b_i) = 0_V$ para todo $i = 1, 2, ..., n$, entonces $L$ es la transformación nula.

1. Sea $v \in V$.
2. Como $B$ es una base de $V$, todo vector de $V$ se puede expresar como combinación lineal de los vectores de la base: existen escalares $c_1, c_2, \dots, c_n$ tales que $c_1 b_1 + c_2 b_2 + \dots + c_n b_n = v$ con $c_i \in \mathbb{R}$
3. Como $L$ es una transformación lineal, se cumplen:
   1. $L(u + w) = L(u) + L(w) \quad \forall u, w \in V$
   2. $L(\alpha \cdot w) = \alpha \cdot L(w) \quad \forall w \in V, \forall \alpha \in \mathbb{R}$
4. $L(v) = L(c_1 b_1 + c_2 b_2 + \dots + c_n b_n)$
5. $L(c_1 b_1 + c_2 b_2 + \dots + c_n b_n) = L(c_1 b_1) + L(c_2 b_2) + \dots + L(c_n b_n)$ (por 3.1)
6. $L(c_1 b_1) + L(c_2 b_2) + \dots + L(c_n b_n) = c_1 L(b_1) + c_2 L(b_2) + \dots + c_n L(b_n)$ (por 3.2)
7. $c_1 L(b_1) + c_2 L(b_2) + \dots + c_n L(b_n) = c_1 0_V + c_2 0_V + \dots + c_n 0_V$ (por hipótesis, $L(b_i) = 0_V$)
8. $c_1 0_V + c_2 0_V + \dots + c_n 0_V = 0_V$ (porque $\alpha \cdot 0_V = 0_V$ para todo $\alpha \in \mathbb{R}$)
9. Como $v$ era un vector arbitrario y hemos llegado a que $L(v) = 0_V$, se concluye que $L$ es la transformación nula.

#### b. si $L(b_i) = b_i$ para todo $i = 1, 2, ..., n$, entonces $L$ es la transformación identidad.

1. Sea $v \in V$.
2. Como $B$ es una base de $V$, todo vector de $V$ se puede expresar como combinación lineal de los vectores de la base: existen escalares $c_1, c_2, \dots, c_n$ tales que $c_1 b_1 + c_2 b_2 + \dots + c_n b_n = v$ con $c_i \in \mathbb{R}$
3. Como $L$ es una transformación lineal, se cumplen:
   1. $L(u + w) = L(u) + L(w) \quad \forall u, w \in V$
   2. $L(\alpha \cdot w) = \alpha \cdot L(w) \quad \forall w \in V, \forall \alpha \in \mathbb{R}$
4. $L(v) = L(c_1 b_1 + c_2 b_2 + \dots + c_n b_n)$
5. $L(c_1 b_1 + c_2 b_2 + \dots + c_n b_n) = L(c_1 b_1) + L(c_2 b_2) + \dots + L(c_n b_n)$ (por 3.1)
6. $L(c_1 b_1) + L(c_2 b_2) + \dots + L(c_n b_n) = c_1 L(b_1) + c_2 L(b_2) + \dots + c_n L(b_n)$ (por 3.2)
7. $c_1 L(b_1) + c_2 L(b_2) + \dots + c_n L(b_n) = c_1 b_1 + c_2 b_2 + \dots + c_n b_n$ (por hipótesis, $L(b_i) = b_i$)
8. $c_1 b_1 + c_2 b_2 + \dots + c_n b_n = v$ (por 2.)
9. Como $v$ era un vector arbitrario y hemos llegado a que $L(v) = v$, se concluye que $L$ es la transformación identidad.
