# 001 · Análisis por código, coach y planificador como roles separados, y contexto más allá de las métricas

- **Estado:** aceptada (3 de diciembre de 2026)
- **Decide:** Leticia Martín
- **Relacionado:** #55 (coach v1), #57 (propuestas con confirmación), #54 (entrenos no hechos), #69 (diario de la atleta)

## Contexto

CoachIA tiene un coach conversacional (#55) que usa un solo modelo, Claude Haiku 5.5. El siguiente paso es que proponga y adapte entrenos (#57). Antes había que aclarar tres dudas:

1. ¿Quién analiza los entrenos: el modelo u otra cosa?
2. ¿El que conversa y el que propone entrenos tienen que ser el mismo?
3. Si las métricas las calcula el código, ¿el modelo sólo verá números? Un entrenador de verdad no se basa sólo en métricas: tiene en cuenta cómo estás, cómo duermes, lo que te pasa y la serie de entrenos, no uno suelto.

Vocabulario de esta decisión:

- **Modelo (LLM):** el que entiende y genera texto. No tiene memoria ni datos propios, sólo lo que recibe en cada llamada.
- **Agente:** el programa que rodea al modelo. Decide qué contexto le da, qué herramientas puede usar, en qué orden y con qué reglas.
- **Código determinista:** cálculos exactos y testeables, sin IA.

## Decisión

### 1. Tres capas con responsabilidades distintas

| Capa | Qué hace | Quién lo hace |
|---|---|---|
| **Análisis** | Zonas, TSS, CTL/ATL/TSB, cumplimiento, progresión, tendencias y semáforos del estado de la atleta | **Código**, nunca el LLM |
| **Planificador** («el entrenador») | Propone o adapta entrenos con una salida estructurada (JSON validado) | **Modelo**, con su propio rol y prompt |
| **Coach** (agente conversacional) | Habla con la atleta, interpreta, pregunta y explica. Cuando hay que cambiar el plan, llama al planificador y pide confirmación | **Modelo**, con herramientas |

- Entre el planificador y el plan hay un **validador determinista**, que comprueba la carga, el descanso, la disponibilidad y las carreras. Si la propuesta no pasa, se rehace o se cae a una regla segura.
- **Nada cambia el plan sin la confirmación de la atleta.**
- La **memoria compartida es la base de datos**, no el modelo. El planificador guarda lo que propone y su motivo (`planned_workouts` y, más adelante, `coach_decisions`), y el coach lo lee con sus herramientas.

### 2. Mismo modelo o modelos distintos: lo decide la evaluación

El coach y el planificador son **roles separados**. Pueden usar el mismo modelo con distinto prompt, o el planificador uno más capaz, porque se llama pocas veces y razonar un plan es más difícil. No se decide a ojo: lo decide la evaluación de `apps/api/evals/coach`, que ya incluye casos de adaptación de entrenos. Todo su coste cuenta dentro del límite de 4 €/mes.

### 3. El modelo no se basa sólo en números

Que el código calcule las métricas no limita lo que ve el modelo. El código se encarga de **lo que se puede medir con exactitud**, y el modelo **combina e interpreta** eso con todo lo demás. Su contexto incluye:

- **métricas y tendencias** de varias semanas, no un entreno suelto;
- **objetivos y preferencias** confirmados, y carreras;
- **circunstancias**: calendario (viajes, salud), lo que la atleta cuenta en el chat y el motivo de un entreno no hecho;
- **cómo se sintió en cada entreno**: RPE, sensaciones, molestias y notas (#69);
- **bienestar diario**: sueño, HRV, FC en reposo, estrés, ánimo y ciclo (#69);
- un **estado de la atleta** que resume todo con semáforos calculados por código.

El coach no recibe todo de golpe, que sería caro y le añadiría ruido. Empieza por un **resumen compacto** y tiene **herramientas para profundizar** en un entreno o en una semana cuando lo necesita (*context engineering*).

## Alternativas descartadas

- **Que el LLM analice los entrenos y calcule las métricas.** Se equivoca con los números, no se puede testear y es más caro. Además, el proyecto lo prohíbe: «el LLM trabaja sobre datos calculados; nunca calcula métricas ni inventa datos».
- **Un solo prompt que converse y planifique a la vez.** Mezcla dos tareas con salidas distintas (texto libre frente a JSON validable), complica la evaluación y no permite usar un modelo distinto para planificar.
- **Dar al modelo los datos en bruto,** por ejemplo los ficheros FIT segundo a segundo. Sale caro, mete ruido y supera el contexto útil. Se le da un resumen y el detalle sólo cuando lo pide.
- **Entrenar (*fine-tuning*) un modelo propio para planificar ahora.** No hay datos suficientes. Se registran las decisiones desde el principio para que ese dataset exista más adelante.

## Consecuencias

- El planificador y el coach se implementarán como **nodos de un grafo (LangGraph)**: seguridad → contexto → entrenador → validador → pausa para confirmar → aplicar. La pausa es un *interrupt* (*human-in-the-loop*).
- Hace falta recoger **datos cualitativos** que hoy no existen (#69). Es la siguiente pieza de datos y la lidera la autora.
- Cada propuesta y su resultado quedan registrados, lo que permitirá evaluar el coach y, en el futuro, entrenar con datos propios.
- Más piezas que mantener (dos roles, un validador, nuevas tablas), a cambio de un coach más fiable, testeable y explicable.
