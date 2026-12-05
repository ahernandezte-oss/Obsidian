# 📘 CHEATSHEET — TEORÍA DE CONJUNTOS · 03/12/2026

> **🧾 FICHA DEL ARCHIVO**
> - **Archivo:** `261203_CARDINALES.md`
> - **Fecha de transcripción:** 03/12/2026 (`AAMMDD` = `261203`)
> - **Tema principal:** CARDINALES — cardinal como ordinal inicial, número de Hartog, alephs, aritmética cardinal (suma, producto, potenciación, sumatorias/productorias), absorción y hipótesis del continuo.
> - **Continuidad:** retoma la definición de $\lvert A\rvert$ de 📘 `261201_MULTIPLICACION_ORDINAL` §2.F y el funcional sobre $\mathbf{Ord}$ de 📘 `261117` §2.F. **No repite** ordinales ni aritmética ordinal: los cita.
> - **Fuente:** transcripción de clase. Lo agregado o completado por mí va con `➕`.
> - **Cómo citarla:** «📘 Cheatsheet `261203_CARDINALES` §2.C (alephs)».

**📎 Prerrequisitos:** ordinal inicial y $\lvert A\rvert$ 📘 `261201` §2.F; ordinales/límites 📘 `261112` §2.E; recursión sobre $\mathbf{Ord}$ 📘 `261117` §2.F; Zermelo y reemplazo 📘 `261105` §2.A y `261117` §2.A.

---

## 🧭 1. PROTOCOLO DE IDENTIFICACIÓN (El Radar)

1. **Paso 0 — ¿Se pide un cardinal, un aleph o una operación?** Cardinal de un conjunto → §2.A; siguiente cardinal → §2.B–§2.C; $\kappa+\lambda$, $\kappa\cdot\lambda$, $\kappa^{\lambda}$ → §2.D.
2. **Paso 1 — ¿Los cardinales son finitos o infinitos?** En infinitos manda la **absorción** (§2.D.3); en finitos, la aritmética usual.
3. **Paso 2 — ¿Se pide demostrar que algo es cardinal?** Probar que es un ordinal inicial (§2.A) o que es un aleph (§2.C.4).
4. **Paso 3 — ¿Hay que comparar cardinales?** Inyección/suprayección/Cantor–Bernstein (§2.A.3); nunca “contar” a ojo.
5. **Paso 4 — ¿Aparece $2^{\aleph_0}$?** Es $\lvert\mathbb R\rvert$; la pregunta de si es $\aleph_1$ es **HC** (§2.E), no un teorema.

| Si el enunciado pide… | Objeto | Herramienta | 👉 Ir a |
|---|---|---|---|
| «calcule $\lvert A\rvert$» | cardinal | ordinal inicial equipotente | **§2.A** · §4.A |
| «pruebe que $\alpha$ es cardinal» | inicial | ningún $\beta<\alpha$ equipotente | **§2.A.1** · §4.B |
| «siguiente cardinal», «$\aleph_\alpha$» | aleph | Hartog / recursión | **§2.B–§2.C** · §4.C |
| «$\kappa+\lambda$», «$\kappa\cdot\lambda$» | aritmética cardinal | absorción: $\max$ | **§2.D.3** · §4.D |
| «$\kappa^{\lambda}$», «$2^{\kappa}$» | potenciación | $\lvert\kappa^{\lambda}\rvert$; Cantor | **§2.D.4** · §4.E |
| «¿$2^{\aleph_0}=\aleph_1$?» | HC | independiente de ZFC | **§2.E** |

**Frases del profe → método:**
- «La suma y el producto cardinales **no generan cardinales más grandes**; la potenciación sí.» → absorción (§2.D.3) y Cantor (§2.D.4).
- «Aritmética cardinal y aritmética ordinal **no son lo mismo**.» → $\omega+\omega$ ordinal $\neq$ $\omega+\omega$ cardinal (§3.1).
- «El número de Hartog es **el siguiente cardinal**.» → §2.B.
- «$\aleph_0=\omega$; el que sigue es $\aleph_1$, no $\omega+1$.» → §2.C.
- «Entre $\aleph_\alpha$ y su Hartog **no hay cardinales**.» → §2.C.3.

---

## 🛠️ 2. CAJA DE HERRAMIENTAS

### 0. Definiciones para desenvolver

| Término | Definición (📘) | Se desenvuelve como | Para usarla hay que probar |
|---|---|---|---|
| **Cardinal** $\lvert A\rvert$ | §2.A | el único ordinal inicial $\alpha$ con $A\approx\alpha$ | existencia y unicidad |
| **Ordinal inicial** | `261201` §2.F | $\alpha$ ordinal y $(\forall\beta\in\alpha)\,\beta\not\approx\alpha$ | que ningún menor es equipotente |
| **Número de Hartog** $H(A)$ | §2.B | menor inicial no dominado por $A$ | que existe y es inicial |
| **Aleph** $\aleph_\alpha$ | §2.C | $\aleph_0=\omega$, $\aleph_{\alpha+1}=H(\aleph_\alpha)$, $\aleph_\lambda=\bigcup$ | que está bien definido (recursión en $\mathbf{Ord}$) |
| **Suma cardinal** $\kappa+\lambda$ | §2.D | $\lvert(\kappa\times\{0\})\cup(\lambda\times\{1\})\rvert$ | que es disjunta y se toma el cardinal |
| **Producto cardinal** $\kappa\cdot\lambda$ | §2.D | $\lvert\kappa\times\lambda\rvert$ | ídem |
| **Potencia cardinal** $\kappa^{\lambda}$ | §2.D | $\lvert\kappa^{\lambda}\rvert=\lvert\{f:\lambda\to\kappa\}\rvert$ | ídem |
| **HC / HCG** | §2.E | $2^{\aleph_0}=\aleph_1$ / $2^{\aleph_\alpha}=\aleph_{\alpha+1}$ | es un **axioma adicional**, no un teorema |

---

### A. Cardinal = ordinal inicial

**Definición.** $\lvert A\rvert$ es el único ordinal inicial $\alpha$ con $A\approx\alpha$ (existencia: 📘 `261201` §2.F). Para $A$ finito, $\lvert A\rvert=n$.

**A.1 — Caracterización.** $\alpha$ es cardinal $\iff$ $\alpha$ es un ordinal inicial $\iff$ ningún $\beta<\alpha$ cumple $\beta\approx\alpha$.

**A.2 — Igualdad.** $\lvert A\rvert=\lvert B\rvert\iff A\approx B$. Prueba: ambos son iniciales equipotentes a $A$ y $B$; dos iniciales equipotentes son iguales.

**A.3 — Comparar cardinales.** Para conjuntos $A,B$:
$$
A\preccurlyeq B\iff\lvert A\rvert\le\lvert B\rvert
\qquad
A\prec B\iff\lvert A\rvert<\lvert B\rvert
$$
Herramientas: inyección ($A\preccurlyeq B$), suprayección ($B\preccurlyeq A$), Cantor–Bernstein ($A\approx B$).

**A.4 — Los iniciales infinitos son límite.** Si $\alpha$ es inicial e infinito, $\alpha$ es límite. (Si $\alpha=\beta+1$, la biyección que mueve el máximo da $\alpha\approx\beta$, contradicción.) Excepción: los naturales no vacíos son iniciales y sucesores.

> **🔤 Diccionario:** $\approx$ equipotencia; $\preccurlyeq$ dominancia; inicial $\neq$ límite ($\omega+\omega$ es límite y no inicial).

---

### B. Número de Hartog: el siguiente cardinal

$$
H(A):=\min\left\{\alpha\ \text{inicial}:\ A\prec\alpha\right\}
\qquad\left(\text{el menor inicial que no es dominado por } A\right)
$$

**Construcción.** Sea
$$
\mathcal X=\left\{\operatorname{ot}(B,R):\ B\subseteq A,\ R\ \text{buen orden de } B\right\}
$$
El reemplazo sobre el conjunto de buenos órdenes de subconjuntos de $A$ da que $\mathcal X$ es un **conjunto** de ordinales; se prueba que $\mathcal X$ es un **ordinal** (transitivo y bien ordenado por $\in$) y que es **inicial**. Ese ordinal es $H(A)$.

**Propiedades.** $A\prec H(A)$; $H(A)$ es cardinal; $A\approx B\Rightarrow H(A)=H(B)$; $H(\omega)=\omega_1$ (el primer cardinal no contable).

**Plantilla (inicialidad, por contradicción):** si $\beta\in H(A)$ y $\beta\approx H(A)$, como $\beta\in H(A)$ es tipo de un buen orden de un subconjunto de $A$, se copia ese orden a $H(A)$ mediante la biyección y se obtiene $H(A)\in H(A)$: contradicción.

> **🔤 Diccionario:** $H(A)$ se llama también $\aleph(A)$; **no** es $\lvert A\rvert$: es el cardinal **siguiente** que no alcanza a $A$.

---

### C. Alephs

$$
\aleph_0:=\omega
\qquad
\aleph_{\alpha+1}:=H\left(\aleph_\alpha\right)
\qquad
\aleph_\lambda:=\bigcup_{\delta<\lambda}\aleph_\delta
\quad(\lambda\ \text{límite})
$$

Definición por recursión transfinita sobre $\mathbf{Ord}$: existe y es única (📘 `261117` §2.F).

**C.1 — Cada $\aleph_\alpha$ es un ordinal infinito inicial (cardinal).** Inducción en $\alpha$: $\aleph_0=\omega$; sucesor, Hartog; límite, unión de iniciales.

**C.2 — Estrictamente creciente.** $\aleph_\alpha<\aleph_{\alpha+1}$ y $\alpha<\beta\Rightarrow\aleph_\alpha<\aleph_\beta$.

**C.3 — No hay cardinales entre $\aleph_\alpha$ y su Hartog.** $\aleph_{\alpha+1}$ es el **siguiente** cardinal: no existe $\kappa$ con $\aleph_\alpha<\kappa<\aleph_{\alpha+1}$.

**C.4 — Todo cardinal infinito es un aleph.** Para todo cardinal infinito $\kappa$ existe un único $\alpha$ con $\kappa=\aleph_\alpha$.

**C.5 — No existe el conjunto de todos los cardinales.** La colección de los cardinales es una **clase** propia ($\mathbf{Card}$); si existiera, su unión daría un cardinal mayor que todos.

> **🔤 Diccionario:** $\aleph_1=H(\omega)$; **no** es $\omega+1$. $\aleph_\omega=\bigcup_{n<\omega}\aleph_n$.

---

### D. Aritmética cardinal

**Definiciones** (con $\kappa=\lvert K\rvert$, $\lambda=\lvert L\rvert$):

$$
\kappa+\lambda:=\left\lvert\left(K\times\{0\}\right)\cup\left(L\times\{1\}\right)\right\rvert
\qquad
\kappa\cdot\lambda:=\lvert K\times L\rvert
\qquad
\kappa^{\lambda}:=\left\lvert K^{L}\right\rvert=\left\lvert\{f:L\to K\}\right\rvert
$$

$$
\sum_{i\in I}\kappa_i:=\left\lvert\bigcup_{i\in I}\left(K_i\times\{i\}\right)\right\rvert
\qquad
\prod_{i\in I}\kappa_i:=\left\lvert\prod_{i\in I}K_i\right\rvert
$$

**D.1 — Propiedades básicas.** $+$ y $\cdot$ son conmutativas, asociativas y distributivas (la $\cdot$ distribuye sobre $+$ por ambos lados: aquí sí, porque son conmutativas). Neutros: $\kappa+0=\kappa$, $\kappa\cdot1=\kappa$. Potencia: $\kappa^0=1$, $\kappa^1=\kappa$, $1^\kappa=1$.

**D.2 — Leyes de exponentes.**
$$
\kappa^{\lambda+\mu}=\kappa^{\lambda}\cdot\kappa^{\mu}
\qquad
\left(\kappa^{\lambda}\right)^{\mu}=\kappa^{\lambda\cdot\mu}
\qquad
\left(\kappa\cdot\lambda\right)^{\mu}\ \text{NO se distribuye en general}
$$

**D.3 — Absorción (el teorema central).** Si $\kappa,\lambda$ son cardinales **infinitos**:
$$
\kappa+\lambda=\kappa\cdot\lambda=\max(\kappa,\lambda)
$$
Consecuencias: $\kappa+\kappa=\kappa$, $\kappa\cdot\kappa=\kappa$, $\kappa+n=\kappa$, $\kappa\cdot n=\kappa$ ($n\ge1$ finito), $\kappa^{n}=\kappa$ ($n\ge1$ finito).

**Prueba (esqueleto).** Si $\kappa\le\lambda$: $\lambda\le\kappa+\lambda\le\lambda+\lambda=2\cdot\lambda\le\lambda\cdot\lambda=\lambda$ (la última igualdad es $\lambda\cdot\lambda=\lambda$); igual para el producto. Por Cantor–Bernstein/igualdad de ordinales, $\kappa+\lambda=\lambda$.

**D.4 — $\kappa\cdot\kappa=\kappa$.** Para $\kappa=\aleph_\alpha$, se ordena $\kappa\times\kappa$ con el buen orden de tipo $\beta$ (lexicográfico sobre el máximo de las componentes) y se prueba $\beta=\kappa$ por inducción en $\alpha$: $\beta\ge\kappa$; si $\beta>\kappa$, un segmento inicial daría $\aleph_\alpha\in\aleph_\alpha$, contradicción. Es la prueba larga del tema.

**D.5 — Cantor.** Para todo cardinal $\kappa$:
$$
\kappa<2^{\kappa}=\lvert\mathcal P(\kappa)\rvert
$$
(la diagonal de Cantor; $2^\kappa$ **sí** genera un cardinal mayor).

> **🔤 Diccionario:** $\kappa^{\lambda}$ cardinal = cardinal de **funciones**; no confundir con $\kappa$ elevado a $\lambda$ ordinal (§3.1).

---

### E. Hipótesis del continuo

$$
\text{HC:}\quad 2^{\aleph_0}=\aleph_1
\qquad\qquad
\text{HCG:}\quad 2^{\aleph_\alpha}=\aleph_{\alpha+1}\ \ (\forall\alpha)
$$

- $2^{\aleph_0}=\lvert\mathbb R\rvert=\lvert\mathcal P(\mathbb N)\rvert$.
- Por Cantor, $2^{\aleph_0}>\aleph_0$; por C.3, $2^{\aleph_0}\ge\aleph_1$.
- HC afirma que **no hay** cardinales intermedios; es **independiente** de ZFC (no se prueba ni se refuta).
- HCG implica HC (caso $\alpha=0$); también es independiente.

> **🔤 Diccionario:** HC no es un teorema: es un axioma adicional. En un parcial, “demuestre HC” es imposible; “enuncie HC” o “use HC” sí.

---

## 🔄 3. REGLAS DE ORO Y TRAMPAS

### 3.1 Confusiones que cuestan el parcial

| Confusión | Correcto |
|---|---|
| «$\omega+\omega$ cardinal $=\omega\cdot2$» | Cardinal: $\aleph_0+\aleph_0=\aleph_0$. Ordinal: $\omega+\omega=\omega\cdot2>\omega$. **Son operaciones distintas** |
| «$\kappa\cdot\kappa$ crece» | Para $\kappa$ infinito, $\kappa\cdot\kappa=\kappa$; solo la potencia crece |
| «$\aleph_1=2^{\aleph_0}$» | Eso **es** HC, no un teorema; solo se sabe $2^{\aleph_0}\ge\aleph_1$ |
| «$\aleph_1=\omega+1$» | $\omega+1$ es un ordinal sucesor y **no** es cardinal; $\aleph_1=H(\omega)$ |
| «Todo límite es inicial» | $\omega+\omega$ es límite y no inicial; inicial $\Rightarrow$ límite (salvo finitos), no al revés |
| «$H(A)=\lvert A\rvert$» | $H(A)$ es el **siguiente** cardinal: $A\prec H(A)$ |
| «$2^\kappa$ es contable para $\kappa$ contable» | $2^{\aleph_0}>\aleph_0$ (Cantor) |
| «Existe el conjunto de todos los cardinales» | Es la clase $\mathbf{Card}$: no es conjunto |

### 3.2 Reglas de bolsillo

1. **Cardinal infinito $+$ o $\cdot$ cardinal infinito $=$ el mayor**; no hay que calcular casi nada.
2. **La potencia no se absorbe**: $2^\kappa>\kappa$ siempre.
3. **Para probar $\kappa=\lambda$**: doble desigualdad con inyecciones (o CBS).
4. **Para probar que $\alpha$ es cardinal**: ningún $\beta<\alpha$ equipotente.
5. **Para el siguiente cardinal**: Hartog $H(\kappa)$, no $\kappa+1$.
6. **$\aleph_0=\omega$**; $\aleph_1$ es el primer no contable; $\aleph_\omega$ es el supremo de los $\aleph_n$.
7. **HC no se demuestra**: se enuncia o se usa como hipótesis.
8. **Toda igualdad de cardinales** se justifica con una biyección, una inyección o un teorema citado; no con «tienen el mismo tamaño».

---

## 🚀 4. ALGORITMOS DE RESOLUCIÓN

### A. Calcular $\lvert A\rvert$

1. **Busca una biyección** con un ordinal conocido: $n$, $\omega$, $\omega_1$, $2^{\aleph_0}$.
2. **Si $A$ es finito**, $\lvert A\rvert=n$.
3. **Si $A$ es infinito numerable**, $\lvert A\rvert=\aleph_0$.
4. **Si $A$ es $\mathbb R$, $\mathcal P(\mathbb N)$ o $\mathbb N^{\mathbb N}$**, $\lvert A\rvert=2^{\aleph_0}$.
5. **Si no hay biyección explícita**, usa CBS: inyección en ambos sentidos.

### B. Probar que $\alpha$ es un cardinal

1. **$\alpha$ ordinal** (transitivo + $\in$ buen orden).
2. **Inicial:** supón $\beta<\alpha$ con $\beta\approx\alpha$ y llega a contradicción (normalmente $\alpha\in\alpha$).
3. **Cierra:** $\alpha=\lvert\alpha\rvert$.

### C. Construir $H(A)$

1. **Toma todos los buenos órdenes de subconjuntos de $A$**.
2. **Reemplazo:** sus tipos forman un conjunto $\mathcal X$ de ordinales.
3. **Prueba que $\mathcal X$ es un ordinal** (transitivo + bien ordenado por $\in$).
4. **Prueba que es inicial** (si $\beta\in\mathcal X$ y $\beta\approx\mathcal X$, se copia el orden y $\mathcal X\in\mathcal X$, contradicción).
5. **Concluye** $H(A)=\mathcal X$ y $A\prec H(A)$.

### D. Calcular aritmética cardinal

1. **Verifica que los cardinales son infinitos.**
2. **Suma/producto:** aplica $\kappa+\lambda=\kappa\cdot\lambda=\max$.
3. **Potencia:** $\kappa^n=\kappa$; $2^\kappa$ se deja indicado (o se compara con $\aleph$).
4. **Sumatoria/productoria:** usa la definición con unión/producto indexado; en cardinales infinitos suele absorber el índice o el término mayor.

### E. Comparar cardinales con AC

1. **Inyección** $A\to B$ ⇒ $\lvert A\rvert\le\lvert B\rvert$.
2. **Suprayección** $A\twoheadrightarrow B$ ⇒ $\lvert B\rvert\le\lvert A\rvert$ (usa AC / inversa derecha).
3. **CBS:** inyecciones en ambos sentidos ⇒ igualdad.
4. **Cantor:** $\lvert A\rvert<2^{\lvert A\rvert}$.

---

## ✅ 5. CHECKLIST FINAL

- [ ] ¿Distinguí cardinal de ordinal (suma/producto/potencia)?
- [ ] ¿Verifiqué que los cardinales son infinitos antes de absorber?
- [ ] ¿Para «siguiente cardinal» usé Hartog y no $\kappa+1$?
- [ ] ¿Para HC escribí «hipótesis», no «teorema»?
- [ ] ¿Toda igualdad de cardinales tiene su biyección o su cita?
- [ ] ¿Probé que el ordinal es inicial (no solo límite)?
- [ ] ¿$2^{\aleph_0}$ lo dejé como cardinal y no como $\aleph_1$ sin HC?
- [ ] ¿Toda la matemática va en $...$ y en bloque con doble dólar, sin bloques de código?

---

## 🔗 6. LO QUE QUEDÓ ABIERTO EN CLASE

| Pendiente | Estado |
|---|---|
| **$\kappa\cdot\kappa=\kappa$** | Probado para alephs con la prueba larga; queda como molde a reconstruir |
| **Leyes de exponentes cardinales** | Enunciadas; algunas como ejercicio |
| **HC / HCG** | Enunciadas; independencia de ZFC solo mencionada |
| **Jerarquía de von Neumann $V_\alpha$** | **No** se vio en esta clase; si no aparece en la próxima, queda fuera del examen |
| **Aritmética de grandes cardinales (sumatorias/productorias)** | Solo definidas; sin desarrollo profundo |
