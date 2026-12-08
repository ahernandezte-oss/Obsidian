# 🎯 PLAN MAESTRO — PARCIAL FINAL DE PROBABILIDAD

> **🧾 FICHA**
> - **Archivo:** `261207_PLAN_PARCIAL_FINAL.md`
> - **Generado:** lunes 07/12/2026, 09:05 (America/Bogota).
> - **Examen:** lunes **14/12/2026, 16:00**, escrito.
> - **Franjas:** las 6 del calendario fijo. No se añaden horas.
> - **Alcance:** corte 3 = Blanco cap. **5** (vectores), cap. **6** (condicional), cap. **7** (teoremas límite). Los caps. 2–4 se usan solo como herramientas.
> - **Estado ahora:** son las 09:05; la franja #1 empieza a las **10:00**. No está perdida: quedan 55 min para preparar materiales.
> - **Si por "desde el domingo" quisiste decir que hoy ya no cuentas:** el Plan B‑1 (sección F) reubica la franja #1 sin tocar el resto. No lo aplico por defecto porque el reloj dice 09:05.

---

## 0. CÓMO TE VOY A EXPLICAR

### 0.1 Método recursivo de demostración (MRD): 6 preguntas, siempre en el mismo orden

| Paso | Pregunta | Qué escribes |
|---|---|---|
| 1 | ¿Qué hay que demostrar? | El enunciado en forma «si …, entonces …». |
| 2 | ¿Qué significa cada palabra? | La definición de cada objeto que aparece. |
| 3 | ¿Qué necesito? | Lista de ladrillos: hipótesis, lemas, cuentas. |
| 4 | ¿De dónde sale cada ladrillo? | Definición / teorema ya demostrado / álgebra. |
| 5 | ¿Hasta qué cosa ya conocida llego? | Parar cuando todo sea definición o teorema del curso. |
| 6 | Cadena final | Un renglón por paso, con la justificación entre paréntesis. |

**Regla dura:** si un renglón no lleva justificación, no se escribe. Si no hay justificación, es un supuesto y se marca como supuesto.

### 0.2 Ejemplo del formato (hasta dónde se desenvuelve)

Objetivo: $V(X+Y)=V(X)+V(Y)+2\,Cov(X,Y)$.

| Paso | Qué necesitamos | De dónde sale |
|---|---|---|
| 1 | $V(Z)=E(Z^2)-[E(Z)]^2$ | Ya conocido: `261014` §2.B. |
| 2 | $E[(X+Y)^2]=E(X^2)+2E(XY)+E(Y^2)$ | Álgebra + linealidad de $E$. |
| 3 | $E(XY)$ | Se despeja de la definición de covarianza (#3). |
| 4 | $Cov(X,Y)=E(XY)-E(X)E(Y)$ | Definición. |

Cadena:
$$
\begin{aligned}
V(X+Y) &= E[(X+Y)^2]-[E(X+Y)]^2 && \text{(definición de varianza)}\\
&= E(X^2)+2E(XY)+E(Y^2)-[E(X)+E(Y)]^2 && \text{(álgebra y linealidad)}\\
&= \big[E(X^2)-E(X)^2\big]+\big[E(Y^2)-E(Y)^2\big]+2\big[E(XY)-E(X)E(Y)\big] && \text{(reagrupar)}\\
&= V(X)+V(Y)+2Cov(X,Y) && \text{(definición de }V\text{ y }Cov\text{)}
\end{aligned}
$$

El último renglón **es** la definición; no hay fórmula nueva. Eso es «desenvolver hasta algo conocido».

### 0.3 Mapa de demostraciones del corte 3

| # | Qué demostramos | Necesitamos | Se reduce a (ya conocido) | Sesión |
|---|---|---|---|---|
| P1 | $X,Y$ independientes $\iff f_{X,Y}=f_X f_Y$ | definición de independencia de eventos; densidad conjunta; marginal | Fubini: $\iint_{A\times B}f_Xf_Y=\int_A f_X\int_B f_Y$ | #1 |
| P2 | $E\big[E(Y\mid X)\big]=E(Y)$ | definición de $E(Y\mid X=x)$; densidad condicional | $\int f_{X,Y}(x,y)\,dy=f_X(x)$ | #2 |
| P3 | $V(Y)=E\big[V(Y\mid X)\big]+V\big(E[Y\mid X]\big)$ | P2; $V(Z)=E(Z^2)-(EZ)^2$; linealidad | álgebra de $(Y-\mu)^2$ | #2 |
| P4 | $V(X+Y)=VX+VY+2Cov(X,Y)$ y $Cov=E(XY)-EX\,EY$ | definición de $V$ y $Cov$; linealidad | `261014` §2.B | #3 |
| P5 | $X,Y$ independientes $\Rightarrow E(XY)=E(X)E(Y)$ | P1 (factorización) | Fubini | #3 |
| P6 | suma de Poisson independientes es Poisson | FGM de Poisson; unicidad de la FGM | $m_{X+Y}=m_Xm_Y$ | #3 |
| P7 | suma de exponenciales iid es Gamma | FGM de la exponencial y de la Gamma | $m_{X+Y}=m_Xm_Y$ | #3 |
| P8 | combinación lineal de normales independientes es normal | FGM normal | $m_{\sum a_iX_i}(t)=\prod m_{X_i}(a_it)$ | #4 |
| P9 | ley débil (Chebyshev) | Chebyshev; $E\bar X=\mu$; $V\bar X=\sigma^2/n$ | definición de convergencia en probabilidad | #4 |
| P10 | el TCL estandarizado tiene media 0 y varianza 1 | linealidad de $E$ y $V$ | `261014` §2.B | #4 |

- **Completas (se escriben de memoria):** P1, P2, P3, P4, P5, P9.
- **Reconocimiento (enunciado + primer renglón + FGM):** P6, P7, P8, P10.

### 0.4 Reglas de cada sesión

1. **15–20 min de recuperación activa** sin apuntes (3–5 preguntas de la sesión anterior). Lo que no salga se anota y se repasa en el cierre.
2. **10 min de mini‑lección**: 3–5 fórmulas con su diccionario y un ejemplo mínimo.
3. **Bloques de 45–60 min**; pausa de 10 min entre bloques.
4. **Toda fórmula se deriva** con el MRD. No se acepta «la fórmula es».
5. **Cierre (10–15 min):** entregable + explicar en voz alta sin mirar.
6. **Prohibido:** «es obvio», saltar el paso intermedio, leer sin escribir.
7. **Repaso pasivo permitido:** 10–15 min antes de dormir con la hoja del día. Nada más.

---

## A. TABLA MAESTRA

| # | Fecha | Horas | Objetivo verificable | Temas (prioridad) | Práctica | Entregable | Checkpoint |
|---|---|---|---|---|---|---|---|
| 1 | lun 07/12 | 3,0 | Resolver sin apuntes: marginales desde una conjunta y decidir independencia con justificación. | 1.1–1.5 **(C/I)** · 1.6–1.7 **C** | 6 del banco + 2 construidos | Hoja A4: tabla conjunta, marginales, FDA por trozos, independencia, P1 | Con $f(x,y)$ dada: $f_X$, $f_{Y\mid X}$ y «¿independientes?» en < 10 min |
| 2 | mar 08/12 | 4,0 | Calcular $f_{Y\mid X}$, $E(Y\mid X=x)$ y $V(Y)$ por ley de varianza total, sin apuntes. | 3.1–3.2 **C/I** · 3.3–3.4 **C** · 3.5 **O** | 8 del banco + 2 construidos | Hoja A4: 5 ejercicios de condicional + P2 y P3 | $E(Y)$ por torre y $V(Y)$ por varianza total en < 10 min |
| 3 | jue 10/12 | 4,0 | Calcular $Cov$, $V(aX+bY)$, $\Sigma$ y la distribución de una suma, sin apuntes. | 1.8–1.10 **C/I** · 2.1–2.3 **C/I** | 13 del banco + 2 construidos | Hoja A4: 8 ejercicios + P4 y P5 + tabla de sumas | $V(2X-3Y)$ y «¿$X+Y\sim$?» en < 10 min |
| 4 | vie 11/12 | 5,0 | Estandarizar y aproximar con TCL + corrección, y enunciar los 3 tipos de convergencia. | 2.4–2.7 **C/I** · 4.1–4.7 **C/I** | 10 del banco + 3 construidos | Hoja A4: «TCL en 5 pasos» + 8 ejercicios + P9 y P10 | $P(S>c)$ con TCL y corrección en < 10 min |
| 5 | sáb 12/12 | 4,0 | Resolver un simulacro de 6 ítems en 2 h con ≥ 60 %. | Repaso integrador (sin temas nuevos) | Simulacro 1 + 3 de refuerzo | Simulacro corregido + tabla de 5 tipos de error | ≥ 60 % del simulacro |
| 6 | lun 14/12 | 3,25 | Tener la cheatsheet de 1 página y ≥ 70 % en el simulacro 2. | Síntesis (sin temas nuevos) | Simulacro 2 (5 ítems) | Cheatsheet 1 página + simulacro 2 corregido | Cheatsheet completa y ≥ 70 % |

**Leyenda:** **C** = crítico · **I** = importante · **O** = opcional.

> ⚠️ **Reloj vs. calendario:** las franjas suman $3+4+4+5+4+3{,}25=23{,}25$ h (10:00–12:00 + 14:00–15:15 del lunes 14 son 3,25 h, no 3,5). El plan respeta los relojes; los 15 min de diferencia quedan como colchón.

### A.1 Detalle de las sesiones

#### Sesión #1 — lunes 07/12, 10:00–13:00 (3 h)

| Hora | Bloque | Qué se hace |
|---|---|---|
| 10:00–10:30 | Diagnóstico | 5 ítems de la sección D.1, sin apuntes, cronometrado. |
| 10:30–10:40 | Corrección | Clasificar cada fallo: definición / identificación / cuenta / demostración. |
| 10:40–10:50 | Mini‑lección | Los 4 objetos: $f_{X,Y}$, $f_X$, $F_{X,Y}$, independencia. |
| 10:50–11:50 | Bloque 1 | Conjunta, marginales, FDA conjunta y $E[g(X,Y)]$ (1.6). 6 ejercicios del banco + 2 construidos. |
| 11:50–12:00 | Pausa | — |
| 12:00–12:45 | Bloque 2 | Independencia: definición, factorización, soporte no rectangular, P1. |
| 12:45–13:00 | Cierre | Entregable + explicar P1 en voz alta sin mirar. |

- **Qué demostramos y a qué se reduce:** P1. Lado «$\Leftarrow$»: integrar $f_Xf_Y$ sobre $A\times B$ y separar (Fubini). Lado «$\Rightarrow$»: derivar $F_{X,Y}(x,y)=F_X(x)F_Y(y)$ o usar rectángulos.
- **Material:** `261111_VECTORES_ALEATORIOS` §2, `261118_INDEPENDENCIA` §2; banco: conjunta/marginales (21 ejercicios) e independencia (5).
- **Prerrequisitos que se reactivan (10 min):** $f(x)=\int f(x,y)dy$; $F(x)=\int_{-\infty}^{x}f$; $E[g(X,Y)]=\iint g f$.

#### Sesión #2 — martes 08/12, 11:00–13:00 y 15:00–17:00 (4 h)

| Hora | Bloque | Qué se hace |
|---|---|---|
| 11:00–11:15 | Recall #1 | 3 preguntas sin apuntes (marginal, independencia, P1). |
| 11:15–11:25 | Mini‑lección | Condicional = rebanar la conjunta: $f_{Y\mid X}=f_{X,Y}/f_X$. |
| 11:25–12:20 | Bloque 1 | Densidad y FDA condicional. 5 ejercicios del banco. |
| 12:20–13:00 | Bloque 2 | Soporte no rectangular + 2 ejercicios situacionales. |
| 15:00–15:10 | Recall exprés | 2 preguntas: $f_{Y\mid X}$ y $E(Y\mid X=x)$. |
| 15:10–16:00 | Bloque 3 | Esperanza condicional: definición, propiedades, P2. |
| 16:00–16:40 | Bloque 4 | Ley de varianza total, P3. 3 ejercicios + 5 min de 3.5 (solo definición, opcional). |
| 16:40–16:50 | Pausa | — |
| 16:50–17:00 | Cierre | Entregable + P2 y P3 en voz alta. |

- **Qué demostramos y a qué se reduce:** P2 (torre) y P3 (varianza total). P2 se reduce a la definición de $E(Y\mid X=x)$ + marginal. P3 se reduce a P2 + $V(Z)=E(Z^2)-(EZ)^2$ + álgebra.
- **Material:** `261118_INDEPENDENCIA` §2 (condicional con densidad); Blanco cap. 6; banco: condicional (13 ejercicios).
- **Prerrequisito que se reactiva:** ley de probabilidad total y definición de esperanza.

#### Sesión #3 — jueves 10/12, 15:00–19:00 (4 h)

| Hora | Bloque | Qué se hace |
|---|---|---|
| 15:00–15:15 | Recall #2 | 3 preguntas: $f_{Y\mid X}$, torre, varianza total. |
| 15:15–15:25 | Mini‑lección | De dos variables a un vector: media, covarianza, matriz. |
| 15:25–16:20 | Bloque 1 | Covarianza, correlación, varianza de la suma, P4 y P5. 4 ejercicios. |
| 16:20–17:05 | Bloque 2 | Vector de medias, matriz $\Sigma$, normal multivariada, 1.9. 3 ejercicios. |
| 17:05–17:15 | Pausa | — |
| 17:15–18:05 | Bloque 3 | Convolución discreta y continua; sumas Poisson y exponencial; P6 y P7. |
| 18:05–18:50 | Bloque 4 | Drill integrado: 6 ejercicios del banco. |
| 18:50–19:00 | Cierre | Entregable + tabla de sumas en voz alta. |

- **Qué demostramos y a qué se reduce:** P4 (definición de $V$ + álgebra), P5 (P1 + Fubini), P6 y P7 (FGM + unicidad, solo reconocimiento).
- **Material:** `261125_COVARIANZA_CORRELACION`, `261130_VECTOR_MEDIAS_COVARIANZAS`, `261123_SUMAS_CONVOLUCION`; Blanco §5.3–§5.7; banco: covarianza (13) y sumas (23).
- **Prerrequisito que se reactiva:** $V(X)=E(X^2)-(EX)^2$ y $E(X+Y)=EX+EY$.

#### Sesión #4 — viernes 11/12, 13:00–18:00 (5 h)

| Hora | Bloque | Qué se hace |
|---|---|---|
| 13:00–13:15 | Recall #3 | 3 preguntas: $Cov$, $V(aX+bY)$, suma de Poisson. |
| 13:15–13:25 | Mini‑lección | La cadena que lleva al TCL: FGM de la suma → normal → estandarizar → $\Phi$. |
| 13:25–14:10 | Bloque 1 | FGM de la suma, combinaciones lineales de normales, media muestral, bloques. P8. |
| 14:10–14:55 | Bloque 2 | Convergencia (3 tipos), Chebyshev, ley débil (P9), ley fuerte (enunciado). |
| 14:55–15:05 | Pausa | — |
| 15:05–16:05 | Bloque 3 | TCL, estandarización (P10), aproximación normal, corrección $\pm0{,}5$. |
| 16:05–16:50 | Bloque 4 | Drill: 10 ejercicios del banco. |
| 16:50–17:00 | Pausa | — |
| 17:00–17:45 | Bloque 5 | 3 ejercicios situacionales tipo parcial (TCL + proporción + corrección). |
| 17:45–18:00 | Cierre de contenido | Mapa P1–P10 + hoja «TCL en 5 pasos». |

- **Qué demostramos y a qué se reduce:** P8 (FGM normal), P9 (Chebyshev + $V\bar X=\sigma^2/n$), P10 (linealidad). P6–P8 solo reconocimiento.
- **Material:** `261019_FGM_Y_VARIANZA`, `261109_NORMAL_Y_APROX_BINOMIAL`, `261123_SUMAS_CONVOLUCION`; Blanco cap. 7; banco: límites (20).
- **Prerrequisitos que se reactivan:** FGM, tabla $\Phi$, $E$ y $V$ de la normal, modelos discretos.

#### Sesión #5 — sábado 12/12, 09:00–13:00 (4 h)

| Hora | Bloque | Qué se hace |
|---|---|---|
| 09:00–09:20 | Recall global | 10 preguntas de definición, sin apuntes. |
| 09:20–11:20 | Simulacro 1 | 6 ítems, 2 h, sin apuntes, cronometrado. |
| 11:20–11:30 | Pausa | — |
| 11:30–12:15 | Corrección | Taxonomía de 5 errores (D.2) + reescribir 2 ítems fallados. |
| 12:15–12:50 | Refuerzo | 3 ejercicios cortos de los errores + mini‑lección de la fórmula implicada. |
| 12:50–13:00 | Cierre | Lista de «no sé» para el lunes. |

- **Sin temas nuevos.** El contenido se cerró en #4.

#### Sesión #6 — lunes 14/12, 10:00–12:00 y 14:00–15:15 (3,25 h reales)

| Hora | Bloque | Qué se hace |
|---|---|---|
| 10:00–10:45 | Cheatsheet | Escribir a mano la hoja de 1 página (sección E). No copiar: reconstruir. |
| 10:45–12:00 | Simulacro 2 | 5 ítems, 75 min, un ítem por cada error del simulacro 1. |
| 12:00–14:00 | Pausa | Almuerzo. No estudiar tema nuevo. |
| 14:00–14:35 | Corrección | Corregir y comparar con el simulacro 1. |
| 14:35–15:00 | Repaso | Solo lo fallado + logística (calculadora, tabla $\Phi$, lápiz). |
| 15:00–15:15 | Salida | Camino al examen. |

- **Sin temas nuevos.** El examen es a las 16:00.

---

## B. MAPA DE COBERTURA

**Leyenda:** **V** = se ve · **P** = se practica · **R** = se repasa (n.º de sesión).

| Tema (plan de asignatura) | Prioridad | V | P | R | Fuente |
|---|---|---|---|---|---|
| 1.1 Vector aleatorio (definición, recorrido) | I | 1 | 1 | 5 | `261111` |
| 1.2 Distribución conjunta (masa y FDA) | C | 1 | 1 | 5, 6 | `261111` |
| 1.3 Densidad conjunta | C | 1 | 1 | 5, 6 | `261111` |
| 1.4 Distribuciones marginales | C | 1 | 1 | 5, 6 | `261111` |
| 1.5 FDA conjunta | I | 1 | 1 | 6 | `261111` |
| 1.6 Valor esperado de una función de vector | C | 1 | 1, 3 | 5 | `261111` |
| 1.7 Independencia (criterio y factorización) | C | 1 | 1 | 5, 6 | `261118` |
| 1.8 Covarianza y correlación | C | 3 | 3 | 5, 6 | `261125` |
| 1.9 Caracterización de vectores | I | 3 | 3 | 6 | `261130` |
| 1.10 Normal multivariada | C | 3 | 3 | 5, 6 | `261130` |
| 2.1 Suma de variables discretas (convolución) | I | 3 | 3 | 6 | `261123` |
| 2.2 Suma de variables continuas (convolución) | C | 3 | 3 | 5, 6 | `261123` |
| 2.3 Sumas de Poisson y exponenciales | C | 3 | 3 | 5, 6 | `261123` |
| 2.4 FGM de la suma | I | 4 | 4 | 6 | `261019`, `261123` |
| 2.5 Combinaciones lineales de normales | C | 4 | 4 | 5, 6 | `261123` |
| 2.6 Distribución de la media muestral | C | 4 | 4 | 5, 6 | `261123` |
| 2.7 Independencia de bloques disjuntos | I | 4 | 4 | 6 | `261123` |
| 3.1 Función de densidad condicional | C | 2 | 2 | 5, 6 | Blanco cap. 6 |
| 3.2 Función de distribución condicional | I | 2 | 2 | 6 | Blanco cap. 6 |
| 3.3 Valor esperado condicional | C | 2 | 2 | 5, 6 | Blanco cap. 6 |
| 3.4 Propiedades (torre y varianza total) | C | 2 | 2 | 5, 6 | Blanco cap. 6 |
| 3.5 Esperanza condicional dada una sigma‑álgebra | O | 2 | 2 | 6 | Blanco cap. 6 |
| 4.1 Convergencia en probabilidad | C | 4 | 4 | 5, 6 | Blanco cap. 7 |
| 4.2 Convergencia en distribución | I | 4 | 4 | 6 | Blanco cap. 7 |
| 4.3 Convergencia casi segura | I | 4 | 4 | 6 | Blanco cap. 7 |
| 4.4 Ley débil de los grandes números | C | 4 | 4 | 5, 6 | Blanco cap. 7 |
| 4.5 Ley fuerte (solo enunciado) | I | 4 | 4 | 6 | Blanco cap. 7 |
| 4.6 Teorema central del límite | C | 4 | 4 | 5, 6 | Blanco cap. 7 |
| 4.7 Aproximación normal y corrección $\pm0{,}5$ | C | 4 | 4 | 5, 6 | `261109` |

**Prerrequisitos que se reactivan (no se enseñan de cero):**

| Herramienta | Dónde se reactiva | Para qué |
|---|---|---|
| $E[g(X)]$, $V(X)=E(X^2)-(EX)^2$ | #1 (10 min), #3 | Todo el capítulo 5 |
| Modelos: normal, Poisson, exponencial/Gamma, binomial | #1 y #4 (10 min) | Sumas y TCL |
| FGM y unicidad | #4 | Sumas de Poisson/exponenciales |
| Tabla $\Phi$ y estandarización | #4, #6 | TCL y aproximación |
| Probabilidad condicional de eventos (cap. 1) | #2 | Definición de densidad condicional |

> **Ningún tema evaluable queda sin práctica.** 3.5 se practica con 1 ejercicio de reconocimiento; si el tiempo aprieta, es lo primero que se sacrifica (F).

### B.2 Radar del corte 3 (para identificar antes de calcular)

| Si el enunciado dice… | Es | Fórmula base | Sesión |
|---|---|---|---|
| «conjunta», «marginal», «¿son independientes?» | cap. 5 | $f_X(x)=\int f_{X,Y}(x,y)\,dy$ | #1 |
| «dado que $X=x$» con densidad conjunta | condicional | $f_{Y\mid X}(y\mid x)=\dfrac{f_{X,Y}(x,y)}{f_X(x)}$ | #2 |
| «calcule $E(Y\mid X=x)$» | esperanza condicional | $\int y\,f_{Y\mid X}(y\mid x)\,dy$ | #2 |
| «varianza de una suma», «covarianza» | cap. 5 | $V(X+Y)=VX+VY+2Cov$ | #3 |
| «suma de Poisson / exponenciales / normales» | cap. 5 §5.4 | FGM o convolución | #3, #4 |
| «media muestral» | cap. 5 | $\bar X\sim N(\mu,\sigma^2/n)$ | #4 |
| «aproxime $P(S\le k)$» con $n$ grande | TCL | $z=\dfrac{k-n\mu}{\sigma\sqrt n}$ (+$\pm0{,}5$ si es discreta) | #4 |
| «convergencia», «ley de los grandes números» | cap. 7 | Chebyshev / definiciones | #4 |

---

## C. HITOS

| Al terminar… | Debe estar cerrado |
|---|---|
| **07/12** | Conjunta → marginales → FDA por trozos. Decidir independencia con factorización. P1 escrita de memoria. |
| **08/12** | $f_{Y\mid X}$, $F_{Y\mid X}$, $E(Y\mid X=x)$, torre y varianza total. P2 y P3 de memoria. |
| **10/12** | $Cov$, $\rho$, $V(aX+bY)$, $\Sigma$, normal multivariada. Convolución y sumas Poisson/exponencial. P4 y P5. |
| **11/12** | **Contenido cerrado.** TCL + corrección, 3 convergencias, ley débil (P9), media muestral. Hoja «TCL en 5 pasos». |
| **12/12** | Simulacro 1 corregido, ≥ 60 %, tabla de errores con los 3 refuerzos hechos. |
| **14/12** | Cheatsheet de 1 página + simulacro 2 ≥ 70 %. Listo para las 16:00. |

---

## D. DIAGNÓSTICO Y SIMULACROS

### D.1 Diagnóstico de la sesión #1 (30 min, sin apuntes)

| # | Ítem | Qué mide | Respuesta |
|---|---|---|---|
| D1 | Tabla conjunta: $P(0,0)=0{,}1$, $P(0,1)=0{,}2$, $P(1,0)=0{,}3$, $P(1,1)=0{,}4$. Halle marginales y diga si $X,Y$ son independientes. | Conjunta/marginal | $P(X{=}0)=0{,}3$, $P(X{=}1)=0{,}7$; $P(Y{=}0)=0{,}4$, $P(Y{=}1)=0{,}6$; $0{,}3\cdot0{,}4=0{,}12\neq0{,}1$ → **no** independientes. |
| D2 | $f(x,y)=c$ en $0<x<y<1$. Halle $c$, $f_X$, $f_{Y\mid X}$ y $E(Y\mid X=x)$. | Condicional | $c=2$; $f_X(x)=2(1-x)$; $f_{Y\mid X}(y\mid x)=\dfrac{1}{1-x}$; $E(Y\mid X=x)=\dfrac{1+x}{2}$. |
| D3 | $V(X)=4$, $V(Y)=9$, $Cov(X,Y)=2$. Calcule $V(2X-3Y)$. | Covarianza/varianza de suma | $73$. |
| D4 | $X_i$ iid exponenciales con media 5; $S=\sum_{i=1}^{100}X_i$. Aproxime $P(S>550)$. | TCL | $z=1$; $P\approx1-\Phi(1)=0{,}1587$. |
| D5 | Demuestre: si $X,Y$ independientes, $E(XY)=E(X)E(Y)$. | Demostración | $E(XY)=\iint xy f_Xf_Y=\int xf_X\int yf_Y=E(X)E(Y)$. |

**Puntuación:** 2 puntos por ítem (0 = no empieza; 1 = plantea y no termina; 2 = correcto). Total 10.

| Resultado | Qué se hace |
|---|---|
| **0–3** | Plan B «nivel cero»: #1 y #2 con definición + 1 ejemplo mínimo; se elimina 3.5, la FDA conjunta formal y la prueba de la ley fuerte; se añaden 20 min de repaso de conjunta en #3. |
| **4–6** | Plan normal. |
| **7–10** | Se recortan 20 min de #1 (repaso de vectores) y se pasan a práctica de condicional/TCL. |

### D.2 Simulacros

| Simulacro | Cuándo | Duración | Composición | Condiciones |
|---|---|---|---|---|
| **1** | sáb 12/12, 09:20–11:20 | 120 min | 6 ítems: 2 demostraciones (P1–P5, P9), 2 de cálculo (condicional, covarianza/sumas), 2 situacionales (TCL con corrección; vector de medias/normal multivariada). | Sin apuntes, cronometrado, calculadora y tabla $\Phi$. |
| **2** | lun 14/12, 10:45–12:00 | 75 min | 5 ítems: 1 por cada tipo de error del simulacro 1 + 1 demostración + 1 TCL. | Igual. |

**Corrección (taxonomía de 5 errores):**

| Código | Error | Qué se hace |
|---|---|---|
| E1 | No identifiqué el objeto (conjunta, condicional, suma, TCL). | Volver al Radar B.2 y repetir 2 ítems de identificación. |
| E2 | Parámetro o unidad mal (tasa por hora vs minuto, $n$ vs $k$). | Reescribir el enunciado con unidades y parámetros subrayados. |
| E3 | Definición mal aplicada (usé $f_X$ donde iba $f_{Y\mid X}$). | MRD desde la definición, en 3 renglones. |
| E4 | Cuenta (integral, exponente, $\Phi$). | Repetir la cuenta en cadena, sin calculadora. |
| E5 | No justifiqué el paso. | Reescribir el ejercicio con justificación por renglón. |

**Con los errores:** 3 ejercicios cortos del mismo tipo en el refuerzo de #5 y se incluyen en el simulacro 2. Comparación obligatoria: qué error se repitió y cuál se eliminó.

---

## E. CHEATSHEET FINAL (1 página, se escribe el 14/12 de 10:00 a 10:45)

**Bloque A — Vectores.** $f_{X,Y}$; $f_X=\int f_{X,Y}dy$; independencia $\iff f_{X,Y}=f_Xf_Y$; $E[g]=\iint g f$; $Cov=E(XY)-EX\,EY$; $\rho=\frac{Cov}{\sigma_X\sigma_Y}$; $\Sigma$; $E(AX+b)=A\mu+b$; $Cov(AX)=A\Sigma A^{T}$; normal multivariada (densidad, marginal, independencia $\iff\Sigma$ diagonal).

**Bloque B — Condicional.** $f_{Y\mid X}=\frac{f_{X,Y}}{f_X}$; $F_{Y\mid X}$; $E(Y\mid X=x)$; torre $E[E(Y\mid X)]=E(Y)$; ley de varianza total $V(Y)=E[V(Y\mid X)]+V(E[Y\mid X])$.

**Bloque C — Sumas.** Convolución discreta $\sum_x p_X(x)p_Y(s-x)$; continua $\int f_X(x)f_Y(s-x)dx$; Poisson + Poisson = Poisson; exponenciales iid → Gamma$(n,\lambda)$; $m_{X+Y}=m_Xm_Y$; combinación lineal de normales independientes es normal; $\bar X\sim N(\mu,\sigma^2/n)$.

**Bloque D — Límites.** 3 convergencias y relaciones; Chebyshev $P(\lvert Z-\mu\rvert\ge\varepsilon)\le\frac{\sigma^2}{\varepsilon^2}$; ley débil; TCL $Z_n=\frac{S_n-n\mu}{\sigma\sqrt n}\to N(0,1)$; corrección $\pm0{,}5$; tabla $\Phi$: $0{,}5\to0{,}6915$, $1\to0{,}8413$, $1{,}28\to0{,}8997$, $1{,}645\to0{,}95$, $1{,}96\to0{,}975$, $2\to0{,}9772$, $2{,}33\to0{,}99$, $2{,}58\to0{,}995$.

**Además:** el Radar B.2 (8 filas) y «mis 5 errores» del simulacro 1. Todo cabe en una cara; si no cabe, se recorta la prosa, no las fórmulas.

---

## F. PLAN B

| Escenario | Qué se recorta | Qué NO se toca |
|---|---|---|
| **B‑1. Se cae la franja #1 (hoy).** | El diagnóstico pasa a #2 (15 min) y los vectores se reparten entre #2 y #3. Se elimina 3.5 y la FDA conjunta formal. | Condicional, TCL, covarianza/varianza de suma, simulacro 1, cheatsheet. |
| **B‑2. Se cae #2 o #3.** | El contenido perdido se reubica en la siguiente; se recorta la práctica, no la teoría. Se elimina 3.5. | Los 4 bloques críticos. |
| **B‑3. Un tema se atasca (> 30 min).** | Regla de los 3 renglones: definición, ejemplo mínimo, seguir. Se marca para el simulacro. | No se aborta la sesión. |
| **B‑4. Diagnóstico ≤ 3/10.** | #1 y #2 con definición + 1 ejemplo; se elimina 3.5, la prueba de la ley fuerte y la prueba del TCL. | Condicional, TCL operativo, covarianza. |
| **B‑5. El final es acumulativo (caps. 2–7).** | Se quitan 45 min de #4 (pruebas P9/P10) y #5 empieza con 90 min de «rescate caps. 2–4»: tabla de modelos, momentos, transformación de VA. | TCL, condicional, simulacro 1, cheatsheet. |
| **B‑6. Faltan ≤ 2 días.** | Solo #4, #5 y #6. Se sacrifican 3.5, 2.1, 2.4, 4.3, 4.5 y P6–P8. | TCL, condicional, covarianza, simulacro 1. |

**Nunca se toca:** TCL + corrección, densidad y esperanza condicional, covarianza/varianza de la suma, independencia/factorización, simulacro 1 y cheatsheet final.

---

## G. CHECKLIST DE SEGUIMIENTO

**Sesiones**

- [ ] #1 (07/12, 3 h) — diagnóstico + vectores + P1
- [ ] #2 (08/12, 4 h) — condicional + P2/P3
- [ ] #3 (10/12, 4 h) — covarianza/matriz/normal multivariada + convolución/sumas
- [ ] #4 (11/12, 5 h) — media muestral + convergencias + TCL
- [ ] #5 (12/12, 4 h) — simulacro 1 + corrección
- [ ] #6 (14/12, 3,25 h) — cheatsheet + simulacro 2

**Entregables**

- [ ] #1: hoja con tabla conjunta, marginales, FDA, independencia y P1
- [ ] #2: 5 ejercicios de condicional + P2 y P3
- [ ] #3: 8 ejercicios + P4 y P5 + tabla de sumas
- [ ] #4: «TCL en 5 pasos» + 8 ejercicios + P9 y P10
- [ ] #5: simulacro 1 corregido + tabla de errores
- [ ] #6: cheatsheet 1 página + simulacro 2 corregido

**Demostraciones de memoria**

- [ ] P1 independencia ⇔ factorización
- [ ] P2 torre
- [ ] P3 varianza total
- [ ] P4 varianza de la suma
- [ ] P5 $E(XY)=EX\,EY$
- [ ] P9 ley débil

**Materiales (dejar listos el 13/12)**

- [ ] Calculadora con batería
- [ ] Tabla $\Phi$ impresa
- [ ] 4 hojas A4 + lápiz + borrador + regla
- [ ] Cheatsheet final (1 página, escrita a mano)

---

## H. SUPUESTOS Y FALTANTES

| # | Supuesto | Estado | Qué necesito para afinar |
|---|---|---|---|
| 1 | El final cubre **solo el corte 3** (caps. 5–7). | SUPUESTO | Confirmar con el profe o el programa. Si es acumulativo → B‑5. |
| 2 | El examen incluye **al menos una demostración** y **un ítem de TCL**. | SUPUESTO | Parciales viejos. Si no hay demostraciones → recortar P1–P3 y ganar 60 min de cálculo. |
| 3 | No hay cheatsheet de condicional ni de teoremas límite: se construyen en #2 y #4. | VERIFICADO (no existen archivos) | Nada. |
| 4 | El profe sigue el plan de asignatura (Blanco caps. 5–7). | SUPUESTO | Programa detallado del corte 3. |
| 5 | El banco `probabilidad_corte3_mathly.json` cubre el corte 3: 102 ejercicios, 17 demostraciones, 13 contraejemplos. | VERIFICADO | Nada. |
| 6 | La clase del 09/12 (16:00) choca con CEDO; si no asistes, #4 cubre TCL. | SUPUESTO | Confirmar hora del parcial de CEDO. |
| 7 | Faltan transcripciones de las clases 30/11–09/12 y parciales viejos. | VERIFICADO | Enviarlos si existen; el plan no los necesita para arrancar. |

---

## ✅ DECISIONES QUE DEBES VALIDAR ANTES DE ARRANCAR

1. **Alcance:** ¿el final es solo corte 3 (caps. 5–7) o acumulativo? — cambia 45 min de #4 y el simulacro 1.
2. **Franja de hoy:** ¿usas la franja #1 completa (10:00–13:00) o ya la diste por perdida? — si la diste por perdida, activo B‑1 y el plan sigue en pie.
3. **Demostraciones:** ¿el profe pide demostraciones formales o solo cálculo? — si solo cálculo, recorto P1–P3 y gano 60 min de práctica.
4. **Clase del miércoles 09/12:** ¿asistes a las 16:00 o choca con CEDO? — si no asistes, no pasa nada: #4 lo cubre.
5. **Material viejo:** ¿tienes parciales viejos o el programa del corte 3? — con eso ajusto el simulacro 1 al estilo exacto.
