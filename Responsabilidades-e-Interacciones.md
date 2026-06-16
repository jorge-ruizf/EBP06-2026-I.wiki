# Responsabilidades e Interacciones

Durante el diseño e implementación del sistema se utilizaron diversos patrones de diseño con el propósito de distribuir adecuadamente las responsabilidades, reducir el acoplamiento entre componentes y facilitar la evolución futura de la aplicación.

Las evidencias presentadas en las secciones de patrones GRASP y GoF corresponden a ejemplos representativos de su utilización dentro del proyecto. Debido a que el sistema completo contiene un número considerable de clases, interfaces y relaciones, los diagramas y fragmentos mostrados han sido simplificados para resaltar únicamente los elementos involucrados en cada patrón.

Para verificar de manera detallada la implementación y observar todas las relaciones estructurales del sistema, se recomienda consultar el [**Diagrama de Clases**](https://github.com/jorge-ruizf/EBP06-2026-I/wiki/Arquitectura-y-Dise%C3%B1o-T%C3%A9cnico#42-dise%C3%B1o-est%C3%A1tico--diagrama-de-clases), el cual constituye la representación completa de la arquitectura desarrollada.

## 5.1 Patrones GRASP

Los patrones GRASP (General Responsibility Assignment Software Patterns) constituyen un conjunto de principios orientados a la correcta asignación de responsabilidades dentro de sistemas orientados a objetos. Su aplicación permite mejorar la cohesión, reducir el acoplamiento y favorecer la mantenibilidad de la arquitectura de software (_Larman, 2004_). 

## Patrones GRASP utilizados y justificación

### 5.1.1 GRASP Controller

#### Aplicación

El patrón se implementa mediante la clase: _TransactionController_

#### Justificación

Este patrón establece que una clase debe encargarse de recibir y coordinar eventos del sistema.

En la aplicación, el controlador recibe solicitudes HTTP, valida parámetros de entrada, delega operaciones a servicios y fachadas, y retorna respuestas al cliente.

Por ejemplo:

<img width="581" height="70" alt="image" src="https://github.com/user-attachments/assets/f8f9a680-7ee9-4c26-9e00-ca85b9a413ef" />

El controlador no contiene lógica financiera ni acceso directo a base de datos, lo que evidencia una correcta asignación de responsabilidades.

### 5.1.2 GRASP Information Expert

#### Aplicación

El patrón se evidencia principalmente en: _TransactionServiceImpl_

#### Justificación

El patrón Information Expert indica que la responsabilidad debe asignarse a la clase que posee la información necesaria para realizarla.

En el sistema, _TransactionServiceImpl_ conoce las reglas de negocio, tiene acceso a los repositorios, identifica el usuario autenticado y calcula balances financieros.

Ejemplo:

<img width="524" height="76" alt="image" src="https://github.com/user-attachments/assets/d18c7e36-a878-47b8-ba13-4b00079b2ae1" />

La clase es la experta adecuada para calcular balances debido a que posee toda la información requerida para hacerlo correctamente.

### 5.1.3 GRASP Pure Fabrication

#### Aplicación

Este patrón se implementa mediante: _ExpenseFacadeImpl_

#### Justificación

Pure Fabrication propone crear clases artificiales que no representen directamente entidades del dominio, pero que ayudan a mejorar la cohesión y reducir el acoplamiento.

_ExpenseFacade_ no representa una entidad del negocio como usuario o transacción; su propósito es coordinar múltiples subsistemas involucrados en el registro de gastos.

Ejemplo:

<img width="551" height="188" alt="image" src="https://github.com/user-attachments/assets/5a0ca194-e601-4e3f-a6ac-0c0fbec9f53a" />

La fachada coordina el registro del gasto, comunica servicios independientes, encapsula procesos adicionales y evita que el controlador conozca detalles internos del flujo.

Esto mejora la cohesión, la organización del sistema y la mantenibilidad de la arquitectura.


### 5.1.4 GRASP Low Coupling

#### Aplicación

Se evidencia en la separación entre:
* Controllers
* Services
* Repositories
* DTOs


#### Justificación

El objetivo de Low Coupling es reducir dependencias innecesarias entre componentes.

Por ejemplo: 

Los controladores no interactúan directamente con la base de datos, los servicios utilizan interfaces, y los DTOs desacoplan las entidades de las respuestas HTTP.

Esto facilita el mantenimiento, pruebas, reutilización y escalabilidad del sistema.


### 5.1.5 GRASP High Cohesion

#### Aplicación

Se evidencia en clases como:
* _TransactionRepository_
* _TransactionDto_
* _TransactionController_

#### Justificación

El patrón High Cohesion busca que cada clase tenga responsabilidades claras y relacionadas entre sí.

Por ejemplo:

* _TransactionRepository_ solo realiza consultas y persistencia.
* _TransactionDto_ únicamente transporta datos.
* _TransactionController_ únicamente coordina solicitudes HTTP.

Esto mejora la claridad y la mantenibilidad del sistema.


## Aplicación potencial de los patrones GRASP restantes

### Creator

Podría aplicarse creando una clase especializada encargada de construir objetos _Transaction_, centralizando la lógica de creación y evitando duplicación de código.

### Indirection

Podría fortalecerse mediante servicios intermediarios para desacoplar aún más controladores y lógica de negocio, especialmente en procesos de autenticación y notificaciones.

### Polymorphism

Podría implementarse creando diferentes estrategias para tipos de transacciones evitando estructuras condicionales complejas.

### Protected Variations

Podría reforzarse utilizando más interfaces y abstracciones para proteger el sistema frente a cambios futuros en persistencia, autenticación o lógica financiera.

## Demostración del uso efectivo de GRASP

La aplicación demuestra un uso efectivo de patrones GRASP mediante:

* Separación clara de responsabilidades.
* Reducción del acoplamiento entre componentes.
* Alta cohesión entre clases.
* Correcta distribución de la lógica de negocio.

Ejemplos prácticos incluyen:

* Delegación de solicitudes HTTP desde _TransactionController_.
* Cálculo de balances en _TransactionServiceImpl_.
* Encapsulamiento de procesos complejos mediante _ExpenseFacade_.
* Consultas especializadas dentro de _TransactionRepository_.

Esto permitió desarrollar una arquitectura más modular, mantenible y escalable.

---

## 5.2 Patrones GoF

Los patrones de diseño GoF (Gang of Four) representan soluciones reutilizables para problemas recurrentes de diseño de software orientado a objetos. Su utilización facilita la extensibilidad, reutilización y mantenibilidad de los sistemas mediante la aplicación de estructuras de diseño ampliamente reconocidas en la ingeniería de software (_Gamma, Helm, Johnson & Vlissides, 1994_). 

## Aplicación de patrones GoF en el sistema

La aplicación implementa distintos patrones GoF con el objetivo de mejorar la modularidad, mantenibilidad, extensibilidad y organización del sistema financiero desarrollado en Spring Boot.

Se aplicaron patrones pertenecientes a distintas categorías: estructurales, comportamentales y creacionales.

### 5.2.1 Patrón creacional Factory Method

#### Aplicación

El patrón Factory Method fue implementado mediante: _TransactionFactory_ y _TransactionFactoryImpl_

Su propósito es encapsular la creación de objetos _Transaction_, centralizando la lógica de construcción y evitando que los servicios creen entidades directamente.

#### Modelo antes de aplicar Factory Method

Inicialmente, el servicio construía directamente las transacciones:

<img width="311" height="184" alt="Diagrama sin Factory Method" src="https://github.com/user-attachments/assets/debc0869-c0c4-4b63-9cc6-317464c180fd" />

El servicio asumía:
* La lógica de negocio.
* La construcción completa del objeto.

Esto aumentaba:
* La responsabilidad del servicio.
* La duplicación de código.
* El acoplamiento con la construcción de entidades.

#### Modelo después de aplicar Factory Method

Con la implementación del patrón:

<img width="451" height="604" alt="Diagrama con Factory Method" src="https://github.com/user-attachments/assets/24bdf057-6109-4d06-9365-51bccc4fba9a" />

Ahora el servicio delega la construcción del objeto a la fábrica(_TransactionFactory_)

La fábrica centraliza la creación de gastos y de ingresos.

Esto reduce la duplicación de código, brinda mayor cohesión en el servicio y mejora la mantenibilidad.

### 5.2.2 Patrón estructural Facade

#### Aplicación

El patrón Facade fue implementado mediante: _ExpenseFacade_ y _ExpenseFacadeImpl_

Su propósito es encapsular y simplificar el flujo de registro de gastos, ocultando al controlador la interacción entre múltiples subsistemas.


#### Modelo antes de aplicar Facade

Inicialmente el controlador gestionaba directamente múltiples servicios:

<img width="856" height="374" alt="Antes de facade" src="https://github.com/user-attachments/assets/42ef26ba-81af-4b9b-aaa8-026ac9411ad3" />

El controlador debía:
* Registrar el gasto.
* Validar información.
* Ejecutar manualmente la evaluación presupuestal.

Esto generaba:
* Mayor acoplamiento.
* Controladores más complejos.
* Menor mantenibilidad.		

#### Modelo después de aplicar Facade

Con la implementación del patrón:

<img width="842" height="604" alt="Diagrama con Facade" src="https://github.com/user-attachments/assets/07aa3ce6-4ee3-40fd-8818-d49aa4be26bb" />

El controlador únicamente interactúa con la fachada, y esta coordina internamente:
* Persistencia del gasto.
* Evaluación del presupuesto.
* Futuras operaciones relacionadas

Esto reduce el acoplamiento, simplifica el controlador, encapsula el flujo de gastos y organiza mejor las responsabilidades.


### 5.2.3 Patrón de comportamiento Strategy

#### Aplicación

El patrón Strategy fue implementado para encapsular diferentes comportamientos según el tipo de transacción.

Las clases involucradas son: _TransactionStrategy_, _IncomeStrategy_, _ExpenseStrategy_ y _TransactionProcessor_.


#### Modelo antes de aplicar Strategy

Inicialmente, el sistema gestionaba ingresos mediante llamadas directos a distintos métodos:

<img width="311" height="114" alt="Diagrama sin Strategy" src="https://github.com/user-attachments/assets/a60159c1-6930-4068-ad13-1ab7e6e5e90c" />

#### Modelo después de aplicar Strategy

Con la implementación del patrón:

<img width="717" height="823" alt="Diagrama con Strategy" src="https://github.com/user-attachments/assets/471a752a-2921-4b3f-97bd-1cc7661b2dfb" />

El _TransactionProcessor_ selecciona dinámicamente la estrategia adecuada dependiendo del tipo de transacción.

Esto elimina condicionales complejos, brinda mayor extensibilidad, mejor separación de comportamientos y mayor mantenibilidad al sistema.


## Otros patrones GoF pertinentes para el sistema

### Observer:

Sería útil para el sistema de alertas financieras.

Cuando se registre un gasto el sistema podría notificar automáticamente módulos de presupuestos, notificaciones o reportes.

Esto desacoplaría completamente las alertas del flujo principal.

### Template Method:

Podría aplicarse para estandarizar procesos financieros similares.

Por ejemplo validar transacción, persistir, generar auditoría, actualizar estadísticas.

Cada subtipo de transacción podría redefinir pasos específicos.

### Command

Permitirá encapsular operaciones financieras como objetos independientes.

Ejemplos:

* Registrar ingreso
* Registrar gasto

Esto facilitaría historial de operaciones y auditoría.

### Builder

Sería útil para construir objetos complejos como:

* Reportes financieros
* Balances anuales
* Estadísticas
* Respuestas compuestas

Evitaría constructores demasiado extensos.

### Singleton

Podría utilizarse para componentes globales del sistema como:

* Configuración financiera
* Caché de parámetros
* Administradores de sesiones

Garantizaría una única instancia compartida.

---
 
## 5.3 Antipatrones

Durante el desarrollo se identificaron y corrigieron varios antipatrones comunes. A continuación se presentan los tres principales con evidencia antes y después, y se mencionan estrategias para evitar cinco antipatrones adicionales.

### 5.3.1 God Class(Clase Dios)

**ANTES**: El controlador _TransactionController_ concentraba toda la lógica del sistema: recibía la solicitud HTTP, validaba datos, registraba la transacción, evaluaba el presupuesto, generaba alertas y retornaba la respuesta. Esto generaba una clase con múltiples responsabilidades, difícil de probar y mantener.

**DESPUÉS**: La lógica fue distribuida entre capas especializadas. El controlador únicamente recibe la solicitud y delega a _ExpenseFacade_. La fachada coordina _TransactionService_ (registro) y _AlertService_ (evaluación de presupuesto). Cada clase tiene una única responsabilidad, reduciendo el acoplamiento y facilitando las pruebas unitarias independientes.

**JUSTIFICACIÓN**: La aplicación del patrón Facade (GoF) y los principios GRASP Controller e Information Expert fue clave para eliminar este antipatrón. El resultado es un controlador de menos de 30 líneas frente al original de más de 100.

### 5.3.2  Magic Numbers (Números mágicos)

**ANTES**: El código de evaluación de presupuesto contenía condicionales con valores literales sin explicación, por ejemplo comparaciones directas con 0.8 para el umbral de alerta o con valores de tipo de transacción como strings literales 'INCOME' y 'EXPENSE' dispersos por el código.

**DESPUÉS**: Se creó el enum _TransactionType_ con los valores INCOME y EXPENSE, eliminando los strings literales. El umbral de alerta del 80% se declaró como constante con nombre descriptivo BUDGET_ALERT_THRESHOLD = 0.80 en la clase de configuración, con comentario explicativo sobre su propósito de negocio.

**JUSTIFICACIÓN**: Los números y strings mágicos dificultan el mantenimiento porque no documentan su propósito y requieren buscar en múltiples lugares si el valor cambia. El uso de enums y constantes nombradas hace el código autoexplicativo y centraliza el punto de cambio.

### 5.3.3 Anemic Domain Model (Modelo de dominio anémico)

**ANTES**: Las entidades del sistema (_User_, _Transaction_, _Category_, _Budget_) eran simples contenedores de datos con solo getters y setters, sin ningún comportamiento de negocio. Toda la lógica residía en los servicios, creando un modelo de dominio anémico.

**DESPUÉS**: Se incorporaron métodos de dominio relevantes en las entidades. Por ejemplo, Budget incluye el método _isExceeded(BigDecimal spent)_ que retorna verdadero si el gasto supera el límite, y _getUsagePercentage(BigDecimal spent)_ que calcula el porcentaje de ejecución. Transaction incluye el método _isExpense()_ para facilitar la clasificación. Esto enriquece el modelo y reduce la lógica duplicada en los servicios.

**JUSTIFICACIÓN**: Un modelo de dominio rico encapsula las reglas de negocio cerca de los datos que las rigen, siguiendo el principio Information Expert de GRASP. Aunque en aplicaciones Spring es común ver cierta anemia por la separación JPA/lógica, incorporar métodos de consulta simples mejora la cohesión sin comprometer la persistencia.

## Estrategias para evitar antipatrones adicionales

**Spaghetti Code**: Se evita mediante la arquitectura por capas bien definida y la revisión de código en pull requests antes de fusionar a la rama principal. Cada funcionalidad debe pasar por al menos una revisión de par antes de integrarse.

**Copy-Paste Programming**: Se mitiga extrayendo lógica repetida a métodos utilitarios o clases de servicio compartidas. El código duplicado se detecta en las revisiones de código y se refactoriza inmediatamente.

**Lava Flow (código muerto)**: Se controla mediante el uso de análisis estático con SonarLint en los IDEs de desarrollo. El código comentado o no utilizado se elimina en lugar de mantenerse como 'por si acaso'.

**Golden Hammer (usar siempre la misma solución)**: Se evita evaluando las herramientas según el problema específico. Por ejemplo, no todas las operaciones requieren una fachada; solo los flujos complejos con múltiples subsistemas justifican su uso.

**Hard Coding de configuración**: Se evita mediante el uso de _application.properties_ parametrizado con variables de entorno y el archivo _docker-compose.yml_ para la configuración de infraestructura, garantizando portabilidad entre entornos de desarrollo, pruebas y producción.







