# Product Backlog — Friendly Land

**Proyecto Intermodular (0492) — 2º DAM · Sesión 7 · Práctica 3.1**

**Equipo:** Socializers (Víctor Pérez y Antonio López)  
**Fecha:** 27/12/2026 
**Product Owner:** Víctor Pérez y Antonio López 
**Acuerdos de trabajo y Definición de Hecho:** https://github.com/victor-dot-pr/Friendly_Land 

## 1. Resumen del backlog

| ID | Historia (título breve) | Prioridad (MoSCoW) | Puntos | Origen (caso de uso / requisito) |
|---|---|---|---|---|
| HU-02 | Inicio de sesión | Must | 3 | CU «Inicio de sesión» |
| HU-05 | Consulta de perfiles | Must | 3 | CU «Consulta de perfiles» |
| HU-06 | Gestión del propio perfil | Must | 5 | CU «Gestión de perfil» |
| HU-07 | Configuración del tamaño de letra | Must | 3 | CU «Configuración de accesibilidad» y alcance de la primera versión |
| HU-08 | Publicación de mensajes | Must | 5 | CU detallado «Publicar un mensaje» |
| HU-09 | Validación de mensajes | Must | 2 | CU «Validar mensajes» |
| HU-01 | Registro de usuario | Should | 3 | CU «Registro» |
| HU-03 | Cierre de sesión | Should | 1 | CU «Cierre de sesión» |
| HU-10 | Consulta de mensajes | Should | 3 | CU «Consulta de mensajes» |
| HU-11 | Denuncia de publicaciones | Should | 3 | CU detallado «Denunciar publicación» |
| HU-12 | Revisión de denuncias y contenido | Should | 5 | CU «Supervisar las comunidades denunciadas» y «Eliminar contenido no apropiado» |
| HU-04 | Consulta de información pública | Could | 2 | CU «Consulta de información pública» |
| HU-13 | Gestión de usuarios | Could | 5 | CU «Gestión de usuarios» |
| HU-14 | Consulta y unión a comunidades | Could | 5 | CU «Consulta de comunidades» y «Unión a comunidades» |
| HU-15 | Consulta y gestión de eventos | Could | 5 | CU «Consulta de actividades», «Crear evento», «Modificar evento» y «Eliminar evento» |

## 2. Historias de usuario

### HU-02 — Inicio de sesión

**Como** usuario registrado, **quiero** iniciar sesión, **para** acceder a las funcionalidades de mi cuenta.

**Criterios de aceptación:**

- **Dado** que el usuario tiene una cuenta, **cuando** introduce correctamente sus credenciales, **entonces** el sistema permite el acceso a la aplicación.
- **Dado** que las credenciales introducidas son incorrectas, **cuando** intenta iniciar sesión, **entonces** el sistema informa de que no se ha podido acceder.
- **Dado** que el usuario no ha iniciado sesión, **cuando** intenta acceder a una función reservada a usuarios registrados, **entonces** la aplicación solicita que inicie sesión.

**Prioridad:** Must · **Puntos:** 3 · **Origen:** CU «Inicio de sesión»

### HU-05 — Consulta de perfiles

**Como** usuario, **quiero** consultar los perfiles de otros usuarios, **para** conocer la información que han decidido mostrar.

**Criterios de aceptación:**

- **Dado** que el usuario ha iniciado sesión, **cuando** accede a la sección de perfiles y selecciona uno, **entonces** la aplicación muestra la información disponible de ese perfil.
- **Dado** que un perfil no está disponible, **cuando** el usuario intenta consultarlo, **entonces** la aplicación informa de que no se puede mostrar.

**Prioridad:** Must · **Puntos:** 3 · **Origen:** CU «Consulta de perfiles»

### HU-06 — Gestión del propio perfil

**Como** usuario registrado, **quiero** consultar y editar mi perfil, **para** mantener actualizada mi información personal dentro de la aplicación.

**Criterios de aceptación:**

- **Dado** que el usuario ha iniciado sesión, **cuando** accede a su perfil, **entonces** la aplicación muestra su información.
- **Dado** que el usuario está editando su perfil, **cuando** modifica los campos disponibles y guarda los cambios, **entonces** el sistema almacena la información actualizada.
- **Dado** que el usuario introduce información no válida, **cuando** intenta guardar los cambios, **entonces** la aplicación informa del error y no guarda los datos incorrectos.

**Prioridad:** Must · **Puntos:** 5 · **Origen:** CU «Gestión de perfil»

### HU-07 — Configuración del tamaño de letra

**Como** usuario, **quiero** cambiar el tamaño de la letra de la aplicación, **para** adaptar la lectura y escritura a mis necesidades de accesibilidad.

**Criterios de aceptación:**

- **Dado** que el usuario accede a la configuración de accesibilidad, **cuando** selecciona un tamaño de letra disponible, **entonces** la aplicación aplica el tamaño elegido.
- **Dado** que el usuario ha cambiado el tamaño de letra, **cuando** vuelve a utilizar la aplicación, **entonces** los textos afectados se muestran con el tamaño configurado.
- **Dado** que el usuario modifica el tamaño de letra, **cuando** confirma la selección, **entonces** la aplicación conserva la configuración elegida según el comportamiento definido para la aplicación.

**Prioridad:** Must · **Puntos:** 3 · **Origen:** CU «Configuración de accesibilidad» y alcance de la primera versión

### HU-08 — Publicación de mensajes

**Como** usuario, **quiero** publicar mensajes, **para** compartir información con otras personas dentro de Friendly Land.

**Criterios de aceptación:**

- **Dado** que el usuario ha iniciado sesión, **cuando** accede al apartado de publicación, **entonces** la aplicación muestra un campo para escribir el mensaje.
- **Dado** que el usuario ha escrito un mensaje con contenido, **cuando** pulsa el botón de publicar y el texto es válido, **entonces** el sistema almacena y publica el mensaje.
- **Dado** que el usuario intenta publicar un mensaje vacío, **cuando** pulsa el botón de publicar, **entonces** la aplicación le avisa de que debe introducir texto.
- **Dado** que se produce un error al guardar el mensaje, **cuando** el sistema no puede publicarlo, **entonces** informa al usuario y le permite intentarlo de nuevo.

**Prioridad:** Must · **Puntos:** 5 · **Origen:** CU detallado «Publicar un mensaje»

### HU-09 — Validación de mensajes

**Como** sistema, **quiero** comprobar que los mensajes cumplen las condiciones básicas de publicación, **para** evitar que se publiquen mensajes vacíos o no válidos.

**Criterios de aceptación:**

- **Dado** que un usuario intenta publicar un mensaje, **cuando** el sistema recibe el texto, **entonces** comprueba que contiene información válida.
- **Dado** que el mensaje está vacío, **cuando** el sistema lo valida, **entonces** rechaza su publicación e informa al usuario.
- **Dado** que el mensaje supera la validación, **cuando** termina la comprobación, **entonces** el sistema permite continuar con su publicación.

**Prioridad:** Must · **Puntos:** 2 · **Origen:** CU «Validar mensajes»

### HU-01 — Registro de usuario

**Como** visitante, **quiero** registrarme en Friendly Land, **para** poder acceder a las funciones destinadas a usuarios registrados.

**Criterios de aceptación:**

- **Dado** que una persona visitante se encuentra en la aplicación, **cuando** selecciona la opción de registro e introduce los datos solicitados correctamente, **entonces** el sistema crea su cuenta.
- **Dado** que faltan datos obligatorios o alguno no es válido, **cuando** intenta registrarse, **entonces** el sistema informa del problema y no crea la cuenta.
- **Dado** que el registro se completa correctamente, **cuando** el sistema termina la operación, **entonces** informa al usuario de que su cuenta se ha creado.

**Prioridad:** Should · **Puntos:** 3 · **Origen:** CU «Registro»

### HU-03 — Cierre de sesión

**Como** usuario con la sesión iniciada, **quiero** cerrar sesión, **para** salir de mi cuenta de forma controlada.

**Criterios de aceptación:**

- **Dado** que el usuario tiene una sesión iniciada, **cuando** selecciona la opción de cerrar sesión, **entonces** el sistema finaliza su sesión.
- **Dado** que la sesión se ha cerrado, **cuando** el usuario intenta acceder a una función privada, **entonces** la aplicación solicita que vuelva a iniciar sesión.

**Prioridad:** Should · **Puntos:** 1 · **Origen:** CU «Cierre de sesión»

### HU-10 — Consulta de mensajes

**Como** usuario, **quiero** consultar los mensajes publicados en la aplicación, **para** leer la información compartida por otras personas.

**Criterios de aceptación:**

- **Dado** que existen mensajes publicados, **cuando** el usuario accede al apartado correspondiente, **entonces** la aplicación muestra los mensajes disponibles.
- **Dado** que todavía no hay mensajes publicados, **cuando** el usuario consulta el apartado, **entonces** la aplicación informa de que no hay mensajes disponibles.

**Prioridad:** Should · **Puntos:** 3 · **Origen:** CU «Consulta de mensajes»

### HU-11 — Denuncia de publicaciones

**Como** usuario, **quiero** denunciar una publicación que considero inapropiada, **para** que el administrador pueda revisarla.

**Criterios de aceptación:**

- **Dado** que el usuario ha encontrado una publicación que considera inapropiada, **cuando** selecciona la opción de denunciar, **entonces** la aplicación muestra un formulario para indicar el motivo.
- **Dado** que el usuario no ha escrito el motivo, **cuando** intenta confirmar la denuncia, **entonces** la aplicación le solicita que complete ese campo.
- **Dado** que el usuario ha indicado el motivo, **cuando** confirma la denuncia, **entonces** el sistema la registra y la envía al administrador.
- **Dado** que la denuncia se registra correctamente, **cuando** termina la operación, **entonces** la aplicación confirma al usuario que se ha registrado.

**Prioridad:** Should · **Puntos:** 3 · **Origen:** CU detallado «Denunciar publicación»

### HU-12 — Revisión de denuncias y contenido

**Como** administrador, **quiero** revisar las denuncias y el contenido señalado, **para** comprobar que se respetan las normas de la aplicación.

**Criterios de aceptación:**

- **Dado** que existen denuncias registradas, **cuando** el administrador accede al apartado de supervisión, **entonces** puede consultar el contenido denunciado disponible.
- **Dado** que el administrador revisa un contenido y determina que no es apropiado, **cuando** selecciona la opción de eliminarlo, **entonces** el sistema ejecuta la eliminación.
- **Dado** que el administrador no confirma la eliminación, **cuando** abandona la revisión, **entonces** el contenido no se elimina por esa acción.

**Prioridad:** Should · **Puntos:** 5 · **Origen:** CU «Supervisar las comunidades denunciadas» y «Eliminar contenido no apropiado»

### HU-04 — Consulta de información pública

**Como** visitante, **quiero** consultar la información pública disponible, **para** conocer la aplicación antes de iniciar sesión.

**Criterios de aceptación:**

- **Dado** que una persona accede como visitante, **cuando** abre el apartado de información pública, **entonces** la aplicación muestra la información disponible.
- **Dado** que la persona visitante no ha iniciado sesión, **cuando** consulta información pública, **entonces** puede hacerlo sin acceder a funciones privadas.

**Prioridad:** Could · **Puntos:** 2 · **Origen:** CU «Consulta de información pública»

### HU-13 — Gestión de usuarios

**Como** administrador, **quiero** gestionar los usuarios de la aplicación, **para** supervisar su uso y contribuir al cumplimiento de las normas.

**Criterios de aceptación:**

- **Dado** que el administrador ha iniciado sesión con permisos de administración, **cuando** accede a la gestión de usuarios, **entonces** la aplicación muestra los usuarios que puede gestionar.
- **Dado** que el administrador selecciona un usuario, **cuando** consulta sus datos de gestión, **entonces** la aplicación muestra la información disponible para esa tarea.
- **Dado** que una persona no tiene permisos de administración, **cuando** intenta acceder a esta sección, **entonces** la aplicación deniega el acceso.

**Prioridad:** Could · **Puntos:** 5 · **Origen:** CU «Gestión de usuarios»

### HU-14 — Consulta y unión a comunidades

**Como** usuario, **quiero** consultar las comunidades disponibles y unirme a ellas, **para** participar en espacios de interés compartido.

**Criterios de aceptación:**

- **Dado** que el usuario accede al apartado de comunidades, **cuando** solicita ver las comunidades disponibles, **entonces** la aplicación muestra las comunidades existentes.
- **Dado** que el usuario consulta una comunidad, **cuando** selecciona la opción de unirse, **entonces** el sistema registra su participación.
- **Dado** que la unión se completa, **cuando** el sistema confirma la operación, **entonces** la comunidad aparece entre aquellas a las que pertenece el usuario.

**Prioridad:** Could · **Puntos:** 5 · **Origen:** CU «Consulta de comunidades» y «Unión a comunidades»

### HU-15 — Consulta y gestión de eventos

**Como** usuario o creador de eventos, **quiero** consultar las actividades y gestionar los eventos según mis permisos, **para** estar informado y mantener actualizadas las actividades de la aplicación.

**Criterios de aceptación:**

- **Dado** que existen actividades disponibles, **cuando** un usuario accede al apartado de actividades, **entonces** la aplicación muestra la información de los eventos.
- **Dado** que el creador de eventos tiene acceso a la gestión, **cuando** crea un evento e introduce la información necesaria, **entonces** el sistema registra el nuevo evento.
- **Dado** que existe un evento gestionado por el creador, **cuando** este modifica o elimina el evento, **entonces** el sistema actualiza la información o lo elimina, según la acción seleccionada.

**Prioridad:** Could · **Puntos:** 5 · **Origen:** CU «Consulta de actividades», «Crear evento», «Modificar evento» y «Eliminar evento»

## 3. Registro de la estimación (Planning Poker)

Anotar solo las historias en las que hubo una diferencia grande entre estimaciones.

| ID | Estimaciones iniciales | Estimación final | Qué se descubrió en la discusión |
|---|---|---|---|
|  |  |  |  |

## 4. Historias divididas

| Épica o historia original | Se divide en |
|---|---|
|  |  |

## 5. Comprobación INVEST

| Criterio | ¿Se cumple en todas las historias? | Historias que hay que revisar |
|---|---|---|
| Independiente | No | HU-03 (depende de HU-02), HU-09 (de HU-08), HU-12 (de HU-11) |
| Negociable | Sí | — |
| Valiosa | No | HU-09 (redactada «Como sistema», no desde un usuario) |
| Estimable | Sí | — |
| Pequeña | No | HU-12, HU-15 (agrupan varias acciones) |
| Comprobable | No | HU-07 (el tercer criterio es poco concreto) |
