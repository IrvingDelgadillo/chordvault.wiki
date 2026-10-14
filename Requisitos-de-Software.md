# 1. Hardware (Servidores y Procesamiento)
### Servidor de Procesamiento Musical (Backend / GPU): Servidor dedicado o instancia en la nube (como AWS, GCP o Azure) equipado con GPU (ej. NVIDIA) para ejecutar modelos de Inteligencia Artificial / IA (como Omnizart, Basic Pitch de Spotify o Spleeter) encargados de la separación de fuentes (separar voz, guitarra, bajo, batería) y Transcripción Automática de Música (AMT).
### Servidor de Base de Datos y Web: Servidor para almacenar información de usuarios, listas de canciones, transposiciones y archivos generados (ej. MariaDB o SQLite).  
# 2. Red y Comunicaciones (Networking)
### Consumo de Audio / Extracción desde YouTube Music: Módulo de red encargado de procesar la entrada del enlace/URL de YouTube Music, descargar el flujo de audio (audio stream) mediante APIs o servicios como yt-dlp y enviarlo a la cola de procesamiento.
### Protocolo HTTPS y Seguridad: Conexiones encriptadas (TLS/SSL) para garantizar la transferencia segura de credenciales de usuario y datos entre el cliente (Web/App) y el servidor.
### CDN (Content Delivery Network): Red de distribución para servir rápidamente archivos multimedia estáticos, como imágenes de partituras (PNG/SVG) o archivos MIDI/MusicXML generados.
# 3. Software de Infraestructura y Servicios de Apoyo
### Motor de Transcripción y Conversión: Pipeline que convierte el archivo de audio procesado a formato MIDI, y posteriormente a notación musical (archivos MusicXML o PDF/SVG de la partitura) para su renderizado.
### Librerías de Renderizado Musical: Integración de bibliotecas en la app (ej. OpenSheetMusicDisplay o VexFlow) para dibujar y desplegar la partitura interactiva en la pantalla del usuario.
### Gestor de Colas de Tareas (Task Queue): Sistema de colas (como Redis + Celery) para procesar las peticiones de generación de partituras en segundo plano sin congelar la interfaz del usuario.

# 4. Requisitos de Software. – 
## 4.1. Funciones Específicas
### •	Módulo de Autenticación y Gestión de Usuarios:
### o	Registro de nuevos usuarios y control de inicio/cierre de sesión seguro con contraseñas cifradas.
### o	Gestión de roles (usuario músico/compositor con acceso a su bóveda personal y rol de administrador para moderación del sistema).
### •	Módulo de Gestión de Cifrados y Tablaturas ("Bóveda"):
### o	Creación, lectura, actualización y eliminación (CRUD) de canciones, acordes, tablaturas y letras.
### o	Asignación de metadatos estructurados (Título, Artista, Tonalidad original, Capo/Traste, Tempo, Género musical y Nivel de dificultad).
### •	Módulo de Búsqueda y Filtrado:
### o	Búsqueda en tiempo real de canciones por título, artista o palabras clave dentro del contenido.
### o	Filtros avanzados por tonalidad, género y dificultad técnica.
### •	Módulo de Visualización y Transposición Interactiva:
### o	Despliegue optimizado de letras con cifrado armónico alineado.
### o	Herramienta interactiva de transposición automática de tonos (subir o bajar semitonos en tiempo real).
### o	Exportación de partituras/letras a formato PDF o texto estructurado.
## 4.2. Entradas (Inputs)
### •	Datos de Registro/Acceso: Credenciales de usuario (nombre de usuario, correo electrónico y contraseña).
### •	Datos de Contenido Musical:
### o	Campos de texto para el título de la obra y el artista.
### o	Texto enriquecido o formato estructurado (ej. estándar ChordPro) que contenga la letra de la canción intercalada con los acordes entre corchetes o marcas específicas.
### o	Selectores para metadatos: Tonalidad (A-G con sostenidos/bemoles), género musical, nivel de dificultad y uso de capo.
### •	Comandos de Interfaz:
### o	Términos introducidos en la barra de búsqueda y clics en filtros de categoría.
### o	Botones de acción para transponer tonos (+1 / -1 semitono) y botones de guardado o exportación.
## 4.3. Salidas (Outputs)
### •	Interfaz Gráfica de Cifrados: Pantalla de lectura limpia con tipografía monoespaciada o alineación precisa para que los acordes coincidan exactamente con las sílabas de la letra.
### •	Listados y Paneles de Control: Tableros que muestran la colección de canciones guardadas en la bóveda personal organizadas por carpetas o favoritos.
### •	Archivos Exportados: Documentos PDF generados dinámicamente con diseño profesional listos para descarga local o impresión.
### •	Mensajes y Alertas del Sistema: Notificaciones visuales en la interfaz (mensajes de éxito, advertencias o errores de validación de campos).
## 4.4. Reglas a Programar (Lógica de Negocio y Validaciones)
### •	Regla de Unicidad de Correo: El sistema debe validar en la base de datos que el correo electrónico ingresado al registrarse no esté duplicado ni activo en otra cuenta.
### •	Regla de Transposición Armónica: Al ejecutar el cambio de tono, el sistema debe aplicar un algoritmo matemático sobre la escala cromática estándar (C, C#, D, D#, E, F, F#, G, G#, A, A#, B) para desplazar de forma correcta cada acorde contenido en el texto, manteniendo las equivalencias de sostenidos y bemoles según el contexto musical.
### •	Regla de Seguridad y Privacidad en la Bóveda: Los registros de canciones creados por un usuario deben estar estrictamente asociados a su identificador único en la base de datos (user_id), garantizando que las bóvedas privadas no sean accesibles ni modificables por otros usuarios no autorizados.
### •	Regla de Validación de Campos Obligatorios: Ninguna canción o cifrado puede guardarse si carece de campos esenciales (Título y Contenido de acordes). El backend y frontend deben validar y sanitizar todas las entradas para prevenir inyecciones SQL y ataques de secuencias de comandos (XSS).
### •	Regla de Control de Sesión: Las sesiones de usuario deben ser gestionadas mediante tokens seguros o cookies cifradas, expirando automáticamente tras un tiempo determinado de inactividad para proteger la información del usuario.
