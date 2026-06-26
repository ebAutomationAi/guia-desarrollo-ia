# Guía de Desarrollo con IA — Metodología Completa

> **Cómo usar esta guía:**
> Proporciona este documento a una IA al inicio de cualquier proyecto nuevo.
> La IA leerá la metodología y te hará las preguntas necesarias para completar
> todas las plantillas antes de escribir una sola línea de código.

---

## PARTE 1 — FUNDAMENTOS

### 1.1 El cambio de paradigma (2026)

El rol del desarrollador ha cambiado:

- **Antes:** teclear código
- **Ahora:** dirigir inteligencia artificial

**Las 4 claves del desarrollador con IA:**
- Crear software no es programar
- Los fundamentos importan más que nunca
- Tú diriges, la IA ejecuta
- Utilizar IA no es opcional

**Regla de oro:** La IA ejecuta, pero el responsable del proyecto eres tú.

---

### 1.2 Qué es un LLM (conceptos esenciales)

| Concepto | Definición práctica |
|----------|-------------------|
| **LLM** | Modelo que predice el siguiente token. No piensa, calcula probabilidades |
| **Tokens** | Unidad mínima de procesamiento. Palabras, sílabas o letras. También es la unidad de coste |
| **Parámetros** | "Conexiones neuronales" del modelo. Más parámetros = más capacidad |
| **Ventana de contexto** | Memoria a corto plazo. Si se llena, el modelo "olvida" el inicio |
| **Alucinaciones** | El modelo inventa información cuando no sabe la respuesta |
| **Latencia** | Tiempo desde que envías hasta que llega el primer token |
| **Razonamiento** | Modelos que pausan, planifican y verifican antes de responder |

### 1.3 Elección de modelo

Regla: **Potencia ↔ Velocidad ↔ Coste**

| Tarea | Modelo recomendado |
|-------|--------------------|
| Arquitectura, decisiones críticas | Modelo potente (Opus, GPT-5) |
| Trabajo diario, código normal | Modelo medio (Sonnet, GPT-4o) |
| Tareas mecánicas, resúmenes | Modelo rápido y barato (Haiku, GPT-4o mini) |

---

### 1.4 Anatomía del Prompt Perfecto

Todo prompt profesional tiene 5 ejes:

```
[1. ROL]
Actúa como [especialidad + nivel de experiencia].

[2. CONTEXTO]
Estoy construyendo [descripción del proyecto]. 
Tecnologías: [stack]. El problema: [descripción].

[3. TAREA]
Necesito que [acción específica y concreta].

[4. RESTRICCIONES]
- [Restricción técnica 1]
- [Restricción técnica 2]
- [Regla de seguridad]

[5. FORMATO DE SALIDA]
Devuélveme [formato exacto: código comentado / tabla / lista / JSON].
```

**Ejemplo malo:** `"Haz un código para un login en Python."`

**Ejemplo bueno:**
```
[1. Rol] Actúa como desarrollador backend Senior especializado en ciberseguridad.
[2. Contexto] Estoy construyendo una API REST para un e-commerce usando Python 3.14.
[3. Tarea] Escribe un endpoint para el login de usuarios.
[4. Restricciones] Framework FastAPI. Recibe email y contraseña. Valida contra 
PostgreSQL. Devuelve JWT. Error 401 si falla. Contraseñas hasheadas con bcrypt.
[5. Formato] Solo el bloque de código comentado, sin explicaciones previas.
```

---

### 1.5 Checklist de código seguro con IA

Antes de aprobar cualquier código generado por IA:

- [ ] Di el contexto y pediste seguridad por adelantado
- [ ] Leíste el código entero y lo entiendes
- [ ] Lo que no entiendes, lo pediste explicado
- [ ] No aprobaste nada a ciegas
- [ ] Pasaste tests y verificaste que no hay datos sensibles
- [ ] No pegaste claves ni datos reales de clientes en ningún prompt

---

## PARTE 2 — HARNESS ENGINEERING (Guardarraíles)

### 2.1 ¿Qué es un Arnés?

El indeterminismo de los LLM requiere guardarraíles profesionales. Un arnés es el conjunto de archivos y configuraciones que garantiza que el agente trabaje bajo convenciones estrictas.

**Componentes del arnés:**

| Componente | Archivo | Función |
|------------|---------|---------|
| Instrucciones generales | `AGENTS.md` / `CLAUDE.md` | System prompt persistente del proyecto |
| Skills | `.claude/skills/` o `.opencode/skills/` | Conocimiento interno del agente |
| MCPs | Configuración MCP | Conexión a servicios externos |
| Comandos | `.claude/commands/` o `.opencode/commands/` | Acciones repetitivas invocables |

---

### 2.2 Plantilla AGENTS.md

> **Regla:** No debe superar 500 líneas. El agente lo consulta antes de cada acción.

```markdown
# [Nombre del proyecto]

[Una o dos frases: qué es el proyecto y para quién.]

## Stack
- Lenguaje: [ej. TypeScript estricto / Node.js ES modules]
- Framework / runtime: [ej. Node 22 + Express 5]
- Base de datos: [ej. PostgreSQL con Prisma / SQLite / ninguna]
- Tests: [ej. Vitest / Jest / ninguno]
- OS objetivo: [ej. Windows 11 / Ubuntu 24 ARM64]

## Comandos
- `[comando dev]`   — arranca el servidor en local
- `[comando test]`  — ejecuta los tests (deben pasar antes de cada commit)
- `[comando lint]`  — revisa el estilo (antes de cada PR)
- `[comando build]` — compila para producción

## Estructura del proyecto
- `[carpeta]/` — [qué contiene]
- `[carpeta]/` — [qué contiene]
- `[carpeta]/` — [qué contiene]

## Convenciones
- [Estilo de nombres, ej. camelCase para variables y funciones]
- [Dónde van los tests, ej. al lado del archivo: foo.ts + foo.test.ts]
- [Manejo de errores, ej. clases propias en src/errors/]
- [Patrón a seguir, ej. validar toda entrada del usuario antes de usarla]

## No hagas
- [Límite duro, ej. no instalar dependencias sin avisar]
- [Zona prohibida, ej. no tocar src/legacy/, está congelada]
- [Regla de seguridad, ej. no subir archivos .env* al repositorio]
- [Antipatrón, ej. no usar any en TypeScript sin justificarlo]

## Flujo de trabajo
- Antes de una tarea no trivial, propón un plan y espera mi OK
- Una tarea a la vez; al terminar, dime qué cambiaste para que lo revise
- Si no estás seguro al 80%, pregunta. No inventes
- Muestra siempre el diff antes de escribir

## Documentación
- [Referencias a más reglas, contexto, specs y especificaciones]
- [Rutas a archivos importantes del proyecto]
```

---

### 2.3 Skills vs MCPs

| | Skills | MCPs |
|--|--------|------|
| **Qué son** | Instrucciones / mejores prácticas | Conexión a servicios externos |
| **Cuándo se usan** | El agente las lee antes de actuar en su dominio | En tiempo real, cuando la tarea lo requiere |
| **Ejemplo** | `frontend-design` — reglas de diseño React | Context7 — documentación actualizada de librerías |
| **Formato** | Archivos `SKILL.md` + scripts opcionales | Servidor MCP con API estándar JSON-RPC |
| **Principio** | MCPs: servicios externos. Skills: conocimiento interno |

**MCPs recomendados para empezar:**
- **Context7** — documentación actualizada de cualquier librería (evita alucinaciones de API)
- **Google Drive** — acceso a documentos
- **GitHub** — acceso a repositorios

---

### 2.4 Comandos personalizados

Los comandos se guardan en `.opencode/commands/` o `.claude/commands/` como archivos `.md`.

```markdown
# /[nombre-comando]

Descripción: [qué hace este comando en una frase]
Modo: build

## Pasos
1. [Paso 1 exacto]
2. [Paso 2 exacto]
3. [Verificación]
```

**Diferencia clave:**
- **Skills:** conocimiento interno — el agente los carga solo cuando los necesita
- **Comandos:** acciones repetitivas — solo se ejecutan cuando tú los invocas con `/`

---

## PARTE 3 — SPEC-DRIVEN DEVELOPMENT (SDD)

### 3.1 ¿Qué es SDD y por qué usarlo?

SDD es una estrategia de mitigación de riesgos frente al indeterminismo de la IA.

**Sin SDD:** desarrollo rápido pero código que no siempre coincide con lo que buscas.
**Con SDD:** especificación clara → implementación guiada → resultado predecible.

**Problemas que resuelve:**

| Problema | Cómo lo resuelve SDD |
|----------|---------------------|
| Pérdida de contexto entre sesiones | La spec es la memoria persistente del proyecto |
| Cambios de rumbo invisibles | Cada cambio pasa por actualizar la spec |
| Ambigüedad / indeterminismo | La spec actúa como contrato técnico |
| Vibe coding (prueba/error) | Implementación precisa desde el primer intento |
| Deuda cognitiva | El ingeniero valida intenciones, no corrige líneas |

---

### 3.2 El ciclo SDD

```
Especificación → Plan → Tareas → Implementación → Verificación
    (qué)        (cómo)  (pasos)    (ejecutar)       (validar)
                                        ↑                  |
                                        └──────────────────┘
                                              (repite)
```

**Los 6 pasos:**

1. **Constitución** *(una vez por proyecto)* — las reglas generales
2. **Specify** — qué se va a construir, con criterios de aceptación
3. **Plan** — cómo se va a construir (enfoque técnico, archivos, datos)
4. **Tasks** — el plan dividido en tareas pequeñas y verificables
5. **Implement** — el agente ejecuta las tareas, una a una
6. **Verify** — se valida contra los criterios de aceptación; si falla, se ajusta

---

### 3.3 Niveles de SDD

| Nivel | Descripción | Cuándo usar |
|-------|-------------|-------------|
| **Spec-first** | Escribes la spec, generas el código una vez, luego editas el código directamente | Proyectos pequeños o prototipos |
| **Spec-anchored** *(recomendado)* | La spec se mantiene viva: cada cambio importante actualiza la spec primero | La mayoría de proyectos |
| **Spec-as-source** | La spec es lo único que editas; el código se regenera siempre desde ella | Experimental, poco común |

---

### 3.4 Estructura de carpetas SDD

```
mi-proyecto/
├── spec/
│   ├── constitution/
│   │   ├── mission.md       ← qué construimos y para quién
│   │   ├── tech-stack.md    ← tecnologías y convenciones
│   │   └── roadmap.md       ← orden de las features
│   └── features/
│       ├── 001-feature-nombre/
│       │   ├── spec.md      ← qué hace + criterios de aceptación
│       │   ├── plan.md      ← cómo se implementa
│       │   └── tasks.md     ← checklist de tareas verificables
│       └── 002-feature-nombre/
│           └── ...
└── codigo/                  ← el código que genera el agente
```

---

### 3.5 Plantillas SDD

**`spec/constitution/mission.md`**
```markdown
# Misión del proyecto

## Qué construimos
[Descripción en 2-3 frases de qué es el proyecto]

## Para quién
[Perfil del usuario objetivo]

## Problema que resuelve
[El problema concreto que existía antes de este proyecto]

## Qué NO es este proyecto
[Límites explícitos del scope]

## Criterios de éxito
- [ ] [Criterio 1 medible]
- [ ] [Criterio 2 medible]
- [ ] [Criterio 3 medible]
```

**`spec/constitution/tech-stack.md`**
```markdown
# Stack tecnológico

## Lenguajes
- [Lenguaje principal + versión]

## Frameworks y librerías principales
- [Nombre] v[versión] — [para qué se usa]

## Infraestructura
- Hosting: [dónde se despliega]
- Base de datos: [qué base de datos]
- OS objetivo: [sistema operativo]

## Convenciones
- Nombrado: [camelCase / snake_case / etc.]
- Commits: [conventional commits / libre]
- Branching: [main + feature branches / trunk-based]

## Restricciones
- [Restricción 1, ej. sin dependencias externas de pago]
- [Restricción 2, ej. compatible con ARM64]
```

**`spec/features/001-nombre/spec.md`**
```markdown
# Feature: [Nombre de la feature]

## Descripción
[Qué hace esta feature en 2-3 frases]

## Usuario objetivo
[Quién usa esta feature y en qué contexto]

## Criterios de aceptación
- [ ] [CA-1] [Condición verificable]
- [ ] [CA-2] [Condición verificable]
- [ ] [CA-3] [Condición verificable]

## Inputs
- [Input 1]: [tipo y descripción]
- [Input 2]: [tipo y descripción]

## Outputs
- [Output 1]: [tipo y descripción]

## Casos límite
- [Qué pasa si el input está vacío]
- [Qué pasa si el servicio externo falla]

## Lo que NO hace esta feature
- [Límite explícito 1]
- [Límite explícito 2]
```

**`spec/features/001-nombre/plan.md`**
```markdown
# Plan de implementación: [Nombre de la feature]

## Enfoque técnico
[Descripción del enfoque en 3-5 frases]

## Archivos que se crean
- `[ruta/archivo.ext]` — [qué contiene]

## Archivos que se modifican
- `[ruta/archivo.ext]` — [qué cambia y por qué]

## Dependencias nuevas
- [Ninguna / nombre@versión — para qué]

## Riesgos técnicos
- [Riesgo 1] → [Mitigación]
- [Riesgo 2] → [Mitigación]
```

**`spec/features/001-nombre/tasks.md`**
```markdown
# Tareas: [Nombre de la feature]

## Checklist de implementación

- [ ] T-01: [Tarea atómica y verificable]
- [ ] T-02: [Tarea atómica y verificable]
- [ ] T-03: [Tarea atómica y verificable]

## Checklist de verificación

- [ ] V-01: [CA-1] pasa ✓
- [ ] V-02: [CA-2] pasa ✓
- [ ] V-03: Tests ejecutados sin errores
- [ ] V-04: No hay datos sensibles en el código
- [ ] V-05: AGENTS.md actualizado si hubo cambios estructurales
```

---

## PARTE 4 — MULTIAGENTES

### 4.1 Cuándo usar múltiples agentes

Un agente generalista se desborda con proyectos complejos. Los sub-agentes permiten:

- **Aislar contexto:** el sub-agente hace el trabajo duro y devuelve solo la conclusión
- **Especializar con permisos mínimos:** cada agente tiene un rol concreto y restringido

### 4.2 Los tres roles del flujo multiagente

```
Tarea → Coordinador → Implementador → Verificador → ¿pasa? sí/no
                           ↑               |
                           └───────────────┘
                                (repite)
```

| Rol | Qué hace | Qué NO hace |
|-----|----------|-------------|
| **Coordinador** | Lee la tarea, la divide, reparte el trabajo | No escribe código |
| **Implementador** | Recibe subtarea concreta y la ejecuta | No decide arquitectura |
| **Verificador** | Corre tests, busca fallos, comprueba criterios | No corrige — devuelve informe |

### 4.3 Plantilla de sub-agente

```markdown
# [Nombre del sub-agente]

## Rol
[Una frase: qué tipo de agente es y para qué se especializa]

## Cuándo invocarme
- [Situación 1]
- [Situación 2]

## Cuándo NO invocarme
- [Situación donde otro agente es mejor]

## Permisos
- Puede leer: [qué archivos/carpetas]
- Puede escribir: [qué archivos/carpetas]
- No puede tocar: [zonas prohibidas]

## Instrucciones específicas
[Reglas particulares de este sub-agente]
```

---

## PARTE 5 — MEMORIA Y VERIFICACIÓN

### 5.1 Gestión de la memoria y contexto

**Problema:** los agentes consumen tokens sin criterio y se quedan sin contexto.

**Soluciones:**

| Técnica | Cómo | Cuándo |
|---------|------|--------|
| **Documentación de sesión** | Carpeta `/docs` donde el agente guarda notas y tareas realizadas | Proyectos largos o con múltiples sesiones |
| **`/compact`** | Resume el historial crítico sin perder información esencial | Cuando el contexto está al 70%+ de uso |
| **`/new`** | Abre sesión nueva desde cero | Solo si el tema cambia completamente |

> **Preferir `/compact` sobre `/new`** — preserva la continuidad del razonamiento agéntico.

### 5.2 Bucle de verificación

```
Escribir → Testear → Corregir → (repite hasta que pase)
```

**Reglas:**
- El desarrollador actúa como director del proceso
- El agente se autocorrige y valida sus resultados
- Nunca aprobar código sin entenderlo
- El bucle termina cuando los criterios de aceptación de la spec se cumplen

---

## PARTE 6 — LOOP ENGINEERING

### 6.1 ¿Qué es?

Diseño y optimización de bucles autónomos donde la IA itera independientemente hasta satisfacer las condiciones de salida.

```
Actuar → Observar → Corregir → (repite hasta cumplir el criterio)
```

**Ejemplo:** `"Arregla todos los tests"` → el agente prueba, ve qué falla, corrige y vuelve a probar hasta que todo funciona.

### 6.2 Dónde encaja cada disciplina

```
Prompt engineering   → qué pides
Context engineering  → qué sabe
Harness engineering  → su entorno (AGENTS.md, Skills, MCPs)
Loop engineering     → cómo itera
```

---

## PARTE 7 — CHECKLIST DE INICIO DE PROYECTO

### 7.1 Antes de escribir una sola línea de código

Usa este checklist con la IA al iniciar cualquier proyecto:

**Constitución del proyecto**
- [ ] `spec/constitution/mission.md` completado
- [ ] `spec/constitution/tech-stack.md` completado
- [ ] `spec/constitution/roadmap.md` completado

**Harness**
- [ ] `AGENTS.md` creado con las 7 secciones
- [ ] Skills relevantes identificados y configurados
- [ ] MCPs necesarios configurados (mínimo: Context7)
- [ ] Comandos personalizados creados para acciones repetitivas

**Primera feature**
- [ ] `spec/features/001-nombre/spec.md` con criterios de aceptación
- [ ] `spec/features/001-nombre/plan.md` con enfoque técnico
- [ ] `spec/features/001-nombre/tasks.md` con checklist verificable

**Sub-agentes** *(si el proyecto es complejo)*
- [ ] Coordinador definido
- [ ] Implementador(es) definido(s)
- [ ] Verificador definido

---

### 7.2 Preguntas que la IA debe hacerte antes de empezar

Cuando proporciones esta guía a una IA, debe preguntarte:

**Sobre la misión:**
1. ¿Qué construimos exactamente y para quién?
2. ¿Qué problema concreto resuelve?
3. ¿Qué NO es este proyecto? (límites de scope)
4. ¿Cuáles son los 3 criterios de éxito medibles?

**Sobre el stack:**
5. ¿Qué lenguaje(s) y versiones?
6. ¿Qué frameworks o librerías ya están decididas?
7. ¿Dónde se despliega? ¿Qué OS objetivo?
8. ¿Hay restricciones técnicas críticas? (ARM64, sin dependencias de pago, etc.)

**Sobre el harness:**
9. ¿Qué herramienta de agente usas? (Claude Code, OpenCode, Cursor...)
10. ¿Tienes ya algún MCP configurado?
11. ¿Qué acciones repetitivas hay que convertir en comandos?

**Sobre la primera feature:**
12. ¿Cuál es la feature mínima para que el proyecto sea funcional?
13. ¿Cuáles son sus criterios de aceptación concretos y verificables?
14. ¿Qué inputs recibe y qué outputs produce?

**Sobre sub-agentes** *(si el proyecto es grande):*
15. ¿Qué partes del proyecto requieren especialización separada?
16. ¿Qué zonas del código son intocables o de alta sensibilidad?

---

## PARTE 8 — REGLAS DE ORO

Estas reglas se aplican siempre, en cualquier proyecto:

1. **Tú diriges, la IA ejecuta.** La potencia sin control no sirve de nada.
2. **Spec antes que código.** Nunca pidas implementar algo sin especificación.
3. **Una tarea a la vez.** Al terminar, revisar antes de la siguiente.
4. **Diff antes de escribir.** El agente siempre muestra los cambios antes de aplicarlos.
5. **Si no estás seguro al 80%, pregunta.** No inventes. No adivinamos.
6. **Los fundamentos importan.** La sintaxis la genera la IA; el diseño y la evaluación crítica son tuyas.
7. **Plan Mode para lo grande, Build Mode para lo pequeño.**
8. **`/compact` antes de que el contexto se llene.** No esperes a que el modelo olvide el inicio.
9. **Nunca credenciales en prompts.** Nunca datos reales de usuarios en el contexto del modelo.
10. **La spec es la memoria del proyecto.** Si no está en la spec, no existe.

---

## APÉNDICE — REFERENCIA RÁPIDA DE HERRAMIENTAS

### Editores AI-first

| Herramienta | Tipo | Mejor para |
|------------|------|------------|
| Claude Code | Terminal-first / ADE | Proyectos con archivos, Claude nativo |
| OpenCode | Terminal-first, open-source | Agnóstico al modelo, gratis |
| Cursor | IDE-first | Integrado en VSCode |
| Codex | Cloud/Async | Tareas largas desatendidas |

### Recursos de referencia

| Recurso | URL | Para qué |
|---------|-----|----------|
| Comparativa de modelos | artificialanalysis.ai/leaderboards/models | Elegir modelo según tarea |
| Precios LLM | llm-stats.com | Comparar costes |
| Context7 | context7.com | Documentación actualizada de librerías |
| Directorio MCPs | mcp.directory / mcpservers.org | Encontrar MCPs útiles |
| Plantillas AGENTS.md | agents.md | Referencia de estructura |
| SWE-Bench | llm-stats.com/benchmarks/swe-bench-verified | Benchmark de capacidad de código |

---

*Guía generada a partir del Curso de Desarrollo con IA — BIG School × {m} — Días 1, 2 y 3*
*Versión 1.0 — Junio 2026*
