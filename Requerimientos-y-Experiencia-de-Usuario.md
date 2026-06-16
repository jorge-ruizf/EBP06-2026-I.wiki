# Requerimientos y Experiencia de Usuario

## 3.1 User Story Mapping

### **Descripción General**
El siguiente User Story Map representa la estructura funcional de la aplicación de gestión financiera personal desarrollada para la asignatura EBP06. El modelo organiza los requerimientos del sistema en tres niveles jerárquicos:
* **Epics:** grandes áreas funcionales del sistema.
* **Features:** capacidades específicas que conforman cada epic.
* **User Stories:** acciones concretas que los usuarios pueden realizar para satisfacer una necesidad de negocio.
> La distribución permite visualizar el flujo completo de valor entregado al usuario, facilitando la planificación iterativa del producto, la definición del MVP y la priorización de funcionalidades futuras.
<img width="1223" height="1251" alt="image16" src="https://github.com/user-attachments/assets/5cde0d80-d671-4a9e-9ffa-7b89a6494790" />

## Arquitectura Funcional del Producto

### 1. Gestión de Acceso de Usuarios
Este epic concentra todos los procesos relacionados con la autenticación y administración básica de la identidad del usuario dentro de la plataforma.

**Features**

**Registro y Autenticación**

Permite la creación y acceso seguro a cuentas de usuario.

**Historias de Usuario**

* Registrar usuario
* Iniciar sesión
* Cerrar sesión

**Administración de Perfil**

Permite al usuario gestionar su información personal.

**Historias de Usuario**
* Ver perfil
* Editar perfil

**Seguridad de Cuenta**

Proporciona mecanismos para la recuperación y protección de credenciales.

**Historias de Usuario**

* Recuperar contraseña mediante correo electrónico
* Cambiar contraseña
* Cerrar sesión en otros dispositivos

### 2. Administración de Usuarios

Este módulo está orientado a la gestión administrativa de cuentas y control de permisos dentro de la aplicación.

**Features**

**Gestión de Roles y Usuarios**

Permite administrar usuarios y definir niveles de acceso según responsabilidades.

**Historias de Usuario**

* Crear usuarios
* Editar usuarios
* Eliminar usuarios
* Visualizar usuarios
* Asignar roles
* Modificar roles

**Objetivo Funcional**

Implementar un modelo de control de acceso basado en roles (RBAC), garantizando que cada usuario disponga únicamente de los permisos necesarios para realizar sus actividades.

### 3. Registro Financiero

Corresponde al núcleo operativo de la aplicación, donde los usuarios registran sus movimientos financieros.

**Features**

**Gestión de Ingresos y Gastos**

Permite almacenar y administrar transacciones económicas.

**Historias de Usuario**
* Registrar ingreso
* Editar ingreso registrado
* Eliminar ingreso registrado
* Registrar gasto
* Editar gasto registrado
* Eliminar gasto registrado

**Objetivo Funcional**

Centralizar la captura de información financiera para generar posteriormente análisis, reportes y recomendaciones basadas en datos reales del usuario.

4. Control Financiero

Este epic agrupa las herramientas destinadas a la planificación y seguimiento de las finanzas personales.

**Features**

**Categorización de Transacciones**

Facilita la clasificación de movimientos financieros.

**Historias de Usuario**

* Asignar categoría
* Crear categorías

**Gestión de Presupuestos**

Permite establecer límites de gasto y monitorear su cumplimiento.

**Historias de Usuario**

* Definir presupuesto mensual
* Visualizar avance de presupuestos
* Crear presupuesto
* Editar presupuesto
* Eliminar presupuesto
* Recibir alertas de presupuesto

**Resumen Financiero**

Proporciona una visión consolidada del estado económico del usuario.

**Historias de Usuario**

* Visualizar balance financiero
* Consultar historial de transacciones
* Objetivo Funcional

_Transformar los datos registrados en información útil para apoyar la toma de decisiones financieras y fomentar hábitos de ahorro responsables._

### 5. Análisis y Recomendaciones

Este módulo incorpora capacidades de análisis financiero orientadas a la generación de conocimiento y apoyo a la toma de decisiones.

**Features**

Reportes y Recomendaciones

**Historias de Usuario**
* Generar reporte de gastos
* Generar reporte de ingresos
* Visualizar reportes de gastos
* Visualizar reportes de ingresos
* Obtener títulos o clasificaciones según el estado financiero
* Recibir recomendaciones de gasto

**Objetivo Funcional**

Analizar patrones de comportamiento financiero y ofrecer información accionable que permita optimizar el manejo de recursos económicos.

**Valor de Negocio**
* Identificación de hábitos de consumo.
* Detección temprana de sobrecostos.
* Seguimiento de objetivos financieros.
* Generación de recomendaciones personalizadas.

### 6. Accesibilidad

Este epic garantiza que la plataforma pueda ser utilizada por usuarios con diferentes necesidades y preferencias de interacción.

**Features**

Adaptación y Navegación

**Historias de Usuario**
* Activar modo de alto contraste
* Ajustar tamaño de letra
* Navegar mediante la tecla Tab

**Objetivo Funcional**

Cumplir principios básicos de accesibilidad digital, mejorando la experiencia de uso para personas con limitaciones visuales o necesidades especiales de navegación.

**Flujo de Valor del Usuario**

El User Story Map define un recorrido lógico de uso:

1. El usuario crea una cuenta e inicia sesión.
1. Configura su perfil y preferencias de seguridad.
1. Registra ingresos y gastos.
1. Organiza las transacciones mediante categorías.
1. Define presupuestos y monitorea su ejecución.
1. Consulta balances e historiales financieros.
1. Genera reportes y recibe recomendaciones personalizadas.
1. Utiliza herramientas de accesibilidad para mejorar su experiencia de uso.
Alcance Estratégico del Sistema

**La solución propuesta evoluciona desde un simple sistema de registro financiero hacia una plataforma integral de gestión financiera personal, compuesta por:**

* Gestión segura de usuarios.
* Administración basada en roles.
* Registro estructurado de transacciones.
* Control presupuestario.
* Generación de indicadores financieros.
* Motor de recomendaciones.
* Funcionalidades de accesibilidad.

Esta organización permite una implementación incremental orientada a metodologías ágiles, donde las funcionalidades críticas para el MVP se encuentran concentradas en los módulos de autenticación, registro financiero y control financiero, mientras que los componentes analíticos y de accesibilidad pueden desarrollarse en iteraciones posteriores sin afectar el funcionamiento principal del sistema.

## 3.2 Mockups y diseño gráfico aplicando UI/UX

### Herramienta utilizada:

Los mockups fueron desarrollados utilizando Figma, debido a sus capacidades de diseño de interfaces, prototipado interactivo y herramientas de IA.

### Historias de usuario:

> Historia de Usuario 1 - Registrar usuario
<img width="854" height="1496" alt="image10" src="https://github.com/user-attachments/assets/e5abead4-a331-4c81-a7e7-21d8e45f73b7" />

<hr>

> Historia de Usuario 2 - Iniciar sesión
<img width="612" height="1238" alt="image66" src="https://github.com/user-attachments/assets/ad688880-9f3f-496a-b822-86b8725483a1" />
<img width="754" height="1294" alt="image20" src="https://github.com/user-attachments/assets/f9ed7410-cb78-4b84-8147-ac2f4a7ebb78" />

<hr>

> Historia de Usuario 3 - Registrar un ingreso
<img width="857" height="517" alt="image51" src="https://github.com/user-attachments/assets/72ef75f4-0d15-4002-8a3a-15579c02e0ab" />
<img width="624" height="563" alt="image42" src="https://github.com/user-attachments/assets/cdf9f2de-77e5-4ad6-b5e4-585cf35cfc5c" />

<hr>

> Historia de Usuario 4 - Definir presupuesto mensual
<img width="878" height="1470" alt="image54" src="https://github.com/user-attachments/assets/e3e5969e-0140-4554-ba87-749cfa7a892c" />

<hr>

> Historia de Usuario 5 - Visualizar balance
<img width="1748" height="896" alt="image48" src="https://github.com/user-attachments/assets/adc4e83c-5548-4140-8a09-ef147d4392c9" />

<hr>

> Historia de Usuario 6 - Cerrar Sesión
<img width="1120" height="1116" alt="image6" src="https://github.com/user-attachments/assets/a53094d6-7874-4e7c-b0d3-20204402888a" />

<hr>

> Historia de Usuario 7 - Ver Perfil
<img width="1120" height="1116" alt="image6" src="https://github.com/user-attachments/assets/a53094d6-7874-4e7c-b0d3-20204402888a" />

<hr>

> Historia de Usuario 8 - Cambiar Contraseña
<img width="856" height="970" alt="image28" src="https://github.com/user-attachments/assets/c15862a5-d94c-4dc2-a86e-30e8dd220eb5" />

<hr>

> Historia de Usuario 9 - Registrar un gasto
<img width="520" height="862" alt="image49" src="https://github.com/user-attachments/assets/510d107d-1cd3-43de-a7cb-53d536edd019" />
<img width="1110" height="1484" alt="image26" src="https://github.com/user-attachments/assets/5751efaa-3432-4d17-a670-96a42b32d2e0" />

<hr>

> Historia de Usuario 10 - Asignar Categoría
<img width="1148" height="458" alt="image75" src="https://github.com/user-attachments/assets/51906357-f27a-4cb3-a9be-e695962ad067" />

<hr>

> Historia de Usuario 11 - Visualizar el avance de mis presupuestos
<img width="1972" height="594" alt="image2" src="https://github.com/user-attachments/assets/dcb93bb2-30c9-4ea1-9ad2-5ef85ec87ff4" />

<hr>

> Historia de Usuario 12 - Alertas de presupuesto
<img width="856" height="458" alt="image24" src="https://github.com/user-attachments/assets/bc819c54-e186-4702-9c3f-8075a6833a18" />

<hr>

> Historia de Usuario 13 - Historial de transacciones
<img width="1999" height="760" alt="image72" src="https://github.com/user-attachments/assets/cf46ef84-379b-4f9d-b226-830495ad73bd" />

<hr>

> Historia de Usuario 14 - Ajustar tamaño de letra
<img width="413" height="790" alt="image74" src="https://github.com/user-attachments/assets/f5aa6750-857b-4baf-b76d-427b6664f13b" />
<img width="414" height="798" alt="image68" src="https://github.com/user-attachments/assets/e08107db-af03-48e2-a8a5-d0e39dd47614" />

<hr>

> Historia de Usuario 15 - Navegar por teclado
<img width="277" height="318" alt="image82" src="https://github.com/user-attachments/assets/c60288f4-4f29-4632-8d82-8bac8f01fcfc" />
<img width="694" height="501" alt="image34" src="https://github.com/user-attachments/assets/8dcf0605-49bd-41c6-bca3-eb552f0b8658" />
<img width="362" height="328" alt="image7" src="https://github.com/user-attachments/assets/4d73f7ae-a73b-4cf0-9f0c-febbd3f2dd57" />

<hr>

> Historia de Usuario 16 - Generar reporte de gastos
<img width="1077" height="632" alt="image33" src="https://github.com/user-attachments/assets/72fb4f66-dd5f-49dd-97c7-d28b20cbe985" />
<img width="465" height="389" alt="image1" src="https://github.com/user-attachments/assets/d27ac4bc-a0b8-4b58-b626-6336c6ee3e56" />

<hr>

> Historia de Usuario 17 - Recibir recomendaciones
<img width="1017" height="216" alt="image21" src="https://github.com/user-attachments/assets/105429ff-1d8f-4368-a8a3-ea756500ed96" />
<img width="1026" height="192" alt="image37" src="https://github.com/user-attachments/assets/a8620405-d734-44e3-b6ee-2a3bc39f8e8c" />

<hr>

> Historia de Usuario 18 - Editar perfil
<img width="678" height="597" alt="image3" src="https://github.com/user-attachments/assets/897fc85f-0258-4ca7-98fa-a5f50a2ddd34" />
<img width="697" height="623" alt="image5" src="https://github.com/user-attachments/assets/927556fc-88a3-4cf7-a760-7014dd1d3058" />

<hr>

> Historia de Usuario 19 - Recuperar contraseña por correo
<img width="454" height="525" alt="image60" src="https://github.com/user-attachments/assets/bd15fd28-4c1d-479b-9a9f-8d3416b890b2" />

<hr>

> Historia de Usuario 20 - Editar ingreso registrado
<img width="329" height="210" alt="image8" src="https://github.com/user-attachments/assets/0a6b3301-7886-4855-8a38-c7524535b4e0" />
<img width="542" height="583" alt="image18" src="https://github.com/user-attachments/assets/e88416f7-a64c-4da9-9c07-c9e5e6207416" />

<hr>

> Historia de Usuario 21 - Eliminar ingreso registrado
<img width="329" height="210" alt="image8" src="https://github.com/user-attachments/assets/e3831ba5-a4a6-4187-9dcc-ce4e2e114d28" />
<img width="386" height="242" alt="image58" src="https://github.com/user-attachments/assets/5694d283-4e22-48aa-8f22-9226f9c79490" />

<hr>

> Historia de Usuario 22 - Editar gasto registrado
<img width="329" height="209" alt="image41" src="https://github.com/user-attachments/assets/cbc337b5-3c7a-400a-be8b-dfa45580bb8d" />
<img width="531" height="576" alt="image69" src="https://github.com/user-attachments/assets/57cf714a-395f-461f-806f-d6cbb615186e" />

<hr>

> Historia de Usuario 23 - Eliminar gasto registrado
<img width="329" height="209" alt="image41" src="https://github.com/user-attachments/assets/c8cabefc-76cb-4cc2-9106-847cb9498372" />
<img width="385" height="244" alt="image9" src="https://github.com/user-attachments/assets/65df2450-cd61-48ae-9fd6-cb3aedcdb18e" />

<hr>

> Historia de Usuario 24 - Editar presupuesto registrado
<img width="330" height="237" alt="image19" src="https://github.com/user-attachments/assets/70e544dc-0ee3-4665-a566-a68aedc95a1d" />
<img width="455" height="387" alt="image35" src="https://github.com/user-attachments/assets/9f6aca51-cb72-4a1c-aca6-cd9f09a3c552" />

<hr>

> Historia de Usuario 25 - Eliminar presupuesto registrado
<img width="330" height="237" alt="image19" src="https://github.com/user-attachments/assets/f93bd4b5-6964-4fc3-bfa5-be2f673a4517" />
<img width="388" height="248" alt="image45" src="https://github.com/user-attachments/assets/c54c0c1f-36c0-4302-8fe4-03c581b7d23a" />

<hr>

> Historia de Usuario 26 - Obtener títulos según el estado financiero
<img width="749" height="1159" alt="image17" src="https://github.com/user-attachments/assets/d9621eca-c4c6-4e77-b394-fda736748927" />


### Descripción del flujo

Pantalla 1 → Pantalla de introducción a la aplicación. Desde esta pantalla el usuario puede continuar hacia la pantalla de inicio de sesión.

Pantalla 2 → Pantalla de inicio de sesión. El usuario puede autenticarse mediante correo electrónico y contraseña. También dispone de opciones para recuperar su contraseña o acceder a la pantalla de registro.

Pantalla 3 → Pantalla de registro. Permite crear una cuenta ingresando los datos solicitados. Una vez completado el proceso, el usuario inicia sesión automáticamente.

Pantalla 4 → Panel principal (Dashboard). Presenta un resumen financiero general, incluyendo balance actual, número de transacciones, ahorro acumulado, métricas de ingresos y gastos, gastos por categoría y las transacciones más recientes. Además, contiene una barra lateral para acceder a las demás funcionalidades del sistema.

Pantalla 5 → Módulo de presupuestos. Permite crear, visualizar, modificar y administrar presupuestos personales.

Pantalla 6 → Módulo de ingresos. Permite registrar, consultar y administrar los ingresos del usuario.

Pantalla 7 → Módulo de gastos. Permite registrar, consultar y administrar los gastos realizados.

Pantalla 8 → Módulo de reportes. Permite aplicar filtros sobre los movimientos financieros para generar reportes en formato PDF. Los reportes generados se almacenan y pueden consultarse posteriormente.

Pantalla 9 → Perfil de usuario. Permite visualizar y modificar información personal, consultar recomendaciones financieras personalizadas y acceder a la sección de reconocimientos financieros.

Pantalla 10 → Reconocimientos financieros. Muestra los logros obtenidos por el usuario de acuerdo con sus hábitos financieros y permite visualizarlos de forma organizada.

### Consideraciones de UI/UX

* Jerarquía visual:
Se emplearon tamaños de fuente, tarjetas informativas y elementos destacados para dirigir la atención del usuario hacia la información financiera más relevante.
* Consistencia:
Se mantuvo una estructura uniforme de navegación, tipografía, colores y componentes visuales en todas las pantallas para facilitar el aprendizaje y uso de la aplicación.
* Usabilidad:
Las funciones principales se encuentran accesibles desde la barra lateral de navegación, reduciendo la cantidad de pasos necesarios para realizar tareas frecuentes.
* Accesibilidad:
Se utilizaron contrastes adecuados entre texto y fondo, iconografía descriptiva y una distribución clara de los elementos para mejorar la comprensión de la interfaz.
* Estética:
Se adoptó un diseño moderno y minimalista orientado a dispositivos móviles, priorizando la claridad visual y evitando la sobrecarga de información.

### Prototipo interactivo
https://www.figma.com/make/IZ8aomYt1xzjraz0XKxKrk/Crear-presupuesto-m%C3%B3vil?code-node-id=0-9&p=f&t=TJ5OJ0pBQdjZC1Fe-0&fullscreen=1

