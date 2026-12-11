# 📘 CHEATSHEET — ÁLGEBRA LINEAL · 10/12/2026

| Ficha | Valor |
|---|---|
| **Archivo** | `261210_VALORES_Y_VECTORES_PROPIOS.md` |
| **Tema principal** | 6.1–6.4: valores y vectores propios, polinomio característico, espacios propios, diagonalización y matrices semejantes |
| **Fecha base** | 10/12/2026 (transcripción `261210`) |
| **Fuente** | Transcripción `261210` + Nakos cap. 6 |
| **Cómo citarla** | «📘 Cheatsheet `261210_VALORES_Y_VECTORES_PROPIOS` §2.E» |
| **Notación** | $A$ de $n\times n$ · $\lambda$ valor propio · $v$ vector propio · $E_\lambda$ espacio propio · $m_a$ multiplicidad algebraica · $m_g$ geométrica |
| **No repite** | espacio nulo y nulidad → `261119`/`261124`; determinantes → `261013` |
| **🔔 Sincronización** | Publicada con `publicar.sh` el 2026-12-11 ✅ |

> ➕ = añadido/sintetizado (no literal de la fuente).

---

## 🧭 1. PROTOCOLO DE IDENTIFICACIÓN (El Radar) ➕

**Paso 0 — ¿Piden valores propios, vectores propios o diagonalizar?**
- Valores → resolver $\det(A-\lambda I)=0$ → §2.B · §4.1.
- Vectores → resolver $(A-\lambda I)x=0$ → §2.C · §4.2.
- Diagonalizar → valores + base de cada espacio + LI → §2.F, §2.G · §4.3.

**Paso 1 — Tabla de decisión**

| Si el enunciado dice… | Método | Fórmula / concepto base | 👉 Ir a |
|---|---|---|---|
| "Verifique que $v$ es vector propio de $\lambda$" | Multiplicar | $Av=\lambda v$, $v\neq0$ | §2.A · §3 Caso 0 |
| "Halle los valores propios" | Polinomio característico | $\det(A-\lambda I)=0$ | §2.B · §4.1 |
| "Halle el espacio propio de $\lambda$" | Núcleo | $E_\lambda=\nu(A-\lambda I)$ | §2.C · §4.2 |
| "Multiplicidad algebraica" | Exponente en el polinomio | $m_a(\lambda)$ | §2.D |
| "Multiplicidad geométrica" | Dimensión del espacio propio | $m_g=\dim E_\lambda$ | §2.C |
| "¿Es diagonalizable?" | $n$ vectores LI o $m_g=m_a$ | Teo 6 | §2.F · §4.3 |
| "Construya $C$ y $D$" | Columnas = vectores propios | $A=C\,D\,C^{-1}$ | §2.G · §4.3 |
| "¿$A$ es invertible?" | $0$ no es valor propio | $\det A\neq0$ | §2.E · §3 Caso 1 |
| "¿$A$ y $B$ son semejantes?" | Buscar $C$ invertible | $AC=CB$ | §2.H · §4.5 |
| "¿Qué comparten las semejantes?" | Mismos valores propios | mismo polinomio característico | §2.H |

**Frases literales del profe → método**
- *"Un vector propio es un vector diferente de cero cuya imagen es paralela a él"* → $T(v)=\lambda v$.
- *"El cero no es vector propio, por definición"* → $v\neq0$.
- *"El determinante de $A-\lambda I$ tiene que ser cero"* → así aparecen los valores propios.
- *"El polinomio característico tiene el grado del tamaño de la matriz"* → grado $n$.
- *"El espacio propio es el espacio nulo de $A-\lambda I$"* → $E_\lambda=\nu(A-\lambda I)$.
- *"La multiplicidad geométrica es la dimensión de ese espacio"* → $\dim E_\lambda$.
- *"Geométrica siempre menor o igual que algebraica"* → Teo 5.
- *"Diagonalizable si y solo si tiene $n$ vectores propios LI"* → Teo 6.
- *"Semejantes tienen los mismos valores propios"* → no los mismos vectores.
- *"Si el cero no es valor propio, la matriz es invertible"* → criterio.

---

## 🛠️ 2. CAJA DE HERRAMIENTAS (Fórmulas y Diccionario)

### A. Valor y vector propio
$$T(v)=\lambda v,\qquad v\neq0_V$$
Para una matriz:
$$Av=\lambda v,\qquad v\neq0$$
**🔤 Diccionario:** $\lambda$ valor propio (escalar) · $v$ vector propio (no nulo) · $Av$ es paralelo a $v$ · el cero **nunca** es vector propio.

### B. Polinomio y ecuación característica
$$p_A(\lambda)=\det(A-\lambda I),\qquad p_A(\lambda)=0\iff \lambda\ \text{es valor propio}$$
**🔤 Diccionario:** $I$ identidad $n\times n$ (no se resta un escalar a una matriz) · $p_A$ tiene grado $n$ · sus raíces son los valores propios (pueden ser complejas).

### C. Espacio propio y multiplicidad geométrica
$$E_\lambda=\ker(A-\lambda I)=\{x: Ax=\lambda x\}$$
$$m_g(\lambda)=\dim E_\lambda=\operatorname{nulidad}(A-\lambda I)$$
**🔤 Diccionario:** $E_\lambda$ es subespacio · incluye el cero · los vectores propios son $E_\lambda\setminus\{0\}$ · la base de $E_\lambda$ se halla como base del espacio nulo.

### D. Multiplicidad algebraica
$$p_A(\lambda)=(\lambda-\lambda_1)^{m_1}\cdots(\lambda-\lambda_k)^{m_k},\qquad m_a(\lambda_i)=m_i$$
**🔤 Diccionario:** $m_a$ = exponente de la raíz en el polinomio · la suma de las $m_a$ es $n$ (contando complejas).

### E. Teoremas clave
1. Valores propios **distintos** ⇒ sus vectores propios son LI.
2. Si $A$ es triangular (superior, inferior o diagonal), sus valores propios son las entradas de la diagonal.
3. **Teo 5:** $m_g(\lambda)\le m_a(\lambda)$ para todo $\lambda$.
4. $A$ invertible $\iff 0$ no es valor propio de $A$ ($\det A\neq0$).

**🔤 Diccionario:** triangular ⇒ polinomio ya factorizado · $m_g<m_a$ indica que faltan vectores propios.

### F. Diagonalizable (Teo 6)
$$A\ \text{diagonalizable}\iff A\ \text{tiene } n\ \text{vectores propios LI}$$
Equivalentemente: $m_g(\lambda)=m_a(\lambda)$ para todo valor propio.

**🔤 Diccionario:** $n$ = tamaño de $A$ · tener $n$ valores propios distintos es **suficiente**, no necesario (la identidad es diagonalizable con $\lambda=1$ repetido).

### G. Construcción de la diagonalización
$$A=C\,D\,C^{-1},\qquad D=\operatorname{diag}(\lambda_1,\dots,\lambda_n),\qquad C=[\,v_1\ \cdots\ v_n\,]$$
**🔤 Diccionario:** columna $j$ de $C$ = vector propio de $\lambda_j$ · el orden de $D$ y de las columnas debe coincidir · $C$ invertible porque los vectores son LI · $C$ y $D$ no son únicas.

### H. Matrices semejantes
$$A\sim B\iff \exists\,C\ \text{invertible}:\ A=C\,B\,C^{-1}\iff AC=CB$$
Si $A\sim B$, entonces $p_A=p_B$ y tienen los mismos valores propios.

**🔤 Diccionario:** la semejanza es relación de equivalencia · comparten valores propios, **no** vectores propios · el recíproco (mismo polinomio ⇒ semejantes) es falso.

### I. Verificación
$$A\,C=C\,D\iff A=C\,D\,C^{-1}$$
**🔤 Diccionario:** multiplicar $AC$ y $CD$ es más rápido que calcular $C^{-1}$; si coinciden y $C$ es invertible, la diagonalización es correcta.

---

## 🔄 3. REGLAS DE ORO / CASOS ESPECIALES

- **Caso 0 — Vector nulo:** $v=0$ nunca es vector propio (aunque $A0=\lambda0$).
- **Caso 1 — $\lambda=0$:** es valor propio $\iff A$ es singular ($\det A=0$); su espacio propio es $\nu(A)$.
- **Caso 2 — Grado:** $p_A$ tiene grado $n$; puede tener raíces complejas y repetidas.
- **Caso 3 — Triangular:** los valores propios se leen en la diagonal; no hay que expandir el determinante.
- **Caso 4 — Distintos ⇒ diagonalizable:** con $n$ valores propios distintos ya está; el recíproco no.
- **Caso 5 — Repetidos:** revisar $m_g$; si $m_g<m_a$ en algún $\lambda$, **no** es diagonalizable.
- **Caso 6 — $C$ no única:** cambiar el orden de los vectores (y de $D$) o escalarlos da otra diagonalización válida.
- **Caso 7 — Semejanza:** mismos valores propios y mismo polinomio característico; no mismos vectores.
- **Caso 8 — Verificación:** siempre comprobar $AC=CD$ y $\det C\neq0$.

---

## 🚀 4. ALGORITMOS DE RESOLUCIÓN

### 4.1 Valores propios ($2\times2$)
1. Plantear $\det(A-\lambda I)=0$.
2. Expandir y ordenar el polinomio.
3. Factorizar y leer las raíces.
4. Indicar multiplicidades algebraicas.

**Plantilla** ($A=\begin{pmatrix}4&2\\3&3\end{pmatrix}$):
$$\det\begin{pmatrix}4-\lambda&2\\3&3-\lambda\end{pmatrix}=(4-\lambda)(3-\lambda)-6=\lambda^2-7\lambda+6$$
$$\lambda^2-7\lambda+6=(\lambda-6)(\lambda-1)\ \Rightarrow\ \lambda_1=6,\ \lambda_2=1$$

### 4.2 Vectores y espacios propios
1. Para cada $\lambda$, formar $A-\lambda I$.
2. Resolver $(A-\lambda I)x=0$ (Gauss).
3. Escribir la solución general y una base de $E_\lambda$.
4. La dimensión es $m_g$.

**Plantilla** (misma $A$):
$$\lambda=6:\ A-6I=\begin{pmatrix}-2&2\\3&-3\end{pmatrix}\sim\begin{pmatrix}1&-1\\0&0\end{pmatrix}\ \Rightarrow\ x=y$$
$$E_6=\operatorname{Gen}\{(1,1)\},\qquad m_g(6)=1$$
$$\lambda=1:\ A-I=\begin{pmatrix}3&2\\3&2\end{pmatrix}\ \Rightarrow\ 3x+2y=0\ \Rightarrow\ (2,-3)$$
$$E_1=\operatorname{Gen}\{(2,-3)\},\qquad m_g(1)=1$$

### 4.3 Diagonalizar ($2\times2$)
1. Hallar valores propios y una base de cada $E_\lambda$.
2. Verificar que hay $n$ vectores LI (determinante de $C$).
3. Formar $D$ con los $\lambda$ y $C$ con los vectores en el mismo orden.
4. Verificar $AC=CD$.

**Plantilla** (misma $A$):
$$C=\begin{pmatrix}1&2\\1&-3\end{pmatrix},\qquad D=\begin{pmatrix}6&0\\0&1\end{pmatrix}$$
$$\det C=-5\neq0\ \Rightarrow\ C\ \text{invertible}$$
$$AC=\begin{pmatrix}6&2\\6&-3\end{pmatrix}=CD\ \Rightarrow\ A=C\,D\,C^{-1}$$

### 4.4 Valores propios ($3\times3$ triangular)
1. Leer la diagonal (si es triangular).
2. Escribir el polinomio factorizado y las multiplicidades.
3. Elegir un $\lambda$ y hallar su espacio propio.

**Plantilla** ($A=\begin{pmatrix}1&2&3\\0&3&4\\0&0&-2\end{pmatrix}$):
$$p_A(\lambda)=(1-\lambda)(3-\lambda)(-2-\lambda)\ \Rightarrow\ \lambda=1,\ 3,\ -2$$
$$\lambda=1:\ A-I=\begin{pmatrix}0&2&3\\0&2&4\\0&0&-3\end{pmatrix}\ \Rightarrow\ y=z=0$$
$$E_1=\operatorname{Gen}\{(1,0,0)\},\qquad m_g(1)=1=m_a(1)$$

### 4.5 Verificar matrices semejantes
1. Verificar que $C$ es invertible.
2. Calcular $AC$ y $CB$ (o $CD$).
3. Si coinciden, $A=CBC^{-1}$ y son semejantes.
4. Concluir que comparten valores propios.

**Plantilla** ($A=\begin{pmatrix}4&2\\3&3\end{pmatrix}$, $D=\begin{pmatrix}6&0\\0&1\end{pmatrix}$, $C=\begin{pmatrix}1&2\\1&-3\end{pmatrix}$):
$$\det C=-5\neq0,\qquad AC=\begin{pmatrix}6&2\\6&-3\end{pmatrix}=CD$$
$$\Rightarrow\ A\sim D\ \Rightarrow\ \text{mismos valores propios } 6,\ 1$$

---

## ✅ 5. CHECKLIST FINAL ➕

- [ ] ¿Excluí el vector cero al hablar de vectores propios?
- [ ] ¿El polinomio característico se calculó con $A-\lambda I$ (no $A-\lambda$)?
- [ ] ¿Incluí las multiplicidades algebraicas?
- [ ] ¿Resolví $(A-\lambda I)x=0$ para cada valor propio?
- [ ] ¿Comparé $m_g$ con $m_a$ en cada valor propio?
- [ ] ¿Formé $C$ con columnas en el mismo orden que $D$?
- [ ] ¿Verifiqué $\det C\neq0$ y $AC=CD$?
- [ ] ¿Marqué con ➕ lo que añadí fuera de la fuente?
