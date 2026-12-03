# Ollama Code

**Agente de programación con inteligencia artificial local, impulsado por Ollama.**

Ollama Code es un proyecto de código abierto que busca proporcionar una plataforma de desarrollo agéntico capaz de aprovechar modelos de inteligencia artificial locales para asistir y ejecutar tareas de ingeniería de software de forma autónoma.

A diferencia de los asistentes de programación tradicionales, que dependen principalmente de una única generación de texto para producir código, Ollama Code incorpora un motor de orquestación diseñado para gestionar procesos completos de desarrollo. Esto incluye la comprensión de proyectos, planificación y descomposición de tareas, generación y modificación de código, ejecución de herramientas, compilación, pruebas automatizadas y corrección iterativa de errores.

Su principal objetivo es maximizar el trabajo de ingeniería que pueden completar los modelos locales, independientemente de sus limitaciones individuales de generación y contexto. Para conseguirlo, integra mecanismos de ingeniería de contexto, memoria persistente, recuperación aumentada por generación (RAG), indexación semántica de código y enrutamiento dinámico de modelos, permitiendo distribuir inteligentemente la información y las responsabilidades de cada operación.

Ollama Code está diseñado para trabajar mediante ciclos continuos de ejecución y validación. En lugar de depender de una única respuesta extensa, el agente puede dividir tareas complejas en subtareas, realizar modificaciones incrementales, comprobar los resultados mediante herramientas deterministas y continuar trabajando hasta satisfacer los criterios de aceptación establecidos.

Asimismo, busca optimizar el aprovechamiento de los recursos de hardware disponibles mediante una gestión inteligente de tokens, contexto, memoria RAM, VRAM y parámetros de inferencia. Su arquitectura contempla mecanismos de cuantización, optimización de KV Cache, Flash Attention, CPU/GPU Offloading y selección adaptativa de modelos, según las capacidades del entorno de ejecución.

El ecosistema también contempla extensibilidad mediante herramientas, Skills y Model Context Protocol (MCP), permitiendo al agente interactuar con sistemas externos y ampliar sus capacidades de desarrollo.

Para garantizar la continuidad del trabajo, incorpora una visión de memoria persistente, recuperación de sesiones, checkpoints y observabilidad, permitiendo conservar el progreso y retomar tareas después de interrupciones.

Ollama Code está concebido como una solución multiplataforma, con interfaces Desktop, Web, TUI y Mobile que comparten un mismo núcleo de aplicación y motor de ejecución.

## Filosofía

Ollama Code parte de una premisa fundamental: **la capacidad de un agente de programación no depende exclusivamente del modelo de inteligencia artificial utilizado, sino también de la arquitectura, las herramientas y los mecanismos de orquestación que lo acompañan.**

El proyecto no pretende convertir artificialmente modelos pequeños en modelos de mayor capacidad, sino aprovechar mejor sus capacidades mediante contexto relevante, planificación, memoria, especialización y validación continua.

Su propósito es acercar el desarrollo de software agéntico a los entornos locales, proporcionando a los desarrolladores mayor control sobre sus modelos, infraestructura, datos y recursos computacionales.

**El objetivo no es generar más tokens, sino completar más trabajo de ingeniería con resultados correctos y verificables.**