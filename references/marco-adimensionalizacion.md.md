## 3 Adimensionalización {#adimensionalizaciuxf3n}

### 3.1 Escala lineal

Si

$$x=L\hat{x}, \qquad t=t_c\hat{t}, \qquad
T=T_0+\Delta T\,u.$$

Entonces

$$T_t=\frac{\Delta T}{t_c}u_{\hat{t}}, \qquad
T_x=\frac{\Delta T}{L}u_{\hat{x}}, \qquad
T_{xx}=\frac{\Delta T}{L^2}u_{\hat{x}\hat{x}}.$$

Ejemplo:

$$\rho c_p T_t-kT_{xx}=0.$$

Sustituyendo:

$$\rho c_p\frac{\Delta T}{t_c}u_{\hat{t}}
-k\frac{\Delta T}{L^2}u_{\hat{x}\hat{x}}=0.$$

Dividiendo por $\rho c_p\Delta T/t_c$:

$$u_{\hat{t}}-\frac{kt_c}{\rho c_pL^2}
u_{\hat{x}\hat{x}}=0.$$

Si

$$t_c=\frac{\rho c_pL^2}{k},$$

entonces

$$u_{\hat{t}}-u_{\hat{x}\hat{x}}=0.$$

Si el examen da un tiempo de pulso impuesto $t_p$:

$$\hat{t}=\frac{t}{t_p}, \qquad
\delta=\frac{kt_p}{\rho c_pL^2}=\frac{t_p}{t_c}.$$

### 3.2 Plantilla general de reglas de cadena

Si

$$r=r(x,y), \qquad s=s(x,y), \qquad u(x,y)=U(r,s),$$

entonces

$$u_x=U_r r_x+U_s s_x, \qquad
u_y=U_r r_y+U_s s_y.$$

$$u_{xx}
=U_{rr}r_x^2+2U_{rs}r_xs_x+U_{ss}s_x^2
+U_r r_{xx}+U_s s_{xx}.$$

$$u_{yy}
=U_{rr}r_y^2+2U_{rs}r_ys_y+U_{ss}s_y^2
+U_r r_{yy}+U_s s_{yy}.$$

$$u_{xy}
=U_{rr}r_xr_y+U_{rs}(r_xs_y+r_ys_x)
+U_{ss}s_xs_y+U_r r_{xy}+U_s s_{xy}.$$

*Notas: Cap. 1.3.*

### 3.3 Tiempos y números característicos {#tiempos-y-nuxfameros-caracteruxedsticos}

Calor/difusión:

$$t_c=\frac{L^2}{\alpha^2}=\frac{\rho c_pL^2}{k}.$$

Advección:

$$t_a=\frac{L}{v}.$$

Onda:

$$t_w=\frac{L}{c}.$$

Péclet:

$$Pe=\frac{vL}{\alpha^2}=\frac{\rho c_pvL}{k}.$$

Biot:

$$Bi=\frac{hL}{k}.$$

Número de transferencia de calor tipo Nusselt:

$$Nu=\frac{hL}{k}.$$

Interpretación típica:

$$Pe=\frac{\text{advección}}{\text{difusión}},
\qquad
Bi=\frac{\text{intercambio en superficie}}{\text{conducción interna}}.$$

- $t_c = L/v$ es el tiempo de residencia, el tiempo que tarda en
  recorrer L por advección.

- $\displaystyle \mathrm{Pe} =
          \frac{L^{2}\rho c_p / k}{L/v}
          = \frac{t_{\mathrm{difusión}}}{t_{\mathrm{advección}}}$
  compara la importancia relativa de la advección y la difusión térmica.
  Si $\mathrm{Pe} \gg 1$, la advección domina sobre la difusión, que
  puede quedar confinada a capas límite delgadas.

- $\displaystyle \mathrm{Nu} = \frac{hL}{k}
          = \frac{h}{k/L}$ compara la transferencia del calor por
  convección vs la transferencia de calor por conducción.
  $\mathrm{Nu} \gg 1$ la convección es predominante.