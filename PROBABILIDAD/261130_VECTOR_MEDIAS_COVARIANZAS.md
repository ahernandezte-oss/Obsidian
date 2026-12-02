# 📘 CHEATSHEET — PROBABILIDAD · 30/11/2026

> **🧾 FICHA DEL ARCHIVO**
> - **Archivo:** `261130_VECTOR_MEDIAS_COVARIANZAS.md`
> - **Fecha de transcripción:** 30/11/2026 (`AAMMDD` = `261130`)
> - **Tema principal:** VECTOR DE MEDIAS, MATRIZ DE COVARIANZAS, MATRIZ DE CORRELACIÓN Y NORMAL MULTIVARIADA
> - **Fuentes:** transcripción de la clase del 30/11 + apuntes. Complementos con `➕` (Liliana Blanco, §5.5–§5.7).
> - **Continuidad:** viene de `261125_COVARIANZA_CORRELACION`. Aquí se pasa de dos variables a un vector completo.
> - **Método de las plantillas:** inverso (destino → requisitos → cálculo), §4.0.
> - **Cómo citarla:** «📘 Cheatsheet `261130_VECTOR_MEDIAS_COVARIANZAS` §2.B».

---

## 🧭 1. PROTOCOLO DE IDENTIFICACIÓN (El Radar)

**Decisión en orden:**

1. **Paso 0 — ¿Piden resumir un vector aleatorio?** → vector de medias $\boldsymbol\mu$ y matriz $\Sigma$ (§2.A–§2.B).
2. **Paso 1 — ¿El dato es una tabla o una densidad?** → $\S4.A$ (tabla) o $\S4.B$ (integrales).
3. **Paso 2 — ¿Piden correlaciones?** → matriz $R=D\Sigma D$ (§2.D).
4. **Paso 3 — ¿Piden algo de una normal multivariada?** → marginal, combinación lineal o densidad (§2.E).
5. **Paso 4 — ¿Preguntan si $\Sigma$ es válida?** → cuadrada, simétrica y semidefinida positiva (§2.C).

| Si el enunciado dice… | Objeto | Fórmula base | 👉 Ir a |
|---|---|---|---|
| "halle el vector de medias" | **$\boldsymbol\mu=E(\mathbf X)$** | $(\mu_1,\dots,\mu_n)$ | **§2.A** + **§4.A** |
| "halle la matriz de covarianzas" | **$\Sigma$** | $E[(\mathbf X-\boldsymbol\mu)(\mathbf X-\boldsymbol\mu)^T]$ | **§2.B** + **§4.A–B** |
| "¿es una matriz de covarianzas válida?" | **semidefinida positiva** | $\mathbf a^T\Sigma\mathbf a\ge0$ | **§2.C** |
| "halle $Var(\mathbf a^T\mathbf X)$" | **forma cuadrática** | $\mathbf a^T\Sigma\mathbf a$ | **§2.C** |
| "halle la matriz de correlación" | **$R$** | $D\Sigma D$ | **§2.D** + **§4.C** |
| "$\mathbf X\sim N_n(\boldsymbol\mu,\Sigma)$" | **normal multivariada** | densidad gaussiana | **§2.E** |
| "la combinación $\sum a_iX_i$ es normal" | **caracterización** | toda combinación lineal normal | **§2.E** |
| "$\rho=0$, ¿son independientes?" | **normal ⇒ sí** | solo en la normal multivariada | **§3 Regla 6** |

> 🗣️ **Frases del profe (literales) → método**
> - "El vector de medias de un vector aleatorio es un vector compuesto por los valores esperados de las variables." → §2.A.
> - "En la diagonal principal van las varianzas y por fuera las covarianzas por pares." → §2.B.
> - "Cuadrada, simétrica y semidefinida positiva." → §2.C.
> - "Si las variables son normales, $\rho=0$ sí implica independencia." → §3 Regla 6.

---

## 🛠️ 2. CAJA DE HERRAMIENTAS (Fórmulas y Diccionario)

### A. Vector de medias

$$
E(\mathbf X)=\boldsymbol\mu=\begin{pmatrix}E(X_1)\\ \vdots\\ E(X_n)\end{pmatrix}
\qquad\text{si existen todos los }E(X_i).
$$

- **Linealidad:** $E(A\mathbf X+\mathbf b)=A\,E(\mathbf X)+\mathbf b$.
- **Matriz aleatoria:** $E(A)$ es la matriz de las esperanzas entrada a entrada.

> **🔤 Diccionario:**
> - $\boldsymbol\mu$: vector de medias; resume la **posición** del vector.
> - Si un solo $E(X_i)$ no existe, **no existe** el vector de medias.
> - La linealidad vale siempre, sin independencia.

---

### B. Matriz de covarianzas

$$
\Sigma=E\left[(\mathbf X-\boldsymbol\mu)(\mathbf X-\boldsymbol\mu)^{T}\right]
=\begin{pmatrix}
Var(X_1) & Cov(X_1,X_2) & \cdots & Cov(X_1,X_n)\\
Cov(X_2,X_1) & Var(X_2) & \cdots & Cov(X_2,X_n)\\
\vdots & & \ddots & \vdots\\
Cov(X_n,X_1) & \cdots & & Var(X_n)
\end{pmatrix}
$$

- **Entradas:** $\sigma_{ii}=Var(X_i)$ en la diagonal; $\sigma_{ij}=Cov(X_i,X_j)$ fuera.
- **Existencia:** basta $E(X_i^2)<\infty$ para todo $i$.

> **🔤 Diccionario:**
> - $\Sigma$: matriz de varianzas y covarianzas; resume la **dispersión conjunta**.
> - Es de orden $n\times n$ si el vector tiene $n$ componentes.
> - $\sigma_{ij}=\sigma_{ji}$: la simetría no es un supuesto, sale de la definición.

---

### C. Propiedades y forma cuadrática

Toda matriz de covarianzas es:

1. **Cuadrada** de orden $n$.
2. **Simétrica:** $\Sigma^T=\Sigma$.
3. **Semidefinida positiva:** para todo $\mathbf a\in\mathbb{R}^n$,
$$
\mathbf a^{T}\Sigma\,\mathbf a=\sum_{i=1}^{n}\sum_{j=1}^{n}a_ia_j\sigma_{ij}\ \ge0.
$$

**Interpretación clave:**
$$
Var(\mathbf a^{T}\mathbf X)=\mathbf a^{T}\Sigma\,\mathbf a.
$$

> **🔤 Diccionario:**
> - $\mathbf a^T\Sigma\mathbf a$: forma cuadrática; es la varianza de la combinación lineal.
> - "Semidefinida" (no "definida"): puede anularse para algún $\mathbf a\neq0$ si hay dependencia lineal.
> - **Truco de examen:** si al completar cuadrados queda una suma de cuadrados, $\Sigma$ es válida.

---

### D. Matriz de correlación

Con $D=\operatorname{diag}\left(\frac{1}{\sigma_1},\dots,\frac{1}{\sigma_n}\right)$ y $\sigma_i=\sqrt{Var(X_i)}$:
$$
R=D\,\Sigma\,D,\qquad r_{ij}=\frac{\sigma_{ij}}{\sigma_i\sigma_j}=\rho(X_i,X_j).
$$

- Diagonal de $R$: todos $1$.
- Fuera de la diagonal: $r_{ij}\in[-1,1]$.

> **🔤 Diccionario:**
> - $D$: matriz diagonal con los inversos de las desviaciones.
> - $R$ es **adimensional**: quita las unidades de $\Sigma$.
> - $R$ tiene las mismas propiedades que $\Sigma$ (cuadrada, simétrica, semidefinida).

---

### E. Distribución normal multivariada

**Definición:** $\mathbf X$ es normal $n$-variada si **toda** combinación lineal $\sum a_iX_i$ (con $a_i$ no todos nulos) es normal univariada.

**Densidad** (si $\Sigma$ es definida positiva):
$$
f(\mathbf x)=\frac{1}{(2\pi)^{n/2}|\Sigma|^{1/2}}
\exp\left(-\frac12(\mathbf x-\boldsymbol\mu)^{T}\Sigma^{-1}(\mathbf x-\boldsymbol\mu)\right).
$$

**Caso bivariado** ($\rho=\sigma_{12}/(\sigma_1\sigma_2)$):
$$
f(x_1,x_2)=\frac{1}{2\pi\sigma_1\sigma_2\sqrt{1-\rho^{2}}}
\exp\left(-\frac{1}{2(1-\rho^{2})}\left[z_1^{2}-2\rho z_1z_2+z_2^{2}\right]\right),
$$
con $z_i=\dfrac{x_i-\mu_i}{\sigma_i}$.

**Propiedades:**
1. **Marginales:** $X_i\sim N(\mu_i,\sigma_{ii})$.
2. **Combinaciones:** $A\mathbf X+\mathbf b\sim N(A\boldsymbol\mu+\mathbf b,\ A\Sigma A^{T})$.
3. **Independencia:** si $\sigma_{ij}=0$, entonces $X_i\perp X_j$.
4. La recíproca de (3) vale **solo** en la normal multivariada.

> **🔤 Diccionario:**
> - $|\Sigma|$: determinante; debe ser positivo para que exista densidad.
> - $\Sigma^{-1}$: inversa; si $\Sigma$ es singular, la normal es **degenerada** (vive en un subespacio).
> - $\rho=0$ en la normal bivariada: el exponente se separa en suma y la densidad factoriza.

---

## 🔄 3. REGLAS DE ORO Y CASOS ESPECIALES

**🟢 Regla 1 — Dos objetos resumen el vector.** $\boldsymbol\mu$ y $\Sigma$ contienen toda la información de medias, varianzas y covarianzas.

**🟢 Regla 2 — La diagonal es varianza, fuera es covarianza.** No confundir $\sigma_{ii}$ con $\sigma_i$.

**🟢 Regla 3 — La varianza de una combinación es una forma cuadrática.** $Var(\mathbf a^T\mathbf X)=\mathbf a^T\Sigma\mathbf a$.

**🟢 Regla 4 — $\Sigma$ nunca tiene un eigenvalor negativo.** Si al completar cuadrados aparece un término negativo, la matriz no es de covarianzas.

**🟢 Regla 5 — $R$ quita unidades pero no la estructura.** Misma simetría y misma positividad.

**🟢 Regla 6 — $\rho=0\Rightarrow$ independencia solo en la normal.** En general, incorrelación no es independencia (`261125` §2.E).

**🟢 Regla 7 — En la normal, lineal implica normal.** Cualquier combinación lineal de componentes normales conjuntas es normal.

**⚠️ Trampas típicas**
- Poner las covarianzas en la diagonal o las varianzas fuera.
- Calcular $Var(\mathbf a^T\mathbf X)$ como $\sum a_i^2\sigma_{ii}$ olvidando los $2a_ia_j\sigma_{ij}$.
- Creer que toda matriz simétrica es de covarianzas (falta la positividad).
- Usar la densidad con $|\Sigma|$ cuando $\Sigma$ es singular.
- Concluir independencia de $\sigma_{ij}=0$ fuera de la normal.

---

## 🚀 4. ALGORITMOS DE RESOLUCIÓN

### 📏 4.0 Protocolo: destino → requisitos → cálculo

1. **Destino:** ¿vector de medias, $\Sigma$, $R$, marginal o probabilidad?
2. **Requisitos:** qué esperanzas, varianzas y covarianzas exige.
3. **Cadena hacia atrás:** de dónde sale cada una (marginales, conjunta, integral).
4. **Cálculo:** en orden, en cadena con justificación por renglón.
5. **Verificación:** simetría, $\mathbf a^T\Sigma\mathbf a\ge0$, $|r_{ij}|\le1$.

---

### 🎯 A. $\boldsymbol\mu$ y $\Sigma$ desde una tabla

**Destino:** $\boldsymbol\mu$ y $\Sigma$.
**Requisitos:** $E(X)$, $E(Y)$, $E(X^2)$, $E(Y^2)$, $E(XY)$.
**Cadena:** marginales para los cuatro primeros; conjunta para $E(XY)$.

**Plantilla (tabla $2\times3$):**

| $X\backslash Y$ | $-1$ | $0$ | $1$ |
|---|---|---|---|
| $1$ | $\frac16$ | $\frac13$ | $0$ |
| $2$ | $\frac16$ | $\frac16$ | $\frac16$ |

$$
\begin{aligned}
E(X) &= 1\cdot\frac12+2\cdot\frac12 && \text{(marginal de }X\text{)}\\
&= \frac32 && \text{(sumar)}
\end{aligned}
$$
$$
\begin{aligned}
E(Y) &= -1\cdot\frac13+0\cdot\frac12+1\cdot\frac16 && \text{(marginal de }Y\text{)}\\
&= -\frac16 && \text{(sumar)}
\end{aligned}
$$
$$
\begin{aligned}
E(X^2) &= 1\cdot\frac12+4\cdot\frac12=\frac52, && \text{(segundo momento)}\\
E(Y^2) &= 1\cdot\frac13+1\cdot\frac16=\frac12, && \text{(segundo momento)}\\
E(XY) &= (1)(-1)\frac16+(2)(-1)\frac16+(2)(1)\frac16=-\frac16. &&
\end{aligned}
$$
$$
\begin{aligned}
Var(X) &= \frac52-\left(\frac32\right)^2=\frac14, && \text{(}E(X^2)-(EX)^2\text{)}\\
Var(Y) &= \frac12-\left(-\frac16\right)^2=\frac{17}{36}, && \text{(ídem)}\\
Cov(X,Y) &= -\frac16-\left(\frac32\right)\left(-\frac16\right)=\frac1{12}. && \text{(}E(XY)-EX\,EY\text{)}
\end{aligned}
$$

$$
\Sigma=\begin{pmatrix}\frac14 & \frac1{12}\\ \frac1{12} & \frac{17}{36}\end{pmatrix},
\qquad \boldsymbol\mu=\begin{pmatrix}\frac32\\-\frac16\end{pmatrix}.
$$

**Verificación (positividad):**
$$
\begin{aligned}
\mathbf a^T\Sigma\mathbf a &= \frac14a_1^2+\frac16a_1a_2+\frac{17}{36}a_2^2 && \text{(expandir)}\\
&= \left(\frac{a_1}{2}+\frac{a_2}{6}\right)^2+\frac49a_2^2 && \text{(completar cuadrados)}\\
&\ge0. && \text{(suma de cuadrados)}
\end{aligned}
$$

---

### 📐 B. $\boldsymbol\mu$ y $\Sigma$ desde una densidad

**Destino:** $\boldsymbol\mu$ y $\Sigma$.
**Requisitos:** $E(X)$, $E(Y)$, $E(X^2)$, $E(Y^2)$, $E(XY)$ por integrales dobles.
**Cadena:** primero el soporte; después cada integral.

**Plantilla ($f(x,y)=2$ si $0<x<y<1$):**

$$
\begin{aligned}
E(X) &= \int_{0}^{1}\!\!\int_{0}^{y}2x\,dx\,dy && \text{(soporte }0<x<y<1\text{)}\\
&= \int_{0}^{1}y^{2}\,dy && \text{(integrar en }x\text{)}\\
&= \frac13 && \text{(integrar)}
\end{aligned}
$$
$$
\begin{aligned}
E(Y) &= \int_{0}^{1}\!\!\int_{0}^{y}2y\,dx\,dy && \text{(definición)}\\
&= \int_{0}^{1}2y^{2}\,dy && \text{(integrar en }x\text{)}\\
&= \frac23 && \text{(integrar)}
\end{aligned}
$$
$$
E(X^2)=\frac16,\qquad E(Y^2)=\frac12,\qquad E(XY)=\frac14.
$$
$$
Var(X)=\frac16-\frac19=\frac1{18},\quad
Var(Y)=\frac12-\frac49=\frac1{18},\quad
Cov=\frac14-\frac29=\frac1{36}.
$$
$$
\Sigma=\begin{pmatrix}\frac1{18}&\frac1{36}\\[2pt]\frac1{36}&\frac1{18}\end{pmatrix},
\qquad \boldsymbol\mu=\begin{pmatrix}\frac13\\[2pt]\frac23\end{pmatrix}.
$$

---

### 🔗 C. Matriz de correlación

**Destino:** $R$.
**Requisitos:** $\Sigma$ y las desviaciones $\sigma_i$.
**Cadena:** $R=D\Sigma D$ con $D=\operatorname{diag}(1/\sigma_i)$.

**Plantilla (misma densidad):** $\sigma_X=\sigma_Y=\frac{1}{3\sqrt2}$.
$$
\begin{aligned}
\rho &= \frac{Cov}{\sigma_X\sigma_Y} && \text{(definición)}\\
&= \frac{1/36}{1/18} && \text{(sustituir)}\\
&= \frac12 && \text{(simplificar)}
\end{aligned}
$$
$$
R=\begin{pmatrix}1&\frac12\\[2pt]\frac12&1\end{pmatrix}.
$$

---

### 🧭 D. Trabajar con una normal multivariada

**Destino:** marginal, combinación o probabilidad.
**Requisitos:** $\boldsymbol\mu$, $\Sigma$, y la propiedad de linealidad normal.
**Cadena:** identifica $A$ y $\mathbf b$; aplica $A\mathbf X+\mathbf b\sim N(A\boldsymbol\mu+\mathbf b,A\Sigma A^T)$.

**Plantilla ($\mathbf X\sim N_2(\boldsymbol\mu,\Sigma)$ con $\boldsymbol\mu=(1,2)$, $\Sigma=\begin{pmatrix}4&1\\1&9\end{pmatrix}$; hallar la distribución de $Y=X_1+X_2$):**
$$
\begin{aligned}
A &= (1\ \ 1) && \text{(combinación)}\\
A\boldsymbol\mu &= 1+2=3 && \text{(media)}\\
A\Sigma A^{T} &= 4+9+2(1)=15 && \text{(varianza)}\\
Y &\sim N(3,15). && \text{(conclusión)}
\end{aligned}
$$

**Verificación:** $Var(Y)=VarX_1+VarX_2+2Cov=4+9+2=15$ ✓.

---

## ✅ 5. CHECKLIST FINAL (30 segundos antes de entregar)

- [ ] ¿La diagonal de $\Sigma$ son varianzas y fuera covarianzas?
- [ ] ¿$\Sigma$ es simétrica?
- [ ] ¿Comprobé $\mathbf a^T\Sigma\mathbf a\ge0$ (o completé cuadrados)?
- [ ] ¿En $Var(\mathbf a^T\mathbf X)$ incluí los $2a_ia_j\sigma_{ij}$?
- [ ] ¿$R$ tiene 1 en la diagonal y $|r_{ij}|\le1$?
- [ ] ¿Usé $A\Sigma A^T$ para la varianza de una combinación?
- [ ] ¿Evité concluir independencia de $\rho=0$ fuera de la normal?
- [ ] ¿Escribí la cuenta en cadena con su justificación por renglón?
