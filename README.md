
# 🎙️ Voice-to-Notion Task Copilot

**Bot de Telegram para la gestión inteligente de tareas y planificación automática de sesiones de trabajo.**

Proyecto del **Grupo 8 – CIAP**.

## 👥 Integrantes

- Ariana Sarmiento
- Nahim Diaz
- Valeria Quimi

## 🎥 Video demostrativo

[Ver video demo](ENLACE_O_RUTA_AL_VIDEO)

---

## 📌 Descripción del proyecto

Voice-to-Notion Task Copilot es un bot de Telegram desarrollado con **n8n** que permite registrar tareas mediante mensajes de texto o notas de voz, organizarlas automáticamente en sesiones de trabajo según la agenda disponible del usuario y almacenarlas en Notion después de recibir su aprobación.

El sistema utiliza inteligencia artificial para interpretar las tareas, estimar su duración, identificar prioridades y proponer horarios de trabajo sin conflictos con las actividades existentes.

## ⚙️ ¿Qué hace?

1. El usuario envía una o varias tareas mediante texto o una nota de voz.
2. **Whisper** transcribe automáticamente los mensajes de audio.
3. **Google Gemini** analiza cada tarea y extrae:
   - Título.
   - Fecha límite.
   - Duración estimada.
   - Prioridad.
4. Si falta la fecha límite, el bot solicita al usuario que la indique.
5. El bot consulta las sesiones de trabajo existentes en Notion.
6. Gemini analiza la disponibilidad y propone sesiones de trabajo en los horarios libres.
7. Un nodo de JavaScript valida la planificación y corrige posibles inconvenientes:
   - Choques entre horarios.
   - Sesiones programadas en horas pasadas.
   - Sesiones posteriores a la fecha límite.
8. El usuario revisa la propuesta y puede elegir entre cuatro opciones:
   - **Guardar:** confirma y almacena la planificación en Notion.
   - **Editar:** permite modificar la propuesta.
   - **Otra propuesta:** solicita una nueva distribución de horarios.
   - **Cancelar:** descarta la planificación.
9. Al confirmar, se crea la tarea en la base de datos **Tareas** y sus respectivas sesiones en **Sesiones de Trabajo**.

## 🤖 Comandos del bot

| Comando | Función |
|---|---|
| `/start` o `/ayuda` | Muestra la bienvenida y el menú principal. |
| `/agenda` | Lista las sesiones de trabajo de los próximos 7 días. |
| `/cancelar` | Descarta la planificación que se estaba realizando. |

## 🛠️ Tecnologías utilizadas

| Herramienta | Uso |
|---|---|
| Telegram Bot API | Interfaz de comunicación con el usuario. |
| n8n | Orquestación y automatización del flujo de trabajo. |
| Whisper | Transcripción de notas de voz mediante un servidor propio. |
| Google Gemini (`gemini-3.5-flash-lite`) | Extracción de información de tareas y planificación inteligente en formato JSON. |
| Notion API | Almacenamiento y gestión de tareas y sesiones de trabajo. |
| JavaScript | Validación y corrección de los horarios propuestos. |
| Railway | Despliegue de la instancia de n8n. |

## 📁 Estructura del repositorio

```text
.
├── README.md
├── workflows/
│   └── GRUPO_8_-_proyecto_ciap.json
│       # Workflow de n8n listo para importar
├── docs/
│   └── presentacion.pdf
│       # Diapositivas de la sustentación
└── demo/
    └── demo.mp4
        # Video demostrativo del proyecto
```

> Nota: Ajustar los nombres y las rutas si los archivos del repositorio tienen una estructura diferente.

---

# 🚀 Instalación y configuración

## 📋 Requisitos previos

Para ejecutar el proyecto necesitas:

- Una instancia de **n8n desplegada en Railway**.
- Un bot de Telegram creado mediante [@BotFather](https://t.me/BotFather).
- Un espacio de trabajo de Notion con permisos para crear integraciones.
- Una API Key de Google Gemini, obtenida desde [Google AI Studio](https://aistudio.google.com/).
- Un servidor propio de Whisper en funcionamiento.

## 1. Configurar Notion

### Crear las bases de datos

Es necesario crear dos bases de datos en Notion. Los nombres de las propiedades deben coincidir exactamente con los indicados a continuación, respetando mayúsculas, espacios y tildes.

### Base de datos: Tareas

| Propiedad | Tipo | Configuración |
|---|---|---|
| Name | Título | — |
| Prioridad | Select | alta, media, baja |
| Estado | Status | Debe existir la opción `pendiente`. |
| Descripcion | Texto | — |
| Fecha limite | Fecha | — |
| Duración estimada (minutos) | Número | — |
| Fecha de inicio | Fecha | — |
| Fecha planificada | Fecha | Activar fecha de fin. |

### Base de datos: Sesiones de Trabajo

| Propiedad | Tipo | Configuración |
|---|---|---|
| Name | Título | — |
| Fecha de sesión | Fecha | Activar fecha de fin y hora. |
| Duración (minutos) | Número | — |
| Estado | Status | Debe existir la opción `Sin empezar`. |
| Tarea principal | Relación | Relación con la base de datos Tareas, en ambas direcciones. |

**Recomendación:** Crear una vista de tipo Calendario en la base de datos Sesiones de Trabajo utilizando la propiedad `Fecha de sesión`.

### Crear la integración y asignar permisos

1. Ingresa a [Notion Integrations](https://www.notion.so/profile/integrations).
2. Crea una nueva integración interna.
3. En la sección de capacidades, activa:
   - Leer contenido.
   - Actualizar contenido.
   - Insertar contenido.
4. Copia el **Internal Integration Secret**.
5. Abre la base de datos Tareas en Notion.
6. Selecciona `...` → `Conexiones` → `Agregar conexiones`.
7. Selecciona la integración que acabas de crear.
8. Repite el procedimiento para la base de datos Sesiones de Trabajo.

> **Importante:** Ambas bases de datos deben estar conectadas a la integración. De lo contrario, n8n no podrá consultarlas ni guardar información en ellas.

## 2. Crear el bot de Telegram

1. Abre Telegram y busca [@BotFather](https://t.me/BotFather).
2. Envía el comando `/newbot`.
3. Escribe el nombre que tendrá tu bot.
4. Elige un nombre de usuario que termine en `bot`.
5. Copia el token proporcionado por BotFather.

Este token se utilizará para configurar la credencial de Telegram en n8n.

## 3. Configurar el servidor de Whisper

El nodo **Transcribir (Whisper)** envía los archivos de audio a un servidor propio encargado de realizar la transcripción.

El servidor debe cumplir los siguientes requisitos:

- Recibir solicitudes mediante el método `POST`.
- Tener disponible el endpoint `/transcribe`.
- Recibir el archivo de audio mediante `multipart/form-data`, utilizando el campo `file`.
- Validar la cabecera `x-api-key`.
- Devolver una respuesta JSON que contenga la transcripción en el campo `transcription`.

Ejemplo de respuesta:

```json
{
  "transcription": "entregar el informe el viernes"
}
```

**Código del servidor Whisper:** [Agregar enlace al repositorio o carpeta del servidor].

## 4. Importar el workflow en n8n

1. Ingresa a tu instancia de n8n.
2. Crea un workflow vacío.
3. Selecciona la opción **Import from File**.
4. Importa el archivo:

```text
workflows/GRUPO_8_-_proyecto_ciap.json
```

### Configurar las credenciales

Crea las siguientes credenciales en n8n y asígnalas a los nodos correspondientes:

| Credencial | Tipo | Configuración |
|---|---|---|
| Telegram account | Telegram API | Token obtenido de @BotFather. |
| Notion account | Notion API | Internal Integration Secret. |
| Gemini API | Header Auth | Nombre: `x-goog-api-key`. Valor: API Key de Gemini. |
| Whisper | Header Auth | Nombre: `x-api-key`. Valor: clave del servidor Whisper. |

### Configuraciones adicionales del workflow

1. En el nodo **Transcribir (Whisper)**, modifica la URL y coloca la dirección de tu servidor:

```text
https://<tu-servidor>/transcribe
```

2. En los siguientes nodos, selecciona las bases de datos correspondientes de tu espacio de trabajo de Notion:
   - Consultar Agenda.
   - Consultar mi agenda.
   - Create a database page.
   - Guardar Sesiones.

3. Verifica que las credenciales estén correctamente asignadas.
4. Guarda los cambios.
5. Activa el workflow.

## 5. Configurar las variables de entorno de n8n

Las siguientes variables deben configurarse directamente en la instancia de n8n y no dentro del workflow.

| Variable | Ejemplo | Descripción |
|---|---|---|
| `WEBHOOK_URL` | `https://tu-n8n.up.railway.app/` | URL pública HTTPS utilizada por Telegram para enviar mensajes. |
| `GENERIC_TIMEZONE` | `America/Guayaquil` | Zona horaria utilizada por n8n. |
| `TZ` | `America/Guayaquil` | Zona horaria del sistema. |
| `N8N_ENCRYPTION_KEY` | Una cadena aleatoria larga | Clave utilizada para cifrar las credenciales almacenadas. |

> **Importante:** No cambies `N8N_ENCRYPTION_KEY` después de crear las credenciales, ya que podrías perder el acceso a ellas.

Las claves de Telegram, Notion, Gemini y Whisper deben almacenarse como credenciales dentro de n8n, no como variables de entorno.

## 6. Desplegar en Railway

1. Ingresa a [Railway](https://railway.com/).
2. Crea un nuevo proyecto utilizando la plantilla de n8n.
3. Despliega el servicio.
4. Accede a la sección **Variables**.
5. Agrega las variables de entorno indicadas anteriormente.
6. Configura `WEBHOOK_URL` con el dominio público HTTPS asignado por Railway.
7. Abre n8n desde el dominio generado.
8. Importa el workflow y configura las credenciales siguiendo los pasos anteriores.
9. Activa el workflow.

---

# 🧪 Cómo probar el proyecto

Una vez configurado y activado el workflow, sigue estos pasos:

1. Abre Telegram y busca tu bot.
2. Envía el comando `/start`.
3. El bot mostrará el mensaje de bienvenida y las opciones disponibles.
4. Envía una nota de voz con una tarea. Por ejemplo:

   > Tengo que entregar el informe de bases de datos el jueves, me toma unas tres horas.

5. Whisper transcribirá el mensaje de voz.
6. Gemini analizará la información y generará una propuesta de planificación.
7. El bot consultará la agenda existente y propondrá sesiones de trabajo.
8. Revisa la propuesta enviada por el bot.
9. Presiona el botón **Guardar** para confirmar.
10. Ingresa a Notion y verifica que la tarea aparezca en la base Tareas y que sus sesiones estén registradas en Sesiones de Trabajo.

También puedes enviar las tareas directamente mediante mensajes de texto.

## 📝 Consideraciones importantes

- **Memoria del bot:** El sistema utiliza datos estáticos del workflow para recordar las tareas pendientes de cada chat. n8n conserva estos datos en las ejecuciones de producción. Si se utiliza el botón `Test workflow`, el bot no recordará la información entre mensajes. Por ello, las pruebas deben realizarse con el workflow activado y enviando mensajes desde Telegram.

- **Un solo webhook por bot:** No se debe utilizar el mismo token de Telegram en varios workflows activos simultáneamente. Si otro workflow utiliza el mismo bot, es necesario desactivarlo.

- **Fechas pasadas:** Si el usuario proporciona una fecha límite que ya pasó, el bot solicitará una nueva fecha.

- **Aprobación del usuario:** Las tareas y sesiones propuestas solo se guardan en Notion después de que el usuario presiona el botón Guardar.

- **Disponibilidad:** La planificación considera las sesiones existentes en Notion y valida que las nuevas sesiones no presenten conflictos de horario.

---

# 🎯 Objetivo del proyecto

Facilitar la organización y planificación de actividades personales o académicas mediante inteligencia artificial, automatizando el proceso de registro de tareas y distribución del tiempo de trabajo.

**Voice-to-Notion Task Copilot** integra reconocimiento de voz, procesamiento de lenguaje natural, automatización de procesos y gestión de información para ofrecer una experiencia sencilla, eficiente y accesible desde Telegram.

---

**Proyecto académico – Grupo 8 | CIAP**
