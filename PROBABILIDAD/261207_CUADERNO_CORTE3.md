# 📕 CUADERNO MAESTRO — PROBABILIDAD · CORTE 3

> **🧾 FICHA**
> - **Archivo:** `261207_CUADERNO_CORTE3.md` (versión de trabajo).
> - **Examen:** lunes **14/12/2026, 16:00**, escrito.
> - **Alcance:** Blanco cap. **5** (vectores) + cap. **6** (condicional) + cap. **7** (límites).
> - **Franjas:** 6 (23,25 h reales; 10:00–12:00 + 14:00–15:15 del 14 son 3,25 h).
> - **Estado (08/12):** el tema de la clase 07/12 (convergencia/TCL) ya está en `261207_CONVERGENCIA_TCL` y entra en #4. La recuperación del primer parcial va integrada en #2–#6: misma hoja del 14/12, sin día extra.
> - **⚡ Arranque rápido:** cada sesión empieza por su diagnóstico o recall; no leas el cuaderno completo antes.
> - **Relación con el otro archivo:** `261207_PLAN_PARCIAL_FINAL.md` queda como tabla de tiempos y Plan B ampliado. Este cuaderno es el que se usa para estudiar.

---

## 0. EL CUADERNO, ANTES DE EMPEZAR

### 0.1 Objetivo verificable del corte

Al terminar las 6 franjas, **sin apuntes**, debes poder:

1. **Escribir y desenvolver** las definiciones de: densidad conjunta, marginal, condicional, esperanza condicional, covarianza, matriz de covarianzas, convergencia y TCL.
2. **Demostrar** P1 (factorización), P2 (torre), P3 (varianza total), P4 (varianza de la suma), P5 ($E(XY)=EX\,EY$) y P9 (ley débil), con HIPÓTESIS / TESIS / DEMOSTRACIÓN / CONCLUSIÓN.
3. **Resolver un ítem tipo parcial** de 90 min: un cálculo (conjunta o condicional), una demostración y un TCL con corrección.

### 0.2 Protocolo de independencia (orden de búsqueda)

1. **Primero la cheatsheet.** Cada bloque dice qué sección mirar (`CS 261111 §2`, `CS 261118 §2`…). Si la definición está ahí, no preguntes.
2. **Segundo, este cuaderno.** Busca en el glosario del bloque, en el mapa o en el ejemplo guiado del mismo tipo. Si el paso ya se hizo una vez, rehazlo con tus números.
3. **Tercero, la IA.** Solo después de escribir: (a) el paso exacto, (b) lo que intentaste, (c) la definición que crees que falta. Pregunta de una línea, no «¿cómo se hace?».

### 0.3 Regla de la sesión

**Si un paso no está escrito, no existe.** Toda cuenta y toda justificación van en la hoja, no en la cabeza. No se llena ningún hueco: el ejercicio trae el enunciado y qué hay que probar; tú eliges el objeto y el método.

### 0.4 Cronograma global

| # | Fecha | Franja | Horas | Foco | Producto |
|---|---|---|---|---|---|
| 1 | lun 07/12 | 10:00–13:00 | 3,00 | Diagnóstico + conjunta/marginales + independencia | Hoja #1 + P1 |
| 2 | mar 08/12 | 11:00–13:00 y 15:00–17:00 | 4,00 | Condicional y esperanza condicional | Hoja #2 + P2/P3 |
| 3 | jue 10/12 | 15:00–19:00 | 4,00 | Covarianza, matriz, normal multivariada, sumas | Hoja #3 + P4/P5 |
| 4 | vie 11/12 | 13:00–18:00 | 5,00 | Media muestral + convergencias + TCL completo | «TCL en 5 pasos» + P9/P10 |
| 5 | sáb 12/12 | 09:00–13:00 | 4,00 | Simulacro 1 + corrección | Simulacro corregido |
| 6 | lun 14/12 | 10:00–12:00 y 14:00–15:15 | 3,25 | Cheatsheet + simulacro 2 | Cheatsheet 1 página |
> **Recuperación integrada (espejo):** 25 min en #2 (Bayes E1), 35 en #3 (independencia E2 + propiedades E3), 35 en #4 (conteo E4/E5), 2 ítems en #5 y repaso en #6. No hay día extra: va en la misma hoja del 14/12.

### 0.5 Materiales

Cheatsheets `261111`, `261118`, `261125`, `261130`, `261123`, `261019`, `261109`; hoja blanca; lápiz; borrador; calculadora; tabla $\Phi$; cronómetro.

### 0.6 Las 6 reglas (R1–R6) — se usan en todos los bloques

| Regla | Qué exige |
|---|---|
| **R1** | Dos columnas: afirmación / justificación. Si no puedes llenar la derecha, la línea no va. |
| **R2** | Desenvuelve la definición **antes** de usarla: qué significa, qué hay que probar, qué NO es. |
| **R3** | Distingue los tres objetos: conjunta, marginal, condicional. No se sustituye uno por otro. |
| **R4** | Protocolo de casos: escribe la disyunción, verifica que los casos cubren todo y cierra con «en ambos casos». |
| **R5** | «¿De dónde sale?» para todo objeto que aparece de la nada (una integral, una marginal, un testigo). |
| **R6** | Verifica al final: normalización, rango del soporte, simetría, orden de magnitud. |

**Regla de enseñanza (para mí):** ningún ejemplo condicional sin la conjunta; ninguna práctica sin un problema completo de 4 numerales; la recuperación se enseña desde cero, no se corrige.

### 0.7 ✅ TEMA DE LA CLASE 07/12 — RESUELTO: CONVERGENCIA Y TCL

**Cheatsheet:** `261207_CONVERGENCIA_TCL.md` (Markov, Chebyshev, 3 convergencias, leyes, TCL).

**Dónde entra:** sesión #4 (viernes 11/12), bloque de límites.

**Qué añade al plan:**
- Markov ($X\ge0$).
- Chebyshev (cota y despeje de $n$).
- Orden $c.s.\Rightarrow P\Rightarrow d$.
- Ley débil y fuerte.
- TCL + corrección por continuidad.

**Ejercicios:** diapositivas del profe + libro cap. 7 (1, 2, 10, 11, 12, 14, 16) + ítems 5 y 7 de `261207_ESTILO_APLICADO_TERCER_CORTE.md`.

**Espacio que se libera:** los 35–45 min reservados en #4 se usan para práctica de límites y para 6.19 (normal bivariada) si no se alcanzó en #3.

---

## 1. SESIÓN #1 — LUNES 07/12, 10:00–13:00 (3 h)

### 1.1 Objetivo verificable

Al terminar las 3 h, **sin apuntes**:

1. Escribir $f_X$, $f_{Y\mid X}$ y $F_{X,Y}$ desde una densidad conjunta dada.
2. Decidir independencia con la factorización y exhibir el fallo exacto si no lo son.
3. Escribir P1 completa con HIPÓTESIS / TESIS / DEMOSTRACIÓN / CONCLUSIÓN.

### 1.2 Cronograma

| Hora | Bloque | Qué haces | Min |
|---|---|---|---|
| 10:00–10:30 | 0 | Diagnóstico escrito, sin apuntes | 30 |
| 10:30–10:40 | 0 | Corrección: anotas el fallo, no la respuesta | 10 |
| 10:40–10:50 | 0 | Mapa del corte y las 6 reglas | 10 |
| 10:50–11:45 | 1 | Conjunta, marginales, FDA, $E[g]$ | 55 |
| 11:45–11:55 | — | Pausa | 10 |
| 11:55–12:40 | 2 | Independencia + P1 | 45 |
| 12:40–12:50 | — | Micro-simulacro | 10 |
| 12:50–13:00 | — | Cierre y registro de errores | 10 |

> Si llegas tarde: recorta el diagnóstico a 15 min y empieza el Bloque 1 a las 10:45. El diagnóstico no es nota.

### 1.3 Diagnóstico inicial (30 min, sin apuntes)

**Instrucciones.** Hoja en blanco. Responde en el orden. No corrijas mientras escribes. Las claves están al final; no las mires hasta terminar.

1. Tabla conjunta: $P(X{=}0,Y{=}0)=0{,}1$, $P(X{=}0,Y{=}1)=0{,}2$, $P(X{=}1,Y{=}0)=0{,}3$, $P(X{=}1,Y{=}1)=0{,}4$. Halla las marginales y decide si $X,Y$ son independientes.
2. $f(x,y)=c$ en $0<x<y<1$. Halla $c$, $f_X$, $f_{Y\mid X}$ y $E(Y\mid X=x)$.
3. $V(X)=4$, $V(Y)=9$, $Cov(X,Y)=2$. Calcula $V(2X-3Y)$.
4. $X_i$ iid exponenciales con media 5; $S=\sum_{i=1}^{100}X_i$. Aproxima $P(S>550)$.
5. Demuestra: si $X,Y$ son independientes, $E(XY)=E(X)E(Y)$.

**Para qué sirve.** No es nota: es el mapa de lo que ya tienes. Si una definición no sale, escribe «no sé» y sigue; se corrige en el bloque, no aquí.

**Puntuación:** 2 puntos por ítem (0 = no empieza; 1 = plantea y no termina; 2 = correcto). Total 10.

| Resultado | Qué haces |
|---|---|
| **0–3** | #1 y #2 con definición + 1 ejemplo mínimo; se elimina 3.5 (sigma-álgebra) y la FDA conjunta formal. |
| **4–6** | Plan normal. |
| **7–10** | Recortas 20 min de repaso de vectores en #1 y los pasas a condicional/TCL. |

### 1.4 Bloque 1 — Conjunta, marginales, FDA y $E[g]$ (55 min)

**Objetivo del bloque.** Dada una densidad conjunta, obtener la marginal y una probabilidad; y dada una tabla, obtener marginales. Todo desde la definición, sin fórmulas memorizadas.

#### El mapa antes de escribir (R1–R5)

| Paso | Qué consigues | Herramienta |
|---|---|---|
| R1 | Escribir la tesis: «hallar $f_X$» o «calcular $P(a<X<b)$» | definición de marginal |
| R2 | Desenvolver: $f_X(x)=\int f_{X,Y}(x,y)\,dy$ | densidad conjunta |
| R3 | Verificar que $f_{X,Y}$ es densidad: $\iint f=1$, $f\ge0$ | normalización |
| R4 | Elegir los límites: depende del soporte | dibujo del soporte |
| R5 | Cerrar: integrar y verificar que $f_X$ integra 1 | R6 |

#### Definiciones para desenvolver

| Término | Definición y qué hay que probar para usarlo | Fuente |
|---|---|---|
| Densidad conjunta | $f_{X,Y}\ge0$ y $\iint_{\mathbb R^2} f_{X,Y}=1$; $P((X,Y)\in A)=\iint_A f_{X,Y}$. Para usarla: verificar las dos condiciones. | `261111` §2 |
| Marginal continua | $f_X(x)=\int_{-\infty}^{\infty} f_{X,Y}(x,y)\,dy$. Para usarla: fijar $x$ e integrar en $y$ sobre el soporte. | `261111` §2 |
| Marginal discreta | $p_X(x)=\sum_y p_{X,Y}(x,y)$. Para usarla: sumar la fila o la columna, no la diagonal. | `261111` §2 |
| FDA conjunta | $F_{X,Y}(x,y)=P(X\le x,Y\le y)=\int_{-\infty}^{x}\int_{-\infty}^{y} f$. Para usarla: escribirla por trozos según el soporte. | `261111` §2 |
| Valor esperado de $g$ | $E[g(X,Y)]=\iint g(x,y)f_{X,Y}(x,y)\,dx\,dy$. Para usarlo: integrar $g$ contra la conjunta, no contra la marginal. | `261111` §2 |

#### Ejemplo guiado: de la conjunta a la marginal y a $E(XY)$

**Objetivo (R1).** Sea $f(x,y)=x+y$ en $[0,1]^2$. Halla $f_X$, $E(X)$ y $E(XY)$.

**Qué significa (R2–R3).** «$f$ es densidad» exige $\iint f=1$ y $f\ge0$. «$f_X$» es integrar la conjunta en $y$. «$E(XY)$» es integrar $xy$ contra la conjunta.

**Mapa (R4).**

| Bloque | De dónde sale |
|---|---|
| 1 | Verificar normalización | $\int_0^1\int_0^1 (x+y)=1$ |
| 2 | $f_X$ | definición de marginal: integrar en $y$ |
| 3 | $E(X)$ | definición de esperanza con $g(x)=x$ |
| 4 | $E(XY)$ | definición con $g(x,y)=xy$ |
| 5 | Verificar | $f_X\ge0$ e integra 1; $E(X)E(Y)\neq E(XY)$ |

**Paso 1 (normalización).** $\int_0^1\int_0^1 (x+y)\,dy\,dx=\int_0^1\big(x+\tfrac12\big)dx=\tfrac12+\tfrac12=1$. Luego $f$ es densidad.

**Paso 2 (marginal).** Para $0<x<1$:
$$
f_X(x)=\int_0^1 (x+y)\,dy=\Big[xy+\frac{y^2}{2}\Big]_{0}^{1}=x+\frac12.
$$
**Paso 3 (esperanza).**
$$
E(X)=\int_0^1 x\Big(x+\frac12\Big)dx=\frac13+\frac14=\frac{7}{12}.
$$
**Paso 4 (producto).**
$$
E(XY)=\int_0^1\int_0^1 xy(x+y)\,dy\,dx=\frac16+\frac16=\frac13.
$$
**Paso 5 (verificación).** $E(X)E(Y)=\frac{7}{12}\cdot\frac{7}{12}=\frac{49}{144}\neq\frac13$. Luego $X,Y$ **no** son independientes.

**¿De dónde sale?** Cada paso es una definición: marginal = integrar la otra variable; esperanza = integrar $g$ contra la densidad; el orden de integración es Fubini. No hay fórmula nueva.

**Trampa.** Los límites de $f_X$ son los del soporte de $x$, no los de $y$. Si el soporte es un triángulo, los límites de la integral cambian con $x$.

#### Ejercicio 1 (15 min)

**Enunciado.** La tabla del diagnóstico D1. Halla $p_X$, $p_Y$ y decide independencia.

**Qué debes probar.** Que $p_X(x)=\sum_y p(x,y)$ y que $p_{X,Y}(x,y)=p_X(x)p_Y(y)$ para **todos** los pares.

**Regla.** Dos columnas. No mires la clave.

#### Ejercicio 2 (15 min)

**Enunciado.** $f(x,y)=2$ en $0<x<y<1$. Halla $f_X$ y $P(X<1/2)$.

**Qué debes probar.** Dibuja el triángulo; para $P(X<1/2)$ integra sobre la región correcta.

**Definiciones permitidas.** densidad conjunta, marginal (`CS 261111 §2`).

**Si te trabas.** Pregunta: «¿para un $x$ fijo, entre qué valores vive $y$?». La respuesta está en $0<x<y<1$.

#### Cierre del bloque (5 min)

Escribe de memoria, sin mirar:

1. La definición de $f_X$ en los dos casos (discreta y continua).
2. Los límites de $f_X$ cuando el soporte es $0<x<y<1$.
3. Por qué $E[g(X,Y)]$ se integra contra la conjunta y no contra la marginal.

### 1.5 Bloque 2 — Independencia y P1 (45 min)

**Objetivo del bloque.** Decidir independencia con la factorización, refutarla exhibiendo el punto o el soporte, y escribir P1 con la estructura de parcial.

#### Definiciones para desenvolver

| Término | Definición y qué hay que probar para usarlo | Fuente |
|---|---|---|
| Independencia | $P(X\in A,Y\in B)=P(X\in A)P(Y\in B)$ para todos $A,B$. Para usarla: probar la igualdad para **todo** rectángulo, no para un par. | `261118` §2 |
| Factorización | $f_{X,Y}(x,y)=f_X(x)f_Y(y)$ para todo $(x,y)$. Para usarla: verificar en todo el soporte. | `261118` §2 |
| Soporte | Conjunto donde $f>0$. Si no es producto de intervalos, la factorización falla. | `261118` §2 |

#### Ejemplo guiado: P1 (independencia ⇔ factorización)

**HIPÓTESIS.** $X,Y$ tienen densidad conjunta $f_{X,Y}$ y marginales $f_X,f_Y$.

**TESIS.** $X,Y$ independientes $\iff f_{X,Y}(x,y)=f_X(x)f_Y(y)$ para todo $(x,y)$.

**Mapa.**

| Bloque | De dónde sale |
|---|---|
| 1 | (⇒) usar la definición con $A=(-\infty,x]$, $B=(-\infty,y]$ | independencia |
| 2 | (⇒) derivar $F_{X,Y}=F_XF_Y$ | Teorema fundamental del cálculo |
| 3 | (⇐) integrar $f_Xf_Y$ sobre $A\times B$ | Fubini |
| 4 | (⇐) identificar las integrales con probabilidades | definición de densidad |

**Demostración.**

(⇒) Supón que $X,Y$ son independientes. Para todo $(x,y)$:
$$
F_{X,Y}(x,y)=P(X\le x,Y\le y)=P(X\le x)P(Y\le y)=F_X(x)F_Y(y).
$$
Derivando respecto de $x$ y de $y$:
$$
f_{X,Y}(x,y)=\frac{\partial^2}{\partial x\,\partial y}F_{X,Y}(x,y)=f_X(x)f_Y(y).
$$

(⇐) Supón $f_{X,Y}=f_Xf_Y$. Para $A,B$:
$$
P(X\in A,Y\in B)=\iint_{A\times B}f_X(x)f_Y(y)\,dx\,dy=\int_A f_X(x)\,dx\int_B f_Y(y)\,dy=P(X\in A)P(Y\in B).
$$
Por tanto, $X,Y$ son independientes.

**Conclusión.** Las dos implicaciones prueban la equivalencia.

**¿De dónde sale?** El paso (⇒) es la definición de independencia aplicada a los eventos $\{X\le x\}$ y $\{Y\le y\}$. El paso (⇐) es Fubini: una integral doble de un producto de funciones separadas se factoriza.

**Trampa.** La factorización debe valer en **todo** el soporte. Si el soporte es $0<x<y<1$, no puedes escribir $f=f_Xf_Y$: la región no es un producto de intervalos. Un solo punto donde falle basta para refutar.

#### Ejercicio 3 (15 min)

**Enunciado.** $f(x,y)=2$ en $0<x<y<1$. ¿Son $X,Y$ independientes? Justifica con el soporte.

**Qué debes probar.** Que existe un punto del soporte donde $f\neq f_Xf_Y$, o que el soporte no es un producto.

**Regla.** No basta decir «no». Exhibe el punto o la región.

#### Ejercicio 4 (10 min)

**Enunciado.** $f(x,y)=x+y$ en $[0,1]^2$. ¿Son independientes? Usa el resultado del ejemplo guiado.

**Qué debes probar.** $f_Xf_Y$ y comparar con $f$.

**Si te trabas.** $f_Y(y)=y+\tfrac12$ por simetría. Multiplica y compara.

#### Cierre del bloque

Escribe de memoria:

1. La definición de independencia con eventos.
2. La tesis de P1 en una línea.
3. El contraejemplo del soporte triangular, en una línea.

### 1.6 Micro-simulacro (10 min, sin apuntes)

**Enunciado.** $f(x,y)=c\,xy$ en $0<x<1$, $0<y<2$. Halla $c$, $f_X$ y decide independencia.

**Condiciones.** 10 min, sin apuntes, cronómetro. Escribe HIPÓTESIS/TESIS si pides una demostración; aquí solo cálculo y decisión.

### 1.7 Cierre de la sesión y registro (10 min)

**Escribe de memoria, sin mirar nada:**

1. La definición de $f_X$ (discreta y continua).
2. La tesis de P1 y el primer renglón de cada implicación.
3. El criterio para refutar independencia con el soporte.

**Registro de errores de la sesión** (marca lo que te pasó y escribe la corrección concreta):

| Cód. | Error | Corrección concreta | ¿Pasó? |
|---|---|---|---|
| F1 | Escribí prosa en vez de una cadena | Cada línea: relación o afirmación + justificación. | |
| F2 | Usé una fórmula sin desenvolver la definición | Escribir la definición antes de la fórmula. | |
| F3 | Confundí conjunta, marginal y condicional | Decir en voz alta cuál de las tres estoy calculando. | |
| F4 | Usé la tesis o un resultado no demostrado | Si la línea usa lo que quiero probar, se prohíbe. | |
| F5 | Dejé un ítem en blanco | Nunca en blanco: hipótesis + método vale puntos. | |
| F6 | No verifiqué | Normalización, soporte, suma 1, orden de magnitud. | |

**Métricas de la sesión:**

| Métrica | Hoy | Objetivo |
|---|---|---|
| Definiciones de memoria | | 3/3 |
| Ejercicios escritos completos | | 4/4 |
| Errores F1–F6 detectados | | ≤ 2 |
| Tiempo del micro-simulacro | | ≤ 10 min |

---

## 2. SESIÓN #2 — MARTES 08/12 (4 h): CONDICIONAL

**Objetivo verificable.** Al terminar, sin apuntes: calcular $f_{Y\mid X}$, $F_{Y\mid X}$, $E(Y\mid X=x)$ y $V(Y)$ por la ley de varianza total.

**Cronograma.** 11:00–11:10 reparación de límites (intento 1) · 11:10–11:20 mini-lección · 11:20–12:10 densidad y FDA condicional · 12:10–13:00 soporte no rectangular + 2 situacionales · 15:00–15:25 **Puente C1 (Bayes: antiaircraft) → condicional** · 15:25–15:35 recall · 15:35–16:20 esperanza condicional + P2 · 16:20–16:50 varianza total + P3 · 16:50–17:00 cierre.

**Reparación (15 min, antes de condicional).** 4 drills del análisis §8: $f_Y$ en $y<1-x$; $P(X<1/2)$ sin cambiar límites; detectar que $f_Y=3$ no es densidad; refutar independencia con un punto válido. Se corrige con el semáforo, no con teoría.

**Qué se demuestra y a qué se reduce.**

| # | Tesis | Se reduce a | Dónde se rompe |
|---|---|---|---|
| P2 | $E[E(Y\mid X)]=E(Y)$ | definición de $E(Y\mid X=x)$ + $\int f_{X,Y}dy=f_X$ | si se usa $f_X$ en vez de $f_{Y\mid X}$ |
| P3 | $V(Y)=E[V(Y\mid X)]+V(E[Y\mid X])$ | P2 + $V(Z)=E(Z^2)-(EZ)^2$ | si se olvida el segundo término |

**Definiciones para desenvolver.**

| Término | Definición y qué hay que probar para usarlo | Fuente |
|---|---|---|
| Densidad condicional | $f_{Y\mid X}(y\mid x)=\frac{f_{X,Y}(x,y)}{f_X(x)}$, si $f_X(x)>0$. Para usarla: verificar que integra 1 en $y$. | Blanco cap. 6 |
| FDA condicional | $F_{Y\mid X}(y\mid x)=\int_{-\infty}^{y}f_{Y\mid X}(t\mid x)\,dt$. | Blanco cap. 6 |
| Esperanza condicional | $E(Y\mid X=x)=\int y\,f_{Y\mid X}(y\mid x)\,dy$. | Blanco cap. 6 |
| Torre | $E[E(Y\mid X)]=E(Y)$. | Blanco cap. 6 |
| Varianza total | $V(Y)=E[V(Y\mid X)]+V(E[Y\mid X])$. | Blanco cap. 6 |

**Ejemplo guiado (se escribe en la sesión).** 6.8: $f=x+y$ en $[0,1]^2$; marginales, independencia y $f_{Y\mid X}(y\mid0{,}2)$. Mapa: marginal → cociente → función de $y$.

**Ejercicios.** Profe: 6.8c, 6.10, 6.19c–d, 6.20a–c, 11.7b, 11.9b; ítems 1 y 3 de `261207_ESTILO_APLICADO_TERCER_CORTE.md`; 2 situacionales.

**Micro-simulacro.** $f(x,y)=6x$ en $0<x<1$, $0<y<1-x$: hallar $f_{Y\mid X}$ y $E(Y\mid X=x)$.

---

## 3. SESIÓN #3 — JUEVES 10/12 (4 h): COVARIANZA + SUMAS

**Objetivo verificable.** Calcular $Cov$, $\rho$, $V(aX+bY)$, $\Sigma$ y la distribución de una suma (Poisson, exponencial, normal).

**Cronograma.** 15:00–15:35 **C1 (repaso 10 min) + C2/C3 (25 min): independencia y propiedades → variables** · 15:35–15:45 recall #2 · 15:45–15:55 mini-lección · 15:55–16:40 covarianza/correlación/varianza de la suma (P4, P5) · 16:40–17:25 vector de medias, $\Sigma$, normal multivariada · 17:25–17:35 pausa · 17:35–18:20 convolución y sumas (P6, P7) · 18:20–18:50 drill 6 · 18:50–19:00 cierre.

**Qué se demuestra y a qué se reduce.**

| # | Tesis | Se reduce a | Dónde se rompe |
|---|---|---|---|
| P4 | $V(X+Y)=VX+VY+2Cov$ | $V(Z)=E(Z^2)-(EZ)^2$ + álgebra | si se olvida el término $2Cov$ |
| P5 | $E(XY)=EX\,EY$ bajo independencia | P1 + Fubini | si se usa sin independencia |
| P6 | Poisson + Poisson = Poisson | FGM + unicidad | si se suman las $\lambda$ sin justificar |
| P7 | exponenciales iid → Gamma | FGM o convolución | si se confunde tasa con escala |

**Definiciones para desenvolver.**

| Término | Definición y qué hay que probar para usarlo | Fuente |
|---|---|---|
| Covarianza | $Cov(X,Y)=E[(X-EX)(Y-EY)]=E(XY)-EX\,EY$. | `261125` §2 |
| Correlación | $\rho=\frac{Cov}{\sigma_X\sigma_Y}\in[-1,1]$. | `261125` §2 |
| Matriz de covarianzas | $\Sigma_{ij}=Cov(X_i,X_j)$; simétrica y semidefinida positiva. | `261130` §2 |
| Normal multivariada | densidad con $\mu$ y $\Sigma$; marginales normales; independencia $\iff\Sigma$ diagonal. | `261130` §2 |
| Convolución | $f_S(s)=\int f_X(x)f_Y(s-x)\,dx$ (continua); $\sum_x p_X(x)p_Y(s-x)$ (discreta). | `261123` §2 |

**Ejemplo guiado (se escribe en la sesión).** $V(2X-3Y)$ con $VX=4$, $VY=9$, $Cov=2$: desenvolver la definición, sustituir, verificar el signo del término cruzado.

**Ejercicios.** Profe: 6.5c, 6.6, 11.7c, 11.9c, **6.19 completa (a–d)** y 6.20; ítems 2 y 4 de `261207_ESTILO_APLICADO_TERCER_CORTE.md`.

**Problema completo (20 min).** 6.19 (a–d): $\rho$, $Cov$, condicional y probabilidad condicional. Es el formato del presencial.

**Micro-simulacro.** $X\sim\mathrm{Poisson}(3)$, $Y\sim\mathrm{Poisson}(4)$ independientes: distribución de $X+Y$ y $V(X+Y)$.

---

## 4. SESIÓN #4 — VIERNES 11/12 (5 h): MEDIA MUESTRAL + LÍMITES

**Objetivo verificable.** Estandarizar y aproximar con TCL + corrección, y enunciar los 3 tipos de convergencia.

**Cronograma.** 13:00–13:35 **Espejo C4/C5 (conteo) → normalización** · 13:35–13:45 recall #3 · 13:45–13:55 mini-lección · 13:55–14:35 FGM de la suma, combinaciones normales, media muestral (P8) · 14:35–15:15 Markov + Chebyshev + ley débil (P9) · 15:15–15:25 pausa · 15:25–16:20 TCL + corrección (P10) · 16:20–16:55 drill 10 · 16:55–17:05 pausa · 17:05–17:45 3 situacionales del profe (límites) · 17:45–18:00 cierre.

**Qué se demuestra y a qué se reduce.**

| # | Tesis | Se reduce a | Dónde se rompe |
|---|---|---|---|
| P8 | combinación lineal de normales independientes es normal | FGM normal + unicidad | si no son independientes |
| P9 | ley débil | Chebyshev + $V\bar X=\sigma^2/n$ | si se usa la normal (no hace falta) |
| P10 | $Z_n$ tiene media 0 y varianza 1 | linealidad de $E$ y $V$ | si se divide mal por $\sigma\sqrt n$ |

**Definiciones para desenvolver.**

| Término | Definición y qué hay que probar para usarlo | Fuente |
|---|---|---|
| Markov | $P(X\ge a)\le E(X)/a$ si $X\ge0$. | `261207_CONVERGENCIA_TCL` §2.A |
| Chebyshev | $P(\lvert Z-\mu\rvert\ge\varepsilon)\le\sigma^2/\varepsilon^2$. | `261207_CONVERGENCIA_TCL` §2.B |
| Convergencia en probabilidad | $P(\lvert X_n-X\rvert>\varepsilon)\to0$ para todo $\varepsilon>0$. | Blanco cap. 7 |
| Convergencia en distribución | $F_n(x)\to F(x)$ en los puntos de continuidad de $F$. | Blanco cap. 7 |
| Convergencia casi segura | $P(\lim X_n=X)=1$. | Blanco cap. 7 |
| Ley fuerte | $\bar X_n\xrightarrow{c.s.}\mu$ si $E\lvert X_1\rvert<\infty$. | `261207_CONVERGENCIA_TCL` §2.F |
| TCL | $\frac{S_n-n\mu}{\sigma\sqrt n}\to N(0,1)$ en distribución. | Blanco cap. 7 |

**Ejemplo guiado (se escribe en la sesión).** 100 exponenciales de media 5: $P(S>550)$ con TCL. Mapa: $\mu_S=500$ → $\sigma_S=50$ → $z=1$ → $1-\Phi(1)$ → verificar orden de magnitud.

**Material:** `261207_CONVERGENCIA_TCL`; diapositivas «Teoremas límites» del profe; libro cap. 7.

**Ejercicios.** Diapositivas de Teoremas límites + libro cap. 7, ej. 1, 2, 10, 11, 12, 14 y 16; ítems 5 y 7 de `261207_ESTILO_APLICADO_TERCER_CORTE.md`; 3 situacionales.

**Micro-simulacro.** $S\sim\mathrm{Bin}(100,\tfrac12)$: aproxima $P(S\le50)$ con corrección por continuidad.

---

## 5. SESIÓN #5 — SÁBADO 12/12 (4 h): SIMULACRO 1

**Objetivo verificable.** Resolver 6 ítems en 2 h con ≥ 60 %.

**Cronograma.** 09:00–09:20 recall global · 09:20–11:20 simulacro 1 · 11:20–11:30 pausa · 11:30–12:15 corrección · 12:15–12:50 refuerzo (3 ejercicios de los errores) · 12:50–13:00 cierre.

**Composición del simulacro 1.**

| Ítem | Tipo | Tema |
|---|---|---|
| 1 | Demostración | P1 o P2 o P3 o P4 o P5 o P9 |
| 2 | Cálculo | conjunta/marginales/condicional |
| 3 | Cálculo | covarianza/varianza de suma/sumas |
| 4 | Situacional | TCL con corrección |
| 5 | Situacional | vector de medias/normal multivariada |
| 6 | **Recuperación** | C1 (Bayes/antiaircraft) o C2 (independencia/monedas) |

**Condiciones.** Sin apuntes, cronometrado, calculadora y tabla $\Phi$. Corrección con la taxonomía E1–E5 (identificación, parámetro/unidad, definición, cuenta, justificación).

---

## 6. SESIÓN #6 — LUNES 14/12 (3,25 h): CHEATSHEET + SIMULACRO 2

**Cronograma.** 10:00–10:40 cheatsheet a mano · 10:40–11:55 simulacro 2 (5 ítems: 1 de recuperación + 4 del corte) · 11:55–12:00 registro rápido · 12:00–14:00 pausa · 14:00–14:35 corrección · 14:35–14:50 repaso de recuperación · 14:50–15:00 repaso del corte + logística · 15:00–15:15 salida.

**Cheatsheet (1 página, 4 bloques).**

| Bloque | Contenido |
|---|---|
| A. Vectores | $f_{X,Y}$, $f_X$, independencia, $E[g]$, $Cov$, $\rho$, $\Sigma$, normal multivariada |
| B. Condicional | $f_{Y\mid X}$, $F_{Y\mid X}$, $E(Y\mid X=x)$, torre, varianza total |
| C. Sumas | convolución, Poisson, exponencial→Gamma, FGM, combinación normal, $\bar X$ |
| D. Límites | 3 convergencias, Chebyshev, ley débil, TCL, corrección $\pm0{,}5$, tabla $\Phi$ |

**Simulacro 2.** 5 ítems: 1 de recuperación (C1 o C2), 1 demostración, 1 condicional, 1 covarianza/sumas y 1 TCL. ≥ 70 %.

---

## 7. ANEXOS

### A. Mapa de demostraciones

| # | Tesis | Sesión | Nivel |
|---|---|---|---|
| P1 | independencia ⇔ factorización | #1 | completa |
| P2 | torre | #2 | completa |
| P3 | varianza total | #2 | completa |
| P4 | varianza de la suma | #3 | completa |
| P5 | $E(XY)=EX\,EY$ | #3 | completa |
| P6 | Poisson + Poisson | #3 | reconocimiento |
| P7 | exponenciales → Gamma | #3 | reconocimiento |
| P8 | combinación normal | #4 | reconocimiento |
| P9 | ley débil | #4 | completa |
| P10 | estandarización del TCL | #4 | reconocimiento |

### B. Radar del corte 3

| Si el enunciado dice… | Es | Fórmula base | Sesión |
|---|---|---|---|
| «conjunta», «marginal», «¿independientes?» | cap. 5 | $f_X=\int f_{X,Y}dy$ | #1 |
| «dado que $X=x$» | condicional | $f_{Y\mid X}=f_{X,Y}/f_X$ | #2 |
| «calcule $E(Y\mid X=x)$» | esperanza condicional | $\int y f_{Y\mid X}dy$ | #2 |
| «varianza de una suma» | cap. 5 | $VX+VY+2Cov$ | #3 |
| «suma de Poisson/exponenciales/normales» | cap. 5 | FGM o convolución | #3, #4 |
| «media muestral» | cap. 5 | $\bar X\sim N(\mu,\sigma^2/n)$ | #4 |
| «aproxime $P(S\le k)$» | TCL | $z=\frac{k-n\mu}{\sigma\sqrt n}$ (+$\pm0{,}5$) | #4 |
| «convergencia», «ley» | cap. 7 | Chebyshev / definiciones | #4 |

### C. Plan B

| Escenario | Qué se recorta | Qué NO se toca |
|---|---|---|
| Se cae #1 | diagnóstico a #2; vectores a #2 y #3; se elimina 3.5 | condicional, TCL, covarianza, simulacro 1 |
| Se cae #2 o #3 | el contenido se reubica; se recorta práctica | los 4 bloques críticos |
| Un tema se atasca (> 30 min) | regla de los 3 renglones: definición, ejemplo mínimo, seguir | no se aborta la sesión |
| Diagnóstico ≤ 3/10 | #1 y #2 con definición + 1 ejemplo; se elimina 3.5 y la prueba de la ley fuerte | condicional, TCL, covarianza |
| El final es acumulativo | 45 min de #4 a «rescate caps. 2–4» | TCL, condicional, simulacro 1 |
| Falta ≤ 2 días | solo #4, #5, #6 | TCL, condicional, covarianza |

### D. Checklist

- [ ] #1 (07/12): diagnóstico + conjunta/marginales + independencia + P1
- [ ] #2 (08/12): condicional + P2/P3
- [ ] #3 (10/12): covarianza + matriz + normal multivariada + sumas + P4/P5
- [ ] #4 (11/12): media muestral + convergencias + TCL + P9/P10
- [ ] #5 (12/12): simulacro 1 ≥ 60 %
- [ ] #6 (14/12): cheatsheet + simulacro 2 ≥ 70 %
- [ ] C1 (Bayes) y C2 (independencia) resueltos
- [ ] C3 (propiedades) y C4/C5 (conteo) resueltos
- [ ] 2 ítems de recuperación en simulacro 1 y 1 en simulacro 2
- [ ] P1, P2, P3, P4, P5, P9 de memoria
- [ ] Convergencia/TCL integrado (`261207_CONVERGENCIA_TCL`)

### E. Claves

> **No leas esto antes de escribir.** La clave sirve para comparar tu intento, no para copiarlo.

**Diagnóstico.**

| # | Respuesta |
|---|---|
| D1 | $P(X{=}0)=0{,}3$, $P(X{=}1)=0{,}7$; $P(Y{=}0)=0{,}4$, $P(Y{=}1)=0{,}6$; $0{,}3\cdot0{,}4=0{,}12\neq0{,}1$ → **no** independientes. |
| D2 | $c=2$; $f_X(x)=2(1-x)$; $f_{Y\mid X}(y\mid x)=\frac{1}{1-x}$; $E(Y\mid X=x)=\frac{1+x}{2}$. |
| D3 | $V(2X-3Y)=4(4)+9(9)+2(2)(-3)(2)=16+81-24=73$. |
| D4 | $\mu_S=500$, $\sigma_S=50$, $z=1$; $P\approx1-\Phi(1)=0{,}1587$. |
| D5 | $E(XY)=\iint xy\,f_Xf_Y=\int xf_X\int yf_Y=E(X)E(Y)$. |

**Micro-simulacro.**

$c=1$; $f_X(x)=2x$ en $(0,1)$; $f_Y(y)=y/2$ en $(0,2)$; $f_Xf_Y=xy=f$ → **independientes**.

**Ejercicio 2.** $f_X(x)=\int_x^1 2\,dy=2(1-x)$; $P(X<1/2)=\int_0^{1/2}2(1-x)dx=\frac34$.

**Ejercicio 4.** $f_X(x)=x+\frac12$, $f_Y(y)=y+\frac12$; $f_Xf_Y\neq x+y$ → **no** independientes.

**P1.** Ver §1.5.

---

## 8. DECISIONES QUE DEBES VALIDAR

1. **Recuperación:** ¿va en la misma hoja del 14/12? — ya está integrada en #2–#6; si cambia la fecha, se reajustan los bloques.
2. **Alcance:** ¿el final es solo corte 3 o acumulativo? — cambia 45 min de #4.
3. **Demostraciones:** ¿el profe pide demostraciones formales o solo cálculo? — si solo cálculo, recorto P1–P3 y gano 60 min de práctica.
4. **Sesión #2:** ¿usas las dos franjas (11:00–13:00 y 15:00–17:00)? — si llegas tarde, se recorta el recall, no el bloque de condicional.


---

