## Google ADK Workshop — Sistemas Multiagente con Python

Workshop práctico para aprender a construir agentes y sistemas multiagente con el Agent Developer Kit (ADK) de Google, utilizando Python. En este repositorio encontrarás ejemplos guiados que muestran cómo componer agentes, encadenarlos en flujos secuenciales y paralelos, registrar eventos y utilizar herramientas externas (por ejemplo, búsquedas en Wikipedia) para enriquecer el razonamiento.

### Objetivos
- **Comprender** los conceptos básicos de agentes, sub‑agentes y orquestación.
- **Practicar** patrones de flujo: secuencial, bucle y paralelo.
- **Instrumentar** callbacks y logging con Google Cloud Logging.
- **Persistir** y compartir estado entre agentes y herramientas.

## Requisitos
- **Python** 3.10 o superior
- **Cuenta de Google Cloud** con acceso a los servicios de IA generativa compatibles y permisos para usar Application Default Credentials (ADC)
- **gcloud CLI** instalado y autenticado, o un archivo de credenciales de servicio
- (Opcional) **Jupyter/Colab** si prefieres ejecutar en notebooks

## Estructura del repositorio
- `adk_multiagent_systems/`
  - `parent_and_subagents/agent.py`: ejemplo de agente raíz con sub‑agentes y herramienta que escribe en estado.
  - `workflow_agents/agent.py`: ejemplo de equipo de agentes con flujos `Sequential`, `Loop` y `Parallel`, uso de Wikipedia y escritura de archivos de salida en `movie_pitches/`.
  - `callback_logging.py`: callbacks simples para registrar consultas y respuestas del modelo.
  - `requirements.txt`: dependencias mínimas para los ejemplos (complementa con librerías de Google y dotenv según tu entorno).
- `README-cloudshell.txt`: notas rápidas si corres el workshop en Cloud Shell.
- `README.md`: este documento.

## Configuración rápida
1) Clona el repositorio
```bash
git clone <url-del-repo>
cd google-adk-workshop
```

2) Crea y activa un entorno virtual
```bash
python3 -m venv .venv
source .venv/bin/activate  # macOS/Linux
# En Windows: .venv\\Scripts\\activate
```

3) Instala dependencias
```bash
pip install -r adk_multiagent_systems/requirements.txt

# Dependencias recomendadas para este workshop (según tu entorno):
pip install python-dotenv google-cloud-logging google-genai

# Instala la librería del ADK de Google según la guía oficial del ADK
# (consulta la documentación de tu entorno/versión)
```

4) Autenticación con Google Cloud (elige una)
- Opción A (recomendada localmente):
```bash
gcloud auth application-default login
```
- Opción B (con credencial de servicio):
```bash
export GOOGLE_APPLICATION_CREDENTIALS="/ruta/a/tu-service-account.json"
```

5) Variables de entorno del modelo
Dentro de `adk_multiagent_systems/`, crea un archivo `.env` con al menos:
```bash
MODEL=<nombre-del-modelo>
# Ejemplos (depende de disponibilidad en tu proyecto):
# MODEL=gemini-1.5-pro
# MODEL=gemini-1.5-flash
```

## Cómo ejecutar los ejercicios
Estos módulos definen un `root_agent` que actúa como punto de entrada. Puedes importarlo desde un script, un REPL o un notebook y conectarlo a tu flujo/UX preferido.

### 1) Parent & Sub‑agents
Archivo: `adk_multiagent_systems/parent_and_subagents/agent.py`
- Ilustra un agente raíz que encamina al usuario hacia sub‑agentes y usa una herramienta (`save_attractions_to_state`) para guardar selecciones en el estado compartido.
- Requiere la variable `MODEL` en `.env` y autenticación ADC configurada.

Idea de uso (REPL):
```bash
python
```
```python
from adk_multiagent_systems.parent_and_subagents.agent import root_agent
# Integra root_agent con tu bucle de conversación/UX preferido.
```

### 2) Workflow Agents (Secuencial | Bucle | Paralelo)
Archivo: `adk_multiagent_systems/workflow_agents/agent.py`
- Crea un equipo de agentes para idear y refinar el concepto de una película sobre un personaje histórico.
- Usa Wikipedia como herramienta externa y escribe un archivo de pitch en `adk_multiagent_systems/movie_pitches/`.

Idea de uso (REPL):
```bash
python
```
```python
from adk_multiagent_systems.workflow_agents.agent import root_agent
# Integra root_agent con tu bucle de conversación/UX preferido.
```

Nota: Este repositorio no incluye un “runner” CLI genérico porque el enfoque del workshop es pedagógico. Integra `root_agent` a tu propio loop de conversación, UI o pruebas unitarias según tus necesidades.

## Logging y observabilidad
- Los callbacks en `callback_logging.py` registran entradas/salidas del modelo.
- Si configuraste ADC y `google-cloud-logging`, los logs se envían a Cloud Logging además de la salida local.

## Resolución de problemas (FAQ)
- **ImportError: module dotenv / google.genai / google.adk no encontrado**
  - Asegúrate de instalar las librerías adicionales: `python-dotenv`, `google-cloud-logging`, `google-genai` y la biblioteca del ADK correspondiente a tu versión.
- **Permisos/401/403 al llamar al modelo**
  - Verifica tu autenticación ADC (`gcloud auth application-default login`) o la ruta en `GOOGLE_APPLICATION_CREDENTIALS`.
  - Confirma que tu proyecto tiene habilitado el acceso a los modelos que intentas usar.
- **Wikipedia rate limiting/errores de red**
  - Reintenta tras unos segundos o cambia de consulta.
- **El archivo en `movie_pitches/` no aparece**
  - Verifica permisos de escritura en el directorio y que la herramienta `write_file` se haya ejecutado.

## Notas para Cloud Shell
Si usas Google Cloud Shell, revisa `README-cloudshell.txt` para atajos y comandos específicos del entorno.

## Licencia y créditos
- Contenido del workshop: © Autores del taller / Google (según aplique). Revisa la licencia de tu organización si corresponde.
- Ejemplos educativos inspirados en patrones de orquestación de agentes del ADK de Google.

## Contribuciones
¡Sugerencias y mejoras son bienvenidas! Abre un issue o PR con propuestas concretas.
