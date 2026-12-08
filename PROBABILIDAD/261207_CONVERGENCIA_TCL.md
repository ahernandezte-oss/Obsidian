# 📘 CHEATSHEET — PROBABILIDAD · 07/12/2026

> **🧾 FICHA DEL ARCHIVO**
> - **Archivo:** `261207_CONVERGENCIA_TCL.md`
> - **Fecha de transcripción:** 07/12/2026 (`AAMMDD` = `261207`)
> - **Tema principal:** DESIGUALDADES DE MARKOV Y CHEBYSHEV · CONVERGENCIA DE SUCESIONES · LEYES DE LOS GRANDES NÚMEROS · TEOREMA CENTRAL DEL LÍMITE
> - **Fuentes:** transcripción de la clase del 07/12 + apuntes. Complementos con `➕` (Liliana Blanco, cap. 7).
> - **Continuidad:** viene de `261130_VECTOR_MEDIAS_COVARIANZAS`. Cierra el programa del corte.
> - **Método de las plantillas:** inverso (destino → requisitos → cálculo), §4.0.
> - **Cómo citarla:** «📘 Cheatsheet `261207_CONVERGENCIA_TCL` §2.B».

---

## 🧭 1. PROTOCOLO DE IDENTIFICACIÓN (El Radar)

**Decisión en orden:**

1. **Paso 0 — ¿Piden una cota de una probabilidad sin conocer la distribución?** → Markov (si $X\ge0$) o Chebyshev (si hay varianza).
2. **Paso 1 — ¿Piden "$n$ para que la cota sea ≤ algo"?** → despejar $n$ en Chebyshev (§2.B).
3. **Paso 2 — ¿Hablan de "converge", "se acerca", "ley de los grandes números"?** → tipo de convergencia (§2.C–§2.E).
4. **Paso 3 — ¿Piden probabilidad de una suma o de una media con $n$ grande?** → TCL: estandarizar (§2.G).

| Si el enunciado dice… | Objeto | Fórmula base | 👉 Ir a |
|---|---|---|---|
| "$X\ge0$, cota de $P(X\ge a)$" | **Markov** | $P(X\ge a)\le E(X)/a$ | **§2.A** + **§4.A** |
| "cota de $P(\lvert X-\mu\rvert\ge\varepsilon)$" | **Chebyshev** | $\le Var(X)/\varepsilon^2$ | **§2.B** + **§4.B** |
| "a $k$ desviaciones de la media" | **Chebyshev en $k$** | $\le 1/k^2$ | **§2.B** |
| "¿cuántas observaciones para…?" | **despejar $n$** | $n\ge\sigma^2/(\varepsilon^2\delta)$ | **§4.C** |
| "la media muestral se acerca a $\mu$" | **ley débil** | $P(\lvert\bar X_n-\mu\rvert\ge\varepsilon)\to0$ | **§2.F** |
| "con probabilidad 1" | **ley fuerte** | $\bar X_n\xrightarrow{c.s.}\mu$ | **§2.F** |
| "converge en ley / en distribución" | **f.d.a.c.** | $F_n(x)\to F(x)$ | **§2.E** |
| "$n$ grande, probabilidad de una suma" | **TCL** | $Z=(S_n-n\mu)/(\sigma\sqrt n)$ | **§2.G** + **§4.D** |

> 🗣️ **Frases del profe (literales) → método**
> - "La desigualdad de Markov establece una cota máxima para el cálculo de probabilidades… siempre que la variable sea no negativa." → §2.A.
> - "Es la desigualdad de Chebyshev: para todo $\varepsilon>0$…" → §2.B.
> - "La ley débil de los grandes números es una convergencia en probabilidad." → §2.F.
> - "Si converge casi siempre, entonces converge en probabilidad y en distribución; lo contrario no es cierto." → §3 Regla 5.
> - "Y eso es la tabla que estoy buscando para calcular." → §2.G.

---

## 🛠️ 2. CAJA DE HERRAMIENTAS (Fórmulas y Diccionario)

### A. Desigualdad de Markov

Si $X\ge0$ y $E(X)$ existe, para todo $a>0$:
$$
P(X\ge a)\le\frac{E(X)}{a}.
$$

**Demostración en una línea:** con $I=\mathbf 1_{\{X\ge a\}}$ se tiene $I\le X/a$; tomando esperanza, $P(X\ge a)\le E(X)/a$.

> **🔤 Diccionario:**
> - $a$: umbral positivo.
> - Requiere $X\ge0$: con signo arbitrario la cota no vale.
> - Es una **cota**, no el valor exacto: puede quedar muy holgada.

---

### B. Desigualdad de Chebyshev

Para todo $\varepsilon>0$:
$$
P(|X-E X|\ge\varepsilon)\le\frac{Var(X)}{\varepsilon^{2}},
\qquad
P(|X-E X|<\varepsilon)\ge1-\frac{Var(X)}{\varepsilon^{2}}.
$$

**Forma en desviaciones:** con $\varepsilon=k\sigma$,
$$
P(|X-\mu|\ge k\sigma)\le\frac{1}{k^{2}}.
$$

> **🔤 Diccionario:**
> - $\varepsilon$: tolerancia (distancia a la media).
> - $k$: número de desviaciones estándar.
> - Solo usa media y varianza: no requiere normalidad.
> - Ejemplo: $k=2$ da cota $0{,}25$; $k=3$, $0{,}111$.

---

### C. Convergencia en probabilidad

$$
X_n\xrightarrow{P}X\quad\Longleftrightarrow\quad \forall\varepsilon>0:\ \lim_{n\to\infty}P(|X_n-X|\ge\varepsilon)=0.
$$

> **🔤 Diccionario:**
> - "Estocástica" es sinónimo de "en probabilidad".
> - Habla de la **probabilidad** de alejarse más de $\varepsilon$, no de cada trayectoria.
> - La ley débil es exactamente este tipo de convergencia con $X_n=\bar X_n$ y $X=\mu$.

---

### D. Convergencia casi segura

$$
X_n\xrightarrow{c.s.}X\quad\Longleftrightarrow\quad P\left(\lim_{n\to\infty}X_n=X\right)=1.
$$

> **🔤 Diccionario:**
> - "Casi siempre" o "con probabilidad 1": el conjunto donde **no** converge tiene probabilidad $0$.
> - Es la convergencia de la **trayectoria completa**, no solo de la probabilidad.
> - Es la más fuerte de las tres.

---

### E. Convergencia en distribución (en ley)

$$
X_n\xrightarrow{d}X\quad\Longleftrightarrow\quad \lim_{n\to\infty}F_n(x)=F(x)
$$
en todo punto $x$ de **continuidad** de $F$.

> **🔤 Diccionario:**
> - Solo compara **f.d.a.c.**, no variables.
> - Equivale a la convergencia de las funciones características.
> - Es la convergencia del TCL.

---

### F. Leyes de los grandes números

**Débil (Khinchine):** si $X_i$ son iid con media $\mu$ y varianza $\sigma^2<\infty$, para todo $\varepsilon>0$:
$$
P\left(\left|\frac{X_1+\cdots+X_n}{n}-\mu\right|\ge\varepsilon\right)\le\frac{\sigma^{2}}{n\varepsilon^{2}}\xrightarrow[n\to\infty]{}0.
$$
Es decir, $\bar X_n\xrightarrow{P}\mu$.

**Caso Bernoulli (Borel):** con $X_i\sim\mathrm{Bern}(p)$, $\sigma^2=p(1-p)\le\frac14$, así que
$$
P(|\hat p-p|\ge\varepsilon)\le\frac{1}{4n\varepsilon^{2}}.
$$

**Fuerte (Kolmogorov):** si $X_i$ son iid con $E|X_1|<\infty$,
$$
\bar X_n\xrightarrow{c.s.}\mu.
$$

> **🔤 Diccionario:**
> - $\bar X_n$: media aritmética (media muestral).
> - $\hat p$: proporción de éxitos.
> - La débil acota una probabilidad; la fuerte afirma convergencia con probabilidad 1.
> - La fuerte solo necesita media finita; la débil, varianza finita.

---

### G. Teorema central del límite

Si $X_i$ son iid con media $\mu$ y varianza $0<\sigma^2<\infty$, con $S_n=X_1+\cdots+X_n$:
$$
Y_n=\frac{S_n-n\mu}{\sigma\sqrt n}\xrightarrow{d}N(0,1).
$$
Equivalentemente, para $n$ grande:
$$
S_n\approx N(n\mu,\ n\sigma^{2}),\qquad \bar X_n\approx N\left(\mu,\frac{\sigma^{2}}{n}\right).
$$

> **🔤 Diccionario:**
> - $S_n$: suma; $n\mu$: su media; $\sigma\sqrt n$: su desviación.
> - "Aproximadamente normal" vale **sin importar** la distribución de las $X_i$.
> - La estandarización es la misma que en la normal univariada.

---

## 🔄 3. REGLAS DE ORO Y CASOS ESPECIALES

**🟢 Regla 1 — Markov exige $X\ge0$.** Con variables que toman valores negativos no se aplica.

**🟢 Regla 2 — Chebyshev nunca usa la distribución.** Solo $\mu$ y $\sigma^2$; por eso sus cotas son holgadas.

**🟢 Regla 3 — La cota puede superar 1.** Si $\sigma^2/\varepsilon^2>1$, la cota no dice nada (la probabilidad ya es $\le1$).

**🟢 Regla 4 — Media conocida $\Rightarrow$ estandarizar.** En el TCL, $z=\frac{\text{valor}-n\mu}{\sigma\sqrt n}$.

**🟢 Regla 5 — Orden de las convergencias:**
$$
c.s.\ \Longrightarrow\ P\ \Longrightarrow\ d.
$$
Las recíprocas son falsas en general. Si el límite es una **constante**, $d\Rightarrow P$.

**🟢 Regla 6 — No confundir ley con distribución.** La ley débil y la fuerte dicen **a qué** converge $\bar X_n$; el TCL dice **cómo se distribuye** el error estandarizado.

**🟢 Regla 7 — Verificación rápida.**
1. ¿La cota está en $[0,1]$?
2. ¿El $z$ del TCL tiene el signo correcto?
3. ¿$\sigma$ o $\sigma^2$? (la desviación va en el denominador).

**⚠️ Trampas típicas**
- Usar Chebyshev con $\sigma$ en lugar de $\sigma^2$.
- Aplicar Markov a una variable con valores negativos.
- Creer que Chebyshev da el valor exacto.
- Confundir $S_n$ con $\bar X_n$ en el denominador del TCL ($\sigma\sqrt n$ vs $\sigma/\sqrt n$).
- Decir que la convergencia en distribución implica la convergencia en probabilidad.

---

## 🚀 4. ALGORITMOS DE RESOLUCIÓN

### 📏 4.0 Protocolo: destino → requisitos → cálculo

1. **Destino:** ¿cota, $n$, tipo de convergencia o probabilidad aproximada?
2. **Requisitos:** media, varianza, $\varepsilon$, $n$ o $\sigma$.
3. **Cadena hacia atrás:** de dónde sale cada uno (dato, modelo, cálculo).
4. **Cálculo:** en cadena con justificación por renglón.
5. **Verificación:** rango de la cota, signo de $z$, coherencia.

---

### 🎯 A. Cota de Markov

**Destino:** $P(X\ge a)\le E(X)/a$.
**Requisitos:** $E(X)$ y $a>0$.

**Plantilla ($X\sim\mathrm{Bin}(5,\frac13)$, $P(X\ge2)$):**
$$
\begin{aligned}
P(X\ge2) &\le\frac{E(X)}{2} && \text{(Markov, }X\ge0\text{)}\\
&= \frac{5\cdot\frac13}{2} && \text{(}E(X)=np\text{)}\\
&= \frac{5}{6}\approx0{,}833 && \text{(simplificar)}
\end{aligned}
$$
El valor exacto es $1-\left(\frac23\right)^5-5\cdot\frac13\left(\frac23\right)^4\approx0{,}539$: la cota es válida pero holgada.

---

### 📐 B. Cota de Chebyshev

**Destino:** $P(|X-\mu|\ge\varepsilon)\le\sigma^2/\varepsilon^2$.
**Requisitos:** $\mu$, $\sigma^2$, $\varepsilon$.

**Plantilla (a $2$ desviaciones):**
$$
\begin{aligned}
P(|X-\mu|\ge2\sigma) &\le\frac{\sigma^{2}}{(2\sigma)^{2}} && \text{(Chebyshev con }\varepsilon=2\sigma\text{)}\\
&= \frac{\sigma^{2}}{4\sigma^{2}} && \text{(elevar)}\\
&= \frac14 && \text{(simplificar)}
\end{aligned}
$$

---

### 🧮 C. Cuántas observaciones para una cota

**Destino:** $n$ mínimo tal que $\sigma^2/(n\varepsilon^2)\le\delta$.
**Requisitos:** $\sigma^2$, $\varepsilon$, $\delta$.

**Plantilla ($\sigma^2=1$, $\varepsilon=0{,}1$, $\delta=0{,}01$):**
$$
\begin{aligned}
\frac{1}{n(0{,}1)^{2}} &\le0{,}01 && \text{(cota)}\\
\frac{100}{n} &\le0{,}01 && \text{(elevar)}\\
n &\ge10000 && \text{(despejar)}
\end{aligned}
$$

---

### 🎲 D. Aplicación del TCL

**Destino:** $P(S_n\le c)$ aproximada.
**Requisitos:** $n\mu$, $n\sigma^2$, $z=(c-n\mu)/(\sigma\sqrt n)$.
**Cadena:** identificar $\mu,\sigma$ de cada variable; multiplicar por $n$; estandarizar; tabla.

**Plantilla (elevador: $45$ cajas, $\mu=200$ lb, $\sigma=55$ lb, capacidad $10000$ lb):**
$$
\begin{aligned}
E(S) &= 45\cdot200=9000 && \text{(}n\mu\text{)}\\
Var(S) &= 45\cdot55^{2}=136125 && \text{(}n\sigma^{2}\text{)}\\
\sigma_S &= \sqrt{136125}\approx368{,}95 && \text{(raíz)}\\
z &= \frac{10000-9000}{368{,}95}\approx2{,}71 && \text{(estandarizar)}\\
P(S\le10000) &\approx\Phi(2{,}71)\approx0{,}9966 && \text{(tabla)}
\end{aligned}
$$

## ✅ 5. CHECKLIST FINAL (30 segundos antes de entregar)

- [ ] ¿Markov con $X\ge0$? ¿Chebyshev con $\sigma^2$ (no $\sigma$)?
- [ ] ¿La cota quedó en $[0,1]$ o avisé que es trivial?
- [ ] ¿En el TCL usé $\sigma\sqrt n$ para $S_n$ y $\sigma/\sqrt n$ para $\bar X_n$?
- [ ] ¿El $z$ tiene el signo correcto?
- [ ] ¿Diferencié ley (a qué converge) de TCL (cómo se distribuye)?
- [ ] ¿Escribí la cuenta en cadena con su justificación por renglón?
