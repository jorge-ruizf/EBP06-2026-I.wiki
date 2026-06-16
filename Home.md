# Sistema de Finanzas Personales

Bienvenido a la wiki del proyecto **Sistema de Finanzas Personales**.
Este espacio centraliza la documentación del análisis, diseño e implementación del sistema.

## Propósito

El proyecto busca desarrollar una aplicación web para que los usuarios puedan registrar sus ingresos y gastos, clasificar transacciones, definir presupuestos mensuales y consultar reportes básicos sobre su comportamiento financiero.

## Alcance del sprint actual

Para este sprint se contemplan las siguientes funcionalidades:

* Registro de usuario
* Inicio y cierre de sesión
* Recuperación de contraseña
* Consulta y edición de perfil
* Creación y gestión de categorías
* Registro de ingresos y gastos
* Definición de presupuesto mensual
* Consulta de historial de transacciones
* Visualización de balance
* Generación de reporte de gastos

## Estructura de la wiki

* **[[Contexto y Objetivos]]**
* **[[Análisis del Problema]]**
* **[[Requerimientos y Experiencia de Usuario]]**
* **[[Arquitectura y Diseño Técnico]]**
* **[[Responsabilidades e Interacciones]]**
* **[[Calidad, Seguridad y Gestión]]**
* **[[Organización y Cronograma]]**
* **[[Presupuesto y Recursos]]**
* **[[Licenciamiento y Derechos]]**
* **[[Referencias]]**

## Resumen Ejecutivo

El presente documento describe el diseño y la arquitectura de una Aplicación de Gestión Financiera Personal desarrollada bajo una arquitectura multicapa utilizando Spring Boot, con el propósito de permitir a los usuarios registrar y administrar sus ingresos, gastos, presupuestos y logros financieros de manera segura y organizada.

Durante el desarrollo se aplicaron principios de ingeniería de software orientados a la modularidad, mantenibilidad y escalabilidad del sistema. 

Para ello se realizó un proceso de análisis y diseño basado en diagramas UML, incluyendo diagramas de casos de uso, diagramas de clases y diagramas de secuencia de caja negra y caja blanca, los cuales permitieron modelar tanto las interacciones externas del usuario con el sistema como la colaboración interna entre sus componentes.

El sistema implementa funcionalidades fundamentales para la gestión financiera personal, entre las que se encuentran el registro de ingresos y gastos, la consulta de balances, la generación de reportes financieros, la administración de presupuestos, la obtención de recomendaciones financieras, la gestión del perfil de usuario, la autenticación mediante JWT, la recuperación y actualización de contraseñas, así como un sistema de logros orientado a incentivar hábitos financieros saludables.

Con el objetivo de garantizar una adecuada distribución de responsabilidades, se aplicaron diversos patrones GRASP, destacando Controller, Information Expert, Pure Fabrication, Low Coupling y High Cohesion. Estos patrones permitieron definir una arquitectura con responsabilidades claramente delimitadas, reduciendo el acoplamiento entre componentes y favoreciendo la cohesión de las clases involucradas.

Adicionalmente, se incorporaron patrones de diseño GoF pertenecientes a diferentes categorías. Se implementó Factory Method para centralizar la creación de transacciones, Facade para encapsular procesos complejos asociados al registro de gastos y Strategy para gestionar comportamientos específicos según el tipo de transacción procesada. La aplicación de estos patrones contribuyó a mejorar la extensibilidad, reutilización y mantenibilidad del sistema.

La documentación también presenta el diseño dinámico mediante diagramas de secuencia para las principales funcionalidades del sistema. Cada funcionalidad fue modelada mediante diagramas de caja negra, que representan la interacción observable entre el usuario y el sistema, y diagramas de caja blanca, que describen el flujo interno de mensajes entre controladores, servicios, repositorios y demás componentes involucrados en la ejecución de cada proceso.

Finalmente, el proyecto evidencia la aplicación práctica de conceptos de arquitectura de software, modelado UML y patrones de diseño reconocidos en la industria, dando como resultado una solución estructurada, escalable y alineada con buenas prácticas de desarrollo de software para aplicaciones empresariales.



## Guía rápida de uso

1. Revisa primero **Contexto y Objetivos** para entender el proyecto.
2. Continúa con **Análisis del Problema** para conocer la base del diseño.
3. Consulta **Modelo Conceptual** y **Casos de Uso** para definir la estructura funcional.
4. Usa **Arquitectura y Diseño Técnico** como guía para el backend.
5. Finaliza con **Calidad, Seguridad y Gestión** para completar la documentación del proyecto.