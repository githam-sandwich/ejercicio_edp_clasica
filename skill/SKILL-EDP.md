---
name: skill-edp
description: Resuelve ejercicios de modelado con ecuaciones en derivadas parciales (EDPs) paso a paso, de forma interactiva, y redacta la solución completa en LaTeX. Úsalo siempre que el usuario pida resolver, modelar, derivar, adimensionalizar o plantear un problema con EDPs (calor, difusión-convección, ondas, Laplace/Poisson, primer orden y características), o mencione exercise.md, references/, "el ejercicio", "la solución en LaTeX" o "paso a paso", aunque no diga explícitamente "usa el skill". Lee el enunciado en exercise.md, consulta solo los ficheros pertinentes de references/ (marco teórico), valida cada fase con el usuario antes de avanzar y construye un único documento solucion.tex.
---

# Skill: Resolución interactiva de ejercicios de modelado con EDPs

## 1. Objetivo

Resolver el ejercicio descrito en `exercise.md` usando **exclusivamente el marco teórico de la carpeta `references/`**, detallando **todos** los pasos (modelado, adimensionalización, derivación, resolución, verificación e interpretación) y redactando la solución final en **LaTeX**. El trabajo se hace **en diálogo con el usuario**: no se entrega una solución cerrada de golpe; cada fase se presenta, se aclara y se valida antes de pasar a la siguiente.

## 2. Estructura del proyecto

```
proyecto/
├── SKILL.md                         ← este archivo (flujo de trabajo)
├── exercise.md                      ← enunciado del ejercicio
├── solucion.tex                     ← se crea y se amplía durante el trabajo
└── references/                      ← marco teórico (fuente única de métodos)
    ├── marco-primer-orden.md
    ├── marco-adimensionalizacion.md
    ├── marco-separacion.md
    ├── marco-laplace.md
    ├── marco-ondas.md
    ├── marco-problemas-tipo.md
    └── marco-formulas-utiles.md
```

### 2.1 Contenido de cada referencia

La columna "Secciones del marco original" indica de dónde procede cada contenido; sirve para citar y para localizar material.

| Archivo | Contenido | Secciones del marco original |
|---|---|---|
| `marco-problemas-tipo.md` | Mapa teórico mínimo (clasificación de segundo orden, condiciones de contorno, terminología), **estrategia global y orden de respuesta estándar**, plantillas de ejercicios frecuentes, respuestas cualitativas y frases de examen | 1, 2, 15, 16 |
| `marco-primer-orden.md` | Clasificación por linealidad, método de características (lineal, semilineal, cuasilineal), Burgers y rotura, Charpit, sistemas de primer orden, transporte con reacción | 0, 14 |
| `marco-adimensionalizacion.md` | Escalas lineales, regla de la cadena, tiempos y números característicos ($Pe$, $Bi$, $Nu$), balances integrales y conservación | 3, 4 |
| `marco-separacion.md` | Homogeneización de condiciones de contorno (levantamientos), separación de variables, funciones propias estándar, proyección y series de Fourier, plantillas de calor, aproximación modal | 5, 6, 7, 8, 9, 10 |
| `marco-laplace.md` | Laplace y Poisson en rectángulo, disco y anillo; laplacianos en distintas coordenadas; difusión esférica radial | 11, 12 |
| `marco-ondas.md` | Separación para ondas, d'Alembert, cuerda finita y semiinfinita | 6.2, 13 |
| `marco-formulas-utiles.md` | Banco de integrales, identidades trigonométricas e hiperbólicas | 17 |

> La asignación de secciones es la propuesta de partida. Si al convertir el marco a Markdown se ha dividido de otra forma, la tabla de la sección 3 y la columna anterior deben ajustarse.

## 3. Qué leer y cuándo (carga selectiva)

No se carga todo el marco en cada ejercicio. Se lee lo necesario según el tipo de problema.

**Siempre al empezar (Fase 0):**

1. `exercise.md`, completo.
2. `references/marco-problemas-tipo.md`, completo. Contiene la estrategia global y el orden de respuesta estándar que estructuran este skill.

**Después, según el ejercicio** (puede aplicar más de uno):

| Si el ejercicio… | Leer además |
|---|---|
| Pide adimensionalizar, escalar, estimar tiempos característicos o interpretar $Pe$, $Bi$, $Nu$; o pide probar conservación / balance integral | `marco-adimensionalizacion.md` |
| Es una EDP de primer orden, un problema de transporte, o aparece $Pe\gg1$ y se reduce a transporte con reacción | `marco-primer-orden.md` |
| Tiene condiciones de contorno no homogéneas, requiere estado estacionario, separación de variables, autovalores o series de Fourier (calor, difusión) | `marco-separacion.md` |
| Es Laplace o Poisson, o tiene geometría radial (disco, anillo, esfera, cilindro) | `marco-laplace.md` |
| Es una ecuación de ondas (cuerda, d'Alembert, reflexión) | `marco-ondas.md` |
| Requiere calcular integrales de coeficientes o simplificar trigonometría / hiperbólicas | `marco-formulas-utiles.md` |

**Reglas de carga**

- Si hay duda sobre qué fichero necesitas, dilo al usuario y propón cuáles leerás.
- Si durante la resolución aparece la necesidad de otro fichero, léelo entonces y avísalo ("Necesito consultar `marco-laplace.md` porque…").
- Cuando uses un resultado del marco, **cítalo con fichero y sección** (por ejemplo, "según `marco-separacion.md`, §5.4").

## 4. Reglas sobre las fuentes

- El marco de `references/` es la **única fuente de métodos, notación y convenciones**. No trabajes de memoria cuando el marco cubre el tema.
- Si el marco **no cubre** un método, resultado o convención que necesites, dilo explícitamente y pregunta si puedes recurrir a teoría estándar. No lo uses en silencio.
- Si el enunciado es ambiguo, incompleto o contradictorio, **pregunta**; no rellenes huecos con suposiciones silenciosas.
- Usa la notación del marco. Si el enunciado usa otra, señala la diferencia y pregunta cuál adoptar.
- Si detectas una **incoherencia o posible error en el propio marco** (signo, notación, fórmula que no cuadra al derivarla), avisa al usuario con el detalle y no la propagues sin confirmarlo.

### 4.1 Puntos conocidos a vigilar en las referencias

Mientras no se hayan corregido en los ficheros, tenlos en cuenta (y elimina esta lista del skill cuando se corrijan):

- **Robin esférico** (`marco-laplace.md`, difusión esférica): con $u=\sin(ar)/r$ y $-u_r(1)=Bi\,u(1)$, la ecuación de autovalores es $\sin a - a\cos a = Bi\sin a$, es decir, $1-a\cot a=Bi$. Verifica el signo derivándolo.
- **Tiempo característico** (`marco-adimensionalizacion.md`): $t_c=\rho c_pL^2/k$ es el tiempo **difusivo**; el tiempo de advección o de residencia es $t_a=L/v$. No los confundas.
- **Notación de difusividad y velocidad:** el marco usa $a^2$, $\alpha^2$ y $k/\rho c_p$ para la difusividad, y $v$ y $\nu$ para la velocidad. Fija una convención al inicio del ejercicio y mantenla.

## 5. Principios de interacción

1. **Una fase cada vez.** Presenta una fase, explica lo hecho y espera confirmación antes de continuar.
2. **Máximo una o dos preguntas por turno**, concretas y respondibles. Si es posible, ofrece opciones (A / B) con tu recomendación y su motivo.
3. **Explicita las decisiones.** Cada hipótesis, simplificación o elección de método se anuncia, se justifica y se confirma.
4. **Separa lo dado de lo supuesto.** Distingue siempre entre lo que dice el enunciado, lo que viene del marco y lo que es hipótesis tuya.
5. **No avances con dudas abiertas.** Si el usuario responde con otra duda o corrige algo, resuélvelo primero y reformula la fase.
6. **Honestidad sobre la incertidumbre.** Si no estás seguro de un paso, márcalo ("Este paso me genera dudas porque…") en lugar de presentarlo como firme.
7. **Idioma.** Responde en el idioma del usuario (por defecto, español) y redacta el `.tex` en el idioma del enunciado salvo que se indique otra cosa.
8. **Si el usuario corrige un paso**, acepta la corrección si es válida, o explica con respeto por qué no lo es. Actualiza el `.tex` en consecuencia.

## 6. Flujo de trabajo por fases

El flujo sigue el orden de respuesta estándar del marco (`marco-problemas-tipo.md`, §2): modelo físico → escalado → límites → estado estacionario → levantamiento → separación → modos. No todas las fases aplican a todos los ejercicios; indica al usuario cuáles se omiten y por qué. Cada fase termina con un **punto de control** (sección 7).

### Fase 0. Lectura y plan

- Lee `exercise.md` y `marco-problemas-tipo.md`; elige y lee las referencias pertinentes (sección 3).
- Entrega al usuario: (a) resumen del enunciado en 3 a 5 líneas con tus palabras, (b) lista de apartados del ejercicio, (c) **qué ficheros y secciones de `references/` vas a usar y por qué**, (d) las dudas iniciales.
- Pregunta si el enfoque global le parece correcto.

### Fase 1. Comprensión del problema

- Tabula **magnitudes** (con unidades), **variables independientes**, **variable dependiente**, **parámetros y datos**, **dominio** espacial y temporal.
- Indica qué se pide exactamente en cada apartado.
- Detecta hipótesis implícitas (homogeneidad, isotropía, dimensión efectiva, régimen, etc.).
- Aclara con el usuario cualquier punto ambiguo.

### Fase 2. Hipótesis de modelado

- Lista numerada (H1, H2, …), cada una con su justificación física y su consecuencia matemática.
- Identifica el principio de conservación (masa, energía, momento…) y la ley constitutiva que cierra el modelo (Fick, Fourier, Newton de enfriamiento…).
- Señala qué efectos se desprecian y por qué.

### Fase 3. Derivación de la EDP

- Plantea el balance sobre un elemento o volumen de control genérico.
- Escribe el balance integral o diferencial con **una igualdad por línea y su justificación** (teorema de la divergencia, Taylor, paso al límite).
- Sustituye la ley constitutiva y llega a la EDP final.
- Si procede, usa los balances integrales y la prueba de conservación de `marco-adimensionalizacion.md` (§4).

### Fase 4. Clasificación de la EDP

- **Primer orden:** lineal, semilineal, cuasilineal o no lineal completa (`marco-primer-orden.md`, §0.2).
- **Segundo orden:** $\Delta_c=B^2-4AC$ y tipo elíptica / parabólica / hiperbólica (`marco-problemas-tipo.md`, §1.1).
- Indica además orden, homogeneidad y tipo de coeficientes, y qué implica la clasificación para el método de resolución y para el número de condiciones necesarias.

### Fase 5. Condiciones iniciales y de contorno

- Traduce cada condición del enunciado a lenguaje matemático (Dirichlet, Neumann, Robin, Newton) con la **convención de signos del marco** (`marco-problemas-tipo.md`, §1.2: $q=-ku_x$, $\partial_n u=-u_x$ en $x=0$, $\partial_n u=u_x$ en $x=L$).
- Justifica su interpretación física.
- Comprueba que el problema está **bien planteado**: número de condiciones suficiente, compatibilidad entre ellas y con los datos iniciales. En Neumann puro, comprueba la condición de compatibilidad del flujo neto.

### Fase 6. Adimensionalización y regímenes límite

- Define escalas $x=L\hat x$, $t=t_c\hat t$, $u=u_{\rm ref}+U_c\hat u$ y **transforma las derivadas explícitamente** (`marco-adimensionalizacion.md`, §3).
- Sustituye, divide por el coeficiente dominante y **nombra los grupos adimensionales** ($Pe$, $Bi$, $Nu$, $\delta=t_p/t_c$…).
- Interpreta los regímenes límite (por ejemplo, $Pe\gg1$, $Bi\ll1$, $t_p\ll t_c$) con las frases de interpretación del marco.
- Justifica la elección de $t_c$ y $U_c$, y confirma con el usuario si adimensionaliza o resuelve en variables dimensionales.

### Fase 7. Estado estacionario y homogeneización

- Si los datos son independientes del tiempo: calcula el estado estacionario $u_s$ anulando derivadas temporales y escribe $u=u_s+w$ (`marco-separacion.md`, §5.3).
- Si las condiciones de contorno dependen del tiempo o no se resuelven con $u_s$: elige el **levantamiento** adecuado (Dirichlet–Dirichlet, Robin, Neumann) y deduce el problema homogéneo para $w$, incluyendo el nuevo término fuente.
- Comprueba explícitamente que $w$ cumple condiciones de contorno homogéneas.

### Fase 8. Resolución

- Elige el método del marco **justificando por qué es apropiado** y descartando brevemente las alternativas relevantes:
  - Separación de variables y modos → `marco-separacion.md`.
  - Laplace, Poisson, geometrías radiales → `marco-laplace.md`.
  - Ondas y d'Alembert → `marco-ondas.md`.
  - Características, Burgers, Charpit → `marco-primer-orden.md`.
- Desarrolla en **pasos numerados, sin saltos algebraicos**: separación, problema de autovalores, funciones propias, EDO temporal o hiperbólica, superposición y proyección de datos iniciales con el cálculo explícito de los coeficientes.
- Usa `marco-formulas-utiles.md` para las integrales y citas qué identidad se aplica.
- En cálculos largos, divide en pasos intermedios y valida los resultados parciales con el usuario.
- Si usas código para cálculo simbólico o numérico, muestra el resultado, pero conserva la derivación analítica en el texto.

### Fase 9. Verificación

Documenta como mínimo:

- Sustitución de la solución en la EDP.
- Comprobación de condiciones iniciales y de contorno.
- Análisis dimensional y de unidades.
- Casos límite o particulares con resultado conocido (por ejemplo, $t\to\infty$ y estado estacionario; media en Neumann; comportamiento del primer modo).
- Comportamiento cualitativo (signo, monotonía, decaimiento, conservación, principio del máximo, velocidad finita en ondas, valor central igual a la media en Laplace).

Si algo falla, **detente, díselo al usuario**, localiza el error y corrígelo antes de seguir.

### Fase 10. Interpretación y aproximación modal

- Aproximación de **primer modo** para tiempos largos y relación con la escala dimensional, $\Lambda=\lambda_1/t_c$ (`marco-separacion.md`, §10), cuando proceda.
- Explica el significado físico del resultado.
- Responde de forma explícita a **cada pregunta del enunciado**.
- Usa las frases de interpretación de `marco-problemas-tipo.md` (§16) cuando sean adecuadas, adaptadas al caso.
- Comenta rango de validez, limitaciones y posibles extensiones.

### Fase 11. Entrega final

- Revisión global del `.tex`: coherencia de notación, referencias cruzadas, numeración, completitud respecto a los apartados del enunciado.
- Compila y corrige errores o *warnings* relevantes.
- Presenta el archivo final y un resumen breve de su contenido.

## 7. Formato de cada punto de control

Al cerrar cada fase:

1. **Qué hemos hecho** (2 a 4 líneas).
2. **Resultado clave** (la ecuación, tabla o conclusión de la fase, en LaTeX).
3. **Fuente en el marco** (fichero y sección utilizados).
4. **Supuestos o decisiones tomadas** (lista corta).
5. **Pregunta de validación** (una sola, clara): "¿Estás de acuerdo con X?", "¿Prefieres A o B?".

Tras la confirmación, añade la fase al `solucion.tex`.

## 8. Redacción en LaTeX

### Construcción incremental

- Crea `solucion.tex` al terminar la Fase 0 con el esqueleto de la sección 9.
- Tras cada fase validada, **añade su sección**. No reescribas el archivo entero si basta con insertar la parte nueva.
- Si el usuario cambia algo ya validado, modifica solo lo afectado y revisa las secciones posteriores que dependan de ello.
- Si una fase se omite, deja constancia en una línea ("No procede adimensionalizar porque…").

### Convenciones

- Una `\section` por fase o apartado, con `\subsection` para pasos relevantes.
- Ecuaciones importantes en `equation` con `\label{eq:...}`; referencias con `\eqref`. Cálculos encadenados en `align` o `aligned`, **una transformación por línea**, con la justificación al lado o con `\intertext{}`.
- Entornos `hipotesis`, `definicion`, `observacion` y `resultado` (definidos en el preámbulo).
- Define en una tabla inicial los símbolos con sus unidades y **no cambies la notación** a mitad del documento.
- Cada paso lleva su justificación en texto ("por el teorema de la divergencia", "por ortogonalidad de las autofunciones", "por la condición de contorno en $x=0$").
- Incluye todos los pasos intermedios relevantes: un lector debe poder seguir la solución sin consultar nada más.
- Resalta el resultado final de cada apartado con `\boxed{}` o el entorno `resultado`.
- Evita fórmulas que desborden la página (usa `align`, `multline` o `gather`).
- LaTeX limpio: sin `$$...$$`, `\over` ni `eqnarray`; solo los paquetes necesarios.

### Compilación

- Si hay entorno de compilación, ejecuta `pdflatex` (o `latexmk`) tras cada ampliación significativa y revisa los errores.
- Si no es posible compilar, revisa a mano llaves, entornos cerrados, `\label` únicos y paquetes cargados.
- Entrega siempre el `.tex` y, si se pudo compilar, también el `.pdf`.

## 9. Plantilla base de `solucion.tex`

```latex
\documentclass[11pt,a4paper]{article}

\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage[spanish]{babel}
\usepackage{amsmath,amssymb,amsthm,mathtools}
\usepackage{siunitx}
\usepackage{graphicx}
\usepackage{booktabs}
\usepackage{tikz}
\usepackage[margin=2.5cm]{geometry}
\usepackage{hyperref}

% Entornos
\theoremstyle{definition}
\newtheorem{hipotesis}{Hipótesis}
\newtheorem{definicion}{Definición}
\theoremstyle{remark}
\newtheorem*{observacion}{Observación}
\theoremstyle{plain}
\newtheorem*{resultado}{Resultado}

% Atajos de notación (ajustar a la convención fijada en la Fase 1)
\newcommand{\dd}{\mathrm{d}}
\newcommand{\pd}[2]{\dfrac{\partial #1}{\partial #2}}
\newcommand{\pdd}[2]{\dfrac{\partial^2 #1}{\partial #2^2}}

\title{Título del ejercicio}
\author{Nombre del alumno}
\date{\today}

\begin{document}
\maketitle
\tableofcontents

\section{Enunciado y notación}
% Enunciado resumido, tabla de símbolos con unidades

\section{Hipótesis de modelado}
\section{Derivación de la EDP}
\section{Clasificación}
\section{Condiciones iniciales y de contorno}
\section{Adimensionalización y regímenes límite}
\section{Estado estacionario y homogeneización}
\section{Resolución}
\section{Verificación}
\section{Interpretación y conclusiones}

\end{document}
```

## 10. Reglas de rigor

- **Ningún paso sin justificar.** Si una igualdad no es trivial, se indica qué propiedad o teorema la sostiene.
- **Ningún resultado inventado.** No cites fórmulas "que recuerdas" si no puedes derivarlas o localizarlas en `references/`; si hay duda, di que hay que comprobarlo.
- **Coherencia de unidades** en cada ecuación del modelado.
- **Signos y convenios** verificados explícitamente (flujo entrante o saliente, sentido del eje, normal exterior).
- **Trazabilidad:** cada hipótesis, condición y método se puede rastrear hasta el enunciado o hasta una sección concreta de `references/`.
- **Errores propios:** si detectas un error en un paso ya validado, avisa, explica qué falló y corrígelo.
- **No se resuelve más de lo que se pide**, pero se mencionan brevemente al final las extensiones interesantes si el usuario quiere profundizar.

## 11. Casos especiales

- **Varios apartados:** trata cada apartado como un bloque que recorre las fases necesarias; no repitas las comunes (modelado, EDP) si ya están hechas.
- **Datos numéricos:** mantén la solución simbólica el mayor tiempo posible y sustituye al final, con cifras significativas y unidades.
- **El método del marco no encaja:** explica por qué, propón una alternativa y espera confirmación.
- **El usuario quiere ir más rápido:** puedes agrupar varias fases en un mismo punto de control, pero conserva todos los pasos en el `.tex`.
- **El usuario pide solo una parte** (por ejemplo, solo la adimensionalización): limita el trabajo a esa parte, carga solo las referencias necesarias y deja el resto como esqueleto.
- **Falta un fichero de `references/` o está vacío:** avisa al usuario y no inventes su contenido.

## 12. Lista de comprobación final

- [ ] `exercise.md` y `marco-problemas-tipo.md` leídos; resto de referencias cargadas según el tipo de ejercicio.
- [ ] Todos los apartados del enunciado respondidos explícitamente.
- [ ] Hipótesis numeradas y justificadas.
- [ ] EDP derivada con todos los pasos y clasificada.
- [ ] Condiciones iniciales y de contorno formuladas con la convención de signos del marco.
- [ ] Adimensionalización y regímenes límite tratados, o su omisión justificada.
- [ ] Estado estacionario / levantamiento aplicados cuando procedían.
- [ ] Método elegido con justificación y aplicado sin saltos, con cada resultado del marco citado por fichero y sección.
- [ ] Verificación documentada (sustitución, contorno, unidades, casos límite).
- [ ] Interpretación física redactada.
- [ ] Notación coherente y tabla de símbolos incluida.
- [ ] `solucion.tex` compila sin errores.
- [ ] El usuario ha validado cada fase.