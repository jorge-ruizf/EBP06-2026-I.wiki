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

La presente wiki corresponde al análisis y diseño del Sistema de Gestión Financiera Personal, desarrollado por el equipo EBP06 en el marco del programa Fábrica Escuela de la Universidad de Antioquia. El proyecto nace de una necesidad real y cotidiana: la mayoría de las personas administran su dinero de forma intuitiva y desordenada, sin un registro claro de sus ingresos y gastos, lo que les impide comprender en qué utilizan sus recursos, cuánto pueden ahorrar y si están cumpliendo sus metas financieras.

La solución propuesta es una aplicación web de finanzas personales que permite al usuario centralizar, organizar y analizar su información financiera desde un único punto de acceso. El sistema cubre el ciclo completo de gestión financiera personal: desde el registro de transacciones hasta la generación de reportes y recomendaciones básicas sobre hábitos de gasto. Para lograrlo se implementaron módulos de autenticación, gestión de categorías, presupuesto mensual, historial de transacciones, consulta de balance y análisis de comportamiento financiero.

Técnicamente, el sistema adopta una arquitectura de tres capas desplegada en contenedores Docker: un frontend construido con Vite y servido por Nginx, un backend desarrollado en Spring Boot 3.2.3 con Java 17 que expone una API REST con autenticación JWT, y una base de datos PostgreSQL 15 con migraciones gestionadas por Flyway. Esta arquitectura garantiza separación de responsabilidades, escalabilidad y portabilidad entre entornos.

El diseño aplica patrones GRASP (Controller, Information Expert, Pure Fabrication, Low Coupling, High Cohesion) y patrones GoF (Factory Method, Facade, Strategy), resultando en una arquitectura modular y extensible. Se identificaron y corrigieron antipatrones como God Class, Magic Numbers y Anemic Domain Model, y se definió una deuda técnica conocida con estrategias de mejora futura.

La planificación se organiza en tres sprints iterativos con un presupuesto total estimado de $7.330.000 COP, financiado con recursos propios del equipo. El sistema se distribuye bajo licencia MIT y cumple con los principios de la Ley de Protección de Datos Personales (Habeas Data), garantizando la confidencialidad y el tratamiento seguro de la información financiera de los usuarios.


## Guía rápida de uso

1. Revisa primero **Contexto y Objetivos** para entender el proyecto.
2. Continúa con **Análisis del Problema** para conocer la base del diseño.
3. Consulta **Modelo Conceptual** y **Casos de Uso** para definir la estructura funcional.
4. Usa **Arquitectura y Diseño Técnico** como guía para el backend.
5. Finaliza con **Calidad, Seguridad y Gestión** para completar la documentación del proyecto.