# Corpus Stack — MVP Definition

**Proyecto:** Corpus Stack (PWA de Gestión Biológica Integral)
**Versión:** 0.3 (perfil de usuario + stack Cloudflare confirmado)
**Estado:** Definición cerrada, listo para arquitectura técnica detallada
**Tipo de release:** Uso personal (n=1)

---

## 1. Resumen ejecutivo

Corpus Stack es una PWA offline-first de uso personal que unifica entrenamiento, nutrición, sueño y métricas corporales básicas, con una capa de Q&A asistida por LLM que responde preguntas analíticas sobre los datos del usuario.

La pieza diferenciadora no es el logging (eso ya existe en muchas apps), sino el **orquestador de herramientas en backend** que permite al LLM razonar sobre datos agregados de forma determinista — sin alucinar — y proponer ajustes accionables, incluyendo rutinas de entrenamiento que vuelven al tracker como sesión planificada.

Toda la inteligencia del Q&A se apoya en un **perfil de usuario versionado** (metas, nivel, restricciones), porque sin baseline las recomendaciones son genéricas e inútiles.

---

## 2. El problema

Silos de datos, fricción de ingesta y falta de correlación inteligente entre dominios. La diferencia con apps existentes es que Corpus Stack asume desde el día uno que el valor está en _cruzar_ dominios (volumen de pierna ↔ calidad de sueño ↔ saciedad), no en cada dominio aislado.

---

## 3. Alcance del MVP

### 3.1 In-scope

| Dominio             | Qué entra                                                                                                             | Qué NO entra (todavía)                                         |
| ------------------- | --------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Perfil y metas      | Identidad, composición objetivo, experiencia, equipo, metas nutricionales, de sueño y de entreno; versionado de metas | Wizards adaptativos, recomendación automática de metas         |
| Entrenamiento       | Log de series, reps, peso, RPE; rutinas planificadas; biblioteca de ejercicios desde ExRx                             | Cardio detallado (HR zones), planes periodizados multi-mes     |
| Nutrición           | Log de comidas con BD propia de alimentos; foto de comida como input opcional al parser                               | Tracking de micros completos, sincronización con apps externas |
| Sueño               | Log manual: hora de acostarse, hora de despertar, calidad subjetiva (1-5), notas                                      | Integración con wearables, fases de sueño                      |
| Métricas corporales | Peso, perímetros (cintura, brazo, pierna, pecho), % grasa de bio-impedancia                                           | Fotos corporales (decisión explícita por privacidad)           |
| Q&A con LLM         | Function calling sobre datos agregados + perfil; sugerencia de rutinas exportables al tracker                         | Reportes automáticos sin trigger del usuario                   |

### 3.2 Out-of-scope explícito

- **Ingesta multimodal por audio.** Pospuesto. El log manual rápido con autocomplete y favoritos gana en velocidad para alimentos repetitivos.
- **Foto de comida con parser visual completo.** El campo existe en el schema, pero el MVP solo guarda la foto como adjunto.
- **Insights semanales automáticos.** Se reemplaza por Q&A bajo demanda para reducir riesgo de correlaciones espurias en n=1.
- **Sincronización con wearables, balanzas, Apple Health.** Todo el ingreso es manual.
- **Gráficos avanzados / dashboards.** Visualización mínima en MVP; se desarrolla en Fase 4 (ver §16).
- **Multi-usuario, social, gamificación.**

---

## 4. Persona

**El "Optimizado" (n=1):** profesional técnico, ya entrena con regularidad, ya entiende RPE y macros. No necesita educación nutricional ni guías motivacionales. Necesita **velocidad de log** y **respuestas a preguntas que hoy no se puede responder a sí mismo** porque los datos viven en cuadernos, notas, y memoria.

---

## 5. Perfil de usuario y metas

### 5.1 Por qué esta sección importa

El LLM no puede dar consejos útiles sin un baseline. _"Sugiéreme un snack"_ requiere saber si el usuario está en cutting (densidad calórica baja, alta saciedad) o bulking (denso en kcal, fácil de comer). _"Sugiéreme un entreno"_ requiere saber nivel de experiencia, equipo disponible, frecuencia semanal y grupos musculares prioritarios. Sin perfil explícito, todas las respuestas degradan a consejos genéricos.

El perfil es **el contexto que se inyecta en cada llamada al LLM**, junto con la pregunta y los resultados de las tools.

### 5.2 Componentes del perfil

**Identidad y datos basales** (raramente cambian)

- Alias o nombre
- Fecha de nacimiento (para edad)
- Género biológico (relevante para BMR y referencias nutricionales)
- Altura

**Composición corporal: estado y meta**

- Fase actual: `cutting` / `bulking` / `recomp` / `maintenance`
- Peso objetivo (kg)
- % grasa objetivo
- Fecha objetivo (opcional, para que el LLM evalúe ritmo realista)

**Experiencia y contexto de entrenamiento**

- Nivel: `novato` / `intermedio` / `avanzado` (afecta interpretación de RPE, expectativas de recuperación, complejidad de rutinas sugeridas)
- Años entrenando seriamente
- Lesiones o limitaciones activas (estructurado por zona: hombro / rodilla / espalda baja / etc. + nota libre)
- Perfil de equipo: `home_minimal` / `home_full` / `commercial_gym` / `mixed`
- Lista libre de equipo disponible (ej: "barra olímpica, mancuernas hasta 30kg, polea baja, banco")

**Metas de entrenamiento**

- Objetivo primario: `hipertrofia` / `fuerza` / `resistencia` / `general`
- Frecuencia semanal objetivo (días/semana)
- Duración objetivo de sesión (min)
- Grupos musculares prioritarios (lista de hasta 3 — el LLM los sobrepondera al sugerir rutinas)

**Metas nutricionales**

- Calorías objetivo diarias
- Macros objetivo: proteína (g), carbohidratos (g), grasa (g), fibra mínima (g)
- Hidratación objetivo (L/día)
- Comidas por día objetivo (3 / 4 / 5 — útil para que el LLM sepa cuándo cabe un snack)
- Restricciones: `vegetariano` / `vegano` / `sin_gluten` / `sin_lactosa` / lista libre de alergias y disgustos
- Suplementación regular (creatina, proteína whey, etc.) — para evitar sugerencias redundantes

**Metas de sueño**

- Duración objetivo (horas)
- Hora de dormir objetivo (HH:MM)
- Hora de despertar objetivo (HH:MM)

### 5.3 Versionado del perfil

Las metas cambian con el tiempo. Si en enero entrabas en cutting y en marzo cambiaste a bulking, el LLM debe poder responder _"mi recuperación mejoró cuando subí calorías"_. Por eso:

- Existe una **versión activa** del perfil, que es la que se usa por defecto en cada Q&A.
- Cada cambio en metas (no en datos basales como altura) crea una entrada en `ProfileGoalHistory` con `start_date` y `end_date`.
- Las tools del LLM pueden consultar qué metas estaban activas en cualquier fecha pasada vía `get_active_goals(date)`.

Datos basales (altura, fecha de nacimiento, género) **no se versionan**: se editan in-place porque cambios ahí indican corrección de error, no transición real.

### 5.4 Onboarding y edición

**Onboarding inicial:** wizard de 5 pasos al primer login (identidad → composición → entreno → nutrición → sueño). Tiempo objetivo: ≤ 5 minutos. Cada paso permite "completar después" excepto identidad básica.

**Edición posterior:** cualquier campo editable desde Settings. Cambios en metas registran versión nueva en histórico.

**Re-evaluación periódica:** cada 8 semanas la app sugiere revisar metas (notificación blanda, no bloqueante). Esto fuerza al usuario a versionar deliberadamente cuando algo cambia, en lugar de dejar metas obsoletas.

### 5.5 Tools del LLM relacionadas con perfil

Estas tools se añaden al catálogo de §8:

- `get_user_profile()` → perfil activo completo (siempre se llama implícitamente al inicio del Q&A; el resultado se cachea en el contexto del LLM).
- `get_active_goals(date)` → metas activas en una fecha dada (para correlaciones históricas).
- `get_dietary_restrictions()` → atajo a restricciones para `propose_meal_suggestion`.
- `get_equipment_inventory()` → atajo a equipo disponible para `propose_routine`.

---

## 6. Flujos críticos

### 6.1 Log de entrenamiento (en el gym, posiblemente sin red)

1. Quick Log → "Entrenamiento" → muestra rutina planificada de hoy (si existe) o "rutina libre".
2. Para cada ejercicio: tap en serie → reps, peso, RPE → confirma con feedback háptico.
3. Offline → IndexedDB → cola de mutaciones → sync al recuperar red.

Métrica objetivo: registrar una serie en ≤ 5s.

### 6.2 Log de comida

1. Quick Log → "Comida" → autocomplete sobre BD propia, top 10 más usados primero.
2. Selecciona alimento → ajusta porción con presets ("1 huevo M", "100g") → confirma.
3. Comidas frecuentes: "favoritos" registran combos completos en un tap.

Métrica objetivo: comida favorita ≤ 3s; comida nueva ≤ 30s.

### 6.3 Q&A analítico

1. Tap en "Pregunta" → escribe en lenguaje natural.
2. Backend: anonimiza → carga perfil activo → llama LLM con catálogo de tools → loop de function calling → respuesta final.
3. UI muestra: respuesta + tools que se usaron (transparencia) + acciones sugeridas.

### 6.4 Sugerencia de rutina → ejecución

1. Pregunta del tipo _"sugiéreme un entreno hoy para complementar la semana"_.
2. LLM consulta perfil (nivel, equipo, prioridades, lesiones) y volumen reciente, devuelve rutina estructurada.
3. UI muestra rutina con botón **"Usar como entreno de hoy"**.
4. Tap → se inserta como `PlannedWorkout`.
5. En el gym, el flujo 6.1 carga la rutina como plantilla.
6. Desviaciones se registran como `actual` vs `planned` para análisis posterior.

---

## 7. Modelo de datos

### 7.1 Perfil (nuevo, central)

- **UserProfile:** identidad y datos basales; una sola fila por usuario.
- **ProfileGoals:** versión activa de metas (composición, entreno, nutrición, sueño). Una fila activa.
- **ProfileGoalHistory:** versiones pasadas de `ProfileGoals` con `start_date` y `end_date`.
- **Injury:** lesiones activas con zona estructurada y notas.
- **Equipment:** ítems de equipo disponible.
- **DietaryRestriction:** restricciones y disgustos.

### 7.2 Catálogo de ejercicios (importado de ExRx)

- **Exercise:** `id`, `name`, `slug`, `instructions`, `gif_url`, `equipment`, `mechanics`, `force`, `source_url_exrx`.
- **MuscleGroup:** `id`, `name`, `region`.
- **ExerciseMuscle:** pivote con `role` (target / synergist / stabilizer / antagonist_stabilizer).

### 7.3 Entrenamiento

- **Routine:** plantilla (manual o sugerida por LLM).
- **PlannedWorkout:** sesión planificada (`source: 'manual' | 'llm_suggested'`).
- **WorkoutSession:** sesión real ejecutada (`planned_workout_id` opcional).
- **ExerciseEntry:** ejercicio dentro de una sesión.
- **SetEntry:** `reps`, `weight`, `rpe`, `is_warmup`, `notes`.

### 7.4 Nutrición

- **FoodItem:** alimento con macros y `default_portion_g`.
- **PortionPreset:** porciones rápidas por alimento.
- **Meal:** `timestamp`, `meal_type`, `photo_url`, `notes`.
- **MealItem:** `meal_id`, `food_id`, `grams`.
- **FavoriteMeal:** combo guardado para registro en un tap.

### 7.5 Sueño

- **SleepEntry:** `date`, `bedtime`, `wake_time`, `duration_min`, `subjective_quality` (1-5), `wakeups`, `notes`.

### 7.6 Métricas corporales

- **BodyMeasurement:** `date`, `weight_kg`, `body_fat_pct`, `notes`.
- **Perimeter:** `date`, `site`, `value_cm`.

### 7.7 Q&A

- **ChatThread / ChatMessage:** historial con metadata de tools ejecutadas y modelo usado.

---

## 8. Catálogo de tools del LLM

El LLM **no recibe datos crudos**: recibe el resultado de tools deterministas que ejecuta el orquestador.

### 8.1 Perfil

- `get_user_profile()`
- `get_active_goals(date?)`
- `get_dietary_restrictions()`
- `get_equipment_inventory()`
- `get_active_injuries()`

### 8.2 Lectura de entrenamiento

- `get_workout_volume_by_muscle(start_date, end_date)` → volumen total por grupo, ponderando target ×1.0 y synergist ×0.5.
- `get_workouts_in_range(start_date, end_date)`
- `get_exercise_history(exercise_id, last_n)`
- `get_planned_workout(date)`
- `search_exercises(filters)` → respeta `equipment_inventory` y `active_injuries` cuando se indica.

### 8.3 Lectura nutricional

- `get_meals_in_range(start_date, end_date)`
- `get_macro_summary(start_date, end_date, granularity)`
- `get_macro_adherence(date_range)` → compara consumo vs metas activas en cada día.
- `search_food(query)`

### 8.4 Lectura de sueño y biometría

- `get_sleep_summary(start_date, end_date)` → duración media, calidad media, deuda vs meta.
- `get_body_metrics_trend(metric, range)`

### 8.5 Acción (escritura propuesta)

- `propose_routine(exercises[], rationale)` → respeta perfil (nivel, equipo, lesiones, prioridades).
- `propose_meal_suggestion(target_macros, constraints)` → restringido a alimentos en BD propia y compatible con restricciones del perfil.

### 8.6 Correlación

- `correlate(metric_a, metric_b, range)` → devuelve correlación + `n`. El LLM tiene instrucción explícita de no afirmar causalidad con `n` bajo.

**Principio rector:** cualquier número en la respuesta del LLM debe haber salido de una tool. El LLM redacta y razona; las tools calculan.

---

## 9. Arquitectura de alto nivel — Cloudflare full stack

```
┌──────────────────────────────────┐
│  PWA (Vite + React)              │
│  Cloudflare Pages                │
│  - IndexedDB (Dexie)             │
│  - Service Worker (Workbox)      │
│  - TanStack Query                │
└──────────────┬───────────────────┘
               │ HTTPS
               ▼
┌──────────────────────────────────┐
│  Backend (Cloudflare Workers)    │
│  - Sync API                      │
│  - Anonimizador                  │
│  - Orquestador de tools          │
│  - LLM gateway                   │
└──┬────────┬─────────┬────────┬───┘
   │        │         │        │
   ▼        ▼         ▼        ▼
┌─────┐ ┌─────┐  ┌─────┐  ┌─────────┐
│ D1  │ │ R2  │  │ KV  │  │ LLM ext.│
│datos│ │fotos│  │cache│  │OpenAI/  │
└─────┘ └─────┘  └─────┘  │Groq     │
                          └─────────┘
```

### 9.1 Responsabilidades del Worker

- **Sync API:** recibe mutaciones de la PWA → escribe en D1.
- **Anonimizador:** strip de PII antes de mandar al LLM externo.
- **Orquestador:** loop de function calling — recibe pregunta, ejecuta tools contra D1, devuelve respuesta.
- **Quotas y rate limiting:** evitar runaway costs.

### 9.2 Por qué Cloudflare full stack

- **Costo $0/mes** en infraestructura para uso personal (solo se paga el LLM externo, ~$1-5/mes).
- **Scale-to-zero:** semanas sin uso = cero consumo.
- **Latencia mínima en Latam** gracias a 300+ PoPs (relevante para la experiencia de Q&A).
- **D1 (SQLite) es suficiente** para el volumen de datos esperado (varios años de logs personales caben en <100 MB).
- **Lock-in moderado, aceptable** para uso personal: el SQL es portable; solo la capa de bindings (~500 LoC) requeriría reescribirse si se migra.

### 9.3 Estrategia de privacidad con LLM

- **Tools de lectura:** ejecutadas dentro del Worker, datos nunca salen de Cloudflare.
- **Llamada al LLM externo:** solo se mandan resultados ya agregados de las tools + la pregunta + el perfil. **Nunca** datos crudos completos.
- **Opción futura:** mover tools internas a Workers AI (modelos open-source en Cloudflare) y dejar solo la redacción final al LLM externo.

---

## 10. Estrategia ExRx (web scraping)

### 10.1 Plan

1. **One-shot scrape** localmente (no en Workers) → JSON con: nombre, instrucciones, GIF, músculos por rol, equipo.
2. **Importación a D1** vía `wrangler d1 execute`.
3. **GIFs:** descargar y subir a R2; servir desde dominio propio.
4. **Re-scrape manual** cada 6-12 meses si hace falta refrescar.

### 10.2 Consideraciones

- **Términos de uso:** ExRx restringe uso comercial. Para uso personal el riesgo es bajo. Documentar la fuente.
- **Rate limiting del scrape:** delay generoso, user-agent identificable, respetar robots.txt.
- **Plan B:** Wger (open source, CC-BY-SA) si ExRx bloquea.

---

## 11. Privacidad y seguridad

- **Datos sensibles cubiertos:** peso, % grasa, perímetros, fotos de comida, hábitos. **No** habrá fotos corporales.
- **At rest:** D1 cifrado por Cloudflare; IndexedDB sin cifrado adicional (dispositivo del usuario).
- **In transit:** TLS obligatorio (default en Cloudflare).
- **Hacia el LLM externo:** solo agregados de tools + pregunta + perfil. Nunca BD completa ni fotos.
- **Logs del Worker:** retención corta, sin PII.
- **Borrado:** endpoint para wipe completo de cuenta (incluye D1 + R2 + KV).

---

## 12. Métricas de éxito del MVP

1. **Adherencia de log:** ≥ 5 días/semana con un entreno y ≥ 2 comidas registradas.
2. **Velocidad de log:**
   - Serie de entrenamiento: P50 ≤ 5s.
   - Comida favorita: P50 ≤ 3s.
   - Comida nueva: P50 ≤ 30s.
3. **Utilidad del Q&A:** set de **20 preguntas reales** definidas por el usuario con respuesta esperada conocida. Objetivo: ≥ 16/20 correctas y útiles.
4. **Aceptación de rutinas sugeridas:** ≥ 50% de rutinas sugeridas se convierten en `WorkoutSession`.
5. **Cero alucinaciones numéricas:** auditoría sobre 50 respuestas; objetivo 0 números inventados.
6. **Personalización efectiva:** ≥ 90% de las respuestas del Q&A consultan al menos `get_user_profile()` o tools relacionadas — verificable por traza.

---

## 13. Riesgos y mitigaciones

| Riesgo                          | Probabilidad | Impacto | Mitigación                                                                      |
| ------------------------------- | ------------ | ------- | ------------------------------------------------------------------------------- |
| Alucinación numérica del LLM    | Media        | Alto    | Function calling estricto; system prompt prohíbe inventar números               |
| Correlaciones espurias en n=1   | Alta         | Medio   | Tool `correlate` devuelve `n`; system prompt exige tamaño muestral mínimo       |
| Fricción de log mata adherencia | Media        | Alto    | Favoritos, autocomplete, feedback háptico, ≤ 3 taps al log típico               |
| Perfil obsoleto degrada Q&A     | Media        | Medio   | Recordatorio cada 8 semanas; versionado para detectar inconsistencias           |
| Costos del LLM se disparan      | Media        | Medio   | Rate limit por usuario; modelos pequeños para tools triviales; KV para caching  |
| ExRx bloquea/cambia             | Baja         | Bajo    | Scrape one-shot, datos en D1; Wger como plan B                                  |
| 10ms CPU limit en Workers Free  | Baja         | Bajo    | Agregaciones en SQL (no en JS); upgrade a Workers Paid ($5/mes) si llega a tope |
| Pérdida de datos local          | Baja         | Alto    | Sync periódica a D1; export manual a JSON desde Settings                        |

---

## 14. Fases de construcción

**Fase 0 — Cimientos**

- Schema D1 final (incluye perfil, ejercicios, nutrición, sueño, biometría)
- Onboarding wizard de perfil
- Scrape ExRx (local) → import a D1
- Seed inicial de FoodItems (30-50 alimentos recurrentes)
- Worker básico con Sync API y auth

**Fase 1 — Logging end-to-end**

- Quick Log de entrenamiento con rutinas
- Quick Log de comida con favoritos
- Log de sueño y métricas corporales
- Offline + sync funcional con D1

**Fase 2 — Q&A con LLM**

- Orquestador de tools en Worker
- Implementación de tools de lectura (perfil + datos)
- UI de chat con transparencia de tools usadas
- Set de 20 preguntas de evaluación

**Fase 3 — Ciclo cerrado de rutinas**

- Tool `propose_routine` con schema de rutina sugerida
- Flujo "aceptar rutina sugerida → tracker"
- Vinculación `planned vs actual`

**Fase 4 — Visualización y refinamiento**

- Gráficas básicas (ver §16)
- Foto de comida con parser visual (multimodal LLM)
- Audio para comidas complejas (si lo justifica el uso real)
- Atajos a preguntas frecuentes ("preguntas guardadas")

---

## 15. Stack técnico — Cloudflare full stack

**Frontend (Cloudflare Pages)**

- Vite + React + TypeScript
- Tailwind + shadcn/ui (estética tactical/high-performance, dark mode default)
- Dexie.js para IndexedDB
- TanStack Query para sync y mutaciones en cola
- Workbox para Service Worker

**Backend (Cloudflare Workers)**

- Hono como framework (ligero, idiomático en Workers)
- Validación con Zod
- Auth: token personal en MVP; magic link como evolución

**Datos**

- Cloudflare D1 para datos estructurados (fuente de verdad)
- Cloudflare R2 para fotos de comida
- Cloudflare KV para caching de respuestas LLM frecuentes

**LLM**

- Proveedor primario: OpenAI (`gpt-4o-mini`) o Groq (`llama-3.x` o equivalente actual) — abstracción para poder cambiar.
- Workers AI como fallback gratis para tareas livianas (clasificación, embeddings simples).

**Tooling**

- Wrangler para deploy y migraciones D1
- Monorepo con pnpm workspaces (frontend + worker + shared types)
- GitHub Actions para CI/CD a Pages y Workers

---

## 16. Visualización y gráficas (Fase 4 — no prioritario MVP)

Las gráficas no son prioridad MVP pero quedan registradas para construirse después del Q&A. Cuando se implementen, deben ser **vistazos rápidos**, no dashboards densos. El Q&A responde análisis profundos; las gráficas dan contexto a primera vista.

### 16.1 Gráficas planeadas

- **Tendencia de peso y % grasa** (línea semanal, con línea horizontal de meta).
- **Volumen semanal por grupo muscular** (barras apiladas) — identifica desbalances.
- **Macros vs objetivo** (líneas comparadas día a día) — adherencia nutricional.
- **Sueño: duración + calidad subjetiva** (barras + línea).
- **PRs y progresión por ejercicio clave** (línea) — motivacional.

### 16.2 Principios

- Una métrica clara por gráfico; no apilar variables hasta volverlas ilegibles.
- Siempre superponer la meta del perfil cuando aplique (línea horizontal).
- Recharts si ya está en stack React.
- Cada gráfico debe responder una pregunta concreta — si no la responde, se quita.

### 16.3 Relación con el Q&A

Las gráficas **no sustituyen** al Q&A. Si el usuario quiere saber "¿por qué bajé de peso esta semana?", el LLM puede correlacionar con calorías y entrenamiento; un gráfico no. Si el usuario quiere ver "cómo voy con el peso este mes", una línea es más directa que una pregunta. Son complementarias.

---

## 17. Decisiones pendientes (no bloquean Fase 0)

- Auth: token estático personal vs magic link. Recomendación: token estático en Fase 0, magic link cuando se piense en multi-dispositivo.
- Modelo LLM concreto y proveedor: depende de costos reales tras Fase 2.
- Estrategia de export: JSON, CSV, o ambos.
- ¿USDA FDC como fuente de autocompletado al añadir alimento nuevo? Recomendación: solo a mano al inicio; integrar USDA si la fricción de añadir alimentos nuevos crece.
- Política de re-evaluación de perfil: ¿8 semanas es el ritmo correcto? Validar empíricamente.
