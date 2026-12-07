## 1 Mapa teórico mínimo {#mapa-teuxf3rico-muxednimo}

### 1.1 Clasificación de las EDPs de segundo orden {#clasificaciuxf3n-de-las-edps-de-segundo-orden}

Para

$$A u_{xx}+B u_{xy}+C u_{yy}+D u_x+E u_y+F u=f,$$

se define

$$\Delta_c=B^2-4AC.$$

Donde:

  Condición      Tipo          Ejemplo
  -------------- ------------- ------------------------
  $\Delta_c<0$   elíptica      $\Delta u=0$
  $\Delta_c=0$   parabólica    $u_t-\alpha^2u_{xx}=f$
  $\Delta_c>0$   hiperbólica   $u_{tt}-c^2u_{xx}=f$

**Uso en exámen.** Elíptica: campo estacionario, datos en todo el
contorno. Parabólica: difusión, una condición inicial. Hiperbólica:
ondas, dos condiciones iniciales.

*Notas: Cap. 1.2--1.6.*

### 1.2 Condiciones de contorno

     Tipo                Condición              Significado
  ----------- -------------------------------- -------------
   Dirichlet               $u=g$                   valor
    Neumann           $\partial_n u=g$             flujo
     Robin     $\alpha\partial_n u+\beta u=g$      mixto

Convención de flujo de calor:

$$q=-k u_x.$$

En una dimensión:

$$\partial_n u=-u_x \quad (x=0), \qquad
\partial_n u=u_x \quad (x=L).$$

Enfriamiento Newton:

$$-k\partial_n u=h(u-u_\infty), \qquad
Bi=\frac{hL}{k}.$$

*Notas: Cap. 1.4--1.6, cap. 3.2, cap. 4.4.*

### 1.3 Terminología básica {#terminologuxeda-buxe1sica}

  ------------------------------------
        separación de variables
      valor propio/función propia
          estado estacionario
    condición de frontera homogénea
   condición de frontera no homogénea
            Serie de Fourier
            características
  ------------------------------------

## 2 Estrategia global del examen

La mayoría de los problemas de los exámenes siguen el patrón:

$$\begin{gathered}
\text{modelo físico}
\rightarrow \text{escalado}
\rightarrow \text{límites}\\
\rightarrow \text{estado estacionario}\\
\rightarrow \text{levantamiento}
\rightarrow \text{separación}
\rightarrow \text{modos}.
\end{gathered}$$

### 2.1 Orden de respuesta estándar {#orden-de-respuesta-estuxe1ndar}

1.  Identificar el tipo de ecuación: elíptica, parabólica, hiperbólica.

2.  Identificar variables físicas y condiciones de contorno.

3.  Elige escalas:

    $$x=L\hat{x}, \qquad t=t_c\hat{t}, \qquad
      u=u_{\mathrm{ref}}+U_c\hat{u}.$$

4.  Transformar las derivadas explícitamente.

5.  Sustituir en EDP y dividir por un coeficiente dominante.

6.  Nombra grupos adimensionales: $Pe$, $Bi$, $Nu$, $\delta$, etc.

7.  Interpretar regímenes límite.

8.  Si las condiciones de contorno no son homogéneas, establezcer

    $$u=v+w \qquad \text{o} \qquad u=u_s+w.$$

9.  Aplicar la separación solo al problema con condiciones de contorno
    homogéneas.

10. Resolver el problema de valores propios espaciales.

11. Ampliar los datos iniciales/fuente en funciones propias.

12. Utilice el primer modo para un comportamiento prolongado.

### 2.2 Frases genéricas útiles {#frases-genuxe9ricas-uxfatiles}

Para difusión:

$$u-u_s\sim C_1 e^{-\lambda_1 t}X_1(x)
\qquad (t\to\infty).$$

"El valor propio positivo más pequeño controla el comportamiento a largo
plazo".

Para números de Péclet grandes:

$$Pe\gg 1 \quad \Rightarrow \quad
\text{la advección domina en el interior del dominio.}$$

"La difusión puede seguir siendo importante cerca del contorno o en
capas delgadas".

Para la penetración del calor:

$$t_p\ll t_c
\quad \Rightarrow \quad
\text{el calor permanece cerca de la frontera},$$

$$\begin{gather*}
t_p \gg t_c \quad \Rightarrow \\
\text{la temperatura tiende a equilibrarse en todo el cuerpo}.
\end{gather*}$$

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
