# 📘 CHEATSHEET — TEORÍA DE CONJUNTOS · 01/12/2026

> **🧾 FICHA DEL ARCHIVO**
> - **Archivo:** `261201_MULTIPLICACION_ORDINAL.md`
> - **Fecha de transcripción:** 01/12/2026 (`AAMMDD` = `261201`)
> - **Tema principal:** ARITMÉTICA ORDINAL II — **multiplicación ordinal** (definición, cálculo, propiedades, tipo del producto lexicográfico), **potenciación** (definición y ejemplos) y **ordinal inicial / cardinal** (inicio).
> - **Continuidad:** cierra lo pendiente de la **suma** 📘 `261126_SUMA_ORDINAL` §6 (cancelación, monotonía, resta, yuxtaposición) y usa el funcional sobre $\mathbf{Ord}$ de 📘 `261117` §2.F. **No repite** la suma: la cita.
> - **Fuente:** transcripción de clase. Lo agregado o completado por mí va con `➕`.
> - **Cómo citarla:** «📘 Cheatsheet `261201_MULTIPLICACION_ORDINAL` §2.B (definición de $\alpha\cdot\beta$)».

**📎 Prerrequisitos:** suma ordinal y sus propiedades 📘 `261126` §2.C–§2.E; ordinal, límite, tipo de orden (norma) 📘 `261112` §2.B y §2.E; recursión sobre $\mathbf{Ord}$ 📘 `261117` §2.F.

---

## 🧭 1. PROTOCOLO DE IDENTIFICACIÓN (El Radar)

**Decisión en orden:**

1. **Paso 0 — ¿Es suma, producto, potencia o cardinal?** La **forma** del cálculo lo dice: aparece $\alpha+\beta$ → suma; $\alpha\cdot\beta$ → §2.B; $\alpha^{\beta}$ → §2.E; «inicial/cardinal» → §2.F.
2. **Paso 1 — ¿Se calcula o se prueba?** Calcular → cláusula según el **segundo** argumento ($0$, sucesor, límite). Probar → inducción sobre el segundo argumento (§2.D).
3. **Paso 2 — ¿Hay que interpretarlo como orden?** Suma $\leftrightarrow$ **yuxtaposición** (§2.A); producto $\leftrightarrow$ **lexicográfico horizontal** (§2.D.9); potencia $\leftrightarrow$ soportes (§2.E).
4. **Paso 3 — ¿Es una propiedad con desigualdades?** Revisar si se puede **cancelar** y de qué lado (§2.A y §2.D).
5. **Paso 4 — ¿Piden el cardinal?** Primero el **ordinal inicial** equipotente; el menor de todos es el cardinal (§2.F).

| Si el enunciado pide… | Objeto | Herramienta | 👉 Ir a |
|---|---|---|---|
| «calcule $2\cdot\omega$», «$\omega\cdot2$» | producto en un límite/sucesor | cláusulas de $\cdot$ | **§2.B** · §4.A |
| «pruebe $\alpha\cdot\beta$ es ordinal» | buena definición | inducción simple | **§2.D.1** · §4.B |
| «¿es distributiva?» | distributividad | **solo por izquierda** | **§2.D.7** · §3.1 |
| «tipo de orden de $A\times B$» | lexicográfico horizontal | teorema fuerte | **§2.D.9** · §4.E |
| «calcule $\omega^2$, $2^\omega$» | potencia | cláusulas de potencia | **§2.E** · §4.C |
| «¿$\alpha$ es inicial?» | ordinal inicial | ningún $\beta<\alpha$ equipotente | **§2.F** · §4.D |
| «halle $\lvert A\rvert$» | cardinal | buen orden $+$ tipo mínimo | **§2.F** · §4.D |

**Frases del profe → método:**

- «$2\cdot\omega=\omega$, pero $\omega\cdot2=\omega+\omega$: **la multiplicación no es conmutativa**.» → el orden de los factores cambia el resultado (§2.D.5).
- «La multiplicación **distribuye la suma por izquierda**; por derecha, no.» → el factor que distribuye va a la izquierda (§2.D.7).
- «$\alpha\cdot\beta$ son **$\beta$ copias de $\alpha$**.» → primero $\alpha$, luego otra copia de $\alpha$, etc. (§2.C).
- «Si alguno de los dos es límite, el producto es límite.» → §2.D.6.
- «Un ordinal inicial no es lo mismo que un límite.» → $\omega+\omega$ es límite y **no** es inicial (§2.F).
- «El cardinal es el **menor** ordinal inicial equipotente al conjunto.» → §2.F.

---

## 🛠️ 2. CAJA DE HERRAMIENTAS

### 0. Definiciones para desenvolver (qué probar con cada una)

| Término | Definición (📘) | Se desenvuelve como | Para usarla hay que probar |
|---|---|---|---|
| **Producto ordinal** $\alpha\cdot\beta$ | §2.B | cláusulas: $\beta=0$, $\beta=\gamma+1$, $\beta=\lambda$ límite | que $\beta$ caiga en una sola cláusula; en límite, la unión |
| **Potencia ordinal** $\alpha^{\beta}$ | §2.E | $\alpha^0=1$, $\alpha^{\beta+1}=\alpha^{\beta}\cdot\alpha$, $\alpha^{\lambda}=\bigcup_{\delta<\lambda}\alpha^{\delta}$ | ídem |
| **Ordinal inicial** | §2.F | $\alpha$ ordinal y $(\forall\beta\in\alpha)\,\beta\not\approx\alpha$ | que **ningún** ordinal menor sea equipotente |
| **Tipo de orden (norma)** | `261112` §2.B | el único ordinal isomorfo al buen orden | existencia (reemplazo) y unicidad |
| **Lexicográfico horizontal** | §2.D.9 | $(a,b)\prec(a',b')\iff b<b'\ \vee\ (b=b'\wedge a<a')$ | que sea buen orden y calcular su tipo |

---

### A. Cierre de la suma (lo que quedó pendiente)

**A.1 — Suma = yuxtaposición.** Si $(A,<)$ y $(B,\prec)$ son buenos órdenes **disjuntos**:

$$
\operatorname{ot}(A\oplus B)=\operatorname{ot}(A)+\operatorname{ot}(B)
$$

Idea: si $\alpha=\operatorname{ot}(A)$, $\beta=\operatorname{ot}(B)$ con isomorfismos $f:A\to\alpha$, $g:B\to\beta$, se define

$$
H(b):=\alpha+g(b)\qquad(b\in B)
$$

$H$ es isomorfismo de $B$ sobre $\{\alpha+\gamma:\gamma<\beta\}$ (parte final de $\alpha+\beta$); $f\cup H$ es isomorfismo de $A\oplus B$ sobre $\alpha+\beta$. Por eso la suma **es** pegar un orden detrás de otro.

**A.2 — Cancelación por la izquierda.** $\alpha+\beta=\alpha+\gamma\Rightarrow\beta=\gamma$.

**A.3 — Monotonía.**
$$
\alpha<\beta\ \Rightarrow\ \gamma+\alpha<\gamma+\beta
\qquad
\alpha\le\beta\ \Rightarrow\ \alpha+\gamma\le\beta+\gamma
$$

La segunda **no** se puede reforzar a $<$: $1<2$ pero $1+\omega=2+\omega=\omega$. Tampoco se cancela la desigualdad por la derecha.

**A.4 — Límite a la derecha.** Si $\beta$ es límite, entonces $\alpha+\beta$ es límite.

**A.5 — Resta ordinal.** Si $\alpha<\beta$, existe un **único** $\gamma$ con $\alpha+\gamma=\beta$:

$$
\gamma:=\operatorname{ot}\left(\beta\setminus\alpha\right)
\qquad\Longrightarrow\qquad
\beta=\alpha+\gamma
$$

Es la yuxtaposición $\alpha\oplus(\beta\setminus\alpha)$ (todo elemento de $\alpha$ es menor que todo elemento de $\beta\setminus\alpha$). Solo se define cuando $\alpha\le\beta$; **no hay resta general**.

> **🔤 Diccionario:** $\oplus$ = yuxtaposición; $\operatorname{ot}$ = tipo de orden; $\beta\setminus\alpha$ = diferencia de conjuntos (no es un ordinal, pero sí un conjunto bien ordenado por $\in$).

---

### B. Definición del producto ordinal

Se **fija $\alpha$** y se define por recursión sobre $\beta$:

$$
\alpha\cdot0:=0
\qquad
\alpha\cdot(\beta+1):=\alpha\cdot\beta+\alpha
\qquad
\alpha\cdot\lambda:=\bigcup_{\delta<\lambda}(\alpha\cdot\delta)
\quad(\lambda\ \text{límite},\ \lambda\neq0)
$$

**Propiedad funcional que la soporta** (con $\gamma$ fijo): $\rho_{\gamma}$ definida por

$$
\rho_{\gamma}(0)=\gamma\cdot0=0,\qquad
\rho_{\gamma}(\beta+1)=\rho_{\gamma}(\beta)+\gamma,\qquad
\rho_{\gamma}(\lambda)=\bigcup_{\delta<\lambda}\rho_{\gamma}(\delta)
$$

y se define $\alpha\cdot\beta:=\rho_{\alpha}(\beta)$. **Es el mismo esquema de la suma** cambiando $+1$ por $+\alpha$.

**Lectura:** $\alpha\cdot\beta$ es **$\beta$ copias de $\alpha$** puestas una detrás de otra.

> **🔤 Diccionario:** $\alpha\cdot\beta$: ordinal; **no** es el producto cartesiano (ese es un conjunto de parejas, §2.D.9). $\rho_{\alpha}$: funcional con parámetro $\alpha$.

---

### C. Cálculo: cadenas

**$2\cdot\omega$ (el segundo factor es límite):**

$$
2\cdot\omega
=\bigcup_{n<\omega}(2\cdot n)
\qquad(\text{cláusula límite})
$$
$$
=\bigcup_{n<\omega}\{0,2,4,\dots,2n\}
\qquad(2\cdot n=2n\ \text{en los naturales})
$$
$$
=\omega
\qquad(\text{unión no acotada de naturales})
$$

**$\omega\cdot2$ (el segundo factor es sucesor):**

$$
\omega\cdot2
=\omega\cdot1+\omega
\qquad(2=1+1,\ \text{cláusula sucesor})
$$
$$
=(\omega\cdot0+\omega)+\omega
\qquad(1=0+1)
$$
$$
=(0+\omega)+\omega
\qquad(\omega\cdot0=0)
$$
$$
=\omega+\omega
\qquad(0\ \text{neutro})
$$

Por tanto $2\cdot\omega=\omega\neq\omega+\omega=\omega\cdot2$: **no es conmutativa**.

| Cálculo | Resultado | Por qué |
|---|---|---|
| $3\cdot4$ | $12$ | cuatro copias de $3$ |
| $\omega\cdot0$ | $0$ | cláusula base |
| $\omega\cdot1$ | $\omega$ | $\omega\cdot0+\omega$ |
| $\omega\cdot3$ | $\omega+\omega+\omega$ | tres copias |
| $(\omega+\omega)\cdot2$ | $(\omega+\omega)+(\omega+\omega)$ | dos copias |
| $2\cdot\omega$ | $\omega$ | unión de pares |
| $\omega\cdot2$ | $\omega+\omega$ | dos copias de $\omega$ |

---

### D. Propiedades del producto

**D.1 — $\alpha\cdot\beta$ es un ordinal.** Inducción simple en $\beta$ (ejercicio de clase): base $0$; sucesor suma un ordinal; límite es unión de un conjunto de ordinales (reemplazo).

**D.2 — En los naturales coincide con el producto usual.**

**D.3 — Cero.** $\alpha\cdot0=0$ por definición; $0\cdot\alpha=0$ para todo $\alpha$ (inducción; en límite, unión de ceros).

**D.4 — Uno es neutro.** $\alpha\cdot1=\alpha$; $1\cdot\alpha=\alpha$ (inducción; en límite, $\bigcup_{\delta<\lambda}\delta=\lambda$).

**D.5 — No conmutativa.** $2\cdot\omega=\omega\neq\omega+\omega=\omega\cdot2$ (§2.C).

**D.6 — Límites.** Si $\alpha$ es límite **o** $\beta$ es límite, entonces $\alpha\cdot\beta$ es límite.

**D.7 — Distributividad (solo por izquierda).**

$$
\alpha\cdot(\beta+\gamma)=\alpha\cdot\beta+\alpha\cdot\gamma
$$

**Por derecha falla:** $(1+1)\cdot\omega=2\cdot\omega=\omega$, mientras que $1\cdot\omega+1\cdot\omega=\omega+\omega\neq\omega$.

**D.8 — Cancelación y monotonía.**

$$
\alpha\neq0\ \wedge\ \alpha\cdot\beta=\alpha\cdot\gamma\ \Longrightarrow\ \beta=\gamma
$$

$$
\gamma\neq0\ \wedge\ \alpha<\beta\ \Longrightarrow\ \gamma\cdot\alpha<\gamma\cdot\beta
\qquad
\alpha<\beta\ \Longrightarrow\ \alpha\cdot\gamma\le\beta\cdot\gamma
$$

(Al multiplicar a la **derecha** la desigualdad estricta solo se conserva como $\le$.)

**D.9 — Teorema fuerte: el producto es el lexicográfico horizontal.** Si $(A,<)$ y $(B,\prec)$ son buenos órdenes con tipos $\alpha$ y $\beta$, y se ordena $A\times B$ por

$$
(a,b)\prec_{h}(a',b')\iff b\prec b'\ \vee\ \left(b=b'\ \wedge\ a<a'\right)
$$

entonces

$$
\operatorname{ot}\left(A\times B,\prec_{h}\right)=\alpha\cdot\beta
$$

**Lectura:** primero se agotan **todas** las $a$ con la misma $b$, y después se pasa a la siguiente $b$; eso son $\beta$ bloques de tamaño $\alpha$.

> **🔤 Diccionario:** $\prec_{h}$: compara **primero la segunda** coordenada; $\alpha\cdot\beta$ = $\beta$ copias de $\alpha$; **no** confundir con $\alpha\times\beta$.

---

### E. Potenciación ordinal (introducción)

$$
\alpha^{0}:=1
\qquad
\alpha^{\beta+1}:=\alpha^{\beta}\cdot\alpha
\qquad
\alpha^{\lambda}:=\bigcup_{\delta<\lambda}\alpha^{\delta}
\quad(\lambda\ \text{límite},\ \lambda\neq0)
$$

**Convenio:** $0^{0}:=1$ (la clase lo adopta; con $0$ la teoría de exponentes ordinales es especial).

**Ejemplos en cadena:**

$$
\omega^{1}
=\omega^{0}\cdot\omega
=1\cdot\omega
=\omega
$$

$$
\omega^{2}
=\omega^{1}\cdot\omega
=\omega\cdot\omega
$$

$$
2^{\omega}
=\bigcup_{n<\omega}2^{n}
=\bigcup_{n<\omega}\{1,2,4,\dots,2^{n}\}
=\omega
\qquad(\text{potencias no acotadas})
$$

$$
\omega^{\omega}
=\bigcup_{n<\omega}\omega^{n}
\qquad(\text{límite; unión numerable de numerables})
$$

**Leyes básicas** (➕: estándar; la clase no las probó):

$$
\alpha^{\beta+\gamma}=\alpha^{\beta}\cdot\alpha^{\gamma}
\qquad
\left(\alpha^{\beta}\right)^{\gamma}=\alpha^{\beta\cdot\gamma}
\qquad
\alpha^{1}=\alpha
\qquad
1^{\alpha}=1
$$

Si $\alpha>1$ y $\lambda$ es límite, entonces $\alpha^{\lambda}$ es límite.

> **🔤 Diccionario:** $\alpha^{\beta}$: **no** es cardinal (no cuenta funciones todavía: eso es la exponenciación cardinal, §6). $\omega^{\omega}$ es un ordinal **numerable**, no un cardinal no contable.

---

### F. Ordinal inicial y cardinal

**Definición.** $\alpha$ es **ordinal inicial** si

$$
\alpha\ \text{es ordinal}
\qquad\wedge\qquad
(\forall\beta\in\alpha)\ \beta\not\approx\alpha
$$

Es decir: **ningún ordinal menor** es equipotente con él.

| Ordinal | ¿Inicial? | Por qué |
|---|---|---|
| $0$, todo $n\in\omega$ | sí | ningún natural es equipotente a otro menor |
| $\omega$ | sí | los elementos de $\omega$ son naturales, finitos |
| $\omega+1$ | **no** | $\omega+1\approx\omega$ (mover $0$ al final) |
| $\omega+\omega$ | **no** | $\omega+\omega\approx\omega$ (pares e impares) |
| $\omega\cdot2$, $\omega\cdot n$ | **no** | todos numerables |

**Teorema 8.1.** Si $\alpha$ es inicial y $\beta$ es ordinal con $\alpha\approx\beta$, entonces $\alpha\le\beta$.

Prueba: si $\beta\in\alpha$, entonces $\beta\approx\alpha$ contradice la definición; por tricotomía, $\alpha\le\beta$.

**Teorema (existencia y unicidad del inicial).** Para todo conjunto $A$ existe un **único** ordinal inicial $\alpha$ con $A\approx\alpha$.

- **Existencia:** $\mathcal X=\{R\subseteq A\times A:R\ \text{es buen orden de } A\}\neq\emptyset$ (Zermelo). Por reemplazo, $B=\{\operatorname{ot}(R):R\in\mathcal X\}$ es un conjunto no vacío de ordinales; sea $\alpha=\min B$. Si $\beta\in\alpha$ y $\beta\approx\alpha$, entonces $\beta\approx A$, luego $\beta\in B$, contradiciendo $\alpha=\min B$. Así $\alpha$ es inicial.
- **Unicidad:** si $\alpha,\alpha'$ son iniciales y ambos $\approx A$, entonces $\alpha\approx\alpha'$; por 8.1, $\alpha\le\alpha'$ y $\alpha'\le\alpha$, luego $\alpha=\alpha'$.

**Cardinal.** $\lvert A\rvert:=\alpha$, el único ordinal inicial equipotente a $A$. Para $A$ finito, $\lvert A\rvert=n$; $\lvert\omega\rvert=\omega$; $\lvert\mathbb R\rvert$ es el menor inicial equipotente a $\mathbb R$ (existe por Zermelo, **no se conoce cuál**).

> **🔤 Diccionario:** **inicial** $\neq$ **límite**: $\omega+\omega$ es límite y no inicial; $\omega+1$ no es límite ni inicial. $\lvert A\rvert$: cardinal (un ordinal inicial, no un número natural salvo finitos).

---

## 🔄 3. REGLAS DE ORO Y TRAMPAS

### 3.1 Confusiones que cuestan el parcial

| Confusión | Correcto |
|---|---|
| «$2\cdot\omega=\omega\cdot2$» | **No**: $2\cdot\omega=\omega$; $\omega\cdot2=\omega+\omega$ |
| «El producto distribuye por ambos lados» | Solo **por izquierda**: $\alpha\cdot(\beta+\gamma)$; por derecha falla con $(1+1)\cdot\omega$ |
| «$\alpha\cdot\beta=\alpha\times\beta$» | El producto es un **ordinal**; $\alpha\times\beta$ es el conjunto de parejas. El ordinal es el **tipo** del lexicográfico horizontal |
| «Puedo cancelar siempre» | Solo si $\alpha\neq0$: $0\cdot\omega=0\cdot1$ |
| «La potencia cuenta funciones» | Eso es la exponenciación **cardinal**; la ordinal se define por recursión (§2.E) |
| «$2^{\omega}$ es no contable» | **No**: $2^{\omega}=\omega$; es una unión numerable de finitos |
| «Inicial = límite» | $\omega+\omega$ es límite y no inicial; $0$ es inicial y límite |
| «El cardinal de $\mathbb R$ es $\omega$» | No: $\mathbb R$ no es numerable; su cardinal es un inicial no contable |

### 3.2 Reglas de bolsillo

1. **Fija el factor izquierdo** y haz recursión en el derecho; si el ordinal raro está a la izquierda, cambia de estrategia.
2. **$\alpha\cdot\beta$ = $\beta$ copias de $\alpha$**; el primer factor es el bloque, el segundo cuenta bloques.
3. **En límite, une**: $\alpha\cdot\lambda=\bigcup_{\delta<\lambda}\alpha\cdot\delta$.
4. **Distribuye solo por izquierda**; para la derecha busca contraejemplo con $\omega$.
5. **Producto de límite:** si algún factor es límite, el producto es límite.
6. **Potencia:** base $0$ o $1$ son casos especiales; $2^{\omega}=\omega$.
7. **Inicial:** verifica que **ningún** $\beta<\alpha$ sea equipotente; no basta que $\alpha$ sea límite.
8. **Cardinal:** es el **menor** inicial equipotente; usa Zermelo $+$ reemplazo $+$ mínimo.
9. **Suma vs producto:** suma = yuxtaposición; producto = lexicográfico horizontal; no las mezcles.
10. **Toda igualdad de ordinales** se cierra con la definición o con un teorema citado; no con «es claro».

---

## 🚀 4. ALGORITMOS DE RESOLUCIÓN

### A. Calcular $\alpha\cdot\beta$

1. **Mira $\beta$:** $0$, sucesor o límite.
2. **$\beta=0$:** resultado $0$.
3. **$\beta=\gamma+1$:** calcula $\alpha\cdot\gamma$ y **suma $\alpha$**.
4. **$\beta$ límite:** calcula el patrón $\alpha\cdot\delta$ y toma la **unión**.

**Plantilla ($2\cdot\omega$):** §2.C.

### B. Probar una propiedad $P(\beta)$ de $\alpha\cdot\beta$

1. **Fija $\alpha$** y enuncia $P(\beta)$.
2. **Inducción simple:** $P(0)$; $P(\gamma)\Rightarrow P(\gamma+1)$ (usa $\alpha\cdot(\gamma+1)=\alpha\cdot\gamma+\alpha$); límite: $(\forall\delta<\lambda)P(\delta)\Rightarrow P(\lambda)$.
3. **En el límite** usa reemplazo y que la unión de ordinales es ordinal.

### C. Calcular $\alpha^{\beta}$

1. **$\beta=0$:** $1$.
2. **$\beta=\gamma+1$:** $\alpha^{\gamma}\cdot\alpha$.
3. **$\beta$ límite:** $\bigcup_{\delta<\beta}\alpha^{\delta}$.
4. **Simplifica** con $\alpha^{1}=\alpha$, $1^{\alpha}=1$, $\alpha^{0}=1$.

**Plantilla ($\omega^{2}$):** $\omega^{2}=\omega^{1}\cdot\omega=\omega\cdot\omega$.

### D. Decidir si $\alpha$ es inicial / hallar $\lvert A\rvert$

1. **Inicial:** para cada $\beta<\alpha$, verifica que **no** haya biyección $\beta\to\alpha$. Atajo: si $\alpha$ es sucesor, **no** es inicial (quita el máximo); si es numerable e infinito, **no** es inicial salvo $\omega$.
2. **Cardinal:** bien ordena $A$ (Zermelo), toma el tipo $\alpha$; repite sobre **todos** los buenos órdenes y toma el **mínimo** de los tipos: ese es $\lvert A\rvert$.

### E. Usar el tipo de orden

1. **Suma:** $\operatorname{ot}(A\oplus B)=\operatorname{ot}(A)+\operatorname{ot}(B)$.
2. **Producto:** $\operatorname{ot}(A\times B,\prec_{h})=\operatorname{ot}(A)\cdot\operatorname{ot}(B)$.
3. **Verifica** que los órdenes son buenos y que la suma es **disjunta** (si no, disyunta con $\{i\}\times A_i$).

---

## ✅ 5. CHECKLIST FINAL

- [ ] ¿Clasifiqué el **segundo** argumento en $0$/sucesor/límite?
- [ ] ¿En límite usé **unión** y justifiqué el reemplazo?
- [ ] ¿Escribí $\alpha\cdot\beta$ como $\beta$ copias de $\alpha$?
- [ ] ¿Evité usar distributividad por la derecha?
- [ ] ¿Revisé si el factor que cancelo es $\neq0$?
- [ ] ¿En potencias distinguí ordinal de cardinal?
- [ ] ¿Para inicial verifiqué **todos** los $\beta<\alpha$?
- [ ] ¿Toda la matemática va en $...$ y en bloque con doble dólar, sin bloques de código?

---

## 🔗 6. LO QUE QUEDÓ ABIERTO EN CLASE

| Pendiente | Estado |
|---|---|
| **Teorema fuerte de potenciación** (tipo de $A^{B}$ con soporte) | Enunciado; **no** probado («demasiado largo») |
| **Leyes de exponentes ordinales** | Solo las básicas; sin prueba en clase |
| **Asociatividad del producto** | Dejada como ejercicio |
| **Aritmética cardinal** (suma, producto, exponenciación cardinal) | Apenas se define el cardinal; sigue |
| **Alephs, hipótesis del continuo** | No vistos |
| **¿Cuántos tipos de buen orden hay en $\mathbb N$?** | Se discutió (infinitos); si son numerables o no, **no** se resolvió |
