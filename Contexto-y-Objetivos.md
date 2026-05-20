# Contexto y Objetivos

## 1.1 Propósito del proyecto

El proyecto Sistema de Gestión Financiera Personal busca resolver una dificultad común en la administración del dinero: muchas personas no registran de forma ordenada sus ingresos y gastos, lo que les impide entender en qué utilizan su dinero, cuánto pueden ahorrar y si están cumpliendo sus metas financieras.

La solución propuesta permitirá centralizar y estructurar la información financiera personal para que el usuario pueda:

* registrar ingresos y gastos;
* clasificar transacciones por categorías;
* controlar presupuestos mensuales;
* calcular balances financieros;
* visualizar patrones de gasto;
* recibir recomendaciones básicas para mejorar su salud financiera.

## 1.2 Usuarios e interesados

### Usuarios principales

Son las personas que usarán la aplicación para administrar sus finanzas personales. Pueden ser estudiantes, trabajadores independientes, empleados o cualquier persona que desee llevar control de su dinero.

**Necesidades principales:**

* Registrar movimientos financieros de forma rápida.
* Consultar ingresos, gastos y saldo disponible.
* Identificar en qué categorías gasta más.
* Comparar gastos reales frente a presupuestos planificados.
* Obtener reportes comprensibles sobre su comportamiento financiero.

**Obstáculos o limitaciones:**

* Falta de hábito para registrar transacciones.
* Poco conocimiento financiero.
* Dificultad para interpretar reportes o gráficos complejos.
* Posible resistencia a usar herramientas demasiado extensas o técnicas.

### Interesados secundarios

* Desarrolladores del sistema.
* Docentes o evaluadores del proyecto.
* Potenciales administradores o futuros responsables del producto.
* Entidad académica.

**Necesidades de los interesados:**

* Información organizada y trazable.
* Diseño técnico bien justificado.
* Cumplimiento de requisitos funcionales.
* Seguridad en el manejo de datos personales y financieros.

## 1.3 Objetivos del sistema y alcance del módulo

### Objetivo general

Desarrollar una aplicación que permita a los usuarios registrar, organizar, analizar y visualizar su información financiera personal para mejorar el control de sus recursos y apoyar decisiones económicas más informadas.

### Objetivos específicos

* Permitir el registro de ingresos y gastos personales.
* Clasificar transacciones en categorías definidas por el usuario o por el sistema.
* Gestionar presupuestos mensuales por categoría.
* Calcular balances financieros y totales acumulados.
* Generar reportes de gasto e ingresos por periodos.
* Mostrar recomendaciones básicas basadas en el comportamiento financiero del usuario.

### Alcance del módulo

El alcance define con precisión los límites funcionales del sistema para esta versión inicial. Esta claridad es fundamental para gestionar expectativas y evitar el crecimiento no controlado del proyecto.

**Lo que el sistema SÍ incluye en esta versión:**
* Registro de ingresos: creación, edición y eliminación de ingresos con descripción, monto, fecha y categoría.
* Registro de gastos: creación, edición y eliminación de gastos con descripción, monto, fecha y categoría.
* Gestión de categorías: el usuario puede crear, editar y eliminar sus propias categorías para clasificar transacciones.
* Presupuesto mensual: definición de límite de gasto por categoría y mes, con evaluación automática al registrar un gasto.
* Alertas financieras: notificación al superar el umbral del 80% del presupuesto definido por categoría.
* Historial de transacciones: consulta de todos los movimientos registrados por el usuario, con opción de filtro por fecha y categoría.
* Balance financiero: visualización del resultado entre ingresos y gastos en un período determinado.
* Reporte de gastos e ingresos: generación de reportes básicos sobre el comportamiento financiero del usuario.
* Gestión de perfil: consulta y edición de los datos del usuario autenticado.
* Autenticación y seguridad: registro, inicio de sesión, recuperación de contraseña y gestión de sesiones con JWT.

**Lo que el sistema NO incluye en esta versión:**
* No se contempla integración directa con entidades bancarias ni sincronización automática de movimientos financieros.
* No se ofrecen servicios financieros regulados como inversiones, créditos o seguros.
* No se implementa análisis predictivo ni inteligencia artificial para proyección de gastos futuros.
* No se incluyen funcionalidades multiusuario, grupos familiares ni perfiles compartidos.
* No se implementan pasarelas de pago ni conexión con sistemas externos de transferencias.
* No se ofrecen alertas push en dispositivos móviles; las notificaciones son únicamente dentro de la aplicación web.


## 1.4 Visión del producto

La visión del producto es construir una plataforma de finanzas personales intuitiva, ordenada y útil, que permita al usuario comprender su situación financiera sin necesidad de conocimientos contables avanzados.

El resultado final se imagina como una aplicación donde el usuario pueda ver en un solo lugar:

* cuánto dinero ingresa;
* cuánto gasta;
* en qué categorías gasta más;
* si está cumpliendo su presupuesto;
* cuál es su balance financiero mensual;
* qué sugerencias puede seguir para mejorar su economía.