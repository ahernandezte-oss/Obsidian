# 📘 CHEATSHEET — ÁLGEBRA LINEAL · 03/12/2026

| Ficha | Valor |
|---|---|
| **Archivo** | `261203_MATRIZ_DE_T_E_INYECTIVIDAD.md` |
| **Tema principal** | 5.3–5.4: matriz de $T$ respecto a bases, núcleo e imagen vía la matriz, inyectividad, sobreyectividad e isomorfismos |
| **Fecha base** | 03/12/2026 (transcripción `ClassAL2`, partes 1 y 2) |
| **Fuente** | Transcripción `ClassAL2` + Nakos cap. 5 |
| **Cómo citarla** | «📘 Cheatsheet `261203_MATRIZ_DE_T_E_INYECTIVIDAD` §2.D» |
| **Notación** | $T:V\to W$ · $\mathcal{B}$ base de $V$ · $\mathcal{B}'$ base de $W$ · $A=[T]_{\mathcal{B}}^{\mathcal{B}'}$ · $\nu(A)$ · $\operatorname{Col}(A)$ |
| **No repite** | definición de TL, núcleo e imagen → `261126`/`261201`; espacio nulo y columna → `261124` |
| **🔔 Sincronización** | Publicada con `publicar.sh` el 2026-12-03 ✅ |

> ➕ = añadido/sintetizado (no literal de la fuente).

---

## 🧭 1. PROTOCOLO DE IDENTIFICACIÓN (El Radar) ➕

**Paso 0 — ¿Piden la matriz de $T$ o clasificar $T$?**
- Matriz (con o sin bases) → columnas $[T(b_j)]_{\mathcal{B}'}$ → §2.A, §2.B.
- Clasificar ($1$ a $1$, sobre, isomorfismo) → núcleo, rango y pivotes → §2.D–§2.G.

**Paso 1 — Tabla de decisión**

| Si el enunciado dice… | Método | Fórmula / concepto base | 👉 Ir a |
|---|---|---|---|
| "Matriz de $T$ respecto a $\mathcal{B},\mathcal{B}'$" | Coordenadas de imágenes | $A=([T(b_1)]_{\mathcal{B}'}\cdots[T(b_n)]_{\mathcal{B}'})$ | §2.A · §4.1 |
| "Matriz estándar de $T$" | Imágenes de $e_j$ | $A=[T(e_1)\cdots T(e_n)]$ | §2.B · §4.2 |
| "Halle $\ker T$ con la matriz" | Espacio nulo | $v\in\ker T\iff[v]_{\mathcal{B}}\in\nu(A)$ | §2.C · §4.2 |
| "Halle $\operatorname{Im}T$ con la matriz" | Espacio columna | $w\in\operatorname{Im}T\iff[w]_{\mathcal{B}'}\in\operatorname{Col}(A)$ | §2.C · §4.2 |
| "¿$T$ es inyectiva?" | Núcleo o pivotes | $\ker T=\{0\}\iff\operatorname{nulidad}=0$ | §2.D · §4.3, §4.4 |
| "¿$T$ es sobreyectiva?" | Rango | $\operatorname{rango}=\dim W\iff A$ tiene $m$ pivotes | §2.E |
| "¿$T$ es isomorfismo?" | Biyectiva | inyectiva + sobreyectiva; $A$ invertible | §2.F |
| "$\dim V=\dim W$" | Equivalencia | inyectiva $\iff$ sobreyectiva | §2.G |
| "$n>m$ o $m>n$" | Cotas | $n>m$ no inyectiva; $m>n$ no sobre | §2.G |
| "$T$ inyectiva y $\{v_i\}$ LI" | Imágenes LI | $\{T(v_i)\}$ LI | §2.H |
| "$T$ dada por matriz diagonal" | Leer imágenes de la base | $T(b_j)=a_{jj}b_j$ | §4.5 |

**Frases literales del profe → método**
- *"Las columnas de $A$ son las imágenes de la base, en coordenadas de la otra base"* → definición de la matriz asociada.
- *"No es lo mismo que la matriz de cambio de base, porque ahora hay una transformación"* → no confundir.
- *"El núcleo de $T$ es el espacio nulo de $A$"* → en coordenadas.
- *"La imagen de $T$ es el espacio columna de $A$"* → en coordenadas.
- *"Inyectiva si y solo si el núcleo es solo el cero"* → nulidad $0$.
- *"Sobre si y solo si tiene $m$ pivotes"* → rango $=\dim W$.
- *"Si las dimensiones son iguales, inyectiva y sobre son equivalentes"* → teo. de la dimensión.
- *"Inyectiva conserva la independencia"* → imágenes de un LI son LI.

---

## 🛠️ 2. CAJA DE HERRAMIENTAS (Fórmulas y Diccionario)

### A. Matriz de $T$ respecto a dos bases
$$\mathcal{B}=\{b_1,\dots,b_n\}\subseteq V,\quad \mathcal{B}'=\{b'_1,\dots,b'_m\}\subseteq W$$
$$A_{\mathcal{B}\to\mathcal{B}'}=[\,[T(b_1)]_{\mathcal{B}'}\ \cdots\ [T(b_n)]_{\mathcal{B}'}\,]\in M_{mn}$$
$$[T(v)]_{\mathcal{B}'}=A\,[v]_{\mathcal{B}}$$
**🔤 Diccionario:** $A$ tiene $m$ filas (llegada) y $n$ columnas (salida) · es única · no es la matriz de cambio de base (allí $T=\mathrm{id}$).

### B. Caso estándar $\mathbb{R}^n\to\mathbb{R}^m$
$$T(x)=Ax,\qquad A=[T(e_1)\ \cdots\ T(e_n)]$$
**🔤 Diccionario:** $e_j$ base canónica · la columna $j$ es la imagen de $e_j$ · toda TL $\mathbb{R}^n\to\mathbb{R}^m$ es matricial.

### C. Núcleo e imagen vía la matriz
$$v\in\ker T\iff[v]_{\mathcal{B}}\in\nu(A),\qquad w\in\operatorname{Im}T\iff[w]_{\mathcal{B}'}\in\operatorname{Col}(A)$$
$$\operatorname{nulidad}(T)=\operatorname{nulidad}(A),\qquad \operatorname{rango}(T)=\operatorname{rango}(A)$$
**🔤 Diccionario:** $\nu(A)$ espacio nulo · $\operatorname{Col}(A)$ espacio columna · las dimensiones coinciden con las de $A$.

### D. Inyectividad
$$T\ \text{inyectiva}\ (1\text{ a }1)\iff \ker T=\{0_V\}\iff \operatorname{nulidad}(T)=0$$
**🔤 Diccionario:** elementos distintos tienen imágenes distintas · equivale a $T(u)=T(v)\Rightarrow u=v$ · con matriz: $A$ tiene $n$ pivotes.

### E. Sobreyectividad
$$T\ \text{sobreyectiva}\iff \operatorname{Im}T=W\iff \operatorname{rango}(T)=\dim W$$
Con matriz: $A$ tiene $m$ pivotes (uno por fila).

**🔤 Diccionario:** todo $w\in W$ tiene preimagen · "sobre" = sobreyectiva · no confundir con inyectiva.

### F. Isomorfismo
$$T\ \text{isomorfismo}\iff T\ \text{inyectiva y sobreyectiva}$$
Con matriz: $A$ es cuadrada e invertible.

**🔤 Diccionario:** isomorfismo = biyectiva + lineal · exige $\dim V=\dim W$ · $A$ invertible ⇔ $n$ pivotes.

### G. Dimensiones y existencia
$$\dim V=\dim W\ \Rightarrow\ (T\ \text{inyectiva}\iff T\ \text{sobreyectiva})$$
$$\dim V>\dim W\ \Rightarrow\ T\ \text{no es inyectiva};\qquad \dim V<\dim W\ \Rightarrow\ T\ \text{no es sobreyectiva}$$
**🔤 Diccionario:** $n=\dim V$, $m=\dim W$ · se apoya en el teo. de la dimensión · sirve para descartar sin calcular.

### H. Inyectividad y conservación de LI
$$T\ \text{inyectiva y } \{v_1,\dots,v_k\}\ \text{LI}\ \Rightarrow\ \{T(v_1),\dots,T(v_k)\}\ \text{LI}$$
**🔤 Diccionario:** sin inyectividad es falso (proyección manda LI a LD) · la recíproca no se usa.

### I. Subespacios de $\mathbb{R}^3$ (para imagen y núcleo)
Los subespacios de $\mathbb{R}^3$ son: $\{0\}$, rectas por el origen, planos por el origen y $\mathbb{R}^3$.

**🔤 Diccionario:** por dimensión: $0,1,2,3$ · si $\operatorname{rango}=2$ en $\mathbb{R}^3$, la imagen es un plano.

---

## 🔄 3. REGLAS DE ORO / CASOS ESPECIALES

- **Caso 0 — Orden de las bases:** cambiar el orden cambia las columnas de $A$. La base es ordenada.
- **Caso 1 — No confundir matrices:** matriz de $T$ (aquí) vs. matriz de cambio de base (🔗 `261119`).
- **Caso 2 — Dirección:** $[T(v)]_{\mathcal{B}'}=A[v]_{\mathcal{B}}$; no se multiplica al revés.
- **Caso 3 — Núcleo:** $T$ inyectiva ⇔ núcleo $\{0\}$ ⇔ nulidad $0$ ⇔ $A$ con $n$ pivotes.
- **Caso 4 — Imagen:** $T$ sobre ⇔ rango $=m$ ⇔ $A$ con $m$ pivotes.
- **Caso 5 — Isomorfismo:** exige dimensiones iguales y $A$ invertible.
- **Caso 6 — Cotas:** $n>m$ descarta inyectividad; $m>n$ descarta sobreyectividad.
- **Caso 7 — LI:** solo se conserva si $T$ es inyectiva.
- **Caso 8 — Diagonal:** si $A$ es diagonal, $T(b_j)=a_{jj}b_j$; con eso y linealidad se reconstruye $T$.
- **Caso 9 — Verificación:** siempre revisar nulidad $+$ rango $=n$.

---

## 🚀 4. ALGORITMOS DE RESOLUCIÓN

### 4.1 Matriz de $T$ respecto a $\mathcal{B}$ y $\mathcal{B}'$
1. Calcular $T(b_j)$ para cada vector de $\mathcal{B}$.
2. Escribir cada imagen en coordenadas de $\mathcal{B}'$.
3. Poner esos vectores en columna.
4. Verificar con un $v$: $[T(v)]_{\mathcal{B}'}=A[v]_{\mathcal{B}}$.

**Plantilla** ($T(x,y)=(2x+y,\ x-y,\ x+4y)$, $\mathcal{B}=\{e_2,e_1\}$, $\mathcal{B}'=\{e_3,e_2,e_1\}$):
$$T(e_2)=(1,-1,4)\ \Rightarrow\ [T(e_2)]_{\mathcal{B}'}=(4,-1,1)$$
$$T(e_1)=(2,1,1)\ \Rightarrow\ [T(e_1)]_{\mathcal{B}'}=(1,1,2)$$
$$A=\begin{pmatrix}4&1\\-1&1\\1&2\end{pmatrix}$$
$$T(-4,6):\ [v]_{\mathcal{B}}=(6,-4),\quad A(6,-4)=(20,-10,-2)$$
$$T(v)=20e_3-10e_2-2e_1=(-2,-10,20)$$

### 4.2 Matriz estándar, núcleo e imagen
1. Armar $A$ con $T(e_j)$ en columnas.
2. Núcleo: resolver $Ax=0$.
3. Imagen: columnas pivote de $A$.
4. Nulidad, rango y verificación.

**Plantilla** ($T(x,y,z)=(x-y+z,\ -2x+2y-2z)$):
$$A=\begin{pmatrix}1&-1&1\\-2&2&-2\end{pmatrix}\sim\begin{pmatrix}1&-1&1\\0&0&0\end{pmatrix}$$
$$\ker T=\operatorname{Gen}\{(1,1,0),(-1,0,1)\},\quad \operatorname{nulidad}=2$$
$$\operatorname{Im}T=\operatorname{Gen}\{(1,-2)\},\quad \operatorname{rango}=1,\quad 2+1=3\ \checkmark$$

### 4.3 Clasificar con pivotes
1. Contar pivotes de $A$ ($n$ columnas, $m$ filas).
2. $n$ pivotes ⇔ inyectiva; $m$ pivotes ⇔ sobreyectiva.
3. Si $m=n$ y hay $n$ pivotes ⇔ isomorfismo.

**Plantilla** ($A$ de $3\times4$ con 3 pivotes):
$$3=m\ \Rightarrow\ \text{sobreyectiva};\qquad 3<4=n\ \Rightarrow\ \text{no inyectiva}$$

### 4.4 Clasificar con el núcleo
1. Resolver $T(v)=0$.
2. Nulidad $0$ ⇔ inyectiva.
3. Usar teo. dimensión para el rango y compararlo con $\dim W$.
4. Concluir inyectiva/sobre/biyectiva.

**Plantilla** ($T(x,y)=(x-y,\ x+2y)$):
$$x-y=0,\ x+2y=0\ \Rightarrow\ y=0,\ x=0\ \Rightarrow\ \ker T=\{0\}$$
$$\operatorname{nulidad}=0\ \Rightarrow\ \text{inyectiva};\quad \operatorname{rango}=2-0=2=\dim\mathbb{R}^2\ \Rightarrow\ \text{sobre}$$
$$\Rightarrow\ T\ \text{es isomorfismo}$$

### 4.5 Reconstruir $T$ desde una matriz diagonal
1. Identificar la base $\mathcal{B}'$ y el tamaño de $A$ (da $n$).
2. Leer $T(b_j)=a_{jj}b_j$.
3. Escribir $q$ en la base y aplicar linealidad.
4. Verificar con un polinomio concreto.

**Plantilla** ($T:P_2\to P_2$, $A=\operatorname{diag}(1,2,3)$, $\mathcal{B}'=\{-x+x^2,\ 1+x,\ x\}$):
$$T(-x+x^2)=-x+x^2,\quad T(1+x)=2(1+x),\quad T(x)=3x$$
$$q=a_0+a_1x+a_2x^2=c_1(-x+x^2)+c_2(1+x)+c_3x$$
$$c_2=a_0,\quad c_1=a_2,\quad c_3=a_1+a_2-a_0$$
$$T(q)=2a_0+(3a_1-a_0+2a_2)x+a_2x^2$$

---

## ✅ 5. CHECKLIST FINAL ➕

- [ ] ¿Anoté el orden de $\mathcal{B}$ y $\mathcal{B}'$?
- [ ] ¿Las columnas de $A$ son coordenadas en $\mathcal{B}'$, no en la estándar?
- [ ] ¿Usé $[T(v)]_{\mathcal{B}'}=A[v]_{\mathcal{B}}$ en la dirección correcta?
- [ ] ¿Núcleo = espacio nulo de $A$ y dimensión = nulidad?
- [ ] ¿Imagen = espacio columna de $A$ y dimensión = rango?
- [ ] ¿Inyectiva ⇔ nulidad $0$ ⇔ $n$ pivotes?
- [ ] ¿Sobre ⇔ rango $=m$ ⇔ $m$ pivotes?
- [ ] ¿Verifiqué nulidad + rango $=n$?
- [ ] ¿Marqué con ➕ lo que añadí fuera de la fuente?
