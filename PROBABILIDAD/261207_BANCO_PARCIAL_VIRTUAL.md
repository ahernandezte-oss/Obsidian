# 📊 BANCO DE ESTILO — PARCIAL VIRTUAL (16 preguntas)

> ⚠️ **SEGUNDO CORTE — SOLO REFERENCIA DE ESTILO.** Estas preguntas son de los capítulos 1–4 y **no** se usan como práctica del tercer corte. El entrenamiento del tercer corte está en `261207_ESTILO_APLICADO_TERCER_CORTE.md`.

> **🧾 FICHA**
> - **Material:** 16 preguntas de un parcial virtual (Moodle). No son tus respuestas: es el examen. No puedo decir «en qué fallaste» aquí porque no las respondiste; sí puedo analizar **qué exige** y cómo entrenarlo.
> - **Temas:** capítulos 1–4 (medibilidad, uniforme, beta, normal, binomial/Poisson, hipergeométrica, exponencial/Gamma, binomial negativa, E/V).
> - **Uso:** banco de estilo para el presencial. Cada ítem se resuelve con el protocolo de 4 pasos.
> - **Pendiente:** faltan 6 imágenes; se añaden a este mismo banco.

---

## 0. PROTOCOLO DE 4 PASOS (para todo ítem)

| Paso | Pregunta | Qué escribes |
|---|---|---|
| **1. Modelo** | ¿Qué distribución? | Nombre y parámetros. |
| **2. Cantidad** | ¿Qué piden exactamente? | $P(X\le k)$, $P(a<X<b)$, $E(X)$, percentil, etc. |
| **3. Cálculo** | ¿Con qué? | Fórmula, tabla $\Phi$, CDF, aproximación. |
| **4. Comparación** | ¿Coincide con el enunciado? | El número calculado contra el número de la afirmación; V/F. |

**Regla:** en el presencial, los 4 pasos se escriben. En el virtual, solo se marca la opción, pero el entrenamiento se hace escribiendo.

---

## 1. TABLA RÁPIDA DE RESPUESTAS

| # | Tema | Respuesta |
|---|---|---|
| Q1 | Uniforme, intervalo central | **c) solo (1)** |
| Q2 | Uniforme, momentos | **b y d** (selección múltiple) |
| Q3 | Beta(1,25), una desviación | **b) ambas** |
| Q4 | Normal, $\lvert X\rvert\le6$ | **c) 0,8664** |
| Q5 | Binomial rara → Poisson | **b) ambas** |
| Q6 | Hipergeométrica, aceptación | **F, F, F, V** |
| Q7 | Medibilidad | **V, F, V, V** |
| Q8 | FDA, $P(X>1)$ | **a) seis de ocho** |
| Q9 | Beta(2,6), $E$ y $V$ | **c) ambas** |
| Q10 | Exponencial/Gamma, 24 barras | **c) ambas** |
| Q11 | Binomial negativa, 2 niñas | **c) 9 niños** |
| Q12 | Normal, percentiles | **c) ninguno** |
| Q13 | Propiedades de $E$ y $V$ | **V, F, F, V** |
| Q14 | Beta(2,4), plan de acción | **d) ninguno** |
| Q15 | Ordenar eventos, $p=1/4$ | **a, c, b, d** |
| Q16 | Uniforme, espera del bus | 2/3 · 2/12 · 1/3 · no está |

---

## 2. PREGUNTA POR PREGUNTA

### Q1. Uniforme y «60% central»
**Modelo.** $X\sim U(-1/2,3/2)$; longitud $2$.
**Cálculo.** El 60% central deja 20% en cada cola: extremos $-0{,}5+0{,}2(2)=-0{,}1$ y $1{,}5-0{,}2(2)=1{,}1$. El 40% central deja 30% en cada cola: extremos $-0{,}5+0{,}6=0{,}1$ y $1{,}5-0{,}6=0{,}9$.
**Respuesta.** c) solo (1).
**Trampa.** Restar $0{,}6$ en vez de $0{,}3$; o confundir 60% con 40%.

### Q2. Momentos de la uniforme
**Modelo.** $f=1/(b-a)$ en $[a,b]$.
**Cálculo.** $E(X^r)=\frac{1}{b-a}\cdot\frac{b^{r+1}-a^{r+1}}{r+1}$.
- $E(X^{-1/2})=\frac{2(\sqrt b-\sqrt a)}{b-a}$ → la opción (a) tiene un 3 de más.
- $E(X^{1/2})=\frac{2(b\sqrt b-a\sqrt a)}{3(b-a)}$ → (b) correcta.
- $E(X^2)=\frac{b^2+ab+a^2}{3}$ → (c) tiene $-ab$, incorrecta.
- $E(X)=\frac{a+b}{2}$ → (d) correcta.
**Respuesta.** b y d (si el sistema es de selección múltiple).
**Trampa.** El factor $1/(r+1)$ y el signo $+ab$ en $E(X^2)$.

### Q3. Beta(1,25): una desviación y $P(X>1\%)$
**Modelo.** $f(x)=25(1-x)^{24}$, $0<x<1$.
**Cálculo.** $\mu=\frac{1}{26}=0{,}03846$; $\sigma=\sqrt{\frac{25}{26^2\cdot27}}=0{,}03701$.
$P(\mu-\sigma<X<\mu+\sigma)=F(0{,}07547)-F(0{,}00145)=0{,}8594-0{,}0357=0{,}8237$ → 82,4% (afirmación 1, cierta).
$P(X>0{,}01)=0{,}99^{25}=0{,}7778$ → 77,8% (afirmación 2, cierta).
**Respuesta.** b) ambas.
**Trampa.** Integrar el polinomio; se usa $F(x)=1-(1-x)^{25}$.

### Q4. Normal, error de Bessel
**Modelo.** $X\sim N(0,4^2)$.
**Cálculo.** $P(\lvert X\rvert\le6)=P(-1{,}5\le Z\le1{,}5)=2\Phi(1{,}5)-1=2(0{,}9332)-1=0{,}8664$.
**Respuesta.** c) 0,8664.
**Trampa.** 0,0668 es la cola exterior; 0,9332 es $\Phi(1{,}5)$ sola.

### Q5. Binomial rara → Poisson
**Modelo.** $X\sim\mathrm{Bin}(100000,2\cdot10^{-5})$; $\lambda=np=2$.
**Cálculo.** $P(X\le3)=e^{-2}(1+2+2+4/3)=0{,}8571$ (85,7%, cierta).
$P(X=1\text{ o }2)=e^{-2}(2+2)=0{,}5413$ (54,1%, cierta).
**Respuesta.** b) ambas.
**Trampa.** Usar la binomial directa (inviable) o olvidar los $x!$.

### Q6. Hipergeométrica: 20 artículos, 5 defectuosos, muestra 6
**Modelo.** $X\sim\mathrm{Hiperg}(N=20,K=5,n=6)$.
**Cálculo.** $P(X=0)=\frac{\binom{5}{0}\binom{15}{6}}{\binom{20}{6}}=0{,}1291$ (12,9%, no 18%).
$\mu=1{,}5$, $\sigma=0{,}910$; dentro de una desviación: $P(1\le X\le2)=0{,}3874+0{,}3522=0{,}7396$ (74%, no 65%).
Binomial con $n=6$, $p=5/20$: **falso**, es sin reemplazo.
$P(X\le1)=0{,}1291+0{,}3874=0{,}5165$: un poco más de la mitad, **cierto**.
**Respuesta.** F, F, F, V.

### Q7. Medibilidad
**Modelo.** $\Omega=\{a,b,c\}$, $\mathcal F=\{\varnothing,\{a\},\{b,c\},\Omega\}$, $\Omega'=\{1,2\}$, $\mathcal F'=\mathcal P(\Omega')$, $X(a)=1$, $X(b)=X(c)=2$.
**Cálculo.**
- $X^{-1}(\{1\})=\{a\}\in\mathcal F$; $X^{-1}(\{2\})=\{b,c\}\in\mathcal F$: medible → **V**.
- «Variable aleatoria real» exige codominio $\mathbb R$; aquí el codominio es $\{1,2\}$ → **F**.
- «Variable aleatoria» (medible a un espacio medible) → **V**.
- $\sigma$-álgebra trivial $\{\varnothing,\Omega\}$: $\{a\}$ no está; no es medible → **V**.
**Respuesta.** V, F, V, V.

### Q8. FDA por trozos
**Modelo.** $F(x)=0$ si $x<0$; $x^2/4$ si $0\le x<2$; $1$ si $x\ge2$.
**Cálculo.** $P(X>1)=1-F(1)=1-1/4=3/4$.
**Respuesta.** a) seis de cada ocho.
**Trampa.** Marcar $1/4$ (es $P(X\le1)$) o $3/8$.

### Q9. Beta(2,6): $E$ y $V$
**Modelo.** $42x(1-x)^5$ → $x^{2-1}(1-x)^{6-1}/B(2,6)$ → Beta(2,6).
**Cálculo.** $E(X)=\frac{2}{8}=\frac14$; $V(X)=\frac{2\cdot6}{8^2\cdot9}=\frac{12}{576}=\frac{1}{48}$.
**Respuesta.** c) ambas.
**Trampa.** Leer los exponentes como parámetros: son $a=2$, $b=6$.

### Q10. 24 barras, exponencial de media 10
**Modelo.** Tiempo hasta la venta 24: Gamma(24, tasa 0,1). $P(T>240)=P(\mathrm{Poisson}(24)\le23)=0{,}47285$ → 47,3% (cierta).
**Cálculo.** Falta de memoria: $P(T>25\mid T>15)=P(T>10)=e^{-1}=0{,}3679$ → 36,8% (cierta).
**Respuesta.** c) ambas.
**Trampa.** Usar la Gamma directa; la dualidad con Poisson lo evita.

### Q11. Tres hermanos, dos niñas por familia
**Modelo.** Binomial negativa hasta $r=2$ niñas, $p=0{,}4$ (niña).
**Cálculo.** Niños esperados por familia: $\frac{r(1-p)}{p}=\frac{2(0{,}6)}{0{,}4}=3$. Tres familias: $9$.
**Respuesta.** c) 9 niños.
**Trampa.** 15 es el total de **hijos** (3 por familia de 5), no de niños; no está en opciones.

### Q12. Normal, percentiles
**Modelo.** $X\sim N(76,15^2)$.
**Cálculo.** Top 10%: $z=1{,}2816$ → $76+1{,}2816(15)=95{,}22$ (no 91,55).
Bottom 15%: $z=-1{,}0364$ → $76-1{,}0364(15)=60{,}45$ (no 55,78).
**Respuesta.** c) ninguno.
**Trampa.** 91,55 corresponde al top 15%; 55,78 al bottom 8,9%.

### Q13. Propiedades de $E$ y $V$
**Cálculo.**
- $E(X-Y)=E(X)-E(Y)$: **V**.
- $E(X)\ge0$: **F** (puede ser negativa).
- $V(aX+b)=aV(X)$: **F** (es $a^2V(X)$).
- $V(-X)=V(X)$: **V**.
**Respuesta.** V, F, F, V.

### Q14. Beta(2,4) y plan de acción
**Modelo.** $f=20x(1-x)^3$, $\mu=1/3$, $\sigma=0{,}1782$.
**Cálculo.** $P(\mu-\sigma<X<\mu+\sigma)=0{,}8266-0{,}1744=0{,}6522$ → 65,2%, no 5% (afirmación 1, falsa).
$P(X\le0{,}8)=0{,}9933>0{,}5$ → el plan **sí** se ejecuta; «no se hace necesario» es falsa.
**Respuesta.** d) ninguno.
**Trampa.** «A una desviación estándar» se lee como «dentro de»; el 5% es un distractor.

### Q15. Ordenar eventos con $p=1/4$
**Cálculo.**
- Solo la segunda de dos es fax: $(3/4)(1/4)=3/16=0{,}1875$.
- Exactamente una de dos es fax: $2(1/4)(3/4)=6/16=0{,}375$.
- La primera es fax: $1/4=0{,}25$.
- Ninguna de dos es fax: $(3/4)^2=9/16=0{,}5625$.
**Orden.** a (0,1875) < c (0,25) < b (0,375) < d (0,5625).
**Respuesta.** a, c, b, d.

### Q16. Espera del bus uniforme
**Modelo.** $W\sim U(0,30)$ minutos.
**Cálculo.**
- $P(W>10)=20/30=2/3$ → «en dos de cada tres veces».
- $P(W>25)=5/30=1/6=2/12$ → «en dos de cada doce veces».
- $P(W>25\mid W\ge15)=\frac{1/6}{1/2}=1/3$ → «en una de cada tres veces».
- $P(W>15)=15/30=1/2$ → no está entre las opciones.
**Respuesta.** 2/3 · 2/12 · 1/3 · «La respuesta no se encuentra entre las opciones».

---

## 3. PATRONES DEL PROFESOR

| Patrón | Frecuencia | Qué exige |
|---|---|---|
| **Dos afirmaciones: ¿cuál es cierta?** | 7 de 16 | Calcular dos cantidades y comparar con los números dados. |
| **Varias V/F** | 3 de 16 | Propiedades, identificación de modelo, medibilidad. |
| **Numérica con distractores** | 3 de 16 | Tabla $\Phi$, CDF, percentiles; cada distractor es un error típico. |
| **Ordenar por frecuencia** | 1 de 16 | Comparar probabilidades sin calcularlas todas. |
| **Emparejar (dropdown)** | 1 de 16 | Traducir «más de 10», «25», «condicional», «15». |
| **Elegir fórmula** | 1 de 16 | Integrar y comparar expresiones. |

**Conclusión:** el examen no pide demostraciones largas; pide **modelo + parámetro + cálculo + comparación**. La dificultad está en la traducción y en el número que se compara, no en la integral.

---

## 4. LO QUE ESTO EXIGE DE TI (hallazgos)

1. **Verificar, no solo calcular.** El formato «dos afirmaciones» es exactamente el punto débil del intento 1: calculas y no comparas. Aquí cada ítem termina con «¿coincide con el número del enunciado?».
2. **Radar de modelos.** La pregunta decide entre uniforme, beta, normal, binomial/Poisson, hipergeométrica, exponencial/Gamma y binomial negativa. Si el modelo se elige mal, el número no coincide y no hay forma de saberlo sin el paso 4.
3. **Trampas de enunciado.** «Central 60%», «no supera», «a una desviación», «sin reemplazo», «ya esperó 15», «no sea mayor que 6». Cada una cambia la fórmula.
4. **Beta es el punto más débil del banco.** Aparece 3 veces (Q3, Q9, Q14) y exige media, varianza y CDF. La CDF se calcula con $F(x)=1-(1-x)^{25}$ o con la identidad binomial; no integrando.
5. **El presencial es distinto en la forma, no en el fondo.** En papel no hay opciones: hay que escribir los 4 pasos y la comparación. El entrenamiento debe ser escrito, aunque el formato sea de selección.

---

## 5. ESTRATEGIAS PARA MÍ

| # | Estrategia | Cómo |
|---|---|---|
| **B1** | Protocolo de 4 pasos | Todo ítem se escribe: modelo, cantidad, cálculo, comparación. |
| **B2** | Diccionario de frases | Tabla «frase → fórmula» en cada cheatsheet. |
| **B3** | Radar de modelos | Tabla con «frase que lo delata», parámetros, $E$, $V$, cómo se calcula $P$. |
| **B4** | Drills de 10 min | 2 ítems de este banco al inicio de #2, #3 y #4. |
| **B5** | Simulacro virtual | 16 ítems cronometrados, misma mezcla de formatos. |
| **B6** | Simulacro escrito | Los mismos 16, pero escribiendo los 4 pasos. |
| **B7** | Módulo beta | Media, varianza, CDF con identidad binomial, «una desviación». |
| **B8** | Módulo normal | Tabla $\Phi$, percentiles (10%, 15%), «dentro de una desviación». |
| **B9** | Análisis de distractores | Para cada opción, decir qué error la produce. |
| **B10** | Plantilla de respuesta | 4 renglones por ítem; el resultado es la última línea. |

---

## 6. NO USAR COMO PRÁCTICA

Este banco es del **segundo corte**. No se usa para practicar el tercer corte. El plan de entrenamiento del tercer corte (libro Blanco caps. 5–7 + formato del profe) está en `261207_ESTILO_APLICADO_TERCER_CORTE.md`.

## 7. PENDIENTE

Faltan **6 imágenes**. Cuando lleguen:
1. Se guardan en `.analisis/parcial_virtual/`.
2. Se resuelven con el mismo protocolo.
3. Se añaden a la tabla de respuestas y a los patrones.
4. Se actualiza el simulacro virtual a 22 ítems.
