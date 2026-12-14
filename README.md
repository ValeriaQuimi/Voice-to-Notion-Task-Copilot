
# Voice-to-Notion Task Copilot

Bot de Telegram que recibe tareas por nota de voz o texto, las divide en sesiones de trabajo según la agenda del usuario y, después de que el usuario las aprueba, las guarda en Notion. Está construido en n8n.

Proyecto del Grupo 8, CIAP.

**Integrantes:** 

- Ariana Sarmiento
- Nahim Díaz
- Valeria Quimí


## Qué hace

- El usuario envía una o varias tareas por texto o nota de voz.
- Whisper transcribe el audio.
- Gemini extrae de cada tarea el título, la fecha límite, la duración estimada y la prioridad. Si falta la fecha, el bot la pregunta.
- El bot consulta las sesiones que ya existen en Notion y Gemini propone sesiones de trabajo en los horarios libres.
- Un nodo en JavaScript revisa la propuesta: corrige choques de horario, horas pasadas y sesiones después de la fecha límite.
- El usuario revisa la propuesta con botones: Guardar, Editar, Otra propuesta o Cancelar.
- Al presionar Guardar, se crea la tarea en la base Tareas y sus sesiones en Sesiones de Trabajo.

## Comandos del bot

| Comando | Qué hace |
|---|---|
| `/start` o `/ayuda` | Muestra la bienvenida y el menú |
| `/agenda` | Lista las sesiones de los próximos 7 días |
| `/cancelar` | Descarta lo que se estaba planificando |

## Tecnologías

| Herramienta | Uso |
|---|---|
| Telegram Bot API | Interfaz con el usuario |
| n8n | Orquestación del flujo |
| Whisper | Transcripción de audio (servidor propio) |
| Google Gemini (gemini-3.5-flash-lite) | Extracción de tareas y planificación, con respuesta en JSON |
| Notion API | Bases de datos Tareas y Sesiones de Trabajo |

## Estructura del repositorio

```text
.
├── README.md
├── workflows/
│   └── GRUPO_8_-_proyecto_ciap.json   Workflow de n8n listo para importar
├── docs/
│   └── presentacion.pdf               Diapositivas de la sustentación
└── demo/
    └── demo.mp4                       Video demo
```

[Ajustar si los archivos tienen otros nombres o carpetas.]

## Requisitos

- Una instancia de n8n en Railway. Telegram solo envía mensajes a webhooks con HTTPS, y Railway ya lo da.
- Un bot de Telegram creado con @BotFather.
- Un espacio de trabajo de Notion donde puedas crear integraciones.
- Una API key de Google Gemini, desde Google AI Studio.
- El servidor de Whisper en funcionamiento (ver más abajo).

## 1. Configurar Notion

### Crear las bases de datos

Crea dos bases de datos con estas propiedades. Los nombres deben ser exactos, con tildes y mayúsculas, porque el workflow los usa así.

### Tareas

| Propiedad | Tipo | Valores |
|---|---|---|
| Name | Título | |
| Prioridad | Select | alta, media, baja |
| Estado | Status | Debe existir la opción pendiente |
| Descripcion | Texto | |
| Fecha limite | Fecha | |
| Duración estimada (minutos) | Número | |
| Fecha de inicio | Fecha | |
| Fecha planificada | Fecha | Con fecha de fin |

### Sesiones de Trabajo

| Propiedad | Tipo | Valores |
|---|---|---|
| Name | Título | |
| Fecha de sesión | Fecha | Con fecha de fin y hora |
| Duración (minutos) | Número | |
| Estado | Status | Debe existir la opción Sin empezar |
| Tarea principal | Relación | Con la base Tareas, en ambas direcciones |

**Recomendado:** agrega una vista de Calendario en Sesiones de Trabajo usando la propiedad Fecha de sesión.

### Crear la integración y dar permisos

1. Entra a notion.so/profile/integrations y crea una integración interna.
2. En Capacidades, activa Leer contenido, Actualizar contenido e Insertar contenido.
3. Copia el Internal Integration Secret. Lo vas a usar en n8n.
4. Abre la base Tareas, ve al menú ... > Conexiones > Agregar conexiones y elige tu integración.
5. Repite el paso 4 en la base Sesiones de Trabajo.

Si una base no está conectada a la integración, n8n no la va a encontrar y los nodos de Notion van a fallar.

## 2. Crear el bot de Telegram

1. En Telegram, abre @BotFather y envía `/newbot`.
2. Elige un nombre y un usuario que termine en bot.
3. Copia el token que te devuelve.

## 3. Servidor de Whisper

El nodo Transcribir (Whisper) envía el audio a un servidor propio. El servidor debe cumplir esto:

- Recibir un POST en `/transcribe` con el archivo en el campo `file` (multipart/form-data).
- Validar la cabecera `x-api-key`.
- Responder un JSON con el texto en el campo `transcription`, por ejemplo:

```json
{
  "transcription": "entregar el informe el viernes"
}
```

**Código del servidor:** [carpeta o repositorio del servidor Whisper]

## 4. Importar el workflow en n8n

En n8n, crea un workflow vacío y usa Import from File con `workflows/GRUPO_8_-_proyecto_ciap.json`.

Crea estas credenciales en n8n y selecciónalas en los nodos que las usan:

| Credencial en n8n | Tipo | Datos |
|---|---|---|
| Telegram account | Telegram API | Token de @BotFather |
| Notion account | Notion API | Internal Integration Secret |
| Gemini API | Header Auth | Nombre: x-goog-api-key, valor: tu API key de Gemini |
| Whisper | Header Auth | Nombre: x-api-key, valor: la clave de tu servidor Whisper |

En el nodo Transcribir (Whisper), cambia la URL por la de tu servidor (`https://<tu-servidor>/transcribe`).

En los nodos Consultar Agenda, Consultar mi agenda, Create a database page y Guardar Sesiones, vuelve a elegir tus bases de Notion en el campo de la base de datos.

Activa el workflow.

## 5. Variables de entorno de n8n

Estas variables se configuran en la instancia de n8n, no en el workflow.

| Variable | Ejemplo | Para qué sirve |
|---|---|---|
| WEBHOOK_URL | `https://tu-n8n.up.railway.app/` | URL pública con HTTPS. Telegram la usa para enviar los mensajes |
| GENERIC_TIMEZONE | `America/Guayaquil` | Zona horaria de n8n |
| TZ | `America/Guayaquil` | Zona horaria del sistema |
| N8N_ENCRYPTION_KEY | una cadena aleatoria larga | Cifra las credenciales guardadas. No la cambies después de crear credenciales |

Las claves de Telegram, Notion, Gemini y Whisper no van en variables de entorno: se guardan como credenciales de n8n (paso 4).

## Desplegar en Railway

1. Crea un proyecto en Railway con la plantilla de n8n.
2. En Variables, agrega las variables de la tabla anterior. WEBHOOK_URL es el dominio público que Railway le asigna al servicio.
3. Abre n8n en ese dominio y sigue el paso 4.

## Cómo probarlo

1. Con el workflow activo, escribe `/start` al bot.
2. Envía una nota de voz, por ejemplo: «Tengo que entregar el informe de bases de datos el jueves, me toma unas tres horas».
3. Revisa la propuesta y presiona Guardar.
4. Abre Notion: la tarea aparece en Tareas y sus sesiones en Sesiones de Trabajo.

## Notas

- **Memoria solo en producción:** el bot recuerda las tareas pendientes de cada chat en los datos estáticos del workflow. n8n solo guarda esos datos en ejecuciones de producción. Con el botón "Test workflow" el bot no recuerda nada entre mensajes, así que para probar hay que activar el workflow y escribirle desde Telegram.
- **Un solo webhook por bot:** si otro workflow usa el mismo token de Telegram, desactívalo.
- **Fechas pasadas:** si la fecha límite que dice el usuario ya pasó, el bot pregunta otra.

## Video Demo 
**Enlace:** https://drive.google.com/file/d/14rYZgYvcKyc1_hpl6t7rOFyVIBziZmtG/view?usp=sharing
