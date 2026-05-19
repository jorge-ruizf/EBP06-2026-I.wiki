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

El diseño estático se basa en el modelo conceptual definido previamente y se traduce en clases que representan las entidades del dominio.

<img width="1020" height="579" alt="modelo_clases" src="https://github.com/user-attachments/assets/cfe46372-12d6-4b83-a9d6-86e577144614" />

### Clases principales

* Usuario
* Rol
* Sesion
* TokenRecuperacion
* Categoria
* Transaccion
* Presupuesto

### Relaciones principales

* Usuario tiene un Rol
* Usuario tiene múltiples Sesiones
* Usuario tiene múltiples Categorías
* Usuario tiene múltiples Transacciones
* Categoría clasifica Transacciones
* Usuario tiene múltiples Presupuestos

### Principios aplicados

* **Single Responsibility Principle (SRP)**: cada clase tiene una única responsabilidad.
* **Open/Closed Principle (OCP)**: el sistema está preparado para extenderse sin modificar código existente.
* **Low Coupling / High Cohesion**: bajo acoplamiento entre clases y alta cohesión interna.

### Consideraciones de diseño

* No exponer entidades directamente en la API (usar DTOs).
* Evitar lógica de negocio en entidades.
* Mantener validaciones en capa de servicio o validadores.

---

## 4.3 Diseño dinámico — Diagramas de secuencia

El diseño dinámico describe cómo interactúan los componentes del sistema en tiempo de ejecución.

### 4.3.1 Diagrama caja negra (Autenticación)

<img width="381" height="327" alt="caja-negra" src="https://github.com/user-attachments/assets/03514ead-ca32-4990-b757-f59f15aa61b3" />

El diagrama representa la interacción externa entre el usuario y el sistema financiero durante el proceso de autenticación.

El usuario envía sus credenciales de acceso al sistema mediante una solicitud de inicio de sesión. Posteriormente, el sistema valida la información ingresada y genera un token JWT que es retornado junto con la información básica del usuario autenticado.

El diagrama muestra únicamente la comunicación observable entre el actor y el sistema, sin exponer detalles internos de implementación.

### 4.3.2 Diagrama caja blanca (Autenticación)

<img width="993" height="451" alt="caja-blanca" src="https://github.com/user-attachments/assets/06da61db-8c1d-4caf-b766-2c35bbabf3f8" />

El diagrama de secuencia de caja blanca representa la colaboración interna entre los objetos involucrados en el proceso de autenticación del sistema.

El flujo inicia cuando el usuario envía sus credenciales al AuthController. El controlador consulta el usuario mediante UserLookup utilizando el nombre de usuario ingresado.

Posteriormente, el controlador utiliza PasswordEncoder para validar la contraseña proporcionada contra la contraseña almacenada de forma segura.

Si las credenciales son válidas, el AuthController solicita a JwtService la generación de un token JWT asociado al usuario autenticado.
Finalmente, el token generado y la información básica del usuario son retornados como respuesta al cliente.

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