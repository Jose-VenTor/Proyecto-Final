[![Open in MATLAB Online](https://www.mathworks.com/images/responsive/global/open-in-matlab-online.svg)](https://matlab.mathworks.com/open/github/v1?repo=DrPaulValle/Practica1GD)

# Modelado Matemático de Sistemas Dinámicos No Lineales (Presa–Depredador de Lotka–Volterra y Modelo EPOC por Regresión Simbólica)

Repositorio académico de la asignatura **Modelado Matemático**, correspondiente a la **Maestría en Ciencias de la Ingeniería** del Tecnológico Nacional de México / Instituto Tecnológico de Tijuana. La práctica integra modelado mecanicista, regresión simbólica, análisis cualitativo de sistemas dinámicos no lineales, estimación de parámetros, simulación numérica y experimentación *in silico* en MATLAB y Simulink.

El repositorio abarca dos casos de estudio complementarios:
1. **Caso de estudio I (Modelo Mecanicista):** Sistema clásico presa–depredador de **Lotka–Volterra** aplicado a registros históricos de liebres (*snowshoe hares*) y linces (*lynx*) entre 1900 y 1920.
2. **Caso de estudio II (Regresión Simbólica):** Sistema autónomo de tres ecuaciones diferenciales ordinarias (EDO) identificado mediante programación genética (**Eureqa**) para describir la dinámica compartimental macroscópica de la **Enfermedad Pulmonar Obstructiva Crónica (EPOC)**.

**Docente:** Dr. Paul Antonio Valle Trujillo  
**Departamento:** Ingeniería Eléctrica y Electrónica  
**Institución:** Tecnológico Nacional de México / Instituto Tecnológico de Tijuana  
**Asignatura:** Modelado Matemático  
**Programa:** Maestría en Ciencias de la Ingeniería

---

<a id="contenido"></a>
## Contenido

1. [Resumen](#resumen)
2. [Objetivos](#objetivos)
3. [Fuente y preparación de los datos](#datos)
4. [Caso de Estudio I: Sistema Presa–Depredador de Lotka–Volterra](#modelo-lv)
5. [Caso de Estudio II: Modelo EPOC Identificado por Regresión Simbólica (Eureqa)](#modelo-epoc)
6. [Métodos numéricos](#metodos)
7. [Simulación con funciones ODE de MATLAB](#odes)
8. [Simulación en Simulink](#simulink)
9. [Flujo de trabajo computacional](#flujo)
10. [Actividades y secciones del cuaderno MATLAB](#actividades)
11. [Funciones auxiliares](#funciones)
12. [Estructura del repositorio](#estructura)
13. [Requisitos](#requisitos)
14. [Reproducibilidad](#reproducibilidad)
15. [Referencias](#referencias)

---

<a id="resumen"></a>
## Resumen

Esta práctica aborda problemas directos e inversos en sistemas dinámicos no lineales. En la primera parte, a partir de datos históricos digitalizados manualmente, se estiman los parámetros cinéticos del sistema de Lotka–Volterra mediante **regresión no lineal por mínimos cuadrados** con `fitnlm`, integrando numéricamente las ecuaciones mediante el **método de Heun** con paso fijo y comparando diversos solvers de MATLAB y Simulink (*stiff*, *nonstiff* y paso fijo).

En la segunda parte, se analiza e interpreta matemática y biológicamente un sistema de tres EDOs no lineales descubierto mediante regresión simbólica en **Eureqa** sobre series suavizadas y normalizadas (*Data Smooth & Normalize*) para la **EPOC**, evaluando la consistencia dimensional, invariancia del ortante no negativo, puntos de equilibrio, plausibilidad fisiológica y acoplamientos dinámicos entre el compartimento alveolar sano, el obstruido y el grado de obstrucción de la vía aérea.

**Palabras clave:** ecuaciones diferenciales ordinarias; estimación de parámetros; Lotka–Volterra; EPOC; regresión simbólica; Eureqa; MATLAB; métodos numéricos; sistemas dinámicos no lineales.

[Volver al contenido](#contenido)

---

<a id="objetivos"></a>
## Objetivos

### Objetivo general

Aplicar herramientas de modelado matemático mecanicista y basado en datos, análisis cualitativo de sistemas dinámicos y simulación computacional para estudiar sistemas biológicos no lineales en MATLAB y Simulink.

### Objetivos específicos

- Digitalizar, suavizar y normalizar series de tiempo experimentales y clínicas.
- Estimar los parámetros $\alpha$, $\beta$, $\delta$ y $\gamma$ del modelo Lotka–Volterra mediante regresión no lineal (`fitnlm`) y evaluar criterios de bondad de ajuste ($R^2$ ajustada, RSS, AICc).
- Resolver numéricamente sistemas de EDO mediante el método de Heun y comparar solvers de MATLAB (`ode78`, `ode89`) y Simulink.
- Calcular puntos de equilibrio y analizar su estabilidad local mediante la matriz Jacobiana y trayectorias en el plano de fase.
- Descomponer e interpretar física, matemática y biológicamente las ecuaciones y parámetros ($\rho_1, \dots, \rho_8$) de un modelo polinomial obtenido mediante regresión simbólica en Eureqa para la EPOC.

[Volver al contenido](#contenido)

---

<a id="datos"></a>
## Fuente y preparación de los datos

### 1. Datos históricos de Lotka–Volterra (`data.csv`)
Los datos corresponden a los registros históricos de liebres y linces mostrados en la Figura 1.1 de *Modeling Life: The Mathematics of Biological Systems*. Los valores fueron digitalizados manualmente mediante **GraphGrabber** y almacenados en `data.csv` (expresados originalmente en unidades de $10^4$). El cuaderno evalúa cuatro configuraciones de preprocesamiento:

| Configuración | Suavizado (Ventana Gaussiana 5) | Normalización ($\max$) |
|---|:---:|:---:|
| Datos crudos | No | No |
| Datos suavizados | Sí | No |
| Datos normalizados | No | Sí |
| Datos suavizados y normalizados | Sí | Sí |

![Datos históricos de las poblaciones de liebres y linces entre 1900 y 1920](data.png)

**Figura 1.** Datos históricos utilizados para construir las series de tiempo de las poblaciones de liebres y linces.

### 2. Series temporales de EPOC ($t \in [0, 26]$ años)
Para el modelo de EPOC en escala temporal de años ($t \in \text{años}$), las variables de estado $x(t)$, $y(t)$ y $z(t)$ se analizan a partir de los registros originales (*Data Raw*) y tras aplicar suavizado y normalización adimensional en el rango $[0, 1]$ (*Data Smooth & Normalize*) para su identificación en Eureqa:

* **Datos crudos (*Data Raw*):** Escalas originales con $x(t) \in [0, 4]$, $y(t) \in [0, 20]$ y $z(t) \in [0, 10]$.

![Data Raw](figuras/epoc_data_raw.pdf)

**Figura 2.** Series discretas originales sin procesar (*Data Raw*) del sistema respiratorio en $t \in [0, 26]$ años.

* **Datos suavizados y normalizados (*Data Smooth & Normalize*):** Conjunto final escalado al intervalo adimensional $[0, 1]$ utilizado para descubrir el sistema de EDO en Eureqa.

![Data Smooth & Normalize](figuras/epoc_data_smooth_normalize.pdf)

**Figura 3.** Series discretas suavizadas y normalizadas (*Data Smooth & Normalize*) empleadas en la identificación simbólica.

[Volver al contenido](#contenido)

---

<a id="modelo-lv"></a>
## Caso de Estudio I: Sistema Presa–Depredador de Lotka–Volterra

### Formulación matemática

$$
\frac{dx}{dt}=\alpha x-\beta xy, \qquad \frac{dy}{dt}=\delta xy-\gamma y,
$$

con $\alpha,\beta,\delta,\gamma>0$ y $x(0),y(0)\geq0$.

| Símbolo | Descripción |
|---|---|
| $x(t)$ | Población de liebres o presas |
| $y(t)$ | Población de linces o depredadores |
| $\alpha$ | Tasa de crecimiento de la población presa en ausencia de depredadores |
| $\beta$ | Intensidad del efecto de la interacción presa–depredador sobre las presas |
| $\delta$ | Contribución de la interacción con las presas al crecimiento de los depredadores |
| $\gamma$ | Tasa de mortalidad o emigración de los depredadores en ausencia de presas |

### Análisis matemático simplificado

- **Positividad e invariancia:** El dominio $\mathbb{R}_{+,0}^{2} = \{(x,y)\in\mathbb{R}^{2} \mid x\geq 0,\; y\geq 0\}$ es positivamente invariante dado que $\left.\dot{x}\right|_{x=0}=0$ y $\left.\dot{y}\right|_{y=0}=0$.
- **Puntos de equilibrio y estabilidad local:**
  1. **Origen $E_0=(0,0)$:** Matriz Jacobiana con valores propios $\lambda_1=\alpha>0$ y $\lambda_2=-\gamma<0$ (**punto silla inestable**).
  2. **Coexistencia $E_1=\left(\frac{\gamma}{\delta},\frac{\alpha}{\beta}\right)$:** Polinomio característico $\lambda^2+\alpha\gamma=0$ con valores propios puramente imaginarios $\lambda_{1,2}=\pm i\sqrt{\alpha\gamma}$ (**centro**, asociado con oscilaciones sostenidas alrededor de $E_1$).
- **Desnormalización de parámetros:** A partir de las variables normalizadas $x_n=x/x_{\max}$ y $y_n=y/y_{\max}$, los parámetros en escala original se recuperan mediante $\beta=\beta_n/y_{\max}$ y $\delta=\delta_n/x_{\max}$.

[Volver al contenido](#contenido)

---

<a id="modelo-epoc"></a>
## Caso de Estudio II: Modelo EPOC Identificado por Regresión Simbólica (Eureqa)

### Descripción del sistema biológico
La **enfermedad pulmonar obstructiva crónica (EPOC)** se modela mediante un enfoque compartimental macroscópico en escala temporal de años ($t$), donde las variables de estado adimensionales en $[0, 1]$ representan:
- **$x(t)$:** Volumen de aire normalizado en el compartimento alveolar sano (ventilación e intercambio gaseoso preservados).
- **$y(t)$:** Volumen de aire normalizado en el compartimento alveolar obstruido (atrapamiento aéreo y cierre prematuro de vías aéreas distales).
- **$z(t)$:** Grado de obstrucción dinámica de la vía aérea (índice macroscópico de resistencia al flujo y colapso espiratorio dinámico).

### Formulación matemática y parámetros estimados

El sistema autónomo de EDOs identificado mediante programación genética en **Eureqa** es:

$$
\begin{aligned}
\frac{dx}{dt} &= \rho_1 x + \rho_2 x y^2 z - \rho_3 x y - \rho_4 x^2 \\
\frac{dy}{dt} &= x y z - \rho_5 y - \rho_6 y z^2 \\
\frac{dz}{dt} &= \rho_7 z - \rho_8 x^2 z^2
\end{aligned}
$$

con condiciones iniciales:

$$
x(0) = 0.163721273950188, \qquad y(0) = 1, \qquad z(0) = 0.0741172346423109
$$

| Parámetro | Valor estimado | Nombre propuesto | Interpretación matemática y biológica | Unidades | Clasificación |
|---|:---:|---|---|---|:---:|
| $\rho_1$ | `0.4298` | Tasa intrínseca de recuperación alveolar | Coeficiente de crecimiento lineal de $x$; velocidad basal de reclutamiento alveolar funcional | $\text{año}^{-1}$ | Fenomenológica |
| $\rho_2$ | `0.1576` | Coeficiente de acoplamiento polinomial superior | Ponderación del término cruzado $xy^2z$; término de ajuste de curvatura | $\text{año}^{-1}$ | Fenomenológica |
| $\rho_3$ | `0.2384` | Coeficiente de interferencia mecánica | Interacción bilineal negativa $-xy$; pérdida de ventilación sana por compresión de alvéolos obstruidos | $\text{año}^{-1}$ | Mecanística |
| $\rho_4$ | `0.4287` | Coeficiente de autolimitación volumétrica | Término cuadrático logístico $-x^2$; restricción elástica de la caja torácica ($K_x = \rho_1/\rho_4 \approx 1.0026$) | $\text{año}^{-1}$ | Fenomenológica |
| $\rho_5$ | `0.0293` | Tasa basal de vaciamiento obstruido | Decaimiento exponencial $-y$; tasa lenta de aclaramiento o drenaje del atrapamiento aéreo | $\text{año}^{-1}$ | Mecanística |
| $\rho_6$ | `1.3603` | Coeficiente de amortiguación por obstrucción | Término $-yz^2$; amortiguación acelerada de $y$ bajo intervención terapéutica o exclusión no comunicante | $\text{año}^{-1}$ | Hipotética / Fenom. |
| $\rho_7$ | `0.1994` | Tasa intrínseca de progresión bronquial | Crecimiento lineal $+z$; velocidad basal de inflamación y remodelación bronquiolar | $\text{año}^{-1}$ | Mecanística |
| $\rho_8$ | `0.2571` | Coeficiente de estabilización parenquimatosa | Inhibición no lineal $-x^2z^2$; reducción del colapso dinámico por tracción radial del parénquima sano | $\text{año}^{-1}$ | Hipotética |

### Consistencia matemática y comportamiento cualitativo
- **Consistencia dimensional y no negatividad:** Todas las variables son adimensionales y todos los parámetros tienen unidades de $\text{año}^{-1}$. El ortante no negativo $\mathbb{R}_+^3$ es positivamente invariante ($\dot{x}|_{x=0}=0$, $\dot{y}|_{y=0}=0$, $\dot{z}|_{z=0}=0$).
- **Dinámica observada ($t \in [0, 26]$ años):** $x(t)$ sigue un crecimiento sigmoidal hasta $\approx 1.0$; $y(t)$ decae rápidamente hacia $0$ entre $t=8$ y $t=16$ años; y $z(t)$ alcanza un pico cercano a $1.0$ en $t=18$ años seguido de un leve descenso debido a la retroalimentación negativa estabilizadora $-\rho_8 x^2 z^2$ (isoclina nula $z^*(x) = \rho_7/(\rho_8 x^2)$).
- **Limitaciones estructurales:** A diferencia del modelo mecanicista de Lotka–Volterra, la regresión simbólica no garantiza conservación estricta de volumen ($x+y \neq \text{cte}$), incluye un coeficiente unitario implícito en $+xyz$ y requiere validación clínica independiente para distinguir recuperación terapéutica de pérdida parenquimatosa.

[Volver al contenido](#contenido)

---

<a id="metodos"></a>
## Métodos numéricos

### Regresión no lineal (`fitnlm`) y Método de Heun
Para la estimación de parámetros del sistema Lotka–Volterra se emplea `fitnlm` minimizando los residuos sobre el vector apilado `[xo; yo]`. En cada evaluación, el sistema se integra con el **método de Heun (Euler mejorado)** con paso fijo `dt = 1e-2`:

$$
\widetilde{\mathbf{X}}_{n+1} = \mathbf{X}_n + h\mathbf{F}(\mathbf{X}_n), \qquad \mathbf{X}_{n+1} = \mathbf{X}_n + \frac{h}{2}\left[\mathbf{F}(\mathbf{X}_n) + \mathbf{F}(\widetilde{\mathbf{X}}_{n+1})\right].
$$

[Volver al contenido](#contenido)

---

<a id="odes"></a>
## Simulación con funciones ODE de MATLAB

El cuaderno computacional implementa el campo vectorial `sysODE(V,par)` mediante funciones anónimas `@(t,V) sysODE(V,par)` para integrar en el intervalo `[0, 40]` (tanto con paso adaptativo como con arreglo predefinido `tspan = (0:1E-3:40)'`) utilizando solvers de alto orden:
- `ode78` (Runge–Kutta de orden 7-8)
- `ode89` (Runge–Kutta de orden 8-9)

[Volver al contenido](#contenido)

---

<a id="simulink"></a>
## Simulación en Simulink

El diagrama de bloques en `sistema.slx` recibe los parámetros mediante `set_param` y compara tres familias de algoritmos de integración:
- **Solvers *stiff*:** `ode15s`, `ode23s`, `ode23t`, `ode23tb` (incluyendo prueba con `MaxStep = '0.1'`).
- **Solvers *nonstiff*:** `ode45`, `ode23`, `ode113`.
- **Solvers de paso fijo:** `ode1` (Euler), `ode2` (Heun), `ode3` (Bogacki–Shampine), `ode4` (Runge–Kutta), `ode5` (Dormand–Prince).

[Volver al contenido](#contenido)

---

<a id="flujo"></a>
## Flujo de trabajo computacional

```mermaid
flowchart LR
    A[Datos Experimentales / Clínicos] --> B[Preprocesamiento: Crudos, Suavizado, Normalización]
    B --> C1[Problema Inverso Mecanicista: fitnlm + Heun]
    B --> C2[Regresión Simbólica: Eureqa]
    C1 --> D1[Parámetros alpha, beta, delta, gamma]
    C2 --> D2[Sistema EPOC y Parámetros rho_1...rho_8]
    D1 --> E[Simulación: Heun, ode78/89, Simulink]
    D2 --> F[Análisis Dimensional, Invariancia y Plausibilidad]
    E --> G[Soluciones Temporales, Plano de Fase y Estabilidad Local]
```

[Volver al contenido](#contenido)

---

<a id="actividades"></a>
## Actividades y secciones del cuaderno MATLAB

El cuaderno `Apellido_NoControl.mlx` (empaquetado internamente con `matlab/document.xml`, `matlab/output.xml` y los activos gráficos `media/image1.jpeg`, `media/image1.png`, `media/image2.png`) está estructurado en siete bloques:
1. **Información general:** Datos del estudiante, asignatura y docente.
2. **Datos experimentales y ajuste:** Análisis en datos crudos, suavizados, normalizados (con desnormalización de $\beta$ y $\delta$) y suavizados + normalizados.
3. **Soluciones y plano de fase:** Simulación con `LotkaVolterra` y graficación de $x(t)$, $y(t)$ y $y(x)$.
4. **Modelos de EDOs con Simulink:** Comparativa de solvers *stiff*, *nonstiff* y de paso fijo.
5. **Funciones anónimas:** Simulaciones de alta precisión con `ode78` y `ode89`.
6. **Estabilidad de los equilibrios:** Simulaciones alrededor de $E_0=(0,0)$ y perturbaciones en torno a $E_1=(\gamma/\delta, \alpha/\beta)$.
7. **Funciones auxiliares:** Implementación modular al final del cuaderno.

[Volver al contenido](#contenido)

---

<a id="funciones"></a>
## Funciones auxiliares

| Función | Propósito |
|---|---|
| `getdata` | Lee `data.csv`, reescala las poblaciones ($10^4$), ajusta el origen temporal y aplica suavizado/normalización |
| `plotsys` | Grafica las series temporales y exporta la figura en PDF vectorial |
| `fitmodel` | Resuelve el problema inverso con `fitnlm`, integra con Heun y calcula SE, MoE, CI95, $p$-valores, $R^2_{\text{adj}}$, RSS y AICc |
| `plotfitting` | Compara gráficamente los datos experimentales con el modelo ajustado |
| `LotkaVolterra` | Integra el sistema presa–depredador mediante el método de Heun (`dt = 1e-2`) |
| `plotphase` | Genera las gráficas temporales y el plano de fase exportando en PDF vectorial |
| `sysODE` | Define el campo vectorial $\dot{\mathbf{V}}$ para los solvers ODE de MATLAB |

[Volver al contenido](#contenido)

---

<a id="estructura"></a>
## Estructura del repositorio

```text
.
├── README.md                            # Documentación general del proyecto
├── Apellido_NoControl.mlx               # Cuaderno Live Script de MATLAB (document.xml, output.xml, media/)
├── analisis_epoc.tex                    # Documento LaTeX con el análisis matemático y biológico del sistema EPOC
├── data.csv                             # Series de tiempo históricas digitalizadas (liebres y linces)
├── data.png                             # Figura de referencia de los datos históricos
├── sistema.slx                          # Diagrama de bloques presa–depredador en Simulink
├── parameters.mat                       # Parámetros estimados a partir de los datos crudos
├── Valle05211261.tex                    # Desarrollo matemático de referencia
└── figuras/
    ├── epoc_data_raw.pdf                # Series discretas crudas de EPOC
    └── epoc_data_smooth_normalize.pdf   # Series suavizadas y normalizadas de EPOC
```

[Volver al contenido](#contenido)

---

<a id="requisitos"></a>
## Requisitos

- **MATLAB** (versión con soporte para `ode78` y `ode89`, R2021b o superior).
- **Statistics and Machine Learning Toolbox** (`fitnlm`, `coefCI`, `tinv`).
- **Simulink** (para la ejecución de `sistema.slx`).
- **Distribución LaTeX** (TeX Live / MiKTeX con paquetes `amsmath`, `booktabs`, `tabularx`, `geometry`, `hyperref`) para compilar `analisis_epoc.tex`.

[Volver al contenido](#contenido)

---

<a id="reproducibilidad"></a>
## Reproducibilidad

1. Colocar `data.csv`, `Apellido_NoControl.mlx` y `sistema.slx` en el directorio de trabajo de MATLAB.
2. Ejecutar secuencialmente las secciones del cuaderno Live Script comenzando por **Datos crudos** para generar `parameters.mat`.
3. Ejecutar las variantes de preprocesamiento, simulaciones en Simulink (`sistema.slx`), integración con `ode78`/`ode89` y el análisis de estabilidad de equilibrios, verificando la exportación de las figuras en formato PDF vectorial.
4. Compilar el archivo `analisis_epoc.tex` con `pdflatex` para generar el reporte técnico completo del sistema de EDOs identificado mediante Eureqa.

[Volver al contenido](#contenido)

---

<a id="referencias"></a>
## Referencias

1. P. A. Valle, *Syllabus para Biología de Sistemas y Gemelos Digitales*, Tecnológico Nacional de México / Instituto Tecnológico de Tijuana, Tijuana, B.C., México, 2026. Disponible en: https://biomath.xyz/course/
2. A. Garfinkel, J. Shevtsov y Y. Guo, *Modeling Life: The Mathematics of Biological Systems*. Springer International Publishing, 2017. https://doi.org/10.1007/978-3-319-59731-7
3. M. Schmidt y H. Lipson, «Distilling free-form natural laws from experimental data», *Science*, vol. 324, n.º 5923, pp. 81–85, 2009. https://doi.org/10.1126/science.1165893
4. K. S. Burrowes, T. Doel y C. Brightling, «Computational modeling of the obstructive lung diseases asthma and COPD», *Journal of Translational Medicine*, vol. 12, supl. 2, p. S5, 2014. https://doi.org/10.1186/1479-5876-12-S2-S5
5. S. Neelakantan *et al.*, «Computational lung modelling in respiratory medicine», *Journal of the Royal Society Interface*, vol. 19, n.º 191, p. 20220062, 2022. https://doi.org/10.1098/rsif.2022.0062
6. S. P. Bhatt *et al.*, «Discriminative accuracy of FEV1:FVC thresholds for COPD-related hospitalization and mortality», *JAMA*, vol. 321, n.º 24, pp. 2438–2447, 2019. https://doi.org/10.1001/jama.2019.7233
7. P. Sundaram y B. Subramaniam, «Systems engineering approach to modeling and analysis of chronic obstructive pulmonary disease (COPD)», *Frontiers in Physiology*, vol. 14, p. 1123456, 2023.
