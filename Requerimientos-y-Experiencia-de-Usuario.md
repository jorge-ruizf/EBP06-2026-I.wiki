## 3. Requerimientos y Experiencia de Usuario

# Requerimientos y Experiencia de Usuario

## 3.1 User Story Mapping

El User Story Mapping organiza las funcionalidades del sprint a partir de las necesidades del usuario y del flujo de valor del sistema.

### Épicas

#### Autenticación y acceso

Agrupa las funcionalidades relacionadas con registro, inicio de sesión, recuperación de contraseña y cierre de sesión.

#### Gestión de perfil

Contiene las acciones para consultar y actualizar la información personal del usuario.

#### Gestión de categorías

Incluye la creación, consulta y administración de categorías para clasificar movimientos financieros.

#### Registro de transacciones

Reúne las funcionalidades para registrar ingresos y gastos.

#### Gestión de presupuesto

Comprende la definición y seguimiento de presupuestos mensuales.

#### Consulta de información financiera

Agrupa las funcionalidades para visualizar historial, balance y reportes.

### Historias de usuario

#### Registro de usuario

**Como** usuario nuevo, **quiero** registrarme en el sistema **para** poder acceder a las funcionalidades de gestión financiera.

**Prioridad:** Alta

**Criterios de aceptación:**

* Dado que el usuario no tiene cuenta, cuando completa el formulario de registro, entonces el sistema almacena su información.
* Dado que el correo ya existe, cuando intenta registrarse, entonces el sistema informa que la cuenta ya está registrada.

<img width="427" height="748" alt="HU1" src="https://github.com/user-attachments/assets/95c6e28c-f64f-4368-bc70-b057ad140672" />

#### Iniciar sesión

**Como** usuario registrado, **quiero** iniciar sesión **para** acceder a mi información financiera.

**Prioridad:** Alta

**Criterios de aceptación:**

* Dado que el usuario ingresa credenciales válidas, cuando envía el formulario, entonces el sistema permite el acceso.
* Dado que las credenciales son inválidas, cuando intenta iniciar sesión, entonces el sistema muestra un mensaje de error.

<img width="412" height="838" alt="HU2_1" src="https://github.com/user-attachments/assets/36b32525-722e-4a8d-af46-1569ae517d64" />
<img width="377" height="647" alt="HU2_2" src="https://github.com/user-attachments/assets/8a96698a-5838-4d64-9784-404b55efb220" />

#### Registrar ingreso

**Como** usuario autenticado, **quiero** registrar un ingreso **para** llevar control de mi dinero disponible.

**Prioridad:** Alta

**Criterios de aceptación:**

* Dado que el usuario ingresa datos válidos, cuando guarda el ingreso, entonces el sistema lo registra correctamente.
* Dado que falta un dato obligatorio, cuando intenta guardar, entonces el sistema muestra validación.

<img width="857" height="517" alt="HU3_1" src="https://github.com/user-attachments/assets/47fc9aa1-84e2-4d9c-b932-47617aad377a" />
<img width="624" height="563" alt="HU3_2" src="https://github.com/user-attachments/assets/2a624b6c-979c-4bab-99a1-12f0a6b25703" />

#### Definir presupuesto mensual

**Como** usuario autenticado, **quiero** definir un presupuesto mensual **para** controlar mis gastos por categoría o por periodo.

**Prioridad:** Alta

**Criterios de aceptación:**

* Dado que el usuario define monto y periodo válidos, cuando guarda el presupuesto, entonces el sistema lo registra.
* Dado que ya existe un presupuesto para la misma categoría y periodo, cuando intenta crear otro, entonces el sistema informa la restricción.

<img width="439" height="735" alt="HU4_1" src="https://github.com/user-attachments/assets/726df03f-16fa-498f-822f-e0c17ef5fc80" />

## 3.2 Mockups y diseño gráfico aplicando UI/UX

El diseño de interfaz para este sprint debe priorizar claridad, rapidez de uso y consistencia visual. La experiencia debe permitir que el usuario registre información financiera con el menor esfuerzo posible.

### Pantallas sugeridas

* Pantalla de registro
* Pantalla de inicio de sesión
* Recuperación de contraseña
* Dashboard principal
* Formulario de ingreso
* Formulario de gasto
* Gestión de categorías
* Gestión de presupuesto
* Historial de transacciones
* Vista de balance y reportes
* Perfil de usuario

### Criterios UI/UX

* Uso de formularios cortos y directos.
* Jerarquía visual clara entre acciones principales y secundarias.
* Botones visibles para registrar transacciones y consultar balance.
* Mensajes de validación simples y comprensibles.
* Diseño consistente en todas las vistas.
* Estructura responsive para distintos tamaños de pantalla.
* Lenguaje funcional, sin tecnicismos innecesarios.

### Flujo visual esperado

1. El usuario entra al sistema.
2. Se autentica o se registra.
3. Accede al panel principal.
4. Desde allí registra movimientos o consulta información.
5. Revisa balance, historial y presupuesto.
6. Cierra sesión cuando termina.

### Herramientas recomendadas

Para los mockups se recomienda usar Figma, Balsamiq o Adobe XD, según la herramienta que el equipo prefiera para prototipar el flujo principal.
