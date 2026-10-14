# Requerimientos funcionales (RF)

Cada requerimiento indica qué debe lograr el usuario y cómo se comprobará, sin imponer la tecnología. Las metas de negocio (N-01 a N-03) están definidas en la página [[Requisitos de negocio]].

**Resumen de prioridades:** 8 altas, 4 medias y 1 baja.

## Cuenta y acceso

### RF-01: Cuenta y acceso

- **Requerimiento:** el sistema debe permitir al músico crear una cuenta con correo y contraseña, iniciar sesión y cerrar sesión.
- **Prioridad:** alta.
- **Criterio de aceptación:** con credenciales válidas entra a su repertorio; con campos vacíos o incorrectos aparece un mensaje de error.
- **Meta de negocio:** función de apoyo.

## Repertorio

### RF-02: Gestión de canciones

- **Requerimiento:** el sistema debe permitir crear, consultar, editar y eliminar canciones con título, artista, tono, compás, BPM, dificultad y género.
- **Prioridad:** alta.
- **Criterio de aceptación:** una canción creada aparece en el repertorio; al eliminarla, previa confirmación, desaparece.
- **Meta de negocio:** N-01.

### RF-03: Secciones de la canción

- **Requerimiento:** el sistema debe permitir dividir cada canción en secciones (verso, precoro, coro, puente, solo y outro).
- **Prioridad:** media.
- **Criterio de aceptación:** las secciones se agregan, ordenan y quitan, y el visor las muestra en el orden definido.
- **Meta de negocio:** N-01.

### RF-04: Letra con acordes

- **Requerimiento:** el sistema debe permitir registrar la letra indicando en qué sílaba cambia cada acorde y mostrar los acordes sobre la letra.
- **Prioridad:** alta.
- **Criterio de aceptación:** cada acorde aparece alineado sobre la sílaba indicada.
- **Meta de negocio:** N-01.

### RF-05: Transposición

- **Requerimiento:** el sistema debe permitir subir o bajar el tono de una canción por semitonos.
- **Prioridad:** alta.
- **Criterio de aceptación:** al subir 2 semitonos, C pasa a D, G a A, Am a Bm y F a G; al volver a 0 se recupera el tono original.
- **Meta de negocio:** N-02.

### RF-06: Búsqueda y filtros

- **Requerimiento:** el sistema debe permitir buscar canciones por título o artista y filtrarlas por artista, género y tono.
- **Prioridad:** alta.
- **Criterio de aceptación:** el listado se actualiza mientras se escribe y muestra solo las coincidencias.
- **Meta de negocio:** N-01.

### RF-07: Tema claro y oscuro

- **Requerimiento:** el sistema debe permitir alternar el visor de canciones entre tema claro y oscuro.
- **Prioridad:** baja.
- **Criterio de aceptación:** con el tema oscuro, el texto mantiene un contraste de al menos 4.5:1 sobre el fondo.
- **Meta de negocio:** función de apoyo.

## Práctica

### RF-08: Rutinas de estudio

- **Requerimiento:** el sistema debe permitir crear rutinas formadas por bloques de estudio con duración en minutos.
- **Prioridad:** alta.
- **Criterio de aceptación:** una rutina guarda al menos un bloque y muestra su duración total.
- **Meta de negocio:** N-03.

### RF-09: Planificador semanal

- **Requerimiento:** el sistema debe permitir asignar rutinas a los días de la semana y mostrar el planificador semanal.
- **Prioridad:** media.
- **Criterio de aceptación:** cada día muestra las rutinas que se le asignaron.
- **Meta de negocio:** N-03.

### RF-10: Metas de sesión

- **Requerimiento:** el sistema debe permitir asignar una meta de texto a una sesión de práctica.
- **Prioridad:** media.
- **Criterio de aceptación:** la meta se muestra al abrir la sesión.
- **Meta de negocio:** N-03.

### RF-11: Sesión de práctica

- **Requerimiento:** el sistema debe permitir registrar una sesión de práctica con notas personales y marcarla como completada.
- **Prioridad:** alta.
- **Criterio de aceptación:** el estado cambia de Pendiente a Completada y se guardan la nota y la fecha.
- **Meta de negocio:** N-03.

### RF-12: Historial y estadísticas

- **Requerimiento:** el sistema debe permitir consultar el historial de sesiones y mostrar el tiempo total practicado y las metas cumplidas.
- **Prioridad:** media.
- **Criterio de aceptación:** los totales coinciden con las sesiones completadas registradas.
- **Meta de negocio:** N-03.

## Validación

### RF-13: Validación de datos

- **Requerimiento:** el sistema debe validar los datos de los formularios antes de guardarlos.
- **Prioridad:** alta.
- **Criterio de aceptación:** no se guarda un registro con campos obligatorios vacíos o con un BPM que no sea un número positivo.
- **Meta de negocio:** función de apoyo.