## 0 Clasificación de las EDPs de primer orden

### 0.1 Forma general y orden

Una EDP de **primer orden** para $u(x,y)$ es

$$F(x,y,u,u_x,u_y)=0 .$$

Se abrevia $p=u_x$, $q=u_y$, de modo que $F=F(x,y,u,p,q)$. El *orden* es
el de la derivada más alta que aparece: aquí, uno. En problemas
evolutivos $y$ se sustituye por $t$ (por ejemplo, $u_t+vu_x=0$).

**Diferencia clave con segundo orden.** En la clasificación de segundo
orden ($\Delta_c=B^2-4AC$) hay tres tipos. Una ecuación escalar de
primer orden *siempre* tiene curvas características reales, así que se
comporta como una ecuación *hiperbólica* (transporte de información a lo
largo de curvas). Por eso la clasificación relevante es por
*linealidad*.

### 0.2 Clasificación por linealidad

Sean $a,b,c,f$ funciones dadas.

::: center
:::

**Criterio práctico.**

- Lineal: $u$, $u_x$, $u_y$ aparecen solo a la primera potencia y
  multiplicadas por funciones de $(x,y)$.

- Semilineal: los coeficientes de $u_x,u_y$ dependen solo de $(x,y)$,
  pero el término de orden cero puede ser no lineal en $u$.

- Cuasilineal: es lineal en $(u_x,u_y)$, pero los coeficientes pueden
  depender de $u$.

- No lineal completa: $u_x$ o $u_y$ aparecen elevadas a una potencia
  distinta de 1, o dentro de funciones no lineales.

Se tiene la cadena de inclusiones
$$\text{lineal}\subset\text{semilineal}\subset\text{cuasilineal}\subset\text{general}.$$

**Ejemplos.**

::: center
:::

### 0.3 Otras etiquetas útiles

- **Homogénea**: $f\equiv0$ en el caso lineal. Las soluciones forman un
  espacio vectorial (principio de superposición, solo en el caso
  lineal).

- **Coeficientes constantes** frente a **variables**.

- **Forma de conservación**: $u_t+\partial_x\bigl(\phi(u)\bigr)=0$.
  Equivale a $u_t+\phi'(u)u_x=0$ (cuasilineal) mientras $u$ sea
  derivable. Burgers es $\phi(u)=u^2/2$.

### 0.4 Método de las características (caso cuasilineal)

Se resuelve $a\,u_x+b\,u_y=c$ con $a,b,c$ funciones de $(x,y,u)$.

**Interpretación geométrica.** La superficie solución $z=u(x,y)$ tiene
normal $(u_x,u_y,-1)$. La ecuación dice
$$(a,b,c)\cdot(u_x,u_y,-1)=a\,u_x+b\,u_y-c=0,$$ es decir, el campo
$(a,b,c)$ es *tangente* a la superficie en cada punto. La superficie
está formada por curvas integrales de ese campo.

**Deducción de las ecuaciones características.** Sea una curva
$(x(s),y(s))$ en el plano y $U(s)=u(x(s),y(s))$ el valor de la solución
sobre ella. Por la regla de la cadena,
$$\frac{dU}{ds}=u_x\frac{dx}{ds}+u_y\frac{dy}{ds}.$$ Si se elige la
curva con $\dfrac{dx}{ds}=a$, $\dfrac{dy}{ds}=b$, entonces
$$\frac{dU}{ds}=a\,u_x+b\,u_y=c .$$ La EDP se convierte en un sistema de
EDOs, las **ecuaciones características**:
$$\boxed{\;\frac{dx}{ds}=a(x,y,u),\quad
\frac{dy}{ds}=b(x,y,u),\quad
\frac{du}{ds}=c(x,y,u).\;}$$ Equivalentemente,
$\dfrac{dx}{a}=\dfrac{dy}{b}=\dfrac{du}{c}$. En el caso lineal y
semilineal las dos primeras ecuaciones no dependen de $u$ y se integran
primero.

**Problema de Cauchy.** Se da $u$ sobre una curva $\Gamma$:
$$x=x_0(\sigma),\quad y=y_0(\sigma),\quad u=u_0(\sigma).$$
Procedimiento:

1.  Resolver las EDOs características con $s=0$ en $\Gamma$: se obtiene
    $x(s,\sigma)$, $y(s,\sigma)$, $u(s,\sigma)$.

2.  Invertir $(s,\sigma)\mapsto(x,y)$ para obtener $s(x,y)$,
    $\sigma(x,y)$.

3.  Sustituir: $u(x,y)=u\bigl(s(x,y),\sigma(x,y)\bigr)$.

**Condición de transversalidad.** La inversión es posible (localmente)
si el jacobiano en $s=0$ no se anula:
$$J=\frac{\partial(x,y)}{\partial(s,\sigma)}\bigg|_{s=0}
=a\,y_0'(\sigma)-b\,x_0'(\sigma)\neq0 .$$ Esto significa que $\Gamma$ no
es tangente a las características. Si $J=0$ (curva característica), el
problema tiene solución solo si el dato es compatible con $du/ds=c$ y
entonces hay infinitas; si no es compatible, no hay solución.

### 0.5 Casos lineales y semilineales resueltos

**(i) Transporte, $u_t+vu_x=0$, $u(x,0)=f(x)$.** Características:
$\dfrac{dt}{ds}=1$, $\dfrac{dx}{ds}=v$, $\dfrac{du}{ds}=0$. Tomando
$t=s$: $$x=x_0+vt,\qquad u=\text{cte}=f(x_0).$$ Despejando $x_0=x-vt$:
$$u(x,t)=f(x-vt).$$ El perfil se traslada con velocidad $v$ sin
deformarse.

**(ii) Transporte con reacción, $u_t+vu_x=-\alpha(u-u_\infty)$,
$u(x,0)=f(x)$.** Sobre $x=x_0+vt$: $$\frac{du}{dt}=-\alpha(u-u_\infty)
\;\Rightarrow\;
u-u_\infty=(f(x_0)-u_\infty)e^{-\alpha t}.$$ Con $x_0=x-vt$:
$$u(x,t)=u_\infty+\bigl(f(x-vt)-u_\infty\bigr)e^{-\alpha t}.$$

**(iii) Problema con contorno, $c_t+Uc_x=-kc$ en $x>0$, $c(0,t)=c_{in}$,
$c(x,0)=0$.** Las características $x=x_0+Ut$ se dividen en dos familias.

- Las que nacen en $t=0$ ($x_0>0$): llegan al punto $(x,t)$ si $x>Ut$.
  Allí $c=0\cdot e^{-kt}=0$.

- Las que nacen en $x=0$ en el instante $t_0>0$: $x=U(t-t_0)$, con
  $c(0,t_0)=c_{in}$. Llegan a $(x,t)$ si $x<Ut$, con $t-t_0=x/U$ (tiempo
  de viaje). Como $\dfrac{dc}{dt}=-kc$, $$c(x,t)=c_{in}e^{-k\,x/U}.$$

Resultado: $$c(x,t)=
\begin{cases}
0, & x>Ut,\\[2pt]
c_{in}\,e^{-kx/U}, & x<Ut.
\end{cases}$$ Hay un *frente* (discontinuidad) que avanza con $x=Ut$. A
la salida $x=L$: $c(L,t)=0$ para $t<L/U$ y $c(L,t)=c_{in}e^{-kL/U}$ para
$t>L/U$.

**(iv) Coeficientes variables, $y\,u_x-x\,u_y=0$.**
$$\frac{dx}{ds}=y,\quad \frac{dy}{ds}=-x,\quad \frac{du}{ds}=0 .$$ De
$\dfrac{dx}{dy}=-\dfrac{y}{x}$ se obtiene $x\,dx+y\,dy=0$, es decir
$x^2+y^2=\text{cte}$: las características son circunferencias y $u$ es
constante sobre ellas. Solución general: $$u(x,y)=F(x^2+y^2),$$ con $F$
arbitraria. Si $u(x,0)=g(x)$ para $x>0$, entonces $F(x^2)=g(x)$, de
donde $F(r)=g(\sqrt r)$ y $$u(x,y)=g\bigl(\sqrt{x^2+y^2}\bigr).$$

**(v) Semilineal, $u_t+u_x=u^2$, $u(x,0)=u_0(x)$.** Sobre $x=x_0+t$:
$\dfrac{du}{dt}=u^2$, luego $-\dfrac1u=t-\dfrac1{u_0(x_0)}$ y
$$u(x,t)=\frac{u_0(x-t)}{1-t\,u_0(x-t)}.$$ Si $u_0>0$, la solución
*explota* en tiempo finito $t=1/u_0$. Aunque la ecuación sea semilineal,
la no linealidad del término de orden cero puede dar explosión.

### 0.6 Caso cuasilineal: Burgers y rotura de la onda

Para $u_t+uu_x=0$, $u(x,0)=f(x)$:
$$\frac{dt}{ds}=1,\quad \frac{dx}{ds}=u,\quad \frac{du}{ds}=0 .$$ Como
$u$ es constante en cada característica, estas son rectas:
$$u=f(x_0),\qquad x=x_0+f(x_0)\,t .$$ La solución es implícita:
$u(x,t)=f\bigl(x-u(x,t)\,t\bigr)$.

**Cuándo es válida.** Derivando $x=x_0+f(x_0)t$ respecto a $x$ a $t$
fijo: $$1=x_{0,x}\bigl(1+t\,f'(x_0)\bigr)
\;\Rightarrow\;
u_x=f'(x_0)\,x_{0,x}=\frac{f'(x_0)}{1+t\,f'(x_0)} .$$ Si $f'<0$ en algún
punto, el denominador se anula en
$$t^*=-\frac{1}{\min_{x_0}f'(x_0)}>0 ,$$ y $u_x\to\infty$: las
características se cruzan y la solución clásica deja de existir (se
forma un *choque*). Si $f'\ge0$ en todo $\mathbb R$, existe solución
clásica para todo $t>0$ (abanico de expansión).

**Contraste.** En el caso lineal las características son paralelas y
nunca se cruzan: no hay rotura. La rotura es un fenómeno propio de la no
linealidad cuasilineal (las características dependen de $u$).

### 0.7 Caso no lineal completo: método de Charpit

Sea $F(x,y,u,p,q)=0$ con $p=u_x$, $q=u_y$. Se buscan curvas
$(x(s),y(s))$ con $$\dot x=F_p,\qquad \dot y=F_q .$$ **Evolución de
$u$.** $\dot u=u_x\dot x+u_y\dot y=pF_p+qF_q$.

**Evolución de $p$.** Derivando $F=0$ respecto a $x$:
$$F_x+F_u\,p+F_p\,p_x+F_q\,q_x=0 .$$ Como $q_x=u_{yx}=u_{xy}=p_y$:
$$F_p\,p_x+F_q\,p_y=-F_x-pF_u .$$ El primer miembro es
$\dot p=p_x\dot x+p_y\dot y$ a lo largo de la curva. Luego
$\dot p=-F_x-pF_u$. Análogamente se obtiene $\dot q$. El sistema
completo es $$\boxed{\begin{aligned}
&\dot x=F_p,\quad \dot y=F_q,\quad \dot u=pF_p+qF_q,\\
&\dot p=-F_x-pF_u,\quad \dot q=-F_y-qF_u .
\end{aligned}}$$ Ahora hay cinco EDOs porque $p,q$ también son
incógnitas, y el dato inicial debe incluir $p_0,q_0$ compatibles con
$F=0$ y con la tira $u_0'=p_0x_0'+q_0y_0'$.

**Ejemplo (eikonal).** $F=p^2+q^2-1$, $u(x,0)=0$.
$$\dot x=2p,\quad \dot y=2q,\quad \dot u=2(p^2+q^2)=2,\quad \dot p=\dot q=0 .$$
Condiciones iniciales: $u_0'=0\Rightarrow p_0=0$, y
$p_0^2+q_0^2=1\Rightarrow q_0=\pm1$. Luego $p=0$, $q=\pm1$, $y=\pm2s$,
$u=2s=\pm y$: $$u(x,y)=\pm\,y,$$ y la solución no es única (dos ramas):
la ecuación no lineal admite varias soluciones con el mismo dato.

### 0.8 Sistemas de primer orden y relación con segundo orden

Un sistema lineal $\mathbf U_t+A\,\mathbf U_x=0$, con
$\mathbf U\in\mathbb R^m$, $A$ constante, se clasifica por los valores
propios de $A$:

- **Hiperbólico**: $A$ tiene valores propios reales y es diagonalizable
  (estrictamente hiperbólico si son distintos).

- **Elíptico**: valores propios complejos no reales.

Si $A=P\Lambda P^{-1}$ con $\Lambda=\mathrm{diag}(\lambda_i)$,
definiendo $\mathbf W=P^{-1}\mathbf U$:
$$\mathbf W_t+\Lambda\,\mathbf W_x=0
\;\Longleftrightarrow\;
\partial_tW_i+\lambda_i\,\partial_xW_i=0 ,$$ $m$ ecuaciones de
transporte desacopladas, con velocidades $\lambda_i$.

**La ecuación de ondas como sistema.** Para $u_{tt}-c^2u_{xx}=0$ se
toman $v=u_t$, $w=c\,u_x$:
$$v_t=c^2u_{xx}=c\,w_x,\qquad w_t=c\,u_{xt}=c\,v_x .$$ Con
$\mathbf U=(v,w)^T$:
$$\mathbf U_t+\begin{pmatrix}0&-c\\-c&0\end{pmatrix}\mathbf U_x=0 .$$
Valores propios: $\lambda^2=c^2$, $\lambda=\pm c$ (reales y distintos:
hiperbólico). Las variables características son
$$(v+w)_t-c\,(v+w)_x=0,\qquad (v-w)_t+c\,(v-w)_x=0 ,$$ es decir, una
onda que viaja con velocidad $-c$ y otra con $+c$. Es la descomposición
de d'Alembert.

**Ejemplo elíptico.** Cauchy--Riemann, $u_x-v_y=0$, $v_x+u_y=0$. Tomando
$x$ como variable evolutiva, $\mathbf U_x+B\,\mathbf U_y=0$ con
$B=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$, cuyos valores propios son
$\pm i$: elíptico.

### 0.9 Resumen y uso en examen

::: center
:::

**Receta.**

1.  Identificar el tipo (lineal, semilineal, cuasilineal, no lineal)
    mirando de qué dependen los coeficientes de $u_x,u_y$.

2.  Escribir $\dfrac{dx}{ds}=a$, $\dfrac{dy}{ds}=b$, $\dfrac{du}{ds}=c$.

3.  Integrar, imponer el dato en $\Gamma$ y comprobar la transversalidad
    $J\neq0$.

4.  Despejar las constantes de las características en función de
    $(x,y)$.

5.  En problemas con contorno, separar las regiones según de dónde nace
    la característica (dato inicial o contorno).

6.  Comprobar si hay rotura ($1+tf'=0$) o explosión.

**Frase de examen.** \<\<En el límite $Pe\gg1$ la ecuación se reduce a
una de primer orden; la información viaja a lo largo de las
características $dx/dt=v$ y la solución es el dato trasladado,
modificado por el término de reacción a lo largo de cada
característica\>\>.

