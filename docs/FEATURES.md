# FEATURES.md

# Local AI Coding Engine --- Características y capacidades

> Documento de visión funcional para un agente de programación local
> especializado en Ollama.
>
> **Objetivo:** maximizar el trabajo útil y verificable que puede
> completar un modelo local, optimizando el uso de contexto, RAM, VRAM,
> CPU y GPU, sin depender exclusivamente de modelos de gran tamaño.

------------------------------------------------------------------------

## 1. Visión general

Local AI Coding Engine es un motor de orquestación para agentes de
programación que trabajan con modelos locales. No debe limitarse a
enviar prompts a Ollama: debe administrar contexto, memoria,
herramientas, ejecución, validación y recuperación de tareas.

La premisa central es:

**La capacidad del sistema no depende únicamente del modelo, sino
también de la calidad de la orquestación que lo rodea.**

El motor debe permitir que modelos modestos participen en tareas de
programación complejas mediante:

-   Context Engineering.
-   Recuperación de información mediante RAG.
-   Memoria persistente y resúmenes de sesión.
-   Enrutamiento dinámico entre modelos.
-   Descomposición de tareas.
-   Ejecución autónoma iterativa.
-   Validación determinista mediante compiladores y pruebas.
-   Optimización de inferencia y consumo de recursos.
-   Recuperación de sesiones y checkpoints.

El sistema no debe prometer que un modelo pequeño adquiere la capacidad
intrínseca de uno mucho mayor. Su propósito es compensar limitaciones
mediante herramientas, contexto relevante y ciclos de verificación.

## 2. Gestión inteligente del contexto

### 2.1 Context Manager

Administrar el contexto enviado al modelo en cada inferencia.

Características:

-   Mantener un presupuesto de tokens configurable por modelo.
-   Reservar espacio para la respuesta generada.
-   Estimar el consumo de tokens antes de construir el prompt.
-   Priorizar instrucciones del sistema y restricciones de seguridad.
-   Incorporar únicamente archivos y fragmentos relevantes.
-   Evitar duplicación de contenido entre mensajes, memoria y
    documentos.
-   Reducir o resumir el historial cuando se aproxime al límite.
-   Mantener información crítica durante la compactación.
-   Adaptar la composición del contexto al tipo de tarea.
-   Registrar qué fuentes fueron incorporadas en cada solicitud.

### 2.2 Presupuesto adaptativo de contexto

Distribuir dinámicamente la ventana disponible entre:

-   Instrucciones del sistema.
-   Instrucciones del agente.
-   Memoria permanente del proyecto.
-   Estado de la tarea actual.
-   Archivos relevantes.
-   Resultados de herramientas.
-   Historial resumido.
-   Reserva para generación.

La distribución no debe ser fija. Debe cambiar según la tarea.

Ejemplos:

  -----------------------------------------------------------------------
  Tipo de tarea                       Información prioritaria
  ----------------------------------- -----------------------------------
  Implementación                      Archivos afectados, interfaces,
                                      dependencias y convenciones

  Depuración                          Error, stack trace, código
                                      relacionado y cambios recientes

  Arquitectura                        Requisitos, estructura, decisiones
                                      técnicas y restricciones

  Refactorización                     Símbolos, referencias, pruebas y
                                      contratos existentes

  Documentación                       API, código fuente, configuración y
                                      documentación previa
  -----------------------------------------------------------------------

### 2.3 Contexto por relevancia

-   Clasificar la información por relevancia para la tarea.
-   Preferir fragmentos concretos sobre archivos completos cuando sea
    suficiente.
-   Incluir dependencias y contratos relacionados para evitar cambios
    incompatibles.
-   Evitar enviar módulos no relacionados.
-   Permitir que el agente solicite contexto adicional cuando detecte
    información insuficiente.
-   Conservar referencias a archivos y rangos de líneas para
    trazabilidad.

### 2.4 Compactación del contexto

Cuando el contexto se acerque al límite:

1.  Identificar información que ya no sea necesaria.
2.  Resumir el historial de interacción.
3.  Preservar decisiones técnicas y restricciones.
4.  Preservar el estado de la tarea.
5.  Preservar errores pendientes y resultados de validación.
6.  Generar un nuevo contexto compacto.
7.  Continuar la tarea desde el estado reconstruido.

La compactación debe evitar eliminar información crítica o convertir
suposiciones en hechos.

------------------------------------------------------------------------

## 3. Memoria persistente y RAG

### 3.1 Persistent Memory

Almacenar información fuera de la ventana de contexto para recuperarla
cuando sea necesaria.

Tipos de memoria:

  -----------------------------------------------------------------------
  Nivel                   Contenido               Duración
  ----------------------- ----------------------- -----------------------
  Memoria del proyecto    Arquitectura, reglas,   Persistente
                          convenciones y          
                          decisiones              

  Memoria de sesión       Objetivo, progreso,     Durante la sesión y
                          subtareas y estado      recuperable
                          actual                  

  Memoria temporal        Archivos consultados,   Temporal
                          logs y resultados       
                          recientes               

  Memoria de conocimiento Documentación,          Persistente e indexada
                          soluciones y            
                          referencias técnicas    
  -----------------------------------------------------------------------

Funciones:

-   Guardar decisiones arquitectónicas.
-   Registrar convenciones del repositorio.
-   Mantener tareas pendientes.
-   Registrar errores recurrentes y soluciones verificadas.
-   Guardar resúmenes de sesiones.
-   Recuperar el estado después de reinicios.
-   Diferenciar información confirmada, inferida y pendiente de
    verificar.
-   Actualizar o invalidar memorias obsoletas.

### 3.2 RAG (Retrieval-Augmented Generation)

Recuperar información relevante desde una base de conocimiento externa.

Fuentes posibles:

-   Código fuente.
-   Documentación técnica.
-   Archivos README y Markdown.
-   Decisiones de arquitectura.
-   Especificaciones de funcionalidades.
-   Registros de errores.
-   Historial de cambios.
-   Documentación de frameworks y bibliotecas.

Funciones:

-   Fragmentación (chunking) configurable.
-   Generación de embeddings mediante modelos locales.
-   Búsqueda semántica.
-   Búsqueda textual y por símbolos.
-   Recuperación híbrida cuando esté disponible.
-   Reordenamiento de resultados (reranking) opcional.
-   Filtros por repositorio, módulo, lenguaje y tipo de archivo.
-   Actualización incremental del índice.
-   Exclusión de archivos irrelevantes o sensibles mediante reglas
    configurables.
-   Referencias a la fuente original de cada fragmento.

Tecnologías que pueden evaluarse:

-   Qdrant.
-   Chroma.
-   FAISS.
-   SQLite para metadatos y memoria estructurada.
-   Embeddings locales compatibles con Ollama u otros runtimes.

La recuperación debe ser medible: registrar relevancia, fuentes
recuperadas y utilidad de los resultados cuando sea posible.

------------------------------------------------------------------------

## 4. Indexación y comprensión del código

### 4.1 Semantic Code Indexer

Construir un índice del repositorio que permita localizar código por
estructura y significado, no solamente por coincidencia textual.

Capacidades:

-   Descubrir proyectos, soluciones y paquetes.
-   Identificar lenguajes y frameworks.
-   Indexar archivos y directorios.
-   Identificar clases, interfaces, métodos, propiedades y funciones.
-   Detectar referencias y dependencias.
-   Relacionar implementaciones con sus contratos.
-   Identificar puntos de entrada y configuración.
-   Reconocer pruebas asociadas a componentes.
-   Actualizar el índice cuando cambien los archivos.
-   Respetar archivos y directorios excluidos.

### 4.2 Herramientas especializadas por lenguaje

Para proyectos .NET:

-   Roslyn para análisis sintáctico y semántico.
-   Detección de símbolos y referencias.
-   Análisis de dependencias entre proyectos.
-   Diagnósticos del compilador y analizadores.
-   Navegación entre interfaces e implementaciones.

Para otros ecosistemas:

-   TypeScript Compiler API.
-   ESLint.
-   Language Server Protocol (LSP).
-   Herramientas propias de cada lenguaje.

### 4.3 Exploración eficiente

El agente debe preferir herramientas deterministas para tareas
mecánicas:

-   `ripgrep` para búsquedas textuales.
-   `fd` o equivalentes para localizar archivos.
-   Git para historial y diferencias.
-   Roslyn para símbolos y referencias .NET.
-   TypeScript Compiler API para proyectos TypeScript.
-   Herramientas de inspección de dependencias.
-   Lectura selectiva de archivos y rangos.

El objetivo es reducir tokens dedicados a búsquedas que pueden
resolverse con herramientas.

------------------------------------------------------------------------

## 5. Enrutamiento dinámico de modelos

### 5.1 Dynamic Model Router

Seleccionar el modelo más apropiado para cada operación.

Criterios:

-   Tipo de tarea.
-   Complejidad estimada.
-   Capacidad de razonamiento requerida.
-   Calidad observada del modelo en tareas similares.
-   Contexto máximo disponible.
-   RAM y VRAM disponibles.
-   Modelo actualmente cargado.
-   Latencia y velocidad de generación.
-   Compatibilidad con herramientas y formato de salida.

### 5.2 Especialización de modelos

Ejemplo de distribución configurable:

  Perfil                 Responsabilidades
  ---------------------- -----------------------------------------------
  Modelo pequeño         Clasificación, extracción y tareas mecánicas
  Modelo intermedio      Exploración, documentación y cambios acotados
  Modelo principal       Implementación compleja y depuración
  Modelo especializado   Código, revisión, embeddings o reranking

Los tamaños de parámetros son orientativos. La selección debe basarse en
pruebas reales y no únicamente en el número de parámetros.

### 5.3 Escalamiento

-   Comenzar con el modelo de menor coste que sea adecuado.
-   Detectar fallos repetidos, baja confianza o tareas bloqueadas.
-   Reintentar con más contexto o herramientas cuando corresponda.
-   Escalar a un modelo más capaz si está disponible.
-   Registrar el motivo del escalamiento.
-   Evitar cambiar de modelo sin conservar el estado de la tarea.

------------------------------------------------------------------------

## 6. Motor de ejecución autónoma

### 6.1 Autonomous Execution Engine

Permitir que el agente complete tareas mediante ciclos iterativos, sin
depender de una única generación extensa.

Flujo general:

1.  Interpretar el objetivo.
2.  Inspeccionar el repositorio.
3.  Elaborar un plan.
4.  Dividir el trabajo en subtareas.
5.  Seleccionar la siguiente subtarea.
6.  Recuperar el contexto necesario.
7.  Generar una modificación acotada.
8.  Aplicar los cambios.
9.  Ejecutar validaciones.
10. Analizar los resultados.
11. Corregir errores.
12. Actualizar memoria y estado.
13. Continuar hasta completar o bloquear la tarea.

### 6.2 Task Decomposition

-   Dividir solicitudes grandes en subtareas pequeñas.
-   Definir dependencias entre subtareas.
-   Establecer criterios de aceptación.
-   Identificar archivos potencialmente afectados.
-   Mantener un estado por subtarea: pendiente, en progreso, bloqueada,
    completada o fallida.
-   Evitar marcar como completada una tarea sin evidencia suficiente.
-   Permitir replanificación cuando cambien los requisitos o aparezcan
    errores.

### 6.3 Límites y políticas de ejecución

Configurar:

-   Máximo de iteraciones.
-   Tiempo máximo por tarea.
-   Número máximo de reintentos.
-   Presupuesto de tokens.
-   Presupuesto de herramientas.
-   Comandos permitidos y bloqueados.
-   Directorios autorizados.
-   Acciones que requieren aprobación humana.
-   Política de cambios destructivos.

El modo autónomo no debe equivaler a ejecución ilimitada ni a permisos
irrestrictos.

### 6.4 Continuidad entre llamadas

Cada llamada al modelo puede tener un límite de generación. El agente
debe dividir el trabajo en múltiples llamadas y conservar un estado
estructurado entre ellas.

El estado debe incluir:

-   Objetivo original.
-   Plan vigente.
-   Subtarea actual.
-   Cambios realizados.
-   Archivos afectados.
-   Resultados de compilación y pruebas.
-   Errores pendientes.
-   Decisiones tomadas.
-   Próxima acción recomendada.

------------------------------------------------------------------------

## 7. Validación determinista y autocorrección

### 7.1 Validation Engine

Utilizar herramientas externas para verificar el trabajo del modelo.

Ejemplos:

  Ecosistema   Validaciones
  ------------ -------------------------------------------------
  .NET         `dotnet build`, `dotnet test`, Roslyn Analyzers
  JavaScript   `npm run build`, ESLint, TypeScript
  Python       pytest, Ruff, mypy
  General      Formateadores, analizadores estáticos y pruebas

### 7.2 Correction Loop

Cuando una validación falla:

1.  Capturar código de salida y salida estándar.
2.  Extraer errores relevantes.
3.  Asociar errores con archivos y líneas.
4.  Recuperar el código relacionado.
5.  Solicitar una corrección acotada.
6.  Aplicar el cambio.
7.  Repetir la validación.
8.  Registrar el resultado.

### 7.3 Criterios de finalización

Una tarea solo debe declararse completada cuando se cumplan sus
criterios de aceptación.

Según el tipo de tarea, esto puede requerir:

-   Compilación exitosa.
-   Pruebas relevantes aprobadas.
-   Ausencia de diagnósticos bloqueantes.
-   Cambios dentro del alcance solicitado.
-   Revisión del diff.
-   Documentación actualizada cuando corresponda.

El modelo no debe ser el único juez de su propio resultado.

------------------------------------------------------------------------

## 8. Optimización de inferencia y hardware

### 8.1 Resource Optimizer

Monitorear y utilizar eficientemente los recursos disponibles.

Métricas:

-   RAM utilizada y disponible.
-   VRAM utilizada y disponible.
-   Uso de CPU y GPU.
-   Tiempo de carga del modelo.
-   Tokens por segundo.
-   Tiempo hasta el primer token.
-   Latencia por solicitud.
-   Tamaño del contexto.
-   Consumo de KV Cache cuando el runtime lo exponga.
-   Modelo activo y configuración de inferencia.

### 8.2 Cuantización de modelos

Soportar modelos cuantizados según el runtime y formato disponibles.

Ejemplos:

-   GGUF Q4.
-   GGUF Q5.
-   GGUF Q8.
-   Otros formatos compatibles.

La cuantización reduce el consumo de memoria, con posibles compromisos
de calidad, precisión y velocidad según el modelo y el hardware.

### 8.3 KV Cache

Cuando el runtime lo permita:

-   Configurar el tipo de datos de la KV Cache.
-   Evaluar cuantización de caché, por ejemplo Q8 o Q4.
-   Medir el ahorro de memoria.
-   Medir posibles impactos en calidad y rendimiento.
-   Ajustar el contexto máximo según los recursos disponibles.

La KV Cache crece con la longitud del contexto y depende de la
arquitectura del modelo, sus capas, dimensiones y tipo de datos.

### 8.4 Flash Attention

-   Habilitar Flash Attention cuando el runtime, modelo y hardware sean
    compatibles.
-   Detectar disponibilidad.
-   Permitir configuración explícita.
-   Medir impacto en memoria y rendimiento.
-   Mantener una alternativa compatible cuando no esté disponible.

### 8.5 CPU/GPU Offloading

-   Configurar distribución de capas entre CPU y GPU cuando el runtime
    lo admita.
-   Ajustar el número de capas descargadas a GPU.
-   Considerar memoria disponible y rendimiento.
-   Evitar configuraciones que provoquen swapping excesivo.
-   Permitir perfiles de ejecución para hardware diferente.

### 8.6 Prompt Caching

Cuando el runtime lo soporte:

-   Reutilizar prefijos idénticos.
-   Separar instrucciones estables de contenido variable.
-   Evitar invalidaciones innecesarias de caché.
-   Medir tokens reutilizados y latencia ahorrada.

El almacenamiento en caché de prefijos depende del backend y no debe
asumirse como una capacidad universal de Ollama.

### 8.7 Speculative Decoding

Evaluar soporte para generación especulativa con un modelo auxiliar y
uno principal.

-   El modelo auxiliar propone tokens.
-   El modelo principal verifica las propuestas.
-   Se aceptan los tokens que cumplen el mecanismo de verificación.
-   Se mide la tasa de aceptación y la aceleración real.
-   Se considera el consumo adicional de memoria.

Debe habilitarse únicamente cuando el runtime y la combinación de
modelos sean compatibles y las mediciones demuestren una mejora.

------------------------------------------------------------------------

## 9. Herramientas y extensibilidad

### 9.1 Tool Calling

El agente debe poder invocar herramientas para realizar operaciones
verificables.

Categorías:

-   Sistema de archivos.
-   Terminal.
-   Git.
-   Búsqueda de código.
-   Análisis semántico.
-   Compilación.
-   Pruebas.
-   Documentación.
-   Gestión de tareas.
-   Bases de datos locales.
-   Servicios externos autorizados.

### 9.2 MCP (Model Context Protocol)

-   Conectar servidores MCP.
-   Descubrir herramientas disponibles.
-   Exponer descripciones y esquemas al modelo.
-   Ejecutar herramientas con validación de argumentos.
-   Gestionar errores y timeouts.
-   Registrar invocaciones.
-   Aplicar permisos por herramienta.
-   Solicitar aprobación para operaciones sensibles.

### 9.3 Seguridad de herramientas

-   Restringir el acceso al sistema de archivos.
-   Validar rutas y argumentos.
-   Controlar comandos ejecutables.
-   Evitar exposición accidental de secretos.
-   Separar permisos de lectura y escritura.
-   Registrar acciones realizadas.
-   Solicitar aprobación para operaciones destructivas o externas.
-   Ejecutar procesos en entornos aislados cuando sea viable.

------------------------------------------------------------------------

## 10. Recuperación y continuidad de sesiones

### 10.1 Recovery Engine

Permitir que el agente continúe una tarea después de:

-   Cierre de la aplicación.
-   Reinicio del equipo.
-   Interrupción del proceso.
-   Error del runtime.
-   Descarga o cambio de modelo.
-   Fallo de una herramienta.

### 10.2 Checkpoints

Guardar puntos de recuperación con:

-   Identificador de sesión.
-   Objetivo y plan.
-   Estado de subtareas.
-   Resumen de contexto.
-   Archivos modificados.
-   Hash o referencia del estado del repositorio.
-   Resultados de validación.
-   Modelo y configuración utilizados.
-   Próxima acción.

### 10.3 Restauración

-   Listar sesiones recuperables.
-   Restaurar el último checkpoint válido.
-   Detectar cambios externos en el repositorio.
-   Evitar sobrescribir modificaciones ajenas.
-   Permitir continuar, revisar o descartar una sesión.
-   Mantener un historial de checkpoints.

------------------------------------------------------------------------

## 11. Observabilidad y evaluación

### 11.1 Métricas del agente

Registrar:

-   Tokens de entrada y salida.
-   Tokens por segundo.
-   Tiempo hasta el primer token.
-   Duración de cada llamada.
-   Número de iteraciones.
-   Número de herramientas invocadas.
-   Compilaciones y pruebas ejecutadas.
-   Errores detectados y corregidos.
-   Reintentos.
-   Escalamientos de modelo.
-   Consumo de RAM y VRAM.
-   Resultado final y criterios satisfechos.

### 11.2 Evaluación de calidad

-   Crear tareas de prueba reproducibles.
-   Comparar modelos y cuantizaciones.
-   Medir tasa de compilación exitosa.
-   Medir tasa de pruebas aprobadas.
-   Medir tiempo de resolución.
-   Medir consumo de tokens y memoria.
-   Comparar estrategias de recuperación de contexto.
-   Detectar regresiones del agente.

Las métricas deben evaluar trabajo completado, no solamente cantidad de
tokens generados.

------------------------------------------------------------------------

## 12. Interfaces de usuario

El motor debe poder utilizarse desde diferentes interfaces sin duplicar
la lógica central.

### Desktop

-   Gestión de proyectos y repositorios.
-   Selección de modelos.
-   Configuración de recursos.
-   Visualización del plan y subtareas.
-   Seguimiento de herramientas.
-   Diff de cambios.
-   Logs de compilación y pruebas.
-   Gestión de sesiones y checkpoints.

### TUI

-   Interfaz de terminal.
-   Conversación con el agente.
-   Estado de ejecución.
-   Aprobación de herramientas.
-   Visualización de cambios.
-   Comandos rápidos.
-   Recuperación de sesiones.

### Mobile

-   Supervisión de tareas.
-   Consulta del progreso.
-   Notificaciones.
-   Aprobación o rechazo de acciones.
-   Revisión de resultados y errores.
-   Continuación de conversaciones.

Las interfaces deben consumir una API o capa de aplicación compartida
para mantener un comportamiento consistente.

------------------------------------------------------------------------

## 13. Principios de diseño

1.  **Contexto antes que volumen:** proporcionar información relevante
    en lugar de enviar todo el repositorio.
2.  **Herramientas antes que suposiciones:** utilizar mecanismos
    deterministas para búsquedas, cálculos y validaciones.
3.  **Trabajo incremental:** dividir tareas grandes en cambios pequeños
    y verificables.
4.  **Memoria externa:** no depender de que el modelo recuerde
    conversaciones anteriores.
5.  **Adaptación al hardware:** ajustar inferencia y contexto a los
    recursos reales.
6.  **Escalamiento inteligente:** utilizar modelos más capaces solamente
    cuando sea necesario.
7.  **Persistencia:** permitir que las tareas sobrevivan a
    interrupciones.
8.  **Trazabilidad:** conservar fuentes, decisiones, cambios y
    resultados.
9.  **Seguridad:** limitar permisos y exigir aprobación para operaciones
    sensibles.
10. **Verificación:** no confundir una respuesta convincente con una
    implementación correcta.

------------------------------------------------------------------------

## 14. Roadmap funcional sugerido

### Fase 1 --- Núcleo del agente

-   [ ] Integración con Ollama.
-   [ ] Context Manager básico.
-   [ ] Presupuesto de tokens y reserva de generación.
-   [ ] Exploración de repositorios.
-   [ ] Lectura y modificación de archivos.
-   [ ] Ejecución de comandos.
-   [ ] Bucle autónomo básico.
-   [ ] Captura de errores.

### Fase 2 --- Contexto y memoria

-   [ ] Resúmenes de sesión.
-   [ ] Memoria persistente.
-   [ ] Checkpoints.
-   [ ] Recuperación de sesiones.
-   [ ] Indexación de archivos.
-   [ ] Búsqueda semántica.
-   [ ] RAG.
-   [ ] Presupuesto adaptativo de contexto.

### Fase 3 --- Programación avanzada

-   [ ] Descomposición de tareas.
-   [ ] Indexación semántica de código.
-   [ ] Integración con Roslyn.
-   [ ] Integración con TypeScript Compiler API.
-   [ ] Validación automatizada.
-   [ ] Bucle de autocorrección.
-   [ ] Gestión de dependencias y pruebas.

### Fase 4 --- Optimización

-   [ ] Monitor de RAM y VRAM.
-   [ ] Perfiles de cuantización.
-   [ ] Configuración de KV Cache.
-   [ ] Flash Attention cuando sea compatible.
-   [ ] CPU/GPU Offloading.
-   [ ] Prompt Caching cuando sea compatible.
-   [ ] Evaluación de Speculative Decoding.
-   [ ] Enrutamiento dinámico de modelos.

### Fase 5 --- Ecosistema

-   [ ] Integración MCP.
-   [ ] Permisos granulares.
-   [ ] Interfaz desktop.
-   [ ] Interfaz TUI.
-   [ ] Interfaz mobile.
-   [ ] Observabilidad avanzada.
-   [ ] Benchmarks reproducibles.
-   [ ] Sistema de evaluación de calidad.

------------------------------------------------------------------------

## 15. Resultado esperado

Un agente local de programación que:

-   Trabaje con modelos de diferentes tamaños.
-   Mantenga el contexto bajo control.
-   Comprenda repositorios mediante indexación y recuperación.
-   Recuerde decisiones y progreso entre sesiones.
-   Divida tareas complejas en subtareas manejables.
-   Genere y modifique código de manera incremental.
-   Compile, pruebe y corrija sus implementaciones.
-   Utilice herramientas externas para reducir trabajo mecánico.
-   Se adapte a la memoria y capacidad de cómputo disponibles.
-   Continúe trabajos después de interrupciones.
-   Proporcione evidencia verificable de lo que completó.

**La métrica principal de éxito no será cuántos tokens puede generar el
modelo, sino cuánto trabajo de ingeniería correcto y verificable puede
completar el agente con los recursos disponibles.**