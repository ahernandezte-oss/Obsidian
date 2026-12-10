# 🎯 ESTILO DEL PROFE APLICADO AL TERCER CORTE

> **🧾 ACLARACIÓN IMPORTANTE**
> - Las 30 preguntas del parcial virtual son del **SEGUNDO corte** (capítulos 1–4: uniforme, beta, normal, binomial, Poisson, hipergeométrica, exponencial, Gamma, binomial negativa, medibilidad).
> - **No se usan como práctica.** Solo se usan para extraer **forma y dificultad**.
> - La práctica de este documento es del **TERCER corte**: Blanco caps. **5, 6 y 7** (vectores, condicional, teoremas límite), más los ejercicios del libro.
> - Cuando envíes los parciales del profe del tercer corte, se añaden a esta misma línea.

---

## 1. PERFIL DE ESTILO (30 ítems del segundo corte)

| Formato | Cuántos | Qué exige |
|---|---|---|
| **Dos afirmaciones: ¿cuál es cierta?** | 14/30 | Calcular dos cantidades y **comparar** con los números dados. |
| **Varias V/F** | 6/30 | Propiedades, definiciones, identificación de modelo. |
| **Numérica con distractores** | 6/30 | Una cuenta + tabla; cada opción es un error típico. |
| **Selección múltiple de fórmula** | 2/30 | Integrar y comparar expresiones. |
| **Ordenar** | 1/30 | Comparar probabilidades. |
| **Emparejar** | 1/30 | Traducir frase → fórmula. |

**Dificultad real:** 70% es **decidir/comparar**; 30% es **calcular**. Cada ítem se resuelve en 1–2 pasos; lo difícil es la traducción y el número contra el que se compara, no el álgebra.

**Distractores:** están construidos desde errores típicos (cola equivocada, parámetro equivocado, modelo equivocado, factor olvidado). No son números al azar.

**Ritmo:** 4–5 minutos por ítem de dos afirmaciones; 2–3 por V/F.

---

## 2. TRADUCCIÓN AL TERCER CORTE

| Formato del profe | Cómo se ve en el tercer corte | Sesión |
|---|---|---|
| Dos afirmaciones | $f_X$ vs $f_{Y\mid X}$; independencia vs $E(XY)$; $V(X+Y)$ vs $Cov$; TCL vs corrección | #1–#4 |
| V/F | propiedades de $Cov$, torre, varianza total, tipos de convergencia | #2–#4 |
| Numérica | $f_{Y\mid X}$, $E(Y\mid X=x)$, $P(S>c)$, $z$, $\Phi$ | #2–#4 |
| Selección múltiple | elegir $V(aX+bY)$, $f_{Y\mid X}$, estandarización del TCL | #3–#4 |
| Ordenar | fuerza de las convergencias; orden de los pasos | #4 |
| Emparejar | objeto → fórmula (conjunta, marginal, condicional, suma, media, TCL) | #2–#4 |

---

## 3. TRAMPAS DEL TERCER CORTE (las que el profe va a usar)

| Trampa | Ejemplo | Corrección |
|---|---|---|
| **Confundir marginal con condicional** | «$f_X$» vs «$f_{Y\mid X}$» | $f_X$ integra la conjunta; $f_{Y\mid X}$ divide por $f_X$. |
| **Independencia vs covarianza cero** | «$Cov=0$, luego independientes» | Falso en general; verdadero solo si son normales conjuntas. |
| **Olvidar el término cruzado** | $V(X+Y)=VX+VY$ | $+2Cov(X,Y)$; si son independientes, se anula. |
| **Usar $E(XY)=E(X)E(Y)$ sin independencia** | siempre | Solo bajo independencia (o si $Cov=0$ y el caso lo permite). |
| **Confundir $E(Y\mid X)$ con $E(Y)$** | «$E(Y\mid X=x)=E(Y)$» | Solo si son independientes. |
| **Olvidar la ley de varianza total** | $V(Y)=V(E[Y\mid X])$ | Falta $E[V(Y\mid X)]$. |
| **TCL con $\sigma$ en vez de $\sigma/\sqrt n$** | $z=\frac{S-n\mu}{\sigma}$ | $z=\frac{S-n\mu}{\sigma\sqrt n}$. |
| **Corrección por continuidad** | $P(S\le50)$ con $S$ discreta | Usar $50{,}5$. |
| **Convergencia en distribución vs probabilidad** | «$D\Rightarrow P$» | Falso; $P\Rightarrow D$. |
| **Límites de convolución** | $\int f_X(x)f_Y(s-x)dx$ | Los límites salen del soporte de $x$ y de $s-x$. |

---

## 4. PROTOCOLO DE 4 PASOS (tercer corte)

| Paso | Pregunta | Qué escribes |
|---|---|---|
| **1. Objeto** | ¿Conjunta, marginal, condicional, suma, media o límite? | El nombre y la fórmula base. |
| **2. Cantidad** | ¿$f$, $P$, $E$, $V$, $Cov$, $z$? | La expresión exacta. |
| **3. Cálculo** | ¿Integral, despeje, tabla? | Los límites antes de integrar. |
| **4. Comparación** | ¿Coincide con el número del enunciado? | La comparación y la decisión. |

---

## 5. ÍTEMS NUEVOS DEL TERCER CORTE (formato del profe)

> Estos **sí** son del tercer corte. No son las preguntas del parcial virtual.

### Ítem 1 — dos afirmaciones (marginal vs condicional)
Sea $f(x,y)=2$ en $0<x<y<1$. Son enunciados:
(1) $f_X(x)=2x$ para $0<x<1$.
(2) $f_{Y\mid X}(y\mid x)=\dfrac{1}{1-x}$ para $x<y<1$.

a) solo (1) · b) ambas · c) solo (2) · d) ninguna.

**Respuesta:** c. $f_X(x)=2(1-x)$; $2x$ es $f_Y$. La condicional sí es $1/(1-x)$.

### Ítem 2 — dos afirmaciones (independencia y $E(XY)$)
$f(x,y)=x+y$ en $[0,1]^2$.
(1) $X,Y$ son independientes.
(2) $E(XY)=\dfrac13$.

a) solo (1) · b) ambas · c) solo (2) · d) ninguna.

**Respuesta:** c. $f_Xf_Y=(x+\frac12)(y+\frac12)\neq x+y$; $E(XY)=\frac13$.

### Ítem 3 — dos afirmaciones (esperanza condicional y torre)
$f(x,y)=2$ en $0<x<y<1$.
(1) $E(Y\mid X=x)=\dfrac{1+x}{2}$.
(2) $E(Y)=\dfrac23$.

a) solo (1) · b) ambas · c) solo (2) · d) ninguna.

**Respuesta:** b. (1) sale de $f_{Y\mid X}$; (2) de integrar $E(Y\mid X=x)$ contra $f_X$, o de la marginal.

### Ítem 4 — dos afirmaciones (covarianza y varianza de la suma)
$V(X)=4$, $V(Y)=9$, $Cov(X,Y)=2$.
(1) $V(2X-3Y)=73$.
(2) $V(X+Y)=17$.

a) solo (1) · b) ambas · c) solo (2) · d) ninguna.

**Respuesta:** b. (1) $4(4)+9(9)+2(2)(-3)(2)=73$; (2) $4+9+2(2)=17$.

### Ítem 5 — dos afirmaciones (TCL)
$X_i$ iid exponenciales con media 5; $n=100$; $S=\sum_{i=1}^{100}X_i$.
(1) $P(S>550)\approx0{,}1587$.
(2) $P(S>550)\approx0{,}0228$.

a) solo (1) · b) ambas · c) solo (2) · d) ninguna.

**Respuesta:** a. $\mu_S=500$, $\sigma_S=50$, $z=1$; $1-\Phi(1)=0{,}1587$. El $0{,}0228$ corresponde a $z=2$.

### Ítem 6 — V/F (propiedades)
(a) $Cov(X,Y)=0\Rightarrow X,Y$ independientes.
(b) $X,Y$ independientes $\Rightarrow Cov(X,Y)=0$.
(c) $X,Y$ independientes $\Rightarrow V(X+Y)=V(X)+V(Y)$.
(d) Si $(X,Y)$ es normal bivariada y $Cov(X,Y)=0$, entonces son independientes.

**Respuesta:** F, V, V, V. La (a) es el error clásico; la (d) es la excepción de la normal.

### Ítem 7 — numérica con corrección
$S\sim\mathrm{Bin}(100,\tfrac12)$. Aproxima $P(S\le50)$ con corrección por continuidad.

a) $0{,}5398$ · b) $0{,}5$ · c) $0{,}4602$ · d) $0{,}1587$.

**Respuesta:** a. $z=\frac{50{,}5-50}{5}=0{,}1$; $\Phi(0{,}1)=0{,}5398$. Sin corrección daría $0{,}5$.

### Ítem 8 — V/F (convergencia)
(a) $X_n\to X$ en probabilidad $\Rightarrow$ en distribución.
(b) $X_n\to X$ en distribución $\Rightarrow$ en probabilidad.
(c) El TCL clásico pide iid con media y varianza finitas.
(d) La ley fuerte implica la ley débil.

**Respuesta:** V, F, V, V. La (b) es falsa; la convergencia en distribución es más débil.

### Ítem 9 — emparejar
| Enunciado | Fórmula |
|---|---|
| $f_{Y\mid X}$ | $f_{X,Y}/f_X$ |
| $V(X+Y)$ | $VX+VY+2Cov$ |
| $\bar X$ de normales | $N(\mu,\sigma^2/n)$ |
| TCL | $\frac{S_n-n\mu}{\sigma\sqrt n}\to N(0,1)$ |

### Ítem 10 — ordenar
Ordena de más fuerte a más débil: convergencia casi segura, en probabilidad, en distribución.

**Respuesta:** casi segura > en probabilidad > en distribución.

---

## 6. EJERCICIOS DEL LIBRO POR SESIÓN

> **Actualización (07/12):** el profesor envió 14 ejercicios del tercer corte (11.1–11.9, 6.3–6.10, 6.19–6.20). La fuente principal es `261207_GUIA_PROFESOR_TERCER_CORTE.md`; los del libro quedan como respaldo. El formato del profe se aplica encima.

| Sesión | Libro | Ejercicios | Qué se entrena |
|---|---|---|---|
| **#1** | Cap. 5 | 1, 3, 8, 13 | Conjunta, marginales, independencia. |
| **#2** | Cap. 6 | 1, 2, 4, 8, 9, 10 | Condicional, esperanza condicional, torre. |
| **#3** | Cap. 5 | 17, 18, 25, 26, 28, 34 | Covarianza, correlación, sumas. |
| **#4** | Cap. 7 | 1, 2, 10, 11, 12, 14, 16 | Chebyshev, TCL, media muestral. |

**Regla:** de cada sesión se resuelven 3–4 del libro y 2 ítems de este documento (formato profe). No se copian los 30 del parcial virtual.

---

## 7. INTEGRACIÓN EN LAS SESIONES

| Sesión | Bloque «formato profe» | Tiempo |
|---|---|---|
| #2 | Ítems 1 y 3 (marginal/condicional, torre) | 10 min |
| #3 | Ítems 2 y 4 (independencia/$E(XY)$, covarianza) | 10 min |
| #4 | Ítems 5 y 7 (TCL y corrección) | 10 min |
| #5 | Ítems 6 y 8 (V/F propiedades y convergencia) en el simulacro | 15 min |
| #6 | Repaso de los 10 ítems, solo los fallados | 10 min |

---

## 8. LO QUE NO SE HACE

- ❌ No se practica con las preguntas del parcial virtual (son del segundo corte).
- ❌ No se mezclan temas de capítulos 1–4 en la práctica del tercer corte.
- ❌ No se resuelven 30 ítems de golpe: se dosifican 2 por sesión.
- ✅ Sí se usa el **formato** (dos afirmaciones, V/F, numérica, emparejar, ordenar) sobre **contenido del tercer corte**.
- ✅ Sí se usan los **ejercicios del libro** caps. 5–7 como base.

---

## 9. FORMATO PRESENCIAL (según el primer parcial)

El primer parcial es **4 problemas encadenados, escritos, sin opciones**. Cada numeral (a, b, c, d) se escribe separado y el siguiente puede usar el anterior, pero hay que decirlo. Para el tercer corte se responde igual.

**Plantilla de cálculo (5 renglones):**
1. Modelo y parámetros.
2. Soporte o región (con dibujo si es densidad conjunta).
3. Fórmula exacta.
4. Cuenta en cadena, un renglón por paso, con justificación.
5. Interpretación o verificación (¿densidad?, ¿probabilidad entre 0 y 1?).

**Plantilla de demostración:**
HIPÓTESIS → TESIS → DEMOSTRACIÓN (un renglón por paso, con la definición o el teorema que se usa) → CONCLUSIÓN.

**Lo que el primer parcial mostró que el profe castiga:**
- Escribir solo el resultado, sin el razonamiento.
- No decir qué evento o qué objeto se está calculando.
- Confundir independencia dos a dos con independencia en conjunto.
- No justificar por qué se usa probabilidad total o Bayes.

**Lo que el tercer parcial va a pedir con esta forma:**
- 6.3: CDF, probabilidad, marginales, densidades.
- 6.4: densidad, probabilidad, marginales, independencia.
- 6.8: marginales, independencia, condicional.
- 6.19: $\rho$, $Cov$, condicional, probabilidad condicional.
- TCL: media, varianza, $z$, $\Phi$, corrección.
