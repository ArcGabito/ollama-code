# Ollama Code - Agente IA

![Wallpaper](docs/WALLPAPER.md.png)

## 1. ¿Qué es Ollama Code?

Ollama Code es un agente de programación de código abierto, especializado en el ecosistema de [Ollama](https://ollama.com/), cuyo objetivo es proporcionar una plataforma de desarrollo agéntico capaz de aprovechar modelos de inteligencia artificial locales para asistir y ejecutar tareas de ingeniería de software.

A diferencia de los asistentes de programación tradicionales, que dependen principalmente de una única generación de texto para producir código, Ollama Code incorpora un motor de orquestación diseñado para gestionar procesos completos de desarrollo. Esto incluye la comprensión de proyectos, planificación y descomposición de tareas, generación y modificación de código, ejecución de herramientas, compilación, pruebas automatizadas y corrección iterativa de errores.

Su principal objetivo es maximizar el trabajo de ingeniería que pueden completar los modelos locales, independientemente de sus limitaciones individuales de generación y contexto. Para conseguirlo, contempla mecanismos de ingeniería de contexto, memoria persistente, recuperación aumentada por generación (RAG), indexación semántica de código y enrutamiento dinámico de modelos.

Ollama Code está diseñado para trabajar mediante ciclos continuos de ejecución y validación. En lugar de depender de una única respuesta extensa, el agente puede dividir tareas complejas en subtareas, realizar modificaciones incrementales, comprobar los resultados mediante herramientas deterministas y continuar trabajando hasta satisfacer los criterios de aceptación establecidos.

Asimismo, busca optimizar el aprovechamiento de los recursos de hardware disponibles mediante una gestión inteligente de tokens, contexto, memoria RAM, VRAM y parámetros de inferencia. Su arquitectura contempla mecanismos de cuantización, optimización de KV Cache, Flash Attention, CPU/GPU Offloading y selección adaptativa de modelos, según las capacidades del entorno de ejecución.

El ecosistema también contempla extensibilidad mediante herramientas, Skills y Model Context Protocol (MCP), permitiendo al agente interactuar con sistemas externos y ampliar sus capacidades de desarrollo.

Para garantizar la continuidad del trabajo, incorpora una visión de memoria persistente, recuperación de sesiones, checkpoints y observabilidad, permitiendo conservar el progreso y retomar tareas después de interrupciones.

Ollama Code está concebido como una solución multiplataforma, con interfaces Desktop, Web, TUI y Mobile que comparten un mismo núcleo de aplicación y motor de ejecución.

### Filosofía

Ollama Code parte de una premisa fundamental:

**La capacidad de un agente de programación no depende exclusivamente del modelo de inteligencia artificial utilizado, sino también de la arquitectura, las herramientas y los mecanismos de orquestación que lo acompañan.**

El proyecto no pretende convertir artificialmente modelos pequeños en modelos de mayor capacidad, sino aprovechar mejor sus capacidades mediante contexto relevante, planificación, memoria, especialización y validación continua.

Su propósito es acercar el desarrollo de software agéntico a los entornos locales, proporcionando a los desarrolladores mayor control sobre sus modelos, infraestructura, datos y recursos computacionales.

**El objetivo no es generar más tokens, sino completar más trabajo de ingeniería con resultados correctos y verificables.**

## 2. Características principales

Ollama Code contempla un conjunto de capacidades orientadas a mejorar el rendimiento, la autonomía y la eficiencia de los agentes de programación basados en modelos locales.

### Gestión inteligente del contexto

- Administración dinámica de ventanas de contexto y presupuestos de tokens.
- Estimación del consumo de tokens antes de cada inferencia.
- Selección de archivos y fragmentos relevantes.
- Distribución adaptativa del contexto según el tipo de tarea.
- Compactación del historial y conservación de información crítica.
- Recuperación de contexto adicional cuando sea necesario.

### Memoria persistente y RAG

- Memoria permanente del proyecto.
- Memoria de sesiones y tareas.
- Recuperación de decisiones arquitectónicas.
- Resúmenes de sesiones y progreso.
- Búsqueda semántica y textual.
- Embeddings mediante modelos locales.
- Recuperación aumentada por generación (RAG).
- Indexación incremental de fuentes de conocimiento.

### Indexación y comprensión del código

- Exploración de repositorios y soluciones.
- Identificación de lenguajes, frameworks y dependencias.
- Indexación de clases, interfaces, métodos y funciones.
- Análisis de referencias y relaciones entre componentes.
- Integración con Roslyn para proyectos .NET.
- Integración con TypeScript Compiler API.
- Compatibilidad conceptual con herramientas LSP.
- Navegación selectiva por archivos y símbolos.

### Enrutamiento dinámico de modelos

- Selección de modelos según la complejidad de cada tarea.
- Especialización de modelos por operación.
- Evaluación de contexto disponible y recursos de hardware.
- Escalamiento cuando un modelo no consigue completar una tarea.
- Conservación del estado durante los cambios de modelo.
- Registro de decisiones de enrutamiento.

### Desarrollo autónomo iterativo

- Comprensión de solicitudes de desarrollo.
- Planificación y descomposición de tareas complejas.
- Generación y modificación incremental de código.
- Ejecución de herramientas y comandos.
- Continuidad entre múltiples llamadas al modelo.
- Detección de respuestas incompletas o truncadas.
- Compilación y ejecución de pruebas.
- Corrección automática de errores.
- Verificación de criterios de aceptación.
- Límites configurables de tiempo, iteraciones y recursos.

### Optimización de inferencia y hardware

- Monitorización de RAM y VRAM.
- Configuración de modelos cuantizados.
- Evaluación de KV Cache y su cuantización.
- Flash Attention cuando sea compatible.
- CPU/GPU Offloading.
- Prompt Caching cuando esté disponible.
- Evaluación de Speculative Decoding.
- Métricas de latencia y velocidad de generación.
- Adaptación a las capacidades del hardware disponible.

### Herramientas y extensibilidad

- Ejecución de comandos mediante terminal.
- Lectura y modificación del sistema de archivos.
- Integración con Git.
- Herramientas especializadas por lenguaje.
- Sistema de Skills.
- Integración con Model Context Protocol (MCP).
- Descubrimiento y ejecución de herramientas externas.
- Gestión granular de permisos y aprobaciones.

### Persistencia y recuperación

- Gestión de sesiones.
- Checkpoints de ejecución.
- Recuperación de tareas interrumpidas.
- Restauración del estado del agente.
- Detección de modificaciones externas.
- Conservación de decisiones y resultados de validación.
- Historial de operaciones y trazabilidad.

### Observabilidad y evaluación

- Consumo de tokens de entrada y salida.
- Tokens por segundo.
- Tiempo hasta el primer token.
- Duración de inferencias.
- Número de iteraciones.
- Ejecución de herramientas.
- Resultados de compilaciones y pruebas.
- Consumo de RAM y VRAM.
- Evaluación comparativa de modelos y cuantizaciones.
- Medición del trabajo completado.

Para conocer el alcance funcional detallado, consulta [FEATURES.md](FEATURES.md).

## 3. Arquitectura

Ollama Code está diseñado mediante una arquitectura modular que separa las responsabilidades del dominio, la lógica de aplicación, la infraestructura, la ejecución autónoma y las interfaces de usuario.

### Componentes principales

| Proyecto | Responsabilidad |
|---|---|
| `OllamaCode.Domain` | Entidades, modelos, reglas y conceptos fundamentales del dominio. |
| `OllamaCode.Application` | Casos de uso, abstracciones, agentes, contexto y gestión de tareas. |
| `OllamaCode.Infrastructure` | Integraciones con Ollama, sistema de archivos, Git, terminal y persistencia. |
| `OllamaCode.Runtime` | Ejecución de agentes, eventos, sesiones y planificación de operaciones. |
| `OllamaCode.Server` | API, autenticación, autorización, servicios y comunicación en tiempo real. |
| `OllamaCode.Desktop` | Aplicación de escritorio. |
| `OllamaCode.Web` | Interfaz web. |
| `OllamaCode.Tui` | Interfaz de terminal. |
| `OllamaCode.Mobile` | Aplicación móvil. |

### Flujo general de ejecución

1. El usuario proporciona una tarea.
2. El agente inspecciona el proyecto y recupera información relevante.
3. El sistema planifica y descompone el trabajo.
4. El enrutador selecciona el modelo apropiado.
5. El agente genera y aplica modificaciones.
6. El motor ejecuta herramientas y validaciones.
7. Los resultados se analizan y se registran.
8. Si existen errores, se inicia un nuevo ciclo de corrección.
9. El proceso continúa hasta completar los criterios de aceptación o alcanzar los límites establecidos.
10. El estado final queda registrado para su consulta y recuperación.

La lógica central debe permanecer independiente de las interfaces de usuario, permitiendo que todas compartan los mismos servicios y mecanismos de ejecución.

## 4. Interfaces

Ollama Code está concebido como un ecosistema multiplataforma con diferentes formas de interactuar con el agente.

| Interfaz | Propósito |
|---|---|
| Desktop | Desarrollo, administración de proyectos, configuración y supervisión del agente. |
| Web | Acceso al agente mediante una interfaz web. |
| TUI | Interacción y ejecución de tareas directamente desde la terminal. |
| Mobile | Supervisión de tareas, notificaciones y aprobación de operaciones. |

Todas las interfaces comparten el núcleo de aplicación y la lógica de ejecución para mantener una experiencia consistente.

## 5. Tecnologías

El proyecto utiliza tecnologías del ecosistema .NET y contempla herramientas especializadas para inteligencia artificial local, análisis de código y ejecución de agentes.

| Tecnología | Utilización |
|---|---|
| C# / .NET | Lenguaje y plataforma principal. |
| Ollama | Ejecución e integración de modelos locales. |
| ASP.NET Core | Servicios y API. |
| Blazor | Desarrollo de interfaces basadas en .NET, donde corresponda. |
| Roslyn | Análisis sintáctico y semántico de código .NET. |
| TypeScript Compiler API | Análisis de proyectos TypeScript. |
| MCP | Integración con herramientas y servicios externos. |
| RAG | Recuperación de conocimiento relevante. |
| Embeddings | Representación vectorial de información. |
| SQLite | Persistencia local y metadatos, según implementación. |
| Qdrant / Chroma / FAISS | Tecnologías evaluables para almacenamiento y recuperación vectorial. |
| Git | Control de versiones y análisis de cambios. |

Las tecnologías de almacenamiento, indexación e inferencia se seleccionarán según compatibilidad, rendimiento y necesidades de cada componente.

## 6. Requisitos

### Software

- Windows, Linux o macOS, según la interfaz y los componentes compatibles.
- .NET SDK compatible con la versión objetivo del proyecto.
- Ollama instalado y en funcionamiento.
- Al menos un modelo compatible con las capacidades requeridas.
- Git para operaciones de control de versiones.

### Hardware

Los requisitos dependen del modelo seleccionado, su cuantización, la longitud del contexto y las tareas ejecutadas.

| Recurso | Consideraciones |
|---|---|
| CPU | Ejecución de procesos, herramientas y posible inferencia local. |
| RAM | Modelos, contexto, servicios e indexación. |
| GPU | Aceleración de inferencia cuando esté disponible. |
| VRAM | Carga de modelos y almacenamiento de KV Cache. |
| Almacenamiento | Modelos, repositorios, índices y memoria persistente. |

Ollama Code busca adaptarse a diferentes configuraciones de hardware, permitiendo ajustar modelos y parámetros de ejecución según los recursos disponibles.

No existe un requisito universal de GPU dedicada: las posibilidades de ejecución dependerán del modelo y del hardware.

## 7. Instalación

Ollama Code se encuentra en desarrollo. Las instrucciones definitivas de instalación y distribución se publicarán conforme se implementen sus componentes.

### Preparación del entorno

1. Instalar [Ollama](https://ollama.com/download).
2. Instalar el .NET SDK compatible.
3. Descargar o clonar el repositorio.
4. Descargar un modelo compatible con Ollama.

### Clonar el repositorio

```bash
git clone https://github.com/ArcGabicho/ollama-code.git

cd ollama-code
```

### Descargar un modelo

Ejemplo utilizando un modelo local:

```bash
ollama pull qwen3-coder
```

El modelo es ilustrativo. La selección definitiva dependerá de las capacidades de generación, tool calling, contexto y recursos disponibles.

### Compilar el proyecto

```bash
dotnet restore OllamaCode.slnx

dotnet build OllamaCode.slnx
```

### Ejecutar las pruebas

```bash
dotnet test OllamaCode.slnx
```

La disponibilidad de estos comandos dependerá de los componentes implementados y configurados en cada versión del proyecto.

## 8. Contribuciones

Ollama Code es un proyecto de código abierto y busca fomentar la colaboración de desarrolladores interesados en inteligencia artificial local, agentes autónomos, herramientas de programación y optimización de modelos.

Las contribuciones pueden incluir:

- Desarrollo de nuevas funcionalidades.
- Mejoras en la arquitectura y rendimiento.
- Integraciones con modelos y herramientas.
- Implementación de Skills y servidores MCP.
- Adaptadores para nuevos lenguajes y frameworks.
- Corrección de errores.
- Pruebas automatizadas.
- Documentación y ejemplos.
- Mejoras en las interfaces Desktop, Web, TUI y Mobile.

### Cómo contribuir

1. Realiza un fork del repositorio.
2. Crea una rama para tus modificaciones.
3. Implementa los cambios y agrega las pruebas correspondientes.
4. Verifica que las validaciones sean satisfactorias.
5. Envía un Pull Request describiendo las modificaciones.

Consulta [CONTRIBUTING.md](CONTRIBUTING.md) para conocer las directrices de contribución.

También puedes utilizar la sección de [Issues](https://github.com/ArcGabicho/ollama-code/issues) para reportar errores, proponer funcionalidades o discutir mejoras.

## 9. Licencia

La información sobre la licencia y las condiciones de distribución de Ollama Code se encuentra en el archivo [LICENSE](LICENSE).