
## 5. Homogeneización de las condiciones de contorno. {#homogeneizaciuxf3n-de-las-condiciones-de-contorno.}

### 5.1 Principio fundamental

La separación de variables requiere directamente condiciones de contorno
homogéneas. Si no, se escribe $$u=v+w,$$ donde $v$ satisface los datos
no homogéneos de contorno. Entonces $w$ satisface condiciones de
contorno homogéneas.

### 5.2 Elevación de Dirichlet--Dirichlet {#elevaciuxf3n-de-dirichletdirichlet}

Si $$u(0,t)=p(t),\qquad u(L,t)=q(t),$$ elegir
$$v(x,t)=p(t)+\frac{x}{L}\bigl(q(t)-p(t)\bigr).$$

Entonces $$w=u-v,\qquad w(0,t)=w(L,t)=0.$$

Para calor: $$u_t-\alpha^2u_{xx}=f$$ se convierte
$$w_t-\alpha^2w_{xx}=f-v_t+\alpha^2v_{xx}.$$

Generalmente $v_{xx}=0$.

### 5.3 Descomposición en estado estacionario {#descomposiciuxf3n-en-estado-estacionario}

Si los datos son independientes del tiempo: $$u=u_s+w.$$

Encontrar $u_s$ de $$-\alpha^2u_s''=f_s,$$ con las condiciones de
contorno originales no homogéneas. Entonces $w$ generalmente satisface
C.Contorno homogéneos y decae con el tiempo.

### 5.4 Elevación con condición de Robin {#elevaciuxf3n-con-condiciuxf3n-de-robin}

Si $$u(0,t)=p(t),\qquad u_x(L,t)+h\,u(L,t)=q(t),$$ llevar
$$v(x,t)=A(t)+\frac{x}{L}\bigl(B(t)-A(t)\bigr).$$

Imponer $$A=p,\qquad \frac{B-A}{L}+hB=q.$$

De este modo $$B=\frac{p+Lq}{1+Lh}.$$

Entonces $$w=u-v$$ satisface $$w(0,t)=0,\qquad w_x(L,t)+h\,w(L,t)=0.$$

*Notas: Cap. 3.6--3.8.*

### 5.5 Elevación con condición de Neumann {#elevaciuxf3n-con-condiciuxf3n-de-neumann}

Si $$u_x(0,t)=A(t),\qquad u_x(L,t)=B(t),$$ una elección conveniente es
$$v(x,t)=A(t)x+\frac{B(t)-A(t)}{2L}x^2.$$

Entonces $$v_x(0,t)=A(t),\qquad v_x(L,t)=B(t).$$

## 6. Separación de variables {#separaciuxf3n-de-variables}

### 6.1 Ecuación del calor {#ecuaciuxf3n-del-calor}

Para $$u_t-\alpha^2u_{xx}=0,\qquad u=XT,$$
$$\frac{T'}{\alpha^2T}=\frac{X''}{X}=-\lambda.$$

Por lo tanto $$X''+\lambda X=0,\qquad T'+\alpha^2\lambda T=0.$$

Por eso $$T(t)=Ce^{-\alpha^2\lambda t}.$$

### 6.2 Ecuación de onda {#ecuaciuxf3n-de-onda}

Para $$u_{tt}-c^2u_{xx}=0,\qquad u=XT,$$
$$\frac{T''}{c^2T}=\frac{X''}{X}=-\lambda.$$

De este modo $$X''+\lambda X=0,\qquad T''+c^2\lambda T=0.$$

Si $\lambda=\mu^2$: $$T=A\cos(c\mu t)+B\sin(c\mu t).$$

### 6.3 Ecuación de Laplace en un rectángulo {#ecuaciuxf3n-de-laplace-en-un-rectuxe1ngulo}

Para $$u_{xx}+u_{yy}=0,\qquad u=XY,$$ elegir
$$X''+\lambda X=0,\qquad Y''-\lambda Y=0.$$

De este modo $$Y=Ae^{\sqrt{\lambda}\,y}+Be^{-\sqrt{\lambda}\,y},$$ o
$$Y=A\cosh(\sqrt{\lambda}\,y)+B\sinh(\sqrt{\lambda}\,y).$$

*Notas: Cap. 1.8, cap. 2.7, cap. 3.4--3.8, cap. 4.5.*

## 7. Funciones propias estándar en $(0,L)$ {#funciones-propias-estuxe1ndar-en-0l}

Resolver $$-X''=\lambda X.$$

Ejemplo de Robin:

$$X(0)=0,\qquad X'(L)+hX(L)=0.$$

Entonces $$X=\sin(\mu x),$$ y $$\mu\cos(\mu L)+h\sin(\mu L)=0.$$

De manera equivalente, $$\tan(\mu L)=-\frac{\mu}{h}.$$

**Importante.** Para Neumann--Neumann: $$X_0=1,\qquad \lambda_0=0.$$

El modo cero no decae.

## 8. Proyección y coeficientes de Fourier {#proyecciuxf3n-y-coeficientes-de-fourier}

### 8.1 Serie sinusoidal

Para problemas tipo Dirichlet:
$$f(x)=\sum_{n=1}^{\infty}b_n\sin\left(\frac{n\pi x}{L}\right),$$
$$b_n=\frac{2}{L}\int_0^L f(x)\sin\left(\frac{n\pi x}{L}\right)\,dx.$$

### 8.2 Serie coseno

Para problemas tipo Neumann:

$$f(x)=A_0+\sum_{n=1}^{\infty}A_n\cos\frac{n\pi x}{L},$$

$$A_0=\frac{1}{L}\int_0^L f(x)\,dx,$$

$$A_n=\frac{2}{L}\int_0^L f(x)\cos\frac{n\pi x}{L}\,dx.$$

### 8.3 Proyección general de funciones propias {#proyecciuxf3n-general-de-funciones-propias}

Si

$$f(x)=\sum_n c_n X_n(x),$$

entonces

$$c_n=\frac{\displaystyle\int_a^b f(x)X_n(x)\,dx}
{\displaystyle\int_a^b X_n^2(x)\,dx}.$$

Ejemplo de Robin:

$$X_n=\sin(\mu_n x),$$

$$c_n=
\frac{\displaystyle\int_0^L f(x)\sin(\mu_n x)\,dx}
{\displaystyle\int_0^L\sin^2(\mu_n x)\,dx}.$$

Usar

$$\int_0^L\sin^2(\mu x)\,dx
=
\frac{L}{2}-\frac{\sin(2\mu L)}{4\mu}.$$

### 8.4 Serie completa de Fourier en $(0,2\pi)$

$$f(\theta)=\frac{a_0}{2}
+\sum_{n=1}^{\infty}
\left(a_n\cos n\theta+b_n\sin n\theta\right).$$

$$a_0=\frac{1}{\pi}\int_0^{2\pi}f(\theta)\,d\theta,$$

$$a_n=\frac{1}{\pi}\int_0^{2\pi}f(\theta)\cos n\theta\,d\theta,$$

$$b_n=\frac{1}{\pi}\int_0^{2\pi}f(\theta)\sin n\theta\,d\theta.$$

## 9 Plantillas de solución de ecuaciones de calor {#plantillas-de-soluciuxf3n-de-ecuaciones-de-calor}

### 9.1 Problema de calor con condición de Dirichlet cero {#problema-de-calor-con-condiciuxf3n-de-dirichlet-cero}

$$u_t-\alpha^2u_{xx}=0,\qquad
u(0,t)=u(L,t)=0,\qquad
u(x,0)=g(x).$$

Solución:

$$u(x,t)=\sum_{n=1}^{\infty}
b_n e^{-\alpha^2(n\pi/L)^2t}
\sin\frac{n\pi x}{L}.$$

Coeficientes:

$$b_n=\frac{2}{L}\int_0^L
g(s)\sin\frac{n\pi s}{L}\,ds.$$

A largo plazo:

$$u\sim b_1e^{-\alpha^2(\pi/L)^2t}\sin\frac{\pi x}{L}.$$

### 9.2 Problema de calor con condición de Neumann cero {#problema-de-calor-con-condiciuxf3n-de-neumann-cero}

$$u_t-\alpha^2u_{xx}=0,\qquad
u_x(0,t)=u_x(L,t)=0.$$

$$u=A_0+\sum_{n=1}^{\infty}
A_ne^{-\alpha^2(n\pi/L)^2t}
\cos\frac{n\pi x}{L}.$$

$$A_0=\frac{1}{L}\int_0^L g(x)\,dx.$$

Por lo tanto

$$\lim_{t\to\infty}u(x,t)=A_0.$$

### 9.3 Problema de calor con fuente

$$u_t-\alpha^2u_{xx}=f(x,t),\qquad
u(0,t)=u(L,t)=0.$$

Si

$$u=\sum u_n(t)\sin\frac{n\pi x}{L},
\qquad
f=\sum f_n(t)\sin\frac{n\pi x}{L}.$$

Entonces

$$u_n'+\alpha^2(n\pi/L)^2u_n=f_n(t).$$

Si $u_n(0)=g_n$:

$$u_n(t)=g_ne^{-\lambda_nt}
+\int_0^t f_n(s)e^{-\lambda_n(t-s)}\,ds,$$

dónde

$$\lambda_n=\alpha^2\left(\frac{n\pi}{L}\right)^2.$$

### 9.4 Pérdida de calor lateral {#puxe9rdida-de-calor-lateral}

$$u_t-\alpha^2u_{xx}=-\beta u.$$

O separar directamente:

$$u=\sum b_ne^{\displaystyle-[\alpha^2(n\pi/L)^2+\beta]t}X_n,$$

o usar

$$u=e^{-\beta t}w,\qquad
w_t-\alpha^2w_{xx}=0.$$

### 9.5 Reacción a nivel externo {#reacciuxf3n-a-nivel-externo}

$$u_t-\alpha^2u_{xx}=-\beta(u-u_0).$$

Fijar

$$z=u-u_0.$$

Entonces

$$z_t-\alpha^2z_{xx}=-\beta z.$$

### 9.6 Difusión-convección {#difusiuxf3n-convecciuxf3n}

$$u_t-\alpha^2u_{xx}=-\nu u_x
\quad\Longleftrightarrow\quad
u_t+\nu u_x-\alpha^2u_{xx}=0.$$

Para $Pe\gg1$:

$$u_t+\nu u_x\simeq0.$$

Características:

$$\frac{dx}{dt}=\nu,\qquad
\frac{du}{dt}=0.$$

Con reacción:

$$u_t+\nu u_x=-\alpha(u-u_\infty),$$

a lo largo de $x=x_0+\nu t$:

$$u=u_\infty+(u(0)-u_\infty)e^{-\alpha t}.$$
