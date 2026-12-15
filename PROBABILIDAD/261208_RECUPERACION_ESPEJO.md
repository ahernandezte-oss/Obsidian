# 🪞 RECUPERACIÓN EN ESPEJO — PRIMER CORTE

> **Material del profe:** `Espacios de probabilidad` (43 diapositivas), `Ejercicios en clase` (2 páginas), `Ejercicios propuestos` (8 páginas), `Soluciones de los ejercicios en clase` (4 páginas).
> **Las preguntas del primer parcial se usan solo como diagnóstico** (ver `261208_RECUPERACION_PRIMER_PARCIAL.md`). La práctica nueva son los ejercicios C1–C6 y los del profe.
> **Dónde va:** plan nuevo en [261214_PLAN_RECUPERACION_PRIMER_CORTE.pdf](<261214_PLAN_RECUPERACION_PRIMER_CORTE.pdf>): martes 15/12 14:00–21:30 y miércoles 16/12 10:00–15:30.

---

## 1. LA IDEA: UN CONCEPTO, DOS OBJETOS

Cada tema del primer corte es el **prerrequisito** del tercero. No se estudia aparte: se enseña 15–35 min antes del tema del tercer corte que lo usa, con la misma estructura.

| Primer corte (recuperación) | Tercer corte (parcial) | Mismo esquema |
|---|---|---|
| $P(A\mid B)=\dfrac{P(A\cap B)}{P(B)}$ | $f_{Y\mid X}=\dfrac{f_{X,Y}}{f_X}$ | **cociente** |
| $P(A\cap B)=P(A)P(B)$ | $f_{X,Y}=f_Xf_Y$ | **factorización** |
| $\sum_i p_i=1$ | $\iint f_{X,Y}=1$ | **normalización** |
| Bayes / probabilidad total | condicional / mezclas | **árbol** |
| Combinatoria | multinomial / hipergeométrica | **conteo** |

**Ventaja:** el primer corte deja de competir con el tercero; se convierte en su cimiento. Un solo bloque cubre los dos.

---

## 2. EJERCICIOS DEL PROFE (nuevos, no el parcial)

### C1. Dos piezas antiaéreas (Bayes) — va en #2
Dos piezas disparan independientemente. $P(\text{impacto pieza 1})=0{,}2$, $P(\text{impacto pieza 2})=0{,}1$. Si el avión fue derribado por **un solo** disparo, ¿cuál pieza impactó más probablemente?

**Solución.** $H_2=A_1\cap A_2^c$: $0{,}2\cdot0{,}9=0{,}18$; $H_3=A_1^c\cap A_2$: $0{,}8\cdot0{,}1=0{,}08$. $P(C)=0{,}26$. Bayes: $P(H_2\mid C)=9/13\approx0{,}692$; $P(H_3\mid C)=4/13\approx0{,}308$. **La pieza 1.**

### C2. Tres monedas (independencia) — va en #3
Se lanza una moneda tres veces. $A$: primero y segundo distintos; $B$: segundo y tercero distintos; $C$: primero y tercero distintos.
(a) ¿independientes por pares? (b) ¿completamente independientes?

**Solución.** $P(A)=P(B)=P(C)=1/2$. $P(A\cap B)=P(\{HTH,THT\})=1/4=P(A)P(B)$; igual para las otras parejas. $P(A\cap B\cap C)=0\neq1/8$. **Sí por pares; no completamente.**

### C3. Propiedades de $P$ (axiomas) — va en #3
V/F:
(a) $P(A)=0\Rightarrow A=\varnothing$.
(b) $P(A)=P(B)=0\Rightarrow P(A\cup B)=0$.
(c) $P(A)=\frac12$, $P(B)=\frac13\Rightarrow \frac12\le P(A\cup B)\le\frac56$.
(d) $P(A)=\frac12$, $P(B^c)=\frac14\Rightarrow A$ y $B$ pueden ser mutuamente excluyentes.

**Solución.** (a) **F** (evento nulo no es necesariamente vacío). (b) **V** (subaditividad). (c) **V** ($\max\le P(A\cup B)\le P(A)+P(B)$). (d) **F**: $P(B)=3/4$ y $P(A\cup B)=5/4>1$.

### C4. Ordenar 5 mujeres y 4 hombres — va en #4
Todas las ordenaciones igualmente probables. (a) mujeres con las calificaciones más altas; (b) la posición más alta de una mujer es la cuarta.

**Solución.** Total $9!=362\,880$. (a) $5!4!/9!=1/126$. (b) $4\cdot3\cdot2\cdot5\cdot5!/9!=5/126$.

### C5. Números de tres dígitos — va en #4
¿Cuántos números de tres dígitos distintos, menores que 500, con dígitos 1–7?

**Solución.** Centenas: 1–4 (4 opciones); decenas: 6; unidades: 5. $4\cdot6\cdot5=120$.

### C6. Tres personas y el teléfono (total/Bayes) — opcional #5
De cada 5 llamadas: 2 para A, 2 para B, 1 para C. A está fuera 50%; B y C, 25%.
(a) nadie contesta; (b) está la persona llamada; (c) tres llamadas seguidas para la misma persona; (d) tres seguidas para tres personas distintas.

**Solución.** (a) $\frac12\cdot\frac14\cdot\frac14=\frac1{32}$. (b) $\frac25\cdot\frac12+\frac25\cdot\frac34+\frac15\cdot\frac34=\frac{13}{20}$. (c) $(\frac25)^3+(\frac25)^3+(\frac15)^3=\frac{17}{125}$. (d) $3!\cdot\frac25\cdot\frac25\cdot\frac15=\frac{24}{125}$.

---

## 3. PLAN INTEGRADO (mismos minutos, otro contenido)

| Sesión | Bloque espejo | Min | Ejercicio | Qué cubre |
|---|---|---|---|---|
| **#2** (hoy 15:00) | Bayes → condicional | 25 | C1 | $P(A\mid B)$ y $f_{Y\mid X}$ |
| **#3** (jueves) | independencia → variables | 35 | C2 + C3 | $P(A\cap B)=P(A)P(B)$ y $f=f_Xf_Y$ |
| **#4** (viernes) | conteo → normalización | 35 | C4 + C5 | combinatoria y $\iint f=1$ |
| **#5** (sábado) | 2 ítems | 20 | C1 + C2 | simulacro |
| **#6** (lunes) | repaso | 10 | errores | cierre |

**No se agregan horas:** se usan los bloques que ya estaban en #2–#4. Lo que se recorta es práctica del tercer corte, no teoría.

---

## 4. ERRORES ESPEJO (se corrigen en pareja)

| Error en el primer corte | Error equivalente en el tercero |
|---|---|
| Usar $P(A)$ en vez de $P(A\mid B)$ | Usar $f_X$ en vez de $f_{Y\mid X}$ |
| Confundir disjuntos con independientes | Confundir $Cov=0$ con independencia |
| No verificar $\sum p_i=1$ | No verificar $\iint f=1$ |
| Contar con orden cuando no lo hay | Multinomial vs hipergeométrica |

---

## 5. PROBLEMA PARAGUAS (idea para #5)
Un solo enunciado aplicado que pida: (a) una probabilidad de eventos, (b) una densidad condicional, (c) independencia. Así se practican los dos frentes en un solo problema, sin duplicar tiempo. Se construye en #5 con el estilo del profe.

---

## 6. QUÉ SE RECORTA
- #2: 10 min de práctica de densidad.
- #3: 15 min de drill de covarianza.
- #4: 15 min de drill de TCL.

Si el tiempo aprieta: se recorta C3 (T/F) y C5 (conteo), **no** C1 (Bayes) ni C2 (independencia).
