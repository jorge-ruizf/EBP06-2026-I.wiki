# Análisis del Problema

## 2.1 Análisis sistémico de la situación problemática

La administración financiera personal suele realizarse de manera informal, dispersa o incompleta. Muchas personas no registran sus ingresos y gastos de forma constante, lo que dificulta comprender su comportamiento financiero real. Como resultado, el usuario puede perder control sobre su dinero, exceder sus gastos, incumplir presupuestos y tomar decisiones económicas basadas en percepciones más que en datos.

El problema no se limita a la falta de una aplicación, sino a la interacción entre varios elementos: hábitos del usuario, ausencia de registro ordenado, poca visibilidad de la información, dificultad para analizar datos financieros y falta de herramientas simples que conviertan esos datos en decisiones útiles.

## 2.2 Lluvia de problemas

* Registro desordenado o inconsistente de ingresos y gastos.
* Dificultad para recordar en qué se utiliza el dinero.
* Falta de control sobre gastos pequeños pero frecuentes.
* Desconocimiento del saldo real disponible.
* Poca claridad sobre cuánto se ahorra realmente cada mes.
* Dificultad para clasificar correctamente los gastos por categoría.
* Ausencia de seguimiento constante a presupuestos mensuales.
* Desfase entre los gastos planeados y los gastos reales.
* Falta de hábitos de análisis financiero personal.
* Escasa visualización de patrones de consumo.
* Dificultad para identificar gastos innecesarios o repetitivos.
* Bajo nivel de educación financiera para interpretar reportes y balances.
* Falta de retroalimentación útil sobre el comportamiento financiero.
* Información financiera dispersa en apuntes, aplicaciones o memoria personal.
* Dificultad para tomar decisiones económicas basadas en datos.
* Riesgo de sobreendeudamiento por falta de control de gastos.
* Dificultad para proyectar metas de ahorro.
* Poco seguimiento al cumplimiento de objetivos financieros.
* Sensación de desorden o incertidumbre frente a la situación económica personal.
* Manejo manual y poco ágil de la información financiera.

## 2.3 Agrupación de problemas en categorías

### Registro financiero

Condiciones relacionadas con la captura, orden y consistencia de la información sobre ingresos, gastos y movimientos personales.

### Control y seguimiento presupuestal

Mecanismos que permiten comparar lo planeado con lo ejecutado en un periodo determinado y verificar el cumplimiento de límites de gasto o ahorro.

### Análisis y visualización financiera

Capacidad del sistema para transformar datos financieros en información comprensible mediante reportes, balances, indicadores o gráficos.

### Educación y toma de decisiones

Nivel de comprensión del usuario para interpretar su situación económica y convertir los datos financieros en decisiones concretas.

### Clasificación y organización de transacciones

Forma en que los movimientos financieros se agrupan en categorías o tipos para facilitar su consulta, comparación y análisis.

### Planificación del ahorro y metas financieras

Procesos orientados a proyectar, controlar y evaluar objetivos de ahorro o acumulación de recursos personales.

### Accesibilidad y experiencia de uso

Características de la herramienta que facilitan su uso cotidiano, rapidez de interacción y comprensión por parte del usuario.

## 2.4 Asignación de grados a las categorías

* **BAJA Registro financiero [BReg]**
* **BAJA Control y seguimiento presupuestal [BCon]**
* **BAJA Análisis y visualización financiera [BAnv]**
* **MEDIA Educación y toma de decisiones [MEdu]**
* **BAJA Clasificación y organización de transacciones [BCla]**
* **MEDIA Planificación del ahorro y metas financieras [MPla]**
* **MEDIA Accesibilidad y experiencia de uso [MExp]**

## 2.5 Matriz de influencia

La matriz de influencia permite observar qué variables afectan más al sistema y cuáles dependen de las demás. En este caso, **BReg** es la variable más estratégica, mientras que **MPla** y **MEdu** se comportan como variables críticas.

<img width="854" height="378" alt="matriz_influencia" src="https://github.com/user-attachments/assets/225b6d52-d23f-4134-8628-e5fdf48ea11f" />

### Lectura de la matriz

- Variable activa: BReg (tiene alta influencia y relativamente baja dependencia).
- Variable crítica: MPla (alto producto y relación fuerte con el resto del sistema).
- Variables reactivas: BCon, BAnv y MExp.
- Variables importantes de apoyo: MEdu y BCla.

### Interpretación breve de algunos cruces
El alto grado de registro financiero influye fuertemente en el control presupuestal, el análisis y la clasificación de transacciones.
La planificación del ahorro afecta de forma importante el comportamiento global del sistema.
La experiencia de uso depende bastante de otras variables, por eso aparece con menor influencia propia.

<img width="913" height="490" alt="lectura_matriz" src="https://github.com/user-attachments/assets/2c6b6731-8e1f-4351-ad6c-5298fe080986" />

La variable más estratégica para mover el sistema es BReg, porque tiene alta influencia sobre el resto.
Las variables MEdu y MPla son críticas porque influyen mucho, pero también dependen bastante del comportamiento de otras variables.
Las variables BCon y BAnv funcionan más como resultados del sistema, por eso aparecen como reactivas.
MExp queda como una variable de apoyo, importante para usabilidad, pero con menor peso estructural en la dinámica del problema.

## 2.6 Modelo conceptual (dominio)

El dominio del sprint está compuesto por las entidades Rol, Usuario, Sesión, Token de recuperación, Categoría, Transacción y Presupuesto. El Usuario se autentica en el sistema, puede recuperar su contraseña, registrar ingresos y gastos, clasificar transacciones por categorías y definir presupuestos mensuales. Las categorías permiten organizar los movimientos financieros, mientras que los presupuestos soportan el control del gasto por periodo.

<img width="1144" height="913" alt="modelo_db" src="https://github.com/user-attachments/assets/3b45c9bd-756f-45c4-b8e5-b473a03ea60f" />

## 2.7 Casos de uso

Actores principales:

* Usuario
* Sistema de autenticación
* Sistema de finanzas personales

Casos de uso del sprint:

* Registrarse
* Iniciar sesión
* Recuperar contraseña
* Ver perfil
* Editar perfil
* Crear categoría
* Listar categorías
* Registrar ingreso
* Registrar gasto
* Consultar historial de transacciones
* Definir presupuesto mensual
* Consultar balance
* Generar reporte de gastos

## 2.8 Diagrama de procesos

El flujo del proceso inicia cuando el usuario accede a la aplicación. Si no tiene cuenta, se registra. Si ya tiene cuenta, inicia sesión. Luego puede registrar transacciones, crear categorías, definir presupuestos y consultar su información financiera. El sistema valida los datos, almacena la información y genera cálculos como balance y reportes. Finalmente, el usuario puede cerrar sesión de forma segura.

<img width="1095" height="515" alt="procesos" src="https://github.com/user-attachments/assets/97290153-e261-4ee2-b1ea-e37db14474be" />

[link diagrama procesos](https://drive.google.com/drive/folders/1z7y1-CxIa047_UNMNCoHWxvMEJE_voya)
