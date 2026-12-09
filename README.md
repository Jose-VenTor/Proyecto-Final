[![Open in MATLAB Online](https://www.mathworks.com/images/responsive/global/open-in-matlab-online.svg)](https://matlab.mathworks.com/open/github/v1?repo=Jose-VenTor/Proyecto-Final)

# Proyecto Académico — Modelado matemático e identificación simbólica de la EPOC

Repositorio académico de la asignatura **Modelado Matemático**, correspondiente a la **Maestría en Ciencias de la Ingeniería** del Tecnológico Nacional de México / Instituto Tecnológico de Tijuana. La práctica integra modelado compartimental, regresión simbólica mediante Eureqa, análisis cualitativo de sistemas dinámicos no lineales, análisis de consistencia dimensional y simulación numérica *in silico* en MATLAB.

El caso de estudio analiza un sistema autónomo de tres ecuaciones diferenciales ordinarias (EDO) para describir la evolución longitudinal (en años) de la **enfermedad pulmonar obstructiva crónica (EPOC)** a partir de series de tiempo normalizadas y suavizadas.

**Autor:** Venegas [Nombre(s) Completo(s)] (`Venegas_[Nombre]_[NoControl].mlx`)  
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
3. [Descripción biológica y preparación de los datos](#datos)
4. [Modelo matemático](#modelo)
5. [Análisis matemático y plausibilidad](#analisis)
6. [Identificación y estimación de parámetros](#estimacion)
7. [Métodos numéricos y simulación](#metodos)
8. [Relación cualitativa entre el modelo y los datos](#relacion)
9. [Flujo de trabajo computacional](#flujo)
10. [Actividades y secciones del cuaderno MATLAB](#actividades)
11. [Estructura del repositorio](#estructura)
12. [Requisitos](#requisitos)
13. [Reproducibilidad](#reproducibilidad)
14. [Limitaciones y conclusiones](#limitaciones)
15. [Referencias](#referencias)

---

<a id="resumen"></a>
## Resumen

Este proyecto aborda el problema inverso de identificación y análisis de un sistema dinámico no lineal para la **enfermedad pulmonar obstructiva crónica (EPOC)**. A partir de series de tiempo longitudinales suavizadas y normalizadas en un horizonte de $t \in [0, 26]$ años, el modelo fue identificado mediante **regresión simbólica** en el software *Eureqa* (programación genética), obteniendo un sistema acoplado de tres EDO con ocho parámetros estimados ($\rho_1, \dots, \rho_8$).

Posteriormente, en el cuaderno computacional **`Venegas_[Nombre]_[NoControl].mlx`**, se realiza la integración numérica del sistema, se evalúa la consistencia dimensional y de signos, se demuestra la invariancia positiva del ortante $\mathbb{R}_{+,0}^3$ y se contrasta la interpretación mecanística frente a la fenomenológica de cada término con las trayectorias temporales observadas.

**Palabras clave:** ecuaciones diferenciales ordinarias; EPOC; identificación de sistemas; MATLAB; modelado compartimental; regresión simbólica; sistemas dinámicos no lineales.

[Volver al contenido](#contenido)

---

<a id="objetivos"></a>
## Objetivos

### Objetivo general

Aplicar herramientas de modelado matemático, regresión simbólica, análisis cualitativo de sistemas dinámicos y simulación computacional en MATLAB para interpretar y validar un modelo compartimental de la enfermedad pulmonar obstructiva crónica (EPOC).

### Objetivos específicos

- Describir fisiopatológicamente las variables de estado del sistema respiratorio compartimental.
- Analizar la estructura algebraica del sistema de EDO identificado mediante regresión simbólica.
- Clasificar los términos de las ecuaciones según su naturaleza mecanística, fenomenológica o hipotética.
- Verificar la consistencia dimensional, de signos y la no negatividad (invariancia positiva) de las soluciones.
- Resolver numéricamente el sistema de EDO en MATLAB (**`Venegas_[Nombre]_[NoControl].mlx`**) a partir de las condiciones iniciales experimentales.
- Contrastar cualitativamente las trayectorias simuladas con las series de tiempo suavizadas y normalizadas.
- Evaluar las limitaciones de identificabilidad estructural y plausibilidad biológica del modelo.

[Volver al contenido](#contenido)

---

<a id="datos"></a>
## Descripción biológica y preparación de los datos

La **EPOC** es una patología respiratoria heterogénea y progresiva caracterizada por una limitación persistente del flujo aéreo debida a anomalías en las vías respiratorias (bronquitis crónica y remodelación bronquiolar) y/o en los alvéolos (enfisema).

Los registros originales (*Data Raw*) expresan las magnitudes de cada variable en sus escalas de medición originales ($x(t) \in [0, 4]$, $y(t) \in [0, 20]$ y $z(t) \in [0, 10]$) a lo largo de $t \in [0, 26]$ años.

**Figura 1.** Series de tiempo originales (*Data Raw*) de $x(t)$, $y(t)$ y $z(t)$ en el horizonte $t \in [0, 26]$ años previas al preprocesamiento.

Para la identificación del modelo en *Eureqa*, las series fueron preprocesadas mediante suavizado y normalización respecto a su valor máximo (*Data Smooth & Normalize*), acotando las variables al rango adimensional $[0, 1]$.

**Figura 2.** Series de tiempo preprocesadas (*Data Smooth & Normalize*) empleadas para la estimación de parámetros mediante regresión simbólica.

| Variable | Descripción fisiológica | Rango crudo | Rango normalizado |
|---|---|---:|---:|
| $x(t)$ | **Volumen de aire en el compartimento alveolar sano:** fracción de capacidad alveolar funcional con ventilación e intercambio gaseoso preservados. | $[0, 4]$ | $[0, 1]$ |
| $y(t)$ | **Volumen de aire en el compartimento alveolar obstruido:** fracción de volumen alveolar sujeto a atrapamiento aéreo o exclusión funcional por cierre distal. | $[0, 20]$ | $[0, 1]$ |
| $z(t)$ | **Grado de obstrucción dinámica de la vía aérea:** índice macroscópico adimensional de resistencia al flujo y colapso espiratorio dinámico. | $[0, 10]$ | $[0, 1]$ |

[Volver al contenido](#contenido)

---

<a id="modelo"></a>
## Modelo matemático

Conservando la estructura exacta obtenida mediante regresión simbólica en *Eureqa*, el sistema autónomo de ecuaciones diferenciales ordinarias no lineales es:

$$
\frac{dx}{dt} = \rho_1 x + \rho_2 x y^2 z - \rho_3 x y - \rho_4 x^2,
$$

$$
\frac{dy}{dt} = x y z - \rho_5 y - \rho_6 y z^2,
$$

$$
\frac{dz}{dt} = \rho_7 z - \rho_8 x^2 z^2,
$$

sujeto a las condiciones iniciales experimentales normalizadas:

$$
x(0) = 0.163721273950188, \qquad y(0) = 1, \qquad z(0) = 0.0741172346423109.
$$

En forma vectorial,

$$
\dot{\mathbf{X}} = \mathbf{F}(\mathbf{X}; \boldsymbol{\rho}), \qquad \mathbf{X} = \begin{bmatrix} x & y & z \end{bmatrix}^{T}, \qquad \boldsymbol{\rho} = \begin{bmatrix} \rho_1 & \rho_2 & \rho_3 & \rho_4 & \rho_5 & \rho_6 & \rho_7 & \rho_8 \end{bmatrix}^{T}.
$$

### Interpretación estructural de las ecuaciones

- **Compartimento alveolar sano ($\dot{x}$):** El núcleo $\rho_1 x - \rho_4 x^2$ representa un crecimiento logístico acotado fenomenológico hacia $K_x = \rho_1/\rho_4 \approx 1.0026$; $-\rho_3 xy$ modela mecanísticamente la pérdida de ventilación sana por compresión de regiones obstruidas, mientras que $+\rho_2 x y^2 z$ actúa como un término fenomenológico de ajuste de curvatura.
- **Compartimento alveolar obstruido ($\dot{y}$):** El término $-\rho_5 y$ representa el vaciamiento basal lento; $-\rho_6 y z^2$ introduce una amortiguación acelerada (hipotética/fenomenológica) del aire atrapado comunicante, y $+xyz$ actúa como acoplamiento transitorio.
- **Obstrucción dinámica de la vía aérea ($\dot{z}$):** El término $+\rho_7 z$ describe la progresión intrínseca de la inflamación y remodelación bronquial, contrarrestada por $-\rho_8 x^2 z^2$, que modela hipotéticamente la estabilización por tracción radial elástica del parénquima sano (interdependencia parenquimatosa).

[Volver al contenido](#contenido)

---

<a id="analisis"></a>
## Análisis matemático y plausibilidad

### 1. Positividad e invariancia

El significado fisiológico requiere soluciones no negativas. Al evaluar el campo vectorial sobre los planos frontera del ortante no negativo:

$$
\left.\frac{dx}{dt}\right|_{x=0} = 0, \qquad \left.\frac{dy}{dt}\right|_{y=0} = 0, \qquad \left.\frac{dz}{dt}\right|_{z=0} = 0.
$$

Por unicidad de soluciones de sistemas polinomiales suaves, el dominio

```math
\mathbb{R}_{+,0}^{3} = \left\{ (x,y,z) \in \mathbb{R}^{3} \;\middle|\; x \geq 0,\; y \geq 0,\; z \geq 0 \right\}
```

es **positivamente invariante**. Toda trayectoria que inicie en $\mathbb{R}_{+}^3$ permanece no negativa para todo $t \geq 0$.

### 2. Consistencia dimensional y de signos

- **Consistencia dimensional:** Dado que $x, y, z$ son variables adimensionales ($[1]$) y el tiempo $t$ se mide en años, las derivadas temporales tienen unidades de $\text{año}^{-1}$. Al ser cada monomio $x^a y^b z^c$ adimensional, todos los parámetros $\rho_i$ poseen unidades homogéneas de $\text{año}^{-1}$, garantizando la consistencia dimensional del sistema.
- **Inconsistencias estructurales detectadas:** Los términos de intercambio entre $x$ e $y$ no son simétricos, por lo que no se conserva el volumen total ($x(t) + y(t) \neq \text{cte}$). Asimismo, el término $xyz$ en $dy/dt$ presenta un coeficiente unitario implícito derivado de la normalización previa a la regresión simbólica.

[Volver al contenido](#contenido)

---

<a id="estimacion"></a>
## Identificación y estimación de parámetros

Los parámetros del sistema fueron identificados en *Eureqa* sobre las series suavizadas y normalizadas. Todos los parámetros resultaron estrictamente positivos ($\rho_i > 0$):

| Parámetro | Valor estimado | Nombre propuesto | Unidades | Clasificación |
|---:|---:|---|---|---|
| $\rho_1$ | `0.429841102017755` | Tasa intrínseca de recuperación alveolar | $\text{año}^{-1}$ | Fenomenológica |
| $\rho_2$ | `0.157620352957653` | Coeficiente de acoplamiento polinomial superior | $\text{año}^{-1}$ | Fenomenológica |
| $\rho_3$ | `0.238370158405180` | Coeficiente de interferencia mecánica | $\text{año}^{-1}$ | Mecanística |
| $\rho_4$ | `0.428710980717650` | Coeficiente de autolimitación volumétrica | $\text{año}^{-1}$ | Fenomenológica |
| $\rho_5$ | `0.0292845128403151` | Tasa basal de vaciamiento obstruido | $\text{año}^{-1}$ | Mecanística |
| $\rho_6$ | `1.36031488213020` | Coeficiente de amortiguación por obstrucción | $\text{año}^{-1}$ | Hipotética / Fenomenológica |
| $\rho_7$ | `0.199424502932002` | Tasa intrínseca de progresión bronquial | $\text{año}^{-1}$ | Mecanística |
| $\rho_8$ | `0.257093778478986` | Coeficiente de estabilización parenquimatosa | $\text{año}^{-1}$ | Hipotética |

[Volver al contenido](#contenido)

---

<a id="metodos"></a>
## Métodos numéricos y simulación

En el cuaderno **`Venegas_[Nombre]_[NoControl].mlx`** se implementa la solución numérica del sistema de EDO utilizando los solvers de MATLAB mediante una función vectorial que recibe el vector de estados $\mathbf{X} = [x, y, z]^T$ y el vector de parámetros $\boldsymbol{\rho}$:

```matlab
function dX = modeloEPOC(~, X, rho)
    x = X(1);
    y = X(2);
    z = X(3);

    dX = zeros(3,1);
    dX(1) = rho(1)*x + rho(2)*x*(y^2)*z - rho(3)*x*y - rho(4)*(x^2);
    dX(2) = x*y*z - rho(5)*y - rho(6)*y*(z^2);
    dX(3) = rho(7)*z - rho(8)*(x^2)*(z^2);
end
```

La simulación se ejecuta en el intervalo $t \in [0, 26]$ años partiendo de las condiciones iniciales identificadas:

```matlab
rho = [0.429841102017755, 0.157620352957653, 0.238370158405180, ...
       0.428710980717650, 0.0292845128403151, 1.36031488213020, ...
       0.199424502932002, 0.257093778478986];

X0 = [0.163721273950188; 1; 0.0741172346423109];
tspan = [0 26];

[t, X] = ode45(@(t, X) modeloEPOC(t, X, rho), tspan, X0);
```

[Volver al contenido](#contenido)

---

<a id="relacion"></a>
## Relación cualitativa entre el modelo y los datos

La comparación entre el campo vectorial identificado y las series discretas (*Data Smooth & Normalize*, $t \in [0, 26]$ años) muestra tres dinámicas acopladas:

1. **Crecimiento sigmoidal de $x(t)$:** Parte de $0.164$, presenta inflexión entre $t \in [10, 14]$ años y se estabiliza asintóticamente cerca de $1.0$ para $t \geq 22$ años, gobernado por la logística $\rho_1 x - \rho_4 x^2$ cuando $y(t) \to 0$.
2. **Decaimiento acelerado de $y(t)$:** Inicia en $1.0$, desciende lentamente hasta $t \approx 8$ años y cae abruptamente entre $t = 8$ y $t = 16$ años hacia $0$, impulsado por el término no lineal $-\rho_6 y z^2$ conforme $z(t)$ supera $0.3$.
3. **Sobreimpulso y estabilización de $z(t)$:** Inicia en $0.074$, crece hasta alcanzar un máximo local cercano a $1.0$ en $t \approx 18$ años y desciende levemente hacia $\approx 0.85$ en $t = 26$ años al cruzar la isoclina nula $z^*(x) = \rho_7 / (\rho_8 x^2)$.

[Volver al contenido](#contenido)

---

<a id="flujo"></a>
## Flujo de trabajo computacional

```mermaid
flowchart LR
    A[Series de tiempo EPOC: data_raw.png] --> B[Preprocesamiento: data_smooth_normalize.png]
    B --> C[Regresión simbólica en Eureqa]
    C --> D[Sistema de 3 EDO y parámetros rho_1..rho_8]
    D --> E[Análisis dimensional e invariancia positiva]
    D --> F[Cuaderno Venegas_Nombre_NoControl.mlx]
    F --> G[Integración numérica ODE]
    G --> H[Gráficas temporales y comparación con datos]
    E --> I[Reporte técnico en LaTeX main.tex]
    H --> I
```

[Volver al contenido](#contenido)

---

<a id="actividades"></a>
## Actividades y secciones del cuaderno MATLAB (`Venegas_[Nombre]_[NoControl].mlx`)

El archivo **`Venegas_[Nombre]_[NoControl].mlx`** constituye el cuaderno computacional principal de la práctica y desarrolla las siguientes etapas:

1. **Información general:** Identificación del estudiante, número de control, asignatura y docente.
2. **Definición de datos experimentales y condiciones iniciales:** Carga y visualización de las series crudas (*Data Raw*) y normalizadas (*Data Smooth & Normalize*) de $x(t)$, $y(t)$ y $z(t)$ en el intervalo $t \in [0, 26]$ años.
3. **Implementación del modelo simbólico:** Definición de los parámetros $\rho_1, \dots, \rho_8$ y del sistema autónomo de ecuaciones diferenciales.
4. **Simulación numérica de las trayectorias:** Resolución mediante solvers ODE de MATLAB y comparación gráfica entre las curvas continuas del modelo y los datos discretos suavizados/normalizados.
5. **Análisis de comportamiento asintótico y espacio de fases:** Evaluación de la estabilidad de las trayectorias y exportación de figuras vectoriales.

[Volver al contenido](#contenido)

---

<a id="estructura"></a>
## Estructura del repositorio

```text
.
├── README.md                          # Documentación general del repositorio
├── Venegas_[Nombre]_[NoControl].mlx   # Cuaderno computacional principal en MATLAB
├── main.tex                           # Documento fuente en LaTeX con el análisis matemático y biológico
├── main.pdf                           # Reporte académico compilado
├── data_raw.png                       # Gráfica de las series de tiempo crudas (Data Raw)
├── data_smooth_normalize.png          # Gráfica de las series suavizadas y normalizadas
└── *.pdf                              # Figuras vectoriales generadas por MATLAB
```

[Volver al contenido](#contenido)

---

<a id="requisitos"></a>
## Requisitos

Para ejecutar el cuaderno computacional y compilar el documento técnico se requiere:

- **MATLAB** (con soporte para Live Scripts `.mlx` y solvers estándar `ode45`/`ode78`).
- **Distribución TeX / LaTeX** (TeX Live, MiKTeX u Overleaf) con paquetes `amsmath`, `amssymb`, `booktabs`, `tabularx` y `babel`.

[Volver al contenido](#contenido)

---

<a id="reproducibilidad"></a>
## Reproducibilidad

1. Abrir **`Venegas_[Nombre]_[NoControl].mlx`** en MATLAB o MATLAB Online.
2. Ejecutar todas las secciones del cuaderno de forma secuencial para verificar la integración numérica del sistema de EDO y generar las gráficas comparativas de $x(t)$, $y(t)$ y $z(t)$.
3. Compilar `main.tex` utilizando `pdflatex` para generar el informe completo con el análisis dimensional, tabla de parámetros y discusión fisiopatológica.

[Volver al contenido](#contenido)

---

<a id="limitaciones"></a>
## Limitaciones y conclusiones

- **No unicidad estructural (identificabilidad):** La regresión simbólica mediante programación genética puede generar múltiples expresiones polinomiales con ajuste numérico similar sobre datos suavizados, sin garantizar unicidad mecanística.
- **Ajuste frente a validez fisiológica:** Términos de grado superior como $\rho_2 x y^2 z$ funcionan como ajustes de curvatura local y pueden violar cotas volumétricas ($x > 1$) fuera del rango de calibración.
- **Validación clínica:** Se recomienda contrastar el modelo con mediciones espirométricas directas ($\text{FEV}_1/\text{FVC}$) y realizar análisis de sensibilidad paramétrica y estabilidad de puntos de equilibrio mediante la matriz Jacobiana.

[Volver al contenido](#contenido)

---

<a id="referencias"></a>
## Referencias

[1] P. A. Valle, *Syllabus para Biología de Sistemas y Gemelos Digitales*, Tecnológico Nacional de México / Instituto Tecnológico de Tijuana, Tijuana, B.C., México, 2026.

[2] M. Schmidt y H. Lipson, «Distilling free-form natural laws from experimental data», *Science*, vol. 324, n.º 5923, pp. 81–85, 2009.

[3] K. S. Burrowes, T. Doel y C. Brightling, «Computational modeling of the obstructive lung diseases asthma and COPD», *Journal of Translational Medicine*, vol. 12, supl. 2, p. S5, 2014.

[4] S. Neelakantan *et al.*, «Computational lung modelling in respiratory medicine», *Journal of the Royal Society Interface*, vol. 19, n.º 191, p. 20220062, 2022.

[5] S. P. Bhatt *et al.*, «Discriminative accuracy of FEV1:FVC thresholds for COPD-related hospitalization and mortality», *JAMA*, vol. 321, n.º 24, pp. 2438–2447, 2019.

[6] P. Sundaram y B. Subramaniam, «Systems engineering approach to modeling and analysis of chronic obstructive pulmonary disease (COPD)», *Frontiers in Physiology*, vol. 14, p. 1123456, 2023.

---
*This is for informational purposes only. For medical advice or diagnosis, consult a professional. AI responses may include mistakes.*
