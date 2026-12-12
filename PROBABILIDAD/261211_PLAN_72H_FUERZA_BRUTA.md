# 🏴 PLAN 72 HORAS — MODO FUERZA BRUTA

> **🧾 FICHA**
> - **Actualizado:** viernes 11/12/2026, 13:45 (America/Bogota).
> - **Examen:** lunes **14/12/2026, 16:00**.
> - **Tiempo real que queda:** hoy 15:00–18:00 (3 h) + sábado 09:00–13:00 (4 h) + lunes 10:00–12:00 y 14:00–15:15 (3,25 h) = **10,25 h**.
> - **Objetivo:** **3 seguro**, **5 posible**. Sin demostraciones. Todo se aprende con diccionario, arquetipos y drill.
> - **Material de hoy:** `261211_MODO_FUERZA_BRUTA.pdf`.
- **Hoja de reparación:** `261211_FORMULARIO_ENTRADAS.pdf` (fórmulas con entradas, errores de hoy y drill).
- **Hoja de probabilidades que faltaron:** `261212_PROBABILIDADES_FALTANTES.pdf` (colas Poisson/Gamma, cola normal y esperanza condicional).

---

## 1. DECISIÓN DE MODO

Con 10 h no alcanza para otro curso constructivo. Se cambia a:

| Antes | Ahora |
|---|---|
| Guiado largo → ejercicio | **Diccionario** (qué es, cuándo, trampa) → **arquetipo** (una vez) → **drill duro** |
| Demostrar | **Identificar y aplicar** |
| Entender todo | **Asegurar los ítems de fórmula y pelear los difíciles** |

**Por qué no es puro “diccionario + ejercicios difíciles”:** sin un arquetipo por tipo de ítem, el ejercicio difícil te consume el tiempo en redescubrir el método. El arquetipo es el puente: una vez ves la identificación, el drill ya es ejecución.

---

## 2. CRONOGRAMA

### Viernes 11/12 — 15:00–18:00 (180 min)

| Hora | Qué | Min |
|---|---|---|
| 15:00–15:10 | Protocolo, plan y orden de ataque | 10 |
| 15:10–15:35 | Diccionario + radar | 25 |
| 15:35–16:05 | Arquetipo 1: Cov/$\rho$/$V$ + normal | 30 |
| 16:05–16:15 | Pausa | 10 |
| 16:15–16:45 | Arquetipo 2: sumas | 30 |
| 16:45–17:15 | Arquetipo 3: TCL + dos afirmaciones | 30 |
| 17:15–17:50 | Drill de 4 ítems | 35 |
| 17:50–18:00 | Claves y cierre | 10 |

### Sábado 12/12 — 09:00–13:00 (240 min)

| Hora | Qué | Min |
|---|---|---|
| 09:00–09:10 | Recall: 10 fórmulas de memoria | 10 |
| 09:10–09:40 | **Fórmulas con entradas + drill de parámetros** | 30 |
| 09:40–10:10 | Arquetipo TCL/Chebyshev | 30 |
| 10:10–10:20 | Pausa | 10 |
| 10:20–11:20 | **Simulacro 1** (6 ítems, 60 min) | 60 |
| 11:20–12:00 | Corrección y taxonomía de errores | 40 |
| 12:00–12:40 | Reparación de los 3 errores más caros | 40 |
| 12:40–12:50 | Drill de parámetros 2 (6 ítems) | 10 |
| 12:50–13:00 | Cierre: tarjeta de fórmulas | 10 |

### Domingo 13/12

**No se toca.** Es de Álgebra y Conjuntos. Solo repaso pasivo de 10 min si sobra.

### Lunes 14/12 — 10:00–12:00 y 14:00–15:15 (195 min)

| Hora | Qué | Min |
|---|---|---|
| 10:00–10:10 | Recall: 10 fórmulas de memoria | 10 |
| 10:10–10:35 | **Probabilidades que faltaron**: colas Poisson/Gamma, cola normal, $E(Y\mid X=x)$ | 25 |
| 10:35–11:00 | **Signos y parámetros**: $V(aX+bY)$, $\sigma=\sqrt{np(1-p)}$, $\sigma_S=\sigma\sqrt n$ | 25 |
| 11:00–12:00 | **Simulacro 2** (6 ítems, 60 min) | 60 |
| 12:00–14:00 | Almuerzo; no estudiar tema nuevo | — |
| 14:00–14:20 | **Corrección** (20 min, no 40) | 20 |
| 14:20–14:40 | Cheatsheet de 1 página, de memoria | 20 |
| 14:40–15:00 | Estrategia de examen y trampas | 20 |
| 15:00–15:15 | Colchón / caminar al examen | 15 |

---

## 3. QUÉ SE MEMORIZA SÍ O SÍ

1. $\Cov(X,Y)=E(XY)-E(X)E(Y)$.
2. $\rho=\Cov/(\sigma_X\sigma_Y)\in[-1,1]$.
3. $V(aX+bY)=a^2V(X)+b^2V(Y)+2ab\Cov(X,Y)$.
4. $X\mid Y=y\sim N\left(\mu_X+\rho\frac{\sigma_X}{\sigma_Y}(y-\mu_Y),\sigma_X^2(1-\rho^2)\right)$.
5. $\mathrm{Pois}(\lambda)+\mathrm{Pois}(\mu)=\mathrm{Pois}(\lambda+\mu)$.
6. $\mathrm{Bin}(n,p)+\mathrm{Bin}(m,p)=\mathrm{Bin}(n+m,p)$.
7. $n$ exponenciales iid $\mathrm{Exp}(\lambda)\to\Gamma(n,\lambda)$.
8. $\sum a_iX_i\sim N\left(\sum a_i\mu_i,\sum a_i^2\sigma_i^2\right)$.
9. $\bar X\sim N(\mu,\sigma^2/n)$.
10. TCL: $z=\dfrac{k-n\mu}{\sigma\sqrt n}$.
11. Corrección: $\pm0{,}5$ solo en discretas.
12. $P(Z>z)=1-\Phi(z)$.

---

## 4. ORDEN DE ATAQUE EN EL EXAMEN

1. **Tabla/Cov/$\rho$/$V$**: marginales, $E(XY)$, fórmulas. Es el ítem más seguro.
2. **Normal bivariada**: leer $\mu,\sigma,\rho$; condicional; $z$; $\Phi$.
3. **Poisson / normal / media muestral**: sumar tasas, medias y varianzas.
4. **TCL**: estandarizar con $\sigma\sqrt n$; corregir si es discreta.
5. **Dos afirmaciones**: calcula ambas o busca contraejemplo.
6. **Lo que quede**: no dejes en blanco; escribe el planteo.

**Reglas de puntos:**
- Escribe fórmula, sustitución y resultado. El procedimiento da puntaje parcial.
- En numérica, revisa signo, unidades y que la probabilidad esté en $[0,1]$.
- En V/F, un contraejemplo válido basta para refutar.
- En «dos afirmaciones», no elijas por intuición: número contra número.
- Si un ítem te come más de 15 min, marca y sigue. Vuelve al final.

---

## 5. QUÉ SE ABANDONA Y QUÉ NO

| Se abandona | No se toca |
|---|---|
| Demostraciones formales | Diccionario de fórmulas |
| Convergencia casi segura y ley fuerte | Cov/$\rho$/$V(aX+bY)$ |
| Modelos raros (Weibull, beta, etc.) | Normal bivariada y condicional |
| Pruebas del TCL | Poisson, Gamma, normal, media muestral |
| Derivaciones largas | TCL + corrección |
| Ejercicios de 10 pasos algebraicos | Simulacros y corrección |

---

## 6. SI SOLO QUEDAN 60 MINUTOS

1. Lee el diccionario (25 min).
2. Copia los 3 arquetipos sin resolver (15 min).
3. Haz el drill D1 y D4 (20 min).
4. No empieces temas nuevos.

---

## 7. REGISTRO

- **PDF de hoy:** `261211_MODO_FUERZA_BRUTA.pdf`.
- **Perfil:** `PERFIL_APRENDIZAJE.md`.
- **Preferencias:** `PREFERENCIAS.md`.
- **Examen:** lunes 14/12, 16:00. Domingo libre.
