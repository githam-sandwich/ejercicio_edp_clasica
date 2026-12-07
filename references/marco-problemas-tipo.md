## 15 Plantillas de ejecicios de examen frecuentes

### 15.1 Ejercicio: "derivar la EDP adimensional"

Escribir:

$$x = L\hat{x}, \qquad t = t_c \hat{t}, \qquad u = u_0 + U_c \hat{u}.$$

Luego calcula explícitamente:

$$u_t = \frac{U_c}{t_c} \hat{u}_{\hat{t}}, \qquad u_x = \frac{U_c}{L} \hat{u}_{\hat{x}}, \qquad u_{xx} = \frac{U_c}{L^2} \hat{u}_{\hat{x}\hat{x}}.$$

Sustituir, dividir e identificar parámetros. Termina con una frase:

"Este parámetro compara $t_c$ con el tiempo de difusión/advección."

### 15.2 Ejercicio: "interpretar casos límite" {#ejercicio-interpretar-casos-luxedmite}

Utilice uno de estos:

- $\dfrac{t_p}{t_{\text{diff}}} \ll 1$: difusión demasiado lenta; capa
  límite / penetración poco profunda.

- $\dfrac{t_p}{t_{\text{diff}}} \gg 1$: difusión rápida; campo casi
  equilibrado.

- $Pe \gg 1$: la advección transporta el perfil; difusión débil en el
  seno del fluido.

- $Bi \ll 1$: conducción interna rápida en comparación con el
  intercambio en el contorno.

- $Bi \gg 1$: intercambio fuerte en el contorno; gradientes internos
  importantes.

### 15.3 Ejercicio: "encontrar el estado estacionario"

Establezca todas las derivadas de tiempo en cero:

$$u_t = 0 \quad \text{o} \quad u_{tt} = 0.$$

Resuelva la EDO resultante:

$$-\alpha^2 u_s'' = f(x)$$

o

$$u_s'' = 0.$$

Aplicar condiciones de contorno originales. Luego escribe:

$$u = u_s + w$$

si se solicita una solución transitoria.

### 15.4 Ejercicio: "resolver por separación" {#ejercicio-resolver-por-separaciuxf3n}

1.  Homogeneizar las condiciones de contorno si es necesario.

2.  Intenta $w = X(x)T(t)$.

3.  Obtener

$$-X'' = \lambda X.$$

1.  Utilice C.Contorno para encontrar $X_n, \lambda_n$.

2.  Resolver EDO temporal.

3.  Superponer modos.

4.  Proyectar los datos iniciales.

### 15.5 Ejercicio: "aproximación de primer modo" {#ejercicio-aproximaciuxf3n-de-primer-modo}

De

$$w = \sum c_n e^{-\lambda_n t} X_n,$$

escribir

$$w \simeq c_1 e^{-\lambda_1 t} X_1.$$

Si el tiempo dimensional está oculto:

$$e^{-\lambda_1 \hat{t}} = e^{-(\lambda_1 / t_c)\, t}.$$

Luego extraiga la longitud/tiempo físico si es necesario.

### 15.6 Ejercicio: "probar la conservación" {#ejercicio-probar-la-conservaciuxf3n}

Usar:

$$Q(t) = \int_\Omega u, \qquad Q'(t) = \int_\Omega u_t.$$

Reemplace por la EDP y use las condiciones de contorno. Si el flujo de
contorno se cancela:

$$Q'(t) = 0.$$

### 15.7 Ejercicio: "Laplace en un rectángulo" {#ejercicio-laplace-en-un-rectuxe1ngulo}

Si los cuatro lados son distintos de cero, divida:

$$u = u_1 + u_2.$$

Haga que cada subproblema tenga datos homogéneos en un par de lados
opuestos. Luego use series de senos en la dirección homogénea y
funciones hiperbólicas en la otra.

### 15.8 Ejercicio: "Laplace en un disco"

Utilice coordenadas polares:

$$\Delta u = u_{rr} + \frac{1}{r} u_r + \frac{1}{r^2} u_{\theta\theta}.$$

Ampliar los datos de contorno:

$$g(\theta) = \frac{a_0}{2} + \sum (a_n \cos n\theta + b_n \sin n\theta).$$

Solución interior:

$$u = \frac{a_0}{2} + \sum \left(\frac{r}{R}\right)^n (a_n \cos n\theta + b_n \sin n\theta).$$

### 15.9 Ejercicio: "difusión esférica" {#ejercicio-difusiuxf3n-esfuxe9rica}

Usar

$$w = ru.$$

Luego resuelve una ecuación de calor 1D para $w$. Convertir de nuevo:

$$u = \frac{w}{r}.$$

Regularidad en $r = 0$ elimina términos singulares.
