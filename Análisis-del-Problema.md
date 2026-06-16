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

<img width="1313" height="951" alt="image30" src="https://github.com/user-attachments/assets/ac0be8cb-99dc-4bf1-b500-7ca5d2e537b5" />

El diagrama Entidad–Relación (ER) representa gráficamente los conceptos centrales del dominio de la aplicación de gestión financiera personal, así como sus atributos y relaciones. Su propósito es proporcionar una visión clara y compartida de la estructura de datos, permitiendo establecer un lenguaje común entre los miembros del equipo durante las etapas de análisis, diseño e implementación.
### **Entidades principales**
* **user:** representa a los usuarios del sistema. Contiene información básica como nombre de usuario, correo electrónico, contraseña, nombre completo, moneda preferida y rol. Además, incluye atributos relacionados con la seguridad, como intentos fallidos de cambio de contraseña y bloqueo temporal de la cuenta.
* **user_sessions:** almacena las sesiones activas o históricas de cada usuario, registrando el token de autenticación, dispositivo utilizado, dirección IP y fecha de última actividad. Existe una relación de uno a muchos entre user y user_sessions, ya que un usuario puede tener múltiples sesiones.
* **transaction:** registra los movimientos financieros realizados por los usuarios. Cada transacción posee una fecha, monto, descripción y tipo (ingreso o gasto). Cada transacción pertenece a un usuario y a una categoría específica.
* **category:** permite clasificar las transacciones, presupuestos y alertas. Incluye atributos como nombre, tipo y estado. Un usuario puede crear y administrar múltiples categorías.
* **budget:** representa los presupuestos definidos por los usuarios para controlar sus gastos. Cada presupuesto está asociado a una categoría específica e incluye un nombre, límite monetario, mes y año de vigencia.
* **alert:** almacena las alertas generadas por el sistema cuando se alcanzan determinados porcentajes de consumo del presupuesto. Cada alerta se vincula con un usuario y una categoría.
* **achievement:** contiene la definición de los logros disponibles en el sistema, incluyendo código, nombre y descripción.
* **user_achievement:** actúa como entidad asociativa entre usuarios y logros, permitiendo registrar qué logros ha desbloqueado cada usuario y la fecha en que fueron obtenidos.
### **Relaciones principales**
* Un usuario puede tener múltiples sesiones, transacciones, presupuestos, alertas y logros obtenidos.
* Una categoría puede estar asociada a múltiples transacciones, presupuestos y alertas.
* Un logro puede ser obtenido por varios usuarios, mientras que un usuario puede obtener múltiples logros, generando una relación muchos a muchos resuelta mediante la entidad user_achievement.
* Cada transacción, presupuesto y alerta pertenece a un único usuario y a una única categoría.
### **Consideraciones de diseño**
Durante el análisis inicial se contempló la incorporación de una tabla denominada recovery_token, destinada a gestionar los tokens para la recuperación de contraseñas. Sin embargo, debido a dificultades surgidas durante la implementación y considerando que su funcionalidad podía resolverse mediante otros mecanismos de autenticación y seguridad, se decidió omitir esta tabla del modelo de base de datos final. Esta decisión permitió simplificar el diseño sin afectar los requerimientos funcionales principales del sistema.
En conjunto, el modelo ER refleja las entidades esenciales para la gestión de usuarios, transacciones financieras, presupuestos, alertas y logros, proporcionando una base sólida para la implementación de la base de datos y el desarrollo de la aplicación.


## 2.7 Casos de uso

Con el objetivo de mejorar la legibilidad y organización del modelo UML, los casos de uso del sistema fueron divididos en dos diagramas independientes según el estado de autenticación del usuario.

Esta separación permite:

* Representar de forma más clara las responsabilidades del sistema
* Reducir la complejidad visual del diagrama
* Facilitar la identificación de permisos y funcionalidades disponibles

Por esta razón, se construyeron:

1. Un diagrama de casos de uso para usuarios no autenticados.
2. Un diagrama para usuarios autenticados.

********Diagrama de casos de uso - Usuario no autenticado********

<img width="376" height="371" alt="Diagrama de casos de uso-Sin autenticar" src="https://github.com/user-attachments/assets/6cffd883-6c5c-4f01-82e9-eab95bc9b1c6" />

Este diagrama representa las funcionalidades disponibles para cualquier usuario que aún no ha iniciado sesión en el sistema.
Las funcionalidades modeladas corresponden al módulo de autenticación y acceso, permitiendo:
* Registrarse en la plataforma.
* Iniciar sesión.
* Recuperar credenciales de acceso.
El actor principal es el Usuario, quien interactúa directamente con el sistema para obtener acceso a las funcionalidades financieras de la aplicación.

********Diagrama de casos de uso - Usuario autenticado********

<img width="699" height="636" alt="Diagrama de casos de uso-Autenticado" src="https://github.com/user-attachments/assets/6a391910-2e18-4440-9d06-8f2239546f83" />

Este diagrama representa las funcionalidades disponibles para usuarios que ya han iniciado sesión en el sistema de finanzas personales.
El actor principal es el Usuario autenticado, quién puede acceder a módulos relacionados con:
* Administración de perfil.
* Gestión de categorías.
* Registro de transacciones.
* Control presupuestal.
* Consulta de balances.
* Generación de reportes financieros.
El diagrama incorpora relaciones ____include____ y ____extend____ para representar dependencias obligatorias y comportamientos opcionales dentro del flujo del sistema.

Por ejemplo:

El caso de uso Registrar gasto incluye obligatoriamente el proceso Evaluar presupuesto, ya que el sistema debe verificar automáticamente el estado presupuestal después de registrar un gasto.

Adicionalmente, el caso Generar alerta financiera extiende la evaluación presupuestal, debido a que únicamente ocurre cuando se exceden los límites definidos por el usuario.

Asimismo:

La generación de reportes reutiliza información del historial de transacciones y balances financieros, y la definición de presupuestos requiere consultar previamente las categorías existentes.

La organización del diagrama refleja la arquitectura modular implementada en el sistema y evidencia la separación de responsabilidades entre los distintos componentes de la aplicación.

## 2.8 Diagrama de procesos

<img width="1406" height="768" alt="Aplicacion_Gestion_Financiera" src="https://github.com/user-attachments/assets/53698ffa-9484-4fb1-b5fd-f78e0d221eb8" />


[link diagrama procesos](https://drive.google.com/file/d/1dQStLSEBIu_9A2z9h9duSWh3lN2vBrBH/view?usp=sharing)

El flujo del proceso inicia cuando el usuario ingresa a la aplicación y se le presenta el menú de inicio de sesión. En este punto, el usuario decide si desea continuar utilizando la aplicación. Si no desea hacerlo, el proceso finaliza. En caso de continuar, el sistema verifica si el usuario ya se encuentra registrado. Si no posee una cuenta, debe ingresar sus datos de registro, los cuales son analizados y validados por el sistema. Cuando la información es correcta, los datos son almacenados en la base de datos; de lo contrario, el sistema muestra los errores de validación para que el usuario los corrija y vuelva a intentarlo.

Si el usuario ya se encuentra registrado, procede a ingresar su correo y contraseña. El sistema consulta la información almacenada en la base de datos y compara las credenciales ingresadas con las registradas. Si las credenciales no son válidas, el sistema genera y muestra un mensaje de error para informar el problema. Cuando la autenticación es exitosa, el sistema crea un registro de sesión activa, permitiendo al usuario acceder al menú principal de la aplicación.

Una vez dentro del sistema, el usuario puede interactuar con las operaciones principales disponibles. Desde el menú principal, el usuario selecciona la opción que desea ejecutar dentro del sistema. Entre las funcionalidades representadas en el diagrama se encuentran la gestión de transacciones, la gestión de presupuestos, la gestión del perfil y la consulta de información financiera para análisis.

En la gestión de transacciones, el usuario puede registrar y administrar movimientos financieros relacionados con ingresos y gastos. De igual manera, el módulo de presupuestos permite organizar y controlar límites de gasto según las necesidades del usuario. El sistema también ofrece funcionalidades para gestionar la información del perfil y consultar información financiera mediante procesos de análisis y visualización de datos.

Después de realizar cualquiera de estas operaciones, el sistema consulta si el usuario desea efectuar otra acción. Si la respuesta es afirmativa, el flujo retorna nuevamente al menú de operaciones principales para continuar utilizando las funcionalidades del sistema. En caso contrario, el usuario puede cerrar sesión de manera segura. Cuando esto ocurre, el sistema desactiva el registro de sesión activa y finaliza la interacción con la aplicación.

En conjunto, el diagrama representa el flujo general de funcionamiento de la aplicación de gestión financiera, mostrando cómo el sistema administra los procesos de autenticación, validación de información, control de sesiones y acceso a las principales funcionalidades relacionadas con la administración y consulta de información financiera personal.

