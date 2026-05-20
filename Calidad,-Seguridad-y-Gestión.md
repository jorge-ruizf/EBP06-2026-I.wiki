# Calidad, Seguridad y Gestión

## 6.1 Estrategia de Calidad y Código Limpio

El sistema se desarrolla siguiendo principios de código limpio y buenas prácticas de ingeniería de software, con el objetivo de garantizar mantenibilidad, legibilidad y coherencia a lo largo del proyecto.

### Principio de Responsabilidad Única (SRP)

Cada clase tiene una única razón para cambiar. Por ejemplo, TransactionService se encarga exclusivamente de la lógica de negocio de las transacciones, mientras que TransactionRepository maneja únicamente el acceso a datos. El controlador TransactionController solo coordina solicitudes HTTP sin contener lógica financiera.

### Convenciones de nombres

Se utilizan nombres descriptivos en inglés siguiendo las convenciones de Java y TypeScript. Los métodos usan verbos en camelCase que expresan claramente su acción: registerExpense(), calculateBalance(), evaluateBudget(). Los atributos de entidad siguen el estándar de la base de datos en snake_case (limit_amount, category_id), mientras que en Java se usa camelCase (limitAmount, categoryId).

### Organización de clases y paquetes

El backend sigue una arquitectura por capas claramente separadas: controller (recepción de solicitudes HTTP), facade (coordinación de flujos complejos), service (lógica de negocio), repository (acceso a datos), dto (transferencia de datos), entity (modelo de dominio) y security (autenticación y autorización). Esta estructura facilita la navegación del código y la incorporación de nuevos desarrolladores.

### Principios SOLID aplicados

Además del SRP, se aplican los demás principios SOLID: el principio Abierto/Cerrado se evidencia en el patrón Strategy para tipos de transacciones (IncomeStrategy, ExpenseStrategy), que permite agregar nuevos tipos sin modificar el código existente. El principio de Sustitución de Liskov se garantiza mediante interfaces (TransactionService, ExpenseFacade) que permiten intercambiar implementaciones sin afectar los consumidores. El principio de Segregación de Interfaces evita interfaces monolíticas: cada interfaz de servicio expone solo los métodos relevantes para su módulo. El principio de Inversión de Dependencias se implementa mediante inyección de dependencias gestionada por Spring, de modo que los controladores y fachadas dependen de abstracciones, no de implementaciones concretas.

### Otras buenas prácticas

* Uso de DTOs para desacoplar las entidades del dominio de las respuestas HTTP, evitando exponer atributos internos como contraseñas o IDs de sesión.
* Validaciones de entrada mediante anotaciones de Bean Validation (@NotNull, @Positive, @Size) aplicadas sobre los DTOs de solicitud.
* Manejo centralizado de excepciones mediante @ControllerAdvice, garantizando respuestas de error consistentes y sin exponer detalles internos.
* Migraciones de base de datos gestionadas con Flyway, asegurando trazabilidad y reproducibilidad del esquema en cualquier entorno.
* Variables de entorno para credenciales y configuración sensible, sin valores hardcodeados en el código fuente.

---

## 6.2 Identificación y Gestión de Deuda Técnica

Se identifican las siguientes decisiones de diseño que generan deuda técnica conocida, junto con estrategias de control y mejora futura:

| Deuda técnica | Razón de la decisión | Estrategia de mejora futura |
|---|---|---|
| Sin paginación en listados de transacciones | Reducir complejidad inicial del backend | Implementar paginación con Spring Data Pageable en Sprint 3 |
| Tokens JWT sin lista de revocación | Simplificar la autenticación en fase inicial | Implementar blacklist de tokens o refresh token con Redis |
| Recomendaciones financieras basadas en reglas fijas | Evitar complejidad de ML en versión inicial | Incorporar análisis estadístico o modelo predictivo simple en versión 2.0 |
| Sin pruebas de integración automatizadas | Priorizar entrega funcional en los sprints | Agregar suite de pruebas con Spring Boot Test y Testcontainers |

