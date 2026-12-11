# 🔎 ANÁLISIS DE LA SESIÓN 3 — 10/12/2026

> **🧾 FICHA**
> - **Material analizado:** 12 fotos del cuaderno (diagnóstico, guiado 1, guiado 2, E3 y notas al margen).
> - **Temas:** covarianza, correlación, $V(aX+bY)$, normal bivariada y condicional.
> - **Objetivo:** no calificar; detectar el mecanismo del error y cambiar la enseñanza para el viernes.
> - **Archivo acumulativo:** `PERFIL_APRENDIZAJE.md`.

---

## 1. VEREDICTO EN UNA LÍNEA

**La mecánica de tabla y la lectura de la normal están bien; el 3 está cerca. Lo que frena el 5 es el signo/coeficiente de $V(aX+bY)$, el “porqué” de las fórmulas (normal, condicional, estandarización) y el tiempo.** No es que no sepas: es que estás ejecutando fórmulas que todavía no entiendes del todo, y con prisa.

| Habilidad | Nivel | Evidencia |
|---|---|---|
| Tabla conjunta: marginales, $E(X)$, $E(Y)$, $E(XY)$ | **8/10** | Guiado 1 completo y correcto. |
| $V(X)$, $\sigma_X$, $\rho$ | **8/10** | $V(X)=5/8$, $\rho=0$ correctos. |
| $V(aX+bY)$ con $\Cov=0$ | **8/10** | $V(2X-3Y)=65/8=8{,}125$ correcto. |
| $V(aX+bY)$ con $\Cov\neq0$ | **4/10** | D3: usaste $-4$ en vez de $-24$; resultado 93 en vez de 73. |
| Leer $\mu,\sigma,\rho$ de una normal | **8/10** | $\mu_X=50$, $\mu_Y=25$, $\sigma=10$, $\rho=1/2$ correctos. |
| Condicional normal: fórmula y cálculo | **6/10** | Media $37{,}5+y/2$ y varianza 75 correctas; preguntas “¿de dónde sale?”. |
| Estandarización y tabla $\Phi$ | **5/10** | $z=1{,}443$ y $\Phi=0{,}9255$ correctos; preguntas “¿qué estandarizo?”. |
| Independencia y $\Cov=0$ | **7/10** | Conclusión correcta; narrativa aún confusa. |
| Tiempo / completar un ítem de 3 numerales | **3/10** | E3 quedó incompleto; E1/E2 no alcanzaron. |

---

## 2. FORTALEZAS (con evidencia)

1. **La tabla no te gana.** Copiaste bien la conjunta, sumaste filas y columnas, y obtuviste $E(X)=0$, $E(Y)=0$, $E(XY)=0$, $\Cov=0$, $V(X)=5/8$, $\sigma_X=\sqrt{5/8}$ y $\rho=0$. Es la parte que más se falla en el parcial y tú la tienes.
2. **$V(2X-3Y)$ con $\Cov=0$ salió perfecto:** $4(5/8)+9(5/8)+12(0)=65/8=8{,}125$.La cuenta está bien; el problema es la fórmula cuando $\Cov\neq0$.
3. **Leíste bien la normal bivariada:** del cambio $u=(x-50)/10$ y $v=(y-25)/10$ sacaste $\mu_X=50$, $\mu_Y=25$, $\sigma_X=\sigma_Y=10$.
4. **Sacaste $\rho=1/2$** comparando el coeficiente de $uv$: $-2\rho=-1$. La idea es correcta.
5. **$\Cov=50$ y la condicional:** media $37{,}5+y/2$, varianza $75$, densidad condicional y $P(X<65\mid Y=30)=0{,}9255$ correctos.
6. **Independencia:** en el diagnóstico y en la tabla $3\times3$ concluiste bien que no son independientes, y escribiste varias veces que $\Cov=0$ no implica independencia.
7. **Tus notas son honestas y útiles:** escribiste exactamente dónde te trabaste («¿de dónde saco esos términos?», «¿qué estandarizo?», «no entiendo por qué la probabilidad se saca así»). Eso es información de oro para enseñar mejor.

---

## 3. ERRORES, CON CÓDIGO Y CORRECCIÓN

| Código | Error | Evidencia | Corrección |
|---|---|---|---|
| **F1** | Signo/coeficiente de $V(aX+bY)$ | En la caja de herramientas escribiste $V(aX+bY)=a^2V(X)+b^2V(Y)-2ab\Cov$; en D3 usaste $-4$ en vez de $-24$ y obtuviste 93. | La fórmula es $a^2V(X)+b^2V(Y)\mathbf{+2ab\,\Cov}$. Con $a=2$, $b=-3$: $2ab=-12$; con $\Cov=2$, el término es $-24$. $V=16+81-24=\mathbf{73}$. |
| **F2** | Tiempo y algoritmo | E3 incompleto; E1/E2 no alcanzaron; la sesión se corrió. | Un guiado de 35 min toma 45–50; un ítem de 3 numerales toma 25, no 15. En 2,5 h: **un guiado + un ejercicio**, no dos guiados + tres ejercicios. |
| **F3** | “¿De dónde sale esta fórmula?” | «No tengo ni idea de dónde sale esta fórmula… como de dónde la conozco» (condicional normal). | Caja “¿De dónde sale?” en cada fórmula: qué es, por qué tiene esos términos, qué pasa si $\rho=0$. Sin demostración formal. |
| **F4** | “¿Qué estandarizo?” | «¿Qué estandarizo? No me estás explicando los pasos». | Mini-lección: restar $\mu$ centra, dividir por $\sigma$ escala; $z$ = número de desviaciones; la tabla $\Phi$ solo tabula $N(0,1)$. |
| **F5** | $\rho=0$ confundido con “no varían” | «Antes creía que $\rho=0$ es que son completamente dependientes, ya que no varían en nada». | $\rho=0$: no hay relación **lineal**; las variables pueden variar y depender de otra forma. $\rho=0$ solo implica independencia si la normal bivariada. |
| **F6** | Álgebra larga en E3 | Expansión de la media condicional con denominadores; llegaste a $3{,}45$ pero por un camino largo. | Escribe los cinco parámetros, sustituye directo en $\mu_{Y\mid x}=\mu_Y+\rho\frac{\sigma_Y}{\sigma_X}(x-\mu_X)$ y no expandas. |

### 3.1 Corrección de F1, paso a paso

$$
\begin{aligned}
V(2X-3Y)
&=2^2V(X)+(-3)^2V(Y)+2(2)(-3)\Cov(X,Y)\\
&=4(4)+9(9)-12(2)\\
&=16+81-24=\mathbf{73}.
\end{aligned}
$$
**Trampa:** cuando $\Cov=0$, el error de signo no se nota. Por eso hay que practicarlo con $\Cov\neq0$.

### 3.2 Sobre D2: tú tenías razón

En el diagnóstico D2 escribiste $P(X=1)=0{,}3$, $P(X=0)=0{,}7$, $E(X)=0{,}3$ y $V(X)=0{,}21$. **Es correcto** para el enunciado. La clave del PDF tenía un error ($E(X)=0{,}7$); ya se corrigió. No era tu error.

---

## 4. LO QUE DICEN TUS NOTAS (y qué significa para mí)

| Lo que escribiste | Qué me dice | Qué hago distinto |
|---|---|---|
| «Siempre antes de hacer algo dudó la fórmula, estás asumiendo que las conozco. Por ejemplo, en la fórmula de la covarianza». | No basta con poner la fórmula; hay que decir qué es y por qué. | Caja “¿De dónde sale?” antes de usarla. |
| «¿Qué estandarizo? No me estás explicando los pasos». | Ejecutas $z$ pero no sabes qué representa. | Mini-lección de estandarización con 3 ejemplos y la frase “$z$ = número de desviaciones”. |
| «No tengo ni idea de dónde sale esta fórmula». | La condicional normal es una caja negra. | Mapa de términos: centro, escala, distancia, varianza que queda. |
| «No entiendo por qué la probabilidad se saca por un método como este». | El puente normal → $z$ → $\Phi$ no está claro. | Explicar el puente antes de calcular; no al revés. |
| «15 min no sirven». | El tiempo de E3 era irreal. | E3: 25 min; bajar a 2 numerales si el tiempo aprieta. |
| «No hice los ejercicios guiados porque el tiempo no alcanzó». | El plan era optimista. | Un guiado + un ejercicio por sesión de 2,5 h. |
| «Me gustó lo detallado… aunque falta un poco más de detalle». | El formato funciona; hay que profundizar en el porqué. | Cada paso con “herramienta, por qué, cuenta, chequeo”. |

---

## 5. HALLAZGOS QUE CAMBIAN LA ENSEÑANZA

### H1. La tabla está sólida; el 3 está cerca
Con marginales, $\Cov$, $\rho$ y $V(2X-3Y)$ con $\Cov=0$ ya tienes el bloque de 3. Lo que falta es no perder puntos por el signo cuando $\Cov\neq0$.

### H2. El error de F1 está escondido por $\Cov=0$
En el guiado 1 el término cruzado era cero y el signo daba igual. En D3, con $\Cov=2$, el error apareció. **Hay que practicar $V(aX+bY)$ con $\Cov\neq0$ y con $a,b$ de signos opuestos.**

### H3. Ejecutas la normal, pero no la explicas
Sabes leer $\mu,\sigma,\rho$ y calcular la condicional; no sabes por qué la fórmula condicional tiene esa media y esa varianza, ni por qué se estandariza. Eso es exactamente lo que separa el 3 del 5: el 5 pide **interpretar y justificar**, no solo calcular.

### H4. El tiempo era irreal para el ritmo real
Dos guiados de 35 min + tres ejercicios + control + cierre no caben en 150 min si el guiado se copia a mano y se pregunta. El material llegó tarde (PDF ~16:50), así que la franja real fue menor. **No fue falta de capacidad; fue un plan optimista y un arranque tardío.**

### H5. Tus preguntas son el mejor índice del siguiente PDF
«¿De dónde sale?», «¿qué estandarizo?», «¿por qué así?» deben ser los títulos de las cajas de la próxima guía, no notas al margen.

---

## 6. ESTRATEGIAS PARA MÍ (aplicar desde el viernes)

| # | Estrategia | Cómo se ve en el próximo PDF |
|---|---|---|
| **S1** | **Caja “¿De dónde sale?”** | Una caja por fórmula: qué es, por qué tiene esos términos, qué pasa en el caso límite ($\rho=0$, $\Cov=0$). Sin demostración formal. |
| **S2** | **Mapa de términos de la condicional** | Etiquetar $\mu_X$ (centro), $\rho$ (asociación), $\sigma_X/\sigma_Y$ (escala), $(y-\mu_Y)$ (distancia), $\sigma_X^2(1-\rho^2)$ (varianza que queda). |
| **S3** | **Estandarización en 3 pasos** | “Resto $\mu$ → divido por $\sigma$ → busco en $\Phi$”. Tres ejemplos: $P(X<x)$, $P(X>x)$, $P(a<X<b)$. |
| **S4** | **Drill de signos de $V(aX+bY)$** | 6 casos con $\Cov\neq0$: $(2,-3)$, $(-1,2)$, $(3,4)$, etc. Escribir primero $2ab\Cov$ y sustituir. |
| **S5** | **Tiempo realista** | Guiado 45 min; ejercicio 20–25; en 2,5 h: **1 guiado + 1 ejercicio**. En 5 h: 3 guiados + 2 bloques de ejercicios. |
| **S6** | **Explicar de vuelta** | Al final de cada guiado, el estudiante dice en 3 frases por qué funciona cada fórmula. Si no puede, no se pasa al ejercicio. |
| **S7** | **Tus preguntas como notas del margen** | La próxima guía lleva “¿Qué estandarizo?” y “¿De dónde sale la condicional?” como glosas, no como letra pequeña. |
| **S8** | **Un ítem de 3 numerales con 25 min** | E3 se hace completo o se parte en dos; no se deja a medias. |
| **S9** | **Para el 3 vs. para el 5** | 3: tabla + normal (leer parámetros y una condicional). 5: densidad con soporte no rectangular + ítem aplicado completo + justificar dos afirmaciones + interpretar. |
| **S10** | **Chequeo de signo antes de entregar** | En todo $V(aX+bY)$: escribir $a$, $b$, $2ab\Cov$ y el signo antes de sumar. |

---

## 7. AUDITORÍA DE TIEMPOS

| Bloque | Planeado | Real observado | Ajuste |
|---|---|---|---|
| Diagnóstico | 10 | 10 | Bien. |
| Radar + definiciones | 15 | 20 | Dar 20; la copia a mano toma tiempo. |
| Guiado 1 | 35 | 45–50 | Dar 45; recortar un ejercicio. |
| Pausa | 10 | 10 | Bien. |
| Guiado 2 | 35 | 50 | Dar 50 si el tema es nuevo. |
| E1/E2 | 15 | no alcanzó | Un solo ejercicio de 20–25. |
| E3 | 15 | incompleto | 25 mínimo. |
| Control + cierre | 10 | no alcanzó | 10. |
| **Total** | **150** | **~180–190** | **Reducir contenido, no aumentar horas.** |

**Regla para la próxima:** si el guiado lleva 45 min y aún no terminó, se corta en el paso que sigue y se continúa en el calentamiento del día siguiente. No se sacrifica el diagnóstico ni el cierre.

---

## 8. AJUSTE PARA EL VIERNES #4 (5 h)

| Hora | Bloque | Qué se hace | Min |
|---|---|---|---|
| 13:00–13:20 | Reparación | Signo de $V(aX+bY)$ con $\Cov\neq0$; estandarización; mapa de la condicional | 20 |
| 13:20–14:05 | Guiado 1 | Sumas discretas: convolución, Poisson, binomial | 45 |
| 14:05–14:50 | Guiado 2 | Sumas continuas: convolución, exponencial → Gamma | 45 |
| 14:50–15:00 | Pausa | — | 10 |
| 15:00–15:45 | Guiado 3 | Combinaciones lineales de normales y media muestral | 45 |
| 15:45–16:30 | Ejercicios | 3 ejercicios aplicados, solo | 45 |
| 16:30–16:40 | Pausa | — | 10 |
| 16:40–17:20 | FGM | Mini-lección + tabla de sumas + 2 ejercicios | 40 |
| 17:20–17:50 | Drill | 4 ítems cronometrados | 30 |
| 17:50–18:00 | Cierre | Tabla de sumas + registro | 10 |
| | | **Suma** | **300** |

**Prioridad del viernes:** que el signo de $V(aX+bY)$ quede cerrado con $\Cov\neq0$ y que la estandarización se explique, no solo se ejecute. Eso vale más que hacer 10 ejercicios.

---

## 9. REGISTRO

- **Perfil acumulativo:** `PERFIL_APRENDIZAJE.md` (se añade sesión 3).
- **Preferencias:** `PREFERENCIAS.md` (se añade “explicar el porqué de cada término” y “tiempos realistas”).
- **Plan:** `261210_PLAN_MAESTRO_V2.md` (A.5 y #4 ajustados).
- **PDF:** `261210_SESION3_COVARIANZA_NORMAL_BIVARIADA.pdf` (corregido D2 y añadidas cajas “¿De dónde sale?” y “¿Por qué se estandariza?”).
