## 13 Plantillas de ecuaciones de onda

### 13.1 Fórmula de D'Alembert en $\mathbb{R}$ {#fuxf3rmula-de-dalembert-en-mathbbr}

Para

$$u_{tt} - c^2 u_{xx} = 0, \qquad u(x,0) = f(x), \qquad u_t(x,0) = g(x),$$

$$u(x,t) = \frac{1}{2} \left[ f(x+ct) + f(x-ct) \right] + \frac{1}{2c} \int_{x-ct}^{x+ct} g(s) \, ds.$$

Interpretación:

$f$ se divide en dos ondas de media amplitud, viajando con velocidades
$\pm c$. el valor $u(x,t)$ depende sólo de los datos internos

$$[x - ct, \, x + ct].$$

*Notas: Cap. 4.3.*

### 13.2 Cuerda finita con extremos fijos

$$u_{tt} - c^2 u_{xx} = 0, \qquad u(0,t) = u(L,t) = 0.$$

Solución:

$$u = \sum_{n=1}^{\infty} \sin\frac{n\pi x}{L} \left[ A_n \cos\frac{n\pi c t}{L} + B_n \sin\frac{n\pi c t}{L} \right].$$

Desplazamiento inicial:

$$u(x,0) = f(x) \;\Rightarrow\; A_n = \frac{2}{L} \int_0^L f(x) \sin\frac{n\pi x}{L} \, dx.$$

Velocidad inicial:

$$u_t(x,0) = g(x).$$

Si

$$g = \sum G_n \sin\frac{n\pi x}{L},$$

entonces

$$B_n = \frac{L}{n\pi c} G_n,$$

dónde

$$G_n = \frac{2}{L} \int_0^L g(x) \sin\frac{n\pi x}{L} \, dx.$$

### 13.3 Cuerda semiinfinita con extremo fijo

Para $x > 0$, $u(0,t) = 0$: usar una extensión impar. La onda reflejada
cambia de signo.

Si $x \geq ct$:

$$u = \frac{1}{2} \left[ f(x+ct) + f(x-ct) \right] + \frac{1}{2c} \int_{x-ct}^{x+ct} g(s)\,ds.$$

Si $x < ct$:

$$u = \frac{1}{2} \left[ f(ct+x) - f(ct-x) \right] + \frac{1}{2c} \int_{ct-x}^{ct+x} g(s)\,ds.$$
