## 4. Diseño Técnico y Arquitectura

# Diseño Técnico y Arquitectura

## 4.1 Arquitectura del sistema

El sistema se implementará bajo una arquitectura en capas utilizando **Spring Boot** como framework principal y **PostgreSQL** como sistema de gestión de base de datos.

<img width="1041" height="686" alt="arquitectura" src="https://github.com/user-attachments/assets/14eae58a-b710-4db0-bd40-54e37158d153" />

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

### 4.3.1 Secuencia de registro de usuario

1. El usuario envía datos de registro.
2. El Controller recibe la solicitud.
3. El Service valida los datos.
4. El Repository guarda el usuario.
5. Se retorna una respuesta de éxito.

### 4.3.2 Secuencia de registro de transacción

1. El usuario autenticado envía datos de ingreso o gasto.
2. El Controller recibe la solicitud.
3. El Service valida datos (monto, categoría, tipo).
4. El Repository guarda la transacción.
5. Se retorna confirmación.

### 4.3.3 Secuencia de consulta de balance

1. El usuario solicita su balance.
2. El Controller recibe la petición.
3. El Service consulta las transacciones.
4. Se calcula el balance (ingresos - gastos).
5. Se retorna el resultado.

### 4.3.4 Secuencia de autenticación

1. El usuario envía credenciales.
2. El Controller recibe la solicitud.
3. El Service valida usuario y contraseña.
4. Se genera token o sesión.
5. Se retorna acceso autorizado.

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