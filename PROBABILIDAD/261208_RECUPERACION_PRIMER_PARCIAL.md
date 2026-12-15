# 🩹 PRIMER PARCIAL — DIAGNÓSTICO (NO ES LA PRÁCTICA)

> **Aviso:** este archivo conserva el análisis y las soluciones del primer parcial. **No se usa como práctica:** los ejercicios nuevos del profe están en `261208_RECUPERACION_ESPEJO.md` (C1–C6).

> **🧾 FICHA**
> - **Examen:** primer parcial presencial (foto enviada el 08/12). 4 problemas, todos del capítulo 1.
> - **Recuperación:** miércoles **16/12/2026, 16:00–18:00**; sobre **3.0**; sin calculadora, sin cuartillas y sin libros; reemplaza la nota del primer parcial. Confirmado.
> - **Prioridad:** alta. El tercer parcial ya pasó; la recuperación es el 16/12.
> - **Dónde está el plan:** [261214_PLAN_RECUPERACION_PRIMER_CORTE.pdf](<261214_PLAN_RECUPERACION_PRIMER_CORTE.pdf>); martes 15/12 de 14:00 a 21:30 y miércoles 16/12 de 10:00 a 15:30.

---

## 1. QUÉ EVALÚA EL PRIMER PARCIAL (estilo presencial)

| Problema | Tema | Qué pide | Habilidad |
|---|---|---|---|
| 1 | Dado cargado | Probabilidades de eventos y condicional | Medida de probabilidad, propiedades, $P(A\mid B)$. |
| 2 | Póker | Dos pares y full house | Combinatoria. |
| 3 | Dos urnas | $P(\text{blanca})$ y Bayes inverso | Probabilidad total y Bayes. |
| 4 | Dado una vez | Independencia dos a dos y en conjunto | Independencia de eventos. |

**Forma del presencial:** 4 problemas encadenados (a, b, c, d), escritos, sin opciones. Cada numeral usa lo anterior. No hay demostraciones largas; hay que **escribir el razonamiento**.

---

## 2. SOLUCIONES

### Problema 1 — Dado cargado
Sea $p$ la probabilidad de cada impar y $3p$ la de cada par. Como hay 3 impares y 3 pares:
$$
3p+3(3p)=12p=1\Rightarrow p=\frac{1}{12},\qquad P(\text{par})=\frac14.
$$
- **(a) impar y ≤4:** $\{1,3\}$ → $2p=\frac16$.
- **(b) impar o >4:** $A\cup B=\{1,3,5,6\}$ → $\frac{3}{12}+\frac{3}{12}=\frac12$.
- **(c) (impar y >4) o (no impar y no >4):** $\{5\}\cup\{2,4\}$ → $\frac{1}{12}+\frac14+\frac14=\frac{7}{12}$.
- **(d) impar dado $\{5,6\}$:**
$$
P(A\mid\{5,6\})=\frac{P(\{5\})}{P(\{5,6\})}=\frac{1/12}{1/12+1/4}=\frac14.
$$

> **Corrección 14/12/2026:** el inciso (b) dice «impares **o** mayores que cuatro», no «impares **y** mayores que cuatro». La respuesta es $1/2$, no $1/12$. El archivo anterior había leído mal la foto.

### Problema 2 — Póker
Total de manos: $\binom{52}{5}=2\,598\,960$.
- **(a) Dos pares (sin full):** elegir 2 rangos $\binom{13}{2}=78$; 2 palos por par $\binom{4}{2}^2=36$; quinta carta de otro rango $11\cdot4=44$:
$$
\frac{78\cdot36\cdot44}{2\,598\,960}=\frac{123\,552}{2\,598\,960}=\frac{198}{4165}\approx0{,}04754.
$$
- **(b) Full house:** rango del trío $13$; palos $\binom{4}{3}=4$; rango del par $12$; palos $\binom{4}{2}=6$:
$$
\frac{13\cdot4\cdot12\cdot6}{2\,598\,960}=\frac{3\,744}{2\,598\,960}=\frac{6}{4165}\approx0{,}001441.
$$

> **Nota (14/12/2026):** el enunciado de la foto dice «dos pares (pero no un póquer)»; la solución interpreta «dos pares» como dos pares sin full house (la quinta carta de otro rango). Es la interpretación estándar. Si el profe usa «póquer» como full, confirmar.

### Problema 3 — Dos urnas
Urna 1: 7R, 5B (12). Urna 2: 2R, 4B (6). Dado: $>4$ (prob $1/3$) → saca de U1, pasa a U2, saca de U2. $\le4$ (prob $2/3$) → saca de U2, pasa a U1, saca de U1.

**(a) $P(\text{blanca})$.** Por probabilidad total:
- Si $>4$: $P(B)=\frac{7}{12}\cdot\frac{4}{7}+\frac{5}{12}\cdot\frac{5}{7}=\frac{53}{84}$.
- Si $\le4$: $P(B)=\frac{2}{6}\cdot\frac{5}{13}+\frac{4}{6}\cdot\frac{6}{13}=\frac{17}{39}$.
$$
P(B)=\frac13\cdot\frac{53}{84}+\frac23\cdot\frac{17}{39}=\frac{547}{1092}\approx0{,}5009.
$$

**(b) Dado rojo, ¿qué salida es más probable?** Bayes:
$$
P(>4\mid R)=\frac{\frac13\cdot\frac{31}{84}}{\frac13\cdot\frac{31}{84}+\frac23\cdot\frac{22}{39}}=\frac{403}{1635}\approx0{,}2465,
$$
luego $P(\le4\mid R)\approx0{,}7535$. Es más probable que haya salido **≤4** (1, 2, 3 o 4). Si se pide un número exacto, los cuatro tienen la misma probabilidad posterior.

> **Nota (14/12/2026):** la pregunta pide «la cantidad de puntos que se obtuvo en el dado más probablemente»; la respuesta es **1, 2, 3 o 4 (empatados)**. No basta responder «≤4» como si fuera un número.

### Problema 4 — Independencia
Un lanzamiento: $A=\{2,4,6\}$, $B=\{1,2,3,4\}$, $C=\{2,3,5\}$.
$$
P(A)=\frac12,\quad P(B)=\frac23,\quad P(C)=\frac12.
$$
- $A\cap B=\{2,4\}$: $P=\frac13=P(A)P(B)$ → independientes.
- $A\cap C=\{2\}$: $P=\frac16\neq\frac14=P(A)P(C)$ → **no** independientes.
- $B\cap C=\{2,3\}$: $P=\frac13=P(B)P(C)$ → independientes.
- $A\cap B\cap C=\{2\}$: $P=\frac16=P(A)P(B)P(C)$.

**(a)** No son independientes dos a dos: falla $A$ con $C$.
**(b)** No son independientes en conjunto: la independencia mutua exige las tres parejas; como una falla, no. **Trampa:** el triple producto coincide ($1/6$) y aun así no hay independencia mutua.

---

## 3. CÓMO SE VE EL TERCER CORTE EN ESTA FORMA

El primer parcial confirma el formato: **4 problemas encadenados, escritos, con numerales que se alimentan**. En el tercer corte se ve así:

| Forma del primero | Equivalente en el tercero | Ejercicio del profe |
|---|---|---|
| Problema 1: dado cargado, eventos | Densidad conjunta: soporte, $k$, $P$, marginales | 11.5, 6.3 |
| Problema 2: combinatoria | Tabla conjunta: marginales, independencia, $Cov$ | 6.5, 11.1 |
| Problema 3: urnas, total/Bayes | Condicional: $f_{Y\mid X}$, $E(Y\mid X)$, normal condicional | 6.8, 6.10, 6.19 |
| Problema 4: independencia | Independencia de vectores: $f=f_Xf_Y$; $Cov=0$ | 6.5, 6.8 |

**Conclusión:** los ejercicios 6.3–6.10 y 6.19–6.20 ya tienen la forma del presencial. No hace falta inventar otro formato; hay que resolverlos **completos**, con los 4 numerales y la justificación.

---

## 4. BANCO DE PROBLEMAS NUEVOS (no se repite el parcial)

> La recuperación **no** repite las 4 preguntas. Se practica con estos 4 problemas nuevos, del mismo tema y dificultad. El plan de cuándo se hacen está integrado en el cuaderno maestro, en #2–#6.

### R-P1. Dado cargado (variante)
Un dado está cargado de modo que **cada par tiene el doble de probabilidad que cada impar**.
(a) probabilidad de obtener impar y ≤3;
(b) impar o >4;
(c) impar >4 o par ≤4;
(d) impar dado que salió ≥5.

### R-P2. Póker (variante)
Con 5 cartas de una baraja de 52:
(a) probabilidad de **exactamente un par**;
(b) probabilidad de **tres de un tipo** (trío, sin full).

### R-P3. Urnas (variante)
Urna 1: 5 rojas y 3 blancas. Urna 2: 2 rojas y 6 blancas. Se lanza un dado: si sale 1 o 2, se saca de la urna 1, se pasa a la 2 y se extrae de la 2; si sale 3, 4, 5 o 6, se saca de la 2, se pasa a la 1 y se extrae de la 1.
(a) probabilidad de que la bola extraída sea blanca;
(b) si salió blanca, ¿qué camino (dado 1–2 o dado 3–6) fue más probable?

### R-P4. Independencia (variante)
Se lanza una moneda corriente tres veces. Sean:
$A$: el primer lanzamiento es cara;
$B$: el segundo es cara;
$C$: el primero y el segundo son distintos.
(a) ¿son independientes dos a dos?
(b) ¿son independientes en conjunto?

---

## 5. SOLUCIONES DEL BANCO NUEVO

**R-P1.** Sea $p$ la probabilidad de cada impar; cada par $2p$: $3p+3(2p)=9p=1$, $p=1/9$, par $=2/9$.
(a) $\{1,3\}$: $2/9$. (b) $\{1,3,5,6\}$: $3/9+2/9=5/9$. (c) $\{5\}\cup\{2,4\}$: $1/9+4/9=5/9$. (d) $\dfrac{1/9}{1/9+2/9}=\dfrac13$.

**R-P2.** Total $\binom{52}{5}=2\,598\,960$.
(a) Un par: $13\binom{4}{2}\binom{12}{3}4^3=1\,098\,240$; probabilidad $\dfrac{352}{833}\approx0{,}4226$.
(b) Trío: $13\binom{4}{3}\binom{12}{2}4^2=54\,912$; probabilidad $\dfrac{88}{4165}\approx0{,}02113$.

**R-P3.** Camino $A$ (1–2, prob $1/3$):
$P(W\mid A)=\frac58\cdot\frac23+\frac38\cdot\frac79=\frac{17}{24}$.
Camino $C$ (3–6, prob $2/3$):
$P(W\mid C)=\frac28\cdot\frac13+\frac68\cdot\frac49=\frac{5}{12}$.
(a) $P(W)=\frac13\cdot\frac{17}{24}+\frac23\cdot\frac{5}{12}=\frac{37}{72}\approx0{,}5139$.
(b) $P(A\mid W)=\frac{17}{37}\approx0{,}459$, $P(C\mid W)=\frac{20}{37}\approx0{,}541$: fue más probable el camino **3–6**.

**R-P4.** $P(A)=P(B)=P(C)=\frac12$.
$A\cap B=\{HH\}$: $\frac14=P(A)P(B)$;
$A\cap C=\{HT\}$: $\frac14=P(A)P(C)$;
$B\cap C=\{TH\}$: $\frac14=P(B)P(C)$;
$A\cap B\cap C=\varnothing$: $0\neq\frac18$.
(a) **Sí**, dos a dos. (b) **No** en conjunto.

---

## 6. CHECKLIST DE RECUPERACIÓN

- [ ] Escribir los axiomas y las propiedades $P(A^c)=1-P(A)$, $P(A\cup B)=P(A)+P(B)-P(A\cap B)$.
- [ ] R-P1 sin calculadora.
- [ ] R-P2: un par y trío con combinatoria.
- [ ] R-P3: árbol de urnas y Bayes.
- [ ] R-P4: dos a dos vs en conjunto.
- [ ] Los 4 problemas nuevos, completos, en 60 min.

---

## 7. PRIORIDAD

Esto va **al tiempo** con el tercer corte, dentro de #2–#6. La recuperación y el tercer parcial se evalúan en la misma hoja del 14/12; no hay día aparte.
