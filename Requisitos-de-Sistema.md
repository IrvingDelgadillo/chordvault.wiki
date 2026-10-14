Luis:
# ChordVault
### ​1. Hardware (Servidores y Procesamiento)
​Servidor de Procesamiento Musical (Backend / GPU): Servidor dedicado o instancia en la nube (como AWS, GCP o Azure) equipado con GPU (ej. NVIDIA) para ejecutar modelos de Inteligencia Artificial / IA (como Omnizart, Basic Pitch de Spotify o Spleeter) encargados de la separación de fuentes (separar voz, guitarra, bajo, batería) y Transcripción Automática de Música (AMT).
​Servidor de Base de Datos y Web: Servidor para almacenar información de usuarios, listas de canciones, transposiciones y archivos generados (ej. MariaDB o SQLite).  
### ​2. Red y Comunicaciones (Networking)
​Consumo de Audio / Extracción desde YouTube Music: Módulo de red encargado de procesar la entrada del enlace/URL de YouTube Music, descargar el flujo de audio (audio stream) mediante APIs o servicios como yt-dlp y enviarlo a la cola de procesamiento.
​Protocolo HTTPS y Seguridad: Conexiones encriptadas (TLS/SSL) para garantizar la transferencia segura de credenciales de usuario y datos entre el cliente (Web/App) y el servidor.
​CDN (Content Delivery Network): Red de distribución para servir rápidamente archivos multimedia estáticos, como imágenes de partituras (PNG/SVG) o archivos MIDI/MusicXML generados.
### ​3. Software de Infraestructura y Servicios de Apoyo
​Motor de Transcripción y Conversión: Pipeline que convierte el archivo de audio procesado a formato MIDI, y posteriormente a notación musical (archivos MusicXML o PDF/SVG de la partitura) para su renderizado.
​Librerías de Renderizado Musical: Integración de bibliotecas en la app (ej. OpenSheetMusicDisplay o VexFlow) para dibujar y desplegar la partitura interactiva en la pantalla del usuario.
​Gestor de Colas de Tareas (Task Queue): Sistema de colas (como Redis + Celery) para procesar las peticiones de generación de partituras en segundo plano sin congelar la interfaz del usuario.