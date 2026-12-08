# 🔎 ANÁLISIS DEL INTENTO 1 — SESIÓN 1 (07/12/2026)

> **🧾 FICHA**
> - **Material analizado:** 6 páginas del cuaderno (diagnóstico, ejemplo guiado 1, ejemplo guiado 2, ejercicio 2, ejercicio 3, micro-simulacro).
> - **Tema:** vectores aleatorios I — conjunta, marginales, esperanzas e independencia.
> - **Objetivo del análisis:** no calificar; detectar el mecanismo del error y cambiar la enseñanza.
> - **Archivo acumulativo:** `PERFIL_APRENDIZAJE.md`.

---

## 1. VEREDICTO EN UNA LÍNEA

**La mecánica de integración está bien; el problema es el planteamiento (límites) y la verificación (creer que un ✓ es una prueba).** En un parcial, eso te hace perder los ítems de definición y los de justificación, aunque las cuentas estén bien.

| Habilidad | Nivel | Evidencia |
|---|---|---|
| Integración de polinomios | **8/10** | Todas las primitivas y evaluaciones del intento están bien. |
| Límites de integración | **4/10** | $f_Y=3$ en vez de $3(1-y)^2$; $P(X<1/2)=1$ en vez de $1/2$. |
| Marginales | **6/10** | $f_X$ bien en los dos soportes; $f_Y$ mal en el soporte $y<1-x$. |
| Esperanzas | **8/10** | $E(X)$, $E(Y)$, $E(XY)$ correctas; la comparación de independencia, mal. |
| Definición de independencia | **3/10** | «No tengo ni idea» con densidades. |
| Decisión de independencia | **5/10** | Conclusiones correctas, justificaciones inválidas en dos casos. |
| Verificación | **2/10** | Marcaste ✓ sobre $f_Y=3$ y sobre $P=1$. |
| Notación | **5/10** | $f(0.2)$ sin subíndice; puntos distintos en una misma comparación. |

---

## 2. ÍTEM POR ÍTEM

| Ítem | Lo que hiciste | Veredicto | Corrección |
|---|---|---|---|
| **D1. Tabla** | Marginales $0{,}3/0{,}7$ y $0{,}4/0{,}6$; comparaste $P(0,0)=0{,}1$ con $0{,}3\cdot0{,}4=0{,}12$. | ✅ **Bien** | Nada. La conclusión «no independientes» es correcta. |
| **D1. Regla** | Concluiste con **un solo** par. | ⚠️ **Incompleto** | Un solo fallo **refuta**; para **afirmar** hay que probar todos los pares o factorizar. Eso faltó escribirlo. |
| **D2. Límites** | «No recuerdo cómo van los límites… sin límites». | ❌ **Bloqueo** | Después del ejemplo guiado lo resolviste. El hueco no es la integral: es **traducir el soporte a límites**. |
| **D3. Independencia** | (a) «el resultado de una no afecta la otra, con reemplazo»; (b) «no tengo ni idea». | ❌ **Hueco conceptual** | Faltan las dos definiciones formales. Ver §3, I1. |
| **Guiado 1** | Normalización, $f_X=2(1-x)$, $f_Y=2y$, $P=3/4$, $E(X)=1/3$, $E(Y)=2/3$, $E(XY)=1/4$. | ✅ **Todo bien** | Nada. Es tu mejor página. |
| **Guiado 2(a)** | Conclusión «no independientes»; punto $(0{,}2;0{,}2)$; $1{,}6\cdot1{,}6=2{,}56$. | ⚠️ **Conclusión bien, prueba mal** | $(0{,}2;0{,}2)$ está en la frontera $x=y$, **no** en el soporte $0<x<y<1$. Además usaste $f_X$ dos veces: $f_Y(0{,}2)=0{,}4$, no $1{,}6$. Punto válido: $(0{,}2;0{,}8)$, con $f_X=1{,}6$, $f_Y=1{,}6$, producto $2{,}56\neq2$. |
| **Guiado 2(b)** | $f_X=x+\frac12$, $f_Y=y+\frac12$; en $(0{,}2;0{,}3)$: $0{,}5\neq0{,}7\cdot0{,}8=0{,}56$. | ✅ **Bien** | Nada. Esta es la forma correcta de refutar con un punto. |
| **Ejercicio 2** | $f_X=6x(1-x)$ ✅; $f_Y=\int_0^1 6x\,dx=3$ ❌; $P(X<1/2)=\int_0^{1/2}\ldots$ y luego cambiaste a $\int_0^1$; resultado $1$ con ✓. | ❌ **Dos errores graves** | $f_Y=\int_0^{1-y}6x\,dx=3(1-y)^2$. $P(X<1/2)=1/2$ (los límites del evento **no** se cambian). |
| **Ejercicio 3** | $f_X=x+\frac12$ ✅; $f_Y=y+\frac12$ ✅; $E(X)=E(Y)=7/12$ ✅; $E(XY)=1/3$ ✅; comparaste $1/3$ con $7/12$ ❌. | ⚠️ **Cálculo bien, decisión mal justificada** | La comparación es $E(XY)$ contra $E(X)E(Y)=(7/12)^2=49/144$, no contra $E(X)=7/12$. El punto $(0{,}2;0{,}5)$ contra $f(0{,}1)\cdot f(0{,}5)$ mezcla puntos y subíndices. |
| **Micro-simulacro** | $c=1$, $f_X=2x$, $f_Y=\frac12$, $f(0{,}2;0{,}5)=0{,}4\cdot0{,}5$, soporte rectangular. | ✅ **Perfecto** | Nada. Aquí sí usaste bien los subíndices y el punto. |

**Resultado global:** 4 ítems correctos (D1, guiado 1, guiado 2b, micro), 2 parciales (guiado 2a, ejercicio 3) y 2 con error (D3 y ejercicio 2). D2 fue un bloqueo inicial que resolviste después del ejemplo guiado. Los errores de cálculo más caros están todos en el mismo lugar: **los límites**.

---

## 3. LOS 7 ERRORES, CON CÓDIGO

| Código | Error | Evidencia | Corrección |
|---|---|---|---|
| **L1** | Límites de $f_Y$ en soporte $y<1-x$ | Integraste $x$ de $0$ a $1$; salió $f_Y=3$. | $y<1-x\iff x<1-y$; por tanto $f_Y(y)=\int_0^{1-y}6x\,dx=3(1-y)^2$. |
| **L2** | Cambiar el límite del evento a mitad de la integral | $\int_0^{1/2}$ pasó a $\int_0^1$; $P=1$. | Los límites salen del evento $X<1/2$ y del soporte; se escriben una vez y **no se tocan**. $P=1/2$. |
| **V1** | Verificación decorativa | ✓ sobre $f_Y=3$ y sobre $P=1$. | Verificar es comprobar **significado**, no repetir la cuenta: $\int f_Y=1$ y $0\le P\le1$. |
| **I1** | Definición de independencia ausente | «No tengo ni idea» con densidades. | $P(X\in A,Y\in B)=P(X\in A)P(Y\in B)$ para todos $A,B$; equivalente a $f_{X,Y}=f_Xf_Y$ en todo el soporte. |
| **I2** | Refutación con punto inválido | $(0{,}2;0{,}2)$ en la frontera; $f_X$ dos veces. | Antes de evaluar: comprobar $0<x<y<1$. Un punto válido es $(0{,}2;0{,}8)$. |
| **P1** | Producto de esperanzas incompleto | $1/3$ contra $7/12$, no contra $49/144$. | $(E X)(E Y)$: escribir los dos factores y multiplicarlos. |
| **N1** | Notación ambigua | $f(0{,}2)$ por $f_X(0{,}2)$; puntos $(0{,}1;0{,}5)$ y $(0{,}2;0{,}5)$ en la misma comparación. | Siempre $f_{X,Y}$, $f_X$, $f_Y$; si evalúas un producto, escribe **los dos** puntos y **los dos** subíndices. |

---

## 4. FORTALEZAS (con evidencia)

1. **Integración de polinomios sólida.** Todas las primitivas y evaluaciones del intento están bien: $E(X)=1/3$, $E(Y)=2/3$, $E(XY)=1/4$, $E(XY)=1/3$. Eso no es poca cosa: es la parte que más se equivoca en un parcial.
2. **Normalización y marginal de $X$.** En el triángulo escribiste bien la normalización, los límites y $f_X=2(1-x)$. También supiste que para $P(X<1/2)$ se usa la marginal de $X$ (lo escribiste: «con la marginal de X»).
3. **El micro-simulacro está perfecto.** $c=1$, $f_X=2x$, $f_Y=1/2$, el punto $(0{,}2;0{,}5)$ bien evaluado y el argumento del rectángulo. Es la prueba de que **puedes** hacerlo cuando el soporte es simple y no hay prisa.
4. **Dibujas el soporte y escribes los límites.** Lo hiciste en el triángulo. El problema es que no lo hiciste en $y<1-x$.
5. **Reproduces el ejemplo guiado.** Rehiciste el ejercicio del triángulo y te salió completo. El ejemplo guiado funciona; lo que falta es **transferirlo a otro soporte**.
6. **Sabes que un punto basta para refutar.** Lo escribiste en el caso (b): «un solo punto donde falle basta». El problema fue que el punto del caso (a) no era válido.
7. **Autoconciencia.** Tus notas intentan formular reglas («las esperanzas se obtienen con las marginales…»). Están a medias, pero la intención es la correcta.

---

## 5. LOS 5 HALLAZGOS QUE CAMBIAN LA ENSEÑANZA

### H1. Límites por patrón, no por desigualdades
En el triángulo $0<x<y<1$ los límites te salieron porque los **viste** en el ejemplo. En $0<y<1-x$ fallaste porque no resolviste la desigualdad. No tienes un método; tienes una plantilla memorizada.

**Consecuencia:** hay que enseñar un procedimiento de 3 renglones, no más ejemplos del mismo tipo.

### H2. Verificación decorativa
Marcaste ✓ sobre $f_Y=3$ y sobre $P=1$. El ✓ comprueba que la cuenta esté bien escrita, no que el resultado tenga sentido. Una densidad en $(0,1)$ no puede integrar 3; una probabilidad de 1 para $X<1/2$ es imposible.

**Consecuencia:** cada bloque necesita un «semáforo» de 3 chequeos que **puedan fallar**.

### H3. Independencia: intuición sin definición
Tu idea de independencia es «una no afecta a la otra» (y la asocias a muestreo con reemplazo). Es una buena intuición, pero no es la definición que se escribe en el parcial. Con densidades no supiste qué escribir.

**Consecuencia:** la definición formal va **primero** en la cheatsheet, y después el árbol de decisión.

### H4. Bajo carga, pierdes el segundo factor
En el ejercicio 3 calculaste $E(X)$ y $E(Y)$, pero comparaste $E(XY)$ con **uno** de ellos. En el micro, sin prisa, hiciste el producto bien. No es que no sepas multiplicar: es que el segundo factor se cae cuando hay prisa.

**Consecuencia:** regla de escritura: $(E X)(E Y)$, con paréntesis, y multiplicar en el mismo renglón.

### H5. El ejemplo guiado no transfiere solo
Repetir el mismo soporte te hace sentir que aprendiste. El examen cambia el soporte. Hay que **variar el soporte** en los ejemplos guiados: triángulo, $x+y<1$, $y<1-x$, rectángulo.

---

## 6. ESTRATEGIAS PARA MÍ (lo que voy a cambiar)

| # | Estrategia | Cómo la aplico | Dónde se ve |
|---|---|---|---|
| **E1** | **Protocolo de límites en 3 renglones** | 1) escribir las desigualdades; 2) despejar la variable que se integra; 3) dibujar y marcar los extremos. | Inicio de cada bloque y de cada cheatsheet. |
| **E2** | **Caja de límites** | Tabla con 4 soportes canónicos: rectángulo, $0<x<y<1$, $x+y<1$, $y<1-x$; para cada uno, $f_X$ y $f_Y$. | Cheatsheet de vectores y de condicional. |
| **E3** | **Límite congelado** | Al escribir una integral de evento, encerrar los límites en un recuadro y escribir «no se cambian». | Ejercicios y simulacros. |
| **E4** | **Chequeo de densidad en 10 s** | Después de cada marginal: $f\ge0$ y $\int f=1$. Si falla, el error está en los límites, no en la integral. | Todos los bloques. |
| **E5** | **Semáforo de plausibilidad** | 3 checks que pueden fallar: densidad integra 1; probabilidad entre 0 y 1; esperanza dentro del rango. | Final de cada ejercicio. |
| **E6** | **Árbol de independencia** | 1) ¿soporte producto?; 2) si sí, comparar $f$ con $f_Xf_Y$; 3) refutar con un punto válido; confirmar con factorización. | Cheatsheet de independencia. |
| **E7** | **Producto con paréntesis** | Escribir $(E X)(E Y)$ y sustituir los dos números en el mismo renglón. | Ejercicios de covarianza. |
| **E8** | **Punto válido** | Antes de evaluar: escribir las desigualdades y marcar «válido / no válido». | Ejercicios de independencia. |
| **E9** | **Notación con subíndice siempre** | $f_{X,Y}$, $f_X$, $f_Y$; nunca $f(0{,}2)$; en un producto, los dos puntos. | Cheatsheets y ejercicios. |
| **E10** | **Errores como warm-up** | Los primeros 5–10 min de cada sesión son 2–3 ejercicios cortos del error anterior, con números nuevos. | Inicio de #2, #3, #4. |

---

## 7. CAMBIOS CONCRETOS EN LAS PRÓXIMAS CHEATSHEETS

| Cheatsheet | Cambio | Por qué |
|---|---|---|
| **Independencia** (`261118`) | Añadir §0: definición formal con eventos y con densidades; árbol de decisión; 3 formas de refutar; 1 de confirmar. | I1, I2. |
| **Vectores** (`261111`, `261130`) | «Caja de límites» con los 4 soportes; «Antes de integrar» en 3 renglones; semáforo. | L1, L2, V1. |
| **Condicional** (nueva) | Los límites de $f_{Y\mid X}$ cambian con $x$; mismo protocolo de 3 renglones. | L1 se repite aquí. |
| **Sumas** (`261123`) | Límites de convolución: la misma habilidad de despejar; ejemplos con $s-x$. | L1 se repite aquí. |
| **Todas** | Sección «Errores que ya cometí» con 3–5 códigos (L1, L2, V1, P1, N1) y su corrección en una línea. | Fijar la corrección. |

---

## 8. REPARACIÓN DE 15 MIN PARA LA SESIÓN #2

Se hace **antes** de condicional. Son los mismos errores, con números nuevos.

| # | Drill | Tiempo | Respuesta |
|---|---|---|---|
| R1 | $f(x,y)=6x$ en $0<x<1$, $0<y<1-x$. Halla $f_Y$ y verifica que integra 1. | 5 min | $f_Y=3(1-y)^2$; $\int_0^1 3(1-y)^2dy=1$. |
| R2 | Con la misma $f$, calcula $P(X<1/2)$ sin cambiar los límites. | 3 min | $\int_0^{1/2}6x(1-x)dx=1/2$. |
| R3 | Te doy $f_Y=3$ en $(0,1)$: ¿puede ser una densidad? Encuentra el error. | 3 min | No: $\int_0^1 3\,dy=3\neq1$; el error estaba en los límites de $x$. |
| R4 | $f=2$ en $0<x<y<1$: refuta independencia con un punto **válido**. | 4 min | $(0{,}2;0{,}8)$: $f=2$, $f_Xf_Y=1{,}6\cdot1{,}6=2{,}56$. |

**Regla de la reparación:** no se explica la teoría otra vez; se hacen los 4 drills y se corrige cada uno con el semáforo.

---

## 9. PROTOCOLO DE 3 FASES PARA LOS APLICADOS

Cuando envíes los parciales viejos, cada tema se trabaja en este orden. **No se invierte.**

| Fase | Qué se hace | Tiempo | Producto |
|---|---|---|---|
| **A. Explicación explícita** | Definición → radar → ejemplo guiado → trampas. Se copia a mano. | 40–50 % | Hoja de definiciones + ejemplo guiado. |
| **B. Cálculo** | 6–8 drills de mecánica, con semáforo y límites. | 25–30 % | Drill corregido. |
| **C. Análisis aplicado** | Enunciados situacionales tipo parcial: traducir, decidir el objeto, trazar la ruta, calcular, interpretar. | 25–30 % | 2–3 problemas completos. |

**Plantilla de 5 pasos para la fase C:**

1. **¿Qué se mide?** conteo, tiempo, proporción, par de variables.
2. **¿Qué objeto?** conjunta, marginal, condicional, suma, vector.
3. **¿Qué piden?** probabilidad, esperanza, covarianza, distribución, límite.
4. **Ruta:** fórmula final → requisitos → datos.
5. **Verificación:** soporte, densidad, probabilidad, unidades.

---

## 10. REGISTRO

- **Perfil acumulativo:** `PERFIL_APRENDIZAJE.md`.
- **Próxima verificación:** los 4 drills de §8 al inicio de #2.
- **Criterio de cierre de L1/L2:** resolver R1–R4 sin mirar y sin cambiar límites.
- **Criterio de cierre de I1:** escribir las dos definiciones de independencia de memoria.
