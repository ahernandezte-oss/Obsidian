# 📘 CHEATSHEET — CEDO · 30/11/2026

> **📇 Ficha del archivo**
> - **Archivo:** `261130_SISTEMAS_INDETERMINADOS.md`
> - **Tema principal:** sistemas lineales con autovalores repetidos resueltos por **coeficientes indeterminados** (polinomio $\times$ exponencial)
> - **Fecha de clase:** 30/11/2026
> - **Fuente:** apuntes manuscritos del 30/11/2026 + transcripción `Voice 261130_140610` + teoría estándar
> - **Cómo citarla al resolver:** «📘 Cheatsheet `261130_SISTEMAS_INDETERMINADOS` §4.1»
> - **Hermana directa:** `261125_SISTEMAS_REPETIDOS` (mismo problema por **vectores adjuntos**)
> - **Ruta del curso:** sistemas no homogéneos → Laplace · **parcial: miércoles 9 de diciembre**

---

## 🧭 1. PROTOCOLO DE IDENTIFICACIÓN (El Radar)

**Paso 0 — ¿Sistema lineal de coeficientes constantes?** No → otro tema. Sí → Paso 1.

**Paso 1 — Característica y raíces.** Ruffini con $\lambda = 1$ y $\lambda = -1$ primero.

**Paso 2 — ¿Algún autovalor repetido?**

$$
\text{multiplicidad algebraica } k \qquad\qquad \text{autovectores disponibles } m = n - r
$$

| Comparación | Situación | Qué hacer |
|---|---|---|
| $m = k$ | no falta ningún vector | usar solo autovectores (👉 `261111`) |
| $m < k$ | **déficit** $k - m$ | **buscar en forma polinómica** 👉 §2.B |

**🔤 Diccionario:** $n$ orden del sistema · $r$ rango de $A-\lambda I$ · $k$ veces que se repite la raíz · $m$ autovectores independientes que salen.

**Paso 3 — Elegir método para el déficit.** Los dos valen:

| Vía | Cuándo conviene | 👉 Ir a |
|---|---|---|
| **Vectores adjuntos** | cuando solo falta **un** vector y las cuentas son cortas | `261125` §4.1 |
| **Coeficientes indeterminados** | cuando el déficit es $\geq 1$ y prefieres un sistema lineal de coeficientes | §4.1 |

### Tabla de decisión

| Si el enunciado dice… | Método | Fórmula base | 👉 Ir a |
|---|---|---|---|
| sistema con autovalor repetido | contar $m = n - r$ | $m = n - r$ | §2.A |
| $m = k$ | autovectores | $\sum C_i\vec v_i e^{\lambda t}$ | §3 Caso 0 |
| $m < k$ | coeficientes indeterminados | $x_i = P_i(t)e^{\lambda t}$ | §2.B · §4.1 |
| $k - m = 1$ | polinomio de **grado 1** | $\left(a+bt\right)e^{\lambda t}$ | §2.C |
| $k - m = 2$ | polinomio de **grado 2** | $\left(a+bt+ct^{2}\right)e^{\lambda t}$ | §2.D |
| además hay un autovalor simple | superposición | $\vec v e^{\mu t}$ + la familia repetida | §3 Caso 3 |

### Frases literales del profesor (30/11)

- "Buscamos la solución en la forma… **polinomio con exponencial**."
- "**Grado $K - M$**", con $K$ multiplicidad y $M$ autovectores.
- "**Seis ecuaciones**" para un $3\times3$ con $k-m=1$.
- "**Coeficientes determinados**: comparamos coeficiente con coeficiente."
- "¿Cuántas constantes arbitrarias? **Dos**" → son $k$, la multiplicidad.
- "Trabajamos **por componentes**."
- "Siempre completar **a entero**" (al elegir el autovector).

---

## 🛠️ 2. CAJA DE HERRAMIENTAS (Fórmulas y Diccionario)

### A. Conteo del déficit

$$
m = n - r, \qquad \text{grado del polinomio} = k - m
$$

**🔤 Diccionario:** $n$ orden · $r = \operatorname{rango}\left(A-\lambda I\right)$ · $m$ autovectores independientes · $k$ multiplicidad algebraica · $k - m$ es el **grado** que hay que poner.

### B. Forma de la solución buscada

$$
x_i(t) = \left(a_0 + a_1t + \cdots + a_{k-m}t^{k-m}\right)e^{\lambda t}, \qquad i = 1, \ldots, n
$$

**🔤 Diccionario:** $x_i$ cada componente del vector solución · $a_j$ coeficientes por determinar (distintos letras por componente) · el grado es **exactamente** $k - m$, ni uno más ni uno menos.

### C. Caso $k - m = 1$ (un grado)

$$
x = \left(a+bt\right)e^{\lambda t}, \qquad y = \left(c+dt\right)e^{\lambda t}, \qquad z = \left(f+gt\right)e^{\lambda t}
$$

**🔤 Diccionario:** $a,b,c,d,f,g$ son las seis incógnitas del $3\times3$ · se derivan con regla del producto: $\dot x = \left(b+a+bt\right)e^{\lambda t}$.

### D. Caso $k - m = 2$ (dos grados)

$$
x = \left(a+bt+ct^{2}\right)e^{\lambda t}, \qquad \ldots
$$

**🔤 Diccionario:** tres coeficientes por componente · el número de incógnitas crece: $n\left(k-m+1\right)$.

### E. Cómo se comparan los coeficientes

$$
\left[\text{coeficiente de } t^{j}\right]_{\text{izquierda}} = \left[\text{coeficiente de } t^{j}\right]_{\text{derecha}}, \qquad j = 0, 1, \ldots, k-m
$$

**🔤 Diccionario:** se iguala **potencia por potencia** de $t$ (no los valores numéricos); la exponencial $e^{\lambda t}$ nunca se iguala, se cancela en los dos lados.

### F. Equivalencia con los adjuntos

| Vía | Qué produce | Relación |
|---|---|---|
| Adjuntos | $\vec\beta + t\vec\alpha$ | forma cerrada con vectores |
| Indeterminados | $P(t)e^{\lambda t}$ | el mismo resultado, con constantes que hay que **identificar** |

**🔤 Diccionario:** las dos vías dan el mismo espacio de soluciones; el profesor las presenta como alternativas y deja elegir.

---

## 🔄 3. REGLAS DE ORO Y CASOS ESPECIALES

### Caso 0 — $m = k$ (sin déficit)

No se usa este método. Solo autovectores:

$$
\vec x = \sum_{i=1}^{k} C_i\vec v_i e^{\lambda t}
$$

### Caso 1 — $k - m = 1$ (el caso de clase)

Polinomios de grado $1$ en todas las componentes. Tras sustituir salen $n\left(k-m+1\right)$ ecuaciones; las incógnitas libres son exactamente $k$.

### Caso 2 — $k - m = 2$

Polinomios de grado $2$. Más incógnitas, mismo procedimiento.

### Caso 3 — Mezcla con autovalor simple

$$
\vec x = \underbrace{C\vec v e^{\mu t}}_{\text{simple}} + \underbrace{P(t)e^{\lambda t}}_{\text{repetido}}
$$

**🔤 Diccionario:** $\mu$ autovalor simple · $\lambda$ autovalor repetido · el total de constantes debe igualar $n$.

### Reglas de oro

| # | Regla | Por qué |
|---|---|---|
| 1 | **Calcular $k$ y $m$ antes de escribir nada** | el grado depende de los dos |
| 2 | **Grado exacto** $k - m$ | un grado de más duplica las incógnitas; uno de menos no cierra |
| 3 | **Comparar por potencias de $t$** | $e^{\lambda t}$ se cancela |
| 4 | **Las constantes libres son $k$** | es la multiplicidad, no el orden |
| 5 | **Verificar sustituyendo** | el sistema de coeficientes se equivoca fácil |
| 6 | **Autovector a enteros** | menos fracciones en el sistema |

---

## 🚀 4. ALGORITMOS DE RESOLUCIÓN

### 4.1 Sistemas con autovalor repetido por coeficientes indeterminados

1. Escribir $A$ y la característica.
2. Raíces y **multiplicidades** $k$.
3. Para cada raíz repetida: $r = \operatorname{rango}\left(A-\lambda I\right)$, $m = n - r$, déficit $k - m$.
4. Para cada raíz **simple**: autovector y término $C\vec v e^{\mu t}$.
5. Para la repetida: escribir el ansatz con **grado $k - m$** en cada componente.
6. Derivar cada componente (regla del producto).
7. Sustituir en el sistema y **cancelar** $e^{\lambda t}$.
8. Igualar coeficientes por potencia de $t$: sale un sistema lineal.
9. Resolver; dejar las **$k$** constantes libres.
10. Escribir la solución general sumando todas las familias.
11. Verificar por sustitución numérica.

**Plantilla mínima (ejemplo de clase, verificado):**

$$
\dot x = 2x + y + z, \qquad \dot y = -2x - z, \qquad \dot z = 2x + y + 2z
$$

$$
\det\left(A-\lambda I\right) = \left(2-\lambda\right)\left(\lambda-1\right)^{2} = 0 \;\Rightarrow\; \lambda = 2, \qquad \lambda = 1 \ \left(k = 2\right)
$$

**Raíz simple $\lambda = 2$:**

$$
\vec v_1 = \begin{pmatrix} 1 \\ -2 \\ 2 \end{pmatrix}
$$

**Raíz repetida $\lambda = 1$:** $r = 2$, $m = 3 - 2 = 1$, $k - m = 1$ → grado $1$:

$$
x = \left(a+bt\right)e^{t}, \qquad y = \left(c+dt\right)e^{t}, \qquad z = \left(f+gt\right)e^{t}
$$

Sustituyendo y comparando potencias de $t$ resultan seis ecuaciones; su solución es

$$
b = 0, \qquad d = -a, \qquad f = -a-c, \qquad g = a
$$

$$
\boxed{\vec x(t) = C_1\begin{pmatrix} 1 \\ -2 \\ 2 \end{pmatrix}e^{2t} + C_2\begin{pmatrix} 0 \\ 1 \\ -1 \end{pmatrix}e^{t} + C_3\begin{pmatrix} 1 \\ -t \\ t-1 \end{pmatrix}e^{t}}
$$

### 4.2 Verificación

| Qué | Cómo |
|---|---|
| Autovectores | $A\vec v = \lambda\vec v$ |
| Familia polinómica | sustituir en las tres ecuaciones |
| Número de constantes | debe ser igual a $n$ |
| Residual | $\sim 10^{-9}$ con valores numéricos |

---

## ✅ 5. CHECKLIST FINAL

- [ ] Probé $\lambda=1$ y $\lambda=-1$ antes de la calculadora.
- [ ] Anoté $k$ (multiplicidad) de cada raíz.
- [ ] Calculé $r = \operatorname{rango}\left(A-\lambda I\right)$ y $m = n - r$.
- [ ] El grado del polinomio es **exactamente** $k - m$.
- [ ] Puse coeficientes **distintos** en cada componente.
- [ ] Derivé con regla del producto (aparece el término $b\,e^{\lambda t}$).
- [ ] Cancelé $e^{\lambda t}$ antes de comparar.
- [ ] Comparé **potencia por potencia** de $t$.
- [ ] Dejé exactamente $k$ constantes libres en la familia repetida.
- [ ] Sumé las familias de las raíces simples.
- [ ] Total de constantes = $n$.

---

## ⚠️ 6. TRAMPAS DE ESTA CLASE

| Trampa | Consecuencia | Antídoto |
|---|---|---|
| Poner grado $k$ en vez de $k-m$ | demasiadas incógnitas, sistema incompatible | regla 1 |
| Poner grado $0$ (solo constante) | no hay solución | regla 2 |
| Olvidar el término $b\,e^{\lambda t}$ al derivar | falta una ecuación | derivar con producto |
| Comparar valores numéricos en vez de coeficientes | error de fondo | comparar potencias |
| Contar $k$ constantes como $n$ | faltan o sobran familias | regla 4 |
| No escalar el autovector a enteros | fracciones en todo el sistema | regla 6 |
| Mezclar las letras entre componentes | sistema mal planteado | una letra por coeficiente y por componente |
