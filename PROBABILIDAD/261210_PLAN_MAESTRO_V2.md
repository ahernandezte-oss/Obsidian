# 🎯 PLAN MAESTRO v2 — PARCIAL FINAL DE PROBABILIDAD (modo cero)

> **🧾 FICHA**
> - **Actualizado:** jueves 10/12/2026, 16:50 (America/Bogota).
> - **Examen:** lunes **14/12/2026, 16:00**, escrito.
> - **Franjas que quedan:** #3 hoy 16:30–19:00 (2,5 h) · #4 vie 13:00–18:00 (5 h) · #5 sáb 09:00–13:00 (4 h) · #6 lun 10:00–12:00 y 14:00–15:15 (3,25 h reales).
> - **Presupuesto:** 150 + 300 + 240 + 195 = **885 min = 14 h 45 min**. El prompt dice 15 h; los 15 min de diferencia son el colchón de #6 (2 h + 1,25 h = 3,25 h, no 3,5 h).
> - **Alcance:** corte 3 = Blanco caps. **5** (vectores), **6** (condicional) y **7** (teoremas límite). Los caps. 2–4 se usan solo como herramientas.
> - **Premisa:** hoy se enseña **desde cero**. Ninguna fórmula se usa sin haber escrito antes qué significa, cuándo se usa y qué datos necesita. **Nada de demostraciones:** todo se aprende resolviendo situaciones como las del profesor.
> - **Meta:** **3 seguro** con tabla + normal; **5** con densidad, control e interpretación.
> - **El domingo 13/12 no se toca:** es el único día de Álgebra y Conjuntos antes del 15/12.

---

## 0. LO QUE YA SÉ DE TI (diagnóstico acumulado)

### 0.1 Fortalezas (con evidencia del intento 1)

| Fortaleza | Evidencia | Cómo la uso |
|---|---|---|
| Integración de polinomios | Todas las primitivas y evaluaciones del intento 1 están bien. | Avanzo rápido en la mecánica y gasto el tiempo en planteamiento. |
| Normalización y marginal de $X$ | En el triángulo: $c=1$, $f_X=2(1-x)$, $f_Y=2y$ correctas. | Punto de apoyo para introducir soportes difíciles. |
| Esperanzas | $E(X)=1/3$, $E(Y)=2/3$, $E(XY)=1/4$ y $1/3$ correctas. | Puedo combinar con covarianza sin repasar la integral. |
| Dibujo del soporte | Triángulo dibujado y límites anotados. | Insistir en dibujar **antes** de integrar. |
| Reproducción de ejemplos guiados | Rehízo el ejemplo del triángulo completo. | El ejemplo guiado funciona; hay que variar el soporte. |
| Micro-simulacro | $c=1$, $f_X=2x$, $f_Y=1/2$, punto $(0{,}2;0{,}5)$ perfecto. | Prueba de que puedes hacerlo sin prisa. |

### 0.2 Errores activos y estrategia

| Código | Error | Evidencia | Estrategia que aplico desde hoy |
|---|---|---|---|
| **L1** | Límites de $f_Y$ cuando el soporte no es rectangular | $f_Y=3$ en vez de $3(1-y)^2$. | Protocolo de 3 renglones: desigualdades → despejar → dibujar. |
| **L2** | Cambiar el límite de un evento a mitad de la integral | $P(X<1/2)$ pasó de $\int_0^{1/2}$ a $\int_0^1$ y dio 1. | Recuadrar los límites del evento y escribir «no se cambian». |
| **V1** | Verificación decorativa | ✓ sobre $f_Y=3$ y sobre $P=1$. | Semáforo de 3 chequeos que **puedan fallar**: densidad integra 1, $P\in[0,1]$, esperanza en rango. |
| **I1** | Definición formal de independencia ausente | «No tengo ni idea» con densidades. | Definición primero, antes del árbol de decisión. |
| **I2** | Punto de refutación inválido | $(0{,}2;0{,}2)$ en la frontera $x=y$. | Antes de evaluar: escribir las desigualdades y marcar «válido / no válido». |
| **P1** | Producto de esperanzas incompleto | Comparó $1/3$ con $7/12$, no con $49/144$. | Escribir $(E X)(E Y)$ con paréntesis y multiplicar en el mismo renglón. |
| **N1** | Notación ambigua | $f(0{,}2)$ por $f_X(0{,}2)$. | Subíndice siempre: $f_{X,Y}$, $f_X$, $f_Y$. |
| **M1** | No deriva el modelo condicional desde la conjunta | $Y\mid X\sim U(0,x)$ sin $f_{X,Y}$. | Ningún ejemplo condicional sin conjunta: escribir $f_{X,Y}$, $f_X$, dividir. |

### 0.3 Estrategias para mí (el que enseña)

1. **Modo cero:** cada fórmula se abre en 3 pasos — qué dice, cuándo se usa y qué datos necesita — antes de usarla.
2. **Un ejemplo guiado copiado a mano** antes de cualquier ejercicio solo. Sin excepción.
3. **Glosa que da el camino, no el resultado:** la nota del margen solo se lee cuando el estudiante está trabado.
4. **Tiempo visible en todo:** cada bloque, cada lectura, cada ejemplo y cada ejercicio con su franja y su minuto. Si no cuadra la suma, el bloque está mal diseñado.
5. **Método inverso:** destino (qué piden) → requisitos (qué fórmula los da) → cadena hacia atrás → cálculo → verificación.
6. **Límites con protocolo de 3 renglones** y **límite congelado** en cada integral de evento.
7. **Semáforo de plausibilidad** al final de cada ejercicio: 3 chequeos que puedan fallar.
8. **Errores como warm-up:** los primeros 10 min de cada sesión son 2–3 ejercicios cortos del error anterior, con números nuevos.
9. **Dificultad creciente:** 2–3 de reconocimiento, 2–3 de cálculo, 1 final tipo parcial contextualizado.
10. **Una línea de «cómo lo replico»** al final de cada ejercicio: el estudiante escribe el algoritmo mental, no solo el resultado.
11. **Máximo 2 temas por sesión.** Si no cabe, se parte; no se comprime.
12. **Estilo del profesor:** 100 % situaciones aplicadas; comparar dos afirmaciones, elegir fórmula, numérica con distractores. **Nada de demostraciones:** el examen premia traducción, cálculo y comparación.
13. **Ejemplo guiado completo:** cada guiado lleva caja de herramientas, destino, paso a paso, chequeo, interpretación y algoritmo de replicación. Es el formato que se repite en todas las sesiones.

### 0.4 Formato obligatorio de cada ejemplo guiado

| Parte | Qué contiene | Para qué |
|---|---|---|
| Caja de herramientas | Todas las fórmulas y definiciones que se usan en el ejemplo, con diccionario. | No buscar en otra parte; todo queda a la vista. |
| ¿De dónde sale? | Explicación en palabras del origen de la fórmula y de cada término. | No ejecutar a ciegas; entender qué se está usando. |
| Destino | Qué piden y qué fórmula final lo calcula. | No calcular a ciegas. |
| Paso a paso | Cada paso con herramienta, por qué, cuenta y chequeo. | Aprender el procedimiento, no solo el número. |
| Chequeo | Un número o una cota que pueda fallar. | Detectar errores antes de entregar. |
| Interpretación | Qué significa el resultado en la situación. | Responder como pide el profesor. |
| Algoritmo de replicación | Los pasos numerados para otro enunciado. | Transferir a un ejercicio nuevo. |

### 0.5 Ruta 3 → 5

| Para asegurar el **3** | Para llegar al **5** |
|---|---|
| Tabla: marginales, $\Cov$, $\rho$, $V(aX+bY)$ (E1). | Densidad con soporte no rectangular: $\Cov$ y $\rho$ (E2). |
| Normal: leer $\mu,\sigma,\rho$ y una condicional (E3). | Ítem aplicado completo de 3 numerales, con interpretación (E3). |
| Dos afirmaciones: distinguir $\Cov=0$ de independencia (control). | Justificar las dos afirmaciones con un contraejemplo o una factorización (control). |
| Fórmulas y cuentas sin error. | Cero errores de cuenta y chequeo escrito en cada ejercicio. |

**Regla:** el 3 se asegura con E1 y E3; el 5 se construye con E2, el control y la interpretación. No se trata de hacer más ejercicios: se trata de hacer bien esas dos columnas.

---

## A. TABLA MAESTRA

| # | Fecha | Horas | Objetivo verificable | Temas (prioridad) | Práctica | Entregable | Checkpoint |
|---|---|---|---|---|---|---|---|
| **3** | jue 10/12 | 2,5 | Resolver situaciones de $\Cov$, $\rho$, $V(aX+bY)$ y normal bivariada; resolver un ítem aplicado de 3 numerales. | Cov/$\rho$/combinaciones **C** · normal bivariada **C** · $\Sigma$ **I** | 2 guiados largos + 3 ejercicios | Tarjeta de 5 líneas + E1–E3 + registro de errores | $V(2X-3Y)$ y $P(X<65\mid Y=30)$ en < 10 min |
| **4** | vie 11/12 | 5,0 | Distribuir sumas (convolución, Poisson, Gamma, normal) y usar la FGM; calcular la distribución de la media muestral. | Sumas **C** · FGM **I** · combinaciones de normales **C** · media muestral **C** | 8 ejercicios + 4 aplicados | Tabla de sumas + 6 ejercicios + 2 aplicados | «¿$X+Y\sim$?» y $V(aX+bY)$ en < 10 min |
| **5** | sáb 12/12 | 4,0 | Aproximar con TCL (con corrección), enunciar Chebyshev/ley débil y resolver un mini-simulacro. | Convergencia **I** · Chebyshev/ley débil **C** · TCL **C** · corrección **C** | 8 ejercicios + mini-simulacro 30 min | «TCL en 5 pasos» + mini-simulacro corregido | $P(S>c)$ con TCL y corrección en < 10 min |
| **6** | lun 14/12 | 3,25 | Simulacro final ≥ 65 % y cheatsheet de 1 página escrita de memoria. | Síntesis (sin temas nuevos) | Simulacro 90 min + corrección | Simulacro corregido + cheatsheet | ≥ 65 % y cheatsheet completa |

**Leyenda:** **C** = crítico · **I** = importante · **O** = opcional (hoy no se usa).

### A.1 Detalle de la sesión #3 (hoy, 150 min)

| Hora | Bloque | Qué haces | Min |
|---|---|---|---|
| 16:30–16:35 | 0 | Protocolo, objetivo y materiales | 5 |
| 16:35–16:45 | 0 | Diagnóstico escrito, sin apuntes (4 ítems) | 10 |
| 16:45–17:00 | 1 | Radar de identificación + definiciones para copiar | 15 |
| 17:00–17:35 | 2 | **Ejemplo guiado 1:** caja de herramientas, tabla, Cov, $\rho$, $V(2X-3Y)$ | 35 |
| 17:35–17:45 | — | Pausa | 10 |
| 17:45–18:20 | 3 | **Ejemplo guiado 2:** normal bivariada 6.19, condicional y probabilidad | 35 |
| 18:20–18:35 | 3 | E1 (6) + E2 (9), solo | 15 |
| 18:35–18:50 | 3 | E3 tipo parcial 6.20, solo | 15 |
| 18:50–18:55 | 4 | Control tipo parcial: dos afirmaciones | 5 |
| 18:55–19:00 | 4 | Cierre: registro de errores y tarjeta de 5 líneas | 5 |
| | | **Suma** | **150** |

> **Tiempos reales de esta sesión:** los guiados tomaron 45–50 min cada uno; E1/E2 no alcanzaron y E3 quedó incompleto. La tabla de arriba es el plan; la lección está en A.5. Para repetir #3: un guiado + un ejercicio, no dos guiados + tres ejercicios.

### A.2 Detalle de la sesión #4 (viernes, 300 min)

| Hora | Bloque | Qué haces | Min |
|---|---|---|---|
| 13:00–13:20 | Reparación | Signo de $V(aX+bY)$, estandarización y términos de la condicional (con las dudas de hoy) | 20 |
| 13:20–14:05 | Guiado 1 | Sumas discretas: convolución, Poisson, binomial | 45 |
| 14:05–14:50 | Guiado 2 | Sumas continuas: convolución, exponencial → Gamma | 45 |
| 14:50–15:00 | — | Pausa | 10 |
| 15:00–15:45 | Guiado 3 | Combinaciones lineales de normales y media muestral | 45 |
| 15:45–16:30 | Ejercicios | 3 ejercicios aplicados, solo | 45 |
| 16:30–16:40 | — | Pausa | 10 |
| 16:40–17:20 | FGM | Mini-lección + tabla de sumas + 2 ejercicios | 40 |
| 17:20–17:50 | Drill | 4 ítems cronometrados, sin apuntes | 30 |
| 17:50–18:00 | Cierre | Tabla de sumas + registro de errores | 10 |
| | | **Suma** | **300** |

### A.3 Detalle de la sesión #5 (sábado, 240 min)

| Hora | Bloque | Qué haces | Min |
|---|---|---|---|
| 09:00–09:10 | Recall | 3 preguntas de #4, sin apuntes | 10 |
| 09:10–09:20 | Mini-lección | Mapa: convergencia → Chebyshev → ley débil → TCL | 10 |
| 09:20–10:00 | Bloque 1 | Markov → Chebyshev → ley débil: definición, desigualdad, ejemplo | 40 |
| 10:00–10:40 | Bloque 2 | TCL: estandarización y uso de $\Phi$ | 40 |
| 10:40–10:50 | — | Pausa | 10 |
| 10:50–11:30 | Bloque 3 | TCL con corrección $\pm0{,}5$ y aplicados | 40 |
| 11:30–12:10 | Bloque 4 | 4 ejercicios aplicados (proporción, suma, media) | 40 |
| 12:10–12:20 | — | Pausa | 10 |
| 12:20–12:50 | Mini-simulacro | 4 ítems: Cov, normal, suma, TCL | 30 |
| 12:50–13:00 | Cierre | Corrección rápida + registro | 10 |
| | | **Suma** | **240** |

### A.4 Detalle de la sesión #6 (lunes, 195 min reales + 15 de colchón)

| Hora | Bloque | Qué haces | Min |
|---|---|---|---|
| 10:00–10:10 | Recall | 5 definiciones de memoria (Cov, $\rho$, normal, suma, TCL) | 10 |
| 10:10–11:40 | Simulacro 2 | 6 ítems, 90 min, sin apuntes | 90 |
| 11:40–12:00 | Corrección 1 | Ítems 1–3, taxonomía de errores | 20 |
| 12:00–14:00 | — | Almuerzo; no estudiar tema nuevo | — |
| 14:00–14:35 | Corrección 2 | Ítems 4–6 + rehacer 2 ítems fallados | 35 |
| 14:35–14:55 | Cheatsheet | Escribir la hoja de 1 página de memoria | 20 |
| 14:55–15:15 | Repaso | Solo lo fallado + logística (calculadora, $\Phi$, lápiz) | 20 |
| | | **Suma** | **195** |

> Los 15 min hasta las 15:30 quedan como colchón. No se usa contenido nuevo: el examen es a las 16:00.

### A.5 Lecciones de la sesión 3 (tiempos reales)

| Bloque | Planeado | Real observado | Ajuste |
|---|---|---|---|
| Diagnóstico | 10 min | 10 min | Bien. |
| Radar + definiciones | 15 min | 20 min | La copia a mano toma más; dar 20. |
| Ejemplo guiado 1 | 35 min | 45–50 min | Dar 45 y recortar un ejercicio. |
| Pausa | 10 min | 10 min | Bien. |
| Ejemplo guiado 2 | 35 min | 50 min | Dar 50 si el tema es nuevo. |
| E1/E2 | 15 min | no alcanzó | Un solo ejercicio de 20 min. |
| E3 | 15 min | incompleto | 25 min mínimo para un ítem de 3 numerales. |
| Control + cierre | 10 min | no alcanzó | 10 min. |

**Conclusión:** en 2,5 h no caben dos guiados de 35 + tres ejercicios. Con este ritmo, una sesión de 2,5 h debe ser **un guiado de 45 min + un ejercicio de 20 min**, o dos guiados y **cero** ejercicios. Para #3 se intentó demasiado; el contenido se defendió, pero el tiempo no.

**Para #4:** empezar con 20 min de reparación de los huecos de hoy (signo de $V(aX+bY)$, estandarización y términos de la condicional) antes de sumas. Ajustar los bloques a 45 min máximo.

---

## B. MAPA DE COBERTURA

**Leyenda:** **V** = se ve · **P** = se practica · **R** = se repasa (n.º de sesión).

| Tema (corte 3) | Prioridad | V | P | R |
|---|---|---|---|---|
| 1.1 Vector aleatorio y distribución conjunta | I | #1/#2 | #3 diagnóstico, #5 mini-simulacro | #6 |
| 1.2 Marginales | C | #1/#2 | #3 diagnóstico, #5 | #6 |
| 1.3 Densidad/FDA condicional | C | #2 | #4 recall, #5 mini-simulacro | #6 |
| 1.4 Esperanza condicional y torre | C | #2 | #4 recall, #5 mini-simulacro | #6 |
| 1.5 Independencia y factorización | C | #1/#2 | #3 diagnóstico, #4 sumas | #5, #6 |
| 1.6 $E[g(X,Y)]$ | C | #1/#2 | #3 (Cov), #4 (sumas) | #5, #6 |
| 1.7 Covarianza y correlación | C | #3 | #3 (E1, guiado 1) | #5, #6 |
| 1.8 $V(aX+bY)$ | C | #3 | #3 (E1, guiado 1) | #5, #6 |
| 1.9 Vector de medias y $\Sigma$ | I | #3 | #4 (normal) | #6 |
| 1.10 Normal multivariada | C | #3 | #3 (guiado 2), #4 (combinaciones) | #5, #6 |
| 2.1 Sumas discretas (convolución) | I | #4 | #4 (bloque 1) | #5, #6 |
| 2.2 Sumas continuas (convolución) | C | #4 | #4 (bloque 2) | #5, #6 |
| 2.3 Poisson, binomial, exponencial → Gamma | C | #4 | #4 (bloques 1–2) | #5, #6 |
| 2.4 Combinaciones lineales de normales | C | #4 | #4 (bloque 3) | #5, #6 |
| 2.5 Media muestral | C | #4 | #4 (bloque 3) | #5, #6 |
| 2.6 FGM | I | #4 | #4 (bloque 4) | #6 |
| 3.1 Convergencia en probabilidad | I | #5 | #5 (bloque 1) | #6 |
| 3.2 Convergencia en distribución / casi segura | I | #5 | #5 (bloque 1) | #6 |
| 3.3 Markov, Chebyshev y ley débil | C | #5 | #5 (bloque 1) | #6 |
| 3.4 TCL | C | #5 | #5 (bloques 2–4) | #6 |
| 3.5 Corrección $\pm0{,}5$ | C | #5 | #5 (bloque 3) | #6 |
| 4.1 Estilo aplicado del profesor | C | #3–#5 | #3 E3, #4 bloque 5, #5 mini-simulacro | #6 |

**Ningún tema evaluable queda sin práctica.** No hay demostraciones en el plan. Lo único que se sacrifica si el tiempo no alcanza: los detalles de la ley fuerte y la FGM como demostración; la FGM se usa como herramienta de identificación de sumas.

---

## C. HITOS

| Al terminar… | Debe estar cerrado |
|---|---|
| **10/12 (hoy)** | $\Cov=E(XY)-EX\,EY$; $\rho$; $V(aX+bY)$; leer $\mu,\sigma,\rho$ de una normal bivariada y calcular $P(X<65\mid Y=30)$. |
| **11/12** | Identificar y calcular sumas: Poisson, exponencial→Gamma, combinación de normales, media muestral; FGM como herramienta. **Sumas cerradas.** |
| **12/12** | Chebyshev, ley débil, TCL y corrección. **Último contenido nuevo cerrado.** Mini-simulacro ≥ 50 %. |
| **14/12** | Simulacro 2 ≥ 65 %; cheatsheet de 1 página escrita de memoria; logística lista. |

---

## D. DIAGNÓSTICO Y SIMULACROS

### D.1 Diagnóstico de hoy (10 min, sin apuntes)

| # | Ítem | Qué mide | Respuesta |
|---|---|---|---|
| D1 | Una tienda encuestó a 100 clientes; tabla $2\times2$: $0{,}1;0{,}2;0{,}3;0{,}4$. Marginales e independencia. | Conjunta/marginal | $0{,}3/0{,}7$; $0{,}4/0{,}6$; $0{,}1\neq0{,}12$ → no independientes. |
| D2 | Una máquina clasifica piezas: $P(X=1)=0{,}3$ y $P(X=0)=0{,}7$. $E(X)$ y $V(X)$. | Esperanza/varianza | $0{,}3$; $0{,}21$. |
| D3 | Un portafolio con $V(X)=4$, $V(Y)=9$, $\Cov=2$. $V(2X-3Y)$. | Fórmula de la suma | $73$. |
| D4 | Un analista dice: «como $\rho=0$, son independientes». ¿Tiene razón? | Concepto | No; solo descarta relación lineal. |

**Puntuación:** 2 puntos por ítem (0 = no empieza; 1 = plantea y no termina; 2 = correcto). Total 10.

| Resultado | Qué se hace |
|---|---|
| **0–3** | Hoy se saltan E2 y se hace solo E1 + E3; el viernes arranca con 20 min de reparación de límites/marginales. |
| **4–6** | Plan normal. |
| **7–10** | Se recorta el repaso mínimo y se gana tiempo para E2/E3. |

### D.2 Simulacros

| Simulacro | Cuándo | Duración | Composición | Condiciones |
|---|---|---|---|---|
| **Mini** | sáb 12/12, 12:20–12:50 | 30 min | 4 ítems: Cov/$\rho$; normal bivariada; suma; TCL con corrección. Incluye una de «dos afirmaciones». | Sin apuntes, cronometrado. |
| **2** | lun 14/12, 10:10–11:40 | 90 min | 6 ítems: conjunta/marginal; condicional; Cov/$\rho$; normal; suma; TCL/ley débil. **Dos de ellos son de «dos afirmaciones»/V-F**, como el profesor. | Sin apuntes, calculadora y tabla $\Phi$. |

**Corrección (taxonomía de 5 errores):**

| Código | Error | Qué se hace |
|---|---|---|
| E1 | No identifiqué el objeto (conjunta, condicional, suma, TCL). | Volver al Radar y repetir 2 ítems de identificación. |
| E2 | Parámetro o unidad mal. | Reescribir el enunciado con unidades y parámetros subrayados. |
| E3 | Definición mal aplicada. | Volver a la definición y escribirla en 3 renglones. |
| E4 | Cuenta (integral, exponente, $\Phi$). | Repetir la cuenta en cadena, sin calculadora. |
| E5 | No justifiqué el paso. | Reescribir el ejercicio con justificación por renglón. |

**Con los errores:** 2–3 ejercicios cortos del mismo tipo en el warm-up de la sesión siguiente y se incluyen en el simulacro 2.

---

## E. CHEATSHEET FINAL (1 página, lunes 14/12, 14:35–14:55)

**Bloque A — Vectores y condicional.** $f_X=\int f_{X,Y}dy$; independencia $\iff f_{X,Y}=f_Xf_Y$; $f_{Y\mid X}=f_{X,Y}/f_X$; $E[g]=\iint g f$; torre $E[E(Y\mid X)]=E(Y)$; varianza total.

**Bloque B — Covarianza y normal.** $\Cov=E(XY)-EX\,EY$; $\rho=\Cov/(\sigma_X\sigma_Y)$; $V(aX+bY)$; $\Sigma$; normal bivariada: $\mu,\sigma,\rho$; condicional: $\mu_X+\rho\frac{\sigma_X}{\sigma_Y}(y-\mu_Y)$ y $\sigma_X^2(1-\rho^2)$.

**Bloque C — Sumas.** Convolución discreta y continua; Poisson+Poisson; exponenciales→Gamma; $m_{X+Y}=m_Xm_Y$; combinación de normales; $\bar X\sim N(\mu,\sigma^2/n)$.

**Bloque D — Límites.** Chebyshev; ley débil; TCL $Z=(S_n-n\mu)/(\sigma\sqrt n)$; corrección $\pm0{,}5$; tabla $\Phi$: $1\to0{,}8413$, $1{,}28\to0{,}8997$, $1{,}645\to0{,}95$, $1{,}96\to0{,}975$, $2\to0{,}9772$, $2{,}33\to0{,}99$, $2{,}58\to0{,}995$.

**Bloque E — Radar y errores.** 8 filas de «si el enunciado dice… → método» + los 5 errores propios (L1, L2, V1, P1, N1) con su corrección en una línea.

---

## F. PLAN B

| Escenario | Qué se recorta | Qué NO se toca |
|---|---|---|
| **B‑1. Hoy se cae.** | El contenido de hoy (Cov + normal) pasa al viernes 13:00–15:30; las sumas se comprimen a 2,5 h el viernes y el sábado se usa para límites + mini-simulacro. | Cov/$\rho$, normal condicional, TCL, simulacro y cheatsheet. |
| **B‑2. Diagnóstico ≤ 3/10.** | Hoy se saltan E2; el viernes arranca con 20 min de límites/marginales. | Los 4 temas críticos. |
| **B‑3. Un tema se atasca (> 30 min).** | Regla de los 3 renglones: definición, ejemplo mínimo, seguir. Se marca para el simulacro. | No se aborta la sesión. |
| **B‑4. El final es acumulativo.** | Se quitan 45 min de #4 (drills de convolución) y #5 empieza con 90 min de «rescate caps. 2–4»: tabla de modelos, momentos, transformación de VA. | TCL, condicional, Cov, simulacro. |
| **B‑5. Faltan ≤ 2 días.** | Solo #4, #5 y #6. Se sacrifican convolución detallada, FGM y convergencia casi segura. | Poisson/normal, TCL + corrección, Cov, simulacro. |

**Nunca se toca:** $\Cov$ y $V(aX+bY)$; normal bivariada y condicional; identificación de sumas; TCL con corrección; mini-simulacro, simulacro 2 y cheatsheet.

---

## G. CHECKLIST DE SEGUIMIENTO

**Sesiones**
- [ ] #3 (10/12, 2,5 h) — Cov, $\rho$, $V(aX+bY)$, normal bivariada.
- [ ] #4 (11/12, 5 h) — sumas, FGM, media muestral.
- [ ] #5 (12/12, 4 h) — Chebyshev, ley débil, TCL + mini-simulacro.
- [ ] #6 (14/12, 3,25 h) — simulacro 2 + cheatsheet.

**Entregables**
- [ ] #3: tarjeta de 5 líneas + E1/E2 + E3 (E3 se retoma en #4) + registro de errores.
- [ ] #4: tabla de sumas + 6 ejercicios + 2 aplicados.
- [ ] #5: «TCL en 5 pasos» + mini-simulacro corregido.
- [ ] #6: simulacro 2 corregido + cheatsheet de 1 página.

**Ejercicios tipo parcial (sin apuntes)**
- [ ] Una tabla: marginales, $\Cov$, $\rho$, $V(aX+bY)$.
- [ ] Una densidad: $\Cov$, $\rho$, soporte y verificación.
- [ ] Una normal bivariada: leer $\mu,\sigma,\rho$ y calcular la condicional.
- [ ] Una suma: identificar el modelo y calcular.
- [ ] Un TCL: estandarizar, corregir y concluir.
- [ ] Dos afirmaciones: elegir la cierta y justificar.

**Materiales (dejar listos el sábado 12/12, antes de cerrar)**
- [ ] Calculadora con batería.
- [ ] Tabla $\Phi$ impresa.
- [ ] 4 hojas A4 + lápiz + borrador + regla.
- [ ] Cheatsheet final escrita a mano.

---

## H. SUPUESTOS Y FALTANTES

| # | Supuesto | Estado | Qué necesito para afinar |
|---|---|---|---|
| 1 | El final cubre **solo el corte 3** (caps. 5–7). | SUPUESTO | Confirmar con el profe o el programa. Si es acumulativo → B‑4. |
| 2 | El examen es **aplicado**, sin demostraciones. | CONFIRMADO | Nada; el plan entero es situacional. |
| 3 | Se permite calculadora y tabla $\Phi$. | SUPUESTO | Confirmar logística. |
| 4 | La sesión #6 tiene 3,25 h reales, no 3,5 h. | VERIFICADO | 10:00–12:00 + 14:00–15:15 = 195 min. |
| 5 | El estudiante dice «no sé nada» y quiere modo cero; pide el **porqué de cada fórmula y cada término**. | CONFIRMADO | Se enseña desde definición, sin asumir prerrequisitos; el ejemplo guiado es el centro y cada fórmula lleva su «¿de dónde sale?». |
| 6 | No hay transcripciones nuevas del 30/11–09/12 ni parciales viejos. | VERIFICADO | Si los hay, se usan para calibrar el simulacro 2. |

---

## ✅ DECISIONES QUE DEBES VALIDAR (no bloquean el arranque)

1. **Alcance:** ¿el final es solo corte 3 o acumulativo? — cambia el 45 % de #5.
2. **Hoy:** ¿arrancamos con el PDF de Cov/normal, aunque sea tarde, o lo das por perdido y activo B‑1?
3. **Demostraciones:** CONFIRMADO que no; el plan es 100 % aplicado. No se gastan minutos en pruebas.
4. **Logística:** ¿calculadora y tabla $\Phi$ permitidas?
5. **Material viejo:** ¿tienes parciales viejos o el programa del corte 3?

> Si no contestas, arranco con los supuestos marcados: hoy Cov/normal, final solo corte 3, **examen aplicado sin demostraciones** y calculadora permitida.
