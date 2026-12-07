## 11 Plantillas de Laplace y Poisson

### 11.1 Rectángulo con un par homogéneo {#rectuxe1ngulo-con-un-par-homoguxe9neo}

Para

$$\Delta u=0,\qquad
0<x<a,\quad 0<y<b,$$

con

$$u(0,y)=u(a,y)=0,$$

escribir

$$u=\sum_{n=1}^{\infty}
\sin\frac{n\pi x}{a}
\left[
A_n\cosh\frac{n\pi y}{a}
+B_n\sinh\frac{n\pi y}{a}
\right].$$

Si

$$u(x,0)=g_1(x),\qquad
u(x,b)=g_2(x),$$

expandir

$$g_i(x)=\sum g_{i,n}\sin\frac{n\pi x}{a}.$$

Entonces

$$A_n=g_{1,n},$$

$$B_n=
\frac{g_{2,n}-g_{1,n}\cosh(n\pi b/a)}
{\sinh(n\pi b/a)}.$$

### 11.2 Rectángulo con cuatro lados distintos de cero {#rectuxe1ngulo-con-cuatro-lados-distintos-de-cero}

Dividir:

$$u = u^{(1)} + u^{(2)}.$$

Elegir $u^{(1)}$ distinto de cero sólo en los lados horizontales y cero
en los lados verticales; elegir $u^{(2)}$ distinto de cero sólo en los
lados verticales y cero en los lados horizontales. Esto evita intentar
separar un problema con todos los datos de contorno distintos de cero a
la vez.

*Notas: Cap. 2.7.*

### 11.3 Disco: interior Dirichlet

$$\Delta u = 0, \quad 0 < r < R, \quad u(R,\theta) = g(\theta).$$

Si

$$g = \frac{a_0}{2} + \sum_{n=1}^{\infty} (a_n \cos n\theta + b_n \sin n\theta),$$

entonces

$$u(r,\theta) = \frac{a_0}{2} + \sum_{n=1}^{\infty} \left(\frac{r}{R}\right)^n (a_n \cos n\theta + b_n \sin n\theta).$$

### 11.4 Disco: exterior acotado

Para $r > R$:

$$u(r,\theta) = \frac{a_0}{2} + \sum_{n=1}^{\infty} \left(\frac{R}{r}\right)^n (a_n \cos n\theta + b_n \sin n\theta).$$

Si además $u \to 0$ cuando $r \to \infty$, se exige

$$a_0 = 0.$$

### 11.5 Anillo

Para

$$R_2 < r < R_1,$$

usar

$$\begin{gather*}
u = C_0 + D_0 \ln r \\
+ \sum_{n=1}^{\infty} \Big[ r^n (A_n \cos n\theta + B_n \sin n\theta) \\
+ r^{-n} (\tilde{A}_n \cos n\theta + \tilde{B}_n \sin n\theta) \Big].
\end{gather*}$$

Los datos de contorno en $R_1$ y $R_2$ dan un sistema lineal
$2 \times 2$ para cada modo de Fourier.

### 11.6 Ecuación de Poisson {#ecuaciuxf3n-de-poisson}

Para

$$-\Delta u = f, \quad u|_{\partial D} = g,$$

dividir

$$u = v + w,$$

dónde

$$-\Delta v = f, \quad v|_{\partial D} = 0,$$

$$-\Delta w = 0, \quad w|_{\partial D} = g - v|_{\partial D}.$$

En rectángulos o discos, expandir ambos $u$ y $f$ en funciones propias.
La EDP se convierte en una familia de EDOs para coeficientes modales.

*Notas: Cap. 2.8--2.10.*

::: center

------------------------------------------------------------------------
:::

## 12 Laplacianos y trucos radiales

Cartesianas:

$$\Delta u = u_{xx} + u_{yy}, \qquad \Delta u = u_{xx} + u_{yy} + u_{zz}.$$

Polares:

$$\Delta u = u_{rr} + \frac{1}{r} u_r + \frac{1}{r^2} u_{\theta\theta}.$$

Cilíndricas:

$$\Delta u = u_{rr} + \frac{1}{r} u_r + \frac{1}{r^2} u_{\theta\theta} + u_{zz}.$$

Radial esféricas:

$$\Delta u = u_{rr} + \frac{2}{r} u_r.$$

Transformación útil:

$$u_{rr} + \frac{2}{r} u_r = \frac{1}{r} (ru)_{rr}.$$

Intercambiar

$$w = ru.$$

Entonces difusión esférica radial

$$u_t - \left( u_{rr} + \frac{2}{r} u_r \right) = 0$$

se convierte

$$w_t - w_{rr} = 0.$$

Funciones propias radiales regulares:

$$F(r) = \frac{\sin(ar)}{r}.$$

Ejemplo de Robin en $r = 1$:

$$-u_r(1) = Bi \, u(1)$$

a menudo da

$$\sin a - a \cos a = Bi \sin a.$$

La proyección utiliza peso esférico:

$$\langle f, g \rangle = \int_0^1 r^2 f(r) g(r) \, dr.$$

*Notas: Cap. 1.9, cap. 2.4, problemas radiales esféricos de estilo al
examen.*
