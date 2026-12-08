# 📘 GUÍA DEL PROFESOR — TERCER CORTE

> **🧾 FICHA**
> - **Material recibido:** 4 PDFs del profesor (tercer corte): `Vectores aleatorios` (48 diapositivas), `Distribución normal multivariante` (5), `Teoremas límites` (20), `Ejercicios propuestos` (4 páginas, 14 ejercicios).
> - **Uso:** es la fuente principal de las sesiones #1–#4 y del simulacro. Reemplaza los ejercicios genéricos por los del profesor.
> - **Ejercicios del profe:** 11.1, 11.5, 11.7, 11.9, 6.3, 6.4, 6.5, 6.6, 6.7, 6.8, 6.9, 6.10, 6.19, 6.20.

---

## 1. NOTACIÓN DEL PROFESOR

| Objeto | Notación | Detalle |
|---|---|---|
| Vector aleatorio | $\mathbf X=(X_1,X_2)$ | $f_{\mathbf X}(x_1,x_2)$ o $f_{X,Y}(x,y)$. |
| Masa conjunta | $p_{X,Y}(x,y)$ | Tabla; suma 1. |
| Densidad conjunta | $f_{X,Y}(x,y)$ | $\ge0$; integral 1. |
| Marginal | $f_X(x)=\int f_{X,Y}(x,y)\,dy$ | En discreto, sumar fila/columna. |
| Condicional | $f_{Y\mid X}(y\mid x)=\dfrac{f_{X,Y}(x,y)}{f_X(x)}$ | Válida si $f_X(x)>0$. |
| Esperanza condicional | $E(X_2\mid X_1=x_1)=\int x_2 f_{X_2\mid X_1}(x_2\mid x_1)dx_2$ | Es función de $x_1$. |
| Covarianza | $\sigma_{12}=Cov(X_1,X_2)=E(X_1X_2)-E(X_1)E(X_2)$ | $\sigma_{ii}=\sigma_i^2$. |
| Correlación | $\rho_{12}=\dfrac{\sigma_{12}}{\sigma_1\sigma_2}$ | $[-1,1]$. |
| Matriz de covarianzas | $\Sigma=(\sigma_{ij})$ | Simétrica, semidefinida positiva. |
| Normal multivariada | $\mathbf X\sim N_p(\boldsymbol\mu,\Sigma)$ | $f(\mathbf x)=\frac{1}{(2\pi)^{p/2}\lvert\Sigma\rvert^{1/2}}\exp\{-\frac12(\mathbf x-\boldsymbol\mu)^T\Sigma^{-1}(\mathbf x-\boldsymbol\mu)\}$. |

---

## 2. LOS 5 TIPOS DE EJERCICIO DEL PROFESOR

| Tipo | Ejemplos | Método |
|---|---|---|
| **A. Densidad conjunta con soporte no rectangular** | 11.5, 6.3, 6.4, 6.7 | Dibujar soporte → $k$ → marginales → condicional → independencia. |
| **B. Tabla discreta** | 6.5, 11.1 | Marginales → independencia ($p=p_Xp_Y$) → $Cov$. |
| **C. Mixta continua-discreta** | 6.10 | $f_Y(y)=\int f(x,y)dx$; $f_{X\mid Y}=f/f_Y$; $E,V$. |
| **D. Normal bivariada** | 6.19, 6.20 | Leer $\mu,\sigma,\rho$ de la densidad; condicional normal; probabilidad con $\Phi$. |
| **E. Matrices y formas cuadráticas** | 11.7, 11.9 | $\Sigma$, $R$, $Cov$ de combinaciones. |

**Regla del profesor:** casi todos los ejercicios piden **varios numerales encadenados** (a, b, c, d). El numeral siguiente usa lo que se obtuvo antes. No se empieza por el último.

---

## 3. EJEMPLOS GUIADOS CLAVE

### 3.1 Ejercicio 11.5 — soporte, $k$ y probabilidad
**Enunciado.** $f(x_1,x_2)=k x_1^2 x_2$ si $0\le x_1\le x_2$ y $x_1+x_2\le2$; 0 en otro caso.

**a) Soporte.** Es el triángulo con vértices $(0,0)$, $(1,1)$, $(0,2)$: $x_1$ va de 0 a 1; para cada $x_1$, $x_2$ va de $x_1$ a $2-x_1$.

**b) $k$.** Normalización:
$$
1=\int_0^1\int_{x_1}^{2-x_1}k x_1^2x_2\,dx_2\,dx_1
=\frac{k}{2}\int_0^1 x_1^2\big[(2-x_1)^2-x_1^2\big]dx_1
=2k\int_0^1(x_1^2-x_1^3)dx_1=\frac{k}{6}.
$$
Luego $k=6$.

**c) $P(X_1+X_2<1)$.** La región es $x_1\le x_2$ y $x_2<1-x_1$; $x_1$ va de 0 a $1/2$:
$$
P=\int_0^{1/2}\int_{x_1}^{1-x_1}6x_1^2x_2\,dx_2\,dx_1
=3\int_0^{1/2}x_1^2(1-2x_1)dx_1
=3\Big[\frac{x_1^3}{3}-\frac{x_1^4}{2}\Big]_0^{1/2}
=\frac{1}{32}.
$$

**Trampa.** Si se integra $x_2$ de 0 a 2, el resultado no es 1/6 y $k$ sale mal. El soporte manda.

### 3.2 Ejercicio 6.4 — independencia
**Enunciado.** $f(x,y)=x e^{-x(y+1)}$, $x,y>0$.

**a) Es densidad.**
$$
\int_0^\infty\int_0^\infty x e^{-x(y+1)}dy\,dx=\int_0^\infty e^{-x}dx=1.
$$
**b) $P(X<2,Y<1)$.**
$$
\int_0^2\int_0^1 x e^{-x(y+1)}dy\,dx=\int_0^2 e^{-x}(1-e^{-x})dx=1-e^{-2}-\frac{1-e^{-4}}{2}\approx0{,}3738.
$$
**c) Marginales.**
$$
f_X(x)=\int_0^\infty x e^{-x(y+1)}dy=e^{-x},\qquad
f_Y(y)=\int_0^\infty x e^{-x(y+1)}dx=\frac{1}{(y+1)^2}.
$$
**d) Independencia.** $f_Xf_Y=\dfrac{e^{-x}}{(y+1)^2}\neq x e^{-x(y+1)}=f_{X,Y}$: **no** son independientes.

### 3.3 Ejercicio 6.8 — condicional en un punto
**Enunciado.** $f(x,y)=x+y$ en $[0,1]^2$.

**a) Marginales.** $f_X(x)=x+\frac12$, $f_Y(y)=y+\frac12$.
**b) Independencia.** $f_Xf_Y=(x+\frac12)(y+\frac12)\neq x+y$: **no**.
**c) Condicional de $Y$ dado $X=0{,}2$.**
$$
f_{Y\mid X}(y\mid0{,}2)=\frac{0{,}2+y}{0{,}2+\frac12}=\frac{0{,}2+y}{0{,}7},\qquad 0<y<1.
$$
**Regla.** La condicional se escribe como **función de $y$**; el $0{,}2$ es una constante.

### 3.4 Ejercicio 6.19 — normal bivariada
**Enunciado.** $f(x,y)=\frac{1}{100\pi\sqrt3}\exp\{-\frac23[u^2-uv+v^2]\}$, con $u=\frac{x-50}{10}$, $v=\frac{y-25}{10}$.

**a) $\rho$.** El exponente es $-\frac{1}{2(1-\rho^2)}[u^2-2\rho uv+v^2]$. Igualando: $2\rho=1$, $\rho=\frac12$.
**b) $Cov$.** $Cov=\rho\sigma_X\sigma_Y=\frac12(10)(10)=50$.
**c) Condicional $X\mid Y=y$.** Normal con
$$
\mu_{X\mid y}=50+\frac12(y-25),\qquad \sigma^2_{X\mid y}=100(1-\tfrac14)=75.
$$
**d) $P(X<65\mid Y=30)$.** $\mu=50+\frac12(5)=52{,}5$; $\sigma=\sqrt{75}=8{,}660$;
$$
z=\frac{65-52{,}5}{8{,}660}=1{,}443,\qquad P=\Phi(1{,}443)=0{,}9255.
$$
**Trampa.** No se usa $\sigma_X=10$ para la condicional: se usa $\sigma_X\sqrt{1-\rho^2}$.

### 3.5 Ejercicio 6.10 — mixta continua-discreta
**Enunciado.** $f(x,y)=\dfrac{x^y e^{-2x}}{y!}$, $x>0$, $y=0,1,2,\ldots$

**a) Marginal de $Y$.**
$$
f_Y(y)=\int_0^\infty\frac{x^y e^{-2x}}{y!}dx=\frac{1}{2^{y+1}},\qquad y=0,1,2,\ldots
$$
**b) Condicional de $X\mid Y=2$.**
$$
f_{X\mid Y}(x\mid2)=\frac{f(x,2)}{f_Y(2)}=\frac{x^2e^{-2x}/2}{1/8}=4x^2e^{-2x},
$$
que es Gamma(3, tasa 2).
**c) $E(X\mid Y=2)=\frac{3}{2}$; $Var(X\mid Y=2)=\frac{3}{4}$.**

---

## 4. MAPA DE EJERCICIOS POR SESIÓN

| Sesión | Ejercicios del profe | Tipo | Objetivo |
|---|---|---|---|
| **#1** | 11.1, 11.5, 6.3, 6.4, 6.5, 6.7, 6.8, 6.9 | A, B | Conjunta, marginales, independencia, FDA. |
| **#2** | 6.8c, 6.10, 6.19c–d, 6.20a–c, 11.7b, 11.9b | C, D | Condicional, esperanza condicional, normal condicional. |
| **#3** | 6.5c, 6.6, 11.7c, 11.9c, 6.19a–b, 6.20 | B, E | Covarianza, correlación, matrices, normal bivariada. |
| **#4** | Diapositivas de Teoremas límites + libro cap. 7, ej. 1, 2, 10, 11, 12, 14, 16 | Límites | Chebyshev, TCL, media muestral. |
| **#5** | 4 ejercicios del profe mezclados (uno de cada tipo) | Simulacro | Nivel examen. |

---

## 5. QUÉ CAMBIA EN CADA SESIÓN

| Sesión | Antes | Ahora |
|---|---|---|
| **#2** | 8 ejercicios del banco + 2 situacionales. | 6.8c, 6.10, 6.19c–d, 6.20a–c, 11.7b, 11.9b. El ejemplo guiado es 6.8. |
| **#3** | 13 del banco + 2 situacionales. | 6.5c, 6.6, 11.7c, 11.9c, 6.19a–b, 6.20. El ejemplo guiado es 6.19. |
| **#4** | 10 del banco + 3 situacionales. | Diapositivas del profe + cap. 7 del libro (1, 2, 10, 11, 12, 14, 16). |
| **#5** | Simulacro genérico. | 4 ejercicios del profe + 2 de estilo. |

---

## 6. LO QUE HAY QUE SABER SÍ O SÍ

1. **Soporte primero.** Dibujar la región y escribir los límites antes de integrar.
2. **Normalización.** Toda densidad integra 1; de ahí sale $k$.
3. **Marginal.** Integrar la otra variable sobre el soporte.
4. **Condicional.** Dividir por la marginal; escribirla como función de la variable condicionada.
5. **Independencia.** $f=f_Xf_Y$ en todo el soporte, o soporte no producto → no.
6. **Normal bivariada.** Leer $\mu_X,\mu_Y,\sigma_X,\sigma_Y,\rho$ del exponente; condicional normal con $\mu_{X\mid y}=\mu_X+\rho\frac{\sigma_X}{\sigma_Y}(y-\mu_Y)$ y $\sigma^2_{X\mid y}=\sigma_X^2(1-\rho^2)$.
7. **Matrices.** $\Sigma_{ij}=Cov(X_i,X_j)$; $R_{ij}=\rho_{ij}$.
8. **Límites.** Chebyshev, TCL y corrección por continuidad.

---

## 7. PENDIENTE

- El profesor no envió ejercicios de teoremas límites, solo diapositivas. Se usan los del libro (cap. 7) y los ítems 5 y 7 de `261207_ESTILO_APLICADO_TERCER_CORTE.md`.
- Cuando envíe más material, se añade a esta guía y se reajustan las sesiones.
