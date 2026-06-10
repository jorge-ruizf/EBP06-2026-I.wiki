# Diseño Técnico y Arquitectura

## 4.1 Arquitectura del sistema

El sistema se implementará bajo una arquitectura en capas utilizando **Spring Boot** como framework principal y **PostgreSQL** como sistema de gestión de base de datos.

<img width="1057" height="672" alt="Diagrama de Despliegue" src="https://github.com/user-attachments/assets/be572a4f-18b9-416c-b289-67e27e4e2694" />

El diagrama representa la infraestructura de la aplicación desplegada mediante Docker Engine sobre una máquina host. La arquitectura está compuesta por tres contenedores principales: _EBP06_frontend_, encargado de servir la aplicación web mediante Nginx y el frontend construido con Vite, expuesto al cliente a través del puerto HTTP:3000; _ebp06_backend_, que ejecuta la lógica de negocio y la API REST desarrollada con Spring Boot 3.2.3 y Java 17 sobre el puerto HTTP:8080; y ebp06_db, correspondiente a una instancia de PostgreSQL 15, cuya información se almacena persistentemente en el volumen _ebp06_data_.

El flujo de comunicación se realiza de manera que el cliente web accede inicialmente al frontend mediante HTTP:3000, y este se encarga de consumir la API del backend a través de HTTP:8080. Finalmente, el backend establece comunicación con la base de datos mediante JDBC:5432 para la gestión y persistencia de la información.

### Capas principales

* **Controller**: recibe las solicitudes HTTP y expone los endpoints de la API.
* **Service**: contiene la lógica de negocio del sistema.
* **Repository**: gestiona el acceso a la base de datos.
* **Entity / Model**: representa las entidades del dominio.
* **DTO (Data Transfer Object)**: define los objetos de entrada y salida de la API.
* **Mapper**: transforma entidades a DTOs y viceversa.

### Justificación de la arquitectura

Esta arquitectura permite:

* separar responsabilidades;
* facilitar el mantenimiento del código;
* mejorar la escalabilidad del sistema;
* permitir pruebas unitarias más claras;
* reducir el acoplamiento entre componentes.

### Tecnologías principales

* Backend: Spring Boot
* Base de datos: PostgreSQL
* Testing: JUnit / Mockito
* Documentación API: Swagger / OpenAPI
* Testing de endpoints: Postman

---

## 4.2 Diseño estático — Diagrama de clases

<img width="1276" height="825" alt="Diagrama de clases" src="https://github.com/user-attachments/assets/6e48ed62-8228-4f98-a142-059ba4e3f9f7" />

https://drive.google.com/file/d/1RxYwx1BFAqqnu07EGNzAwF1WKN7DpOJa/view?usp=sharing

El diagrama representa la estructura estática de la aplicación, mostrando las clases que conforman cada uno de los módulos funcionales, sus atributos, operaciones y las relaciones existentes entre ellas.

La arquitectura se encuentra organizada en diferentes capas siguiendo una separación clara de responsabilidades. En la capa de presentación se encuentran los controladores encargados de recibir las solicitudes de los usuarios y exponer los servicios mediante la API REST. La capa de negocio está conformada por servicios, fachadas, estrategias, fábricas y procesadores que implementan la lógica funcional del sistema. La capa de persistencia contiene los repositorios responsables del acceso a los datos almacenados en la base de datos. Finalmente, la capa de dominio está representada por las entidades principales del sistema y los objetos de transferencia de datos (DTOs) utilizados para la comunicación entre capas.

El modelo incluye los módulos de autenticación y seguridad, gestión de usuarios, transacciones financieras, presupuestos, categorías, alertas, reportes, recomendaciones, balances y logros, así como los componentes de soporte necesarios para la administración de sesiones, recuperación de contraseñas y notificaciones.

Dentro del diagrama también se representan las relaciones entre las diferentes clases e interfaces, permitiendo visualizar el flujo de responsabilidades y la interacción entre los distintos componentes del sistema. Asimismo, se incluyen los elementos necesarios para evidenciar la aplicación de principios de diseño orientado a objetos y mecanismos de extensibilidad utilizados durante el desarrollo.

Debido al tamaño y complejidad del sistema, el diagrama integra tanto las clases del dominio como los componentes de infraestructura y lógica de negocio, proporcionando una visión completa de la arquitectura implementada y de las dependencias existentes entre sus diferentes módulos.


---

## 4.3 Diseño dinámico — Diagramas de secuencia

Los diagramas de secuencia permiten representar el comportamiento dinámico del sistema, mostrando el intercambio de mensajes entre los actores y los diferentes componentes involucrados en cada proceso.

Para cada funcionalidad del sistema se presentan dos perspectivas complementarias:

**Diagrama de secuencia de caja negra:** muestra únicamente la interacción entre los actores externos y el sistema, sin revelar detalles internos de implementación. Su objetivo es representar el comportamiento observable desde el punto de vista del usuario.

**Diagrama de secuencia de caja blanca:** muestra la colaboración entre los objetos y componentes internos que participan en la ejecución de la funcionalidad. Este tipo de diagrama permite visualizar el flujo de mensajes, la lógica interna y las responsabilidades de cada elemento del sistema.

A continuación, se presentan los diagramas correspondientes a las principales funcionalidades del sistema financiero.

### 4.3.1 Módulo de Gestión de Usuarios y Seguridad

#### 4.3.1.1 Registro de Usuario

#### Diagrama Caja Negra

<img width="476" height="339" alt="Registro de Usuario Caja Negra" src="https://github.com/user-attachments/assets/1619226e-621b-4f44-8765-a5d3651c15a5" />

El diagrama representa la interacción externa entre el usuario y el sistema durante el proceso de registro de una nueva cuenta.

El flujo inicia cuando el usuario envía la información requerida para el registro, incluyendo nombre, correo electrónico, nombre de usuario y contraseña. El sistema recibe la solicitud, valida los datos ingresados, registra al nuevo usuario y almacena la información correspondiente.

Finalmente, el sistema devuelve una confirmación indicando que el registro fue realizado correctamente junto con los datos básicos del usuario creado.

El diagrama muestra únicamente la comunicación observable entre el usuario y el sistema, sin exponer los componentes internos que participan en el proceso

#### Diagrama Caja Blanca

<img width="1021" height="591" alt="Registro de Usuario Caja Blanca" src="https://github.com/user-attachments/assets/c13a837e-8fe4-460b-bc72-35f0bfc53419" />

El flujo inicia cuando el usuario envía una solicitud de registro al AuthController. Antes de crear la cuenta, el controlador consulta a UserLookup para verificar si ya existe un usuario registrado con el nombre de usuario proporcionado.

Si el usuario no existe, el AuthController delega la creación de la cuenta a UserServiceImpl. Durante este proceso, el servicio solicita a PasswordEncoder el cifrado de la contraseña ingresada para garantizar su almacenamiento seguro.

Una vez obtenida la contraseña cifrada, UserServiceImpl construye la entidad correspondiente y la persiste mediante UserRepository. Después de almacenar la información, el repositorio retorna la entidad creada al servicio.

Finalmente, el servicio transforma la información persistida en un UserDto, el cual es retornado al AuthController, y posteriormente enviado como respuesta al usuario que realizó el registro.

#### 4.3.1.2 Autenticación

#### Diagrama Caja Negra

<img width="381" height="327" alt="Autenticacion Caja Negra" src="https://github.com/user-attachments/assets/ecd84979-7715-4dbd-8f09-8c2ceac4c781" />

El diagrama representa la interacción externa entre el usuario y el sistema financiero durante el proceso de autenticación.

El usuario envía sus credenciales de acceso al sistema mediante una solicitud de inicio de sesión. Posteriormente, el sistema valida la información ingresada y genera un token JWT que es retornado junto con la información básica del usuario autenticado.

El diagrama muestra únicamente la comunicación observable entre el actor y el sistema, sin exponer detalles internos de implementación.

#### Diagrama Caja Blanca

<img width="993" height="451" alt="Autenticacion Caja Blanca" src="https://github.com/user-attachments/assets/6b898edf-3013-4446-ba02-f77b697cec44" />

El diagrama de secuencia de caja blanca representa la colaboración interna entre los objetos involucrados en el proceso de autenticación del sistema.

El flujo inicia cuando el usuario envía sus credenciales al AuthController. El controlador consulta el usuario mediante UserLookup utilizando el nombre de usuario ingresado.

Posteriormente, el controlador utiliza PasswordEncoder para validar la contraseña proporcionada contra la contraseña almacenada de forma segura.

Si las credenciales son válidas, el AuthController solicita a JwtService la generación de un token JWT asociado al usuario autenticado.

Finalmente, el token generado y la información básica del usuario son retornados como respuesta al cliente.

#### 4.3.1.3 Actualización de Perfil

#### Diagrama Caja Negra

<img width="381" height="327" alt="Actualización Perfil Caja Negra" src="https://github.com/user-attachments/assets/326bab16-f921-4f99-8a24-edf31500726a" />

El diagrama representa la interacción externa entre el usuario y el sistema durante el proceso de actualización de la información personal de la cuenta.

El flujo inicia cuando el usuario envía una solicitud de actualización de perfil proporcionando los datos que desea modificar, como nombre completo, correo electrónico y moneda de preferencia. El sistema recibe la información, realiza las validaciones correspondientes y actualiza los datos almacenados del usuario.

Una vez completada la actualización, el sistema devuelve la información actualizada del perfil como confirmación de la operación realizada.

El diagrama muestra únicamente la comunicación observable entre el usuario y el sistema, sin exponer los componentes internos involucrados en el procesamiento de la solicitud.

#### Diagrama Caja Blanca

<img width="993" height="551" alt="Actualización Perfil Caja Blanca" src="https://github.com/user-attachments/assets/0f2000ce-a466-4198-b698-3ec883ba3fa1" />

El diagrama de secuencia de caja blanca representa la colaboración interna entre los componentes involucrados en la actualización del perfil de usuario.

El flujo inicia cuando el usuario envía una solicitud de actualización al UserController. Antes de procesar la operación, el controlador consulta a RateLimitingService para verificar si el usuario tiene permitido realizar la acción y evitar un número excesivo de solicitudes en un corto período de tiempo.

Si la validación es satisfactoria, el controlador delega la actualización a UserServiceImpl, enviando el nombre de usuario autenticado y la información recibida en la solicitud.

Posteriormente, UserServiceImpl consulta a UserRepository para recuperar la información actual del usuario mediante su nombre de usuario. Una vez obtenida la entidad correspondiente, el servicio actualiza los atributos modificables del perfil, como el nombre completo, correo electrónico y moneda configurada.

Después de aplicar los cambios, el servicio persiste la información actualizada mediante UserRepository. El repositorio retorna la entidad almacenada y el servicio la transforma en un objeto UserDto que contiene los datos actualizados del usuario.

Finalmente, el UserDto es retornado al UserController, el cual envía la respuesta al usuario confirmando la actualización exitosa de su perfil.

#### 4.3.1.4 Cambio de contraseña

#### Diagrama Caja Negra

<img width="593" height="321" alt="Cambiar Contraseña Caja Negra" src="https://github.com/user-attachments/assets/783e976d-ae3a-4c21-8853-5960f0d19add" />

El diagrama representa la interacción externa entre el usuario y el sistema durante el proceso de cambio de contraseña.

El flujo inicia cuando el usuario envía una solicitud proporcionando su contraseña actual y la nueva contraseña que desea establecer. El sistema recibe la información, verifica la validez de las credenciales proporcionadas y realiza la actualización de la contraseña asociada a la cuenta.

Una vez completada la operación, el sistema envía una notificación informando que la contraseña fue modificada exitosamente y devuelve una confirmación al usuario.

El diagrama muestra únicamente la comunicación observable entre el usuario y el sistema, sin exponer los componentes internos involucrados en la validación, actualización y notificación del cambio realizado.

#### Diagrama Caja Blanca

<img width="1101" height="461" alt="Cambiar Contraseña Caja Blanca" src="https://github.com/user-attachments/assets/fa2b3b27-4663-4403-bffe-7489c9b1af92" />

El diagrama de secuencia de caja blanca representa la colaboración interna entre los componentes involucrados en el proceso de cambio de contraseña.

El flujo inicia cuando el usuario envía una solicitud de cambio de contraseña al UserController, proporcionando su contraseña actual y la nueva contraseña deseada. El controlador obtiene la identidad del usuario autenticado y delega la operación a UserServiceImpl.

Dentro del servicio, se recupera la información del usuario desde el repositorio correspondiente y se verifica que la contraseña actual coincida con la contraseña almacenada de forma segura. Adicionalmente, se valida que el usuario no se encuentre temporalmente bloqueado debido a múltiples intentos fallidos de cambio de contraseña.

Si las validaciones son satisfactorias, el servicio genera una versión cifrada de la nueva contraseña y actualiza la información del usuario en la base de datos. Posteriormente, UserServiceImpl solicita a NotificationService el envío de una notificación informando que la contraseña ha sido modificada correctamente.

Para realizar el envío del correo electrónico, NotificationService utiliza JavaMailSender, el cual se encarga de transmitir el mensaje al servidor de correo configurado.

Finalmente, el proceso concluye devolviendo una respuesta exitosa al UserController, que retorna al usuario una confirmación de que la contraseña fue actualizada correctamente.

### 4.3.2 Módulo de Gestión de Transacciones

#### 4.3.2.1 Registrar Gasto

#### Diagrama Caja Negra

<img width="475" height="321" alt="Registrar Gasto Caja Negra" src="https://github.com/user-attachments/assets/20a1eafd-0c8e-44c7-b95f-bfd54121ebd5" />

El diagrama representa la interacción externa entre el usuario y el sistema durante el proceso de registro de un gasto.

El flujo inicia cuando el usuario proporciona la información correspondiente al gasto, incluyendo el monto, la descripción y la categoría asociada. El sistema recibe los datos, realiza las validaciones necesarias y registra la transacción financiera.

Posteriormente, el sistema actualiza la información financiera relacionada con el usuario y evalúa el estado del presupuesto asociado a la categoría del gasto registrado.

Finalmente, el sistema devuelve una confirmación indicando que el gasto fue registrado correctamente.

El diagrama muestra únicamente la comunicación observable entre el usuario y el sistema, sin exponer los componentes internos involucrados en el procesamiento de la transacción.

#### Diagrama Caja Blanca

<img width="2511" height="811" alt="Registrar Gasto Caja Blanca" src="https://github.com/user-attachments/assets/3fbab319-5894-45a5-9bc5-eb878696e290" />

El diagrama de secuencia de caja blanca representa la colaboración interna entre los componentes involucrados en el proceso de registro de un gasto.

El flujo inicia cuando el usuario envía una solicitud de registro de gasto al TransactionController. El controlador delega la operación al TransactionProcessor, indicando que se trata de una transacción de tipo gasto (EXPENSE).

Posteriormente, TransactionProcessor selecciona la estrategia correspondiente mediante ExpenseStrategy, la cual delega el procesamiento al componente ExpenseFacadeImpl.

A continuación, ExpenseFacadeImpl solicita a TransactionServiceImpl la creación de la transacción. El servicio obtiene la información del usuario autenticado y utiliza TransactionFactoryImpl para construir la entidad Transaction con los datos recibidos y el tipo de transacción correspondiente.

Una vez creada la entidad, TransactionServiceImpl la persiste mediante TransactionRepository. Después de almacenar exitosamente la transacción, el servicio publica un evento TransactionSavedEvent utilizando ApplicationEventPublisher, permitiendo que otros módulos del sistema reaccionen de forma desacoplada al registro realizado.

Posteriormente, ExpenseFacadeImpl invoca a AlertServiceImpl para evaluar el estado del presupuesto asociado al gasto registrado. Para ello, el servicio consulta la información presupuestaria mediante BudgetRepository, calcula el porcentaje de utilización del presupuesto y determina si corresponde generar una alerta preventiva o de sobrepaso de límite.

Finalmente, el resultado de la operación es transformado en un TransactionDto, el cual es retornado a través de ExpenseStrategy, TransactionProcessor y TransactionController, enviando al usuario la confirmación del registro exitoso del gasto.

#### 4.3.2.2 Registrar Ingreso

#### Diagrama Caja Negra

<img width="467" height="301" alt="Registrar Ingreso Caja Negra" src="https://github.com/user-attachments/assets/949b17af-7522-49ef-b9b8-54efb4573128" />

El diagrama representa la interacción externa entre el usuario y el sistema durante el proceso de registro de un ingreso financiero.

El flujo inicia cuando el usuario proporciona la información correspondiente al ingreso, incluyendo el monto y la descripción asociada. El sistema recibe la solicitud, valida la información suministrada y registra el nuevo movimiento financiero.

Posteriormente, el sistema actualiza la información financiera del usuario para reflejar el ingreso registrado y recalcula los valores asociados al balance general.

Finalmente, el sistema devuelve una confirmación indicando que el ingreso fue registrado exitosamente.

El diagrama muestra únicamente la comunicación observable entre el usuario y el sistema, sin exponer los componentes internos que participan en la ejecución del proceso.

#### Diagrama Caja Blanca

<img width="1691" height="616" alt="Registrar Ingreso Caja Blanca" src="https://github.com/user-attachments/assets/e4e76a23-3c4d-4419-aa5b-1ddb28c0c0e4" />

El diagrama de secuencia de caja blanca representa la colaboración interna entre los componentes involucrados en el proceso de registro de un ingreso.

El flujo inicia cuando el usuario envía una solicitud de registro de ingreso al TransactionController. El controlador delega la operación al TransactionProcessor, indicando que la transacción corresponde al tipo INCOME.

Posteriormente, TransactionProcessor selecciona la estrategia adecuada mediante IncomeStrategy, la cual delega la operación a TransactionServiceImpl para realizar el registro de la transacción.

Dentro del servicio, se determina el usuario asociado a la operación y se solicita a TransactionFactoryImpl la construcción de la entidad Transaction utilizando la información recibida y el tipo de transacción correspondiente. Una vez creada la entidad, el servicio persiste la información mediante TransactionRepository.

Después de almacenar exitosamente la transacción, TransactionServiceImpl publica un evento TransactionSavedEvent utilizando ApplicationEventPublisher. Este mecanismo permite que otros módulos del sistema reaccionen al registro realizado sin generar dependencias directas con el módulo de transacciones.

Finalmente, el servicio transforma la información persistida en un objeto TransactionDto, el cual es retornado a través de IncomeStrategy, TransactionProcessor y TransactionController, enviando al usuario la confirmación del registro exitoso del ingreso.

#### 4.3.2.3 Consultar Balance

#### Diagrama Caja Negra

<img width="457" height="301" alt="Consultar Balance Caja Negra" src="https://github.com/user-attachments/assets/aceebfe7-8982-433d-b063-b012922c50c4" />

El diagrama representa la interacción externa entre el usuario y el sistema financiero durante el proceso de consulta del balance general.

El usuario solicita la consulta del balance actual mediante una petición al sistema. A continuación, el sistema obtiene la información de ingresos y gastos registrados por el usuario, realiza el cálculo correspondiente y devuelve como resultado el balance disponible.

El diagrama muestra únicamente la comunicación observable entre el usuario y el sistema, sin exponer los componentes internos ni la lógica utilizada para realizar el cálculo.

#### Diagrama Caja Blanca

<img width="1011" height="571" alt="Consultar Balance Caja Blanca" src="https://github.com/user-attachments/assets/45e0adc2-3928-4736-8bcf-2b3e5066f677" />

El diagrama de secuencia de caja blanca representa la colaboración interna entre los componentes involucrados en el proceso de consulta del balance.

El flujo inicia cuando el usuario realiza una solicitud al endpoint de consulta de balance. La petición es recibida por TransactionController, el cual delega la operación al método getBalance() de TransactionServiceImpl.

Posteriormente, TransactionServiceImpl obtiene la información del usuario autenticado consultando UserLookup mediante el nombre de usuario almacenado en el contexto de seguridad.

Una vez identificado el usuario, el servicio consulta en TransactionRepository la suma total de las transacciones de tipo ingreso mediante el método sumByTypeAndUser(INCOME, userId) y recibe el valor correspondiente.

De forma similar, realiza una segunda consulta utilizando sumByTypeAndUser(EXPENSE, userId) para obtener el total de gastos registrados por el usuario.

Con ambos valores disponibles, TransactionServiceImpl calcula internamente el balance realizando la diferencia entre ingresos y gastos.

Finalmente, el balance calculado es retornado al controlador, que responde al cliente con una respuesta HTTP satisfactoria que contiene el valor del balance actual.

### 4.3.3 Módulo de Reportes y Análisis Financiero

#### 4.3.3.1 Generar Reporte

#### Diagrama Caja Negra

<img width="486" height="301" alt="Generar Reporte Caja Negra" src="https://github.com/user-attachments/assets/7cb3ed27-f824-44eb-9064-f9224680e31d" />

El diagrama representa la interacción externa entre el usuario y el sistema financiero durante el proceso de generación de reportes de movimientos.

El usuario solicita un reporte indicando el tipo de transacciones que desea consultar y el rango de fechas correspondiente. El sistema valida la información recibida, obtiene los movimientos registrados que cumplen los criterios de búsqueda y realiza los cálculos necesarios para consolidar la información.

Finalmente, el sistema genera el reporte y lo devuelve al usuario con los totales calculados y el detalle de las transacciones encontradas.

El diagrama muestra únicamente la interacción observable entre el usuario y el sistema, sin exponer la lógica interna utilizada para obtener y procesar la información.

#### Diagrama Caja Blanca

<img width="1091" height="571" alt="Generar Reporte Caja Blanca" src="https://github.com/user-attachments/assets/60e0f9c1-ae6d-46c5-ba12-0d04329d1ec8" />

El diagrama de secuencia de caja blanca representa la colaboración interna entre los componentes involucrados en el proceso de generación de reportes.

El flujo inicia cuando el usuario realiza una solicitud al endpoint de generación de reportes. La petición es recibida por ReportController, que delega el procesamiento al método generateTransactionReport(type, startDate, endDate) de ReportServiceImpl.

Inicialmente, ReportServiceImpl valida que la fecha inicial no sea posterior a la fecha final. Posteriormente, obtiene el usuario autenticado consultando UserLookup mediante el nombre de usuario almacenado en el contexto de seguridad.

Una vez identificado el usuario, el servicio consulta las transacciones almacenadas en TransactionRepository utilizando el rango de fechas recibido. Dependiendo del tipo solicitado, la consulta puede recuperar únicamente ingresos, únicamente gastos o todas las transacciones del período seleccionado.

La lista de transacciones obtenida es recorrida para transformar cada entidad Transaction en un objeto TransactionDto mediante el método toDto(transaction).

Posteriormente, el servicio calcula los totales de ingresos, gastos y balance correspondientes al período consultado. Con esta información construye un objeto ReportResponseDto, incorporando además los datos generales del usuario y el detalle de las transacciones recuperadas.

Finalmente, el objeto ReportResponseDto es retornado a ReportController, que responde al cliente con una respuesta HTTP satisfactoria que contiene el reporte generado.

#### 4.3.3.2 Obtener Recomendaciones

#### Diagrama Caja Negra

<img width="508" height="301" alt="Recomendaciones Caja Negra" src="https://github.com/user-attachments/assets/81897d83-a183-4b4c-aead-902dc716c98f" />

El diagrama representa la interacción externa entre el usuario y el sistema financiero durante el proceso de obtención de recomendaciones personalizadas.

El usuario solicita recomendaciones financieras al sistema. A partir del historial de gastos registrado, el sistema analiza la información disponible, identifica patrones de consumo y genera sugerencias orientadas a mejorar la gestión financiera del usuario.

Finalmente, las recomendaciones generadas son enviadas al usuario como respuesta a la solicitud realizada.

El diagrama muestra únicamente la interacción observable entre el usuario y el sistema, sin exponer los componentes internos ni los algoritmos utilizados para generar las recomendaciones.

#### Diagrama Caja Blanca

<img width="1091" height="611" alt="Recomendaciones Caja Blanca" src="https://github.com/user-attachments/assets/616e12a6-a40d-478b-a54f-18660af3e327" />

El diagrama de secuencia de caja blanca representa la colaboración interna entre los componentes involucrados en el proceso de generación de recomendaciones financieras.

El flujo inicia cuando el usuario realiza una solicitud al endpoint de recomendaciones. La petición es recibida por RecommendationController, que delega el procesamiento al método getRecommendations() de RecommendationService.

Inicialmente, RecommendationService obtiene la información del usuario autenticado consultando UserLookup mediante el nombre de usuario almacenado en el contexto de seguridad.

Una vez identificado el usuario, el servicio consulta en TransactionRepository las transacciones de tipo gasto correspondientes al mes actual mediante el método findByUserIdAndTypeAndDateBetweenOrderByDateDesc(...).

La lista de gastos obtenida es analizada internamente agrupando las transacciones por categoría. Posteriormente, el sistema identifica la categoría con mayor valor acumulado de gasto durante el período analizado.

Con la categoría de mayor gasto identificada, el servicio genera un mensaje personalizado utilizando el método generateMessageForCategory(category) y construye los objetos RecommendationDto que serán enviados como respuesta.

Finalmente, la lista de recomendaciones generadas es retornada al controlador, que responde al cliente con una respuesta HTTP satisfactoria que contiene las recomendaciones financieras personalizadas.

### 4.3.4 Módulo de Gestión de Presupuestos

#### 4.3.4.1 Creación de Presupuestos

#### Diagrama Caja Negra

<img width="450" height="301" alt="Crear presupuesto Caja Negra" src="https://github.com/user-attachments/assets/1263a235-97b0-4a3e-a41d-b878e67ec605" />

El diagrama representa la interacción externa entre el usuario y el sistema financiero durante el proceso de creación de un presupuesto.

El usuario registra la información del presupuesto indicando su nombre, límite de gasto, categoría asociada y período de vigencia. El sistema valida la información recibida y registra el nuevo presupuesto en la plataforma.

Finalmente, el sistema confirma al usuario que el presupuesto fue creado correctamente y devuelve la información registrada.

El diagrama muestra únicamente la interacción observable entre el usuario y el sistema, sin exponer los componentes internos ni la lógica utilizada para almacenar la información.

#### Diagrama Caja Blanca

<img width="1011" height="471" alt="Crear Presupuesto Caja Blanca" src="https://github.com/user-attachments/assets/a955c96e-ada6-4c99-98e1-99d73c6685ce" />

El diagrama de secuencia de caja blanca representa la colaboración interna entre los componentes involucrados en el proceso de creación de presupuestos.

El flujo inicia cuando el usuario envía una solicitud de creación de presupuesto al sistema. La petición es recibida por BudgetController, que delega la operación al método create(dto) de BudgetServiceImpl.

Inicialmente, BudgetServiceImpl valida que el valor límite del presupuesto sea mayor que cero. Posteriormente, obtiene la información del usuario autenticado consultando UserLookup mediante el nombre de usuario almacenado en el contexto de seguridad.

Con la información del usuario disponible, el servicio construye la entidad Budget, asignando los datos recibidos en la solicitud, incluyendo nombre, límite de gasto, mes, año y categoría asociada cuando ésta ha sido proporcionada.

A continuación, el presupuesto es persistido mediante el método save(budget) de BudgetRepository, que almacena la información en la base de datos y retorna la entidad registrada.

Finalmente, BudgetServiceImpl transforma la entidad almacenada en un objeto BudgetDto, el cual es retornado al controlador. El BudgetController responde al cliente con una respuesta HTTP satisfactoria que contiene la información del presupuesto creado.

#### 4.3.4.2 Consulta de Presupuestos

#### Diagrama Caja Negra

<img width="450" height="301" alt="Consultar presupuesto Caja Negra" src="https://github.com/user-attachments/assets/a8306089-8dde-4523-8f28-59bae7221b3d" />

El diagrama representa la interacción externa entre el usuario y el sistema financiero durante el proceso de consulta de presupuestos.

El usuario solicita la visualización de los presupuestos registrados en su cuenta. El sistema recupera la información asociada al usuario autenticado y genera una lista con los presupuestos disponibles.

Finalmente, la lista de presupuestos es enviada al usuario como respuesta a la solicitud realizada.

El diagrama muestra únicamente la interacción observable entre el usuario y el sistema, sin exponer los componentes internos ni los mecanismos utilizados para recuperar la información.

#### Diagrama Caja Blanca

<img width="1011" height="481" alt="Consultar Presupuesto Caja Blanca" src="https://github.com/user-attachments/assets/80f287c2-076a-485b-99e0-7b54a5b6c495" />

El diagrama de secuencia de caja blanca representa la colaboración interna entre los componentes involucrados en el proceso de consulta de presupuestos.

El flujo inicia cuando el usuario realiza una solicitud al endpoint de consulta de presupuestos. La petición es recibida por BudgetController, que obtiene el nombre del usuario autenticado desde el contexto de seguridad y consulta a UserLookup mediante el método findByUsername(username).

Una vez identificado el usuario, el controlador invoca el método findByUserId(userId) de BudgetServiceImpl, enviando el identificador del usuario autenticado.

Posteriormente, BudgetServiceImpl consulta a BudgetRepository mediante el método findByUserId(userId) para recuperar todos los presupuestos asociados al usuario.

El repositorio retorna una lista de entidades Budget, las cuales son transformadas por el servicio en una lista de objetos BudgetDto que contienen únicamente la información necesaria para la respuesta.

Finalmente, la lista de presupuestos es retornada al controlador, que responde al cliente con una respuesta HTTP satisfactoria que contiene todos los presupuestos registrados para el usuario autenticado.

### 4.3.5 Módulo de Gamificación y Motivación Financiera

#### 4.3.5.1 Desbloqueo de Logros

#### Diagrama Caja Negra

<img width="547" height="291" alt="Logros Caja Negra" src="https://github.com/user-attachments/assets/cf5d26d5-656e-485c-a0d7-7eb6c7a86cd2" />

El diagrama representa la interacción externa entre el usuario y el sistema financiero durante el proceso de actualización automática de logros.

El flujo inicia cuando el usuario registra una nueva transacción en el sistema. Posteriormente, el sistema verifica los logros disponibles y el estado actual del usuario con el fin de determinar si se cumplen las condiciones necesarias para obtener nuevos reconocimientos.

Finalmente, el sistema actualiza el estado de los logros y completa el proceso asociado al registro de la transacción.

El diagrama muestra únicamente la comunicación observable entre el usuario y el sistema, sin exponer los componentes internos involucrados en la evaluación y asignación de logros.

#### Diagrama Caja Blanca

<img width="2191" height="741" alt="Logros Caja Blanca" src="https://github.com/user-attachments/assets/df57ddda-8c4a-4c45-8049-3f7d3d0b8547" />

El diagrama de secuencia de caja blanca representa la colaboración interna entre los componentes involucrados en la evaluación automática de logros después del registro de una transacción.

El flujo inicia cuando el usuario envía una solicitud de registro de ingreso al TransactionController. El controlador delega el procesamiento al componente TransactionProcessor, el cual selecciona la estrategia correspondiente mediante IncomeStrategy.

Posteriormente, IncomeStrategy invoca el método create(dto) de TransactionServiceImpl, responsable de gestionar la creación de la transacción. El servicio persiste la información utilizando TransactionRepository, obteniendo como resultado una transacción almacenada correctamente.

Una vez registrada la transacción, TransactionServiceImpl publica un evento TransactionSavedEvent mediante ApplicationEventPublisher. Este evento es recibido por AchievementService, que inicia el proceso de evaluación de logros del usuario.

Durante la evaluación, AchievementService consulta el balance mensual del usuario a través de BalanceService, obteniendo la información financiera necesaria para verificar las condiciones asociadas a los distintos logros disponibles.

Posteriormente, el servicio consulta el catálogo de logros mediante AchievementRepository, recuperando la información del logro que corresponde a las condiciones evaluadas.

Finalmente, cuando se determina que el usuario cumple los requisitos establecidos, AchievementService registra el logro obtenido mediante UserAchievementRepository, almacenando la relación entre el usuario y el logro alcanzado.

El proceso concluye con la persistencia del nuevo logro, permitiendo actualizar el progreso del usuario dentro del sistema sin afectar el flujo principal de registro de transacciones.

#### 4.3.5.2 Consulta de Logros

#### Diagrama Caja Negra

<img width="500" height="291" alt="Consultar Logros Caja Negra" src="https://github.com/user-attachments/assets/b9fc1e42-10b7-41b0-8e27-7960395693e4" />

El diagrama representa la interacción externa entre el usuario y el sistema financiero durante el proceso de consulta de logros.

El flujo inicia cuando el usuario solicita la visualización de sus logros registrados en el sistema. Posteriormente, el sistema obtiene la información correspondiente a los logros asociados al usuario y su estado actual.

Finalmente, el sistema retorna una lista de logros con su información y estado correspondiente para que el usuario pueda consultar su progreso dentro de la aplicación.

El diagrama muestra únicamente la comunicación observable entre el usuario y el sistema, sin exponer los procesos internos utilizados para recuperar y construir la información de los logros.

#### Diagrama Caja Blanca

<img width="1171" height="541" alt="Consultar Logros Caja Blanca" src="https://github.com/user-attachments/assets/27f9701d-1a31-453b-ae28-852fb61a2207" />

El diagrama de secuencia de caja blanca representa la colaboración interna entre los componentes involucrados en el proceso de consulta de logros del usuario.

El flujo inicia cuando el usuario realiza una solicitud al endpoint GET /api/achievements. La petición es recibida por AchievementController, que invoca el método getAchievementsForCurrentUser() de AchievementService.

Posteriormente, AchievementService consulta la información del usuario autenticado mediante UserLookup, utilizando el nombre de usuario almacenado en el contexto de seguridad. Como resultado, se obtiene la información del usuario que realiza la consulta.

A continuación, el servicio consulta el catálogo completo de logros mediante AchievementRepository, ejecutando la operación findAll(), la cual retorna la lista de logros disponibles en el sistema.

Posteriormente, AchievementService consulta los logros obtenidos por el usuario mediante UserAchievementRepository, utilizando el identificador del usuario a través de la operación findByUserId(userId). Como resultado, se obtiene la lista de logros que han sido desbloqueados por dicho usuario.

Con la información obtenida, el servicio ejecuta internamente el proceso buildAchievementList(user), encargado de construir la lista final de logros, incluyendo el estado de cada uno de ellos, como si se encuentra desbloqueado, la fecha de obtención y si corresponde al logro activo del usuario.

Finalmente, AchievementService retorna una lista de objetos AchievementDto al controlador, y AchievementController responde al cliente con la información consolidada de los logros asociados al usuario autenticado.

---

## 4.4 Decisiones técnicas clave

### Persistencia

* Uso de PostgreSQL por su robustez y soporte de transacciones.
* Uso de ORM (Hibernate / JPA) para mapear entidades.

### Seguridad

* Contraseñas almacenadas con hash.
* Autenticación basada en token (JWT recomendado).
* Validación de acceso por usuario autenticado.

### Cálculo de datos

* Balance calculado dinámicamente.
* Reportes generados a partir de consultas.
* No persistir datos derivados innecesarios.

### Validaciones

* Validaciones de entrada en DTOs.
* Validaciones de negocio en capa Service.

---

## 4.5 Organización del proyecto

Estructura sugerida del backend:

```
src/
 ├── controller/
 ├── service/
 ├── repository/
 ├── entity/
 ├── dto/
 ├── mapper/
 ├── config/
 └── security/
```

Esta organización facilita la escalabilidad del sistema y mantiene una separación clara de responsabilidades.

---

## 4.6 Consideraciones para el desarrollo

* Implementar primero autenticación.
* Luego entidades base (Usuario, Categoría).
* Después transacciones y presupuestos.
* Finalmente reportes y balance.

## Este orden reduce dependencias y evita retrabajo durante el desarrollo.