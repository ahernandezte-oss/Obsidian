# 📘 CHEATSHEET — ÁLGEBRA LINEAL · 01/12/2026

| Ficha | Valor |
|---|---|
| **Archivo** | `261201_NUCLEO_IMAGEN_Y_MATRIZ_DE_T.md` |
| **Tema principal** | 5.2–5.4: ejemplos y matriz de una transformación lineal, núcleo, imagen, nulidad, rango y teorema de la dimensión |
| **Fecha base** | 01/12/2026 (transcripción `ClassAL1`, partes 1 y 2) |
| **Fuente** | Transcripción `ClassAL1` + Nakos cap. 5 |
| **Cómo citarla** | «📘 Cheatsheet `261201_NUCLEO_IMAGEN_Y_MATRIZ_DE_T` §2.E» |
| **Notación** | $T:V\to W$ · $\ker T$ · $\operatorname{Im}T$ · $\operatorname{nulidad}(T)$ · $\operatorname{rango}(T)$ · $[T]$ matriz estándar |
| **No repite** | definición de transformación lineal y propiedades $T(0)$, $T(u-v)$ → `261126` |
| **🔔 Sincronización** | Publicada con `publicar.sh` el 2026-12-01 ✅ |

> ➕ = añadido/sintetizado (no literal de la fuente).

---

## 🧭 1. PROTOCOLO DE IDENTIFICACIÓN (El Radar) ➕

**Paso 0 — ¿Piden verificar, construir o analizar una $T$?**
- Verificar linealidad → dos propiedades o un contraejemplo → §4.1, §4.2.
- Construir $T$ o su matriz → imágenes de la base → §2.B, §2.C · §4.3.
- Analizar núcleo e imagen → resolver $T(v)=0$ y generar imágenes → §2.E–§2.H · §4.4.

**Paso 1 — Tabla de decisión**

| Si el enunciado dice… | Método | Fórmula / concepto base | 👉 Ir a |
|---|---|---|---|
| "¿$T$ es lineal?" | Suma y escalar | $T(u+v)=T(u)+T(v)$, $T(cu)=cT(u)$ | §2.A · §4.1 |
| "Descartar que sea lineal" | Contraejemplo | $T(0)\neq0$ o falla una propiedad | §3 Caso 0 · §4.2 |
| "Halle la matriz de $T$" | Columnas $T(e_i)$ | $[T]=[T(e_1)\ \cdots\ T(e_n)]$ | §2.B · §4.3 |
| "Conozco $T$ en una base" | Combinar imágenes | $T(\sum c_ib_i)=\sum c_iT(b_i)$ | §2.C |
| "Imagen de un generador" | Imágenes generan | $\operatorname{Im}T=\operatorname{Gen}\{T(b_i)\}$ | §2.D |
| "Halle $\ker T$" | Resolver $T(v)=0$ | preimagen del cero | §2.E · §4.4 |
| "Halle $\operatorname{Im}T$" | Generar imágenes | o $\operatorname{Col}(A)$ si es matricial | §2.F, §2.G · §4.4 |
| "Nulidad y rango" | Dimensiones | $\dim\ker T$, $\dim\operatorname{Im}T$ | §2.H |
| "Verifique el teo. de la dimensión" | Suma | $\operatorname{nulidad}+\operatorname{rango}=\dim V$ | §2.H · §4.5 |
| "Si $v_1,v_2$ son LD…" | Escalar | $T(kv_1)=kT(v_1)$ | §2.I · §3 Caso 8 |

**Frases literales del profe → método**
- *"La imagen de la suma es la suma de las imágenes"* → primera propiedad de linealidad.
- *"Conociendo las imágenes de una base conozco toda la transformación"* → combinar linealmente.
- *"Las imágenes de un generador generan la imagen de $T$"* → no exige base, basta generador.
- *"El núcleo son los vectores que van al cero"* → resolver $T(v)=0$.
- *"En una transformación matricial, el núcleo es el espacio nulo de $A$"* → $\ker T=\nu(A)$.
- *"La nulidad más el rango es la dimensión del espacio de salida"* → teo. de la dimensión.
- *"Si son LD, sus imágenes son LD; al revés no"* → cuidado con la implicación.

---

## 🛠️ 2. CAJA DE HERRAMIENTAS (Fórmulas y Diccionario)

### A. Transformación lineal (repaso)
$$T:V\to W\ \text{lineal}\iff T(u+v)=T(u)+T(v)\ \wedge\ T(cu)=cT(u)$$
**🔤 Diccionario:** la suma de la izquierda en $V$, la de la derecha en $W$ · equivale a $T(c_1v_1+c_2v_2)=c_1T(v_1)+c_2T(v_2)$ · $T(0_V)=0_W$.

### B. Matriz estándar de una transformación
$$T:\mathbb{R}^n\to\mathbb{R}^m,\quad T(x)=Ax,\qquad A=[\,T(e_1)\ \cdots\ T(e_n)\,]$$
**🔤 Diccionario:** $A$ de $m\times n$ · columna $j$ = imagen de $e_j$ · $e_j$ vectores de la base canónica.

### C. $T$ definida por imágenes de una base
$$\mathcal{B}=\{b_1,\dots,b_n\}\ \text{base},\qquad T\Big(\sum c_ib_i\Big)=\sum c_iT(b_i)$$
**🔤 Diccionario:** basta conocer $T(b_i)$ · los coeficientes $c_i$ son las coordenadas de $v$ en $\mathcal{B}$.

### D. Teorema — imágenes de un generador
$$\text{Si } V=\operatorname{Gen}\{b_1,\dots,b_k\},\ \text{entonces } \operatorname{Im}T=\operatorname{Gen}\{T(b_1),\dots,T(b_k)\}$$
**🔤 Diccionario:** no hace falta que el generador sea base · sirve para describir la imagen sin resolver sistemas.

### E. Núcleo
$$\ker T=\{v\in V: T(v)=0_W\}$$
Es un subespacio de $V$ (contiene a $0_V$; cerrado bajo suma y escalar).

**🔤 Diccionario:** también se escribe $\nu(T)$ o $\operatorname{nulo}(T)$ · es la preimagen del cero · su dimensión es la nulidad de $T$.

### F. Imagen
$$\operatorname{Im}T=\{w\in W:\ \exists v\in V,\ T(v)=w\}$$
Es un subespacio de $W$; su dimensión es el rango de $T$.

**🔤 Diccionario:** también $R(T)$ · contiene al cero de $W$ · es un subconjunto del codominio.

### G. Teorema — caso matricial
$$\text{Si } T(x)=Ax:\quad \ker T=\nu(A),\quad \operatorname{Im}T=\operatorname{Col}(A)$$
$$\operatorname{nulidad}(T)=\operatorname{nulidad}(A),\qquad \operatorname{rango}(T)=\operatorname{rango}(A)$$
**🔤 Diccionario:** $A$ de $m\times n$ · todo se reduce a $\nu(A)$ y $\operatorname{Col}(A)$ · la nulidad cuenta variables libres.

### H. Teorema de la dimensión
$$\operatorname{nulidad}(T)+\operatorname{rango}(T)=\dim V$$
**🔤 Diccionario:** $\dim V$ es la dimensión del **dominio** · si $\operatorname{Im}T\subseteq W$ y $\operatorname{rango}(T)=\dim W$, entonces $T$ es sobreyectiva · sirve para evitar calcular la imagen.

### I. Lo que se conserva y lo que no
$$\{v_1,v_2\}\ \text{LD}\ \Rightarrow\ \{T(v_1),T(v_2)\}\ \text{LD}$$
El recíproco **no** es cierto: vectores LI pueden tener imágenes LD.

**🔤 Diccionario:** $v_2=kv_1\Rightarrow T(v_2)=kT(v_1)$ · ejemplo: proyección en $x$, $e_1,e_2$ LI pero sus imágenes $(1,0),(0,0)$ son LD.

### J. Transformaciones geométricas en $\mathbb{R}^2$
| Transformación | Fórmula | Matriz |
|---|---|---|
| Reflexión eje $y$ | $(-x,y)$ | $\begin{pmatrix}-1&0\\0&1\end{pmatrix}$ |
| Reflexión eje $x$ | $(x,-y)$ | $\begin{pmatrix}1&0\\0&-1\end{pmatrix}$ |
| Reflexión origen | $(-x,-y)$ | $\begin{pmatrix}-1&0\\0&-1\end{pmatrix}$ |
| Proyección eje $x$ | $(x,0)$ | $\begin{pmatrix}1&0\\0&0\end{pmatrix}$ |
| Expansión/compresión en $x$ | $(cx,y)$ | $\begin{pmatrix}c&0\\0&1\end{pmatrix}$ |
| Corte en $x$ | $(x+cy,y)$ | $\begin{pmatrix}1&c\\0&1\end{pmatrix}$ |
| Rotación ángulo $\theta$ | — | $\begin{pmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{pmatrix}$ |

**🔤 Diccionario:** todas son lineales por ser matriciales · $c>1$ expande, $0<c<1$ comprime · corte con $c=2$ lleva $(1,1)$ a $(3,1)$.

---

## 🔄 3. REGLAS DE ORO / CASOS ESPECIALES

- **Caso 0 — Descarte rápido:** si $T(0)\neq0$, no es lineal (ej. $f(x,y)=(x,1)$).
- **Caso 1 — $T(0)=0$ no basta:** $g(x)=x^2$ cumple $g(0)=0$ y no es lineal; hay que probar o refutar con un contraejemplo.
- **Caso 2 — Producto $xy$:** $T(x,y)=xy$ no es lineal: $T(1,3)+T(2,-1)=3-2=1\neq6=T(3,2)$.
- **Caso 3 — Matriz de $T$:** se arma con las imágenes de $e_1,\dots,e_n$ en columnas.
- **Caso 4 — Núcleo:** siempre contiene al cero; si $\ker T=\{0\}$, la nulidad es $0$.
- **Caso 5 — Imagen:** $\operatorname{Im}T=\operatorname{Gen}\{T(b_i)\}$; si las imágenes son LI y son $\dim W$, es todo $W$.
- **Caso 6 — Teo. dimensión:** la suma usa $\dim V$ (dominio), no $\dim W$.
- **Caso 7 — Sobreyectividad:** si $\operatorname{rango}(T)=\dim W$, entonces $\operatorname{Im}T=W$.
- **Caso 8 — LD se conserva, LI no:** $v_1,v_2$ LI pueden ir a vectores LD (proyección).
- **Caso 9 — Transformación a un subespacio:** para $T:\mathbb{R}^2\to W$ con $W$ plano, imponer la ecuación de $W$ en la tercera coordenada.

---

## 🚀 4. ALGORITMOS DE RESOLUCIÓN

### 4.1 Verificar que $T$ es lineal
1. Tomar $u,v$ genéricos y escalar $c$.
2. Probar $T(u+v)=T(u)+T(v)$.
3. Probar $T(cu)=cT(u)$.
4. Concluir; si es matricial, dar $A$.

**Plantilla** ($T(x,y,z)=(z,y,x)$, intercambia $x$ y $z$):
$$T(u+v)=(z_1+z_2,\ y_1+y_2,\ x_1+x_2)=T(u)+T(v)$$
$$T(cu)=(cz,\ cy,\ cx)=c(z,y,x)=cT(u)\ \Rightarrow\ T\ \text{es lineal}$$

### 4.2 Descartar linealidad con un contraejemplo
1. Calcular $T(0)$; si no es $0$, terminado.
2. Si $T(0)=0$, probar con dos vectores concretos.
3. Mostrar $T(u+v)\neq T(u)+T(v)$ (o el escalar).

**Plantilla** ($T(x,y)=xy$):
$$T((1,3)+(2,-1))=T(3,2)=6,\qquad T(1,3)+T(2,-1)=3-2=1$$
$$6\neq1\ \Rightarrow\ T\ \text{no es lineal}$$

### 4.3 Hallar la matriz estándar y $T$ desde imágenes de una base
1. Si dan $T$ por fórmula, calcular $T(e_j)$ y ponerlos en columna.
2. Si dan imágenes de una base $\{b_1,b_2\}$, escribir $v=\alpha b_1+\beta b_2$.
3. Resolver $\alpha,\beta$ (sistema o inversa).
4. Aplicar $T(v)=\alpha T(b_1)+\beta T(b_2)$.

**Plantilla** ($T(1,-1)=(5,-8)$, $T(2,2)=(-9,4)$):
$$\alpha=\frac{x-y}{2},\qquad \beta=\frac{x+y}{4}$$
$$T(x,y)=\frac{x-y}{2}(5,-8)+\frac{x+y}{4}(-9,4)$$
$$T(10,-15)=\frac{25}{2}(5,-8)-\frac{5}{4}(-9,4)=\left(\frac{295}{4},-105\right)$$

### 4.4 Núcleo, imagen, nulidad y rango
1. Si es matricial, escribir $A$.
2. Núcleo: resolver $Ax=0$; base y dimensión (nulidad).
3. Imagen: columnas pivote de $A$ (base) o imágenes de una base del dominio.
4. Rango = número de pivotes; verificar teo. de la dimensión.

**Plantilla** ($T(x,y,z)=(x-y,\ y+z)$):
$$A=\begin{pmatrix}1&-1&0\\0&1&1\end{pmatrix},\qquad \ker T:\ x=y,\ z=-y\ \Rightarrow\ \ker T=\operatorname{Gen}\{(1,1,-1)\}$$
$$\operatorname{nulidad}(T)=1,\qquad \operatorname{Im}T=\mathbb{R}^2,\quad \operatorname{rango}(T)=2$$
$$1+2=3=\dim\mathbb{R}^3\ \checkmark$$

### 4.5 Usar el teorema de la dimensión
1. Calcular la nulidad (suele ser más fácil).
2. Despejar rango: $\operatorname{rango}=\dim V-\operatorname{nulidad}$.
3. Comparar con $\dim W$ para decidir si es sobreyectiva.

**Plantilla** ($T:\mathbb{R}^4\to P_2$, $\dim P_2=3$, con nulidad $1$):
$$\operatorname{rango}(T)=4-1=3=\dim P_2\ \Rightarrow\ \operatorname{Im}T=P_2$$
$$T\ \text{es sobreyectiva}$$

### 4.6 Transformación de $\mathbb{R}^2$ a un plano
1. Escribir la ecuación del plano y despejar la coordenada dependiente.
2. Definir $T(x,y)$ con esa coordenada.
3. Dar la matriz con las imágenes de $e_1,e_2$.

**Plantilla** ($W=\{(x,y,z):2x-y+3z=0\}$, $z=\frac{y-2x}{3}$):
$$T(x,y)=\left(x,\ y,\ \frac{y-2x}{3}\right),\qquad [T]=\begin{pmatrix}1&0\\0&1\\-\frac23&\frac13\end{pmatrix}$$

---

## ✅ 5. CHECKLIST FINAL ➕

- [ ] ¿Probé suma y escalar, o di un contraejemplo concreto?
- [ ] ¿Verifiqué $T(0)=0$ antes de concluir?
- [ ] ¿La matriz de $T$ tiene las imágenes de $e_i$ en columnas?
- [ ] ¿El núcleo quedó como subespacio con base y dimensión?
- [ ] ¿La imagen es generada por imágenes de una base o por columnas pivote?
- [ ] ¿Verifiqué nulidad + rango $=\dim V$?
- [ ] ¿Distinguí "LD se conserva" de "LI se conserva"?
- [ ] ¿Marqué con ➕ lo que añadí fuera de la fuente?
